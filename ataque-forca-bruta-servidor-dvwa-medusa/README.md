# Ataque de Força Bruta Aplicado a Servidor HTTP — DVWA

```bash
medusa -h 192.168.56.101 -U user.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  'FAIL=login failed' -t 6
```

## 1. Levantamento inicial de informações

Antes de iniciar qualquer Pentest, precisamos reunir algumas informações essenciais que nos permitirão avançar com segurança no projeto. Verifique se você já possui:

- **a.** Quais serviços estão rodando, suas respectivas versões, qual sistema operacional está no servidor alvo, quais portas estão abertas, etc.
- **b.** Qual será o primeiro comando a ser executado.
- **c.** Se você já possui as ferramentas necessárias.
- **d.** Se o seu ambiente está configurado corretamente.
- **e.** Agora vamos entrar de fato no Pentest: o alvo é uma aplicação web que roda o sistema DVWA.

## 2. Teste de conectividade

Com o Kali Linux aberto, vamos fazer o básico antes de qualquer tomada de decisão: um `ping` no alvo, para confirmar se ele está nos respondendo.

```bash
ping <IP_DO_ALVO>
```

## 3. Validação da conexão

Se tudo estiver certo, seguimos em frente. A seguir, apresento um resumo claro e objetivo de como esse ataque de força bruta funciona, para ajudar quem ainda tem dúvidas sobre como começar na área de Cybersecurity e Tecnologia da Informação.

## 4. Confirmando o acesso ao alvo

Com o retorno positivo do `ping`, confirmamos que a conexão foi bem-sucedida: a internet está funcionando e o alvo está acessível, seja na mesma rede local ou pela internet. A partir daqui, damos início ao pentest na aplicação web.

## 5. Acessando a aplicação DVWA

Abra o navegador e acesse o endereço do alvo:

```
192.168.56.101/dvwa/login.php
```

Pressione **Enter**. Isso abrirá a página de login do DVWA, onde realizaremos nosso teste de intrusão.

![Página de login do DVWA](images/logindvwa1.png)

## 6. Capturando a requisição de login

No formulário de login, digite qualquer usuário e senha para tentar o acesso. Como esperado, o login falhará e aparecerá a mensagem **"Login failed"**.

![Tentativa de login falhando](images/loginqvwa2.png)

Em seguida:

1. Pressione **F12** para abrir as Ferramentas do Desenvolvedor.
2. Clique na aba **Network**.
3. Você verá as requisições HTTP, incluindo **GET** e **POST**. Procure pela requisição **POST**.
4. Ao clicar nela, uma nova aba de detalhes será exibida, contendo: **Headers, Cookies, Request, Response e Timing**.
5. Clique em **Request** (ou na seção de dados do formulário) para visualizar os dados enviados no login.
6. Localize a opção **"Form Data" / "Raw"**, clique nela e copie o **Request Payload**.

![Ferramentas do Desenvolvedor (F12) - aba Network, Form data](images/ferramenta-desenvolvedor-f12-3.png)

![Request Payload em modo Raw](images/parte-form-payload4.png)

## 7. Executando o ataque com o Medusa

Agora, execute o seguinte comando no terminal do Kali:

```bash
medusa -h 192.168.56.101 -U user.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login=Login' \
  'FAIL=login failed' -t 6
```

**Explicação dos parâmetros:**

| Parâmetro | Descrição |
|---|---|
| `-h` | IP do host alvo. |
| `-U` | Caminho do arquivo com a lista de usuários. |
| `-P` | Caminho do arquivo com a lista de senhas. |
| `-M http` | Define o módulo de ataque como HTTP. |
| `-m PAGE:` | Define a página de login a ser atacada. |
| `-m FORM:` | Define os dados do formulário (capturados no passo 6), com `^USER^` e `^PASS^` sendo substituídos automaticamente pelas listas. |
| `'FAIL=...'` | Define a string que indica uma tentativa de login mal-sucedida. |
| `-t 6` | Define o número de threads (conexões simultâneas) usadas no ataque. |

> **Observação:** o trecho `FORM:` é exatamente onde você deve colar o Request Payload copiado do navegador no passo 6.

## 8. Resultado

Ao final, o Medusa exibirá as informações da busca, indicando se conseguiu localizar uma combinação válida de usuário e senha.

![Resultado do Medusa com as credenciais encontradas](images/resultado-mudesa-com-as-credencias5.png)
