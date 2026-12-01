### PRD: Order Management System — Sistema de Webhooks de Notificação de Pedidos

Versão: 1.0
Data: reunião de definição realizada numa quinta-feira, 09:00 (data exata não especificada em `TRANSCRICAO.md`)
Responsável: Marcos (Product Manager)

---

### Resumo e contexto da feature

O Order Management System atual não tem nenhum mecanismo de notificação externa, eventos ou webhooks: clientes que precisam saber quando o status de um pedido muda hoje fazem polling periódico em `GET /orders`. Esta feature introduz um sistema de **webhooks outbound**: a plataforma passa a notificar ativamente, via chamada HTTP assinada, os sistemas de clientes B2B sempre que o status de um pedido deles muda. A entrega é assíncrona e desacoplada da transação de negócio, com retry, autenticação por assinatura e garantias de entrega documentadas. O detalhamento técnico completo está em [`docs/RFC.md`](RFC.md), [`docs/FDD.md`](FDD.md) e [`docs/adrs/`](adrs/).

---

### Problema e motivação

Três clientes B2B — Atlas Comercial, MaxDistribuição e Nova Cargo — solicitaram formalmente notificação em tempo real de mudanças de status de pedido. Hoje eles mantêm polling periódico contra `GET /orders`, o que é lento e caro de operar do lado deles. Para esses clientes, "tempo real" significa latência percebida abaixo de 10 segundos — não há exigência de streaming instantâneo. A Atlas Comercial sinalizou risco concreto de migrar para um concorrente caso a feature não seja entregue até o fim do trimestre.

---

### Público-alvo e cenários de uso

**Público-alvo**
- Clientes B2B integradores que consomem a API da plataforma em nome de seus próprios sistemas (inicialmente Atlas Comercial, MaxDistribuição, Nova Cargo).
- Usuários operadores internos que cadastram e mantêm a configuração de webhook em nome de um cliente.
- Administradores internos (`role ADMIN`) responsáveis por operação e recuperação de falhas de entrega.

**Cenários de uso chave**
- Um cliente cadastra um webhook informando a URL de destino e os status de pedido que quer acompanhar, e deixa de fazer polling manual.
- Um pedido do cliente muda de status; o cliente recebe uma notificação assinada em poucos segundos, sem precisar consultar a API.
- Um endpoint de cliente fica temporariamente fora do ar; a entrega é reagendada automaticamente e só é escalada para intervenção manual depois de esgotadas as tentativas automáticas.
- Um administrador identifica um evento que falhou definitivamente e o reprocessa manualmente após o cliente confirmar que seu endpoint está de volta ao ar.

---

### Objetivos e métricas de sucesso

| Objetivo | Métrica | Meta |
| --- | --- | --- |
| Eliminar a dependência de polling manual dos clientes B2B integrados | Latência entre a transição de status do pedido e a primeira tentativa de entrega do webhook | p95 ≤ 10 segundos |
| Reter o cliente Atlas Comercial, que condicionou a continuidade da parceria à entrega da feature | Entrega da feature em produção | Até o fim do trimestre corrente |
| Reduzir carga de chamadas repetidas desnecessárias à API pelos clientes integrados | Eliminação do polling periódico a `GET /orders` pelos clientes que migrarem para webhook | 100% dos clientes com webhook cadastrado parando de fazer polling periódico |

---

### Escopo

**Incluso**
- Cadastro, edição, remoção e listagem de webhooks por cliente, com filtro por status de pedido assinado.
- Entrega assíncrona de eventos de mudança de status, com autenticação por assinatura e retry automático.
- Histórico de entregas (últimas 100) consultável por cliente.
- Rotação de secret de autenticação, com período de transição.
- Endpoint administrativo de reprocessamento manual de entregas falhas definitivamente.

**Fora de escopo**
- Alerta automático (e-mail) ao cliente quando seu webhook está falhando repetidamente — adiado explicitamente para uma fase futura, após medir o impacto desta primeira entrega.
- Dashboard visual para o cliente acompanhar seus webhooks — é projeto separado, de responsabilidade do time de frontend, não desta feature.
- Rate limiting de envio por cliente — decidido não implementar nesta fase; a equipe vai observar o comportamento em produção antes de decidir se é necessário.
- Qualquer garantia de ordenação global de eventos entre múltiplos workers — a feature é entregue com um único worker; escalar para múltiplos workers com ordenação garantida é problema explicitamente adiado para quando (e se) a demanda exigir.

---

### Requisitos funcionais

#### FR-001 Cadastro de webhook
Cliente cadastra um novo webhook informando URL de destino, `customerId` e lista de status de pedido que deseja acompanhar.

**Fluxo principal**
- Cliente autenticado envia URL, `customerId` e lista de status
- Plataforma gera a secret de autenticação automaticamente e a retorna uma única vez na resposta de criação
- Webhook é salvo como ativo

**Fluxos alternativos e exceções**
- URL informada não é HTTPS

**Erros previstos**
- `WEBHOOK_INVALID_URL`

**Prioridade:** alta

---

#### FR-002 Edição de webhook
Cliente atualiza a URL e/ou a lista de status assinados de um webhook já cadastrado.

**Fluxo principal**
- Cliente envia os campos a atualizar
- Plataforma valida e aplica a atualização

**Fluxos alternativos e exceções**
- Webhook informado não existe

**Erros previstos**
- `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_INVALID_STATUS_FILTER`

**Prioridade:** media

---

#### FR-003 Remoção de webhook
Cliente remove um webhook cadastrado, interrompendo imediatamente qualquer entrega futura para ele.

**Fluxo principal**
- Cliente solicita remoção por id
- Plataforma remove o cadastro

**Fluxos alternativos e exceções**
- Webhook informado não existe

**Erros previstos**
- `WEBHOOK_NOT_FOUND`

**Prioridade:** media

---

#### FR-004 Listagem de webhooks de um cliente
Cliente consulta todos os webhooks cadastrados em seu nome.

**Fluxo principal**
- Cliente solicita listagem pelo `customerId`
- Plataforma retorna os webhooks cadastrados, sem expor a secret em texto puro

**Fluxos alternativos e exceções**
- Nenhum webhook cadastrado para o cliente (retorna lista vazia, não é erro)

**Erros previstos**
- Nenhum específico

**Prioridade:** media

---

#### FR-005 Filtro de eventos por status assinado
A plataforma só gera um evento de notificação para um webhook se o novo status do pedido estiver entre os status que aquele webhook assinou.

**Fluxo principal**
- Pedido muda de status
- Plataforma verifica, para cada webhook ativo do cliente, se o novo status está na lista assinada
- Evento só é criado para os webhooks cujo filtro corresponde

**Fluxos alternativos e exceções**
- Nenhum webhook do cliente assina o status em questão (nenhum evento é criado, não é erro)

**Erros previstos**
- Nenhum específico (o filtro acontece silenciosamente na inserção)

**Prioridade:** alta

---

#### FR-006 Histórico de entregas
Cliente consulta as últimas 100 tentativas de entrega de um webhook específico, com resultado (sucesso/falha), payload, resposta recebida e tempo de resposta.

**Fluxo principal**
- Cliente solicita histórico por id do webhook
- Plataforma retorna as últimas 100 tentativas, mais recentes primeiro

**Fluxos alternativos e exceções**
- Webhook sem nenhuma entrega ainda (retorna lista vazia)

**Erros previstos**
- `WEBHOOK_NOT_FOUND`

**Prioridade:** media

---

#### FR-007 Rotação de secret com grace period
Cliente solicita uma nova secret de autenticação para um webhook, sem interromper entregas em andamento assinadas com a secret anterior.

**Fluxo principal**
- Cliente solicita rotação
- Plataforma gera nova secret e a retorna uma única vez
- Secret anterior permanece válida por 24 horas em paralelo

**Fluxos alternativos e exceções**
- Nova rotação solicitada antes do grace period da rotação anterior terminar

**Erros previstos**
- `WEBHOOK_NOT_FOUND`, `WEBHOOK_SECRET_ROTATION_IN_PROGRESS`

**Prioridade:** alta

---

#### FR-008 Replay manual de entrega falha (Dead Letter Queue)
Administrador reprocessa manualmente um evento que esgotou todas as tentativas automáticas de entrega.

**Fluxo principal**
- Administrador (`role ADMIN`) solicita replay de um evento específico da fila de falhas definitivas
- Plataforma recoloca o evento como pendente para nova tentativa de entrega
- Ação é registrada em log para auditoria

**Fluxos alternativos e exceções**
- Chamador não tem papel de administrador
- Evento informado não está na fila de falhas definitivas

**Erros previstos**
- `FORBIDDEN` (via `requireRole`), `WEBHOOK_DEAD_LETTER_NOT_FOUND`

**Prioridade:** alta

---

#### FR-009 Autenticação e correlação da entrega
Toda entrega de webhook inclui assinatura criptográfica do payload e identificadores que permitem ao cliente verificar autenticidade e deduplicar entregas repetidas.

**Fluxo principal**
- Plataforma assina o corpo da requisição com a secret ativa do endpoint (HMAC-SHA256)
- Plataforma envia identificador único do evento, identificador do webhook e timestamp do envio junto com a assinatura

**Fluxos alternativos e exceções**
- Mesmo evento entregue mais de uma vez (reentrega) — identificador do evento permanece o mesmo em todas as tentativas

**Erros previstos**
- Nenhum específico (é um requisito de toda entrega, não uma operação que pode falhar isoladamente)

**Prioridade:** alta

---

### Requisitos não funcionais

Performance
- Latência entre transição de status e primeira tentativa de entrega: p95 abaixo de 10 segundos
- Timeout de 10 segundos por chamada HTTP de entrega a um cliente

Disponibilidade
- Falha ou indisponibilidade de um endpoint de cliente não pode afetar a disponibilidade da API principal nem o processamento de pedidos de outros clientes

Segurança e autorização
- Toda entrega assinada com HMAC-SHA256, secret exclusiva por endpoint, nunca compartilhada entre clientes
- URLs de webhook aceitas apenas em HTTPS
- Endpoint de replay de falhas restrito a usuários com papel `ADMIN`, com registro de auditoria de quem executou a ação

Observabilidade
- Logs estruturados de cada tentativa de entrega (sucesso/falha, latência), sem nunca expor a secret em texto puro
- Métricas de volume pendente na fila de entrega e de eventos em falha definitiva, para detectar acúmulo ou cliente permanentemente indisponível

Confiabilidade e integridade de dados
- Garantia de que toda mudança de status comitada gera o evento correspondente para os webhooks inscritos, e que nenhum evento existe sem uma mudança de status efetivamente comitada (atomicidade transacional)
- Garantia de entrega at-least-once, com responsabilidade de deduplicação do lado do cliente via identificador único do evento

Compatibilidade e portabilidade
- Nenhuma mudança de contrato nos endpoints já existentes da API (`/orders`, `/products`, etc.)

Limites operacionais
- Payload de evento limitado a 64KB; eventos que excedem o limite são rejeitados, não truncados

---

### Decisões e trade-offs principais

#### Decisão: padrão Outbox sobre o MySQL existente, em vez de uma fila dedicada (ex.: Redis Streams)
- **Justificativa:** garante atomicidade entre mudança de status e registro do evento sem exigir infraestrutura nova
- **Trade-off:** acumula uma tabela de eventos que vai precisar de rotina de arquivamento no futuro

#### Decisão: entrega assíncrona via worker separado em polling, nunca síncrona na transação de mudança de status
- **Justificativa:** evita que um cliente externo lento ou indisponível trave a mudança de status de pedidos para outros clientes
- **Trade-off:** latência mínima inerente ao ciclo de polling (alguns segundos), mesmo sem fila acumulada

#### Decisão: garantia de entrega at-least-once, não exactly-once
- **Justificativa:** evita a complexidade de coordenação transacional entre plataforma e cliente; é o padrão adotado por provedores de referência do mercado
- **Trade-off:** exige que cada cliente implemente deduplicação do lado dele; clientes que não implementarem corretamente podem processar efeitos duplicados

Detalhamento completo das decisões arquiteturais está registrado nas ADRs ([`docs/adrs/`](adrs/)) e na proposta técnica consolidada em [`docs/RFC.md`](RFC.md).

---

### Dependências

#### Organizacional: revisão de segurança dedicada antes do deploy
A engenheira de segurança (Sofia) precisa de pelo menos dois dias úteis reservados para revisar especificamente a implementação de HMAC e geração/rotação de secret antes de qualquer deploy em produção.

#### Organizacional: comunicação de prazo aos clientes
O Product Manager (Marcos) é responsável por confirmar e comunicar o prazo estimado (três sprints) diretamente à Atlas Comercial e aos demais clientes solicitantes, e por documentar o uso da API no portal de desenvolvedor, incluindo a responsabilidade do cliente de deduplicar entregas via identificador de evento.

---

### Riscos e mitigação

#### Perda do cliente Atlas Comercial por atraso na entrega
- **Probabilidade:** media
- **Impacto:** perda de receita e de referência comercial de um cliente B2B que já ameaçou migrar para concorrente
- **Mitigação:**
  - Estimativa de três sprints já definida e comunicada, incluindo a janela de revisão de segurança
  - Comunicação proativa de prazo ao cliente pelo Product Manager
- **Plano de contingência:** se o prazo não puder ser cumprido, priorizar entrega de um subconjunto funcional mínimo (cadastro + entrega básica, sem rotação de secret ou replay administrativo) para o cliente mais crítico primeiro

#### Vazamento de secret do lado do cliente comprometendo a autenticidade das notificações
- **Probabilidade:** media (já ocorreu um incidente similar no passado, segundo relato da equipe)
- **Impacto:** um cliente mal-intencionado ou atacante de posse da secret vazada poderia forjar notificações convincentes para o endpoint daquele cliente
- **Mitigação:**
  - Secret exclusiva por endpoint, nunca compartilhada entre clientes, limitando o raio de impacto de um vazamento a um único cliente
  - Suporte à rotação de secret pela própria API do cliente, com grace period de 24 horas para migração sem interrupção
- **Plano de contingência:** cliente que suspeitar de vazamento pode rotacionar a secret imediatamente pela API, sem depender de intervenção da equipe interna

#### Acúmulo de eventos na fila de entrega sem rotina de arquivamento
- **Probabilidade:** alta ao longo do tempo
- **Impacto:** degradação gradual de performance de leitura da fila de eventos pendentes
- **Mitigação:**
  - Índices já previstos na tabela de eventos minimizam o custo de leitura mesmo com volume crescente
  - Acompanhamento operacional do tamanho da fila após o lançamento
- **Plano de contingência:** implementar rotina de arquivamento de eventos já entregues em fase futura, fora do escopo desta entrega

---

### Critérios de aceitação

Checklist objetivo que define se a feature está pronta.

- Um cliente consegue cadastrar, editar, listar e remover webhooks via API autenticada
- Uma mudança de status de pedido gera evento apenas para os webhooks do cliente que assinam aquele status
- Uma mudança de status cujo evento falhar ao ser registrado provoca rollback de toda a transação, inclusive da própria mudança de status
- Toda entrega inclui assinatura HMAC-SHA256 verificável e identificador único de evento estável entre tentativas
- Um endpoint de cliente indisponível é tentado novamente conforme o cronograma de backoff definido, e só é movido para a fila de falhas definitivas após esgotar as tentativas
- Um administrador consegue reprocessar manualmente um evento da fila de falhas definitivas, e essa ação fica registrada para auditoria
- Um cliente consegue rotacionar sua secret sem que entregas em andamento com a secret anterior sejam rejeitadas durante o grace period
- Um cliente consegue consultar o histórico das últimas 100 entregas de um webhook específico

---

### Estratégia de testes e validação

Tipos de teste obrigatórios
- Testes unitários para a lógica de filtro de evento por status assinado, cálculo de assinatura HMAC e cronograma de backoff de retry
- Testes de integração para a atomicidade entre a transação de mudança de status e a inserção do evento na fila (incluindo o caso de rollback), e para o fluxo completo de replay de um evento da fila de falhas
- Testes end-to-end para o ciclo completo: cadastro de webhook, mudança de status de um pedido, entrega simulada ao endpoint de destino
- Testes de segurança dedicados: verificação de assinatura, rejeição de URL não-HTTPS, comportamento de rotação de secret durante e após o grace period

Estratégia de validação
- TDD para a lógica crítica de atomicidade da outbox e do cronograma de retry, dado o custo alto de um bug nessas áreas
- Revisão de segurança manual dedicada (Sofia) especificamente sobre HMAC e geração/rotação de secret, antes do deploy em produção
- QA manual guiado por roteiro para os fluxos de cadastro, edição e consulta de histórico de entregas
