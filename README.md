# Projeto Final – Administração de Redes de Computadores

**Autores:** Dheniel Rodrigues Luis e Felipe Ferreira Gomes
**Instituição:** Instituto Federal Goiano – Campus Ceres · Sistemas de Informação

📁 **Materiais do projeto (Google Drive):** [Acessar pasta](https://drive.google.com/drive/folders/1JDSm7Y0Smk4_3r9Mo8TPH4J9Z3tG7yjq?usp=drive_link)

---

## Sumário
1. [Objetivo](#objetivo)
2. [Funcionalidades](#funcionalidades)
3. [Topologia](#topologia)
4. [DHCP (pfSense)](#1-dhcp-pfsense)
5. [DNS (pfSense)](#2-dns-pfsense)
6. [Apache (HTTP)](#3-apache-http)
7. [FTP (vsftpd)](#4-ftp-vsftpd)
8. [NFS](#5-nfs)
9. [Solução de problemas](#solução-de-problemas)

---

## Objetivo
Projetar, implantar e gerenciar uma rede empresarial com tecnologia Linux, com ênfase em **DHCP, DNS, Web, FTP, NFS e virtualização**.

## Funcionalidades

| Serviço | Onde roda | O que faz |
|---|---|---|
| **DHCP** | pfSense | Distribui IPs dinâmicos aos clientes e IP fixo (reserva por MAC) ao servidor |
| **DNS** | pfSense (DNS Resolver) | Resolve nomes locais (`servidor.lan`, `cliente.lan`) e encaminha consultas externas pela WAN |
| **Web (HTTP)** | Linux Mint – Servidor | Hospeda a página web via Apache |
| **FTP** | Linux Mint – Servidor | Transferência de arquivos via vsftpd com usuários locais |
| **NFS** | Linux Mint – Servidor | Compartilha diretório de rede, montado automaticamente no cliente |
| **Virtualização** | VirtualBox | Três VMs integradas em rede interna isolada |

## Topologia

| VM | Sistema | Função | Rede | IP |
|---|---|---|---|---|
| 1 | pfSense | Gateway, DHCP, DNS | WAN: Bridge · LAN: Rede Interna | WAN: via DHCP externo · LAN: `172.16.0.13` (fixo) |
| 2 | Linux Mint | Servidor Apache/FTP/NFS | Rede Interna | `172.16.0.125` (reserva DHCP por MAC) |
| 3 | Linux Mint | Cliente | Rede Interna | Dinâmico (`172.16.0.130–150`) |

```
        Internet / Rede física
                 │ (Bridge – WAN)
         ┌───────┴────────┐
         │    pfSense     │  172.16.0.13
         │  DHCP + DNS    │
         └───────┬────────┘
                 │ (Rede Interna – LAN 172.16.0.0/24)
       ┌─────────┴──────────┐
┌──────┴───────┐     ┌──────┴───────┐
│   Servidor   │     │   Cliente    │
│ Apache/FTP/  │     │  (DHCP)      │
│ NFS          │     │              │
│ 172.16.0.125 │     │ 172.16.0.132 │
└──────────────┘     └──────────────┘
```

---

## 1. DHCP (pfSense)
Acesse a interface web do pfSense pelo navegador e vá em **Serviços → Servidor DHCP → LAN**.

| Parâmetro | Valor |
|---|---|
| Habilitar servidor DHCP na LAN | ✅ |
| Sub-rede | `172.16.0.0/24` |
| Pool de endereços | `172.16.0.130` – `172.16.0.150` |
| Servidor DNS | `172.16.0.13` (o próprio pfSense) |
| Gateway | `172.16.0.13` |
| Domínio | `lan` |
| Default lease time | `7200` s (2 h) |
| Maximum lease time | `86400` s (24 h) |

**Reserva para o servidor** (*DHCP Static Mappings → Add*):

| MAC | IP | Hostname |
|---|---|---|
| `08:00:27:17:ee:9b` | `172.16.0.125` (fora do pool) | `servidor` |

## 2. DNS (pfSense)
Vá em **Serviços → DNS Resolver**.

| Parâmetro | Valor |
|---|---|
| Ativar o resolvedor de DNS | ✅ |
| Porta de escuta | `53` |
| Interfaces de rede | Todas |
| Interface de saída | WAN |

**Host Overrides** (*Sobrescrever Host → Adicionar*):

| Host | Domínio | IP |
|---|---|---|
| `servidor` | `lan` | `172.16.0.125` |
| `cliente` | `lan` | `172.16.0.132` |

**Teste (no cliente):**
```bash
nslookup servidor.lan
ping servidor.lan
```

## 3. Apache (HTTP)
**No servidor:**
```bash
sudo apt install apache2 -y
systemctl status apache2        # esperado: Active: active (running)
```
**Teste:** abra `http://172.16.0.125` (ou `http://servidor.lan`) no navegador do cliente — deve aparecer a página padrão do Apache.

## 4. FTP (vsftpd)
**No servidor:**
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install vsftpd -y
sudo nano /etc/vsftpd.conf
```
Garanta as diretivas abaixo no arquivo:
```ini
listen=YES
listen_ipv6=NO
chroot_local_user=YES
allow_writeable_chroot=YES
```
```bash
sudo systemctl restart vsftpd
sudo systemctl status vsftpd     # esperado: Active: active (running)
```

**No cliente:**
```bash
ftp 172.16.0.125      # informe usuário e senha do servidor
ls                    # lista os arquivos disponíveis
```

## 5. NFS
**No servidor:**
```bash
sudo apt install nfs-kernel-server -y
sudo mkdir -p /servidor/pastacomp
sudo chmod 777 /servidor/pastacomp
sudo nano /etc/exports
```
Adicione:
```
/servidor/pastacomp 172.16.0.0/24(rw,sync,no_root_squash)
```
| Opção | Significado |
|---|---|
| `172.16.0.0/24` | Disponível para toda a LAN |
| `rw` | Leitura e escrita |
| `sync` | Escrita síncrona |
| `no_root_squash` | Mantém privilégios do root |

```bash
sudo exportfs -ra                    # aplica as configurações
sudo exportfs -v                     # confirma o compartilhamento
systemctl status nfs-kernel-server   # esperado: Active: active (running)
```

**No cliente:**
```bash
sudo apt install nfs-common -y
sudo mkdir -p /cliente/pastacomp
sudo mount 172.16.0.125:/servidor/pastacomp /cliente/pastacomp
sudo nano /etc/fstab
```
Adicione para montagem automática na inicialização:
```
172.16.0.125:/servidor/pastacomp  /cliente/pastacomp  nfs  defaults,noatime,_netdev  0  0
```
| Opção | Significado |
|---|---|
| `defaults` | Opções padrão de montagem |
| `noatime` | Não grava horário de acesso (melhor desempenho) |
| `_netdev` | Monta só após a rede estar disponível |
| `0 0` | Sem `dump` e sem verificação `fsck` |

```bash
sudo mount -a
```

**Teste:** crie um arquivo em `/servidor/pastacomp` no servidor e confirme que ele aparece em `/cliente/pastacomp` no cliente (e vice-versa).

---

## Solução de problemas

| Erro | Solução |
|---|---|
| `Unit vsftpd.service not found` | `sudo apt reinstall vsftpd -y` |
| `500 OOPS: refusing to run with writable root inside chroot()` | Em `/etc/vsftpd.conf`: `allow_writeable_chroot=YES` e `chroot_local_user=YES`, depois reinicie o serviço |
| `500 OOPS: run two copies of vsftpd for IPv4 and IPv6` | Em `/etc/vsftpd.conf`: `listen=YES` e `listen_ipv6=NO`, depois reinicie o serviço |
| Cliente sem IP / sem acesso aos serviços | Verifique se a placa de rede da VM está em **Rede Interna** e renove o IP (`sudo dhclient -r && sudo dhclient`) |
| Montagem NFS falha | Confirme `sudo exportfs -v` no servidor e a conectividade com `ping 172.16.0.125` |

---

📁 **Drive do projeto:** [Google Drive do projeto](https://drive.google.com/drive/folders/1JDSm7Y0Smk4_3r9Mo8TPH4J9Z3tG7yjq?usp=drive_link)
