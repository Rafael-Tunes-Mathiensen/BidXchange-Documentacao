# Evidência dos testes pela execução nº 293 da integração contínua

Os trechos alterados estão destacados com marca-texto.

## Elementos pré-textuais

**Antes:**

O BidXchange é uma plataforma web de cotação competitiva para compras em instituições de ensino. O objetivo foi desenvolver e verificar tecnicamente a publicação de cotações, o recebimento e a comparação de propostas e o registro das decisões de compra. A pesquisa aplicada partiu de uma entrevista com o presidente da Associação de Pais e Mestres (APM) da Etec Prefeito Alberto Feres para orientar o levantamento de requisitos. Analisou-se a viabilidade do projeto, e o sistema foi modelado com casos de uso e modelo entidade-relacionamento e implementado de forma iterativa com Python, Django e PostgreSQL. A instituição pode comparar propostas por critérios configuráveis e registrar a escolha. O sistema preserva as versões anteriores das propostas e registra os critérios e o resultado da comparação na decisão. Dos 31 requisitos funcionais, 18 estão integralmente implementados, 7 parcialmente e 6 pendentes. Na execução <mark>local,</mark> 348 testes Django e 67 testes <mark>JavaScript passaram.</mark> Dos 39 casos documentados para os requisitos, 27 tiveram o cenário aprovado; quanto à cobertura, 20 cobrem integralmente o requisito, 9 parcialmente e 10 ficaram sem cobertura. A verificação técnica demonstrou as funções examinadas. A redução de tempo e de retrabalho permanece como hipótese para um piloto com usuários.

**Depois:**

O BidXchange é uma plataforma web de cotação competitiva para compras em instituições de ensino. O objetivo foi desenvolver e verificar tecnicamente a publicação de cotações, o recebimento e a comparação de propostas e o registro das decisões de compra. A pesquisa aplicada partiu de uma entrevista com o presidente da Associação de Pais e Mestres (APM) da Etec Prefeito Alberto Feres para orientar o levantamento de requisitos. Analisou-se a viabilidade do projeto, e o sistema foi modelado com casos de uso e modelo entidade-relacionamento e implementado de forma iterativa com Python, Django e PostgreSQL. A instituição pode comparar propostas por critérios configuráveis e registrar a escolha. O sistema preserva as versões anteriores das propostas e registra os critérios e o resultado da comparação na decisão. Dos 31 requisitos funcionais, 18 estão integralmente implementados, 7 parcialmente e 6 pendentes. Na execução <mark>da integração contínua da revisão verificada, passaram</mark> 348 testes Django <mark>em cada versão do Python testada</mark> e 67 testes <mark>JavaScript.</mark> Dos 39 casos documentados para os requisitos, 27 tiveram o cenário aprovado; quanto à cobertura, 20 cobrem integralmente o requisito, 9 parcialmente e 10 ficaram sem cobertura. A verificação técnica demonstrou as funções examinadas. A redução de tempo e de retrabalho permanece como hipótese para um piloto com usuários.

---

## Elementos pré-textuais

**Antes:**

BidXchange is a web platform for competitive quotations in educational procurement. The aim was to develop and technically verify quotation publication, proposal submission and comparison, and procurement decision recording. This applied study began with an interview with the president of the Parent-Teacher Association (APM) of Etec Prefeito Alberto Feres to inform requirements elicitation. Feasibility was analyzed, and the system was modeled using use cases and an entity–relationship model and implemented iteratively with Python, Django and PostgreSQL. Institutions can compare proposals using configurable criteria and record their decisions. The system preserves previous proposal versions and records the criteria and comparison outcome in the decision record. Of the 31 functional requirements, 18 were fully implemented, 7 were partially implemented and 6 remain pending. In the <mark>local run,</mark> 348 Django tests and 67 JavaScript tests passed. Of the 39 documented requirements test cases, 27 had their scenario approved; in terms of coverage, 20 fully cover their requirement, 9 partially and 10 provide no coverage. Technical verification demonstrated the functions examined. Reductions in time and rework remain a hypothesis for a pilot study with users.

**Depois:**

BidXchange is a web platform for competitive quotations in educational procurement. The aim was to develop and technically verify quotation publication, proposal submission and comparison, and procurement decision recording. This applied study began with an interview with the president of the Parent-Teacher Association (APM) of Etec Prefeito Alberto Feres to inform requirements elicitation. Feasibility was analyzed, and the system was modeled using use cases and an entity–relationship model and implemented iteratively with Python, Django and PostgreSQL. Institutions can compare proposals using configurable criteria and record their decisions. The system preserves previous proposal versions and records the criteria and comparison outcome in the decision record. Of the 31 functional requirements, 18 were fully implemented, 7 were partially implemented and 6 remain pending. In the <mark>continuous integration run of the verified revision,</mark> 348 Django tests <mark>passed on each Python version tested,</mark> and 67 JavaScript tests passed. Of the 39 documented requirements test cases, 27 had their scenario approved; in terms of coverage, 20 fully cover their requirement, 9 partially and 10 provide no coverage. Technical verification demonstrated the functions examined. Reductions in time and rework remain a hypothesis for a pilot study with users.

---

## 8.1 Estratégia de testes

**Antes:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados <mark>por requisito</mark> do Capítulo 9 vêm da execução <mark>local</mark> de 11 de novembro de <mark>2026.</mark> A quantidade de testes informa o volume de verificações executadas, mas não é, por si só, indicador de qualidade: o que importa é quais riscos cada tipo de teste cobre e quais ficam sem verificação, como mostra a matriz da Seção 8.5.

**Depois:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados do Capítulo 9 vêm da execução <mark>nº 293 da integração contínua,</mark> de 11 de novembro de <mark>2026, na revisão 34853e0 (Seção 8.1.2 e Apêndice J).</mark> A quantidade de testes informa o volume de verificações executadas, mas não é, por si só, indicador de qualidade: o que importa é quais riscos cada tipo de teste cobre e quais ficam sem verificação, como mostra a matriz da Seção 8.5.

---

## 8.1.2 Ambiente, ferramentas e dados

**Antes:**

As verificações são organizadas em perfis por um script do próprio projeto. <mark>Em</mark> 11 de novembro de 2026, <mark>a integração contínua Harness CI nº 293 (fluxo django.yml) aprovou</mark> cinco jobs em 3 min 15 <mark>s na revisão 34853e0 da branch develop.</mark> Em Ubuntu 26.04, passaram 67 testes JavaScript (Node 24.15.0) e, em cada ambiente Python <mark>3.12, 3.13 e 3.14,</mark> 348 testes Django e cinco do harness (PostgreSQL 18). A execução nº 289 validou a revisão 1aa8783. <mark>Os</mark> registros (logs) <mark>das duas execuções estão disponíveis na plataforma de integração contínua.</mark>

**Depois:**

As verificações são organizadas em perfis por um script do próprio projeto. <mark>A evidência adotada é a execução nº 293 do Harness CI (fluxo django.yml), iniciada em</mark> 11 de novembro de 2026, <mark>às 20h25 (horário de Brasília), pelo envio da revisão 34853e0 à branch develop. Essa revisão é a versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, a mesma composição de código usada nos resultados. Os</mark> cinco jobs <mark>foram aprovados</mark> em 3 min 15 <mark>s.</mark> Em Ubuntu 26.04, passaram 67 testes JavaScript (Node 24.15.0) e, em cada ambiente Python <mark>3.12.16, 3.13.18 e 3.14.10,</mark> 348 testes Django e cinco do harness (PostgreSQL 18). A execução nº 289 validou a revisão 1aa8783. <mark>O Apêndice J registra o hash completo da revisão, a data, os comandos, as versões e o resultado de cada job, e os</mark> registros (logs) <mark>completos dos cinco jobs foram arquivados junto à documentação do projeto. A mesma verificação também foi executada localmente na mesma data, mas sua saída não foi arquivada e não é usada como evidência.</mark>

---

## 8.1.3 Responsáveis e execução

**Antes:**

Os autores escrevem e executam os testes de suas alterações e revisam cada pull request (Seção 1.5). A verificação usada nos resultados <mark>foi executada localmente em</mark> 11 de novembro de 2026 (Seção <mark>9.1).</mark> O Harness CI é acionado em envios e pull requests para develop e main.

**Depois:**

Os autores escrevem e executam os testes de suas alterações e revisam cada pull request (Seção 1.5). A verificação usada nos resultados <mark>é a execução nº 293 da integração contínua, de</mark> 11 de novembro de 2026 (Seção <mark>8.1.2).</mark> O Harness CI é acionado em envios e pull requests para develop e main.

---

## 8.4 Rastreabilidade e registro dos resultados

**Antes:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro 16 resume a execução <mark>local. O Apêndice E indica onde consultar os logs do GitHub Actions.</mark>

**Depois:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro 16 resume a execução <mark>nº 293 da integração contínua, detalhada no Apêndice J.</mark>

---

## 9.1 Avaliação da solução proposta

**Antes:**

A verificação <mark>completa do projeto foi executada em</mark> 11 de novembro de <mark>2026</mark> sobre a versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, com PostgreSQL 18 <mark>em Docker.</mark> O Quadro 16 resume os resultados.

**Depois:**

A verificação <mark>usada como evidência é a execução nº 293 da integração contínua, de</mark> 11 de novembro de <mark>2026,</mark> sobre a <mark>revisão 34853e0, que corresponde à</mark> versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, com PostgreSQL 18 <mark>(Apêndice J).</mark> O Quadro 16 resume os resultados.

---

## 9.1 Avaliação da solução proposta

**Antes:**

Fonte: Elaborado pelos autores, 2026, com base na execução de 11 de novembro de <mark>2026.</mark>

**Depois:**

Fonte: Elaborado pelos autores, 2026, com base na execução <mark>nº 293 da integração contínua,</mark> de 11 de novembro de <mark>2026 (Apêndice J).</mark>

---

## 9.1 Avaliação da solução proposta

**Antes:**

A execução <mark>local reportou</mark> 415 testes <mark>aprovados,</mark> incluindo 21 testes dedicados acrescentados no trabalho. Dos 39 casos, 27 tiveram o cenário aprovado, 1 aprovado em parte, 6 não executáveis, 4 não medidos e 1 verificado manualmente em parte (Quadro 14). Quanto à cobertura, 20 casos cobrem integralmente o requisito, 9 cobrem parcialmente (RF04, RF05, RF07, RF09, RF14, RF19, RF21, RNF04 e RNF06) e 10 não oferecem cobertura (6 não executáveis e 4 não medidos). O percurso de cadastro, cotação, proposta, comparação, seleção e conversa é executável, com as lacunas do Quadro 5. Um caso aprovado cobre seu cenário, inclusive quando o requisito permanece parcial. As metas de operação seguem sem aceite por falta de medição.

**Depois:**

A execução <mark>nº 293 aprovou, em cada versão do Python, 348 testes Django, que somados aos 67 testes JavaScript formam os</mark> 415 testes <mark>da verificação,</mark> incluindo 21 testes dedicados acrescentados no trabalho. Dos 39 casos, 27 tiveram o cenário aprovado, 1 aprovado em parte, 6 não executáveis, 4 não medidos e 1 verificado manualmente em parte (Quadro 14). Quanto à cobertura, 20 casos cobrem integralmente o requisito, 9 cobrem parcialmente (RF04, RF05, RF07, RF09, RF14, RF19, RF21, RNF04 e RNF06) e 10 não oferecem cobertura (6 não executáveis e 4 não medidos). O percurso de cadastro, cotação, proposta, comparação, seleção e conversa é executável, com as lacunas do Quadro 5. Um caso aprovado cobre seu cenário, inclusive quando o requisito permanece parcial. As metas de operação seguem sem aceite por falta de medição.

---

## 9.3 Limitações encontradas

**Antes:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados na revisão 34853e0, aprovada na integração contínua Harness CI nº 293. Os 415 testes do Quadro 16 <mark>referem-se à execução local, cujo registro completo não integra este documento. As evidências de CI se restringem às revisões registradas na Seção 8.1.2.</mark>

**Depois:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados na revisão 34853e0, aprovada na integração contínua Harness CI nº 293. Os 415 testes do Quadro 16 <mark>correspondem a essa execução, cujos comandos, versões e resultados estão no Apêndice J. A saída da execução local da mesma data não foi arquivada e não é usada como evidência. A integração contínua não executa testes em navegador real nem mede cobertura de código (Seção 8.5).</mark>

---

## 10.1 Considerações finais

**Antes:**

A instituição publica a cotação, recebe propostas, compara as versões ativas por critérios configuráveis e registra a escolha feita pela equipe. As telas apresentam a sequência disponível para a instituição e o fornecedor. A <mark>verificação local</mark> aprovou 348 testes Django e 67 testes JavaScript (Seção 9.1). Dos 39 casos de teste, 27 tiveram o cenário aprovado, mas apenas 20 cobrem integralmente o requisito; 9 cobrem parcialmente e 10 ficaram sem cobertura. O percurso é tecnicamente executável com as lacunas do Quadro 5, entre elas a exigência fiscal do RF07.

**Depois:**

A instituição publica a cotação, recebe propostas, compara as versões ativas por critérios configuráveis e registra a escolha feita pela equipe. As telas apresentam a sequência disponível para a instituição e o fornecedor. A <mark>execução nº 293 da integração contínua</mark> aprovou 348 testes Django <mark>em cada versão do Python</mark> e 67 testes JavaScript (Seção 9.1). Dos 39 casos de teste, 27 tiveram o cenário aprovado, mas apenas 20 cobrem integralmente o requisito; 9 cobrem parcialmente e 10 ficaram sem cobertura. O percurso é tecnicamente executável com as lacunas do Quadro 5, entre elas a exigência fiscal do RF07.

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

Cada ficha detalha um dos 39 casos de teste resumidos no Quadro 14: pré-condição, passos, dados de entrada, resultado esperado, testes automatizados que o executam, resultado do cenário executado e cobertura do requisito. A execução refere-se à <mark>verificação completa</mark> de 11 de novembro de 2026, com 348 testes Django e 67 testes JavaScript aprovados <mark>(BIDXCHANGE</mark> DOCUMENTAÇÃO, 2026e).

**Depois:**

Cada ficha detalha um dos 39 casos de teste resumidos no Quadro 14: pré-condição, passos, dados de entrada, resultado esperado, testes automatizados que o executam, resultado do cenário executado e cobertura do requisito. A execução refere-se à <mark>execução nº 293 da integração contínua,</mark> de 11 de novembro de 2026, com 348 testes Django <mark>em cada versão do Python</mark> e 67 testes JavaScript aprovados <mark>(Apêndice J; BIDXCHANGE</mark> DOCUMENTAÇÃO, 2026e).

---

## APÊNDICE E – Inventário de artefatos e pendências externas

**Antes:**

c) <mark>Localizar e arquivar a saída completa</mark> da execução local de 11 de novembro de <mark>2026.</mark>

**Depois:**

c) <mark>A saída</mark> da execução local de 11 de novembro de <mark>2026 não foi localizada. A evidência adotada passou a ser a execução nº 293 da integração contínua, com os registros completos arquivados (Apêndice J), e a pendência fica encerrada.</mark>

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

(parágrafo novo)

**Depois:**

<mark>APÊNDICE J – Registro da integração contínua da revisão verificada</mark>

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Este apêndice registra a execução da integração contínua usada como evidência nos Capítulos 8 e 9. Os dados vêm da página da execução e dos registros (logs) completos dos cinco jobs, consultados em 30 de novembro de 2026.</mark>

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Execução nº 293 do Harness CI</mark>

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Os registros completos dos cinco jobs foram arquivados junto à documentação do projeto, um arquivo por job. A execução local de 11 de novembro de 2026 rodou a mesma verificação, mas sua saída não foi arquivada e por isso não é usada como evidência.</mark>

---

## Apêndice J – tabela "Execução nº 293 do Harness CI" (nova)

<mark>Tabela inteira acrescentada.</mark>

| Item | Registro |
|---|---|
| Execução | Harness CI, fluxo django.yml, execução nº 293 (identificador 43119721343), disparada por envio (push) à branch develop. |
| Revisão | 34853e0be3e2a69a70e77c2596657f6cd548a64d (versão 2.0.0 acrescida dos testes de requisitos, pull request nº 90). |
| Data e duração | 11 de novembro de 2026, das 20h25 às 20h28 (horário de Brasília); duração total de 3 min 15 s. |
| Ambiente | Imagem ubuntu-26.04 (versão 20261101.186.1) do GitHub Actions; PostgreSQL 18 (imagem postgres:18-alpine) como serviço nos jobs do servidor. |
| Versões | Python 3.12.16, 3.13.18 e 3.14.10; Node.js 24.15.0; Django 6.1.1, Channels 4.3.2 e psycopg 3.3.4. |
| Comandos do servidor (por versão do Python) | pip install das dependências e python .agents/check.py backend, que executa: git diff --check; python manage.py check; python manage.py makemigrations --check --dry-run; python manage.py collectstatic --dry-run --noinput; python -m ruff check .; python -m ruff format --check .; python -m unittest discover -s .agents/tests; python manage.py test. |
| Comandos da interface | npm ci e python .agents/check.py frontend, que executa: git diff --check; npm run check:ui; npm run lint:styles; node --check em cada arquivo JavaScript; npm run test:ui. |
| Resultado: harness/backend-py3.12 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 136,3 s, OK). |
| Resultado: harness/backend-py3.13 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 133,8 s, OK). |
| Resultado: harness/backend-py3.14 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 84,6 s, OK). |
| Resultado: harness/frontend | Sucesso em 36 s. 67 testes JavaScript, 67 aprovados e 0 falhas. |
| Resultado: harness/required | Sucesso. Confirma FRONTEND_RESULT e BACKEND_RESULT como success. |
| Avisos | Quatro avisos (warnings) sobre a descontinuação do Node.js 20 nas ações do GitHub e cinco notas (notices) sobre a migração da imagem ubuntu-latest, sem efeito no resultado. |

---

## Quadro 16 – Resultado das verificações automáticas

| Versão | Verificação | Resultado |
|---|---|---|
| Antes | Testes Django | 348 aprovados |
| Depois | Testes Django | 348 aprovados em cada versão do Python (3.12, 3.13 e 3.14) |
| Antes | Testes JavaScript | 67 aprovados |
| Depois | Testes JavaScript | 67 aprovados, nenhuma falha |

---

## Inventário dos artefatos citados no texto

| Versão | Artefato | Citado em | Onde está e situação |
|---|---|---|---|
| Antes | Evidência da execução dos testes | Seção 9.1; Quadro 16 | Somente o resumo do Quadro 16 (execução local de 11 nov. 2026: 348 testes Django e 67 JavaScript). A saída completa dos comandos não está anexada (pendência). |
| Depois | Evidência da execução dos testes | Seção 9.1; Quadro 16 | Resumo no Quadro 16 e registro completo no Apêndice J (execução nº 293 da integração contínua, 11 nov. 2026: 348 testes Django em cada versão do Python e 67 JavaScript). Logs dos cinco jobs arquivados junto à documentação. |
| Antes | Integração contínua (Harness CI) | Seções 1.5 e 8.1 | Fluxo em .github/workflows/django.yml. Logs da execução nº 293 e da execução nº 289 (Seção 8.1.2). Inventário complementar em Requisitos/EvidenciasGateTestes.md. |
| Depois | Integração contínua (Harness CI) | Seções 1.5 e 8.1 | Fluxo em .github/workflows/django.yml. Logs completos da execução nº 293 arquivados (Apêndice J); execução nº 289 disponível na plataforma (Seção 8.1.2). Inventário complementar em Requisitos/EvidenciasGateTestes.md. |

---

## SUMÁRIO

Entrou a linha "APÊNDICE J – Registro da integração contínua da revisão verificada", na página 112. As entradas de 7.2.3 em diante avançaram de 1 a 2 páginas por causa dos trechos acrescentados (por exemplo, REFERÊNCIAS passou de 74 para 76). Os números foram calculados no LibreOffice; conferir no Word com "Atualizar campo > Atualizar índice inteiro", que também cria o vínculo da nova entrada com o título do Apêndice J.

---

## Pontos para confirmação dos autores

- A evidência passou a ser a execução nº 293 do Harness CI, da revisão 34853e0 (versão 2.0.0 com os testes de requisitos), que é a mesma composição de código da verificação local. A develop já tem commits posteriores (de 24 a 26 de novembro), que estão fora do escopo da monografia e não foram usados.
- Hash, data, comandos, versões e resultados do Apêndice J foram tirados da página da execução e dos logs completos dos cinco jobs, lidos em 30 de novembro de 2026.
- O texto afirma que os logs completos foram arquivados junto à documentação do projeto. Para isso ser verdade, os cinco arquivos de log precisam ser salvos e versionados no repositório de documentação.
- A saída da execução local de 11 de novembro continua sem registro; o texto agora diz isso e não a usa como evidência. A pendência c) do Apêndice E foi encerrada com essa decisão.
