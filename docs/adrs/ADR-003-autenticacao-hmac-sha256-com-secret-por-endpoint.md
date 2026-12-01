# ADR-003: Autenticação de entrega via HMAC-SHA256 com secret por endpoint

## Status

Accepted — 2024 (reunião técnica de definição da feature, ver `TRANSCRICAO.md`)

## Contexto

Os webhooks enviam dados de pedidos (potencialmente sensíveis para o negócio do cliente) para endpoints HTTP fora da infraestrutura da empresa. O cliente que recebe precisa de uma forma de verificar que a requisição realmente se originou no sistema e que o payload não foi adulterado em trânsito (`[09:19] Sofia`).

Há também o risco operacional de vazamento de credenciais: já houve um incidente em que um cliente vazou uma secret em log de aplicação (`[09:22] Diego`), reforçando a necessidade de limitar o raio de impacto de qualquer secret individual.

## Decisão

Assinar o corpo de cada requisição de webhook com **HMAC-SHA256**, usando uma secret compartilhada entre a plataforma e o cliente, enviada no header `X-Signature` (`[09:20] Sofia`).

Cada **endpoint de webhook cadastrado tem sua própria secret**, não uma secret global da plataforma — a tabela de configuração de webhook armazena `url`, `secret`, `customer_id` e estado ativo (`[09:21] Sofia/Bruno`). Isso limita o impacto de um vazamento a um único endpoint/cliente, em vez de comprometer toda a base de clientes.

A secret é **rotacionável** via API pelo próprio cliente. Durante a rotação, a secret antiga permanece válida em paralelo por um **grace period de 24 horas**, dando tempo para o cliente migrar seus sistemas antes de a secret antiga ser invalidada (`[09:21] Sofia`).

Complementarmente (requisitos não funcionais de segurança, não decisões arquiteturais isoladas): TLS obrigatório na URL cadastrada — HTTP é rejeitado na validação do schema Zod (`[09:23] Sofia`) — e limite de 64KB no tamanho do payload de evento, com erro explícito caso excedido, em vez de truncamento silencioso (`[09:23]-[09:24] Sofia/Diego`).

## Alternativas Consideradas

**Secret única/global por plataforma, compartilhada entre todos os clientes** — rejeitada implicitamente ao se decidir por secret por endpoint: um único vazamento comprometeria a verificação de assinatura de todos os clientes simultaneamente (`[09:21] Sofia`: "Senão se vaza uma, vaza tudo").

**Rotação sem grace period (invalidação imediata da secret antiga)** — descartada em favor de uma janela de 24 horas, justamente por conta do histórico de vazamento em log de cliente, que exige tempo real de migração sem causar interrupção abrupta de entregas (`[09:21]-[09:22] Sofia/Diego`).

## Consequências

**Positivas**
- Compromisso de uma secret afeta apenas um cliente/endpoint, não a base inteira.
- Rotação com grace period permite recuperação de incidente (secret vazada) sem downtime de integração para o cliente afetado.
- HMAC-SHA256 é padrão de mercado amplamente suportado por bibliotecas client-side, reduzindo fricção de integração.

**Negativas / trade-offs**
- Mais estado para gerenciar por endpoint (secret atual + possível secret anterior ainda válida durante a janela de 24h), em vez de uma verificação simples e única.
- A validação de TLS obrigatório e o teto de payload, por serem validação de schema e não decisão arquitetural isolada, não geram ADR própria — ficam documentados como requisito não funcional no FDD/PRD; risco de essa distinção (decisão vs. validação) não ficar óbvia para quem só lê os ADRs.

## Referências

- `src/modules/*/\*.schemas.ts` (padrão de validação Zod do projeto, ex. `src/modules/products/product.schemas.ts`)
- ADR-004 (garantia at-least-once e `X-Event-Id`)
- `docs/RFC.md`
