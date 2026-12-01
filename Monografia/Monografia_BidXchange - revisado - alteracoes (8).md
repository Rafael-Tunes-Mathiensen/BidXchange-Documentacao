# Matriz de testes por risco no Capítulo 8

Os trechos alterados estão destacados com marca-texto.

## 8.1 Estratégia de testes

**Antes:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados por requisito do Capítulo 9 vêm da execução local de 11 de novembro de 2026.

**Depois:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados por requisito do Capítulo 9 vêm da execução local de 11 de novembro de 2026. <mark>A quantidade de testes informa o volume de verificações executadas, mas não é, por si só, indicador de qualidade: o que importa é quais riscos cada tipo de teste cobre e quais ficam sem verificação, como mostra a matriz da Seção 8.5.</mark>

---

## 8.4 Rastreabilidade e registro dos resultados

**Antes:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro <mark>15</mark> resume a execução local. O Apêndice E indica onde consultar os logs do GitHub Actions.

**Depois:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro <mark>16</mark> resume a execução local. O Apêndice E indica onde consultar os logs do GitHub Actions.

---

## 8.5 Riscos do plano

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Os riscos acima mostram que o número de testes não basta para avaliar a verificação. O Quadro 15 organiza os testes da versão verificada por tipo e pelo risco que cada tipo pretende controlar, indicando a evidência existente e o que ficou sem cobertura.</mark>

---

## 8.5 Riscos do plano

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Quadro 15 – Matriz de testes por risco</mark>

---

## Quadro 15 – Matriz de testes por risco (quadro novo, Seção 8.5)

<mark>Quadro inteiro acrescentado.</mark>

| Tipo de teste e risco controlado | Evidência na versão verificada | Situação |
|---|---|---|
| Unidade: regra de negócio calculada ou validada de forma errada | Testes de modelos, formulários, valores de proposta e critérios de decisão (por exemplo, test_amount, test_decision_criteria, test_forms e test_models). | Coberto nas regras testadas; sem medição de cobertura de código. |
| Integração: falha entre telas, serviços e banco de dados | Testes de fluxo com cliente HTTP do Django e PostgreSQL 18 real (por exemplo, test_flow, test_service_workflows e test_requirements_coverage). | Coberto nos percursos principais do Quadro 14. |
| Autorização: acesso de outra organização ou de papel sem permissão | Testes que exigem resposta 403 ou 404 para outra organização ou papel, em 12 módulos (por exemplo, test_notification_read e test_team_management). | Coberto nos percursos testados; sem teste de penetração. |
| Concorrência: operações simultâneas corrompendo dados | Bloqueio da cotação durante o envio de proposta com execução em paralelo (test_service_transactions), limite compartilhado de tentativas de login sob requisições simultâneas e migração concorrente na publicação. | Coberto em pontos críticos; sem teste de carga. |
| Segurança da aplicação: CSRF, cabeçalhos e senhas | Testes de proteção CSRF, da política de segurança de conteúdo (CSP), do armazenamento de senhas (CT34) e de segurança do login. | Coberto em parte; sem teste de penetração nem análise de vulnerabilidades. |
| Tempo real: atualização por WebSocket | Teste do consumidor WebSocket com o comunicador de testes do Channels e testes do script de tempo real em jsdom. | Coberto em ambiente de teste; latência não medida (RNF01 e RNF02). |
| Interface: comportamento dos scripts das telas | 67 testes JavaScript em 7 arquivos, executados em navegador simulado (jsdom). | Coberto em navegador simulado. |
| Ponta a ponta (E2E): jornada completa em navegador real | Não há testes com navegador real. | Não coberto. |
| Compatibilidade: navegadores e tamanhos de tela | Não há teste automatizado; a adaptação a telas foi conferida manualmente em uma largura (CT37). | Não coberto; verificação manual parcial. |
| Desempenho e carga: lentidão ou falha com muitos usuários | Não há teste de carga; dois módulos limitam o número de consultas ao banco por página. | Não coberto (RNF01, RNF02 e RNF05 não medidos). |
| Acessibilidade: uso com teclado e tecnologias assistivas | Alguns testes conferem mensagem de erro acessível, foco no primeiro campo e atributos de acessibilidade em scripts; não há auditoria automatizada nem avaliação com usuários. | Coberto em parte, sem avaliação sistemática. |
| Migrações e configuração: versão que não sobe em produção | Verificação de migrations pendentes, checagem da configuração do Django, collectstatic simulado e testes de migração de publicação. | Coberto na integração contínua. |
| Cobertura de código: partes do código nunca exercitadas | Nenhuma ferramenta de cobertura configurada no projeto. | Não medido. |

---

## 8.5 Riscos do plano

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Fonte: Elaborado pelos autores, 2026, com base no código de testes da revisão 34853e0 (BIDXCHANGE, 2026c).</mark>

---

## 8.5 Riscos do plano

**Antes:**

(parágrafo novo)

**Depois:**

<mark>A contagem de 415 testes continua registrada nas Seções 8.1.2 e 9.1, mas deve ser lida junto com o Quadro 15. Ela mostra quantas verificações passaram, e não quanto do código foi exercitado nem se o sistema funciona em navegadores reais, sob carga ou com tecnologias assistivas. Essas frentes ficam como trabalho futuro.</mark>

---

## 9.1 Avaliação da solução proposta

**Antes:**

A verificação completa do projeto foi executada em 11 de novembro de 2026 sobre a versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, com PostgreSQL 18 em Docker. O Quadro <mark>15</mark> resume os resultados.

**Depois:**

A verificação completa do projeto foi executada em 11 de novembro de 2026 sobre a versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, com PostgreSQL 18 em Docker. O Quadro <mark>16</mark> resume os resultados.

---

## 9.1 Avaliação da solução proposta

**Antes:**

Quadro <mark>15</mark> – Resultado das verificações automáticas

**Depois:**

Quadro <mark>16</mark> – Resultado das verificações automáticas

---

## 9.2 Comparação com objetivos iniciais

**Antes:**

O Quadro <mark>16</mark> coloca cada objetivo específico, apresentado na Seção 1.3.3, ao lado do que foi produzido.

**Depois:**

O Quadro <mark>17</mark> coloca cada objetivo específico, apresentado na Seção 1.3.3, ao lado do que foi produzido.

---

## 9.2 Comparação com objetivos iniciais

**Antes:**

Quadro <mark>16</mark> – Comparação entre os objetivos específicos e os resultados

**Depois:**

Quadro <mark>17</mark> – Comparação entre os objetivos específicos e os resultados

---

## 9.3 Limitações encontradas

**Antes:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados na revisão 34853e0, aprovada na integração contínua Harness CI nº 293. Os 415 testes do Quadro <mark>15</mark> referem-se à execução local, cujo registro completo não integra este documento. As evidências de CI se restringem às revisões registradas na Seção 8.1.2.

**Depois:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados na revisão 34853e0, aprovada na integração contínua Harness CI nº 293. Os 415 testes do Quadro <mark>16</mark> referem-se à execução local, cujo registro completo não integra este documento. As evidências de CI se restringem às revisões registradas na Seção 8.1.2.

---

## APÊNDICE E – Inventário de artefatos e pendências externas

Em duas células do quadro do Apêndice E, a referência ao antigo Quadro 15 passou a Quadro 16:

| Antes | Depois |
|---|---|
| Seção 9.1; Quadro <mark>15</mark> | Seção 9.1; Quadro <mark>16</mark> |
| Somente o resumo do Quadro <mark>15</mark> (execução local de 11 nov. 2026: 348 testes Django e 67 JavaScript). A saída completa dos comandos não está anexada (pendência). | Somente o resumo do Quadro <mark>16</mark> (execução local de 11 nov. 2026: 348 testes Django e 67 JavaScript). A saída completa dos comandos não está anexada (pendência). |

---

## Pontos para confirmação dos autores

- A matriz foi montada a partir do código de testes da revisão 34853e0 do repositório da aplicação (a mesma da execução de 11 de novembro de 2026). Os exemplos de módulos e a contagem de 12 módulos com testes de acesso negado (respostas 403 ou 404) vêm de busca no próprio código.
- Com a inclusão do novo Quadro 15, os antigos Quadros 15 e 16 passaram a 16 e 17, e as referências no texto e no Apêndice E foram ajustadas.
- Correção junto com esta alteração: a edição anterior da Seção 7.1 havia transformado em texto fixo a numeração automática do Quadro 12. A legenda voltou a ter o campo de numeração do Word, com o mesmo título novo; sem isso, o Word renumeraria os quadros seguintes com um número a menos.
- Os números de página do sumário foram ajustados: as entradas a partir do Capítulo 9 avançaram 1 página. Confirmar no Word com "Atualizar campo > Atualizar apenas os números de página".
