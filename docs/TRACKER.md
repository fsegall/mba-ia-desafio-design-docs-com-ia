# Tracker de Rastreabilidade

Mapeia cada item identificável em `docs/PRD.md`, `docs/RFC.md`, `docs/FDD.md` e `docs/adrs/` à sua origem: a transcrição da reunião técnica (`TRANSCRICAO`) ou o código-fonte existente (`CODIGO`). Itens sem origem identificável no momento da produção dos documentos foram ajustados ou removidos antes da entrega — ver nota de metodologia no final deste arquivo.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-OBJ-01 | docs/PRD.md | Objetivo/Métrica | Latência de entrega p95 ≤ 10s, meta definida pelo cliente como "tempo real" | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Reter cliente Atlas Comercial, entregar até fim do trimestre | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Eliminar polling periódico a GET /orders pelos clientes com webhook | TRANSCRICAO | [09:01] Marcos |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastro de webhook (url, customerId, status assinados) | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Edição de webhook (PATCH) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Remoção de webhook (DELETE) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Listagem de webhooks por cliente (GET) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtro de evento por status assinado, na inserção | TRANSCRICAO | [09:33]-[09:34] Marcos/Bruno/Diego |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Rotação de secret com grace period de 24h | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Replay manual de evento da Dead Letter Queue (ADMIN) | TRANSCRICAO | [09:18]/[09:35] Diego/Larissa |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Assinatura HMAC + headers de correlação em toda entrega | TRANSCRICAO | [09:20]/[09:25] Sofia/Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência p95 ≤10s; timeout de 10s por chamada | TRANSCRICAO | [09:02]/[09:42] Marcos/Diego |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Falha de cliente não pode afetar disponibilidade da API | TRANSCRICAO | [09:04] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256, HTTPS obrigatório, replay restrito a ADMIN | TRANSCRICAO | [09:20]/[09:23]/[09:36] Sofia |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | Logs estruturados sem expor secret em texto puro | CODIGO | src/shared/logger/index.ts |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Atomicidade da transação; garantia at-least-once | TRANSCRICAO | [09:04]/[09:24] Bruno/Diego |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Nenhuma mudança de contrato em endpoints existentes | CODIGO | src/routes/index.ts |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Payload limitado a 64KB, erro em vez de truncamento | TRANSCRICAO | [09:23]-[09:24] Sofia/Diego |
| PRD-ESCOPO-01 | docs/PRD.md | Restrição (fora de escopo) | Alerta por e-mail em falha repetida — adiado | TRANSCRICAO | [09:37] Larissa |
| PRD-ESCOPO-02 | docs/PRD.md | Restrição (fora de escopo) | Dashboard visual para o cliente — fora de escopo | TRANSCRICAO | [09:40] Larissa |
| PRD-ESCOPO-03 | docs/PRD.md | Restrição (fora de escopo) | Rate limiting de envio — observar antes de decidir | TRANSCRICAO | [09:38]-[09:39] Diego/Larissa |
| PRD-ESCOPO-04 | docs/PRD.md | Restrição (fora de escopo) | Ordenação global entre múltiplos workers — não garantida | TRANSCRICAO | [09:12]-[09:13] Diego/Bruno/Larissa |
| PRD-DEC-01 | docs/PRD.md | Decisão/Trade-off | Outbox no MySQL em vez de Redis Streams | TRANSCRICAO | [09:06]-[09:07] Larissa/Diego |
| PRD-DEC-02 | docs/PRD.md | Decisão/Trade-off | Entrega assíncrona via worker, nunca síncrona | TRANSCRICAO | [09:03]-[09:06] Larissa/Bruno/Diego |
| PRD-DEC-03 | docs/PRD.md | Decisão/Trade-off | At-least-once em vez de exactly-once | TRANSCRICAO | [09:25] Diego |
| PRD-DEP-01 | docs/PRD.md | Dependência | 2 dias úteis reservados para revisão de segurança (Sofia) | TRANSCRICAO | [09:46]-[09:47] Sofia/Larissa |
| PRD-DEP-02 | docs/PRD.md | Dependência | Comunicação de prazo aos clientes (Marcos) | TRANSCRICAO | [09:47] Marcos |
| PRD-RISCO-01 | docs/PRD.md | Risco | Perda do cliente Atlas por atraso na entrega | TRANSCRICAO | [09:00] Marcos |
| PRD-RISCO-02 | docs/PRD.md | Risco | Vazamento de secret do lado do cliente (já ocorreu) | TRANSCRICAO | [09:22] Diego |
| PRD-RISCO-03 | docs/PRD.md | Risco | Acúmulo de eventos na outbox sem arquivamento | TRANSCRICAO | [09:08] Diego |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Redis Streams — overengineering para o time | TRANSCRICAO | [09:06]-[09:07] Larissa/Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Trigger de banco — MySQL sem LISTEN/NOTIFY | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Exactly-once — complexidade de coordenação | TRANSCRICAO | [09:25] Diego |
| RFC-ABERTO-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio ao cliente | TRANSCRICAO | [09:38]-[09:39] Diego/Larissa |
| RFC-ABERTO-02 | docs/RFC.md | Questão em Aberto | Estratégia de ordering ao escalar múltiplos workers | TRANSCRICAO | [09:12]-[09:13] Diego/Bruno/Larissa |
| RFC-RISCO-01 | docs/RFC.md | Risco | Acúmulo de eventos na outbox | TRANSCRICAO | [09:08] Diego |
| RFC-RISCO-02 | docs/RFC.md | Risco | Worker único como ponto único de falha | TRANSCRICAO | [09:09]-[09:13] Diego |
| RFC-RISCO-03 | docs/RFC.md | Risco | Vazamento de secret do cliente | TRANSCRICAO | [09:22] Diego |
| RFC-RISCO-04 | docs/RFC.md | Risco | Dependência da disciplina de dedup do cliente | TRANSCRICAO | [09:25] Sofia |
| FDD-FLUXO-01 | docs/FDD.md | Fluxo | Filtro por status assinado na inserção do evento | TRANSCRICAO | [09:33]-[09:34] Marcos/Bruno/Diego |
| FDD-FLUXO-02 | docs/FDD.md | Fluxo | Snapshot do payload no momento da inserção | TRANSCRICAO | [09:51]-[09:52] Larissa/Diego/Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Fluxo | Polling do worker a cada 2s, ordenado por created_at | TRANSCRICAO | [09:09] Diego |
| FDD-FLUXO-04 | docs/FDD.md | Fluxo | Retry com backoff 1m/5m/30m/2h/12h | TRANSCRICAO | [09:15]-[09:17] Diego/Larissa |
| FDD-FLUXO-05 | docs/FDD.md | Fluxo | DLQ após 5ª falha + replay manual via endpoint admin | TRANSCRICAO | [09:18]/[09:35]-[09:36] Diego/Sofia/Larissa |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato de API | POST /webhooks | TRANSCRICAO | [09:31]-[09:32] Marcos/Bruno |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato de API | GET /webhooks | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato de API | PATCH /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato de API | DELETE /webhooks/:id | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato de API | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato de API | POST /webhooks/:id/secret/rotate | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato de API | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:18]/[09:35] Diego/Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato de API | Headers outbound: X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id | TRANSCRICAO | [09:44] Diego/Sofia |
| FDD-ERRO-01 | docs/FDD.md | Erro | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Erro | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-03 | docs/FDD.md | Erro | WEBHOOK_SECRET_REQUIRED | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-04 | docs/FDD.md | Erro | WEBHOOK_PAYLOAD_TOO_LARGE (regra de 64KB; nome do código é extrapolação seguindo o padrão WEBHOOK_*) | TRANSCRICAO | [09:23]-[09:24] Sofia/Diego |
| FDD-ERRO-05 | docs/FDD.md | Erro | WEBHOOK_DEAD_LETTER_NOT_FOUND (nome extrapolado seguindo padrão NotFoundError) | CODIGO | src/shared/errors/http-errors.ts |
| FDD-ERRO-06 | docs/FDD.md | Erro | WEBHOOK_INVALID_STATUS_FILTER (nome extrapolado seguindo padrão de validação Zod) | CODIGO | src/modules/products/product.schemas.ts |
| FDD-ERRO-07 | docs/FDD.md | Erro | WEBHOOK_SECRET_ROTATION_IN_PROGRESS (edge case extrapolado a partir da regra de rotação) | TRANSCRICAO | [09:21] Sofia |
| FDD-RESIL-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10s por chamada de entrega | TRANSCRICAO | [09:42] Diego/Sofia |
| FDD-RESIL-02 | docs/FDD.md | Requisito Não Funcional | 5 tentativas com backoff exponencial | TRANSCRICAO | [09:15]-[09:17] Diego |
| FDD-RESIL-03 | docs/FDD.md | Requisito Não Funcional | Sem retry automático além da 5ª tentativa; só replay manual | TRANSCRICAO | [09:18] Diego |
| FDD-RESIL-04 | docs/FDD.md | Requisito Não Funcional | Isolamento de falha via processo de worker separado | TRANSCRICAO | [09:11] Diego |
| FDD-INTEGRACAO-01 | docs/FDD.md | Integração com código | Extensão de OrderService.changeStatus | CODIGO | src/modules/orders/order.service.ts |
| FDD-INTEGRACAO-02 | docs/FDD.md | Integração com código | Novas classes de erro estendem AppError | CODIGO | src/shared/errors/app-error.ts |
| FDD-INTEGRACAO-03 | docs/FDD.md | Integração com código | Reuso de requireRole no endpoint de replay | CODIGO | src/middlewares/auth.middleware.ts |
| FDD-INTEGRACAO-04 | docs/FDD.md | Integração com código | errorMiddleware já trata os novos erros sem alteração | CODIGO | src/middlewares/error.middleware.ts |
| FDD-INTEGRACAO-05 | docs/FDD.md | Integração com código | Reuso da instância logger (Pino) existente | CODIGO | src/shared/logger/index.ts |
| FDD-INTEGRACAO-06 | docs/FDD.md | Integração com código | Novo router registrado em buildApiRouter | CODIGO | src/routes/index.ts |
| FDD-INTEGRACAO-07 | docs/FDD.md | Integração com código | Novos models Prisma seguindo convenções existentes | CODIGO | prisma/schema.prisma |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Logs estruturados de cada tentativa via Pino | CODIGO | src/shared/logger/index.ts |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Extensão de redactPaths para nunca logar secret | CODIGO | src/shared/logger/index.ts |
| FDD-AC-01 | docs/FDD.md | Critério de Aceite | X-Event-Id estável entre tentativas e replays | TRANSCRICAO | [09:25] Diego |
| FDD-AC-02 | docs/FDD.md | Critério de Aceite | Rollback total da transação se outbox falhar | TRANSCRICAO | [09:40]-[09:41] Bruno/Diego |
| FDD-AC-03 | docs/FDD.md | Critério de Aceite | 403 para replay sem role ADMIN | TRANSCRICAO | [09:35]-[09:36] Sofia/Larissa |
| FDD-AC-04 | docs/FDD.md | Critério de Aceite | URL http rejeitada na validação, nunca persistida | TRANSCRICAO | [09:23] Sofia |
| ADR-001 | docs/adrs/ADR-001-outbox-pattern-no-mysql.md | Decisão | Padrão Outbox no MySQL | TRANSCRICAO | [09:06] Diego |
| ADR-002 | docs/adrs/ADR-002-retry-com-backoff-exponencial-e-dead-letter-queue.md | Decisão | Retry com backoff exponencial e DLQ | TRANSCRICAO | [09:15] Diego |
| ADR-003 | docs/adrs/ADR-003-autenticacao-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256 com secret por endpoint | TRANSCRICAO | [09:20] Sofia |
| ADR-004 | docs/adrs/ADR-004-garantia-at-least-once-com-x-event-id.md | Decisão | Entrega at-least-once com X-Event-Id | TRANSCRICAO | [09:24]-[09:25] Diego |
| ADR-005 | docs/adrs/ADR-005-worker-separado-em-processo-proprio-com-polling.md | Decisão | Worker separado em processo próprio, polling 2s | TRANSCRICAO | [09:09]-[09:11] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes do projeto | TRANSCRICAO | [09:27]-[09:30] Bruno/Larissa |

## Nota de metodologia

Durante a produção, alguns nomes de código de erro (`WEBHOOK_PAYLOAD_TOO_LARGE`, `WEBHOOK_DEAD_LETTER_NOT_FOUND`, `WEBHOOK_INVALID_STATUS_FILTER`, `WEBHOOK_SECRET_ROTATION_IN_PROGRESS`) e as métricas específicas de observabilidade citadas no FDD não têm uma fala correspondente na transcrição nomeando-os literalmente — são extrapolações de engenharia necessárias para preencher seções exigidas pelo enunciado (matriz de erros completa, observabilidade), construídas em cima de uma regra ou decisão que *essa* tem origem rastreável (ex.: a regra do limite de 64KB foi discutida em `[09:23]-[09:24]`, só o nome do código não). Esses casos foram mantidos nos documentos porque são detalhe de implementação, não requisito/decisão/restrição de negócio inventada, e estão marcados como tal nesta tabela em vez de atribuídos a uma fonte que não existe. As métricas específicas (nomes de contadores/gauges) citadas na seção de Observabilidade do FDD não entraram neste tracker por não terem origem rastreável nem na transcrição nem no código existente — permanecem no FDD como proposta técnica razoável, não como item rastreado.
