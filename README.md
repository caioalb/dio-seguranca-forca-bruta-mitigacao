# dio-seguranca-forca-bruta-mitigacao
Estudo de caso e documentação sobre auditoria de credenciais, protocolos vulneráveis e medidas de mitigação (Bootcamp Santander Cyber - DIO).

 Estudo de Caso: Auditoria de Credenciais e Mitigação (Kali Linux & Medusa)

Projeto desenvolvido para o bootcamp **Santander Cyber do Zero à Prática (DIO)**. Devido a limitações locais de armazenamento, este repositório foca na consolidação objetiva dos conceitos teóricos, análise de protocolos vulneráveis e boas práticas de defesa abordadas nas aulas.

---

# Conceitos-Chave Abordados

* **Brute Force (Força Bruta):** Tentativa sistemática de múltiplas combinações de senhas para um único usuário utilizando listas (*wordlists*).
* **Password Spraying:** Técnica que testa **uma única senha comum** contra **vários usuários diferentes**, evitando o bloqueio automático de contas (*Account Lockout*).
* **Enumeração de Usuários:** Coleta prévia de nomes de contas válidas em serviços expostos antes de iniciar testes de autenticação.

--

# Vetores e Vulnerabilidades Estudadas

1. **FTP (Porta 21):** Protocolo antigo que trafega credenciais em texto claro e, por padrão, não limita tentativas seguidas de login.
2. **Formulários Web / DVWA (Porta 80):** Páginas de autenticação vulneráveis à automação por falta de *Rate Limiting*, CAPTCHA ou tokens de sessão.
3. **SMB (Portas 139/445):** Compartilhamento de rede suscetível à enumeração anônima e *Password Spraying* quando mal configurado.

-

##  Medidas de Prevenção (Hardening)

Para mitigar os riscos estudados em ambientes reais:

* **MFA (Autenticação Multifator):** Principal barreira contra vazamento ou descoberta de senhas.
* **Bloqueio e Limitação (Rate Limiting / Fail2Ban):** Bloquear temporariamente o IP após um número baixo de tentativas falhas.
* **Substituição de Protocolos Legados:** Trocar **FTP** por **SFTP** e desativar o **SMBv1**.
* **Política de Senhas:** Exigir senhas longas e únicas para neutralizar *wordlists* comuns e *Password Spraying*.


# Reflexão de Aprendizado
Compreender como ferramentas de auditoria automatizam testes de autenticação deixa claro que senhas complexas isoladas não bastam: a defesa eficiente depende de monitoramento de logs, bloqueio de tentativas repetidas e autenticação em dois fatores.


