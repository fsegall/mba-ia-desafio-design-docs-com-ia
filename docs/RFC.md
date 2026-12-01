# RFC — Sistema de Webhooks de Notificação de Pedidos

## Metadados

- **Autor:** Larissa (Tech Lead) — formalizando o que foi definido na reunião técnica de `TRANSCRICAO.md`, para revisão escrita antes do início da implementação (`[09:50] Larissa`: "vou abrir o doc de design da feature e marcar uma sessão pro Bruno e o Diego revisarem comigo antes da gente começar a codar")
- **Status:** Em revisão
- **Data:** reunião realizada numa quinta-feira, às 09:00 (data exata não especificada em `TRANSCRICAO.md`); este RFC é escrito em seguida, como registro formal da sessão
- **Revisores:** Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)

---

## Resumo executivo (TL;DR)

Vamos construir um sistema de webhooks outbound para notificar clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo) sobre mudanças de status de pedido, substituindo o polling atual via `GET /orders`. A entrega é assíncrona, baseada em padrão **Outbox no MySQL** existente, processada por um **worker separado em polling de 2s**, com **retry exponencial de 5 tentativas + DLQ**, autenticada por **HMAC-SHA256 com secret por endpoint**, e com garantia de **at-least-once** via `X-Event-Id`. O módulo reaproveita integralmente os padrões já existentes do projeto (erros, validação, autenticação, logging). Prazo estimado: 3 sprints, incluindo revisão de segurança da Sofia.

---

## Contexto e problema

Três clientes B2B pediram formalmente notificação em tempo real de mudanças de status de pedido; hoje eles fazem polling manual em `GET /orders`, o que é lento e caro para a integração deles (`[09:00]-[09:02] Marcos`). A Atlas Comercial sinalizou risco de migrar para um concorrente se isso não for entregue até o fim do trimestre. "Tempo real", na definição dos próprios clientes, significa latência abaixo de 10 segundos — não é um requisito de streaming instantâneo (`[09:02] Marcos`).

A aplicação hoje não tem nenhum mecanismo de notificação externa, eventos ou filas (ver `docs/PRD.md`, contexto da aplicação existente). A mudança de status de pedido já ocorre dentro de uma transação não trivial em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que atualiza `orders`, insere em `order_status_history` e debita/reabastece `stockQuantity`. Qualquer solução de webhook precisa se encaixar nessa transação sem degradar sua confiabilidade ou performance, e sem depender da disponibilidade de sistemas de clientes externos para a transação de negócio ser concluída (`[09:04] Bruno`).

---

## Proposta técnica

A proposta tem cinco pilares, cada um detalhado em sua própria ADR (ver "Decisões relacionadas"):

1. **Outbox no MySQL** — ao mudar o status do pedido, uma linha é inserida em `webhook_outbox` na mesma transação SQL de `changeStatus`, via uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)`. Garante atomicidade entre "status mudou" e "evento foi registrado", sem acoplar a transação à disponibilidade de terceiros. (ADR-001)
2. **Worker separado, em polling de 2s** — processo Node independente (`src/worker.ts`), com `PrismaClient` próprio, lê a outbox, dispara chamadas HTTP com timeout de 10s, marca eventos como entregues. Roda isolado da API para sobreviver a reinícios independentes. (ADR-005)
3. **Retry e Dead Letter Queue** — backoff exponencial de 5 tentativas (1m/5m/30m/2h/12h); após esgotar, o evento move para `webhook_dead_letter`, com reprocessamento manual via endpoint administrativo (`role ADMIN`). (ADR-002)
4. **Autenticação por HMAC-SHA256** — cada endpoint de webhook cadastrado tem secret própria, assinatura no header `X-Signature`, com rotação e grace period de 24h. (ADR-003)
5. **Entrega at-least-once com `X-Event-Id`** — cada evento recebe um UUID na inserção, enviado em todas as tentativas (inclusive reentregas); deduplicação é responsabilidade do cliente, documentada no portal de desenvolvedor. (ADR-004)

O módulo (`src/modules/webhooks/`) segue estritamente a estrutura, convenções de erro (prefixo `WEBHOOK_`), validação e autenticação já existentes no projeto, sem introduzir mecanismos paralelos (ADR-006). O detalhamento de contratos HTTP, matriz de erros e fluxos passo a passo fica no FDD — este RFC fixa a abordagem, não a especificação de implementação.

---

## Alternativas consideradas

**Redis Streams (ou fila dedicada equivalente) em vez de Outbox no MySQL.** Resolveria entrega assíncrona de forma mais "nativa" a um sistema de filas, mas exigiria subir e operar uma peça de infraestrutura nova (cluster Redis) sem necessidade real, dado que o MySQL existente já resolve o problema. Descartada por overengineering para o porte do time (`[09:06]-[09:07] Larissa/Diego`).

**Notificação reativa via trigger de banco, em vez de polling do worker.** MySQL não tem mecanismo nativo equivalente a `LISTEN`/`NOTIFY` do PostgreSQL; um trigger só executa SQL, não notifica um processo externo. Workarounds (escrever em arquivo, chamar um endpoint HTTP a partir do trigger) foram descartados por complexidade e fragilidade desproporcionais, já que o polling de 2s atende com margem o requisito de latência de 10s. Descartada (`[09:09] Diego`).

**Garantia de entrega exactly-once, em vez de at-least-once.** Exigiria coordenação transacional entre plataforma e cliente, substancialmente mais complexa de implementar e operar. Descartada em favor de at-least-once com `X-Event-Id` para dedup client-side, alinhado ao padrão adotado por Stripe e GitHub (`[09:25] Diego`).

---

## Questões em aberto

- **Rate limiting de envio para o cliente.** Se um cliente tiver muitos pedidos mudando de status num curto intervalo, o worker pode disparar um volume alto de chamadas para o mesmo endpoint sem nenhum limite. A equipe decidiu não implementar isso nesta fase, mas observar o comportamento em produção e decidir depois se vira necessário (`[09:38]-[09:39] Diego/Larissa`).
- **Estratégia de ordering ao escalar para múltiplos workers.** Com um único worker, a ordem de entrega por `order_id` é preservada implicitamente pela ordem de processamento da outbox. Se o sistema precisar escalar para múltiplos workers em paralelo, essa garantia se perde, e a equipe não decidiu ainda entre particionamento por `order_id` ou lock pessimista — ficou registrado como problema a resolver quando (e se) a escala exigir (`[09:12]-[09:13] Diego/Bruno/Larissa`).

---

## Impacto e riscos

**Impacto.** Elimina a necessidade de polling em `GET /orders` pelos três clientes B2B identificados, com latência percebida de poucos segundos. Reduz risco comercial de perda do cliente Atlas Comercial, que condicionou a continuidade da parceria à entrega até o fim do trimestre (`[09:00] Marcos`). Estimativa de 3 sprints, incluindo janela dedicada de revisão de segurança da Sofia antes do deploy (`[09:45]-[09:47]`).

**Riscos.**
- Acúmulo de linhas na `webhook_outbox` ao longo do tempo sem rotina de arquivamento definida nesta fase (arquivamento após ~30 dias foi mencionado como ideia, mas fica fora do escopo — `[09:08] Diego`).
- Ponto único de processamento (worker único) é também ponto único de falha para a entrega de webhooks; se o worker cair, nenhum evento é processado até ele voltar (a outbox continua acumulando eventos pendentes, sem perda de dados, mas com atraso).
- Vazamento de secret do lado do cliente já ocorreu uma vez no passado (incidente citado por Diego); a mitigação via secret por endpoint + rotação com grace period (ADR-003) reduz o raio de impacto, mas não elimina o risco de vazamento em si.
- Dependência de disciplina de implementação dos clientes para a deduplicação via `X-Event-Id` — um cliente que não implementar isso corretamente pode processar efeitos duplicados.

---

## Decisões relacionadas

- [ADR-001 — Padrão Outbox no MySQL](adrs/ADR-001-outbox-pattern-no-mysql.md)
- [ADR-002 — Retry com backoff exponencial e Dead Letter Queue](adrs/ADR-002-retry-com-backoff-exponencial-e-dead-letter-queue.md)
- [ADR-003 — Autenticação HMAC-SHA256 com secret por endpoint](adrs/ADR-003-autenticacao-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-004 — Garantia at-least-once com X-Event-Id](adrs/ADR-004-garantia-at-least-once-com-x-event-id.md)
- [ADR-005 — Worker separado em processo próprio, com polling](adrs/ADR-005-worker-separado-em-processo-proprio-com-polling.md)
- [ADR-006 — Reuso dos padrões existentes do projeto](adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md)
