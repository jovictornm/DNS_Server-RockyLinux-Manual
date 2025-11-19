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

## ⚙️ Configuração Básica

### Passo 1: Configurar o Arquivo Principal

Edite o arquivo de configuração principal do BIND:

```bash
sudo nano /etc/named.conf
```

Adicione ou modifique as seguintes linhas:

```bash
options {
    listen-on port 53 { 127.0.0.1; 192.168.1.10; };
    listen-on-v6 port 53 { ::1; };
    directory "/var/named";
    dump-file "/var/named/data/cache_dump.db";
    statistics-file "/var/named/data/named_stats.txt";
    memstatistics-file "/var/named/data/named_mem_stats.txt";
    allow-query { localhost; 192.168.1.0/24; };
    recursion yes;
    dnssec-validation yes;
    managed-keys-directory "/var/named/dynamic";
    pid-file "/run/named/named.pid";
    session-keyfile "/run/named/session.key";
};
```

### Passo 2: Verificar a Sintaxe

Valide a configuração antes de prosseguir:

```bash
sudo named-checkconf
```

Se não houver erros, o comando não retornará nada.

---

## 🗺️ Configuração de Zonas

### Criando uma Zona de Encaminhamento (Forward Zone)

#### Passo 1: Declarar a Zona

Adicione ao arquivo `/etc/named.conf`:

```bash
zone "exemplo.local" IN {
    type master;
    file "exemplo.local.zone";
    allow-update { none; };
};
```

#### Passo 2: Criar o Arquivo de Zona

Crie o arquivo de zona:

```bash
sudo nano /var/named/exemplo.local.zone
```

Adicione o seguinte conteúdo:

```bash
$TTL 86400
@   IN  SOA     ns1.exemplo.local. admin.exemplo.local. (
                2024011901  ; Serial
                3600        ; Refresh
                1800        ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL

; Name Servers
    IN  NS      ns1.exemplo.local.

; A Records
ns1         IN  A       192.168.1.10
web         IN  A       192.168.1.20
mail        IN  A       192.168.1.30
ftp         IN  A       192.168.1.40

; CNAME Records
www         IN  CNAME   web.exemplo.local.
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

### Passo 1: Declarar a Zona Reversa

Adicione ao arquivo `/etc/named.conf`:

```bash
zone "1.168.192.in-addr.arpa" IN {
    type master;
    file "192.168.1.rev";
    allow-update { none; };
};
```

### Passo 2: Criar o Arquivo de Zona Reversa

```bash
sudo nano /var/named/192.168.1.rev
```

Adicione o conteúdo:

```bash
$TTL 86400
@   IN  SOA     ns1.exemplo.local. admin.exemplo.local. (
                2024011901  ; Serial
                3600        ; Refresh
                1800        ; Retry
                604800      ; Expire
                86400 )     ; Minimum TTL

; Name Servers
    IN  NS      ns1.exemplo.local.

; PTR Records
10  IN  PTR     ns1.exemplo.local.
20  IN  PTR     web.exemplo.local.
30  IN  PTR     mail.exemplo.local.
40  IN  PTR     ftp.exemplo.local.
```

### Passo 3: Configurar Permissões e Verificar

```bash
sudo chown named:named /var/named/192.168.1.rev
sudo chmod 640 /var/named/192.168.1.rev
sudo named-checkzone 1.168.192.in-addr.arpa /var/named/192.168.1.rev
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

## 🤝 Contribuindo

Contribuições são bem-vindas! Sinta-se à vontade para:

1. Fazer um Fork do projeto
2. Criar uma branch para sua feature (`git checkout -b feature/NovaFeature`)
3. Commit suas mudanças (`git commit -m 'Adiciona nova feature'`)
4. Push para a branch (`git push origin feature/NovaFeature`)
5. Abrir um Pull Request

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## ✍️ Autor

Criado com ❤️ para a comunidade Rocky Linux

**Se este guia foi útil, deixe uma ⭐ no repositório!**

---

<div align="center">

**[⬆ Voltar ao topo](#-guia-completo-servidor-dns-no-rocky-linux)**

</div>
