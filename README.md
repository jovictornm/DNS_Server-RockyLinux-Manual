# DNS_Server-RockyLinux-Manual
Repositório público com intuito de ser um manual de configuração de servidores DNS na distribuilção Rocky Linux e derivados

# 🌐 Guia Completo: Servidor DNS no Rocky Linux

<div align="center">

![Rocky Linux](https://img.shields.io/badge/Rocky%20Linux-10BE39?style=for-the-badge&logo=rockylinux&logoColor=white)
![DNS](https://img.shields.io/badge/DNS-BIND9-blue?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

**Manual completo para instalação e configuração de servidor DNS usando BIND9**

[Instalação](#-instalação) • [Configuração](#%EF%B8%8F-configuração-básica) • [Zonas DNS](#-configuração-de-zonas) • [Troubleshooting](#-troubleshooting)

</div>

---

## 📋 Índice

- [Pré-requisitos](#-pré-requisitos)
- [Instalação](#-instalação)
- [Configuração Básica](#%EF%B8%8F-configuração-básica)
- [Configuração de Zonas](#-configuração-de-zonas)
- [Configuração de Zona Reversa](#-configuração-de-zona-reversa)
- [Segurança](#-segurança)
- [Testes e Validação](#-testes-e-validação)
- [Troubleshooting](#-troubleshooting)
- [Contribuindo](#-contribuindo)

---

## 🔧 Pré-requisitos

Antes de começar, certifique-se de que você possui:

- Rocky Linux 8/9 ou derivados (AlmaLinux, Oracle Linux)
- Acesso root ou privilégios sudo
- Endereço IP estático configurado
- Conexão com a internet (para instalação de pacotes)

---

## 📦 Instalação

### Passo 1: Atualizar o Sistema

Primeiro, atualize todos os pacotes do sistema:

```bash
sudo dnf update -y
```

### Passo 2: Instalar o BIND9

Instale o servidor DNS BIND e suas ferramentas utilitárias:

```bash
sudo dnf install bind bind-utils -y
```

### Passo 3: Verificar a Instalação

Confirme que o BIND foi instalado corretamente:

```bash
named -v
```

---

## ⚙️ Configuração Básica (Servidor Master)

### Passo 1: Configurar o Arquivo Principal

Edite o arquivo de configuração principal do BIND:

```bash
sudo vim /etc/named.conf
```

Altere o /etc/named.conf para o conteúdo abaixo e altere os parâmetros para o desejado:

```bash
options {
        listen-on port 53 { any; };
        listen-on-v6 port 53 { any; };
        directory       "/var/named";
        dump-file       "/var/named/data/cache_dump.db";
        statistics-file "/var/named/data/named_stats.txt";
        memstatistics-file "/var/named/data/named_mem_stats.txt";
        secroots-file   "/var/named/data/named.secroots";
        recursing-file  "/var/named/data/named.recursing";
        allow-query     { any; };

        /*
         - Se você estiver fazendo um servidor DNS Autoritativo não ative a recursividade
         - Se você estiver fazendo um servidor de DNS recursivo você precisa ativar a recursividade
        */
        recursion yes;

        dnssec-validation yes;

        managed-keys-directory "/var/named/dynamic";
        geoip-directory "/usr/share/GeoIP";

        pid-file "/run/named/named.pid";
        session-keyfile "/run/named/session.key";

        /* https://fedoraproject.org/wiki/Changes/CryptoPolicy */
        include "/etc/crypto-policies/back-ends/bind.config";
};

logging {
        channel default_debug {
                file "data/named.run";
                severity dynamic;
        };
};

zone "." IN {
        type hint;
        file "named.ca";
};

// jovictornm.local = nome da zona
// type = pode ser slave ou master de acordo com a finalidade do servidor
// allow-transfer = são os servidores com permissão para receber este arquivo para atuar com slave

zone "jovictornm.local" IN {
        type master;
        file "jovictornm.local.zone";
        allow-transfer { 192.168.56.12; 192.168.56.13; };
};

// aqui é a zona reversa, tem que colocar a faixa de ip/subnet ao contrario + ".in-addr.arpa"
zone "56.168.192.in-addr.arpa" IN {
        type master;
        file "192.168.56.zone";
        allow-transfer { 192.168.56.12; 192.168.56.13; };
};

// Aqui é um exemplo se o servidor for slave
// masters = IP dos servidores masters

zone "jovictornm.net" IN {
        type slave;
        file "jovictornm.net.zone";
        masters { 192.168.56.13; };
};

include "/etc/named.rfc1912.zones";
include "/etc/named.root.key";
```

### Passo 2: Verificar a Sintaxe (Opcional)

Valide a configuração antes de prosseguir:

```bash
sudo named-checkconf
```

Se não houver erros, o comando não retornará nada.

---

## 🗺️ Configuração de Zonas

### Criando uma Zona de Encaminhamento (Forward Zone)

#### Passo 1: Criar o Arquivo de Zona

Crie o arquivo de zona com o nome que foi definido para o arquivo no /etc/named.conf:

```bash
sudo vim /var/named/jovictornm.local.zone
```

Adicione o seguinte conteúdo:

```bash
$TTL 300
@       IN      SOA     ns1.jovictornm.local.   jovictornm.local.com. ( ; ns1.jovictornm.local. = nameserver1 + domínio | não esquecer do ponto no final
        2025110101      ; Serial(Data)
        7200            ; Atualizar servidor slave(2 horas) | Refresh
        3600            ; Tentar atualização novamente (1 hora) | Retry
        86400           ; Tempo limite para parar de tentar (24 horas) | Expire
        300             ; Minimum TTL(5 minutos)
)

@       IN      NS      ns1.jovictornm.local. ; Servidor nameserver1
@       IN      NS      ns2.jovictornm.local. ; Servidor nameserver2

; Registro MX(email) será criado posteriormente

ns1     IN      A       192.168.56.11 ; IP do servidor nameserver1
ns2     IN      A       192.168.56.12 ; IP do servidor nameserver2
www     IN      A       192.168.56.11 ; IP do servidor web 

; CNAME Records
; www         IN  CNAME   web.exemplo.local. ; Linha comentada por ser opcional | CNAME é um Alias/Apelido para outro servidor/domínio/ip
```

#### Passo 3: Definir Permissões

Configure as permissões corretas:

```bash
sudo chown named:named /var/named/exemplo.local.zone
sudo chmod 640 /var/named/exemplo.local.zone
```

#### Passo 4: Verificar a Zona

Valide o arquivo de zona:

```bash
sudo named-checkzone exemplo.local /var/named/exemplo.local.zone
```

---

## 🔄 Configuração de Zona Reversa

### Passo 1: Criar o Arquivo de Zona Reversa

```bash
sudo vim /var/named/192.168.56.zone
```

Adicione o conteúdo:

```bash
$TTL 300
@       IN      SOA     ns1.jovictornm.local.   jovictornm.local.com. (
        2025110101      ; Serial(Data)
        7200            ; Atualizar servidor slave(2 horas) | Refresh
        3600            ; Tentar atualização novamente (1 hora) | Retry
        86400           ; Tempo limite para parar de tentar (24 horas) | Expire
        300             ; Minimum TTL(5 minutos)
)

@       IN      NS      ns1.jovictornm.local. ; Servidor nameserver1
@       IN      NS      ns2.jovictornm.local. ; Servidor nameserver2

; Registro MX(email) será criado posteriormente

11      IN      PTR     ns1.jovictornm.local. ; Apontar ns1.jovictornm.local -> 192.168.56.11
12      IN      PTR     ns2.jovictornm.local. ; Apontar ns2.jovictornm.local -> 192.168.56.12
```

### Passo 3: Configurar Permissões e Verificar

```bash
sudo chown named:named /var/named/192.168.56.zone
sudo chmod 640 /var/named/192.168.56.zone
sudo named-checkzone 56.168.192.in-addr.arpa /var/named/192.168.56.zone
```

---

## 🔒 Segurança

### Configurar o Firewall

Libere a porta 53 (DNS) no firewall:

```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
```

Verifique as regras:

```bash
sudo firewall-cmd --list-all
```

### Configurar SELinux

Se o SELinux estiver habilitado, ajuste os contextos:

```bash
sudo restorecon -rv /var/named
sudo setsebool -P named_write_master_zones 1
```

---

## 🚀 Iniciar e Habilitar o Serviço

### Iniciar o Serviço DNS

```bash
sudo systemctl start named
```

### Habilitar na Inicialização

```bash
sudo systemctl enable named
```

### Verificar o Status

```bash
sudo systemctl status named
```

---

## ✅ Testes e Validação

### Testar Resolução de Nomes

Use o comando `dig` para testar:

```bash
dig @localhost exemplo.local
dig @192.168.1.10 web.exemplo.local
```

### Testar Zona Reversa

```bash
dig @localhost -x 192.168.1.20
```

### Usar nslookup

```bash
nslookup web.exemplo.local 192.168.1.10
```

### Verificar Logs

Monitore os logs do BIND:

```bash
sudo tail -f /var/log/messages | grep named
```

Ou com journalctl:

```bash
sudo journalctl -u named -f
```

---

## 🔍 Troubleshooting

### Problema: Serviço não inicia

**Solução:** Verifique a sintaxe dos arquivos de configuração:

```bash
sudo named-checkconf
sudo named-checkzone exemplo.local /var/named/exemplo.local.zone
```

### Problema: Firewall bloqueando requisições

**Solução:** Verifique se a porta 53 está aberta:

```bash
sudo ss -tulnp | grep :53
sudo firewall-cmd --list-services
```

### Problema: SELinux impedindo operação

**Solução:** Verifique os logs do SELinux:

```bash
sudo ausearch -m avc -ts recent
```

### Reiniciar o Serviço

Se necessário, reinicie o serviço:

```bash
sudo systemctl restart named
```

---

## 📚 Recursos Adicionais

- [Documentação Oficial do BIND9](https://bind9.readthedocs.io/)
- [Rocky Linux Documentation](https://docs.rockylinux.org/)
- [DNS Best Practices](https://www.isc.org/bind/)

---

## ✍️ Autor

Criado por jovictornm para a comunidade Linux/SysOps

**Se este guia foi útil, deixe uma ⭐ no repositório!**

---

<div align="center">

**[⬆ Voltar ao topo](#-guia-completo-servidor-dns-no-rocky-linux)**

</div>
