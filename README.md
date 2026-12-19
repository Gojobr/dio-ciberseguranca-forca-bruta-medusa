# dio-ciberseguranca-forca-bruta-medusa
Repositório criado para documentar os laboratórios práticos e medidas de defesa do Bootcamp Santander Cibersegurança (DIO).
# Desafio de Projeto: Simulação de Ataques de Força Bruta e Enumeração SMB

Repositório desenvolvido para documentar os laboratórios práticos do módulo de ataques e testes de intrusão do **Bootcamp Santander Cibersegurança (DIO)**.

---

## Objetivo do Laboratório
Compreender na prática como ocorrem ataques automatizados contra serviços de autenticação mal configurados em um ambiente controlado (**Kali Linux** + **Metasploitable 2**), além de identificar medidas de mitigação e defesa corporativa.

---

## Ferramentas e Ambiente Utilizados
* **Kali Linux:** Sistema operacional utilizado para execução dos testes de intrusão.
* **Metasploitable 2:** Máquina virtual intencionalmente vulnerável para simulações em rede local.
* **Medusa:** Ferramenta modular para execução paralela de força bruta em serviços de rede.
* **Hydra / Ncrack / John the Ripper / WPScan / Patator:** Ferramentas complementares exploradas para auditoria de senhas e aplicações web.
* **Smbclient:** Cliente de linha de comando para enumeração e validação de acesso a compartilhamentos SMB/CIFS.

---

## Etapas Executadas no Laboratório

### 1. Conceitos e Preparação de Wordlists
* Diferenciação entre **Brute Force** (múltiplas senhas para um usuário), **Password Spraying** (uma senha comum testada contra vários usuários para evitar bloqueio de conta) e **Credential Stuffing** (uso de credenciais vazadas).
* Criação de listas personalizadas de usuários (`users.txt`) e senhas comuns (`passwords.txt`).

### 2. Ataque de Força Bruta com Medusa
Simulação de tentativa automatizada de login contra serviços expostos na máquina alvo:
```bash
medusa -h <IP_METASPLOITABLE> -U users.txt -P passwords.txt -M ftp
```
*(Também aplicável a serviços como SSH, Telnet e formulários HTTP, respeitando limites de threads para evitar instabilidade no ambiente alvo).*

### 3. Enumeração SMB e Password Spraying
Identificação de compartilhamentos de rede mal configurados e validação de credenciais via protocolo SMB:
```bash
smbclient -L //<IP_METASPLOITABLE> -N
smbclient //<IP_METASPLOITABLE>/tmp -U <USUARIO>
```

---

## Medidas de Mitigação e Defesa
Para proteger ambientes corporativos contra os cenários simulados:
1. **Política de Bloqueio de Conta (Account Lockout):** Limitar o número de tentativas falhas consecutivas e aplicar atraso progressivo (*rate limiting*).
2. **Autenticação Multifator (MFA):** Impede o acesso mesmo que a senha seja comprometida via *Password Spraying*.
3. **Política de Senhas Fortes:** Exigir complexidade mínima e bloquear senhas padrão ou presentes em *wordlists* públicas.
4. **Hardening de Serviços (SMB/FTP):** Desativar acesso anônimo (*null sessions*), restringir permissões de compartilhamento e segmentar a rede via firewall.
5. **Monitoramento e SIEM:** Configurar alertas para picos anormais de falhas de autenticação nos logs do sistema.

