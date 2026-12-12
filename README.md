# Relatório de Pentest: Simulação de Teste de Força Bruta no Serviço FTP

**Curso:** Cibersegurança — DIO em parceria com Santander  
**Autor:** Jayson Pinheiro  
**Ambiente:** Laboratório virtual controlado  
**Máquina de análise:** Kali Linux  
**Máquina de destino:** Metasploitable  
**Ferramentas:** Oracle VirtualBox, Nmap, Medusa e pacote `wordlists`  
**Serviço analisado:** FTP (File Transfer Protocol)

> [!IMPORTANT]
> Este projeto tem finalidade exclusivamente educacional. Todos os testes devem ser realizados somente em máquinas próprias, laboratórios isolados ou sistemas para os quais exista autorização expressa. Não utilize estas técnicas contra sistemas de terceiros.

---

## 📑 Sumário

1. [Introdução](#1-introdução)
2. [Preparação do ambiente](#2-preparação-do-ambiente)
3. [Configuração da rede](#3-configuração-da-rede)
4. [Identificação dos dispositivos e conectividade](#4-identificação-dos-dispositivos-e-conectividade)
5. [Reconhecimento e enumeração com Nmap](#5-reconhecimento-e-enumeração-com-nmap)
6. [Conceito de ataque de força bruta](#6-conceito-de-ataque-de-força-bruta)
7. [Wordlists e autenticação](#7-wordlists-e-autenticação)
8. [Ferramenta Medusa](#8-ferramenta-medusa)
9. [Resultados, prevenção e conclusão](#9-resultados-prevenção-e-conclusão)

---

## 1. Introdução

Meu nome é **Jayson Pinheiro** e sou iniciante na área de Segurança da Informação. Sempre tive interesse pelo universo da tecnologia e, principalmente, pela Cibersegurança. Atualmente, estou dando meus primeiros passos nessa jornada, buscando conhecimento, desenvolvendo habilidades e colocando em prática aquilo que venho aprendendo.

Este README documenta um laboratório prático de **Pentest (Teste de Invasão)**, desenvolvido como parte dos estudos do curso de Cibersegurança promovido pela **DIO em parceria com o Santander**.

O objetivo principal foi compreender, em um ambiente controlado, como funciona um teste de força bruta direcionado ao serviço FTP, utilizando ferramentas disponíveis no Kali Linux.

Durante o exercício, foram realizadas etapas de preparação do ambiente virtual, configuração de rede, identificação de dispositivos, reconhecimento de serviços, enumeração de portas e avaliação controlada da autenticação.

O propósito deste documento também é compartilhar meu aprendizado com outras pessoas que estão começando na área e demonstrar como ferramentas de segurança podem auxiliar na identificação de configurações frágeis.

## 2. Preparação do ambiente

Para realizar os testes, foi preparado um ambiente virtual com o **Oracle VirtualBox**, software que permite executar máquinas virtuais no computador.

As máquinas utilizadas foram:

| Máquina | Função no laboratório |
|---|---|
| Kali Linux | Sistema utilizado para reconhecimento e auditoria de segurança |
| Metasploitable | Sistema intencionalmente vulnerável, destinado a estudos e testes |

### 2.1. Downloads

- **Oracle VirtualBox:** https://www.virtualbox.org/wiki/Downloads
- **Kali Linux:** https://www.kali.org/get-kali/#kali-virtual-machines
- **Metasploitable:** https://sourceforge.net/projects/metasploitable/

### 2.2. Instalação

1. Baixe as máquinas virtuais a partir das fontes indicadas.
2. Extraia os arquivos em pastas separadas, quando necessário.
3. Instale o VirtualBox.
4. Importe ou abra as máquinas virtuais no VirtualBox, conforme o formato disponibilizado.
5. Confira se as duas máquinas aparecem na interface do programa.

Credenciais padrão frequentemente utilizadas nas imagens de laboratório:

| Sistema | Usuário | Senha |
|---|---|---|
| Kali Linux | `kali` | `kali` |
| Metasploitable | `msfadmin` | `msfadmin` |

> [!WARNING]
> Essas credenciais são conhecidas e não devem ser mantidas em sistemas reais. Utilize-as apenas no laboratório e altere credenciais padrão em qualquer ambiente de produção.

#### Evidência — Máquinas virtuais em execução no VirtualBox

![Máquinas virtuais em execução no VirtualBox](images/01-virtualbox-manager.png)

#### Evidência — Área de trabalho do Kali Linux

![Área de trabalho do Kali Linux](images/02-kali-desktop.png)

#### Evidência — Tela de inicialização do Metasploitable

![Tela de inicialização do Metasploitable](images/03-metasploitable-boot.png)

## 3. Configuração da rede

É necessário permitir a comunicação entre o Kali Linux e o Metasploitable, mantendo o ambiente de teste isolado da rede física e da Internet sempre que possível.

No VirtualBox:

1. Desligue as máquinas virtuais.
2. Abra as configurações de cada máquina.
3. Acesse **Rede → Adaptador 1**.
4. Configure ambas na mesma rede virtual.

Para este tipo de laboratório, prefira:

- **Rede interna (Internal Network):** permite a comunicação entre máquinas virtuais conectadas à mesma rede interna.
- **Adaptador somente para hospedeiro (Host-Only):** permite a comunicação entre o computador hospedeiro e as máquinas virtuais, conforme a configuração.

O modo **Bridge (Placa em Modo Bridge)** conecta a máquina virtual diretamente à rede física e pode expor o Metasploitable a outros dispositivos. Por isso, não é recomendado para este laboratório.

#### Evidência — Configuração do adaptador de rede (Host-Only)

![Configuração do adaptador de rede Host-Only](images/04-rede-config-geral.png)

#### Evidência — Detalhe da configuração de rede

![Detalhe da configuração de rede](images/05-rede-config-detalhe.png)

## 4. Identificação dos dispositivos e conectividade

Com as máquinas inicializadas, é necessário identificar os endereços IP utilizados por cada uma.

### 4.1. Identificando o IP do Kali Linux

No terminal do Kali Linux, execute:

```bash
ip a
```

Também é possível utilizar:

```bash
ip addr
```

Procure a informação `inet` na interface de rede ativa. Desconsidere o endereço de loopback `127.0.0.1`.

#### Evidência — Saída do comando ifconfig no Kali Linux

![Saída do comando ifconfig no Kali Linux](images/06-ifconfig-kali.png)

### 4.2. Identificando o IP do Metasploitable

No terminal do Metasploitable, execute:

```bash
ifconfig
```

Se o comando não estiver disponível, tente:

```bash
ip a
```

Anote o endereço IP apresentado.

#### Evidência — Saída do comando ifconfig no Metasploitable

![Saída do comando ifconfig no Metasploitable](images/07-ifconfig-metasploitable.png)

### 4.3. Testando a conectividade

No Kali Linux, teste a comunicação com o endereço IP do Metasploitable:

```bash
ping -c 3 IP_DA_MAQUINA_DESTINO
```

Substitua `IP_DA_MAQUINA_DESTINO` pelo endereço real identificado no laboratório.

O parâmetro `-c 3` envia três pacotes. Se houver respostas, existe conectividade IP entre as máquinas. A ausência de resposta não significa necessariamente que o dispositivo esteja desligado, pois o tráfego ICMP pode estar bloqueado.

#### Evidência — Teste de conectividade com ping

![Teste de conectividade com ping](images/08-ping-teste.png)

## 5. Reconhecimento e enumeração com Nmap

Após confirmar a conectividade, inicia-se o reconhecimento. O objetivo é identificar portas abertas, serviços disponíveis e informações que ajudem a compreender a superfície de exposição do sistema.

O **Nmap (Network Mapper)** é uma ferramenta utilizada para realizar varreduras de rede e identificar dispositivos, portas e serviços.

### 5.1. Varredura de portas e identificação de serviços

Em um ambiente autorizado, execute:

```bash
nmap -sS -sV -p 21,22,25,80,443 -T5 IP_DA_MAQUINA_DESTINO
```

Significado dos parâmetros:

| Parâmetro | Finalidade |
|---|---|
| `-sS` | Realiza uma varredura TCP SYN |
| `-sV` | Tenta identificar versões dos serviços |
| `-p` | Define as portas que serão analisadas |
| `21,22,25,80,443` | Portas selecionadas para a análise |
| `-T5` | Utiliza um perfil de temporização muito agressivo |
| `IP_DA_MAQUINA_DESTINO` | Endereço do sistema analisado |

Em ambientes mais sensíveis, utilize uma temporização mais moderada.

#### Evidência — Resultado da varredura com Nmap

![Resultado da varredura com Nmap](images/09-nmap-scan.png)

### 5.2. Serviços identificados

| Porta | Serviço | Finalidade |
|---|---|---|
| 21 | FTP | Transferência de arquivos |
| 22 | SSH | Acesso remoto seguro |
| 25 | SMTP | Envio de e-mails |
| 80 | HTTP | Comunicação web |
| 443 | HTTPS | Comunicação web criptografada |

A identificação de uma porta aberta não significa, por si só, que exista uma vulnerabilidade. Ela indica que há um serviço disponível para análise.

Neste laboratório, o foco é o serviço **FTP**, normalmente associado à porta 21.

## 6. Conceito de ataque de força bruta

Um ataque de força bruta consiste em testar repetidamente possíveis combinações de credenciais para tentar obter acesso a um serviço.

Em uma auditoria autorizada, esse tipo de teste pode ajudar a avaliar a resistência das senhas e dos mecanismos de autenticação.

De maneira simplificada, o processo pode ser dividido em três etapas:

1. **Preparação:** seleção de listas de possíveis nomes de usuários e senhas.
2. **Tentativas de autenticação:** uma ferramenta realiza tentativas controladas no serviço avaliado.
3. **Análise dos resultados:** os resultados são examinados para identificar credenciais aceitas ou rejeitadas.

### 6.1. Riscos

Quando contas utilizam senhas fracas ou não existem controles contra tentativas repetidas, esse tipo de ataque pode contribuir para:

- Descoberta de senhas fracas ou previsíveis.
- Acesso não autorizado a sistemas.
- Exposição de arquivos e informações.
- Comprometimento de contas e serviços.
- Uso indevido de recursos dentro de uma rede.

Medidas como senhas fortes, limitação de tentativas, monitoramento e autenticação multifator ajudam a reduzir esses riscos.

## 7. Wordlists e autenticação

Uma **Wordlist** é uma lista de palavras, nomes de usuários ou possíveis senhas que pode ser utilizada em testes de autenticação.

Em auditorias autorizadas, essas listas servem como base para avaliar se as credenciais utilizadas são previsíveis ou fracas.

### 7.1. Instalando o pacote oficial `wordlists`

Em vez de criar listas manualmente, podemos utilizar o pacote oficial `wordlists`, disponibilizado nos repositórios do Kali Linux.

No terminal, execute:

```bash
sudo apt update && sudo apt install wordlists
```

Esse procedimento atualiza a lista de pacotes disponíveis e instala o pacote `wordlists`.

Após a instalação, as listas ficam disponíveis no diretório:

```text
/usr/share/wordlists
```

### 7.2. Localizando e preparando a Wordlist RockYou

Entre os arquivos disponibilizados, podemos encontrar a conhecida lista `rockyou.txt`, frequentemente utilizada em laboratórios educacionais e exercícios de auditoria de senhas.

Dependendo da versão e da instalação, o arquivo poderá estar compactado como `rockyou.txt.gz`.

Para verificar os arquivos disponíveis, execute:

```bash
ls -lh /usr/share/wordlists
```

Caso a lista esteja compactada, ela pode ser descompactada preservando o arquivo original:

```bash
sudo gzip -dk /usr/share/wordlists/rockyou.txt.gz
```

O parâmetro `-d` realiza a descompactação e `-k` mantém o arquivo compactado.

Após o procedimento, o arquivo `rockyou.txt` estará disponível para uso em atividades autorizadas.

#### Evidência — Listagem dos arquivos em /usr/share/wordlists

![Listagem dos arquivos em /usr/share/wordlists](images/10-wordlists-listagem.png)

#### Evidência — Conteúdo da wordlist RockYou

![Conteúdo da wordlist RockYou](images/11-rockyou-conteudo.png)

> [!NOTE]
> A RockYou é uma lista de senhas, não uma lista de nomes de usuários. Portanto, ela pode ser utilizada como lista de senhas em um teste autorizado, mas não substitui uma lista de usuários. O tamanho pode variar conforme a versão distribuída.

## 8. Ferramenta Medusa

O **Medusa** é uma ferramenta de auditoria de autenticação utilizada para testar combinações de credenciais em diferentes serviços de rede.

Ela auxilia na avaliação da resistência dos mecanismos de autenticação e na identificação de problemas relacionados ao uso de senhas fracas.

Neste exercício, o módulo FTP foi selecionado para avaliar o serviço identificado durante a etapa de reconhecimento.

### 8.1. Preparando o teste

Antes de qualquer teste, confirme:

- O endereço IP corresponde à máquina de laboratório.
- O serviço FTP está disponível.
- Os arquivos de lista necessários estão preparados.
- Existe autorização para realizar as tentativas.
- O ambiente está isolado e sob controle.

### 8.2. Execução e registro

O Medusa oferece parâmetros para indicar o host, os arquivos de credenciais, o módulo de serviço e o nível de concorrência.

O teste deve permanecer restrito ao laboratório autorizado. A execução de tentativas contra sistemas de terceiros sem autorização pode causar bloqueios, indisponibilidade e acesso indevido.

Registre a execução realizada no ambiente de laboratório e inclua uma captura de tela que demonstre o resultado, ocultando senhas e outros dados sensíveis antes de compartilhar o documento.

#### Evidência — Execução do comando Medusa

![Execução do comando Medusa](images/12-medusa-execucao.png)

> [!WARNING]
> Uma lista extensa pode gerar muitas tentativas. Em laboratório, utilize escopo limitado, controle a taxa de requisições e interrompa o teste caso haja impacto inesperado.

## 9. Resultados, prevenção e conclusão

### 9.1. Análise dos resultados

Conforme observado nas capturas de tela registradas durante o procedimento, foram identificadas **três combinações de usuários e senhas aceitas pelo serviço FTP** da máquina de destino.

Esse resultado demonstra, na prática, como credenciais frágeis podem representar um risco à segurança de serviços disponibilizados em uma rede.

**Evidências do laboratório:**

#### Evidência 1 — Log do Medusa com a primeira credencial identificada

![Log do Medusa com a primeira credencial identificada](images/13-medusa-resultado-1.png)

#### Evidência 2 — Log do Medusa com as credenciais adicionais identificadas

![Log do Medusa com as credenciais adicionais identificadas](images/14-medusa-resultado-2.png)

#### Evidência 3 — Verificação manual das credenciais via FTP

![Verificação manual das credenciais via FTP](images/15-ftp-verificacao-manual.png)

> [!CAUTION]
> Antes de publicar as imagens, oculte senhas, tokens e quaisquer credenciais. Mesmo em um laboratório, evite divulgar combinações de autenticação.

### 9.2. Riscos identificados e medidas preventivas

O exercício demonstrou a importância de utilizar senhas fortes e implementar mecanismos adequados de proteção nos serviços de autenticação.

Entre as principais medidas preventivas, destacam-se:

- Utilizar senhas fortes, longas e exclusivas.
- Remover ou alterar credenciais padrão.
- Implementar limitação de tentativas e bloqueio progressivo, quando apropriado.
- Monitorar registros de acesso e tentativas malsucedidas.
- Restringir o acesso aos serviços conforme a necessidade.
- Evitar a exposição desnecessária do FTP.
- Preferir protocolos seguros de transferência, como SFTP ou FTPS, conforme os requisitos do ambiente.

### 9.3. Considerações finais

Chegamos ao final deste laboratório prático!

Este projeto representou mais um passo importante na minha jornada de aprendizado na área de Cibersegurança. Embora eu ainda esteja no início dessa caminhada, procurei desenvolver cada etapa com dedicação, curiosidade e vontade de aprender.

Meu objetivo ao elaborar este README não foi apenas registrar os procedimentos realizados, mas também compartilhar meus conhecimentos, mesmo que ainda sejam básicos, com outras pessoas que estejam começando ou que tenham interesse em conhecer melhor o universo da Segurança da Informação.

Nesta etapa, foi realizado um teste de força bruta com a ferramenta **Medusa**, direcionado ao serviço **FTP**, em um ambiente virtual controlado. O objetivo foi demonstrar como esse tipo de técnica pode identificar credenciais válidas e evidenciar possíveis fragilidades nos mecanismos de autenticação.

Acredito que compartilhar conhecimento é uma das melhores formas de aprender, evoluir e contribuir com a comunidade.

Agradeço à **DIO e ao Santander** pela oportunidade de participar dessa experiência e ampliar meus conhecimentos.

A todos que acompanharam este relatório até aqui, meu muito obrigado!

**Estudar, praticar, compartilhar e evoluir. Esse é o caminho!**

---

**Autor:** Jayson Pinheiro  
**Projeto:** Laboratório de Pentest — Simulação de teste de força bruta FTP  
**Instituição:** DIO em parceria com Santander

*Este documento possui finalidade exclusivamente educacional. Todas as atividades descritas devem ser realizadas em ambientes controlados e devidamente autorizados.*
