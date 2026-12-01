# Fórmula, critérios eliminatórios, desempate e exemplo numérico da comparação

Os trechos alterados estão destacados com marca-texto.

## 2.5.5 Seleção multicritério de fornecedores

**Antes:**

Escolher um fornecedor raramente depende de uma só variável. Yıldız e Yayla (2015) revisaram 91 estudos publicados entre 2001 e 2014 sobre seleção de fornecedores com métodos de decisão multicritério e os agruparam em métodos individuais, híbridos e híbridos com lógica fuzzy. O processo de análise hierárquica (AHP, do inglês Analytic Hierarchy Process) foi o método individual mais usado, e os critérios mais frequentes foram qualidade (22% das ocorrências), prazo de entrega (17%), custo (15%) e preço (14%). Os estudos vêm sobretudo das indústrias eletroeletrônica e automotiva, 28% deles usam exemplos hipotéticos, e a revisão não descreve como os artigos foram buscados e selecionados. Os métodos revisados são mais formais do que o necessário para uma associação escolar.

**Depois:**

Escolher um fornecedor raramente depende de uma só variável. Yıldız e Yayla (2015) revisaram 91 estudos publicados entre 2001 e 2014 sobre seleção de fornecedores com métodos de decisão multicritério e os agruparam em métodos individuais, híbridos e híbridos com lógica fuzzy. O processo de análise hierárquica (AHP, do inglês Analytic Hierarchy Process) foi o método individual mais usado, e os critérios mais frequentes foram qualidade (22% das ocorrências), prazo de entrega (17%), custo (15%) e preço (14%). Os estudos vêm sobretudo das indústrias eletroeletrônica e automotiva, 28% deles usam exemplos hipotéticos, e a revisão não descreve como os artigos foram buscados e selecionados. Os métodos revisados são mais formais do que o necessário para uma associação escolar. <mark>O BidXchange usa uma soma ponderada simples de desempenhos normalizados, sem método formal para obter os pesos; a fórmula, os critérios eliminatórios, o desempate e um exemplo numérico estão na Seção 7.3.3.</mark>

---

## 2.5.6 Escolhas e limites do BidXchange

**Antes:**

b) Decisão por vários critérios, sem seleção automática. A instituição define pesos para preço, prazo e nota fiscal, o sistema ordena as propostas e uma pessoa confirma a escolha (Seção 7.3.3). A abordagem se baseou na entrevista, que indicou que o preço não é o único critério de compra (CELOTO, 2026). A revisão de Yıldız e Yayla (2015) mostra que prazo de entrega e preço estão entre os critérios mais usados, mas que a qualidade, que o BidXchange não pondera, é o mais frequente, e que os estudos usam métodos formais, como o AHP, para obter os pesos. Hanák, Marović e Jajac (2020) também observam que a escolha pode considerar critérios além do preço. Como limitação, o BidXchange usa apenas três critérios, não aplica método multicritério formal e não validou os pesos com usuários.

**Depois:**

b) Decisão por vários critérios, sem seleção automática. A instituição define pesos para preço, prazo e nota fiscal, o sistema ordena as propostas e uma pessoa confirma a escolha (Seção 7.3.3). A abordagem se baseou na entrevista, que indicou que o preço não é o único critério de compra (CELOTO, 2026). A revisão de Yıldız e Yayla (2015) mostra que prazo de entrega e preço estão entre os critérios mais usados, mas que a qualidade, que o BidXchange não pondera, é o mais frequente, e que os estudos usam métodos formais, como o AHP, para obter os pesos. Hanák, Marović e Jajac (2020) também observam que a escolha pode considerar critérios além do preço. Como limitação, o BidXchange usa apenas três critérios, não aplica método multicritério formal e não validou os pesos com usuários. <mark>A Seção 7.3.3 apresenta a fórmula e um exemplo numérico que mostra como a ordem muda com os pesos.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>A pontuação é uma soma ponderada simples. Para cada proposta i, cada critério recebe um desempenho de 0 a 100, calculado em relação às propostas comparadas na mesma cotação, conforme as fórmulas (1) a (3), e a pontuação final é a média ponderada da fórmula (4):</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>s_preço(i) = 100 × Pmín / P(i)     (1)</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>s_prazo(i) = 100 − 100 × [D(i) − Dmín] / [Dmáx − Dmín]     (2)</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>s_nota(i) = 100 se a proposta declara emissão de nota fiscal; 0 caso contrário     (3)</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>S(i) = Σ [w(c) × s_c(i)] / Σ w(c), somando apenas os critérios com w(c) > 0     (4)</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Nas fórmulas, P(i) é o valor da proposta e D(i) a data de entrega; Pmín é o menor valor, e Dmín e Dmáx são a data mais cedo e a mais tarde entre as propostas comparadas; w(c) é o peso do critério c, um número inteiro de 0 a 3 escolhido pela instituição, em que 0 exclui o critério. Quando todas as datas de entrega são iguais, s_prazo vale 100 para todas as propostas. O padrão é 3 para nota fiscal, 2 para preço e 1 para prazo, o que dá à nota fiscal metade da pontuação, ao preço um terço e ao prazo um sexto. Se todos os pesos forem 0, a pontuação é zero e a ordem passa a depender só do desempate.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Os limites funcionam como critérios eliminatórios: exigência de nota fiscal, ativa por padrão, valor máximo e data limite de entrega. A proposta que descumpre algum limite continua visível, mas vai para o fim da lista, sem posição, e não é indicada como a melhor proposta. Como Pmín, Dmín e Dmáx são calculados sobre todas as propostas comparadas, uma proposta eliminada ainda influencia o desempenho de preço e de prazo das demais.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>A ordenação coloca primeiro as propostas elegíveis e, entre elas, a maior pontuação S(i). Em caso de empate, a tela de comparação mantém a ordem em que as propostas são carregadas, que é a do menor valor e, depois, a do envio mais antigo. Já o registro de auditoria gravado na seleção recalcula a classificação com as propostas ordenadas pelo envio mais antigo. As duas regras podem divergir quando propostas de valores diferentes empatam na pontuação, o que fica registrado como ajuste a fazer. A classificação apoia a decisão, mas não seleciona sozinha: a escolha é confirmada por uma pessoa.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>A Tabela 2 aplica as fórmulas a uma cotação fictícia com três propostas, pesos padrão (3 para nota fiscal, 2 para preço e 1 para prazo, soma 6), nota fiscal exigida e valor máximo de R$ 1.000,00.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Tabela 2 – Exemplo de pontuação com dados fictícios</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Fonte: Elaborado pelos autores, 2026, com dados fictícios e as fórmulas (1) a (4).</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Para a proposta A, Pmín = R$ 700,00 e a faixa de datas vai de 08/12 a 14/12, com 6 dias: s_preço = 100 × 700 / 900 = 77,78, s_prazo = 100 − 100 × 2 / 6 = 66,67 e S = (3 × 100 + 2 × 77,78 + 1 × 66,67) / 6 = 87,04. A proposta C tem o menor valor e a entrega mais cedo, mas é eliminada por não emitir nota fiscal; mesmo assim, seu valor e sua data entram no cálculo de A e B.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>O sistema não faz análise de sensibilidade automática, mas a instituição pode alterar os pesos e ver a nova ordem na mesma tela. A Tabela 3 mostra que a escolha depende dos pesos: ao zerar o prazo e dar peso 3 ao preço e 1 à nota fiscal (soma 4), B passa à frente de A.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Tabela 3 – Sensibilidade da ordem aos pesos no exemplo da Tabela 2</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Fonte: Elaborado pelos autores, 2026, com dados fictícios. Valores arredondados para duas casas decimais.</mark>

---

## 7.3.3 Propostas, comparação e seleção (RF06 a RF10)

**Antes:**

(parágrafo novo)

**Depois:**

<mark>Essa normalização faz o desempenho de cada critério depender das outras propostas: a chegada de uma proposta nova, mesmo eliminada, pode mudar a ordem das anteriores. Os pesos são uma escala simples de 0 a 3, sem método formal de obtenção como o AHP (Seção 2.5.5), e não foram validados com usuários.</mark>

---

## Tabela 2 – Exemplo de pontuação com dados fictícios (nova, Seção 7.3.3)

<mark>Tabela inteira acrescentada.</mark>

| Proposta | Valor (R$) | Entrega | Nota fiscal | s_nota | s_preço | s_prazo | S(i) | Situação |
|---|---|---|---|---|---|---|---|---|
| A | 900,00 | 10/12 | Sim | 100 | 77,78 | 66,67 | 87,04 | 1º lugar |
| B | 800,00 | 14/12 | Sim | 100 | 87,50 | 0,00 | 79,17 | 2º lugar |
| C | 700,00 | 08/12 | Não | 0 | 100,00 | 100,00 | 50,00 | Eliminada: sem nota fiscal |

---

## Tabela 3 – Sensibilidade da ordem aos pesos no exemplo da Tabela 2 (nova, Seção 7.3.3)

<mark>Tabela inteira acrescentada.</mark>

| Pesos (nota, preço, prazo) | S(A) | S(B) | S(C) | Ordem das elegíveis |
|---|---|---|---|---|
| 3, 2, 1 (padrão) | 87,04 | 79,17 | 50,00 (eliminada) | A, B |
| 1, 3, 0 | 83,33 | 90,63 | 75,00 (eliminada) | B, A |

---

## SUMÁRIO

As entradas de 7.3.4 em diante avançaram 2 páginas (por exemplo, 8 PLANO DE TESTES passou de 60 para 62). Números calculados no LibreOffice; conferir no Word com "Atualizar campo > Atualizar apenas os números de página".

---

## Pontos para confirmação dos autores

- A fórmula foi tirada do código da revisão 34853e0: função rank_proposals_for_decision (servidor) e script da tela de comparação, que fazem o mesmo cálculo. Pesos de 0 a 3, padrão 3 (nota fiscal), 2 (preço) e 1 (prazo); nota fiscal exigida por padrão; valor máximo e data limite opcionais.
- O código usa o menor valor e as datas de todas as propostas comparadas, inclusive as eliminadas. O texto descreve esse comportamento como é, e não como deveria ser.
- O desempate difere entre a tela (menor valor, depois envio mais antigo) e o registro de auditoria da seleção (envio mais antigo). O texto declara a divergência como ajuste a fazer; vale abrir um cartão para corrigir no sistema.
- No exemplo, S(B) com pesos 1, 3, 0 é exatamente 90,625; a Tabela 3 mostra 90,63 (arredondamento comum), enquanto o registro de auditoria do sistema gravaria 90,62 e a tela mostraria 91 pontos.
- Os números foram conferidos com um script que reproduz o cálculo do sistema.
