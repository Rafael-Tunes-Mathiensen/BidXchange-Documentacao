# Atualização da monografia para a versão 3.0.0 do BidXchange

Os trechos alterados estão destacados com marca-texto.

## Elementos pré-textuais

**Antes:**

O BidXchange é uma plataforma web de cotação competitiva para compras em instituições de ensino. O objetivo foi desenvolver e verificar tecnicamente a publicação de cotações, o recebimento e a comparação de propostas e o registro das decisões de compra. A pesquisa aplicada partiu de uma entrevista com o presidente da Associação de Pais e Mestres (APM) da Etec Prefeito Alberto Feres para orientar o levantamento de requisitos. Analisou-se a viabilidade do projeto, e o sistema foi modelado com casos de uso e modelo entidade-relacionamento e implementado de forma iterativa com Python, Django e PostgreSQL. A instituição pode comparar propostas por critérios configuráveis e registrar a escolha. O sistema preserva as versões anteriores das propostas e registra os critérios e o resultado da comparação na decisão. Dos 31 requisitos funcionais, <mark>18</mark> estão integralmente <mark>implementados, 7 parcialmente e 6</mark> pendentes. Na execução da integração contínua da <mark>revisão verificada, passaram 348</mark> testes Django em cada versão do Python testada e <mark>67</mark> testes JavaScript. Dos 39 casos documentados para os requisitos, <mark>27</mark> tiveram o cenário aprovado; quanto à cobertura, <mark>20</mark> cobrem integralmente o requisito, <mark>9</mark> parcialmente e <mark>10</mark> ficaram sem cobertura. A verificação técnica demonstrou as funções examinadas. A redução de tempo e de retrabalho permanece como hipótese para um piloto com usuários.

**Depois:**

O BidXchange é uma plataforma web de cotação competitiva para compras em instituições de ensino. O objetivo foi desenvolver e verificar tecnicamente a publicação de cotações, o recebimento e a comparação de propostas e o registro das decisões de compra. A pesquisa aplicada partiu de uma entrevista com o presidente da Associação de Pais e Mestres (APM) da Etec Prefeito Alberto Feres para orientar o levantamento de requisitos. Analisou-se a viabilidade do projeto, e o sistema foi modelado com casos de uso e modelo entidade-relacionamento e implementado de forma iterativa com Python, Django e PostgreSQL. A instituição pode comparar propostas por critérios configuráveis e registrar a escolha. O sistema preserva as versões anteriores das propostas e registra os critérios e o resultado da comparação na decisão. Dos 31 requisitos funcionais, <mark>26</mark> estão integralmente <mark>implementados e 5 parcialmente, sem requisitos</mark> pendentes. Na execução da integração contínua da <mark>versão 3.0.0, passaram 450</mark> testes Django em cada versão do Python testada e <mark>70</mark> testes JavaScript. Dos 39 casos documentados para os requisitos, <mark>33</mark> tiveram o cenário aprovado; quanto à cobertura, <mark>28</mark> cobrem integralmente o requisito, <mark>7</mark> parcialmente e <mark>4</mark> ficaram sem cobertura. A verificação técnica demonstrou as funções examinadas. A redução de tempo e de retrabalho permanece como hipótese para um piloto com usuários.

---

## Elementos pré-textuais

**Antes:**

BidXchange is a web platform for competitive quotations in educational procurement. The aim was to develop and technically verify quotation publication, proposal submission and comparison, and procurement decision recording. This applied study began with an interview with the president of the Parent-Teacher Association (APM) of Etec Prefeito Alberto Feres to inform requirements elicitation. Feasibility was analyzed, and the system was modeled using use cases and an entity–relationship model and implemented iteratively with Python, Django and PostgreSQL. Institutions can compare proposals using configurable criteria and record their decisions. The system preserves previous proposal versions and records the criteria and comparison outcome in the decision record. Of the 31 functional requirements, <mark>18</mark> were fully <mark>implemented, 7 were partially</mark> implemented and <mark>6 remain</mark> pending. In the continuous integration run of <mark>the verified revision, 348</mark> Django tests passed on each Python version tested, and <mark>67</mark> JavaScript tests passed. Of the 39 documented requirements test cases, <mark>27</mark> had their scenario approved; in terms of coverage, <mark>20</mark> fully cover their requirement, <mark>9</mark> partially and <mark>10</mark> provide no coverage. Technical verification demonstrated the functions examined. Reductions in time and rework remain a hypothesis for a pilot study with users.

**Depois:**

BidXchange is a web platform for competitive quotations in educational procurement. The aim was to develop and technically verify quotation publication, proposal submission and comparison, and procurement decision recording. This applied study began with an interview with the president of the Parent-Teacher Association (APM) of Etec Prefeito Alberto Feres to inform requirements elicitation. Feasibility was analyzed, and the system was modeled using use cases and an entity–relationship model and implemented iteratively with Python, Django and PostgreSQL. Institutions can compare proposals using configurable criteria and record their decisions. The system preserves previous proposal versions and records the criteria and comparison outcome in the decision record. Of the 31 functional requirements, <mark>26</mark> were fully implemented and <mark>5 partially, with none</mark> pending. In the continuous integration run of <mark>version 3.0.0, 450</mark> Django tests passed on each Python version tested, and <mark>70</mark> JavaScript tests passed. Of the 39 documented requirements test cases, <mark>33</mark> had their scenario approved; in terms of coverage, <mark>28</mark> fully cover their requirement, <mark>7</mark> partially and <mark>4</mark> provide no coverage. Technical verification demonstrated the functions examined. Reductions in time and rework remain a hypothesis for a pilot study with users.

---

## 1.5 Metodologia de desenvolvimento

**Antes:**

O desenvolvimento foi iterativo e incremental. O código é mantido em um repositório Git com duas linhas principais: a develop, onde as alterações em desenvolvimento são integradas, e a main, que guarda as versões oficiais. Pela regra do projeto, toda alteração deve ser incorporada por meio de pull request, passar pelos testes automáticos e ser revisada. A Seção 8.1.2 registra uma execução da integração contínua no GitHub. A versão 2.0.0, a primeira oficial, foi publicada em 3 de novembro de 2026, <mark>e</mark> as versões 1.x permanecem como histórico do desenvolvimento (BIDXCHANGE, 2026d). A documentação do projeto é mantida em um repositório separado. A formatação desta monografia segue o Manual de Trabalho de Conclusão de Curso nas Etecs (CENTRO PAULA SOUZA, 2022). O trabalho é apresentado em grupo pelos três autores.

**Depois:**

O desenvolvimento foi iterativo e incremental. O código é mantido em um repositório Git com duas linhas principais: a develop, onde as alterações em desenvolvimento são integradas, e a main, que guarda as versões oficiais. Pela regra do projeto, toda alteração deve ser incorporada por meio de pull request, passar pelos testes automáticos e ser revisada. A Seção 8.1.2 registra uma execução da integração contínua no GitHub. A versão 2.0.0, a primeira oficial, foi publicada em 3 de novembro de 2026, <mark>seguida da 2.5.0, em 1º de dezembro, e da 3.0.0, em 2 de dezembro de 2026, que é a versão descrita neste trabalho;</mark> as versões 1.x permanecem como histórico do desenvolvimento (BIDXCHANGE, 2026d). A documentação do projeto é mantida em um repositório separado. A formatação desta monografia segue o Manual de Trabalho de Conclusão de Curso nas Etecs (CENTRO PAULA SOUZA, 2022). O trabalho é apresentado em grupo pelos três autores.

---

## 4.2.2 Viabilidade técnica

**Antes:**

A própria implementação demonstra a viabilidade técnica. Python, Django, PostgreSQL e Bootstrap são tecnologias consolidadas e bem documentadas, e a versão <mark>2.0.0</mark> foi aprovada em todos os testes automatizados (Capítulo 9). A hospedagem indicada no guia de implantação usa a Vercel com a Asynchronous Server Gateway Interface (ASGI), a interface de servidor assíncrono do Python, um PostgreSQL gerenciado e um Redis para o tempo real (BIDXCHANGE, 2026e). Permanecem por verificar, em ambiente de operação, a capacidade sob carga, a entrega de e-mails, a latência do tempo real e a restauração de backups (BIDXCHANGE DOCUMENTAÇÃO, 2026q).

**Depois:**

A própria implementação demonstra a viabilidade técnica. Python, Django, PostgreSQL e Bootstrap são tecnologias consolidadas e bem documentadas, e a versão <mark>3.0.0</mark> foi aprovada em todos os testes automatizados (Capítulo 9). A hospedagem indicada no guia de implantação usa a Vercel com a Asynchronous Server Gateway Interface (ASGI), a interface de servidor assíncrono do Python, um PostgreSQL gerenciado e um Redis para o tempo real (BIDXCHANGE, 2026e). Permanecem por verificar, em ambiente de operação, a capacidade sob carga, a entrega de e-mails, a latência do tempo real e a restauração de backups (BIDXCHANGE DOCUMENTAÇÃO, 2026q).

---

## 4.2.3 Viabilidade legal

**Antes:**

Na <mark>revisão 34853e0,</mark> há restrições de acesso por vínculo e papel, registro de <mark>ações</mark> e rotina de exclusão de contas pendentes elegíveis. O documento de viabilidade legal do projeto mapeia os dados, titulares, finalidades, acesso, compartilhamento, hipóteses legais e retenção. Os papéis de controlador e operador devem refletir quem decide e quem atua por instrução em cada operação (Autoridade Nacional de Proteção de Dados, 2022). Antes do piloto, a instituição e os responsáveis pelo serviço devem formalizar esses papéis e validar bases, prestadores efetivos, eventuais transferências internacionais, registro das operações, prazos e descarte, canal dos titulares e resposta a incidentes (BRASIL, 2018, arts. 15, 16, 33, 37, 41 e 48). O código fornece evidência dos controles implementados. A configuração em operação e a adequação institucional permanecem por confirmar.

**Depois:**

Na <mark>versão 3.0.0,</mark> há restrições de acesso por vínculo e papel, registro de <mark>ações, suspensão de contas pela equipe administrativa, com revogação das sessões,</mark> e rotina de exclusão de contas pendentes elegíveis. O documento de viabilidade legal do projeto mapeia os dados, titulares, finalidades, acesso, compartilhamento, hipóteses legais e retenção. Os papéis de controlador e operador devem refletir quem decide e quem atua por instrução em cada operação (Autoridade Nacional de Proteção de Dados, 2022). Antes do piloto, a instituição e os responsáveis pelo serviço devem formalizar esses papéis e validar bases, prestadores efetivos, eventuais transferências internacionais, registro das operações, prazos e descarte, canal dos titulares e resposta a incidentes (BRASIL, 2018, arts. 15, 16, 33, 37, 41 e 48). O código fornece evidência dos controles implementados. A configuração em operação e a adequação institucional permanecem por confirmar.

---

## 5.2.1 Requisitos funcionais

**Antes:**

Atendido significa que o ator previsto pode executar o fluxo com todas as regras do requisito. Parcial indica um fluxo disponível com regra ou etapa ausente. Pendente indica ausência de um percurso disponível ao ator, mesmo que haja código de apoio. <mark>Sem rota administrativa, RF13 (alterar contas) e RF24 (consultar usuários) estão pendentes. O RF17 também está pendente, pois a rota para consultar</mark> avaliações recebidas <mark>não existe na área do fornecedor.</mark> O RF12 foi reescrito para eliminar uma ambiguidade da versão original, que previa o encerramento "após 30 dias" sem indicar a data de referência, embora cada cotação tenha prazo configurável. A regra passa a usar a data de encerramento informada na criação da cotação (closes_at): ao atingi-la, o sistema impede novas propostas e atualizações e muda a cotação de Aberta para Aguardando decisão, estado em que a instituição ainda pode selecionar a proposta vencedora (RF10) ou encerrar sem escolha (RF11). O requisito <mark>segue pendente, porque esse estado e a transição automática não existem</mark> na versão <mark>2.0.0.</mark>

**Depois:**

Atendido significa que o ator previsto pode executar o fluxo com todas as regras do requisito. Parcial indica um fluxo disponível com regra ou etapa ausente. Pendente indica ausência de um percurso disponível ao ator, mesmo que haja código de apoio. <mark>Na versão 3.0.0, nenhum requisito está pendente: a equipe administrativa suspende e reativa contas (RF13) e consulta usuários e organizações (RF24), e o fornecedor consulta as</mark> avaliações recebidas <mark>(RF17).</mark> O RF12 foi reescrito para eliminar uma ambiguidade da versão original, que previa o encerramento "após 30 dias" sem indicar a data de referência, embora cada cotação tenha prazo configurável. A regra passa a usar a data de encerramento informada na criação da cotação (closes_at): ao atingi-la, o sistema impede novas propostas e atualizações e muda a cotação de Aberta para Aguardando decisão, estado em que a instituição ainda pode selecionar a proposta vencedora (RF10) ou encerrar sem escolha (RF11). O requisito <mark>é parcial: ao atingir closes_at, o sistema impede novas propostas, mas a cotação continua Aberta, e uma rotina diária a encerra sem escolha quando o prazo terminou há mais de 30 dias, janela configurável; o estado Aguardando decisão não existe</mark> na versão <mark>3.0.0.</mark>

---

## 5.3 Priorização de requisitos

**Antes:**

Dos 31 requisitos, <mark>18</mark> estão integralmente implementados, <mark>7</mark> parcialmente e <mark>6 pendentes.</mark> O percurso principal, do cadastro à seleção humana, é tecnicamente executável. Permanecem parciais a edição após <mark>publicação (RF04), o histórico (RF05),</mark> a exigência fiscal histórica <mark>(RF07) e</mark> a consulta individual a propostas de terceiros <mark>(RF09).</mark>

**Depois:**

Dos 31 requisitos, <mark>26</mark> estão integralmente implementados, <mark>5</mark> parcialmente e <mark>nenhum está pendente.</mark> O percurso principal, do cadastro à seleção humana, é tecnicamente executável. Permanecem parciais a edição após <mark>publicação, limitada à prorrogação do prazo (RF04),</mark> a exigência fiscal histórica <mark>(RF07),</mark> a consulta individual a propostas de terceiros <mark>(RF09), o encerramento ao fim do prazo, sem o estado Aguardando decisão (RF12), e a votação interna, que não trata da priorização de cotações (RF19).</mark>

---

## 5.3 Priorização de requisitos

**Antes:**

Tabela 1 – Prioridade dos requisitos funcionais e situação na versão <mark>2.0.0</mark>

**Depois:**

Tabela 1 – Prioridade dos requisitos funcionais e situação na versão <mark>3.0.0</mark>

---

## 6 MODELAGEM DE SISTEMA

**Antes:**

Este capítulo mostra como o sistema foi modelado: quem o utiliza e o que pode realizar, como cada caso de uso ocorre passo a passo e como os dados estão organizados. Os modelos descrevem a versão <mark>2.0.0</mark> e foram conferidos com o código (BIDXCHANGE DOCUMENTAÇÃO, 2026h).

**Depois:**

Este capítulo mostra como o sistema foi modelado: quem o utiliza e o que pode realizar, como cada caso de uso ocorre passo a passo e como os dados estão organizados. Os modelos descrevem a versão <mark>3.0.0</mark> e foram conferidos com o código (BIDXCHANGE DOCUMENTAÇÃO, 2026h).

---

## 6.1 Diagrama de caso de uso

**Antes:**

O sistema tem quatro atores: a pessoa não autenticada, a instituição de ensino, o fornecedor e a equipe BidXchange, responsável pela administração. Instituição e fornecedor agem por meio dos membros de suas equipes, e cada ação depende do papel do membro na organização: administrador, solicitante, aprovador ou membro. As Figuras 1 a 4 mostram os 28 casos de uso (CU), divididos por área, cada um com o requisito que atende. <mark>Os</mark> casos tracejados <mark>são os pendentes, cujo requisito ainda não está</mark> disponível na aplicação (BIDXCHANGE DOCUMENTAÇÃO, 2026f). Contatar suporte (CU19) só é iniciado por membro autenticado da instituição ou do fornecedor: a página pública de suporte apenas orienta o usuário e o direciona à tela de entrada, e o chamado é registrado com o usuário autenticado como solicitante. Recuperar ou alterar a senha (CU27) vale para qualquer usuário cadastrado, de instituição ou de fornecedor. A numeração tem duas lacunas, CU10 e CU22, e a rastreabilidade completa está no Apêndice F. O CU22 (desfavoritar fornecedor) foi incorporado ao CU21 (gerenciar fornecedores favoritos). O CU10 resulta de um erro de numeração na primeira versão do documento de fluxos de eventos, em que o caso "Enviar proposta", situado entre o CU09 e o CU11, recebeu também o número CU09. Ao reunir os dois casos no CU09 (enviar ou atualizar proposta), o identificador CU10 deixou de ser utilizado. O RF12, encerramento automático, <mark>ainda</mark> não tem caso de <mark>uso.</mark>

**Depois:**

O sistema tem quatro atores: a pessoa não autenticada, a instituição de ensino, o fornecedor e a equipe BidXchange, responsável pela administração. Instituição e fornecedor agem por meio dos membros de suas equipes, e cada ação depende do papel do membro na organização: administrador, solicitante, aprovador ou membro. As Figuras 1 a 4 mostram os 28 casos de uso (CU), divididos por área, cada um com o requisito que atende. <mark>As figuras foram elaboradas sobre a versão 2.0.0, e os</mark> casos tracejados <mark>indicam os que estavam pendentes naquela versão; na versão 3.0.0, todos os casos de uso têm percurso</mark> disponível na aplicação <mark>(Apêndice F)</mark> (BIDXCHANGE DOCUMENTAÇÃO, 2026f). Contatar suporte (CU19) só é iniciado por membro autenticado da instituição ou do fornecedor: a página pública de suporte apenas orienta o usuário e o direciona à tela de entrada, e o chamado é registrado com o usuário autenticado como solicitante. Recuperar ou alterar a senha (CU27) vale para qualquer usuário cadastrado, de instituição ou de fornecedor. A numeração tem duas lacunas, CU10 e CU22, e a rastreabilidade completa está no Apêndice F. O CU22 (desfavoritar fornecedor) foi incorporado ao CU21 (gerenciar fornecedores favoritos). O CU10 resulta de um erro de numeração na primeira versão do documento de fluxos de eventos, em que o caso "Enviar proposta", situado entre o CU09 e o CU11, recebeu também o número CU09. Ao reunir os dois casos no CU09 (enviar ou atualizar proposta), o identificador CU10 deixou de ser utilizado. O RF12, encerramento automático, <mark>é executado por uma rotina do sistema e</mark> não tem caso de <mark>uso próprio; seu efeito aparece no CU14.</mark>

---

## 6.2 Fluxo de eventos dos casos de uso

**Antes:**

A Figura 5 mostra os estados da cotação, da proposta e da votação interna na versão <mark>2.0.0,</mark> e o Apêndice G detalha cada transição, com o evento, quem a dispara, a condição e o caso de uso. A cotação é criada como rascunho ou, quando a instituição escolhe criar e publicar de uma vez, já aberta. O rascunho pode ser editado, publicado, quando passa a aberta, ou cancelado. Só o rascunho pode ser cancelado: a cotação aberta deixa esse estado de duas maneiras, encerrada com escolha (CU15) ou encerrada sem escolha (CU14). Criar, publicar, editar e encerrar cabem ao proprietário e ao solicitante da instituição, e selecionar a proposta cabe ao proprietário e ao aprovador.

**Depois:**

A Figura 5 mostra os estados da cotação, da proposta e da votação interna na versão <mark>3.0.0,</mark> e o Apêndice G detalha cada transição, com o evento, quem a dispara, a condição e o caso de uso. A cotação é criada como rascunho ou, quando a instituição escolhe criar e publicar de uma vez, já aberta. O rascunho pode ser editado, publicado, quando passa a aberta, ou cancelado. Só o rascunho pode ser cancelado: a cotação aberta deixa esse estado de duas maneiras, encerrada com escolha (CU15) ou encerrada sem escolha (CU14). Criar, publicar, editar e encerrar cabem ao proprietário e ao solicitante da instituição, e selecionar a proposta cabe ao proprietário e ao aprovador.

---

## 6.2 Fluxo de eventos dos casos de uso

**Antes:**

O prazo da cotação não muda o <mark>estado.</mark> Passado o prazo, o sistema deixa de aceitar novas propostas, <mark>mas</mark> a cotação continua aberta até que uma pessoa a encerre ou selecione uma <mark>proposta, porque a mudança automática para</mark> Aguardando decisão, <mark>prevista</mark> no RF12, não <mark>está implementada.</mark> A seleção também não depende do prazo: o código só exige que a cotação esteja aberta. Não existem suspensão nem reabertura, e não há cancelamento de cotação já publicada: o que existe é o encerramento sem escolha. Por isso esses pontos aparecem tracejados ou em nota na figura, e não como comportamento do sistema.

**Depois:**

O prazo da cotação não muda o <mark>estado de imediato.</mark> Passado o prazo, o sistema deixa de aceitar novas propostas, <mark>e</mark> a cotação continua aberta até que uma pessoa a encerre ou selecione uma <mark>proposta. Se ninguém agir, uma rotina diária a encerra sem escolha quando o prazo terminou há mais de 30 dias, janela configurável. O estado</mark> Aguardando decisão, <mark>previsto</mark> no RF12, não <mark>foi implementado.</mark> A seleção também não depende do prazo: o código só exige que a cotação esteja aberta. <mark>Depois da publicação, a instituição pode prorrogar o prazo de recebimento, sem mudança de estado.</mark> Não existem suspensão nem reabertura, e não há cancelamento de cotação já publicada: o que existe é o encerramento sem escolha. Por isso esses pontos aparecem tracejados ou em nota na figura, e não como comportamento do sistema.

---

## 6.3.1 Modelo conceitual

**Antes:**

Os chamados de suporte, as notificações e os eventos de auditoria deixaram de ser representados de forma isolada. O chamado é aberto por um usuário e pode apontar para a categoria criada a partir de um pedido. A notificação tem usuário ou organização como destino. O evento de auditoria registra o usuário autor e cita a entidade afetada por tipo e identificador, sem chave estrangeira. O Apêndice H traz cada relação com a cardinalidade, a regra e a origem no código, e as cardinalidades conferem com o modelo lógico (Seção 6.3.2).

**Depois:**

Os chamados de suporte, as notificações e os eventos de auditoria deixaram de ser representados de forma isolada. O chamado é aberto por um usuário e pode apontar para a categoria criada a partir de um pedido. A notificação tem usuário ou organização como destino. O evento de auditoria registra o usuário autor e cita a entidade afetada por tipo e identificador, sem chave estrangeira. <mark>Na versão 3.0.0, o chamado pode ter um anexo, a instituição envia convites a fornecedores por e-mail e a equipe administrativa guarda relatórios, que registram filtros e contagens sem chave estrangeira.</mark> O Apêndice H traz cada relação com a cardinalidade, a regra e a origem no código, e as cardinalidades conferem com o modelo lógico (Seção 6.3.2).

---

## 6.3.2 Modelo lógico

**Antes:**

O modelo lógico (Figura 7) traduz as entidades em tabelas, com chaves primárias (PK) e estrangeiras (FK). O banco tem <mark>23</mark> tabelas de domínio, além das tabelas internas do Django, descritas no dicionário de dados do Apêndice D. Quase todas usam identificadores do tipo Universally Unique Identifier (UUID); a exceção é a tabela de controle de tentativas de login, que usa uma chave textual.

**Depois:**

O modelo lógico (Figura 7) traduz as entidades em tabelas, com chaves primárias (PK) e estrangeiras (FK). O banco tem <mark>26</mark> tabelas de domínio, além das tabelas internas do Django, descritas no dicionário de dados do Apêndice D. Quase todas usam identificadores do tipo Universally Unique Identifier (UUID); a exceção é a tabela de controle de tentativas de login, que usa uma chave textual.

---

## 7 IMPLEMENTAÇÃO

**Antes:**

Este capítulo descreve como o BidXchange foi construído: as tecnologias, a organização do código e as principais funcionalidades, cada uma ligada aos requisitos que atende. Os dados valem para a versão <mark>2.0.0.</mark>

**Depois:**

Este capítulo descreve como o BidXchange foi construído: as tecnologias, a organização do código e as principais funcionalidades, cada uma ligada aos requisitos que atende. Os dados valem para a versão <mark>3.0.0.</mark>

---

## 7.2.5 Filas e rotinas em segundo plano

**Antes:**

O arquivo vercel.json agenda <mark>uma única rotina:</mark> a remoção diária, às 03:00 UTC, de cadastros sem confirmação de e-mail há pelo menos três dias. O reenvio de e-mails pendentes possui comando e endereço de cron documentados, mas não consta nesse agendamento. O repositório também não tem fluxo de automação com agendamento nem outro programador de tarefas. Como a existência de um agendador externo não foi verificada, sem ele as mensagens cuja primeira tentativa falhou permanecem pendentes (BIDXCHANGE, 2026e).

**Depois:**

O arquivo vercel.json agenda <mark>duas rotinas:</mark> a remoção diária, às 03:00 UTC, de cadastros sem confirmação de e-mail há pelo menos três <mark>dias, e o encerramento diário, às 03:30 UTC, das cotações abertas cujo prazo terminou há mais de 30</mark> dias. O reenvio de e-mails pendentes possui comando e endereço de cron documentados, mas não consta nesse agendamento. O repositório também não tem fluxo de automação com agendamento nem outro programador de tarefas. Como a existência de um agendador externo não foi verificada, sem ele as mensagens cuja primeira tentativa falhou permanecem pendentes (BIDXCHANGE, 2026e).

---

## 7.2.5 Filas e rotinas em segundo plano

**Antes:**

Quanto às cotações, <mark>nenhuma rotina as encerra quando o</mark> prazo (closes_at) <mark>é atingido. O encerramento ocorre por ação do usuário. Depois do prazo,</mark> a cotação deixa de aceitar propostas porque a verificação compara o prazo com a hora atual, mas o status continua <mark>aberto até o encerramento manual. Pelo RF12, uma rotina deveria mudar a cotação</mark> para Aguardando decisão ao atingir <mark>closes_at; essa rotina ainda não existe. Por isso este trabalho não afirma que as cotações se encerram automaticamente, o que coincide com a limitação apontada na Seção 9.3.</mark> Dependem de confirmação em ambiente de operação:

**Depois:**

Quanto às cotações, <mark>a rotina close_expired_quotes, acionada pelo endereço de cron ou por comando, encerra sem escolha as cotações abertas cujo</mark> prazo (closes_at) <mark>terminou há mais de 30 dias, valor configurável, com registro em auditoria e aviso à instituição e aos fornecedores, até 200 cotações por execução. Antes disso,</mark> a cotação deixa de aceitar propostas porque a verificação compara o prazo com a hora atual, mas o status continua <mark>aberto, e a instituição ainda pode selecionar a proposta ou encerrar sem escolha. O RF12 prevê a mudança</mark> para Aguardando decisão ao atingir <mark>closes_at, estado que não existe; por isso o requisito é parcial (Seção 5.3).</mark> Dependem de confirmação em ambiente de operação:

---

## 7.2.5 Filas e rotinas em segundo plano

**Antes:**

a) se <mark>o cron diário</mark> de contas pendentes <mark>está ativo</mark> na Vercel;

**Depois:**

a) se <mark>os crons diários</mark> de contas pendentes <mark>e de encerramento de cotações estão ativos</mark> na Vercel;

---

## 7.3 Principais funcionalidades

**Antes:**

As telas a seguir foram capturadas do sistema em execução local, com dados fictícios criados exclusivamente para este <mark>trabalho.</mark>

**Depois:**

As telas a seguir foram capturadas do sistema em execução local, com dados fictícios criados exclusivamente para este <mark>trabalho, na versão 2.0.0. As funções acrescentadas nas versões 2.5.0 e 3.0.0 são descritas no texto, sem captura própria.</mark>

---

## 7.3.2 Publicação e gestão de cotações (RF03, RF04, RF05 e RF11)

**Antes:**

A instituição cria a cotação em um assistente de três etapas: pedido, prazos e revisão. O assistente valida cada etapa, guarda o progresso no navegador e permite salvar um rascunho ou publicar (BIDXCHANGE, 2026b). Para publicar, o encerramento deve estar pelo menos uma hora à frente do momento da publicação, e a entrega não pode ser anterior ao encerramento. Enquanto estiver aberta, a cotação pode ser encerrada sem <mark>escolha.</mark> As Figuras 11 e 12 mostram o assistente e a lista de cotações da instituição.

**Depois:**

A instituição cria a cotação em um assistente de três etapas: pedido, prazos e revisão. O assistente valida cada etapa, guarda o progresso no navegador e permite salvar um rascunho ou publicar (BIDXCHANGE, 2026b). Para publicar, o encerramento deve estar pelo menos uma hora à frente do momento da publicação, e a entrega não pode ser anterior ao encerramento. <mark>Depois da publicação, a instituição pode prorrogar o prazo de recebimento, e os fornecedores que já enviaram proposta são avisados; os demais dados não podem ser alterados (RF04 parcial).</mark> Enquanto estiver aberta, a cotação pode ser encerrada sem <mark>escolha, e a rotina diária da Seção 7.2.5 encerra sem escolha a que ficar sem decisão por mais de 30 dias após o prazo. O histórico da cotação mostra à instituição as versões das propostas e a decisão registrada, e ao fornecedor apenas as próprias versões (RF05).</mark> As Figuras 11 e 12 mostram o assistente e a lista de cotações da instituição.

---

## 7.3.4 Decisão em equipe e negociação (RF16, RF18 a RF20 e RF25)

**Antes:**

O administrador convida membros por e-mail e define se cada um é solicitante, aprovador ou membro (Figura 16). A instituição pode abrir uma votação interna sobre as propostas ativas, na qual participantes escolhidos votam e acompanham o resultado (Figura 17), e pode marcar fornecedores de confiança como favoritos. Depois da seleção, o sistema abre uma conversa privada com o fornecedor escolhido (Figura 18), e a instituição pode avaliá-lo com uma nota de 1 a 5.

**Depois:**

O administrador convida membros por e-mail e define se cada um é solicitante, aprovador ou membro (Figura 16). A instituição pode abrir uma votação interna sobre as propostas ativas, na qual participantes escolhidos votam e acompanham o resultado (Figura 17), e pode marcar fornecedores de confiança como favoritos. Depois da seleção, o sistema abre uma conversa privada com o fornecedor escolhido (Figura 18), e a instituição pode avaliá-lo com uma nota de 1 a 5. <mark>O fornecedor consulta as avaliações recebidas, com a nota média, o total e os comentários (RF17). A instituição também pode convidar fornecedores por e-mail para se cadastrarem, função sem requisito correspondente (Apêndice I).</mark>

---

## 7.3.6 Suporte, administração e telas pequenas (RF14, RF15, RF21 e RNF06)

**Antes:**

Usuários autenticados abrem chamados de suporte, e o fornecedor pode pedir a inclusão de uma nova categoria, que a equipe BidXchange aprova, edita ou recusa. A equipe administrativa vê indicadores e a fila de chamados (Figuras 19 e <mark>20).</mark> A interface usa estilos responsivos, e a Figura 21 mostra a lista de cotações em largura de celular. A conferência em uma matriz completa de dispositivos e navegadores ainda não foi feita (Seção 9.3).

**Depois:**

Usuários autenticados abrem chamados de suporte, <mark>com um anexo opcional em PDF, PNG, JPG ou TXT de até 2 MB,</mark> e o fornecedor pode pedir a inclusão de uma nova categoria, que a equipe BidXchange aprova, edita ou recusa. A equipe administrativa vê indicadores e a fila de chamados (Figuras 19 e <mark>20), gera relatórios filtrados por assunto, período e situação, guarda-os em histórico e os exporta em CSV (RF21 a RF23), consulta usuários e organizações (RF24) e suspende ou reativa contas (RF13); essas telas foram acrescentadas depois das capturas.</mark> A interface usa estilos responsivos, e a Figura 21 mostra a lista de cotações em largura de celular. A conferência em uma matriz completa de dispositivos e navegadores ainda não foi feita (Seção 9.3).

---

## 8.1 Estratégia de testes

**Antes:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados do Capítulo 9 vêm da execução nº <mark>293</mark> da integração contínua, de <mark>11 de novembro</mark> de 2026, na revisão <mark>34853e0</mark> (Seção 8.1.2 e Apêndice J). A quantidade de testes informa o volume de verificações executadas, mas não é, por si só, indicador de qualidade: o que importa é quais riscos cada tipo de teste cobre e quais ficam sem verificação, como mostra a matriz da Seção 8.5.

**Depois:**

O projeto combina verificações estáticas, testes do servidor e testes de interface. A Seção 8.1.2 apresenta a execução do GitHub Actions. Os resultados do Capítulo 9 vêm da execução nº <mark>347</mark> da integração contínua, de <mark>2 de dezembro</mark> de 2026, na revisão <mark>7478b86, versão 3.0.0</mark> (Seção 8.1.2 e Apêndice J). A quantidade de testes informa o volume de verificações executadas, mas não é, por si só, indicador de qualidade: o que importa é quais riscos cada tipo de teste cobre e quais ficam sem verificação, como mostra a matriz da Seção 8.5.

---

## 8.1.1 Objetivo e escopo

**Antes:**

O objetivo do plano é registrar o que cada caso verifica na versão <mark>2.0.0</mark> e identificar requisitos ou critérios sem evidência. Estão no escopo os 31 requisitos funcionais e os 8 não funcionais, nos dois aplicativos Django (accounts e bidxchange), na configuração do projeto e nos scripts de interface.

**Depois:**

O objetivo do plano é registrar o que cada caso verifica na versão <mark>3.0.0</mark> e identificar requisitos ou critérios sem evidência. Estão no escopo os 31 requisitos funcionais e os 8 não funcionais, nos dois aplicativos Django (accounts e bidxchange), na configuração do projeto e nos scripts de interface.

---

## 8.1.2 Ambiente, ferramentas e dados

**Antes:**

As verificações são organizadas em perfis por um script do próprio projeto. A evidência adotada é a execução nº <mark>293</mark> do Harness CI (fluxo django.yml), iniciada em <mark>11 de novembro</mark> de 2026, às <mark>20h25</mark> (horário de Brasília), pelo envio da revisão <mark>34853e0</mark> à branch <mark>develop. Essa revisão é a versão 2.0.0 acrescida dos testes de requisitos criados neste trabalho, a mesma composição de código usada nos resultados.</mark> Os cinco jobs foram aprovados em 3 min <mark>15</mark> s. Em Ubuntu 26.04, passaram <mark>67</mark> testes JavaScript (Node 24.15.0) e, em cada ambiente Python 3.12.16, 3.13.18 e 3.14.10, <mark>348</mark> testes Django e <mark>cinco</mark> do harness (PostgreSQL 18). <mark>A execução</mark> nº 289 <mark>validou a revisão 1aa8783.</mark> O Apêndice J registra o hash completo da revisão, a data, os comandos, as versões e o resultado de cada job, e os registros (logs) <mark>completos dos cinco jobs foram arquivados junto à documentação do projeto. A mesma verificação também foi executada localmente na mesma data, mas sua saída não foi arquivada e não é usada como evidência.</mark>

**Depois:**

As verificações são organizadas em perfis por um script do próprio projeto. A evidência adotada é a execução nº <mark>347</mark> do Harness CI (fluxo django.yml), iniciada em <mark>2 de dezembro</mark> de 2026, às <mark>00h47</mark> (horário de Brasília), pelo envio da revisão <mark>7478b86</mark> à branch <mark>main, que corresponde à versão 3.0.0.</mark> Os cinco jobs foram aprovados em 3 min <mark>52</mark> s. Em Ubuntu 26.04, passaram <mark>70</mark> testes JavaScript (Node 24.15.0) e, em cada ambiente Python 3.12.16, 3.13.18 e 3.14.10, <mark>450</mark> testes Django e <mark>dez</mark> do harness (PostgreSQL 18). <mark>As execuções</mark> nº 289 <mark>e nº 293 validaram revisões da versão 2.0.0.</mark> O Apêndice J registra o hash completo da revisão, a data, os comandos, as versões e o resultado de cada job, e os registros (logs) <mark>dos jobs estão disponíveis na página da execução.</mark>

---

## 8.1.3 Responsáveis e execução

**Antes:**

Os autores escrevem e executam os testes de suas alterações e revisam cada pull request (Seção 1.5). A verificação usada nos resultados é a execução nº <mark>293</mark> da integração contínua, de <mark>11 de novembro</mark> de 2026 (Seção 8.1.2). O Harness CI é acionado em envios e pull requests para develop e main.

**Depois:**

Os autores escrevem e executam os testes de suas alterações e revisam cada pull request (Seção 1.5). A verificação usada nos resultados é a execução nº <mark>347</mark> da integração contínua, de <mark>2 de dezembro</mark> de 2026 (Seção 8.1.2). O Harness CI é acionado em envios e pull requests para develop e main.

---

## 8.2 Casos de teste

**Antes:**

O Quadro 14 separa duas dimensões. Em Resultado do cenário executado, aprovado indica sucesso no cenário executado; para RNF08, a aprovação decorre de inspeção do código. <mark>Não executável indica ausência de percurso para RF12, RF13, RF17, RF22, RF23 e RF24.</mark> Não medido indica ausência de medição em operação (RNF01, RNF02, RNF05 e RNF07). RNF04 teve aprovação parcial e RNF06, verificação manual em uma única largura. Em Cobertura do requisito, indica-se quanto do requisito o cenário comprova: CT04, <mark>CT05,</mark> CT07, CT09, <mark>CT14, CT19 e CT21</mark> têm cenário aprovado, mas cobrem apenas parcialmente RF04, <mark>RF05,</mark> RF07, RF09, <mark>RF14, RF19 e RF21,</mark> classificados como parciais no Quadro 5.

**Depois:**

O Quadro 14 separa duas dimensões. Em Resultado do cenário executado, aprovado indica sucesso no cenário executado; para RNF08, a aprovação decorre de inspeção do código. Não medido indica ausência de medição em operação (RNF01, RNF02, RNF05 e RNF07). RNF04 teve aprovação parcial e RNF06, verificação manual em uma única largura. Em Cobertura do requisito, indica-se quanto do requisito o cenário comprova: CT04, CT07, CT09, <mark>CT12 e CT19</mark> têm cenário aprovado, mas cobrem apenas parcialmente RF04, RF07, RF09, <mark>RF12 e RF19,</mark> classificados como parciais no Quadro 5.

---

## 8.4 Rastreabilidade e registro dos resultados

**Antes:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro 16 resume a execução nº <mark>293</mark> da integração contínua, detalhada no Apêndice J.

**Depois:**

Validado por usuário exige participante do público previsto, tarefa, critério de aceitação e retorno registrado. Medido em operação exige métrica, ambiente, período, procedimento e resultado registrados. A matriz documenta essas dimensões em separado. O Quadro 16 resume a execução nº <mark>347</mark> da integração contínua, detalhada no Apêndice J.

---

## 8.5 Riscos do plano

**Antes:**

c) Casos <mark>sem percurso executável. RF12, RF13, RF17, RF22, RF23 e RF24 dependem de implementação disponível para os atores previstos.</mark>

**Depois:**

c) Casos <mark>com cobertura parcial. CT04, CT07, CT09, CT12 e CT19 aprovam o cenário executado, mas os requisitos correspondentes têm regras ou etapas ainda não implementadas.</mark>

---

## 8.5 Riscos do plano

**Antes:**

Fonte: Elaborado pelos autores, 2026, com base no código de testes da revisão <mark>34853e0</mark> (BIDXCHANGE, 2026c).

**Depois:**

Fonte: Elaborado pelos autores, 2026, com base no código de testes da revisão <mark>7478b86</mark> (BIDXCHANGE, 2026c).

---

## 8.5 Riscos do plano

**Antes:**

A contagem de <mark>415</mark> testes continua registrada nas Seções 8.1.2 e 9.1, mas deve ser lida junto com o Quadro 15. Ela mostra quantas verificações passaram, e não quanto do código foi exercitado nem se o sistema funciona em navegadores reais, sob carga ou com tecnologias assistivas. Esses aspectos permanecem como trabalho futuro.

**Depois:**

A contagem de <mark>520</mark> testes continua registrada nas Seções 8.1.2 e 9.1, mas deve ser lida junto com o Quadro 15. Ela mostra quantas verificações passaram, e não quanto do código foi exercitado nem se o sistema funciona em navegadores reais, sob carga ou com tecnologias assistivas. Esses aspectos permanecem como trabalho futuro.

---

## 9.1 Avaliação da solução proposta

**Antes:**

A verificação usada como evidência é a execução nº <mark>293</mark> da integração contínua, de <mark>11 de novembro</mark> de 2026, sobre a revisão <mark>34853e0,</mark> que corresponde à versão <mark>2.0.0 acrescida dos testes de requisitos criados neste trabalho,</mark> com PostgreSQL 18 (Apêndice J). O Quadro 16 resume os resultados.

**Depois:**

A verificação usada como evidência é a execução nº <mark>347</mark> da integração contínua, de <mark>2 de dezembro</mark> de 2026, sobre a revisão <mark>7478b86,</mark> que corresponde à versão <mark>3.0.0,</mark> com PostgreSQL 18 (Apêndice J). O Quadro 16 resume os resultados.

---

## 9.1 Avaliação da solução proposta

**Antes:**

Fonte: Elaborado pelos autores, 2026, com base na execução nº <mark>293</mark> da integração contínua, de <mark>11 de novembro</mark> de 2026 (Apêndice J).

**Depois:**

Fonte: Elaborado pelos autores, 2026, com base na execução nº <mark>347</mark> da integração contínua, de <mark>2 de dezembro</mark> de 2026 (Apêndice J).

---

## 9.1 Avaliação da solução proposta

**Antes:**

A execução nº <mark>293</mark> aprovou, em cada versão do Python, <mark>348</mark> testes Django, que somados aos <mark>67</mark> testes JavaScript formam os <mark>415</mark> testes da verificação, incluindo 21 testes dedicados acrescentados no trabalho. Dos 39 casos, <mark>27</mark> tiveram o cenário aprovado, 1 aprovado em parte, <mark>6 não executáveis,</mark> 4 não medidos e 1 verificado manualmente em parte (Quadro 14). Quanto à cobertura, <mark>20</mark> casos cobrem integralmente o requisito, <mark>9</mark> cobrem parcialmente (RF04, <mark>RF05,</mark> RF07, RF09, <mark>RF14, RF19, RF21,</mark> RNF04 e RNF06) e <mark>10</mark> não oferecem <mark>cobertura (6 não executáveis e 4 não medidos).</mark> O percurso de cadastro, cotação, proposta, comparação, seleção e conversa é executável, com as lacunas do Quadro 5. Um caso aprovado cobre seu cenário, inclusive quando o requisito permanece parcial. As metas de operação seguem sem aceite por falta de medição.

**Depois:**

A execução nº <mark>347</mark> aprovou, em cada versão do Python, <mark>450</mark> testes Django, que somados aos <mark>70</mark> testes JavaScript formam os <mark>520</mark> testes da verificação, incluindo <mark>os</mark> 21 testes dedicados acrescentados no trabalho. Dos 39 casos, <mark>33</mark> tiveram o cenário aprovado, 1 aprovado em parte, 4 não medidos e 1 verificado manualmente em parte (Quadro 14). Quanto à cobertura, <mark>28</mark> casos cobrem integralmente o requisito, <mark>7</mark> cobrem parcialmente (RF04, RF07, RF09, <mark>RF12, RF19,</mark> RNF04 e RNF06) e <mark>4</mark> não oferecem <mark>cobertura, por falta de medição.</mark> O percurso de cadastro, cotação, proposta, comparação, seleção e conversa é executável, com as lacunas do Quadro 5. Um caso aprovado cobre seu cenário, inclusive quando o requisito permanece parcial. As metas de operação seguem sem aceite por falta de medição.

---

## 9.2 Comparação com objetivos iniciais

**Antes:**

O núcleo do objetivo geral (Seção 1.3.2) foi atingido no escopo da verificação técnica, com as limitações funcionais e operacionais registradas: <mark>seis</mark> requisitos funcionais <mark>pendentes, sete</mark> parciais, metas de operação não medidas e ausência de piloto com usuários (Seção 9.3). Os resultados se referem às funções examinadas pelos testes e pela apresentação das telas.

**Depois:**

O núcleo do objetivo geral (Seção 1.3.2) foi atingido no escopo da verificação técnica, com as limitações funcionais e operacionais registradas: <mark>cinco</mark> requisitos funcionais parciais, metas de operação não medidas e ausência de piloto com usuários (Seção 9.3). Os resultados se referem às funções examinadas pelos testes e pela apresentação das telas.

---

## 9.3 Limitações encontradas

**Antes:**

d) <mark>Seis requisitos não estão disponíveis na aplicação (RF12, RF13, RF17, RF22, RF23 e RF24) e sete estão incompletos.</mark> Entre eles estão <mark>o encerramento automático (Seção 7.2.5), os relatórios e</mark> a confirmação da validade da nota fiscal, que o entrevistado citou como <mark>importantes.</mark>

**Depois:**

d) <mark>Cinco requisitos estão incompletos (RF04, RF07, RF09, RF12 e RF19).</mark> Entre eles estão a confirmação da validade da nota fiscal, que o entrevistado citou como <mark>importante, e o estado Aguardando decisão ao fim do prazo, que a versão 3.0.0 substitui pelo encerramento sem escolha 30 dias depois do prazo (Seção 7.2.5).</mark>

---

## 9.3 Limitações encontradas

**Antes:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados na revisão 34853e0, aprovada na integração contínua Harness CI nº <mark>293. Os 415</mark> testes do Quadro 16 correspondem a essa execução, cujos comandos, versões e resultados estão no Apêndice J. A <mark>saída da execução local da mesma data não foi arquivada e não é usada como evidência. A</mark> integração contínua não executa testes em navegador real nem mede cobertura de código (Seção 8.5).

**Depois:**

h) CT11 (classe CloseQuoteWithoutWinnerTests) e CT16 (SupplierReviewTests) têm testes dedicados <mark>acrescentados neste trabalho</mark> na revisão 34853e0, <mark>mantidos na versão 3.0.0,</mark> aprovada na integração contínua Harness CI nº <mark>347. Os 520</mark> testes do Quadro 16 correspondem a essa execução, cujos comandos, versões e resultados estão no Apêndice J. A integração contínua não executa testes em navegador real nem mede cobertura de código (Seção 8.5).

---

## 9.3 Limitações encontradas

**Antes:**

i) Alguns artefatos têm origem incompleta: os arquivos originais do diagrama de camadas (Figura 8) e das capturas de tela (Figuras 9 a 21) não estão no repositório de documentação (Apêndice E).

**Depois:**

i) Alguns artefatos têm origem incompleta: os arquivos originais do diagrama de camadas (Figura 8) e das capturas de tela (Figuras 9 a 21) não estão no repositório de documentação (Apêndice E). <mark>As capturas e os diagramas de casos de uso (Figuras 1 a 4) foram feitos na versão 2.0.0 e não mostram as funções acrescentadas nas versões 2.5.0 e 3.0.0.</mark>

---

## 9.3 Limitações encontradas

**Antes:**

k) O catálogo de requisitos não cobre todas as funções do código: <mark>17</mark> funções não têm requisito mapeado ou só são cobertas em parte (Apêndice I), e o inventário foi feito por leitura das rotas e dos módulos.

**Depois:**

k) O catálogo de requisitos não cobre todas as funções do código: <mark>18</mark> funções não têm requisito mapeado ou só são cobertas em parte (Apêndice I), e o inventário foi feito por leitura das rotas e dos módulos.

---

## 10.1 Considerações finais

**Antes:**

A instituição publica a cotação, recebe propostas, compara as versões ativas por critérios configuráveis e registra a escolha feita pela equipe. As telas apresentam a sequência disponível para a instituição e o fornecedor. A execução nº <mark>293</mark> da integração contínua aprovou <mark>348</mark> testes Django em cada versão do Python e <mark>67</mark> testes JavaScript (Seção 9.1). Dos 39 casos de teste, <mark>27</mark> tiveram o cenário aprovado, mas apenas <mark>20</mark> cobrem integralmente o requisito; <mark>9</mark> cobrem parcialmente e <mark>10</mark> ficaram sem cobertura. O percurso é tecnicamente executável com as lacunas do Quadro 5, entre elas a exigência fiscal do RF07.

**Depois:**

A instituição publica a cotação, recebe propostas, compara as versões ativas por critérios configuráveis e registra a escolha feita pela equipe. As telas apresentam a sequência disponível para a instituição e o fornecedor. A execução nº <mark>347</mark> da integração contínua aprovou <mark>450</mark> testes Django em cada versão do Python e <mark>70</mark> testes JavaScript (Seção 9.1). Dos 39 casos de teste, <mark>33</mark> tiveram o cenário aprovado, mas apenas <mark>28</mark> cobrem integralmente o requisito; <mark>7</mark> cobrem parcialmente e <mark>4</mark> ficaram sem cobertura. O percurso é tecnicamente executável com as lacunas do Quadro 5, entre elas a exigência fiscal do RF07.

---

## 10.3 Sugestões para trabalhos futuros

**Antes:**

b) Implementar <mark>a mudança automática da cotação para</mark> Aguardando decisão ao fim do prazo (RF12), <mark>os relatórios consultáveis e exportáveis (RF22 e RF23) e as telas que faltam para a administração (RF13 e RF24) e para as avaliações do fornecedor (RF17).</mark>

**Depois:**

b) Implementar <mark>o estado</mark> Aguardando decisão ao fim do prazo (RF12), <mark>a edição dos demais dados da cotação publicada (RF04) e a confirmação da validade fiscal no envio da proposta (RF07).</mark>

---

## REFERÊNCIAS

**Antes:**

BIDXCHANGE. Código-fonte, dependências e testes do BidXchange. Versão <mark>2.0.0, revisão 1aa8783.</mark> Araras: [s. n.], 2026c. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/1aa8783ff1d9ada526b765f3a04bc6244106cbea/README.md.</mark> Acesso em: <mark>11 nov.</mark> 2026.

**Depois:**

BIDXCHANGE. Código-fonte, dependências e testes do BidXchange. Versão <mark>3.0.0, revisão 7478b86.</mark> Araras: [s. n.], 2026c. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/7478b867df7978d6ac73411b0e7724549390a0b7/README.md.</mark> Acesso em: <mark>2 dez.</mark> 2026.

---

## REFERÊNCIAS

**Antes:**

BIDXCHANGE. Histórico de versões. Versão <mark>2.0.0, revisão 1aa8783.</mark> Araras: [s. n.], 2026d. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/1aa8783ff1d9ada526b765f3a04bc6244106cbea/CHANGELOG.md.</mark> Acesso em: <mark>11 nov.</mark> 2026.

**Depois:**

BIDXCHANGE. Histórico de versões. Versão <mark>3.0.0, revisão 7478b86.</mark> Araras: [s. n.], 2026d. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/7478b867df7978d6ac73411b0e7724549390a0b7/CHANGELOG.md.</mark> Acesso em: <mark>2 dez.</mark> 2026.

---

## REFERÊNCIAS

**Antes:**

BIDXCHANGE. Implantação na Vercel. Versão <mark>2.0.0, revisão 1aa8783.</mark> Araras: [s. n.], 2026e. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/1aa8783ff1d9ada526b765f3a04bc6244106cbea/docs/VERCEL_DEPLOY.md.</mark> Acesso em: <mark>11 nov.</mark> 2026.

**Depois:**

BIDXCHANGE. Implantação na Vercel. Versão <mark>3.0.0, revisão 7478b86.</mark> Araras: [s. n.], 2026e. Disponível em: <mark>https://github.com/Rafael-Tunes-Mathiensen/BidXchange/blob/7478b867df7978d6ac73411b0e7724549390a0b7/docs/VERCEL_DEPLOY.md.</mark> Acesso em: <mark>2 dez.</mark> 2026.

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

Cada ficha detalha um dos 39 casos de teste resumidos no Quadro 14: pré-condição, passos, dados de entrada, resultado esperado, testes automatizados que o executam, resultado do cenário executado e cobertura do requisito. A execução refere-se à execução nº <mark>293</mark> da integração contínua, de <mark>11 de novembro</mark> de 2026, com <mark>348</mark> testes Django em cada versão do Python e <mark>67</mark> testes JavaScript aprovados (Apêndice J; BIDXCHANGE DOCUMENTAÇÃO, 2026e).

**Depois:**

Cada ficha detalha um dos 39 casos de teste resumidos no Quadro 14: pré-condição, passos, dados de entrada, resultado esperado, testes automatizados que o executam, resultado do cenário executado e cobertura do requisito. A execução refere-se à execução nº <mark>347</mark> da integração contínua, de <mark>2 de dezembro</mark> de 2026, com <mark>450</mark> testes Django em cada versão do Python e <mark>70</mark> testes JavaScript aprovados (Apêndice J; BIDXCHANGE DOCUMENTAÇÃO, 2026e).

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

CT04 – Editar <mark>rascunho de cotação</mark> (RF04)

**Depois:**

CT04 – Editar <mark>cotação: rascunho e prorrogação do prazo</mark> (RF04)

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

CT05 – Consultar cotações <mark>da instituição</mark> (RF05)

**Depois:**

CT05 – Consultar cotações <mark>e histórico</mark> (RF05)

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

CT12 – <mark>Fim do prazo e espera da</mark> decisão (RF12)

**Depois:**

CT12 – <mark>Encerramento automático após a janela de</mark> decisão (RF12)

---

## APÊNDICE B – Fichas dos casos de teste

**Antes:**

CT21 – <mark>Consultar indicadores</mark> administrativos (RF21)

**Depois:**

CT21 – <mark>Gerar relatórios</mark> administrativos (RF21)

---

## APÊNDICE C – Análises SMART, SWOT e de cenários

**Antes:**

As análises abaixo foram elaboradas com base no material didático da disciplina (DURÃES, 2025a, 2025b) e revisadas segundo a versão <mark>2.0.0</mark> do sistema.

**Depois:**

As análises abaixo foram elaboradas com base no material didático da disciplina (DURÃES, 2025a, 2025b) e revisadas segundo a versão <mark>3.0.0</mark> do sistema.

---

## APÊNDICE D – Dicionário de dados

**Antes:**

A tabela abaixo descreve as <mark>23</mark> tabelas de domínio do esquema PostgreSQL da versão <mark>2.0.0.</mark> As tabelas usam chave primária UUID, exceto accounts_authenticationratelimit (chave textual key) e as tabelas de associação do Django accounts_user_groups e accounts_user_user_permissions, não listadas. O esquema completo, com tipos e restrições, consta no modelo físico do projeto (BIDXCHANGE DOCUMENTAÇÃO, 2026k).

**Depois:**

A tabela abaixo descreve as <mark>26</mark> tabelas de domínio do esquema PostgreSQL da versão <mark>3.0.0.</mark> As tabelas usam chave primária UUID, exceto accounts_authenticationratelimit (chave textual key) e as tabelas de associação do Django accounts_user_groups e accounts_user_user_permissions, não listadas. O esquema completo, com tipos e restrições, consta no modelo físico do projeto (BIDXCHANGE DOCUMENTAÇÃO, 2026k).

---

## APÊNDICE E – Inventário de artefatos e pendências externas

**Antes:**

c) A saída da execução local de 11 de novembro de 2026 não foi localizada. A evidência adotada passou a ser a execução nº <mark>293</mark> da integração contínua, <mark>com os registros completos arquivados</mark> (Apêndice J), e a pendência fica encerrada.

**Depois:**

c) A saída da execução local de 11 de novembro de 2026 não foi localizada. A evidência adotada passou a ser a execução nº <mark>347</mark> da integração contínua, <mark>sobre a versão 3.0.0</mark> (Apêndice J), e a pendência fica encerrada. <mark>Os registros (logs) completos dessa execução ainda devem ser arquivados junto à documentação.</mark>

---

## APÊNDICE E – Inventário de artefatos e pendências externas

**Antes:**

d) Arquivar, no repositório de documentação e com versão, os arquivos originais do diagrama de camadas e das capturas de <mark>tela.</mark>

**Depois:**

d) Arquivar, no repositório de documentação e com versão, os arquivos originais do diagrama de camadas e das capturas de <mark>tela, capturar as telas acrescentadas nas versões 2.5.0 e 3.0.0 e atualizar os diagramas de casos de uso (Figuras 1 a 4) para a versão 3.0.0.</mark>

---

## APÊNDICE E – Inventário de artefatos e pendências externas

**Antes:**

f) Atualizar o arquivo Banco/BidXchangeModelagem.brM3, na ferramenta em que foi criado, para refletir o modelo conceitual corrigido da Figura 6, que foi redesenhado fora <mark>dela.</mark>

**Depois:**

f) Atualizar o arquivo Banco/BidXchangeModelagem.brM3, na ferramenta em que foi criado, para refletir o modelo conceitual corrigido da Figura 6, que foi redesenhado fora <mark>dela, e o arquivo Banco/BidXchangeLogico.brM3, que não inclui as três tabelas acrescentadas na versão 3.0.0.</mark>

---

## APÊNDICE F – Casos de uso e rastreabilidade com os requisitos

**Antes:**

O quadro abaixo lista os identificadores CU01 a CU30, com o requisito atendido, a situação na versão <mark>2.0.0</mark> e o ator principal, conforme o documento de fluxos de eventos (BIDXCHANGE DOCUMENTAÇÃO, 2026h). Os identificadores dos casos de uso não são reaproveitados: números de casos reunidos ou criados por erro de numeração permanecem reservados, para preservar a rastreabilidade com versões anteriores da documentação. Assim, o CU22 permanece como referência ao CU21, e o CU10 não é utilizado.

**Depois:**

O quadro abaixo lista os identificadores CU01 a CU30, com o requisito atendido, a situação na versão <mark>3.0.0</mark> e o ator principal, conforme o documento de fluxos de eventos (BIDXCHANGE DOCUMENTAÇÃO, 2026h). Os identificadores dos casos de uso não são reaproveitados: números de casos reunidos ou criados por erro de numeração permanecem reservados, para preservar a rastreabilidade com versões anteriores da documentação. Assim, o CU22 permanece como referência ao CU21, e o CU10 não é utilizado.

---

## APÊNDICE F – Casos de uso e rastreabilidade com os requisitos

**Antes:**

Na rastreabilidade, nenhum caso de uso fica sem requisito: os 28 casos documentados apontam para os requisitos RF01 a RF31, exceto o RF12. O RF12 (encerramento automático) é o único requisito sem caso de <mark>uso, como já registrado na Seção 6.1.</mark> O RF30 (preenchimento de endereço pelo CEP) está no CU06, e o RF29 (categorias do fornecedor) está no CU29, além de ser tratado pelo CU23 nos pedidos de nova categoria.

**Depois:**

Na rastreabilidade, nenhum caso de uso fica sem requisito: os 28 casos documentados apontam para os requisitos RF01 a RF31, exceto o RF12. O RF12 (encerramento automático) é o único requisito sem caso de <mark>uso próprio, por ser executado por uma rotina do sistema (Seção 6.1); seu efeito aparece no CU14.</mark> O RF30 (preenchimento de endereço pelo CEP) está no CU06, e o RF29 (categorias do fornecedor) está no CU29, além de ser tratado pelo CU23 nos pedidos de nova categoria.

---

## APÊNDICE G – Transições de estado da cotação, da proposta e da votação

**Antes:**

O quadro abaixo detalha as transições da Figura 5. Cada linha traz o evento e o ator que o dispara, a condição e a origem no código-fonte da versão <mark>2.0.0, revisão 1aa8783</mark> (BIDXCHANGE, 2026c). As linhas marcadas como “não existe” registram o que o sistema não faz, para que não sejam lidas como comportamento implementado.

**Depois:**

O quadro abaixo detalha as transições da Figura 5. Cada linha traz o evento e o ator que o dispara, a condição e a origem no código-fonte da versão <mark>3.0.0, revisão 7478b86</mark> (BIDXCHANGE, 2026c). As linhas marcadas como “não existe” registram o que o sistema não faz, para que não sejam lidas como comportamento implementado.

---

## APÊNDICE H – Relações e cardinalidades do modelo conceitual

**Antes:**

O quadro abaixo lista as relações da Figura 6, com a cardinalidade (mínima..máxima, na ordem em que a relação é lida), a regra de integridade e a origem no código-fonte da versão <mark>2.0.0, revisão 1aa8783</mark> (BIDXCHANGE, 2026c). Chaves e restrições de banco estão no modelo físico (BIDXCHANGE DOCUMENTAÇÃO, 2026k).

**Depois:**

O quadro abaixo lista as relações da Figura 6, com a cardinalidade (mínima..máxima, na ordem em que a relação é lida), a regra de integridade e a origem no código-fonte da versão <mark>3.0.0, revisão 7478b86</mark> (BIDXCHANGE, 2026c). Chaves e restrições de banco estão no modelo físico (BIDXCHANGE DOCUMENTAÇÃO, 2026k).

---

## APÊNDICE I – Funções do sistema sem requisito mapeado

**Antes:**

O inventário abaixo parte das rotas, dos serviços, dos comandos de gestão e das configurações do código da versão <mark>2.0.0, revisão 1aa8783</mark> (BIDXCHANGE, 2026c), e os compara com os requisitos funcionais RF01 a RF31 e não funcionais RNF01 a RNF08 (Quadros 5 e 6) e com os casos de uso do Apêndice F. As demais funções têm requisito mapeado. Cada linha traz a função, onde ela está no código e a situação: “funcional sem requisito”, “parcialmente coberta” (existe requisito próximo, mas ele não descreve a função) ou “apoio técnico sem requisito”. Nenhuma função foi promovida a requisito neste trabalho, e a numeração existente não foi alterada.

**Depois:**

O inventário abaixo parte das rotas, dos serviços, dos comandos de gestão e das configurações do código da versão <mark>3.0.0, revisão 7478b86</mark> (BIDXCHANGE, 2026c), e os compara com os requisitos funcionais RF01 a RF31 e não funcionais RNF01 a RNF08 (Quadros 5 e 6) e com os casos de uso do Apêndice F. As demais funções têm requisito mapeado. Cada linha traz a função, onde ela está no código e a situação: “funcional sem requisito”, “parcialmente coberta” (existe requisito próximo, mas ele não descreve a função) ou “apoio técnico sem requisito”. Nenhuma função foi promovida a requisito neste trabalho, e a numeração existente não foi alterada.

---

## APÊNDICE I – Funções do sistema sem requisito mapeado

**Antes:**

São <mark>17 funções: 1 funcional</mark> sem requisito, 7 parcialmente cobertas e 9 de apoio técnico. Como recomendação, o painel (RF novo) e o pedido de nova categoria (ampliação do RF29) são os candidatos mais claros a requisito, e os critérios de decisão podem ser detalhados no RF08. O inventário foi feito por leitura das rotas e dos módulos, e funções internas de menor porte podem não constar.

**Depois:**

São <mark>18 funções: 2 funcionais</mark> sem requisito, 7 parcialmente cobertas e 9 de apoio técnico. Como recomendação, o painel (RF novo) e o pedido de nova categoria (ampliação do RF29) são os candidatos mais claros a requisito, e os critérios de decisão podem ser detalhados no RF08. O inventário foi feito por leitura das rotas e dos módulos, e funções internas de menor porte podem não constar.

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

Este apêndice registra a execução da integração contínua usada como evidência nos Capítulos 8 e 9. Os dados vêm da página da execução e dos registros (logs) <mark>completos</mark> dos cinco jobs, consultados em <mark>30 de novembro</mark> de 2026.

**Depois:**

Este apêndice registra a execução da integração contínua usada como evidência nos Capítulos 8 e 9. Os dados vêm da página da execução e dos registros (logs) dos cinco jobs, consultados em <mark>2 de dezembro</mark> de 2026.

---

## APÊNDICE J – Registro da integração contínua da revisão verificada

**Antes:**

Execução nº <mark>293</mark> do Harness CI

**Depois:**

Execução nº <mark>347</mark> do Harness CI

---

## Quadro 4 – Necessidades identificadas na entrevista e requisitos relacionados

| Versão | Necessidade relatada | Requisitos | Delimitação |
|---|---|---|---|
| Antes | Consultar históricos de compras e fornecedores | RF05, RF09, RF10 | Cobertura parcial do histórico previsto. |
| Depois | Consultar históricos de compras e fornecedores | RF05, RF09, RF10 | Histórico das cotações e das versões de proposta conforme o perfil (RF05); a consulta individual a propostas de terceiros é parcial (RF09). |

---

## Quadro 5 – Requisitos funcionais

| Versão | ID | Requisito | Prioridade | Situação |
|---|---|---|---|---|
| Antes | RF05 | Consultar cotações e histórico | Importante | Parcial |
| Depois | RF05 | Consultar cotações e histórico | Importante | Atendido |
| Antes | RF12 | Ao atingir o encerramento da cotação (closes_at), bloquear novas propostas e mudar a cotação para Aguardando decisão | Essencial | Pendente |
| Depois | RF12 | Ao atingir o encerramento da cotação (closes_at), bloquear novas propostas e mudar a cotação para Aguardando decisão | Essencial | Parcial |
| Antes | RF13 | Ativar e desativar contas | Essencial | Pendente |
| Depois | RF13 | Ativar e desativar contas | Essencial | Atendido |
| Antes | RF14 | Abrir chamado de suporte | Essencial | Parcial |
| Depois | RF14 | Abrir chamado de suporte | Essencial | Atendido |
| Antes | RF17 | Consultar avaliações recebidas | Essencial | Pendente |
| Depois | RF17 | Consultar avaliações recebidas | Essencial | Atendido |
| Antes | RF21 | Gerar relatórios administrativos | Importante | Parcial |
| Depois | RF21 | Gerar relatórios administrativos | Importante | Atendido |
| Antes | RF22 | Consultar relatórios anteriores | Importante | Pendente |
| Depois | RF22 | Consultar relatórios anteriores | Importante | Atendido |
| Antes | RF23 | Exportar relatórios | Importante | Pendente |
| Depois | RF23 | Exportar relatórios | Importante | Atendido |
| Antes | RF24 | Consultar usuários e organizações (administração) | Essencial | Pendente |
| Depois | RF24 | Consultar usuários e organizações (administração) | Essencial | Atendido |

---

## Tabela 1 – Prioridade dos requisitos funcionais e situação na versão 3.0.0

| Versão | Prioridade | Atendido | Parcial | Pendente | Total |
|---|---|---|---|---|---|
| Antes | Essencial | 9 | 3 | 4 | 16 |
| Depois | Essencial | 13 | 3 | 0 | 16 |
| Antes | Importante | 9 | 4 | 2 | 15 |
| Depois | Importante | 13 | 2 | 0 | 15 |
| Antes | Total | 18 | 7 | 6 | 31 |
| Depois | Total | 26 | 5 | 0 | 31 |

---

## Quadro 13 – Rotinas em segundo plano, executores, proteção e evidência do ambiente

| Versão | Rotina | Executor e gatilho | Frequência | Proteção | Falhas | Evidência do ambiente |
|---|---|---|---|---|---|---|
| Antes | Encerramento automático de cotações | Não existe | Não há | Não se aplica | Não se aplica | Sem rotina no código |
| Depois | Encerramento automático de cotações | close_expired_quotes ou endereço de cron, acionado pela Vercel (vercel.json) | Diária, 03:30 UTC | Mesmo segredo; só GET | Reexecução não altera cotação já encerrada; até 200 por execução | Agendamento versionado; execução a confirmar |

---

## Quadro 14 – Casos de teste por requisito

| Versão | Caso | Requisito | Descrição | Resultado do cenário executado | Cobertura do requisito |
|---|---|---|---|---|---|
| Antes | CT04 | RF04 | Editar rascunho de cotação | Cenário aprovado | Cobertura parcial do RF04 |
| Depois | CT04 | RF04 | Editar cotação: rascunho e prorrogação do prazo | Cenário aprovado | Cobertura parcial do RF04 |
| Antes | CT05 | RF05 | Consultar cotações da instituição | Cenário aprovado | Cobertura parcial do RF05 |
| Depois | CT05 | RF05 | Consultar cotações e histórico | Cenário aprovado | Cobertura integral do RF05 |
| Antes | CT12 | RF12 | Fim do prazo e espera da decisão | Não executável: requisito não implementado | Sem cobertura do RF12 |
| Depois | CT12 | RF12 | Encerramento automático após a janela de decisão | Cenário aprovado | Cobertura parcial do RF12 |
| Antes | CT13 | RF13 | Ativar e desativar contas | Não executável: sem tela na aplicação | Sem cobertura do RF13 |
| Depois | CT13 | RF13 | Ativar e desativar contas | Cenário aprovado | Cobertura integral do RF13 |
| Antes | CT14 | RF14 | Abrir chamado de suporte | Cenário aprovado | Cobertura parcial do RF14 |
| Depois | CT14 | RF14 | Abrir chamado de suporte | Cenário aprovado | Cobertura integral do RF14 |
| Antes | CT17 | RF17 | Consultar avaliações recebidas | Não executável: área do fornecedor sem rota | Sem cobertura do RF17 |
| Depois | CT17 | RF17 | Consultar avaliações recebidas | Cenário aprovado | Cobertura integral do RF17 |
| Antes | CT21 | RF21 | Consultar indicadores administrativos | Cenário aprovado | Cobertura parcial do RF21 |
| Depois | CT21 | RF21 | Gerar relatórios administrativos | Cenário aprovado | Cobertura integral do RF21 |
| Antes | CT22 | RF22 | Consultar relatórios anteriores | Não executável: requisito não implementado | Sem cobertura do RF22 |
| Depois | CT22 | RF22 | Consultar relatórios anteriores | Cenário aprovado | Cobertura integral do RF22 |
| Antes | CT23 | RF23 | Exportar relatórios | Não executável: requisito não implementado | Sem cobertura do RF23 |
| Depois | CT23 | RF23 | Exportar relatórios | Cenário aprovado | Cobertura integral do RF23 |
| Antes | CT24 | RF24 | Consultar usuários e organizações | Não executável: sem tela na aplicação | Sem cobertura do RF24 |
| Depois | CT24 | RF24 | Consultar usuários e organizações | Cenário aprovado | Cobertura integral do RF24 |

---

## Quadro 15 – Matriz de testes por risco

| Versão | Tipo de teste e risco controlado | Evidência na versão verificada | Situação |
|---|---|---|---|
| Antes | Interface: comportamento dos scripts das telas | 67 testes JavaScript em 7 arquivos, executados em navegador simulado (jsdom). | Coberto em navegador simulado. |
| Depois | Interface: comportamento dos scripts das telas | 70 testes JavaScript em 8 arquivos, executados em navegador simulado (jsdom). | Coberto em navegador simulado. |

---

## Quadro 16 – Resultado das verificações automáticas

| Versão | Verificação | Resultado |
|---|---|---|
| Antes | Testes Django | 348 aprovados em cada versão do Python (3.12, 3.13 e 3.14) |
| Depois | Testes Django | 450 aprovados em cada versão do Python (3.12, 3.13 e 3.14) |
| Antes | Testes JavaScript | 67 aprovados, nenhuma falha |
| Depois | Testes JavaScript | 70 aprovados, nenhuma falha |

---

## Quadro 17 – Comparação entre os objetivos específicos e os resultados

| Versão | Objetivo específico | Resultado | Situação |
|---|---|---|---|
| Antes | Modelar o sistema | 28 casos de uso com fluxos de eventos e modelos conceitual, lógico e físico, com 23 tabelas de domínio (Capítulo 6). | Atingido |
| Depois | Modelar o sistema | 28 casos de uso com fluxos de eventos e modelos conceitual, lógico e físico, com 26 tabelas de domínio (Capítulo 6). | Atingido |
| Antes | Verificar com testes | 415 testes automáticos aprovados e um caso de teste para cada requisito (Capítulo 8). | Atingido em parte: 27 dos 39 cenários aprovados; 20 requisitos com cobertura integral, 9 parcial e 10 sem cobertura |
| Depois | Verificar com testes | 520 testes automáticos aprovados e um caso de teste para cada requisito (Capítulo 8). | Atingido em parte: 33 dos 39 cenários aprovados; 28 requisitos com cobertura integral, 7 parcial e 4 sem cobertura |

---

## CT04 – Editar cotação: rascunho e prorrogação do prazo (RF04)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | Rascunho da própria instituição. |
| Depois | Pré-condição | Rascunho da própria instituição; cotação publicada com proposta ativa. |
| Antes | Passos | Salvar rascunho e reabrir para edição. |
| Depois | Passos | Salvar rascunho e reabrir para edição; prorrogar o prazo da cotação publicada; repetir com papéis sem permissão, outra instituição e fornecedor. |
| Antes | Dados de entrada | Dados completos do rascunho. |
| Depois | Dados de entrada | Dados completos do rascunho; novo prazo de recebimento. |
| Antes | Resultado esperado | Rascunho salvo sem publicar e editável. A edição de cotação já publicada não está implementada (requisito parcial). |
| Depois | Resultado esperado | Rascunho salvo sem publicar e editável por proprietário e solicitante; aprovador, membro, outra instituição e fornecedor não editam. A prorrogação preserva as propostas e avisa os fornecedores; prazo anterior ao atual ou acesso indevido é recusado. A edição dos demais dados da cotação publicada não está implementada (requisito parcial). |
| Antes | Testes automatizados | bidxchange/tests/quotes/test_wizard.py: test_complete_draft_is_saved_without_publishing; bidxchange/tests/quotes/test_wizard.py: test_editing_a_draft_keeps_the_existing_form |
| Depois | Testes automatizados | bidxchange/tests/quotes/test_wizard.py: test_complete_draft_is_saved_without_publishing; bidxchange/tests/quotes/test_wizard.py: test_editing_a_draft_keeps_the_existing_form; bidxchange/tests/quotes/test_lifecycle.py: QuoteDraftLifecycleTests (8 testes); bidxchange/tests/quotes/test_wizard.py: test_published_quote_deadline_extension_preserves_proposals_and_notifies; bidxchange/tests/quotes/test_wizard.py: test_published_quote_deadline_extension_rejects_invalid_access_and_state |

---

## CT05 – Consultar cotações e histórico (RF05)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | Instituição com cotações próprias e de outra instituição no banco. |
| Depois | Pré-condição | Instituição com cotações próprias e de outra instituição no banco; cotação com proposta substituída e vencedora escolhida. |
| Antes | Passos | Abrir a lista de cotações da instituição. |
| Depois | Passos | Abrir a lista de cotações da instituição; abrir o histórico da cotação como instituição e como fornecedor. |
| Antes | Dados de entrada | Cotações aberta e rascunho próprias; uma de terceiros. |
| Depois | Dados de entrada | Cotações aberta e rascunho próprias; uma de terceiros; versões de proposta de dois fornecedores. |
| Antes | Resultado esperado | Lista exibe somente as cotações da instituição ativa. |
| Depois | Resultado esperado | Lista exibe somente as cotações da instituição ativa. O histórico mostra as versões substituídas e a decisão registrada; o fornecedor vê apenas as próprias versões; outra organização ativa não acessa o histórico. |
| Antes | Testes automatizados | bidxchange/tests/test_requirements_coverage.py: InstitutionQuoteListTests (2 testes) |
| Depois | Testes automatizados | bidxchange/tests/test_requirements_coverage.py: InstitutionQuoteListTests (2 testes); bidxchange/tests/proposals/test_views.py: test_quote_history_shows_replacement_and_recorded_decision; bidxchange/tests/proposals/test_views.py: test_supplier_quote_history_is_limited_to_its_own_versions; bidxchange/tests/proposals/test_views.py: test_institution_quote_history_respects_active_organization |
| Antes | Cobertura do requisito | Cobertura parcial do RF05 |
| Depois | Cobertura do requisito | Cobertura integral do RF05 |

---

## CT11 – Encerrar cotação sem escolha (RF11)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Resultado do cenário executado | Aprovado. Teste dedicado em 34853e0 (CI nº 293, Seção 9.3). |
| Depois | Resultado do cenário executado | Aprovado. Teste dedicado acrescentado neste trabalho (CI nº 347, Seção 9.3). |

---

## CT12 – Encerramento automático após a janela de decisão (RF12)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | Cotação aberta com closes_at no passado e com ao menos uma proposta ativa. |
| Depois | Pré-condição | Cotações abertas com prazo vencido dentro e fora da janela de decisão; rascunho e cotação já encerrada. |
| Antes | Passos | Executar a rotina que verifica o prazo das cotações; tentar enviar ou atualizar uma proposta; consultar o estado da cotação; selecionar uma proposta ou encerrar sem escolha. |
| Depois | Passos | Executar a rotina pelo comando close_expired_quotes e pela rota de cron; executar novamente. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Janela padrão de 30 dias e janela configurada em QUOTE_DECISION_WINDOW_DAYS. |
| Antes | Resultado esperado | A cotação passa de Aberta para Aguardando decisão; novas propostas e atualizações são recusadas; a seleção da vencedora (RF10) e o encerramento sem escolha (RF11) continuam disponíveis. |
| Depois | Resultado esperado | A cotação continua aberta durante a janela e é encerrada sem escolha uma única vez depois dela, com auditoria e aviso; rascunhos e cotações encerradas não mudam; a janela é configurável. O estado Aguardando decisão do requisito não existe (requisito parcial). |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/quotes/test_auto_close.py: QuoteAutoCloseTests (5 testes) |
| Antes | Resultado do cenário executado | Não executável: requisito não implementado |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF12 |
| Depois | Cobertura do requisito | Cobertura parcial do RF12 |

---

## CT13 – Ativar e desativar contas (RF13)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | — |
| Depois | Pré-condição | Usuário da equipe com permissão de gestão de contas; contas de instituição e fornecedor. |
| Antes | Passos | — |
| Depois | Passos | Suspender e reativar uma conta; repetir sem permissão, sem CSRF e com conta pendente, privilegiada ou inexistente. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Conta ativa de produto. |
| Antes | Resultado esperado | Equipe BidXchange altera a situação da conta pela interface. |
| Depois | Resultado esperado | Suspensão e reativação registradas em auditoria, com as sessões antigas invalidadas; acesso sem permissão é negado; alvos inválidos são recusados; falha na auditoria desfaz a suspensão. |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/core/test_account_administration.py: AccountAdministrationTests (8 testes) |
| Antes | Resultado do cenário executado | Não executável: sem tela na aplicação |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF13 |
| Depois | Cobertura do requisito | Cobertura integral do RF13 |

---

## CT14 – Abrir chamado de suporte (RF14)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Passos | Enviar chamado ou pedido de categoria. |
| Depois | Passos | Enviar chamado sem anexo, com anexo válido e com anexo inválido; enviar pedido de categoria; baixar o anexo como solicitante, como equipe e como terceiro. |
| Antes | Dados de entrada | Assunto, descrição e e-mail. |
| Depois | Dados de entrada | Assunto, descrição, e-mail e arquivo PDF, PNG, JPG ou TXT. |
| Antes | Resultado esperado | Chamado registrado; a gravação é desfeita se a auditoria falhar; a área privada exige login. |
| Depois | Resultado esperado | Chamado registrado, com ou sem anexo; anexo inválido ou acima de 2 MB é recusado com mensagem; o download fica restrito ao solicitante e à equipe; a gravação é desfeita se a auditoria falhar; a área privada exige login. |
| Antes | Testes automatizados | bidxchange/tests/core/test_category_requests.py: test_supplier_requests_new_category; bidxchange/tests/core/test_service_workflows.py: test_support_request_is_rolled_back_when_audit_fails; bidxchange/tests/core/test_views.py: test_private_support_requests_still_require_login |
| Depois | Testes automatizados | bidxchange/tests/core/test_category_requests.py: test_supplier_requests_new_category; bidxchange/tests/core/test_service_workflows.py: test_support_request_is_rolled_back_when_audit_fails; bidxchange/tests/core/test_views.py: test_private_support_requests_still_require_login; bidxchange/tests/core/test_support_attachments.py: SupportAttachmentTests (5 testes) |
| Antes | Cobertura do requisito | Cobertura parcial do RF14 |
| Depois | Cobertura do requisito | Cobertura integral do RF14 |

---

## CT16 – Avaliar fornecedor escolhido (RF16)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Resultado do cenário executado | Aprovado. Teste dedicado em 34853e0 (CI nº 293, Seção 9.3). |
| Depois | Resultado do cenário executado | Aprovado. Teste dedicado acrescentado neste trabalho (CI nº 347, Seção 9.3). |

---

## CT17 – Consultar avaliações recebidas (RF17)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | — |
| Depois | Pré-condição | Fornecedor escolhido em cotações avaliadas; outro fornecedor; membro de instituição. |
| Antes | Passos | — |
| Depois | Passos | Abrir avaliações recebidas; repetir sem avaliações, como outro fornecedor e como membro de instituição. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Avaliações com nota e comentário. |
| Antes | Resultado esperado | Fornecedor lista as avaliações recebidas. |
| Depois | Resultado esperado | Lista com nota média, total e comentários; estado vazio quando não há avaliação; avaliações de outro fornecedor não aparecem; membro de instituição não acessa a página. |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/proposals/test_received_reviews.py: ReceivedReviewsTests (4 testes) |
| Antes | Resultado do cenário executado | Não executável: área do fornecedor sem rota |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF17 |
| Depois | Cobertura do requisito | Cobertura integral do RF17 |

---

## CT21 – Gerar relatórios administrativos (RF21)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | Usuário da equipe; cotações abertas e rascunho. |
| Depois | Pré-condição | Usuário da equipe; cotações, propostas, organizações e usuários em situações diferentes. |
| Antes | Passos | Abrir relatórios como equipe e como usuário comum. |
| Depois | Passos | Abrir os indicadores; gerar relatórios por assunto, período e situação; abrir como usuário comum. |
| Antes | Dados de entrada | Duas cotações abertas e quatro organizações ativas. |
| Depois | Dados de entrada | Assuntos cotações, propostas, fornecedores, instituições e usuários; intervalos de datas; situações. |
| Antes | Resultado esperado | Indicadores com os valores atuais para a equipe; usuário comum recebe acesso negado. Filtros de relatório não estão implementados (requisito parcial). |
| Depois | Resultado esperado | Indicadores atuais exibidos à equipe; contagens corretas por assunto, período e situação; filtros inválidos não exibem resultado; o relatório de usuários não expõe dados pessoais; usuário comum recebe acesso negado. |
| Antes | Testes automatizados | bidxchange/tests/test_requirements_coverage.py: AdministrativeIndicatorsTests; bidxchange/tests/core/test_views.py: test_reports_require_staff_permission |
| Depois | Testes automatizados | bidxchange/tests/test_requirements_coverage.py: AdministrativeIndicatorsTests; bidxchange/tests/core/test_views.py: test_reports_require_staff_permission; bidxchange/tests/core/test_admin_reports.py: AdminReportTests (6 testes) |
| Antes | Cobertura do requisito | Cobertura parcial do RF21 |
| Depois | Cobertura do requisito | Cobertura integral do RF21 |

---

## CT22 – Consultar relatórios anteriores (RF22)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | — |
| Depois | Pré-condição | Usuário da equipe com relatório gerado. |
| Antes | Passos | — |
| Depois | Passos | Salvar a prévia do relatório; abrir o histórico e o detalhe; filtrar o histórico; tentar salvar com token alterado ou de outra conta. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Filtros do relatório e token da prévia. |
| Antes | Resultado esperado | Relatório gerado é recuperado com seus filtros. |
| Depois | Resultado esperado | Relatório salvo com os filtros, as contagens, os rótulos e o horário exibidos; prévia não salva expira; histórico filtra por assunto e pagina do mais recente; token alterado ou de outra conta é recusado. |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/core/test_report_history.py: test_explicit_save_preserves_the_displayed_counts_filters_labels_and_time; bidxchange/tests/core/test_report_history.py: test_unsaved_preview_expires_and_saved_empty_result_remains_available; bidxchange/tests/core/test_report_history.py: test_save_rejects_modified_token_and_token_from_another_staff_account; bidxchange/tests/core/test_report_history.py: test_history_filters_subjects_and_paginates_newest_first |
| Antes | Resultado do cenário executado | Não executável: requisito não implementado |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF22 |
| Depois | Cobertura do requisito | Cobertura integral do RF22 |

---

## CT23 – Exportar relatórios (RF23)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | — |
| Depois | Pré-condição | Usuário da equipe com prévia ou relatório salvo. |
| Antes | Passos | — |
| Depois | Passos | Exportar a prévia e o relatório salvo; repetir sem permissão, sem CSRF e com prévia inválida ou expirada. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Relatório com contagens, inclusive zeradas. |
| Antes | Resultado esperado | Relatório exportado em arquivo. |
| Depois | Resultado esperado | Arquivo CSV UTF-8 com os dados da seleção, incluindo contagens zeradas; exportação restrita à equipe e ao autor da prévia; prévias ausentes, inválidas ou expiradas são recusadas. |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/core/test_report_history.py: test_csv_preserves_the_selected_preview_and_saved_report; bidxchange/tests/core/test_report_history.py: test_csv_includes_zero_counts_and_leaves_unspecified_dates_blank; bidxchange/tests/core/test_report_history.py: test_exports_require_staff_and_the_preview_belongs_to_its_creator; bidxchange/tests/core/test_report_history.py: test_export_rejects_missing_invalid_and_expired_previews_and_requires_csrf |
| Antes | Resultado do cenário executado | Não executável: requisito não implementado |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF23 |
| Depois | Cobertura do requisito | Cobertura integral do RF23 |

---

## CT24 – Consultar usuários e organizações (RF24)

| Versão | Campo | Descrição |
|---|---|---|
| Antes | Pré-condição | — |
| Depois | Pré-condição | Usuário da equipe com permissão de gestão de contas; usuários e organizações; perfis comuns. |
| Antes | Passos | — |
| Depois | Passos | Buscar por nome, e-mail, organização e CNPJ; aplicar filtros; abrir o detalhe de usuário e de organização; repetir como perfil comum. |
| Antes | Dados de entrada | — |
| Depois | Dados de entrada | Termos de busca e filtros de escopo, situação, tipo e atividade. |
| Antes | Resultado esperado | Equipe pesquisa usuários e organizações pela aplicação. |
| Depois | Resultado esperado | Resultados conforme a busca e os filtros, sem contas da equipe; detalhe com vínculos e histórico de ações, com a consulta registrada em auditoria; perfis comuns recebem acesso negado; registro inexistente ou da equipe retorna não encontrado. |
| Antes | Testes automatizados | Nenhum |
| Depois | Testes automatizados | bidxchange/tests/core/test_admin_directory.py: AdminDirectoryTests (8 testes) |
| Antes | Resultado do cenário executado | Não executável: sem tela na aplicação |
| Depois | Resultado do cenário executado | Cenário aprovado |
| Antes | Cobertura do requisito | Sem cobertura do RF24 |
| Depois | Cobertura do requisito | Cobertura integral do RF24 |

---

## Meta SMART do projeto

| Versão | Critério | Aplicação |
|---|---|---|
| Antes | Temporal | Preservar junho de 2026 para a primeira versão funcional e novembro de 2026 para a versão final como datas do plano original. O histórico registra a versão 2.0.0 em 3 de novembro de 2026. Fixar a data efetiva de início da janela de três meses antes da coleta. |
| Depois | Temporal | Preservar junho de 2026 para a primeira versão funcional e novembro de 2026 para a versão final como datas do plano original. O histórico registra a versão 2.0.0 em 3 de novembro de 2026 e a versão 3.0.0 em 2 de dezembro de 2026. Fixar a data efetiva de início da janela de três meses antes da coleta. |

---

## Forças e fraquezas

| Versão | Grupo | Fator | Aplicação ou mitigação |
|---|---|---|---|
| Antes | Fraqueza | Consulta e exportação de relatórios permanecem pendentes no catálogo de RFs. | Definir antes do piloto como a instituição guardará as evidências exigidas pelo seu procedimento. |
| Depois | Fraqueza | Relatórios com histórico e exportação em CSV recém-implementados, ainda sem uso em operação. | Definir antes do piloto como a instituição guardará as evidências exigidas pelo seu procedimento. |

---

## Dicionário de dados das tabelas de domínio

| Versão | Tabela | Descrição | Principais campos e relações |
|---|---|---|---|
| Antes | accounts_user | Usuário da plataforma, autenticado por e-mail único. | id, email, full_name, password (hash), is_active, is_staff, email_verified_at. |
| Depois | accounts_user | Usuário da plataforma, autenticado por e-mail único. | id, email, full_name, password (hash), is_active, is_staff, email_verified_at, access_revoked_at. |
| Antes | (linha nova) |
| Depois | accounts_supplierinvitation | Convite de uma instituição para um fornecedor se cadastrar. | organization_id, email, token_hash, expires_at, sent_at, accepted_at, invited_by_id, accepted_by_id. |
| Antes | (linha nova) |
| Depois | core_supportrequestattachment | Anexo opcional de um chamado de suporte. | support_request_id (único), file_name, content_type, size (até 2 MB), content. |
| Antes | (linha nova) |
| Depois | bidxchange_administrativereport | Relatório administrativo salvo, com os filtros e as contagens exibidos na geração. | generated_at, subject, period_start, period_end, status, counts (JSON); sem chave estrangeira. |

---

## Inventário dos artefatos citados no texto

| Versão | Artefato | Citado em | Onde está e situação |
|---|---|---|---|
| Antes | Diagramas de casos de uso (28 casos) | Seção 6.1; Figuras 1 a 4 | No texto. Origem: CasosDeUso/DiagramaCasosDeUso.pdf (4 páginas, revisão de 10 nov. 2026). O CU22 foi reunido ao CU21, e o CU10 deixou de ser utilizado por erro de numeração (Seção 6.1). Identificadores e requisitos no Apêndice F. |
| Depois | Diagramas de casos de uso (28 casos) | Seção 6.1; Figuras 1 a 4 | No texto. Origem: CasosDeUso/DiagramaCasosDeUso.pdf (4 páginas, revisão de 10 nov. 2026), que ainda mostra como pendentes casos atendidos na versão 3.0.0 (pendência). O CU22 foi reunido ao CU21, e o CU10 deixou de ser utilizado por erro de numeração (Seção 6.1). Identificadores e requisitos no Apêndice F. |
| Antes | Diagrama de estados da cotação, da proposta e da votação | Seção 6.2; Figura 5 | No texto, com as transições no Apêndice G. Origem: CasosDeUso/EstadosCotacao.png, gerado por CasosDeUso/gerar_estados_cotacao.py a partir do código da revisão 1aa8783. |
| Depois | Diagrama de estados da cotação, da proposta e da votação | Seção 6.2; Figura 5 | No texto, com as transições no Apêndice G. Origem: CasosDeUso/EstadosCotacao.png, gerado por CasosDeUso/gerar_estados_cotacao.py a partir do código da versão 3.0.0, revisão 7478b86. |
| Antes | Modelo físico e dicionário de dados | Seção 6.3.3; Quadro 11; Apêndice D | Trecho no Quadro 11 e dicionário das 23 tabelas no Apêndice D. Origem: Banco/BancoFisico.txt (exportação do PostgreSQL 18). |
| Depois | Modelo físico e dicionário de dados | Seção 6.3.3; Quadro 11; Apêndice D | Trecho no Quadro 11 e dicionário das 26 tabelas no Apêndice D. Origem: Banco/BancoFisico.txt (exportação do PostgreSQL 18, versão 3.0.0). |
| Antes | Evidência da execução dos testes | Seção 9.1; Quadro 16 | Resumo no Quadro 16 e registro completo no Apêndice J (execução nº 293 da integração contínua, 11 nov. 2026: 348 testes Django em cada versão do Python e 67 JavaScript). Logs dos cinco jobs arquivados junto à documentação. |
| Depois | Evidência da execução dos testes | Seção 9.1; Quadro 16 | Resumo no Quadro 16 e registro no Apêndice J (execução nº 347 da integração contínua, 2 dez. 2026: 450 testes Django em cada versão do Python e 70 JavaScript). Logs dos jobs disponíveis na plataforma; arquivamento junto à documentação pendente. |
| Antes | Integração contínua (Harness CI) | Seções 1.5 e 8.1 | Fluxo em .github/workflows/django.yml. Logs completos da execução nº 293 arquivados (Apêndice J); execução nº 289 disponível na plataforma (Seção 8.1.2). Inventário complementar em Requisitos/EvidenciasGateTestes.md. |
| Depois | Integração contínua (Harness CI) | Seções 1.5 e 8.1 | Fluxo em .github/workflows/django.yml. Registro da execução nº 347 no Apêndice J; logs completos da execução nº 293 arquivados; execuções nº 289, 293 e 347 disponíveis na plataforma (Seção 8.1.2). Inventário complementar em Requisitos/EvidenciasGateTestes.md. |
| Antes | Capturas de tela da versão 2.0.0 | Seção 7.3; Figuras 9 a 21 | No texto. Os arquivos de imagem originais não estão no repositório de documentação (pendência). |
| Depois | Capturas de tela da versão 2.0.0 | Seção 7.3; Figuras 9 a 21 | No texto. Os arquivos de imagem originais não estão no repositório de documentação (pendência). As telas acrescentadas nas versões 2.5.0 e 3.0.0 não têm captura. |

---

## Casos de uso, requisitos e atores

| Versão | Caso de uso | Requisito e situação | Ator principal e observação |
|---|---|---|---|
| Antes | CU01 Consultar usuários e organizações | RF24 · Pendente | Equipe BidXchange com permissões administrativas |
| Depois | CU01 Consultar usuários e organizações | RF24 · Atendido | Equipe BidXchange com permissões administrativas |
| Antes | CU02 Ativar e desativar contas | RF13 · Pendente | Equipe BidXchange |
| Depois | CU02 Ativar e desativar contas | RF13 · Atendido | Equipe BidXchange |
| Antes | CU03 Consultar indicadores | RF21 · Parcial | Equipe BidXchange |
| Depois | CU03 Consultar indicadores | RF21 · Atendido | Equipe BidXchange |
| Antes | CU04 Consultar relatórios anteriores | RF22 · Pendente | Equipe BidXchange |
| Depois | CU04 Consultar relatórios anteriores | RF22 · Atendido | Equipe BidXchange |
| Antes | CU05 Exportar relatórios | RF23 · Pendente | Equipe BidXchange |
| Depois | CU05 Exportar relatórios | RF23 · Atendido | Equipe BidXchange |
| Antes | CU11 Consultar cotações | RF05, RF06 · Parcial | Membro da instituição ou do fornecedor |
| Depois | CU11 Consultar cotações | RF05, RF06 · Atendido | Membro da instituição ou do fornecedor |
| Antes | CU13 Editar rascunho de cotação | RF04 · Parcial | Proprietário ou solicitante da instituição |
| Depois | CU13 Editar rascunho de cotação | RF04 · Parcial | Proprietário ou solicitante da instituição. Na cotação publicada, só o prazo pode ser prorrogado. |
| Antes | CU18 Consultar avaliações recebidas | RF17 · Pendente | Membro do fornecedor |
| Depois | CU18 Consultar avaliações recebidas | RF17 · Atendido | Membro do fornecedor |
| Antes | CU19 Contatar suporte | RF14 · Parcial | Membro autenticado da instituição ou do fornecedor |
| Depois | CU19 Contatar suporte | RF14 · Atendido | Membro autenticado da instituição ou do fornecedor |

---

## Transições de estado

| Versão | Transição | Evento e ator | Condição e origem no código |
|---|---|---|---|
| Antes | Cotação: Aberta → Aguardando decisão | Passagem da data de encerramento (closes_at). Rotina do sistema (RF12). | Prevista e não implementada. Na versão 2.0.0 não há transição: a cotação deixa de aceitar propostas (is_accepting_proposals) e continua Aberta. |
| Depois | Cotação: Aberta → Encerrada sem escolha (rotina) | Fim da janela de decisão: prazo (closes_at) vencido há mais de 30 dias, valor configurável. Rotina diária do sistema (RF12). | Cotação aberta e sem vencedora; as propostas permanecem ativas, a ação é auditada e a instituição e os fornecedores são avisados; até 200 cotações por execução. services/quotes.py, close_expired_quotes. |
| Antes | Cotação: Aguardando decisão → Encerrada com escolha | Selecionar a proposta vencedora (CU15). Proprietário ou aprovador. | Prevista no RF12 e não implementada. Mesmas condições da seleção na cotação aberta. |
| Depois | Cotação: Aberta → Aguardando decisão | Passagem da data de encerramento (closes_at). Rotina do sistema (RF12). | Não existe: a cotação deixa de aceitar propostas (is_accepting_proposals) e continua Aberta, podendo ser decidida até que a rotina a encerre. |
| Antes | Cotação: Aguardando decisão → Encerrada sem escolha | Encerrar sem escolha (CU14). Proprietário ou solicitante. | Prevista no RF12 e não implementada. Mesmas condições do encerramento da cotação aberta. |
| Depois | Cotação: Aberta, prorrogação do prazo | Prorrogar o prazo de recebimento (CU13). Proprietário ou solicitante. | Sem mudança de estado. Só cotação aberta da própria instituição; o novo prazo deve ser posterior ao atual e respeitar a data limite de entrega; as propostas são preservadas e os fornecedores que as enviaram são avisados. |

---

## Relações do modelo conceitual

| Versão | Relação | Cardinalidade | Regra e origem no código |
|---|---|---|---|
| Antes | (linha nova) |
| Depois | Organização (instituição) envia Convite de fornecedor | 1:N | Um único convite pendente por instituição e e-mail; o convite expira e registra quem o enviou e quem o aceitou. SupplierInvitation.organization. |
| Antes | (linha nova) |
| Depois | Chamado de suporte tem Anexo | 1 : 0..1 | No máximo um anexo por chamado, em PDF, PNG, JPG ou TXT de até 2 MB, conferido pelo conteúdo. SupportRequestAttachment.support_request. |

---

## Funções sem requisito mapeado

| Versão | Função | Onde está no código | Situação em relação aos requisitos |
|---|---|---|---|
| Antes | (linha nova) |
| Depois | Convite de fornecedor por e-mail pela instituição, com expiração do link, limite de envios e registro em auditoria | accounts/services/supplier_invitations.py; bidxchange/views/supplier_invitations.py | Funcional sem requisito. O RF01 trata do cadastro, não do convite. |

---

## Execução nº 347 do Harness CI

| Versão | Item | Registro |
|---|---|---|
| Antes | Execução | Harness CI, fluxo django.yml, execução nº 293 (identificador 43119721343), disparada por envio (push) à branch develop. |
| Depois | Execução | Harness CI, fluxo django.yml, execução nº 347 (identificador 46805188750), disparada por envio (push) à branch main após a incorporação do pull request nº 109. |
| Antes | Revisão | 34853e0be3e2a69a70e77c2596657f6cd548a64d (versão 2.0.0 acrescida dos testes de requisitos, pull request nº 90). |
| Depois | Revisão | 7478b867df7978d6ac73411b0e7724549390a0b7 (versão 3.0.0). |
| Antes | Data e duração | 11 de novembro de 2026, das 20h25 às 20h28 (horário de Brasília); duração total de 3 min 15 s. |
| Depois | Data e duração | 2 de dezembro de 2026, das 00h47 às 00h51 (horário de Brasília); duração total de 3 min 52 s. |
| Antes | Ambiente | Imagem ubuntu-26.04 (versão 20261101.186.1) do GitHub Actions; PostgreSQL 18 (imagem postgres:18-alpine) como serviço nos jobs do servidor. |
| Depois | Ambiente | Imagens ubuntu-26.04 do GitHub Actions, versão 20261122.9.1 (interface e Python 3.12 e 3.13) e 20261129.15.1 (Python 3.14); PostgreSQL 18 (imagem postgres:18-alpine) como serviço nos jobs do servidor. |
| Antes | Resultado: harness/backend-py3.12 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 136,3 s, OK). |
| Depois | Resultado: harness/backend-py3.12 | Sucesso. 10 testes do harness e 450 testes Django aprovados (Ran 450 tests in 166,3 s, OK). |
| Antes | Resultado: harness/backend-py3.13 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 133,8 s, OK). |
| Depois | Resultado: harness/backend-py3.13 | Sucesso. 10 testes do harness e 450 testes Django aprovados (Ran 450 tests in 128,2 s, OK). |
| Antes | Resultado: harness/backend-py3.14 | Sucesso. 5 testes do harness e 348 testes Django aprovados (Ran 348 tests in 84,6 s, OK). |
| Depois | Resultado: harness/backend-py3.14 | Sucesso. 10 testes do harness e 450 testes Django aprovados (Ran 450 tests in 164,8 s, OK). |
| Antes | Resultado: harness/frontend | Sucesso em 36 s. 67 testes JavaScript, 67 aprovados e 0 falhas. |
| Depois | Resultado: harness/frontend | Sucesso em 31 s. 70 testes JavaScript, 70 aprovados e 0 falhas. |
| Antes | Avisos | Quatro avisos (warnings) sobre a descontinuação do Node.js 20 nas ações do GitHub e cinco notas (notices) sobre a migração da imagem ubuntu-latest, sem efeito no resultado. |
| Depois | Avisos | Os avisos da execução nº 347 não foram transcritos neste apêndice. |

---

## Figuras substituídas

| Figura | Antes | Depois |
|---|---|---|
| Figura 5 – Estados da cotação, da proposta e da votação interna | Nota informava que não havia encerramento automático (RF12). | <mark>Seta Aberta → Encerrada sem escolha também pela rotina diária (RF12); nota descreve a janela de 30 dias.</mark> |
| Figura 6 – Modelo conceitual | Notas N1 a N4. | <mark>Nota N5: anexo do chamado (0..1), convites de fornecedor (1..N) e relatório administrativo salvo.</mark> |

## Pontos para confirmação dos autores

1. **RF12 como parcial.** A versão 3.0.0 encerra sem escolha a cotação aberta 30 dias depois do prazo, mas não tem o estado Aguardando decisão descrito no catálogo revisado. Confirmar se o requisito deve continuar parcial ou se o texto do RF12 deve ser ajustado ao comportamento implementado.
2. **Capturas de tela e diagramas de casos de uso.** As Figuras 1 a 4 e 9 a 21 são da versão 2.0.0. Os diagramas ainda mostram como pendentes casos que já são atendidos, e as telas novas (relatórios, histórico, contas, diretório, avaliações recebidas, anexo de chamado e convite de fornecedor) não têm captura.
3. **Arquivos .brM3.** Os arquivos BidXchangeModelagem.brM3 e BidXchangeLogico.brM3 não foram atualizados, porque só podem ser editados na ferramenta de origem.
4. **Registros da execução nº 347.** Os logs completos da execução não foram arquivados junto à documentação, e os avisos dessa execução não foram transcritos no Apêndice J.
5. **Agendamento na Vercel.** O cron de encerramento de cotações está versionado no vercel.json, mas sua execução em produção não foi confirmada.
6. **Convite de fornecedor.** A função foi registrada no Apêndice I como funcional sem requisito. Confirmar se deve virar requisito no catálogo.
