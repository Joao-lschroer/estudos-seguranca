# Montagem do LAB

Anotações da montagem do meu homelab: instalação do Proxmox VE, configurações iniciais, rede e as VMs da Fase 0. No final deixei os problemas que tive e como resolvi.

VMs da Fase 0:

- `debian-lab`: Debian 13
- Rocky Linux 10
- `winsrv-lab`: Windows Server 2025
- Kali Linux

Todas ficaram com uma snapshot `limpa` para restaurar quando eu quebrar alguma coisa.

## Instalação do servidor com a ISO do Proxmox VE

Fiz a instalação do Proxmox VE em um servidor com processador Xeon, 16 GB de RAM e um SSD de 240 GB.

Gravei a ISO do Proxmox num pendrive, dei boot por ele e instalei no SSD. Durante a instalação já configurei IP fixo, gateway e DNS. Depois disso o acesso é pelo navegador:

```
https://192.168.1.10:8006
```

O armazenamento ficou assim:

- `local`: ISOs, templates e backups
- `local-lvm`: discos das VMs (LVM-Thin)

## Configurações iniciais

### Repositórios

Como não tenho assinatura, os repositórios enterprise dão erro no `apt update`. Em **Node > Updates > Repositories** desativei o `pve-enterprise` e o `ceph enterprise` e adicionei o `pve-no-subscription`.

### Atualização do sistema

```bash
apt update
apt full-upgrade -y
reboot
```

### Download da ISO do Debian 13

Depois do reboot fui em **local > ISO Images > Download from URL** e colei o link da ISO do Debian 13. O Proxmox baixa direto no servidor, sem passar pelo meu PC.

## Rede

O Proxmox usa uma bridge (`vmbr0`) ligada na placa de rede física. As VMs se conectam nessa bridge e pegam IP na mesma rede do servidor, como se fossem máquinas comuns ligadas no switch.

No meu servidor a placa se chama `nic0` (conferi com `ip a`). Não dá pra copiar `enp3s0` de tutorial sem olhar o nome da sua placa antes.

### Em casa (IP fixo)

`/etc/network/interfaces`:

```
auto lo
iface lo inet loopback

iface nic0 inet manual

auto vmbr0
iface vmbr0 inet static
    address 192.168.1.10/24
    gateway 192.168.1.254
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
```

DNS em `/etc/resolv.conf`:

```
nameserver 192.168.1.254
```

### Na empresa (DHCP)

Quando levo o servidor para outra rede, troco a bridge para DHCP. Antes faço backup da config de casa:

```bash
cp /etc/network/interfaces /etc/network/interfaces.casa
```

Trecho alterado:

```
auto vmbr0
iface vmbr0 inet dhcp
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
```

```bash
ifreload -a        # aplica a nova configuração
ip a show vmbr0    # confere o IP que recebeu
```

Para voltar para a config de casa:

```bash
cp /etc/network/interfaces.casa /etc/network/interfaces
ifreload -a
```

## Criação das VMs

### VM debian-lab (Debian 13)

Criei a primeira VM para o lab com:

- **CPU:** type `host`, que repassa o meu Xeon como ele é, com todas as instruções
- **RAM:** 2 GB
- **Disco:** 32 GB no `local-lvm` com a opção **Discard** ativada (quando apago arquivos dentro da VM, o espaço volta para o storage em vez do disco só crescer)
- **Rede:** VirtIO na `vmbr0`
- **QEMU Guest Agent:** ativado em Options

Instalei o Debian 13 com particionamento LVM e depois rodei:

```bash
apt update
apt full-upgrade -y
```

#### Pacotes úteis

```bash
apt install -y sudo curl wget git htop vim net-tools qemu-guest-agent
```

- `sudo`: rodar comandos como root a partir de um usuário comum
- `curl` / `wget`: baixar arquivos e testar requisições HTTP
- `git`: versionamento (e subir essa documentação)
- `htop`: ver processos, CPU e memória
- `vim`: editor no terminal
- `net-tools`: comandos antigos de rede (`ifconfig`, `netstat`)
- `qemu-guest-agent`: deixa o Proxmox conversar com a VM, ver o IP, desligar de forma limpa e fazer snapshot consistente

Para o agent funcionar ele precisa estar rodando na VM:

```bash
systemctl enable --now qemu-guest-agent
```

Obs.: se a opção do agent for ativada com a VM ligada, só um reboot não resolve. Tem que desligar a VM e ligar de novo pelo Proxmox.

#### SSH

```bash
apt install -y openssh-server
systemctl enable --now ssh
```

A partir daí acesso a VM pelo terminal do meu PC:

```bash
ssh usuario@IP_DA_VM
```

#### Snapshot "limpa"

Na VM debian-lab fui em **Snapshots** e criei uma snapshot chamada `limpa`, com a VM zerada, para ter um ponto de restauração sempre que eu quebrar alguma coisa.

### VM Rocky Linux 10

Baixei em **local > ISO Images** a ISO do Rocky Linux 10.3 minimal e criei a VM com a mesma configuração da Debian:

- CPU type `host`
- 2 GB de RAM
- 32 GB de disco no `local-lvm` com Discard
- QEMU Guest Agent ativado

Iniciei a VM e fiz a instalação do sistema operacional.

#### Atualização com dnf

```bash
dnf update -y
```

O `dnf update` equivale ao `apt update` + `apt full-upgrade` juntos: ele já atualiza a lista de pacotes, atualiza tudo de uma vez, instala dependências novas e remove as que ficaram obsoletas.

Outros comandos que anotei:

- `dnf upgrade`: é o mesmo que `dnf update` (`upgrade` é o nome oficial, `update` é um apelido)
- `dnf check-update`: só lista o que tem para atualizar, não instala nada
- `dnf autoremove`: remove os pacotes órfãos

#### EPEL

O `htop` não vem nos repositórios oficiais do Rocky. Ele fica no **EPEL** (Extra Packages for Enterprise Linux), um repositório extra mantido pelo projeto Fedora.

```bash
dnf install -y epel-release
dnf config-manager --set-enabled crb   # alguns pacotes do EPEL dependem do CRB
dnf install -y htop
```

#### QEMU Guest Agent no Rocky

Igual na Debian, só ativar a opção no Proxmox não basta, o pacote precisa estar na VM:

```bash
dnf install -y qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

### VM winsrv-lab (Windows Server 2025)

Para o Windows usar os dispositivos VirtIO (disco e rede) ele precisa dos drivers, que não vêm no instalador. Por isso baixei também a ISO `virtio-win.iso` em **local > ISO Images**.

Criei a VM `winsrv-lab` com:

- **BIOS:** UEFI (OVMF)
- **CPU:** 2 cores
- **RAM:** 4 GB
- **Disco:** 50 GB com Discard
- Opção **Additional drive for VirtIO drivers** marcada, apontando para a `virtio-win.iso` (assim a VM sobe com dois CDs: o do Windows e o dos drivers)

#### Disco não aparecia na instalação

Na hora de escolher onde instalar, a lista de discos estava vazia. O Windows não tem driver nativo da controladora VirtIO SCSI, então não enxerga o disco.

Resolvi em **Load driver**, apontando para o CD da VirtIO, na pasta:

```
vioscsi\2k25\amd64
```

Depois disso o disco apareceu, instalei o Windows Server 2025 e fiz as configurações iniciais de idioma.

#### Guest tools

Com o Windows instalado, abri o CD da VirtIO e executei o `virtio-win-guest-tools.exe`. Ele instala o resto dos drivers (rede, balloon etc.) e o QEMU Guest Agent, então o Proxmox passa a ver o IP e consegue desligar a VM de forma limpa.

### VM Kali Linux

Em **local > ISO Images > Download from URL** baixei a ISO do Kali Linux.

O Kali é baseado no Debian Testing e é rolling release, ou seja, recebe atualização contínua em vez de versões fechadas como o Debian stable.

Criei a VM com:

- **CPU:** 2 cores
- **RAM:** 2 GB
- **Disco:** 40 GB com Discard
- QEMU Guest Agent ativado

Fiz a instalação seguindo os passos do instalador e depois atualizei:

```bash
apt update
apt full-upgrade -y
```

Se o agent não aparecer no Proxmox, é instalar e subir igual na Debian:

```bash
apt install -y qemu-guest-agent
systemctl enable --now qemu-guest-agent
```

Por fim fiz a snapshot `limpa`.

Importante: as VMs estão em bridge com a rede física. Quando o servidor está na rede da empresa, o Kali fica dentro da rede de produção, então **nada de scan ou teste a partir dele lá**. Ataque só contra as minhas próprias VMs e numa rede isolada.

## Problemas e soluções

### 1. `apt update` falhando com erro de assinatura ("Not live until")

O `apt update` no Proxmox falhava dizendo que a assinatura dos repositórios era "Not live until ...", ou seja, ainda não válida.

**Causa:** o relógio do servidor estava atrasado. Para o sistema, as assinaturas eram "do futuro" e foram rejeitadas.

**Solução:**

```bash
timedatectl set-ntp true              # sincroniza via NTP
# se não tiver NTP disponível, acerta na mão (em UTC):
date -u -s "AAAA-MM-DD HH:MM:SS"
hwclock --systohc                     # grava a hora no relógio da placa-mãe
timedatectl                           # confere
```

Aprendi que hora errada quebra assinatura de pacote, certificado TLS e correlação de logs. Em segurança, NTP é obrigatório.

### 2. Repositórios enterprise com erro 401

Os repositórios enterprise exigem assinatura paga. Resolvi desativando o `pve-enterprise` e o `ceph enterprise` e adicionando o `pve-no-subscription`.

### 3. Rede não subia depois de editar o `/etc/network/interfaces`

Usei `bridge-ports enp3s0` copiado de um exemplo, mas a placa do meu servidor se chama `nic0`. Conferi o nome com `ip a` e corrigi para `bridge-ports nic0`. Desde então sempre faço backup do arquivo antes de mexer.

### 4. "Bad archive mirror" na instalação do Debian

O instalador do Debian não conseguia usar o espelho de pacotes. Revisei a conectividade da VM e a escolha do mirror (país/servidor) e a instalação seguiu normal.

### 5. VM travada depois de snapshot interrompida

Dei reboot no meio de uma snapshot e ela não terminou. A VM ficou com lock e o Proxmox não deixava fazer mais nada nela.

**Solução:** tirei o lock pelo shell do Proxmox (103 é o ID da VM):

```bash
qm unlock 103
```

Depois apaguei a snapshot quebrada e refiz com a VM desligada.

Lição: nunca reiniciar a VM ou o servidor enquanto uma snapshot está rodando. Esperar a task terminar em **Tasks** lá embaixo.

### 6. Windows não enxergava o disco na instalação

Falta do driver VirtIO SCSI. Resolvido com **Load driver** no CD da `virtio-win.iso`, pasta `vioscsi\2k25\amd64` (detalhes na seção do winsrv-lab).

## Status

Fase 0 concluída: Proxmox instalado e atualizado, rede funcionando em casa e na empresa, e 4 VMs criadas (Debian 13, Rocky Linux 10, Windows Server 2025 e Kali), todas com snapshot `limpa`.

## Próximos passos

- [ ] Labs da LPIC-1 101: arquitetura do sistema, instalação, pacotes, comandos GNU/Linux e sistemas de arquivos
- [ ] Rede isolada (bridge sem placa física) para os testes com o Kali
- [ ] Ferramentas de segurança/SOC no lab (logs, SIEM, monitoramento)
