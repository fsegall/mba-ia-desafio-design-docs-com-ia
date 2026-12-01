# ADR-001: Padrão Outbox no MySQL para emissão de eventos de webhook

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

O sistema precisa notificar clientes externos (Atlas Comercial, MaxDistribuição, Nova Cargo) sempre que o status de um pedido muda, com latência aceitável abaixo de 10 segundos (`[09:02] Marcos`). A mudança de status já ocorre dentro de uma transação SQL não trivial no método `changeStatus` de `src/modules/orders/order.service.ts`: atualização de `orders`, inserção em `order_status_history` e débito/reposição de `stockQuantity` em `products` (ver `src/modules/orders/order.status.ts`, funções `shouldDebitStock`/`shouldReplenishStock`).

Disparar a chamada HTTP de webhook de forma síncrona dentro dessa transação foi descartado: um cliente externo lento bloquearia a mudança de status de outros pedidos, e não há uma ação de rollback sensata se a chamada HTTP falhar (`[09:04] Bruno`: "se o cliente tiver fora do ar, o que a gente faz, dá rollback na mudança de status? Não dá").

Era necessário, portanto, um mecanismo que garantisse consistência entre "status mudou" e "evento foi registrado para envio", sem acoplar a transação de negócio à disponibilidade de um sistema externo.

## Decisão

Adotar o **padrão Outbox** sobre o MySQL já existente: ao mudar o status do pedido, inserir, na mesma transação SQL de `changeStatus`, uma linha em uma nova tabela `webhook_outbox` representando o evento a ser entregue. Um worker separado lê essa tabela e realiza as chamadas HTTP de forma assíncrona.

A tabela usa índice em `status` (pendente/processando/falhou/entregue) e em `created_at` para leitura eficiente dos pendentes em batch (`[09:07]-[09:08] Diego`). O payload do evento é renderizado (snapshot) no momento da inserção, não no momento do envio, para refletir o estado do pedido exatamente quando a mudança ocorreu (`[09:51]-[09:52] Larissa/Diego/Bruno`).

Integração no código: `OrderService.changeStatus` (`src/modules/orders/order.service.ts`) precisará invocar uma função `publishWebhookEvent(tx, order, fromStatus, toStatus)` que recebe o `TxClient` da transação em andamento (`[09:41] Bruno/Diego`), em vez de injetar um repository completo do módulo de webhooks.

## Alternativas Consideradas

**Redis Streams (ou fila dedicada equivalente)** — rejeitada. Garantiria entrega assíncrona, mas exigiria subir e operar uma nova peça de infraestrutura (cluster Redis) para um time pequeno, sem necessidade real dado que o MySQL já existente resolve o problema sem custo operacional adicional (`[09:06]-[09:07] Larissa/Diego`: "a gente é um time pequeno. Subir Redis Cluster pra isso é overengineering").

## Consequências

**Positivas**
- Consistência garantida por transação SQL única: se `changeStatus` commita, o evento foi registrado; se há rollback, o evento nunca existiu. Não há janela de inconsistência.
- Nenhuma infraestrutura nova a operar; reaproveita o MySQL e o Prisma client já existentes no projeto.
- Payload em snapshot evita que o evento reflita um estado do pedido diferente do momento da transição.

**Negativas / trade-offs**
- O MySQL acumula uma tabela de eventos que precisa de rotina de arquivamento (entregues após ~30 dias, fora do escopo desta feature — `[09:08] Diego`), ou a tabela cresce indefinidamente.
- Acopla o throughput de entrega de webhooks à capacidade de polling de um worker único (ver ADR-005); não é um barramento de eventos genérico, é deliberadamente específico a este caso de uso.

## Referências

- `src/modules/orders/order.service.ts` (`OrderService.changeStatus`)
- `src/modules/orders/order.status.ts` (`shouldDebitStock`, `shouldReplenishStock`)
- ADR-005 (worker separado em polling)
- ADR-004 (garantia at-least-once)
- `docs/RFC.md`
