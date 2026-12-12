# Resumo — Relatório de Pentest: Força Bruta no Serviço FTP

**Autor:** Jayson Pinheiro
**Curso:** Cibersegurança — DIO em parceria com Santander
**Tema:** Teste de força bruta contra o serviço FTP em ambiente virtual controlado

## Objetivo

Demonstrar, em laboratório isolado, como um ataque de força bruta explora credenciais fracas em um serviço FTP, usando ferramentas padrão do Kali Linux contra uma máquina intencionalmente vulnerável (Metasploitable).

## Ambiente e ferramentas

| Item | Detalhe |
|---|---|
| Virtualização | Oracle VirtualBox |
| Máquina atacante | Kali Linux |
| Máquina alvo | Metasploitable (vulnerável por design) |
| Rede | Adaptador Host-Only (isolada da rede física/Internet) |
| Ferramentas | Nmap (reconhecimento), Medusa (força bruta), wordlist `rockyou.txt` |
| Serviço-alvo | FTP (porta 21) |

## Metodologia (passo a passo)

1. **Preparação:** download e instalação das VMs (Kali Linux e Metasploitable) no VirtualBox.
2. **Configuração de rede:** adaptador Host-Only configurado nas duas VMs para permitir comunicação entre elas sem expor o Metasploitable à rede física.
3. **Identificação e conectividade:** IPs obtidos via `ifconfig`/`ip a` em cada máquina; conectividade confirmada com `ping -c 3`.
4. **Reconhecimento com Nmap:** varredura `nmap -sS -sV -p 21,22,25,80,443 -T5` revelou 4 portas abertas — destaque para a porta 21/FTP (vsftpd 2.3.4).
5. **Preparação da wordlist:** uso do pacote oficial `wordlists` do Kali e da lista `rockyou.txt` (`/usr/share/wordlists`) como base de senhas.
6. **Ataque de força bruta com Medusa:** execução do módulo FTP do Medusa contra o IP do Metasploitable, testando combinações de usuário/senha.
7. **Validação manual:** login manual via `ftp` confirmando o acesso com as credenciais identificadas.

## Resultados

- Foram identificadas **3 combinações válidas de usuário/senha** aceitas pelo serviço FTP do Metasploitable.
- As credenciais encontradas foram confirmadas manualmente via cliente FTP, validando que o acesso de fato é concedido.
- O resultado evidencia, na prática, como contas com senhas fracas ou previsíveis tornam o serviço vulnerável a esse tipo de ataque.

## Riscos identificados

- Senhas fracas/previsíveis permitindo acesso não autorizado.
- Ausência de limitação de tentativas (sem bloqueio após falhas repetidas).
- Exposição desnecessária de um serviço FTP sem criptografia.

## Medidas de prevenção recomendadas

- Senhas fortes, longas e exclusivas; eliminar credenciais padrão.
- Limitação de tentativas e bloqueio progressivo de contas.
- Monitoramento de logs de acesso e tentativas malsucedidas.
- Restringir a exposição do FTP; preferir SFTP ou FTPS quando possível.

## Conclusão

O laboratório cumpriu seu propósito educacional: mostrou, de ponta a ponta (reconhecimento → ataque → validação), como um teste de força bruta autorizado revela falhas de autenticação, reforçando a importância de boas práticas de segurança em serviços de rede. O autor destaca que o projeto faz parte de sua jornada de aprendizado em Cibersegurança no curso DIO/Santander.

> **Nota:** todo o teste foi realizado em ambiente isolado e autorizado (laboratório próprio); a técnica não deve ser aplicada contra sistemas de terceiros sem autorização expressa.
