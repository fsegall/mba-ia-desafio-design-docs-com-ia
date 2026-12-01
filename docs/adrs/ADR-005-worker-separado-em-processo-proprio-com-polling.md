# ADR-005: Worker separado em processo próprio, consumindo a outbox via polling

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

Com o padrão outbox decidido (ver ADR-001), é preciso definir quem lê a tabela `webhook_outbox` e dispara as entregas, e como esse consumidor é notificado de novos eventos. O MySQL, diferente do PostgreSQL, não tem um mecanismo nativo de notificação para processos externos (sem equivalente a `LISTEN`/`NOTIFY`); triggers de banco só executam SQL, não notificam um processo fora do banco (`[09:09] Diego`).

Também é preciso decidir se esse consumidor roda dentro do mesmo processo da API ou separado, dado o requisito de que a API poder reiniciar sem perder o processamento de eventos pendentes (`[09:11] Diego`).

## Decisão

O consumidor é um **worker em processo Node separado** da API HTTP, com entry point próprio (`src/worker.ts`, análogo ao padrão já existente em `src/server.ts`) e script dedicado (`npm run worker`). Conecta ao mesmo banco de dados (mesma `DATABASE_URL`) com uma instância própria de `PrismaClient`, já que `PrismaClient` é de uso recomendado por processo (`[09:11] Diego/Bruno`).

O worker consome a outbox via **polling em loop, a cada 2 segundos**: busca os eventos pendentes mais antigos (ordenados por `created_at`), processa, marca como entregue (`[09:09] Diego`). Essa cadência atende com margem o requisito de latência percebida pelos clientes de "abaixo de 10 segundos" (`[09:02] Marcos`, `[09:10] Larissa`: "a latência mínima vai ser 2 segundos no pior caso. Aceitamos").

Timeout de 10 segundos por chamada HTTP de entrega: um cliente que não responde dentro desse limite é tratado como falha e segue para o fluxo de retry (`[09:42] Diego/Sofia`, ver ADR-002).

**Limitação conhecida, aceita explicitamente**: com um único worker, a ordem de entrega dos eventos de um mesmo pedido é preservada (processamento em ordem de `created_at`), mas essa garantia de ordering **não é global** e depende de permanecer single-worker. Se o sistema escalar para múltiplos workers em paralelo no futuro, a ordenação por `order_id` exigiria particionamento ou lock pessimista — explicitamente definido como problema a resolver se e quando a escala exigir (`[09:12]-[09:13] Diego/Bruno/Larissa`). Os clientes não pediram garantia de ordering global, apenas consistência por pedido (`[09:14] Marcos`).

## Alternativas Consideradas

**Trigger de banco de dados para notificar o worker reativamente** — rejeitada. MySQL não tem mecanismo nativo de notificação a processos externos; a alternativa de workaround (trigger escrevendo em arquivo ou chamando um endpoint HTTP) foi descartada por complexidade e fragilidade desproporcionais ao ganho de latência, já que o polling de 2s já atende o requisito (`[09:09] Diego`: "fica esquisito").

**Worker executando dentro do mesmo processo da API** — rejeitada. Um reinício da API (deploy, crash, scaling) levaria o worker junto, interrompendo o processamento de eventos pendentes sem necessidade; processos separados isolam esse ciclo de vida (`[09:11] Diego`: "se a API reinicia, perde o worker").

## Consequências

**Positivas**
- Processamento de eventos sobrevive a reinícios/deploys da API, e vice-versa.
- Implementação simples (polling) sem necessidade de infraestrutura de notificação adicional, consistente com a decisão de evitar overengineering (ver ADR-001).
- Cadência de 2s dá margem confortável (5x) em relação ao requisito de 10s percebido pelo cliente.

**Negativas / trade-offs**
- Latência mínima de até 2 segundos é inerente ao polling, mesmo sem carga nenhuma na fila — não é "tempo real" no sentido estrito, é uma aproximação aceita explicitamente.
- Escalar para múltiplos workers no futuro não é transparente: exige revisitar a estratégia de ordering (particionamento por `order_id` ou lock pessimista), que fica como dívida arquitetural conhecida, não resolvida nesta decisão.
- Processo separado exige operação adicional (deploy, monitoramento e scaling do worker são independentes da API), em vez de escalar tudo junto.

## Referências

- ADR-001 (padrão outbox)
- ADR-002 (retry e DLQ, timeout de 10s por tentativa)
- `src/server.ts` (padrão de entry point replicado em `src/worker.ts`)
- `docs/RFC.md`
