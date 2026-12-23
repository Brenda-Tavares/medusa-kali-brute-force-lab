# Simulando um Ataque de Força Bruta a Senhas com Medusa e Kali Linux

> Um laboratório controlado de aprendizagem em cibersegurança, com documentação de conceitos de ataques a senhas e práticas defensivas.
> [English](README.md) · [Português](README_PT.md) · [简体中文](README_ZH.md)

**Autora:** [Brenda Tavares](https://github.com/Brenda-Tavares) · **Curso:** programa de cibersegurança da DIO em parceria com a Santander Academy · **Última atualização:** 2026-12-22

Este repositório documenta exercícios práticos realizados em uma formação em cibersegurança. Usando máquinas virtuais Kali Linux e Metasploitable 2 em uma rede de laboratório isolada e autorizada, os exercícios abrangeram descoberta de serviços, testes de autenticação em FTP, um formulário de login do DVWA e enumeração e testes de autenticação em SMB. O projeto é educacional: explica os riscos de credenciais fracas e as medidas que reduzem esses riscos, não ensina a atingir sistemas reais.

> **Autorização e segurança.** Execute exercícios de auditoria de senhas apenas em sistemas próprios ou para os quais você tenha autorização explícita. Mantenha as máquinas virtuais vulneráveis em uma rede host-only isolada, confirme o endereço do alvo antes dos testes e não aplique essas técnicas contra sistemas públicos ou de terceiros.

---

## 1. O problema

Senhas curtas, reutilizadas, previsíveis ou mantidas em seus valores padrão podem deixar um serviço vulnerável a tentativas repetidas de autenticação. Um acerto pode expor dados ou permitir outros acessos. Ataques de força bruta automatizam muitas tentativas; password spraying testa um pequeno número de senhas comuns em várias contas. Ambos demonstram por que a autenticação precisa de proteções além da senha.

A educação em segurança precisa tornar esse risco compreensível sem colocar sistemas ou pessoas em perigo. O desafio é observar a mecânica em um ambiente deliberadamente vulnerável, documentar apenas o que pode ser verificado e relacionar o exercício a medidas eficazes de prevenção.

## 2. Como o laboratório foi concebido

Os exercícios foram realizados nas próprias máquinas virtuais da autora no VirtualBox, usando a rede host-only orientada no desafio:

1. Verificar as interfaces de rede do Kali Linux e do Metasploitable 2 e confirmar o endereço do alvo no laboratório.
2. Verificar a conectividade e inspecionar serviços selecionados no alvo.
3. Usar o Medusa nos exercícios do curso para FTP e DVWA, com listas pequenas e específicas de candidatos.
4. Enumerar informações SMB, testar os candidatos de conta SMB fornecidos no laboratório e verificar o acesso com `smbclient`.
5. Registrar os resultados com cuidado, distinguindo acesso validado de valores apenas observados em uma requisição ou nas anotações.

Todos os testes aqui descritos foram realizados contra o alvo de laboratório `192.168.56.102`, não contra sistemas públicos ou de terceiros. O endereço de loopback `127.0.0.1/8` exibido no Kali corresponde à interface local e não é o alvo.

## 3. A solução

Este projeto documenta exercícios em laboratório controlado; não fornece uma ferramenta de segurança para produção nem um fluxo de ataque pronto para execução. O alvo deliberadamente vulnerável permite estudar como credenciais fracas e tentativas repetidas de autenticação podem expor contas.

O trabalho abrangeu testes de autenticação FTP e validação de acesso pelo cliente, observação de uma requisição de login do DVWA nas ferramentas de rede do navegador e enumeração e testes de autenticação SMB. A captura de tela disponível registra a interface de rede do Metasploitable 2 e seu endereço no laboratório. Ela dá suporte à descrição da configuração de rede, mas não comprova, por si só, o sucesso de uma autenticação específica.

Uma gravação dos exercícios está disponível no [Google Drive](https://drive.google.com/drive/folders/1DR3Z3qh0YfBT88LteLwmYL-iKjKIdKOB?usp=sharing). Os resultados abaixo se limitam ao que foi relatado sobre os exercícios; quando nenhuma saída ou confirmação explícita foi fornecida, o README não presume um resultado.

### Registro dos testes e resultados observados

| Exercício | O que foi feito | O que pode ser afirmado com base nas anotações |
|---|---|---|
| Verificações de rede e serviços | Verificação de conectividade e detecção de versões dos serviços nas portas 21, 22, 80, 445 e 139 de `192.168.56.102` | As verificações foram realizadas; a saída não foi fornecida, portanto não se afirma aqui nenhum resultado de conectividade ou versão de serviço. |
| FTP | Teste de candidatos a usuário e senha com Medusa, seguido de validação com cliente FTP | As credenciais informadas como validadas foram `msfadmin` / `msfadmin`. |
| DVWA | Acesso a `192.168.56.102/dvwa` e inspeção da requisição de login no painel Network do navegador | As anotações registram os pares `msfadmin` / `1233456` e `admin` / `password` como valores da requisição. Elas não comprovam qual deles, se algum, autenticou com sucesso. |
| Enumeração SMB | Execução do `enum4linux` e salvamento da saída em `enum4_output.txt` | As anotações mencionam `123456` como senha, mas não a associam a uma conta específica nem incluem a saída da enumeração. |
| Autenticação e validação SMB | Teste de listas candidatas de usuários e senhas com Medusa e verificação de acesso SMB com `smbclient` usando `msfadmin` | As anotações indicam que `msfadmin` foi informado no prompt de senha. Como a saída do cliente não foi incluída, não se afirma que a autenticação ou a listagem de compartilhamentos foi bem-sucedida. |

**Nota sobre a terminologia:** a execução SMB registrada forneceu ao Medusa tanto uma lista de usuários quanto uma lista de senhas. Isso descreve o teste de combinações candidatas; por si só, não corresponde ao sentido usual de *password spraying*, que aplica uma ou poucas senhas selecionadas a várias contas. Por isso, o exercício é descrito aqui como teste de autenticação SMB, sem afirmar que houve um resultado de password spraying.

### Objetivos de aprendizagem

- Explicar conceitualmente a diferença entre força bruta e password spraying.
- Reconhecer como senhas fracas, reutilizadas ou padrão aumentam o risco para contas.
- Compreender o papel do Kali Linux, Medusa, SMB, Metasploitable 2 e `smbclient` em um exercício controlado.
- Planejar um teste autorizado de escopo limitado e documentar seu escopo, observações e limitações.
- Recomendar controles como senhas fortes e exclusivas, autenticação multifator (MFA), limitação de tentativas, bloqueio ou desaceleração de contas, monitoramento e restrição de acesso à rede.
- Comunicar o trabalho técnico com responsabilidade por meio de um projeto GitHub estruturado.

### Perspectiva defensiva

As organizações podem reduzir a exposição exigindo senhas exclusivas e suficientemente fortes e MFA; limitando tentativas repetidas de autenticação; detectando padrões de login incomuns; desativando contas e serviços não utilizados; e restringindo o acesso a SMB e outros serviços administrativos a redes confiáveis. Os controles devem ser escolhidos e ajustados com cuidado: políticas de bloqueio agressivas também podem causar problemas de disponibilidade, enquanto registros incompletos dificultam a detecção de ataques.

## 4. Escopo do laboratório e evidências

| Item | Escopo |
|---|---|
| Ambiente de aprendizagem | Máquinas virtuais Kali Linux e Metasploitable 2 |
| Virtualização e rede | VirtualBox; rede host-only do laboratório |
| Alvo do laboratório | `192.168.56.102` (Metasploitable 2) |
| Serviços e aplicações testados | Login FTP, DVWA e SMB |
| Ferramentas de descoberta e enumeração | Verificação de versões de serviços com Nmap; `enum4linux` |
| Ferramentas de teste e validação de autenticação | Medusa; cliente FTP; `smbclient` |
| Evidência visual disponível | Captura de tela da interface de rede do Metasploitable 2 |

### Evidência da interface de rede

A imagem abaixo mostra a saída do console do Metasploitable 2 fornecida com o projeto. Ela exibe o endereço `192.168.56.102/24` da interface `eth0`; confirme o endereço atual na VM antes de usá-lo, pois ele pode mudar.

![Interface de rede do Metasploitable 2](screenshots/metasploitable-network-interface.png)

A gravação está hospedada no Google Drive e não é armazenada neste repositório. O acesso depende das permissões de compartilhamento da pasta. O registro dos testes acima reflete as anotações do exercício; o vídeo, por si só, não é usado para inferir resultados adicionais.

## 5. Ferramentas e conceitos

| Componente | Papel no cenário de aprendizagem |
|---|---|
| Kali Linux | Estação de testes de segurança |
| Metasploitable 2 | Alvo intencionalmente vulnerável para laboratório isolado |
| VirtualBox | Executa as máquinas virtuais do laboratório |
| Rede host-only | Limita a conectividade ao host e às máquinas do laboratório |
| Medusa | Ferramenta de teste de autenticação usada nos exercícios de FTP, DVWA e SMB |
| SMB | Protocolo de compartilhamento de arquivos em rede cuja enumeração e autenticação foram estudadas |
| `smbclient` | Cliente usado para verificar o acesso SMB |
| Wordlists | Pequenos conjuntos de possíveis nomes de usuário ou senhas para o exercício autorizado |
| DVWA | Aplicação web intencionalmente vulnerável usada no exercício do formulário de login |

As anotações do exercício também mencionam Spring como um tema a pesquisar, mas o separam explicitamente dos testes realizados; ele não faz parte dos resultados do laboratório.

## 6. Estrutura do projeto

```text
.
├── README.md                         # Documentação do projeto em inglês
├── README_PT.md                      # Documentação do projeto em português
├── README_ZH.md                      # Documentação do projeto em chinês simplificado
└── screenshots/
    └── metasploitable-network-interface.png  # Captura da interface de rede do Metasploitable 2
```

## 7. Como iniciar o exercício de aprendizagem

Este repositório documenta o exercício realizado; não inclui script de instalação, wordlists de credenciais nem um fluxo pronto para testes de autenticação.

1. Consulte o material do curso e a documentação oficial indicada abaixo.
2. Prepare Kali Linux e Metasploitable 2 no VirtualBox usando uma rede host-only isolada.
3. Confirme que o alvo é a VM de laboratório pretendida e registre seu endereço atual.
4. Mantenha eventuais listas de teste limitadas ao laboratório autorizado; não use credenciais reais ou vazadas.
5. Registre o escopo, as condições, as saídas das ferramentas e as evidências de validação de cada teste.
6. Interprete os resultados com cautela. Um valor observado em uma requisição não comprova autenticação bem-sucedida, e um teste sem sucesso não prova que o serviço é seguro.
7. Ao concluir o exercício, remova ou desative os serviços vulneráveis do laboratório.

O README resume os testes e os resultados relatados sem publicar uma sequência de tentativas de autenticação pronta para copiar e executar. Resultados não confirmados explicitamente nas anotações são indicados como indeterminados.

## 8. Contexto do curso

Este exercício é um módulo do programa de cibersegurança da DIO em parceria com a Santander Academy. O programa reúne temas como fundamentos de IA, Linux, máquinas virtuais, redes, cibersegurança, Kali Linux, Medusa e Python. A descrição mais ampla do curso também menciona análise de vulnerabilidades, pentest, demonstrações de malware, conceitos de Man-in-the-Middle, práticas defensivas e o projeto final GuardAI. Esses tópicos descrevem o programa e não são entregas reivindicadas por este repositório.

A Aceleração Santander é descrita como conteúdo preparatório sobre revisão de aplicações criadas com apoio de IA, identificação de problemas de segurança, fragilidades de arquitetura e riscos operacionais. Este README se concentra apenas no módulo de projeto sobre Medusa e Kali Linux.

## 9. Recursos

### Material do curso

- [Criando um Ataque Brute Force de senhas com Medusa e Kali Linux — slides](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)

### Documentação oficial e dos projetos

- [Kali Linux](https://www.kali.org/)
- [DVWA — Damn Vulnerable Web Application](http://www.dvwa.co.uk/)
- [Documentação do Medusa](http://www.foofus.net/jmk/medusa/medusa.html)
- [Nmap Reference Guide](https://nmap.org/book/)

### GitHub e Markdown

- [GitHub Quick Start](https://github.com/digitalinnovationone/github-quickstart)
- [Guia de aprendizagem GitHub Certification](https://aline-antunes.gitbook.io/formacao-fundamentos-github)
- [Documentação do GitHub](https://docs.github.com/)
- [Sintaxe Markdown do GitHub](https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)

## 10. Limitações e interpretação responsável

- Um laboratório controlado não representa todas as redes ou configurações de autenticação do mundo real.
- Um teste bem-sucedido contra uma VM intencionalmente vulnerável não demonstra que outro sistema seja vulnerável.
- Uma tentativa sem sucesso não demonstra que um serviço seja seguro; os resultados dependem do estado da conta, da configuração, das condições da rede e do escopo do teste.
- A captura de tela documenta apenas o endereço da interface de rede; não demonstra uma autenticação bem-sucedida.
- Os valores da requisição DVWA registrados nas anotações não foram identificados como credenciais confirmadas.
- A anotação da enumeração SMB que menciona `123456` não identifica a conta correspondente.
- As anotações não incluem a saída do cliente SMB; portanto, não se afirma que a autenticação SMB ou a enumeração de compartilhamentos tenha sido bem-sucedida.
- Este projeto é uma documentação educacional, não um relatório de pentest ou uma certificação de segurança.

O objetivo do exercício é compreender riscos e melhorar as defesas, mantendo todos os testes autorizados, isolados e documentados com cuidado.
