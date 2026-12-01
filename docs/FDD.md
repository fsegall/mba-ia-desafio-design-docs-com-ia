# FDD — Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Responsável técnico: Bruno (Engenheiro Pleno, time de Pedidos) e Diego (Engenheiro Sênior, time de Plataforma)

---

## 1. Contexto e motivação técnica

Este documento detalha a implementação do sistema de webhooks outbound definido em [`docs/RFC.md`](RFC.md) e nas ADRs em [`docs/adrs/`](adrs/). A feature precisa se encaixar na transação existente de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) sem acoplar a mudança de status à disponibilidade de sistemas externos, e sem introduzir padrões divergentes dos já estabelecidos no restante da base de código (ver ADR-006).

Atores: clientes B2B que cadastram e consomem webhooks via API autenticada; usuários operadores/administradores do sistema que gerenciam cadastros e, no caso de `ADMIN`, reprocessam entregas falhas. Limite de escopo: a feature é puramente outbound — a plataforma envia, nunca recebe webhooks de clientes (`[09:02] Sofia`).

## 2. Objetivos técnicos

- Garantir atomicidade entre a mudança de status do pedido e o registro do evento de notificação (zero perda de evento, zero evento "fantasma" após rollback).
- Entregar eventos com latência percebida abaixo de 10 segundos no caso comum (meta: 2 a 4 segundos, dado o polling de 2s do worker).
- Garantir que nenhuma falha de um endpoint de cliente afete a entrega a outros endpoints ou a disponibilidade da API principal.
- Preservar ordenação de eventos por `order_id` enquanto o sistema operar com um único worker (limitação conhecida, não garantia global — ver ADR-005).

## 3. Escopo e exclusões

**Incluído**
- CRUD de configuração de webhook (cadastro, edição, remoção, listagem) por cliente.
- Rotação de secret com grace period.
- Processamento assíncrono via outbox + worker, com retry e DLQ.
- Histórico de entregas (últimas 100) por webhook.
- Endpoint administrativo de replay manual de DLQ.

**Excluído desta fase**
- Alerta automático (e-mail) ao cliente quando o webhook está falhando repetidamente (`[09:37] Larissa`: "fora de escopo dessa fase. Talvez próxima fase").
- Rate limiting de envio por cliente — fica como questão em aberto, a observar em produção (`[09:38]-[09:39]`, ver RFC).
- Dashboard visual para o cliente acompanhar seus webhooks — fora de escopo, projeto separado do time de frontend (`[09:40] Larissa`).
- Qualquer estratégia de particionamento/escala horizontal do worker (ver ADR-005, limitação conhecida).

## 4. Fluxos detalhados e diagramas

### 4.1 Criação do evento na outbox

1. `OrderService.changeStatus` valida a transição de status (`canTransition`, `src/modules/orders/order.status.ts`) e executa débito/reposição de estoque, como hoje.
2. Antes de commitar, chama `publishWebhookEvent(tx, order, fromStatus, toStatus)`.
3. `publishWebhookEvent` busca os `WebhookEndpoint` ativos do `customerId` do pedido cujos `subscribedStatuses` incluem o novo status (`toStatus`). Se nenhum endpoint estiver inscrito nesse status, nada é inserido — filtragem ocorre na inserção, não no envio (`[09:33]-[09:34] Bruno/Diego`).
4. Para cada endpoint correspondente, insere uma linha em `webhook_outbox` com: `id` (UUID gerado agora — `[09:51] Larissa`), `webhookEndpointId`, `eventType` (`"order.status_changed"`), `payload` já renderizado (snapshot do pedido no momento da transição — `[09:52] Larissa/Diego/Bruno`), `status = PENDING`, `attempts = 0`.
5. Commit da transação. Se qualquer etapa acima falhar, a transação inteira (incluindo a mudança de status) sofre rollback — não existe cenário de status mudado sem evento registrado (ADR-001).

### 4.2 Processamento pelo worker

1. Loop a cada 2 segundos (`src/worker.ts`): busca até N eventos `PENDING` com `nextAttemptAt <= now()`, ordenados por `createdAt` ascendente.
2. Para cada evento: monta o payload final, calcula `X-Signature` (HMAC-SHA256 do corpo com a secret ativa do endpoint — ADR-003), monta headers (`X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id`, `Content-Type: application/json`).
3. Faz `POST` para a `url` do `WebhookEndpoint`, com timeout de 10 segundos.
4. Registra uma linha em `webhook_deliveries` com resultado (status HTTP, corpo de resposta truncado, latência, sucesso/falha).
5. Se sucesso (2xx): marca o evento como `DELIVERED`.
6. Se falha (timeout, erro de rede, status não-2xx): incrementa `attempts`; se `attempts < 5`, calcula `nextAttemptAt` pelo cronograma de backoff (4.3); se `attempts >= 5`, segue para DLQ (4.4).

### 4.3 Retry com backoff

Cronograma fixo de intervalos por tentativa (ADR-002): 1 minuto → 5 minutos → 30 minutos → 2 horas → 12 horas. Cada falha agenda a próxima tentativa via `nextAttemptAt`; o worker só volta a tentar aquele evento quando a cadência de polling (passo 4.2.1) alcançar esse horário.

### 4.4 Dead Letter Queue e replay

1. Após a 5ª tentativa falhar, o evento é removido de `webhook_outbox` e inserido em `webhook_dead_letter`, com `payload`, `reason` (motivo da última falha) e `failedAt`.
2. Administrador (`role ADMIN`) chama `POST /admin/webhooks/dead-letter/:id/replay`.
3. O evento é removido da DLQ e reinserido em `webhook_outbox` como `PENDING`, `attempts = 0`, com o mesmo `id` original (preserva `X-Event-Id` para que o cliente ainda consiga deduplicar corretamente contra a entrega original).
4. A ação de replay é logada (quem, quando, qual evento) para auditoria (`[09:36] Sofia`).

## 5. Contratos públicos (endpoints HTTP com payloads de exemplo, headers, status codes)

Todos os endpoints abaixo exigem autenticação (`authenticate`, `src/middlewares/auth.middleware.ts`); o de replay exige adicionalmente `requireRole('ADMIN')`.

### 5.1 `POST /webhooks` — cadastrar webhook

Request:
```json
{
  "customerId": "c3b1a2d0-9e4a-4b3a-8c2a-1f0a9e8d7c6b",
  "url": "https://atlas-comercial.example.com/hooks/orders",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"]
}
```
Response `201 Created`:
```json
{
  "id": "5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b",
  "customerId": "c3b1a2d0-9e4a-4b3a-8c2a-1f0a9e8d7c6b",
  "url": "https://atlas-comercial.example.com/hooks/orders",
  "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
  "secret": "whsec_7f3a9c1e8b4d6a2f0e9c7b5a3d1f8e6c",
  "active": true,
  "createdAt": "2024-11-07T09:12:00.000Z"
}
```
A `secret` só é retornada completa neste momento de criação (e na rotação, 5.6); leituras subsequentes (`GET`) nunca a expõem em texto puro.

### 5.2 `GET /webhooks?customerId=...` — listar webhooks de um cliente

Request: `GET /webhooks?customerId=c3b1a2d0-9e4a-4b3a-8c2a-1f0a9e8d7c6b` (sem corpo; filtro via query string)

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b",
      "customerId": "c3b1a2d0-9e4a-4b3a-8c2a-1f0a9e8d7c6b",
      "url": "https://atlas-comercial.example.com/hooks/orders",
      "subscribedStatuses": ["PAID", "SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2024-11-07T09:12:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

### 5.3 `PATCH /webhooks/:id` — editar webhook

Request:
```json
{ "subscribedStatuses": ["SHIPPED", "DELIVERED", "CANCELLED"] }
```
Response `200 OK`: mesmo formato de 5.1 (sem `secret`), com os campos atualizados.

### 5.4 `DELETE /webhooks/:id` — remover webhook

Request: `DELETE /webhooks/5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b` (sem corpo)

Response `204 No Content` (sem corpo).

### 5.5 `GET /webhooks/:id/deliveries` — histórico de entregas (últimas 100)

Request: `GET /webhooks/5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b/deliveries` (sem corpo)

Response `200 OK`:
```json
{
  "data": [
    {
      "id": "d1e2f3a4-5b6c-7d8e-9f0a-1b2c3d4e5f6a",
      "eventId": "9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d",
      "attemptNumber": 1,
      "httpStatus": 200,
      "success": true,
      "latencyMs": 184,
      "createdAt": "2024-11-07T10:03:12.000Z"
    },
    {
      "id": "e2f3a4b5-6c7d-8e9f-0a1b-2c3d4e5f6a7b",
      "eventId": "9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d",
      "attemptNumber": 1,
      "httpStatus": null,
      "success": false,
      "latencyMs": 10000,
      "errorReason": "timeout",
      "createdAt": "2024-11-07T09:58:01.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 100, "total": 2, "totalPages": 1 }
}
```

### 5.6 `POST /webhooks/:id/secret/rotate` — rotacionar secret

Request: `POST /webhooks/5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b/secret/rotate` (sem corpo)

Response `200 OK`:
```json
{
  "id": "5f2e1a3b-7c8d-4e2f-9a1b-0c3d4e5f6a7b",
  "secret": "whsec_2b4d6f8a0c1e3b5d7f9a1c3e5b7d9f1a",
  "previousSecretValidUntil": "2024-11-08T09:12:00.000Z"
}
```
A secret anterior permanece válida para verificação até `previousSecretValidUntil` (grace period de 24h — ADR-003).

### 5.7 `POST /admin/webhooks/dead-letter/:id/replay` — reprocessar evento falho (requer `ADMIN`)

Request: `POST /admin/webhooks/dead-letter/9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d/replay` (sem corpo)

Response `200 OK`:
```json
{ "eventId": "9a8b7c6d-5e4f-3a2b-1c0d-9e8f7a6b5c4d", "status": "REQUEUED" }
```
Resposta `403 Forbidden` se o chamador não tiver `role: ADMIN` (via `requireRole`, `src/middlewares/auth.middleware.ts`).

### 5.8 Headers da entrega outbound (worker → cliente)

| Header | Semântica |
| --- | --- |
| `X-Event-Id` | UUID do evento, estável entre tentativas e replays — usado pelo cliente para deduplicação (ADR-004) |
| `X-Signature` | HMAC-SHA256 do corpo da requisição, hex-encoded, usando a secret ativa do endpoint (ADR-003) |
| `X-Timestamp` | Timestamp ISO 8601 do envio, para o cliente detectar replay attacks se desejar |
| `X-Webhook-Id` | Id do cadastro de webhook que originou o envio, útil quando o cliente tem múltiplos endpoints cadastrados |
| `Content-Type` | `application/json` |

## 6. Matriz de erros previstos (prefixo `WEBHOOK_`)

| Condição | Código | Status HTTP | Tratamento |
| --- | --- | --- | --- |
| Webhook não encontrado (`GET`/`PATCH`/`DELETE`/rotate por id inexistente) | `WEBHOOK_NOT_FOUND` | 404 | Mensagem padrão, sem detalhes |
| URL cadastrada não é HTTPS | `WEBHOOK_INVALID_URL` | 400 | Rejeitado na validação Zod, antes de chegar ao service (`[09:23] Sofia`) |
| Tentativa de criar webhook sem secret gerada corretamente (falha interna de geração) | `WEBHOOK_SECRET_REQUIRED` | 500 | Logado como erro inesperado; não deve ocorrer em operação normal |
| Payload de evento excede 64KB no momento da inserção na outbox | `WEBHOOK_PAYLOAD_TOO_LARGE` | 422 | Evento rejeitado, não inserido na outbox; logado para investigação (`[09:23]-[09:24] Sofia/Diego`) |
| Replay solicitado para evento inexistente na DLQ | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Mensagem padrão |
| `subscribedStatuses` contém valor fora do enum `OrderStatus` | `WEBHOOK_INVALID_STATUS_FILTER` | 400 | Rejeitado na validação Zod |
| Rotação de secret solicitada enquanto uma rotação anterior ainda está no grace period | `WEBHOOK_SECRET_ROTATION_IN_PROGRESS` | 409 | Cliente deve aguardar o fim do grace period atual antes de rotacionar novamente |

Todas as classes de erro estendem `AppError` (`src/shared/errors/app-error.ts`), seguindo exatamente o padrão de `InsufficientStockError`/`InvalidStatusTransitionError` (`src/shared/errors/http-errors.ts`) — ver seção 8.

## 7. Estratégias de resiliência

- **Timeout**: 10 segundos por chamada HTTP de entrega (`[09:42] Diego`). Excedido o timeout, trata-se como falha e segue para o fluxo de retry.
- **Retries**: backoff exponencial fixo de 5 tentativas, intervalos 1m/5m/30m/2h/12h (ADR-002, seção 4.3).
- **Fallback**: após esgotar as tentativas, o evento vai para `webhook_dead_letter`; não há fallback automático de reentrega além do replay manual via endpoint admin.
- **Isolamento de falha**: a falha de entrega a um endpoint não afeta o processamento de outros eventos na outbox nem a disponibilidade da API principal — o worker roda em processo separado (ADR-005).
- **Invariante**: nenhum evento de `webhook_outbox` existe sem uma mudança de status correspondente já comitada (garantido pela transação única de `changeStatus`, ADR-001); nenhuma mudança de status comitada deixa de gerar evento para os endpoints inscritos no novo status.

## 8. Observabilidade

**Métricas**
- `webhook_delivery_attempts_total` (contador, com labels `webhook_id`, `result=success|failure`)
- `webhook_delivery_latency_ms` (histograma, por tentativa de entrega)
- `webhook_outbox_pending_count` (gauge, tamanho atual da fila pendente — sinaliza acúmulo/atraso do worker)
- `webhook_dead_letter_count` (gauge, eventos atualmente na DLQ)

**Logs** — via a instância `logger` já existente (`src/shared/logger/index.ts`, Pino): cada tentativa de entrega loga `eventId`, `webhookId`, `customerId`, `attemptNumber`, `httpStatus` (ou motivo de falha), `latencyMs`. A secret do webhook nunca é logada; a lista `redactPaths` de `createLogger` deve ser estendida para redigir o campo `secret`/`previousSecret` nos objetos de webhook, pelo mesmo mecanismo já usado para `password`/`token`.

**Tracing** — um span por tentativa de entrega (`webhook.delivery.attempt`), com `eventId` como atributo de correlação entre as múltiplas tentativas de um mesmo evento e entre a entrada na outbox e a entrega final.

**Dashboards/alertas mínimos**: alerta se `webhook_outbox_pending_count` crescer de forma sustentada (indicativo de worker parado ou cliente lento acumulando); alerta se `webhook_dead_letter_count` crescer acima de um teto (indicativo de cliente permanentemente fora do ar).

## 9. Dependências e compatibilidade

| Componente | Versão mínima | Observações |
| --- | --- | --- |
| Node.js | >=20 | Mesmo requisito já declarado em `package.json` (`engines.node`) |
| `@prisma/client` | 5.22.0 | Já é dependência do projeto; novos models (`WebhookEndpoint`, `WebhookOutboxEvent`, `WebhookDelivery`, `WebhookDeadLetter`) adicionados ao `prisma/schema.prisma` existente |
| `uuid` | 11.0.3 | Já é dependência do projeto; reaproveitada para gerar o `id`/`X-Event-Id` dos eventos |
| Node `crypto` (built-in) | — | Usado para HMAC-SHA256 (ADR-003); nenhuma dependência nova necessária |
| `zod` | 3.23.8 | Já é dependência do projeto; usada para validação dos schemas do módulo, no mesmo estilo de `product.schemas.ts` |

**Garantias de compatibilidade**: nenhuma mudança de contrato em endpoints existentes (`/orders`, `/products`, etc.); a extensão de `OrderService.changeStatus` é aditiva (nova chamada dentro da transação existente), sem alterar sua assinatura pública.

## 10. Integração com o sistema existente

- **`src/modules/orders/order.service.ts`** — o método `changeStatus` é estendido para chamar `publishWebhookEvent(tx, order, fromStatus, toStatus)` como último passo antes do commit da transação, recebendo o `TxClient` já aberto (mesmo padrão de `debitStock`/`replenishStock` já usados internamente neste método).
- **`src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`** — as novas classes de erro do módulo de webhooks (ex.: `WebhookNotFoundError`, `WebhookInvalidUrlError`) estendem `AppError` e seguem o padrão de `NotFoundError`/`ConflictError`/`UnprocessableEntityError` já definidos, com códigos prefixados `WEBHOOK_` em vez de introduzir uma hierarquia de erro paralela.
- **`src/middlewares/auth.middleware.ts`** — o endpoint `POST /admin/webhooks/dead-letter/:id/replay` reutiliza `requireRole('ADMIN')` exatamente como já é usado em outras rotas administrativas; nenhuma mudança neste arquivo é necessária.
- **`src/middlewares/error.middleware.ts`** — nenhuma mudança necessária: por estenderem `AppError`, os erros do módulo de webhooks já são capturados e serializados pelo middleware centralizado existente, incluindo o tratamento de `ZodError` para erros de validação dos schemas do módulo.
- **`src/shared/logger/index.ts`** — a instância `logger` (Pino) é reaproveitada diretamente; a lista `redactPaths` em `createLogger` precisa ganhar entradas para os campos de secret do módulo de webhooks (ver seção 8).
- **`src/routes/index.ts`** — `buildApiRouter` ganha uma nova entrada `router.use('/webhooks', buildWebhookRouter(controllers.webhooks))`, seguindo o mesmo padrão de registro dos demais módulos (`auth`, `users`, `customers`, `products`, `orders`).
- **`prisma/schema.prisma`** — recebe os novos models do módulo (`WebhookEndpoint`, `WebhookOutboxEvent`, `WebhookDelivery`, `WebhookDeadLetter`), seguindo as convenções já usadas nos models existentes (`id` UUID com `@default(uuid()) @db.Char(36)`, `@@map` para nome de tabela em snake_case, índices em colunas de filtro frequente como `status` e `createdAt`, à semelhança de `Order`/`OrderStatusHistory`).

## 11. Critérios de aceite técnicos

- Toda entrega (inclusive reentregas) do mesmo evento usa o mesmo `X-Event-Id`.
- O cronograma de retry respeita exatamente os intervalos 1m/5m/30m/2h/12h antes de mover o evento para a DLQ.
- Um evento só é movido para `webhook_dead_letter` após exatamente 5 tentativas falhas.
- `POST /admin/webhooks/dead-letter/:id/replay` retorna `403` para chamadores sem `role: ADMIN`.
- `X-Signature` enviado é um HMAC-SHA256 válido do corpo da requisição, verificável recomputando com a secret ativa do endpoint.
- Uma URL de webhook cadastrada com esquema `http://` é rejeitada na validação, nunca persistida.
- Um evento de payload acima de 64KB é rejeitado na inserção da outbox, não truncado.
- Rotação de secret mantém a secret anterior válida por 24h a partir do momento da rotação, e inválida depois disso.
- Um pedido muda de status e a transação é revertida (ex.: falha em etapa posterior) ⇒ nenhuma linha correspondente existe em `webhook_outbox`.
- Com um único worker em execução, eventos do mesmo `order_id` são entregues na mesma ordem em que as transições de status ocorreram.

## 12. Riscos e mitigação

### Acúmulo de eventos entregues na outbox sem rotina de arquivamento

- **Probabilidade:** alta, ao longo do tempo
- **Impacto:** degradação gradual de performance de leitura da tabela `webhook_outbox`
- **Mitigação:**
  - Índices em `status` e `createdAt` já minimizam o custo de leitura dos pendentes mesmo com a tabela grande
  - Registrar como item de acompanhamento operacional pós-lançamento
- **Plano de contingência:** implementar rotina de arquivamento de eventos `DELIVERED` com mais de 30 dias em fase futura (fora do escopo desta feature, `[09:08] Diego`)

### Worker único como ponto de falha do pipeline de entrega

- **Probabilidade:** baixa a média (depende da infraestrutura de execução do processo)
- **Impacto:** eventos pendentes se acumulam na outbox sem serem processados até o worker voltar; nenhum dado é perdido, mas há atraso
- **Mitigação:**
  - Monitorar `webhook_outbox_pending_count` com alerta (seção 8)
  - Garantir que o processo do worker seja supervisionado/reiniciado automaticamente pela infraestrutura de execução (fora do escopo documental desta feature)
- **Plano de contingência:** reinício manual do processo; nenhum reprocessamento adicional é necessário além de retomar o polling, já que os eventos continuam `PENDING` na outbox

