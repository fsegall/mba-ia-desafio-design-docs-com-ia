# ADR-006: Reuso máximo dos padrões de código já existentes no projeto

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

O módulo de webhooks é uma feature nova sendo adicionada a uma base de código já estabelecida, com convenções próprias de estrutura de módulo, tratamento de erro, validação e logging. A equipe precisava decidir se o novo módulo introduz padrões próprios ou segue estritamente o que já existe (`[09:27]-[09:30]` da transcrição).

A base de código já define: estrutura de módulo por domínio em `src/modules/<dominio>/` com `controller`, `service`, `repository`, `routes` e `schemas` (ver, por exemplo, `src/modules/products/`); uma hierarquia de erros de aplicação baseada em `AppError` (`src/shared/errors/app-error.ts`) com subclasses como `InsufficientStockError` e `InvalidStatusTransitionError` (`src/shared/errors/http-errors.ts`), cada uma com um código de erro estável (ex.: `INSUFFICIENT_STOCK`, `INVALID_STATUS_TRANSITION`); um middleware de erro centralizado (`src/middlewares/error.middleware.ts`) que já trata `AppError`, `ZodError` e erros conhecidos do Prisma; validação de entrada via Zod (ver `src/modules/products/product.schemas.ts`); autenticação e controle de papel via `authenticate`/`requireRole` (`src/middlewares/auth.middleware.ts`); e logging estruturado via Pino (`src/shared/logger/index.ts`), já configurado com redação de campos sensíveis (`redactPaths`).

## Decisão

O módulo de webhooks (`src/modules/webhooks/`) segue **estritamente** os padrões já estabelecidos, sem introduzir mecanismos paralelos:

- Estrutura de módulo idêntica aos demais domínios: controller, service, repository, routes, schemas (`[09:27] Bruno`).
- O worker (ver ADR-005) tem sua lógica de processamento dentro do módulo (ex. `webhook.worker.ts` ou `webhook.processor.ts`), com apenas o entry point (`src/worker.ts`) fora da estrutura de módulo (`[09:28] Bruno`).
- Erros do módulo estendem `AppError`, com código prefixado por **`WEBHOOK_`** (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`), seguindo exatamente o padrão de `INSUFFICIENT_STOCK`/`INVALID_STATUS_TRANSITION` já existente (`[09:28]-[09:29] Bruno/Larissa`).
- Nenhuma mudança no middleware de erro centralizado é necessária: por estender `AppError`, os erros do módulo de webhooks já são tratados automaticamente por `errorMiddleware` (`src/middlewares/error.middleware.ts`) (`[09:29] Bruno`).
- Logging via a instância `logger` (Pino) já existente, sem novo mecanismo de log (`[09:29] Bruno`).
- Validação de payloads via schemas Zod, no mesmo estilo de `product.schemas.ts`/`order.schemas.ts`.
- Controle de acesso via `requireRole` já existente (`src/middlewares/auth.middleware.ts`) para o endpoint administrativo de replay de DLQ, que exige role `ADMIN` (ver ADR-002).
- O worker usa sua própria instância de `PrismaClient`, conectando à mesma `DATABASE_URL`, pois `PrismaClient` é recomendado por processo, não compartilhado entre processos Node distintos (`[09:29]-[09:30] Diego/Bruno`).

## Alternativas Consideradas

**Introduzir um mecanismo de erro ou logging específico para o módulo de webhooks** (por exemplo, por ser um módulo que interage com sistemas externos) — rejeitada implicitamente. A equipe optou explicitamente por reuso máximo em vez de tratamento especial, por não haver nenhuma característica do domínio de webhooks que justifique desviar da convenção (`[09:30] Larissa`: "reuso máximo do que já existe").

## Consequências

**Positivas**
- Nenhuma curva de aprendizado adicional para quem já conhece a base de código; o módulo de webhooks é previsível para qualquer desenvolvedor do time.
- O middleware de erro, a validação e a autenticação já testados e em produção são reaproveitados sem necessidade de nova cobertura de teste para esses mecanismos transversais.
- Consistência de observabilidade: logs do módulo de webhooks aparecem no mesmo formato e pipeline dos demais módulos.

**Negativas / trade-offs**
- Qualquer limitação ou decisão questionável nos padrões existentes (por exemplo, a granularidade atual do `requireRole`, que só diferencia `ADMIN`/`OPERATOR`) é herdada pelo módulo de webhooks sem oportunidade de revisão nesta feature.
- Reduz liberdade de design do módulo novo em favor de uniformidade — uma necessidade futura genuinamente distinta do domínio de webhooks exigiria uma decisão explícita de desvio, não coberta por esta ADR.

## Referências

- `src/modules/products/` (estrutura de módulo de referência)
- `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts`
- `src/middlewares/auth.middleware.ts`
- `src/shared/logger/index.ts`
- `docs/RFC.md`
