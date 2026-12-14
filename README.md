# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio de Cibersegurança da DIO (*Simulando um Ataque de Brute Force de Senhas com Medusa e Kali Linux*), cobrindo a configuração de um laboratório isolado no **Oracle VirtualBox**, reconhecimento de rede, simulação de ataques de força bruta e *password spraying* contra serviços vulneráveis (**FTP**, **formulário web DVWA** e **SMB**), validação de acessos e recomendações de mitigação.

> **Aviso Legal:** Todos os testes e simulações documentados neste repositório foram executados exclusivamente em ambiente virtualizado, local e isolado (*Host-Only*), com fins estritamente educacionais e de auditoria de segurança em ambiente controlado.

---

## Estrutura do Repositório

```text
├── README.md
├── wordlists/
│   ├── users.txt
│   ├── pass.txt
│   ├── smb_users.txt
│   └── senhas_spray.txt
└── images/ (armazenadas na branch `images`)
    ├── 01-kali-network-host-only.png
    ├── 02-metasploitable-network-host-only.png
    ├── 03-vms-running-boot.png
    ├── 04-metasploitable-login.png
    ├── 05-ip-discovery-ping.png
    ├── 06-nmap-service-scan.png
    ├── 07-ftp-banner-grabbing.png
    ├── 08-ftp-manual-test-users-wordlist.png
    ├── 09-pass-wordlist-creation.png
    ├── 10-medusa-ftp-bruteforce-success.png
    ├── 11-ftp-validation-login-ls.png
    ├── 12-dvwa-login-devtools-post.png
    ├── 13-medusa-dvwa-http-bruteforce.png
    ├── 14-dvwa-admin-login-attempt.png
    ├── 15-dvwa-authenticated-dashboard.png
    ├── 16-enum4linux-start-workgroup.png
    ├── 17-enum4linux-users-list.png
    ├── 18-enum4linux-users-rid.png
    ├── 19-enum4linux-shares-policy.png
    ├── 20-enum4linux-smb-users-wordlist.png
    ├── 21-smb-spray-wordlist-creation.png
    ├── 22-medusa-smbnt-spray-command.png
    ├── 23-medusa-smbnt-spray-success.png
    └── 24-smbclient-validation-shares.png
```

---

## 1. Arquitetura e Configuração do Ambiente

O laboratório foi estruturado no **Oracle VirtualBox** com duas máquinas virtuais ligadas ao adaptador `VirtualBox Host-Only Ethernet Adapter`, mantendo o tráfego isolado em rede local virtualizada:

* **Máquina Atacante:** Kali Linux
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)

### Evidências de Rede e Inicialização

* **Kali Linux (Adaptador 1 — Host-Only):**
  ![Configuração de Rede Kali Linux](images/01-kali-network-host-only.png)

* **Metasploitable 2 (Adaptador 1 — Host-Only):**
  ![Configuração de Rede Metasploitable 2](images/02-metasploitable-network-host-only.png)

* **Inicialização simultânea das VMs no VirtualBox:**
  ![Máquinas virtuais em execução](images/03-vms-running-boot.png)

---

## 2. Reconhecimento e Enumeração Inicial

Após o login na máquina virtual alvo (`msfadmin`) e verificação do endereço IP na interface `eth0` com `ip addr` (`192.168.56.101`), testou-se a conectividade a partir do Kali Linux com `ping` e realizou-se uma varredura de portas e versões de serviços com `nmap -sV`.

![Login no Metasploitable 2](images/04-metasploitable-login.png)

### Conectividade ICMP

```bash
ping 192.168.56.101
```

![Teste de conectividade ICMP](images/05-ip-discovery-ping.png)

### Varredura de Portas e Serviços (`nmap`)

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.101
```

| Porta | Estado | Serviço | Versão Detectada |
| :--- | :--- | :--- | :--- |
| `21/tcp` | open | ftp | vsftpd 2.3.4 |
| `22/tcp` | open | ssh | OpenSSH 4.7p1 Debian 8ubuntu1 |
| `80/tcp` | open | http | Apache httpd 2.2.8 ((Ubuntu) DAV/2) |
| `139/tcp` | open | netbios-ssn | Samba smbd 3.X - 4.X |
| `445/tcp` | open | netbios-ssn | Samba smbd 3.X - 4.X |

![Varredura de portas e serviços com Nmap](images/06-nmap-service-scan.png)

---

## 3. Cenário 1: Ataque de Força Bruta em FTP

### Validação Manual do Serviço
Conexão inicial ao serviço FTP para verificar o *banner* (`220 (vsFTPd 2.3.4)`) e o comportamento em tentativas de autenticação inválidas:

```bash
ftp 192.168.56.101
```

![Banner Grabbing FTP](images/07-ftp-banner-grabbing.png)

### Criação das Wordlists
Foram criadas listas simples de usuários (`users.txt`) e senhas (`pass.txt`):

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

![Criação da wordlist users.txt](images/08-ftp-manual-test-users-wordlist.png)
![Criação da wordlist pass.txt](images/09-pass-wordlist-creation.png)

### Execução com Medusa (`-M ftp`)

```bash
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp
```

* **Resultado obtido:** `ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]`

![Sucesso no ataque de força bruta FTP com Medusa](images/10-medusa-ftp-bruteforce-success.png)

### Validação do Acesso FTP
Autenticação confirmada via cliente `ftp` (`230 Login successful.`) com listagem de diretório (`ls`), exibindo o diretório `vulnerable`.

![Validação de sessão FTP e listagem de diretório](images/11-ftp-validation-login-ls.png)

---

## 4. Cenário 2: Automação de Tentativas em Formulário Web (DVWA)

### Inspeção da Requisição HTTP (`POST`)
Na interface de login do **DVWA** (`http://192.168.56.101/dvwa/login.php`), utilizou-se a aba **Network** das ferramentas de desenvolvedor do navegador para observar a requisição `POST` e os campos enviados no formulário.

![Inspeção de requisição POST em DVWA login.php](images/12-dvwa-login-devtools-post.png)

### Tentativas Automatizadas com Medusa (`-M http`)
O Medusa foi executado com o módulo `http` contra `192.168.56.101` utilizando as listas `users.txt` e `pass.txt`, registrando correspondências `[SUCCESS]` no ambiente de laboratório.

![Execução do Medusa no módulo HTTP contra DVWA](images/13-medusa-dvwa-http-bruteforce.png)

### Validação na Aplicação Web
A autenticação foi testada na página de login e confirmada com o acesso ao painel principal do **Damn Vulnerable Web App** (`dvwa/index.php`).

![Tentativa de login no formulário DVWA](images/14-dvwa-admin-login-attempt.png)
![Acesso ao painel principal do DVWA](images/15-dvwa-authenticated-dashboard.png)

---

## 5. Cenário 3: Enumeração de Usuários e Password Spraying em SMB

### Enumeração SMB com `enum4linux`

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

A enumeração levantou o `WORKGROUP`, nomes NetBIOS ativos (`METASPLOITABLE`), contas locais (`user`, `msfadmin`, `root`, `service`, entre outras), RIDs de usuários/grupos e compartilhamentos (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`).

![Início do enum4linux e identificação do WORKGROUP](images/16-enum4linux-start-workgroup.png)
![Listagem de usuários enumerados via enum4linux](images/17-enum4linux-users-list.png)
![Contas adicionais e mapeamento de usuários com RIDs](images/18-enum4linux-users-rid.png)
![Enumeração de compartilhamentos SMB e política de senhas](images/19-enum4linux-shares-policy.png)

### Preparação das Wordlists para Password Spraying
Com base nas contas enumeradas, criaram-se as listas `smb_users.txt` e `senhas_spray.txt`:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

![Criação da wordlist smb_users.txt após enumeração SMB](images/20-enum4linux-smb-users-wordlist.png)
![Criação da wordlist senhas_spray.txt para password spraying](images/21-smb-spray-wordlist-creation.png)

### Execução do Password Spraying com Medusa (`-M smbnt`)

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

* **Resultado obtido:** `ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN - Access Allowed)]`

![Comando Medusa de password spraying SMBNT](images/22-medusa-smbnt-spray-command.png)
![Sucesso no password spraying SMBNT com Medusa](images/23-medusa-smbnt-spray-success.png)

### Validação de Acesso SMB com `smbclient`
Após uma tentativa inicial com falha (`NT_STATUS_LOGON_FAILURE`), a conexão foi validada com `smbclient -L //192.168.56.101 -U msfadmin` usando `msfadmin`, listando os compartilhamentos disponíveis (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`).

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

![Validação de acesso e listagem de compartilhamentos via smbclient](images/24-smbclient-validation-shares.png)

---

## 6. Recomendações de Mitigação

* **Política de senhas e autenticação:** Eliminar credenciais padrão e senhas fracas ou previsíveis, exigir comprimento e complexidade adequados e utilizar autenticação multifator ou chaves sempre que suportado.
* **Proteção contra força bruta e *password spraying*:** Aplicar bloqueio temporário/progressivo de contas, limitação de taxa (*rate limiting*) em aplicações web e serviços de rede, e monitorar logs de autenticação em busca de picos de falhas.
* **Endurecimento de serviços e rede:** Restringir portas e serviços via firewall apenas a redes e hosts autorizados, desativar protocolos inseguros ou sem criptografia quando possível, limitar a enumeração anônima/excessiva no SMB e manter sistemas e aplicações atualizados.
* **Segurança em aplicações web e isolamento de laboratório:** Manter máquinas vulneráveis isoladas de redes externas, elevar o nível de segurança do DVWA em laboratório para testar controles defensivos e adotar proteções de sessão e anti-automação em formulários de login.
