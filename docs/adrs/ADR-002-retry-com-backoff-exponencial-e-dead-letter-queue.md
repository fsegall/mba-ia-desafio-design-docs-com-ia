# ADR-002: Retry com backoff exponencial e Dead Letter Queue

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

Clientes externos recebendo webhooks podem estar temporariamente indisponíveis (manutenção planejada, instabilidade, deploys). O sistema precisa de uma política de reentrega que tolere indisponibilidade real sem reter eventos indefinidamente, e um destino final para eventos que esgotaram as tentativas (`[09:14]-[09:18]` da transcrição).

Dados concretos trazidos na reunião: já houve cliente com indisponibilidade de duas horas durante manutenção planejada (`[09:16] Diego`), o que descartou uma política agressiva de poucas tentativas.

## Decisão

Retry com **backoff exponencial de 5 tentativas**, com intervalos de **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** entre tentativas (total de aproximadamente 15 horas entre a primeira falha e a última tentativa) (`[09:15]-[09:17] Diego/Larissa`).

Após a 5ª tentativa falhar, o evento é movido para uma tabela separada, `webhook_dead_letter`, contendo payload, motivo da falha e timestamp (`[09:18] Diego`). Essa tabela existe deliberadamente separada da `webhook_outbox` (ver ADR-001) para manter a leitura da fila principal limpa e servir como evidência para debug e reprocessamento.

Reprocessamento é **manual**, via endpoint administrativo `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente (`[09:18] Diego`). Esse endpoint exige role `ADMIN` (reaproveitando `requireRole` de `src/middlewares/auth.middleware.ts`) e deve registrar em log quem executou o replay, para auditoria (`[09:35]-[09:36] Sofia/Larissa`).

## Alternativas Consideradas

**3 tentativas em vez de 5** — rejeitada. Cobriria uma janela muito curta (cerca de 30 minutos) e falharia permanentemente contra o cenário real já observado de indisponibilidade de cliente por até 2 horas em manutenção planejada (`[09:16] Diego`: "3 é pouco. [...] já tinha cliente nosso com indisponibilidade de duas horas").

**Retry indefinido com backoff, sem teto de tentativas** — mencionada e descartada implicitamente: deixaria eventos pendurados indefinidamente para clientes que nunca mais respondem, sem destino final claro (`[09:15] Diego`).

**Marcar falha permanente diretamente na tabela `webhook_outbox` (campo de status "failed"), sem tabela separada** — rejeitada em favor de uma tabela dedicada, por manter a fila operacional limpa e por servir melhor como evidência de auditoria/debug (`[09:18] Diego/Bruno`).

## Consequências

**Positivas**
- Tolera janelas realistas de indisponibilidade de cliente observadas em produção (horas, não minutos) sem exigir intervenção humana.
- DLQ isolada facilita observabilidade da fila principal e dá um caminho de recuperação auditável.

**Negativas / trade-offs**
- Um evento pode levar até ~15 horas para ser definitivamente marcado como falho, o que é aceitável para este domínio (`[09:17] Marcos`: "se um cliente meu cair por 15 horas, ele já tá com problema sério dele") mas não serviria um caso de uso com exigência de notificação quase imediata de falha.
- Reprocessamento manual via endpoint admin introduz dependência de operação humana para recuperar eventos presos na DLQ; não há retry automático além da 5ª tentativa.

## Referências

- ADR-001 (padrão outbox)
- `src/middlewares/auth.middleware.ts` (`requireRole`)
- `docs/RFC.md`
