# Ataque em Cadeia: Enumeração SMB e Password Spraying

Laboratório prático de pentest contra uma máquina **Metasploitable** (vulnerável de propósito, para fins educacionais), usando **Kali Linux** como atacante. O objetivo é demonstrar, passo a passo, como a enumeração SMB pode alimentar um ataque de *password spraying* até a obtenção de credenciais válidas.

> ⚠️ Laboratório isolado, com máquina vulnerável criada especificamente para estudo. Essas técnicas só devem ser usadas em ambientes próprios ou com autorização explícita.

## Alvo

- **Atacante:** Kali Linux
- **Alvo:** Metasploitable — `192.168.56.101`

## Sobre o Enum4linux

**Enum4linux** é uma ferramenta de linha de comando escrita em Perl, utilizada para enumerar informações de sistemas Windows e servidores Samba através dos protocolos **SMB**, **NetBIOS** e **RPC**. Amplamente empregada em testes de invasão (pentest) e auditorias de segurança, ela funciona como uma interface automatizada (*wrapper*) que combina utilitários nativos do pacote Samba (`smbclient`, `rpcclient`, `net` e `nmblookup`).

Antes de qualquer ataque, é fundamental levantar informações do alvo (IP, portas, serviços etc.). Com essas informações em mãos, começamos a jornada.

---

## 1. Testando conectividade com o alvo

Com o terminal aberto no Kali, confirmamos que o alvo está vivo na rede:

```bash
ping -c 3 192.168.56.101
```

![Teste de ping](images/01-ping-teste.png)

---

## 2. Enumeração SMB com Enum4linux

Rodamos o enum4linux contra o alvo, usando o parâmetro `tee` para guardar toda a saída em um arquivo de texto (`enum4linux_output.txt`), permitindo analisar as informações com calma depois:

```bash
enum4linux -a 192.168.56.101 | tee enum4linux_output.txt
```

![Início do enum4linux](images/02-enum4linux-inicio.png)

### Analisando a saída com `less`

Depois de rodar o scan, revisamos o conteúdo salvo:

```bash
less enum4linux_output.txt
```

É aqui que aparecem muitas informações interessantes sobre o alvo: domínio/workgroup, usuários, SID, política de senha e compartilhamentos.

![SID e informações do sistema](images/03-enum4linux-sid-os-usuarios.png)

- **SO identificado:** `METASPLOITABLE Wk Sv PrQ Unx NT SNT metasploitable server (Samba 3.0.20-Debian)`
- **Domain SID:** `(NULL SID)` — não é possível determinar se o host faz parte de domínio ou workgroup.

### Usuários enumerados

![Lista de usuários (parte 1)](images/04-enum4linux-lista-usuarios-1.png)

![Lista de usuários (parte 2)](images/05-enum4linux-lista-usuarios-2.png)

Entre as contas: `root`, `msfadmin`, `postgres`, `mysql`, `backup`, `proftpd`, `service`, `telnetd`, entre outras.

### Compartilhamentos (shares)

![Compartilhamentos SMB](images/06-enum4linux-shares.png)

| Share  | Tipo | Comentário                        |
|--------|------|------------------------------------|
| print$ | Disk | Printer Drivers                    |
| tmp    | Disk | oh noes!                           |
| opt    | Disk | —                                   |
| IPC$   | IPC  | IPC Service (Samba 3.0.20-Debian)  |
| ADMIN$ | IPC  | IPC Service (Samba 3.0.20-Debian)  |

### Política de senhas

![Política de senhas](images/07-enum4linux-politica-senha.png)

- **Complexidade:** Desabilitada
- **Tamanho mínimo:** baixo / não aplicado
- **Bloqueio de conta:** Não configurado

Uma política de senha fraca como essa é o que torna o ataque de *password spraying* viável.

### Grupos e RID cycling

![Grupos e RID cycling](images/08-enum4linux-grupos-rid.png)

![RID cycling completo](images/09-enum4linux-rid-completo.png)

O RID cycling varre a faixa de RIDs e revela a lista completa de usuários e grupos — essa informação é ouro para montar uma wordlist de usuários.

---

## 3. Criando wordlists simples

Depois de analisar bem o arquivo, chegou a hora de criar uma wordlist simples, só para demonstrar como funciona esse tipo de ataque no protocolo **SMB** — protocolo usado em redes de computadores, muito comum em Windows e Linux, para compartilhar arquivos, impressoras e pastas entre dispositivos na mesma rede.

![Criação das wordlists](images/10-criacao-wordlists.png)

**Wordlist de usuários** (o parâmetro `echo -e` cria 3 usuários simples):

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

**Wordlist de senhas:**

```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

---

## 4. Password Spraying com Medusa

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

![Início do ataque com medusa](images/13-medusa-inicio.png)

> **Observação da prática:** com a wordlist simples criada acima (`smb_users.txt` + `senhas_spray.txt`), o Medusa **não** encontrou nenhuma credencial válida. Foi necessário usar uma wordlist mais robusta (gerada com ajuda de IA) para conseguir quebrar o acesso — o que mostra, na prática, como a qualidade e abrangência da wordlist é determinante no sucesso de um ataque de *password spraying*.

### Credencial encontrada

Prestando atenção na saída do medusa, aparece um usuário e senha com acesso habilitado:

![Credencial encontrada com sucesso](images/14-medusa-sucesso.png)

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin
[SUCCESS (ADMIN$ - Access Allowed)]
```

---

## 5. Validando o acesso com smbclient

Por fim, testamos se as credenciais informadas pelo medusa realmente funcionam:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

Ao dar ENTER, o sistema pede a senha — digitamos a credencial informada pelo medusa (`msfadmin`).

![Listagem de shares via smbclient](images/11-smbclient-shares-1.png)

![Listagem de shares via smbclient (confirmação)](images/12-smbclient-shares-2.png)

O acesso é autorizado, e um novo share aparece: **`msfadmin`** (Disk — *Home Directories*), não visível na enumeração anônima anterior. ✅

---

## Resumo do ataque em cadeia

1. **Reconhecimento** — `ping` confirma que o alvo está ativo.
2. **Enumeração SMB** — `enum4linux` revela usuários, shares, política de senha fraca e grupos.
3. **Construção de wordlists** — usuários e senhas a partir dos dados coletados (e, quando necessário, listas mais completas).
4. **Password Spraying** — `medusa` testa as combinações e encontra `msfadmin:msfadmin`.
5. **Validação** — `smbclient` confirma o acesso com a credencial encontrada.

## Ferramentas utilizadas

- `ping`
- `enum4linux`
- `medusa`
- `smbclient`

---

Muito obrigado!
