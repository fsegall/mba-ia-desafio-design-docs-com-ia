# Order Management System — Documentação da feature de Webhooks

> O enunciado original deste desafio (MBA em Engenharia de Software com IA, devfullcycle) está preservado no histórico deste fork, no commit inicial `7ef4317`. Este README documenta o processo de produção da documentação, não o enunciado.

## Sobre o desafio

O desafio parte de uma transcrição de reunião técnica (`TRANSCRICAO.md`) em que uma equipe já decidiu, em ~55 minutos de conversa, como construir um sistema de webhooks de notificação de pedidos para um Order Management System existente — mas nada daquilo ficou registrado além da própria gravação. A tarefa é transformar essa transcrição e o código-fonte real da aplicação num pacote de documentação técnica completo (PRD, RFC, ADRs, FDD, tracker de rastreabilidade), usando IA como ferramenta principal de produção, sem inventar nenhum requisito, decisão ou restrição que não tenha origem identificável na reunião ou no código.

Na prática, isso significa que o trabalho não é "escrever documentação de uma feature nova", é **reconstruir, com disciplina de rastreabilidade, decisões que já foram tomadas** — o que muda completamente a ordem de produção ideal em relação a um design feito do zero (ver "Workflow adotado" abaixo).

## Ferramentas de IA utilizadas

- **Claude Code (Claude Sonnet 5)** — única ferramenta usada. Leu `TRANSCRICAO.md` e os arquivos reais do código-fonte diretamente do repositório clonado (não via cópia manual de trechos), e gerou cada documento como arquivo, dentro de uma sessão conversacional com checkpoints de revisão entre cada etapa, não como um prompt único gerando o pacote inteiro de uma vez.

## Workflow adotado

1. **Fork e setup** do repositório base.
2. **Checagem de alinhamento com o curso** — antes de escrever qualquer documento, conferi se os formatos de PRD/RFC/FDD/ADR exigidos pelo desafio batiam com o que o módulo "Design Docs com IA" do curso efetivamente ensinou. PRD, FDD e ADR tinham prompt e/ou exemplo dedicado no material do curso; RFC não tinha um exemplo *worked*, só a definição conceitual (RFC é deliberativo, circula alternativas antes da decisão; ADR é registro depois da decisão). Resolvido ao notar que o próprio `INSTRUCTIONS.md` deste desafio já especifica as seções obrigatórias do RFC em detalhe suficiente para produzi-lo sem depender de um exemplo externo.
3. **Exploração do código real** — antes de escrever qualquer ADR, li os arquivos que a documentação precisaria referenciar: `order.service.ts` (a transação de `changeStatus`), a hierarquia de erros (`app-error.ts`/`http-errors.ts`), os middlewares de autenticação e erro, o logger, o padrão de módulo (`products/` como referência) e o schema Prisma. Sem isso, o FDD não teria como cumprir a exigência de citar caminhos de arquivo reais.
4. **Produção dos documentos na ordem sugerida pelo enunciado**: ADRs → RFC → FDD → PRD → Tracker → README. Essa ordem pareceu contraintuitiva a princípio (o natural, numa feature nova, seria PRD → RFC → ADR) — mas faz sentido justamente porque as decisões já existiam fechadas na reunião; extrair essas decisões primeiro (ADRs) dá o esqueleto factual mais sólido para reconstruir "o que foi proposto e por quê" (RFC) em cima dele.
5. **Checkpoints de revisão entre documentos** — depois de cada documento gerado, houve uma pausa para confirmação antes de seguir para o próximo, incluindo uma correção de entendimento sobre o mecanismo de polling do worker (confirmando que o worker lê a fila `webhook_outbox` já pré-filtrada, e não detecta mudanças de status diretamente).
6. **Tracker por último entre os documentos de conteúdo**, varrendo PRD/RFC/FDD/ADRs já prontos para montar a rastreabilidade — e usado também como auditoria retroativa (ver "Iterações e ajustes").

## Prompts customizados

**1. Geração de ADRs**, adaptado da estrutura MADR ensinada no curso, com uma restrição adicional específica deste desafio (nunca inventar alternativa não discutida):

```text
Gere uma ADR em formato MADR para cada uma das decisões abaixo, extraídas
da reunião em TRANSCRICAO.md. Para cada ADR:
- Cite o timestamp exato e quem tomou/propôs a decisão (formato [hh:mm] Nome).
- Preencha "Alternativas Consideradas" apenas com alternativas que foram
  realmente mencionadas e descartadas na reunião — nunca invente uma
  alternativa hipotética que não foi discutida.
- Em "Consequências", separe positivas e negativas, com pelo menos um
  trade-off real.
- Se a decisão tiver relação direta com um arquivo real do código
  (ex: order.service.ts), cite o caminho exato nas Referências.

Decisões a cobrir: outbox no MySQL, retry com backoff e DLQ, HMAC-SHA256
por endpoint, at-least-once com X-Event-Id, worker separado em polling,
reuso dos padrões existentes do projeto.
```

**2. Seção "Integração com o sistema existente" do FDD**, adaptado do `PROMPT_FDD.MD` do curso, com a exigência específica deste desafio de citar arquivos reais:

```text
Usando a estrutura do PROMPT_FDD.MD do curso como base, gere a seção
"Integração com o sistema existente". Regras:
- Cite no mínimo 4 caminhos de arquivo reais do código-base (não invente
  nomes de arquivo).
- Para cada caminho, explique concretamente o que muda ou é reaproveitado,
  nunca uma descrição genérica.
- Na matriz de erros, use o prefixo WEBHOOK_ em todos os códigos, seguindo
  o padrão real já usado em http-errors.ts (ex: INSUFFICIENT_STOCK).
- Se um código de erro não tiver fala correspondente na transcrição, não
  finja que tem — marque como extrapolação de implementação em vez de
  inventar uma origem falsa.
```

**3. Auditoria de honestidade do Tracker**, escrito especificamente para este desafio depois de notar que algumas linhas do primeiro rascunho citavam a transcrição de forma frouxa demais:

```text
Revise cada linha do Tracker com Fonte = CODIGO ou TRANSCRICAO e pergunte:
essa localização realmente sustenta esse item, ou é uma inferência minha?
Se for inferência, não force uma citação enganosa — descreva no resumo
que é extrapolação e cite a decisão real de onde ela decorre. O objetivo
do tracker é expor possível alucinação, não escondê-la.
```

## Iterações e ajustes

Foram cerca de 4 ciclos principais de geração e correção, além dos checkpoints de revisão entre documentos:

1. **Formato do RFC**: a primeira hipótese de trabalho era que faltaria material do curso para o RFC (nenhum módulo concluído tinha um exemplo *worked*). Investigação mostrou que não era um gap de módulo incompleto — o conceito estava coberto no módulo já concluído — e que o próprio enunciado do desafio já define as seções obrigatórias do RFC com detalhe suficiente. Ajuste: abandonar a ideia de buscar um template de mercado genérico e seguir a especificação do próprio `INSTRUCTIONS.md`.
2. **Códigos de erro sem origem literal**: a primeira versão da matriz de erros do FDD citava a transcrição para todos os códigos `WEBHOOK_*`, mas ao montar o Tracker ficou claro que quatro deles (`WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_INVALID_STATUS_FILTER`, `WEBHOOK_SECRET_ROTATION_IN_PROGRESS`) não têm o nome exato dito na reunião — só a regra de negócio subjacente tem origem rastreável. Ajuste: marcar esses casos explicitamente como extrapolação de implementação no Tracker, em vez de forçar uma citação que pareceria mais rastreável do que realmente é.
3. **Métricas de observabilidade sem origem**: a seção de Observabilidade do FDD (nomes específicos de métricas) não tinha origem nem na transcrição nem no código. Ajuste: manter o conteúdo no FDD como proposta técnica razoável (a seção é exigida pelo enunciado), mas não incluir essas métricas específicas no Tracker como se tivessem rastreabilidade que não existe.
4. **Ordem de produção**: a estranheza inicial com a ordem ADR → RFC → FDD → PRD (em vez do fluxo "natural" PRD → RFC → ADR) exigiu entender explicitamente *por que* essa ordem faz sentido neste cenário específico de documentação retroativa — registrado na seção "Workflow adotado".

## Como navegar a entrega

Ordem sugerida de leitura, do mais fundamental ao mais consolidado:

1. [`docs/adrs/`](docs/adrs/) — as 6 decisões arquiteturais individuais, ponto de partida factual
2. [`docs/RFC.md`](docs/RFC.md) — proposta técnica consolidada, referencia as ADRs
3. [`docs/FDD.md`](docs/FDD.md) — especificação de implementação, contratos e integração com o código real
4. [`docs/PRD.md`](docs/PRD.md) — visão de produto e negócio, consolidação final
5. [`docs/TRACKER.md`](docs/TRACKER.md) — rastreabilidade de cada item à transcrição ou ao código
6. `TRANSCRICAO.md` — fonte primária, para quem quiser verificar qualquer citação `[hh:mm] Nome` contra a fala original
