# ADR-004: Garantia de entrega at-least-once com deduplicação via X-Event-Id

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

Com retry e reprocessamento manual de DLQ (ver ADR-002), existe a possibilidade real de um cliente receber o mesmo evento de webhook mais de uma vez — por exemplo, se a entrega foi bem-sucedida mas a confirmação de sucesso falhou antes de ser registrada, ou após um replay manual. O sistema precisa definir qual garantia de entrega oferece e como o cliente lida com duplicatas (`[09:24]-[09:26]` da transcrição).

## Decisão

Garantir **at-least-once delivery**: o cliente pode receber o mesmo evento mais de uma vez, e a responsabilidade de deduplicar fica do lado do cliente, usando um identificador único por evento.

Cada evento, ao entrar na `webhook_outbox` (ver ADR-001), recebe um **UUID** gerado no momento da inserção (`[09:51] Larissa`: "UUID, segue o padrão do resto do projeto. Tudo é uuid" — o projeto já usa `uuid()` como padrão de chave primária em todos os modelos Prisma, ver `prisma/schema.prisma`). Esse UUID é enviado no header **`X-Event-Id`** em toda tentativa de entrega daquele evento, incluindo reentregas (`[09:25] Diego`).

O cliente usa o `X-Event-Id` para detectar que já processou aquele evento e ignorar duplicatas. Essa responsabilidade é documentada explicitamente no portal de desenvolvedor para os clientes (`[09:26] Marcos`).

## Alternativas Consideradas

**Garantia exactly-once** — rejeitada. Exigiria coordenação transacional entre os dois lados (plataforma e cliente), o que é significativamente mais complexo de implementar e operar do que o problema justifica (`[09:25] Diego`: "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo"). A decisão foi explicitamente alinhada ao padrão adotado por provedores de referência do mercado, como Stripe e GitHub, que também usam at-least-once com identificador de evento para dedup client-side (`[09:25] Diego`).

## Consequências

**Positivas**
- Simplicidade de implementação do lado da plataforma: nenhuma coordenação distribuída, nenhum protocolo de confirmação em duas fases.
- Alinhado a um padrão de mercado já conhecido por integradores experientes (Stripe, GitHub), reduzindo a curva de aprendizado de quem consome a API.

**Negativas / trade-offs**
- Transfere trabalho de implementação para o lado do cliente, que precisa manter estado de eventos já processados para deduplicar (`[09:25] Sofia`: "Isso joga responsabilidade pro cliente"). Clientes que não implementarem a dedup corretamente podem processar efeitos duplicados (ex.: notificações duplicadas em seus próprios sistemas).
- Exige documentação clara e destacada no portal de desenvolvedor, sem a qual a responsabilidade do cliente não é óbvia.

## Referências

- ADR-001 (padrão outbox, onde o `X-Event-Id` é gerado)
- ADR-002 (retry e DLQ, cenários que produzem reentrega)
- `docs/RFC.md`
