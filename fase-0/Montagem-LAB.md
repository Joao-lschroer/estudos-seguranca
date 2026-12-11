# 🖥️ Homelab Proxmox VE

Homelab pessoal para estudo de **Linux (LPIC-1)**, **infraestrutura** e **cibersegurança (SOC / Blue Team)**.
Aqui documento a instalação, as configurações e os problemas que encontrei (e como resolvi) ao montar o ambiente.

---

## 📋 Sumário

- [Hardware](#-hardware)
- [Instalação do Proxmox VE](#-instalação-do-proxmox-ve)
- [Configurações iniciais](#-configurações-iniciais)
- [Rede](#-rede)
- [Criação da primeira VM](#-criação-da-primeira-vm)
- [Configuração da VM Debian 13](#-configuração-da-vm-debian-13)
- [Problemas e soluções](#-problemas-e-soluções)
- [Conceitos que aprendi](#-conceitos-que-aprendi)
- [Próximos passos](#-próximos-passos)

---

## 🔧 Hardware

| Componente | Especificação |
|---|---|
| CPU | Intel Xeon |
| RAM | 16 GB |
| Disco | 1x SSD 240 GB |
| Hypervisor | Proxmox VE (base Debian 13 "trixie") |

Armazenamento no Proxmox:

| Storage | Uso |
|---|---|
| `local` | ISOs, templates e backups |
| `local-lvm` | Discos das VMs (LVM-Thin) |

---

## 💿 Instalação do Proxmox VE

1. Download da ISO oficial do Proxmox VE e gravação em pendrive.
2. Boot pelo pendrive e instalação no SSD de 240 GB.
3. Configuração de IP fixo, gateway e DNS durante a instalação.
4. Acesso à interface web em `https://192.168.1.10:8006`.

---

## ⚙️ Configurações iniciais

### Repositórios

Sem assinatura, os repositórios *enterprise* retornam erro no `apt update`. Então:

- **Desativei** os repositórios `pve-enterprise` e `ceph enterprise` (em *Node > Updates > Repositories*).
- **Adicionei** o repositório `pve-no-subscription`.

### Atualização do sistema

```bash
apt update
apt full-upgrade -y
reboot
```

### Download da ISO do Debian 13

Em **local > ISO Images > Download from URL**, colei o link da ISO do Debian 13 (netinst) e o Proxmox baixou direto no servidor, sem precisar passar pelo meu PC.

---

## 🌐 Rede

O Proxmox usa uma **bridge** (`vmbr0`) ligada à placa de rede física. As VMs se conectam nessa bridge e ganham IP na mesma rede do servidor.

> ⚠️ O nome da placa no meu servidor é **`nic0`** (veja com `ip a`). Não copie `enp3s0` de tutoriais sem conferir!

### Em casa (IP fixo)

`/etc/network/interfaces`:

```bash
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

DNS (`/etc/resolv.conf`): `nameserver 192.168.1.254`

### Na empresa (DHCP temporário)

Como levei o servidor para outra rede, troquei a bridge para DHCP. **Antes, fiz backup da config de casa:**

```bash
cp /etc/network/interfaces /etc/network/interfaces.casa
```

Trecho alterado:

```bash
auto vmbr0
iface vmbr0 inet dhcp
    bridge-ports nic0
    bridge-stp off
    bridge-fd 0
```

```bash
ifreload -a      # aplica a nova configuração
ip a show vmbr0  # conferir o IP recebido (ex.: 10.1.0.196)
```

Para voltar à config de casa:

```bash
cp /etc/network/interfaces.casa /etc/network/interfaces
ifreload -a
```

---

## 🖧 Criação da primeira VM

VM **`debian-lab`**:

| Item | Configuração | Por quê |
|---|---|---|
| SO | Debian 13 (ISO em `local`) | Base para estudo de Linux/LPIC |
| CPU | 2 vCPUs, tipo **`host`** | Repassa o Xeon com todas as instruções |
| RAM | 2 GB | Suficiente para servidor sem interface gráfica |
| Disco | 32 GB em `local-lvm`, **Discard** ativado | Devolve espaço livre ao SSD |
| Controladora | VirtIO SCSI single | Melhor desempenho de disco |
| Rede | VirtIO em `vmbr0` | Driver paravirtualizado, mais rápido |
| Qemu Agent | Ativado | Integração Proxmox ↔ VM |

---

## 🐧 Configuração da VM Debian 13

### Instalação

Debian 13 instalado com particionamento **LVM** (facilita aumentar volumes depois).

### Atualização

```bash
apt update
apt full-upgrade -y
```

### Pacotes úteis

```bash
apt install -y sudo curl wget git htop vim net-tools qemu-guest-agent
```

| Pacote | Para que serve |
|---|---|
| `sudo` | Executar comandos como root a partir de um usuário comum |
| `curl` / `wget` | Baixar arquivos e testar requisições HTTP |
| `git` | Versionamento (e subir esta documentação 😉) |
| `htop` | Monitorar processos, CPU e memória |
| `vim` | Editor de texto no terminal |
| `net-tools` | Comandos clássicos de rede (`ifconfig`, `netstat`) |
| `qemu-guest-agent` | Deixa o Proxmox conversar com a VM |

### QEMU Guest Agent

```bash
systemctl enable --now qemu-guest-agent
```

E no Proxmox: **VM > Options > QEMU Guest Agent > Enabled**.

Com isso o Proxmox consegue:
- mostrar o IP da VM no painel;
- desligar a VM de forma limpa (*shutdown* em vez de "puxar o cabo");
- fazer snapshots/backups consistentes (congela o sistema de arquivos durante a cópia).

### SSH

```bash
apt install -y openssh-server
systemctl enable --now ssh
```

A partir daqui acesso a VM pelo terminal do meu PC:

```bash
ssh usuario@IP_DA_VM
```

---

## 🛠️ Problemas e soluções

### 1. `apt update` falhando com erro de assinatura ("Not live until")

**Sintoma:** o `apt update` no Proxmox falhava com erros do `sqv` dizendo que a assinatura dos repositórios era *"Not live until ..."* (ainda não válida).

**Causa:** o **relógio do servidor estava atrasado**. Para o sistema, as assinaturas dos repositórios eram "do futuro" e foram rejeitadas.

**Solução:**

```bash
timedatectl set-ntp true                 # sincroniza via NTP
# ou, se não houver NTP disponível, acertar manualmente (UTC):
date -u -s "AAAA-MM-DD HH:MM:SS"
hwclock --systohc                        # grava a hora no relógio da placa-mãe
timedatectl                              # conferir
```

**Lição:** hora errada quebra assinaturas, certificados TLS e correlação de logs. Em segurança, NTP é essencial.

### 2. Repositórios enterprise retornando erro 401

**Causa:** os repositórios *enterprise* exigem assinatura paga.

**Solução:** desativar `pve-enterprise`/`ceph enterprise` e adicionar `pve-no-subscription`.

### 3. Rede não subia após editar `/etc/network/interfaces`

**Causa:** usei `bridge-ports enp3s0` copiado de um exemplo, mas a placa do meu servidor se chama **`nic0`**.

**Solução:** conferir o nome real com `ip a` e corrigir para `bridge-ports nic0`. Sempre fazer backup do arquivo antes de editar.

### 4. "Bad archive mirror" na instalação do Debian

**Sintoma:** o instalador do Debian não conseguia usar o espelho (*mirror*) de pacotes.

**Solução:** revisei a conectividade da VM e a escolha do mirror (país/servidor) e a instalação seguiu normalmente.

---

## 📚 Conceitos que aprendi

**Discard (TRIM):** quando arquivos são apagados dentro da VM, o Discard avisa o storage para liberar esses blocos. Sem ele, o disco LVM-Thin só cresce e nunca devolve espaço ao SSD.

**CPU tipo `host`:** a VM enxerga o processador real (Xeon) com todas as instruções (AES-NI, AVX etc.), com melhor desempenho. A desvantagem é dificultar migração entre hosts com CPUs diferentes, o que não importa num homelab de um nó só.

**`apt update` x `upgrade` x `full-upgrade`:**

| Comando | O que faz |
|---|---|
| `apt update` | Só atualiza a **lista** de pacotes disponíveis; não instala nada |
| `apt upgrade` | Atualiza pacotes instalados, **sem remover** nenhum nem resolver mudanças de dependência mais complexas |
| `apt full-upgrade` | Atualiza tudo e pode **instalar ou remover** pacotes para resolver dependências; recomendado no Proxmox |

**Bridge (`vmbr0`):** um "switch virtual" dentro do Proxmox. A placa física fica ligada nele e as VMs também, por isso elas aparecem na rede como máquinas comuns.

---

## 🚀 Próximos passos

- [ ] Tirar snapshot **`limpa`** da `debian-lab` (estado base para voltar sempre que quebrar algo)
- [ ] Criar VM **Rocky Linux** (família Red Hat, também cobrada na LPIC)
- [ ] Labs da **LPIC-1 101**: arquitetura do sistema, instalação, pacotes, comandos GNU/Linux, sistemas de arquivos
- [ ] Ferramentas de segurança/SOC no lab (logs, SIEM, monitoramento)

---

## 👤 Autor

**João Luis** — estudando para atuar em SOC / Blue Team.
