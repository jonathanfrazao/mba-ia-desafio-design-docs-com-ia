# FDD: Sistema de Webhooks de Notificação de Pedidos

Especificação de implementação. O porquê de cada escolha está nos [ADRs](adrs/README.md) e a visão geral no [RFC](RFC.md).

**Como ler.** As decisões da reunião orientam esta especificação. Os detalhes do schema, exemplos de código, convenções HTTP, logs e procedimentos operacionais são propostas de implementação, salvo quando vinculados explicitamente a uma decisão. O [tracker](TRACKER.md) indica a origem e distingue hipóteses e interpretações. `src/worker.ts` e os arquivos de `src/modules/webhooks/` são **arquivos a criar**.

## 1. Contexto e motivação técnica

`OrderService.changeStatus` (`src/modules/orders/order.service.ts`) já executa em uma transação Prisma: valida a transição, ajusta estoque, atualiza `orders` e insere em `order_status_history`. Falta avisar sistemas externos sem alongar essa transação com rede e sem perder eventos.

A solução separa **captura** (dentro da transação, na API) de **entrega** (fora dela, em um worker).

## 2. Objetivos técnicos

| ID | Objetivo |
| --- | --- |
| OT-1 | Nenhuma mudança de status confirmada sem o evento correspondente, quando há webhook interessado |
| OT-2 | Primeiro envio iniciado em menos de 10 segundos após a mudança de status |
| OT-3 | Nenhuma chamada HTTP externa dentro da transação de pedidos |
| OT-4 | Toda falha de entrega de um evento cujo webhook permaneça cadastrado termina em entrega posterior ou em registro na DLQ |
| OT-5 | Corpo verificável pelo cliente via HMAC-SHA256 |
| OT-6 | Reutilizar AppError, Pino, Zod e os padrões do projeto. Evitar novas dependências em `package.json` é uma proposta de implementação |

## 3. Escopo e exclusões

**Incluído:** captura em `changeStatus`, worker de entrega, retry, DLQ com replay, API de configuração, rotação de secret e histórico de entregas.

**Excluído:**

- Webhooks de entrada, aviso por e-mail e painel visual.
- Rate limiting de saída, múltiplos workers e ordenação global.
- Arquivamento das linhas entregues. A tabela cresce até essa rotina existir.
- Evento na **criação** do pedido. `OrderService.create` grava o status `PENDING` sem passar por `changeStatus`, e nenhuma transição em `src/modules/orders/order.status.ts` leva a `PENDING`. Um webhook que assine só `PENDING` nunca recebe nada.

## 4. Modelo de dados

Quatro tabelas novas. A reunião definiu a configuração, a outbox e a DLQ. A tabela de entregas é **(proposta)**: o histórico exige guardar resposta e tempo de cada envio, o que não cabe na outbox.

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  events                  Json
  secret                  String    @db.VarChar(64)
  previousSecret          String?   @db.VarChar(64)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer    Customer            @relation(fields: [customerId], references: [id], onDelete: Cascade)
  outbox      WebhookOutbox[]
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([customerId, active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64)
  payload       Json
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  webhook     WebhookEndpoint     @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([status, createdAt])
  @@index([orderId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String    @id @default(uuid()) @db.Char(36)
  webhookId      String    @db.Char(36)
  eventId        String    @db.Char(36)
  attempt        Int
  success        Boolean
  responseStatus Int?
  responseBody   String?   @db.Text
  errorCode      String?   @db.VarChar(64)
  startedAt      DateTime?
  durationMs     Int
  createdAt      DateTime  @default(now())

  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)
  event   WebhookOutbox   @relation(fields: [eventId], references: [id], onDelete: Cascade)

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  eventId      String    @db.Char(36)
  webhookId    String    @db.Char(36)
  payload      Json
  reasonCode   String    @db.VarChar(64)
  reason       String    @db.VarChar(500)
  attempts     Int
  createdAt    DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  event   WebhookOutbox   @relation(fields: [eventId], references: [id], onDelete: Cascade)
  webhook WebhookEndpoint @relation(fields: [webhookId], references: [id], onDelete: Cascade)

  @@index([webhookId])
  @@index([createdAt])
  @@map("webhook_dead_letter")
}
```

`Customer` recebe a relação inversa `webhooks WebhookEndpoint[]`.

Pontos que não são óbvios no schema, todos **(proposta)**:

- **Uma linha de outbox por webhook de destino.** Dois webhooks interessados no mesmo status geram duas linhas, cada uma com seu `event_id` e seu ciclo de retry. Uma linha única obrigaria a reenviar a quem já recebeu.
- **`WebhookOutbox.id` é o próprio `event_id`.** Por isso é gerado na aplicação e não tem `@default`.
- **`orderId` sem chave estrangeira.** `OrderService.delete` permite excluir pedidos cancelados. Uma FK bloquearia a exclusão ou apagaria eventos ainda não entregues.
- **`onDelete: Cascade` a partir de `Customer`.** Sem isso, excluir um cliente com webhooks causaria erro de FK, que `src/middlewares/error.middleware.ts` não trata e devolve como 500.
- **Remover um webhook apaga tudo o que é dele:** eventos pendentes, que nunca serão entregues, histórico de entregas e registros da DLQ. Não há como desfazer. É a exceção ao OT-4. A reunião pediu o `DELETE` sem dizer o que acontece com esses registros, e a política depende da questão 11 do [RFC](RFC.md#questões-em-aberto). Excluir o cliente tem o mesmo efeito.
- **Desativar (`active: false`) só impede eventos novos.** Os que já estão na outbox continuam sendo enviados e retentados (5.2).
- **`WebhookDelivery.startedAt`** é gravado imediatamente antes do `POST` e fica nulo quando não houve envio, como em `WEBHOOK_PAYLOAD_TOO_LARGE`.

Significado dos status:

| Status | Significado |
| --- | --- |
| `PENDING` | Aguardando envio ou retentativa, a partir de `nextAttemptAt` |
| `PROCESSING` | Reservado pelo worker |
| `DELIVERED` | Cliente respondeu 2xx |
| `FAILED` | Falha permanente, com registro em `webhook_dead_letter` |

## 5. Fluxos detalhados

### 5.1 Criação do evento na outbox

1. `changeStatus` valida a transição, ajusta estoque, atualiza `orders` e grava o histórico, como hoje.
2. Ainda na transação, chama `publishWebhookEvent(tx, order, from, to)`.
3. A função busca webhooks com `customerId` do pedido e `active = true`, e mantém os que têm `to` em `events`.
4. Se não sobra nenhum, retorna sem gravar.
5. Para cada webhook, gera o UUID, monta o payload e insere a linha como `PENDING`.
6. Qualquer erro propaga e reverte a transação inteira, inclusive estoque e histórico.

```ts
// src/modules/webhooks/webhook.publisher.ts
export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const endpoints = await tx.webhookEndpoint.findMany({
    where: { customerId: order.customerId, active: true },
    select: { id: true, events: true },
  });
  const targets = endpoints.filter((e) => (e.events as OrderStatus[]).includes(toStatus));
  if (targets.length === 0) return;

  const timestamp = new Date().toISOString();
  await tx.webhookOutbox.createMany({
    data: targets.map((endpoint) => {
      const eventId = uuidv4();
      return {
        id: eventId,
        webhookId: endpoint.id,
        orderId: order.id,
        eventType: 'order.status_changed',
        payload: {
          event_id: eventId,
          event_type: 'order.status_changed',
          timestamp,
          order_id: order.id,
          order_number: order.orderNumber,
          customer_id: order.customerId,
          from_status: fromStatus,
          to_status: toStatus,
          total_cents: order.totalCents,
        },
      };
    }),
  });
}
```

O limite de 64KB **não** é verificado aqui. Um erro nesse ponto reverteria a mudança de status por causa de uma notificação. A verificação fica no worker (5.2). **(proposta)**

### 5.2 Processamento pelo worker

O intervalo definido para o polling é de 2 segundos. **(proposta)** O worker aguarda esse intervalo após concluir cada lote. O tempo entre consultas inclui o processamento do lote anterior, conforme o risco da seção 13.

0. Devolver a `PENDING` as linhas em `PROCESSING`, com `nextAttemptAt` em 1 minuto. **(proposta)**
1. Buscar `status = PENDING` e `nextAttemptAt <= agora`, por `createdAt` crescente. Lote de 10 **(proposta; a reunião pediu "batch pequeno")**.
2. Para cada evento, em sequência, marcar `PROCESSING`.
3. Serializar o payload **uma única vez**. O MySQL não preserva a ordem das chaves em colunas `JSON`, então a string assinada precisa ser exatamente a enviada.
4. Se passar de 64KB, ir direto para a DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE`. A reunião definiu o erro sem truncamento. O destino na DLQ e a ausência de retry são **(proposta)**, já que o tamanho não vai mudar.
5. Registrar `startedAt` e enviar `POST` à URL atual do webhook, com timeout de 10 segundos e sem seguir redirecionamentos **(proposta: um redirect poderia levar o corpo a um destino `http`)**.
6. Em uma transação, gravar a linha em `webhook_deliveries` e o novo estado do evento.

**Por que o passo 0 é seguro.** Uma linha só fica em `PROCESSING` entre ciclos se o processo caiu ou se a gravação do passo 6 falhou com o processo ainda ativo. Como o worker é único e sequencial, nenhum envio está em andamento quando um ciclo começa. O cliente pode receber o evento de novo, o que at-least-once permite. O intervalo de 1 minuto evita repetir o envio a cada 2 segundos se a gravação continuar falhando, e deixa os outros eventos passarem.

| Resultado | Tratamento |
| --- | --- |
| Resposta 2xx **(proposta)** | `DELIVERED` |
| Outro status, inclusive 3xx e 4xx **(proposta)** | Retry |
| Timeout de 10 segundos | Retry |
| Falha de DNS, conexão ou TLS **(proposta)** | Retry |
| Corpo acima de 64KB ou webhook sem secret | Sem envio. DLQ imediata **(proposta)** |

Desativar um webhook impede eventos novos. Os que já estão na outbox seguem o fluxo normal, porque o filtro é aplicado na inserção. **(proposta)**

### 5.3 Retry

`attempts` conta envios feitos. Após uma falha, o atraso é `RETRY_DELAYS[attempts - 1]`.

| Envio | Atraso desde o anterior | Tempo desde a primeira falha |
| --- | --- | --- |
| 1 (inicial) | n/a | 0 |
| 2 | 1 minuto | 1 min |
| 3 | 5 minutos | 6 min |
| 4 | 30 minutos | 36 min |
| 5 | 2 horas | 2h36 |
| 6 | 12 horas | 14h36 |

**Hipótese a confirmar:** 5 retentativas após o envio inicial, 6 envios ao todo. A reunião também falou em "total 5 tentativas", o que daria 5 envios e 2h36. A divergência está no [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) e na questão 4 do [RFC](RFC.md#questões-em-aberto). Se valer a segunda leitura, basta remover o último intervalo.

Enquanto um evento espera, os seguintes do mesmo pedido continuam sendo enviados. A ordem por pedido, portanto, não vale entre um evento em retry e os posteriores.

### 5.4 DLQ e replay

Quando o último envio falha, uma única transação marca o evento como `FAILED` e insere em `webhook_dead_letter` o payload, o motivo e a data.

No replay (`POST /admin/webhooks/dead-letter/:id/replay`):

1. Em uma transação, preencher `replayedAt` e `replayedById` **somente se `replayedAt` ainda for nulo**.
2. Se uma linha foi atualizada, devolver o evento a `PENDING` com `attempts = 0` e `nextAttemptAt = agora`, na mesma transação.
3. Se nenhuma foi, não reenfileirar. Responder 404 se o registro não existe e 409 se já foi reprocessado.
4. Após confirmar a transação, registrar o log `webhook_dead_letter_replayed` com o id do usuário.

A condição faz parte da própria atualização **(proposta)**. Com uma leitura separada antes, dois administradores poderiam passar juntos pela verificação e reenfileirar duas vezes.

```ts
const { count } = await tx.webhookDeadLetter.updateMany({
  where: { id, replayedAt: null },
  data: { replayedAt: now, replayedById: userId },
});
if (count === 0) return false; // o service distingue 404 de 409
```

**(proposta)** Preservar o `event_id` no replay permite ao cliente reconhecer um evento que já processou. Se o replay falhar até o fim, surge um novo registro na DLQ.

A reunião não previu endpoint para **listar** a DLQ. O id sai no log `webhook_dead_lettered`, ou de consulta direta ao banco.

## 6. Contratos públicos

Prefixo `/api/v1`, definido em `src/app.ts`. Todos exigem `Authorization: Bearer <JWT>`. Erros usam o formato existente:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

| Método e caminho | Role | Sucesso |
| --- | --- | --- |
| `POST /webhooks` | qualquer | 201 |
| `GET /webhooks?customerId=` | qualquer | 200 |
| `PATCH /webhooks/:id` | qualquer | 200 |
| `DELETE /webhooks/:id` | qualquer | 204 |
| `POST /webhooks/:id/rotate-secret` | qualquer | 200 |
| `GET /webhooks/:id/deliveries` | qualquer | 200 |
| `POST /admin/webhooks/dead-letter/:id/replay` | `ADMIN` | 202 |

A reunião definiu os caminhos de `deliveries` e do replay. Aplicar ao histórico a mesma permissão do CRUD é **(proposta)**, sujeita à questão 1 do [RFC](RFC.md#questões-em-aberto). Os demais caminhos são **(proposta)** e seguem o estilo de `src/modules/customers/customer.routes.ts`.

Valem para todos: 400 `VALIDATION_ERROR` para entrada inválida e 401 `UNAUTHORIZED` para token ausente ou inválido.

### 6.1 Cadastrar webhook

`POST /api/v1/webhooks`

```json
{
  "customerId": "daa6d892-952c-45c0-a008-ded2b3002be0",
  "url": "https://integracao.exemplo.com/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

`201 Created`

```json
{
  "id": "9b09ab24-a58e-4f98-94c3-9ea314324e29",
  "customerId": "daa6d892-952c-45c0-a008-ded2b3002be0",
  "url": "https://integracao.exemplo.com/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "<64 caracteres hexadecimais>",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

- `customerId` vem no corpo, porque o JWT identifica o usuário e não o cliente.
- A secret é gerada por nós e devolvida na criação, como a reunião definiu. O uso de `randomBytes(32)` e a regra de só mostrá-la aqui e na resposta da rotação são **(proposta)**.

Erros: 400 `WEBHOOK_INVALID_URL`; 404 `NOT_FOUND` se o cliente não existe.

### 6.2 Listar webhooks de um cliente

```http
GET /api/v1/webhooks?customerId=daa6d892-952c-45c0-a008-ded2b3002be0&page=1&pageSize=20 HTTP/1.1
Authorization: Bearer <JWT>
```

`200 OK`

```json
{
  "data": [
    {
      "id": "9b09ab24-a58e-4f98-94c3-9ea314324e29",
      "customerId": "daa6d892-952c-45c0-a008-ded2b3002be0",
      "url": "https://integracao.exemplo.com/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

`customerId` é obrigatório. A paginação usa `paginated`, de `src/shared/http/response.ts`.

### 6.3 Editar webhook

`PATCH /api/v1/webhooks/:id`, com qualquer combinação de `url`, `events` e `active`.

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

`200 OK`

```json
{
  "id": "9b09ab24-a58e-4f98-94c3-9ea314324e29",
  "customerId": "daa6d892-952c-45c0-a008-ded2b3002be0",
  "url": "https://integracao.exemplo.com/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-16T09:30:00.000Z"
}
```

Erros: 400 `WEBHOOK_INVALID_URL`; 404 `WEBHOOK_NOT_FOUND`.

### 6.4 Remover webhook

```http
DELETE /api/v1/webhooks/9b09ab24-a58e-4f98-94c3-9ea314324e29 HTTP/1.1
Authorization: Bearer <JWT>
```

Sem corpo. Responde `204 No Content`, ou 404 `WEBHOOK_NOT_FOUND`. Apaga também eventos pendentes, histórico e DLQ do webhook (seção 4). **(proposta, questão 11 do RFC)**

### 6.5 Rotacionar secret

```http
POST /api/v1/webhooks/9b09ab24-a58e-4f98-94c3-9ea314324e29/rotate-secret HTTP/1.1
Authorization: Bearer <JWT>
```

Sem corpo na requisição.

`200 OK`

```json
{
  "id": "9b09ab24-a58e-4f98-94c3-9ea314324e29",
  "secret": "<nova secret>",
  "previousSecretExpiresAt": "2026-01-17T09:30:00.000Z"
}
```

A secret atual passa a `previousSecret`, válida por 24 horas.

**Nova rotação dentro das 24 horas: 409 `WEBHOOK_ROTATION_IN_PROGRESS`. (proposta, a decidir na revisão de segurança)** O modelo guarda uma única secret anterior. Aceitar outra troca nesse período descartaria a primeira antes das 24 horas prometidas. O custo é não poder trocar de novo se a secret recém-criada vazar. A questão 6 do [RFC](RFC.md#questões-em-aberto) trata disso.

A verificação e a troca são uma só atualização, condicionada a `previousSecretExpiresAt` nulo ou menor ou igual a agora e à secret atual ainda ser a que foi lida. Assim, duas rotações simultâneas não se sobrepõem. Ao completar 24 horas, a troca volta a ser aceita.

Erros: 404 `WEBHOOK_NOT_FOUND`; 409 `WEBHOOK_ROTATION_IN_PROGRESS`.

### 6.6 Consultar entregas

```http
GET /api/v1/webhooks/9b09ab24-a58e-4f98-94c3-9ea314324e29/deliveries HTTP/1.1
Authorization: Bearer <JWT>
```

Devolve os últimos 100 envios, do mais recente para o mais antigo, um item por tentativa de entrega.

`200 OK`

```json
{
  "data": [
    {
      "id": "f27c5eb2-daf3-4f59-8b39-bfe7792956e5",
      "eventId": "ab6e0e58-a185-4674-9123-b4bc930fc71e",
      "attempt": 1,
      "success": false,
      "payload": {
        "event_id": "ab6e0e58-a185-4674-9123-b4bc930fc71e",
        "event_type": "order.status_changed",
        "timestamp": "2026-01-15T14:20:05.159Z",
        "order_id": "c3b13697-4f39-4259-9c4e-427160d22f95",
        "order_number": "ORD-000001",
        "customer_id": "daa6d892-952c-45c0-a008-ded2b3002be0",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "total_cents": 10000
      },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_DELIVERY_REJECTED",
      "startedAt": "2026-01-15T14:20:07.000Z",
      "durationMs": 184,
      "createdAt": "2026-01-15T14:20:07.190Z"
    }
  ]
}
```

O `payload` vem da outbox. São guardados os primeiros 4.096 caracteres da resposta do cliente. **(proposta)**

Erros: 404 `WEBHOOK_NOT_FOUND`.

### 6.7 Reprocessar evento da DLQ

```http
POST /api/v1/admin/webhooks/dead-letter/5d1f0c1e-7f0b-4c56-9a3e-2b7f7c1f4a10/replay HTTP/1.1
Authorization: Bearer <JWT>
```

Sem corpo na requisição. Exige role `ADMIN`.

`202 Accepted`

```json
{
  "deadLetterId": "5d1f0c1e-7f0b-4c56-9a3e-2b7f7c1f4a10",
  "eventId": "ab6e0e58-a185-4674-9123-b4bc930fc71e",
  "status": "PENDING",
  "replayedAt": "2026-01-16T10:00:00.000Z"
}
```

Erros: 403 `FORBIDDEN`; 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`; 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.

### 6.8 Requisição enviada ao cliente

```http
POST /webhooks/pedidos HTTP/1.1
Host: integracao.exemplo.com
Content-Type: application/json
X-Event-Id: ab6e0e58-a185-4674-9123-b4bc930fc71e
X-Webhook-Id: 9b09ab24-a58e-4f98-94c3-9ea314324e29
X-Timestamp: 2026-01-15T14:20:07.000Z
X-Signature: sha256=<hex>
```

| Header | Conteúdo |
| --- | --- |
| `X-Event-Id` | UUID do evento, igual em retentativas e replay. É a chave de deduplicação |
| `X-Webhook-Id` | Cadastro que originou o envio |
| `X-Timestamp` | Momento **deste envio**, para o cliente detectar replay |
| `X-Signature` | HMAC-SHA256 do corpo |

O corpo é o `payload` de 6.6. Nele, `timestamp` é o momento da **mudança de status** e não varia entre envios. Itens do pedido não são incluídos; detalhes ficam em `GET /orders/:id`.

O timeout definido é de 10 segundos. **(proposta)** Considerar o envio bem-sucedido quando a resposta HTTP for 2xx dentro desse prazo.

### Assinatura

`X-Signature` traz `sha256=` seguido do HMAC em hexadecimal, calculado sobre os bytes do corpo. Durante as 24 horas de convivência leva duas assinaturas separadas por vírgula, primeiro a da secret nova. O cliente aceita a requisição se **qualquer uma** conferir. **(proposta, a validar na revisão de segurança)**

```ts
// src/modules/webhooks/webhook.signature.ts
const sign = (body: string, secret: string): string =>
  `sha256=${createHmac('sha256', secret).update(body, 'utf8').digest('hex')}`;

export function buildSignatureHeader(body: string, s: SigningSecrets, now: Date): string {
  const signatures = [sign(body, s.secret)];
  if (s.previousSecret && s.previousSecretExpiresAt && s.previousSecretExpiresAt > now) {
    signatures.push(sign(body, s.previousSecret));
  }
  return signatures.join(',');
}
```

`X-Timestamp` fica fora da assinatura, já que a decisão foi assinar o corpo. Para detectar repetição, o cliente deve se apoiar no `event_id`, que é assinado.

## 7. Matriz de erros

### Respostas da API

| Código | HTTP | Quando | Classe |
| --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente | `WebhookNotFoundError` |
| `WEBHOOK_INVALID_URL` | 400 | URL malformada ou sem `https` | `WebhookInvalidUrlError` |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Registro da DLQ inexistente | `WebhookDeadLetterNotFoundError` |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Registro já reprocessado | `WebhookDeadLetterAlreadyReplayedError` |
| `WEBHOOK_ROTATION_IN_PROGRESS` | 409 | Secret anterior ainda nas 24 horas de convivência | `WebhookRotationInProgressError` |

### Falhas de entrega

Não são respostas HTTP. Aparecem em `webhook_deliveries.errorCode`, em `webhook_dead_letter.reasonCode` e nos logs.

| Código | Quando | Retry |
| --- | --- | --- |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta completa em 10 segundos | Sim |
| `WEBHOOK_DELIVERY_UNREACHABLE` | Falha de DNS, conexão ou TLS | Sim |
| `WEBHOOK_DELIVERY_REJECTED` | Resposta fora de 2xx | Sim |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | Corpo acima de 64KB | Não |
| `WEBHOOK_SECRET_REQUIRED` | Webhook sem secret. O envio é recusado em vez de sair sem assinatura | Não |

`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` foram citados na reunião. Os demais são **(proposta)** com o mesmo prefixo. `WEBHOOK_SECRET_REQUIRED` foi citado sem uso definido. Como a secret é gerada por nós e nunca enviada pelo cliente, ele não cabe como erro de entrada, e aqui protege o envio.

## 8. Estratégias de resiliência

| Mecanismo | Definição |
| --- | --- |
| Timeout | 10 segundos por envio, incluindo a leitura da resposta |
| Retry e backoff | **Hipótese a confirmar (§5.3)** — envio inicial e cinco retentativas em 1m, 5m, 30m, 2h e 12h |
| Fallback | DLQ com replay manual. Não há canal alternativo de aviso |
| Queda do worker | **(proposta)** No primeiro ciclo após o reinício, devolver as reservas a `PENDING` e reagendar para um minuto depois (§5.2) |
| Falha após reservar um evento, com o processo ativo | Mesma recuperação, no ciclo seguinte, com 1 minuto de espera (5.2) **(proposta)** |
| Erro inesperado no ciclo | **(proposta)** Registrar a falha e continuar no ciclo seguinte |
| Desligamento | Em `SIGTERM`, o worker termina o lote atual e encerra **(proposta)** |
| Isolamento | A API não depende do worker. Com ele parado, eventos se acumulam sem perda |

O laço não pode ter duas instâncias. O deploy deve encerrar a antiga antes de iniciar a nova; caso contrário, a recuperação de uma libera eventos que a outra ainda está enviando, e eles saem duplicados. **(proposta)**

## 9. Observabilidade

Sem biblioteca nova: Pino para logs, tabelas do módulo para métricas.

### Logs

**(proposta)** Eventos em `snake_case`, como `server_started` e `http_request` já existentes. O worker usa `logger.child` com `eventId`, `webhookId`, `orderId` e `attempt`.

| Evento | Nível | Campos adicionais |
| --- | --- | --- |
| `webhook_worker_started` | info | `pollIntervalMs` |
| `webhook_delivered` | info | `durationMs`, `responseStatus` |
| `webhook_retry_scheduled` | warn | `errorCode`, `retryInMs` |
| `webhook_dead_lettered` | error | `errorCode`, `deadLetterId` |
| `webhook_dead_letter_replayed` | info | `deadLetterId`, `userId` |
| `webhook_batch_failed` | error | `err` |

Secrets, assinaturas e payloads não são registrados.

### Métricas

O projeto não tem coletor de métricas. Estas são calculáveis por consulta ao banco ou a partir dos logs **(proposta)**:

| Métrica | Origem | Para quê |
| --- | --- | --- |
| Atraso até o primeiro envio | Por evento, menor `startedAt` em `webhook_deliveries` menos `payload.timestamp` | Verificar a meta de 10 segundos |
| Eventos sem envio | Linhas da outbox sem nenhum `startedAt`, mais velhas que 10 segundos e fora de `FAILED` | Enxergar o que a métrica anterior não vê |
| Eventos vencidos na fila | `PENDING` com `nextAttemptAt` no passado | Detectar worker parado ou endpoint lento |
| Taxa de sucesso por webhook | `webhook_deliveries.success` | Identificar cliente com problema |
| Duração do envio | `webhook_deliveries.durationMs` | Achar endpoints lentos |
| Entradas na DLQ | `webhook_dead_letter.createdAt` | Acionar replay |
| Envios por webhook por minuto | `webhook_deliveries` | Embasar a decisão sobre rate limiting |

**O que o atraso mede (interpretação a confirmar).** A reunião fixou "abaixo de 10 segundos" sem dizer até qual marco. Aqui conta até o **início do envio**, que está sob nosso controle. O tempo que o cliente leva para responder fica em `durationMs`. Usar o `createdAt` da entrega somaria os dois, porque ela é gravada depois da resposta.

Usa-se o menor `startedAt`, e não `attempt = 1`, porque o replay reinicia a contagem e o evento apareceria duas vezes. Limitação: se o worker cair entre o envio e a gravação, o `startedAt` se perde e o atraso medido será o do envio seguinte.

### Tracing

O `event_id` é o identificador de correlação: nasce na outbox, aparece nos logs de processamento daquele evento e chega ao cliente em `X-Event-Id`. O `orderId` liga o evento à requisição que o originou, pelo caminho no log `http_request` de `src/middlewares/request-logger.middleware.ts`. Tracing distribuído com spans não faz parte desta entrega. **(proposta)**

## 10. Integração com o sistema existente

### `src/modules/orders/order.service.ts`

Única mudança em fluxo existente. Em `changeStatus`, a chamada entra depois de `orderStatusHistory.create` e antes da releitura do pedido:

```ts
await publishWebhookEvent(tx, order, from, to);
```

`order` já foi lido no início do método e contém tudo o que o payload usa. O construtor de `OrderService` não muda, então `src/app.ts` e os testes de pedidos não precisam de ajuste por isso.

### `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts`

As classes novas ficam ao lado de `InvalidStatusTransitionError` e são exportadas em `index.ts`. `NotFoundError` fixa o código `NOT_FOUND`, por isso as de 404 estendem `AppError`:

```ts
export class WebhookNotFoundError extends AppError {
  constructor() {
    super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND');
  }
}
```

`WebhookInvalidUrlError` estende `BadRequestError`, e `WebhookDeadLetterAlreadyReplayedError` e `WebhookRotationInProgressError` estendem `ConflictError`. As duas bases aceitam código próprio.

### `src/middlewares/validate.middleware.ts` e `src/middlewares/error.middleware.ts`

Nenhum dos dois muda, mas há um detalhe: `validate` transforma qualquer `ZodError` em `VALIDATION_ERROR`. Uma regra comum do Zod para `https` nunca devolveria `WEBHOOK_INVALID_URL`. Como o middleware repassa os outros erros intactos, o schema lança o erro de domínio:

```ts
const webhookUrlSchema = z
  .string()
  .max(2048)
  .superRefine((value) => {
    if (!URL.canParse(value) || new URL(value).protocol !== 'https:') {
      throw new WebhookInvalidUrlError();
    }
  });
```

### `src/middlewares/auth.middleware.ts`

`authenticate` protege todas as rotas, e `requireRole('ADMIN')` protege o replay, como em `src/modules/users/user.routes.ts`. `req.user.id` alimenta a auditoria. O token não informa o cliente, então o módulo não consegue verificar a quem o webhook pertence (ver Riscos).

### `src/routes/index.ts` e `src/app.ts`

`buildApiRouter` ganha `/webhooks` e `/admin/webhooks`, o primeiro caminho sob `/admin`. `Controllers` ganha `webhooks`, e `buildControllers` instancia repository, service e controller como nos outros módulos.

### `src/shared/logger/index.ts`

`redactPaths` não cobre secrets. Acrescentar `*.secret` e `*.previousSecret`.

### `src/server.ts` e `src/config/database.ts`

`src/worker.ts` segue a estrutura de `src/server.ts`: `bootstrap`, sinais e log fatal em falha. Importa o `prisma` de `src/config/database.ts`, que por ser outro processo é outra instância. Também carrega `src/config/env.ts`, que valida `JWT_SECRET`; o ambiente do worker precisa dessa variável mesmo sem usá-la.

### `prisma/schema.prisma` e `package.json`

Os modelos da seção 4 entram em uma migration nova. Scripts a acrescentar aos que já existem:

```json
{
  "scripts": {
    "worker": "node --env-file=.env dist/worker.js",
    "worker:dev": "tsx watch --env-file=.env src/worker.ts"
  }
}
```

`tsconfig.build.json` já inclui `src/**/*.ts`, então `npm run build` gera `dist/worker.js`.

### Arquivos novos

| Arquivo | Responsabilidade |
| --- | --- |
| `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.routes.ts`, `webhook.schemas.ts` | API, na estrutura padrão |
| `webhook.publisher.ts` | `publishWebhookEvent` |
| `webhook.processor.ts` | Lote, envio, retry e DLQ |
| `webhook.signature.ts` | Cálculo de `X-Signature` |

Todos em `src/modules/webhooks/`, além de `src/worker.ts`.

## 11. Dependências e compatibilidade

- **Node.js 20 ou superior**, já exigido em `package.json`. Traz `fetch` e `AbortSignal.timeout`; `node:crypto` cobre o HMAC. `uuid` já é dependência.
- **MySQL 8.0**, como em `docker-compose.yml`. A migration proposta cria as tabelas e a relação com o cliente.
- **API existente:** nenhum contrato muda. Sem webhook cadastrado, `changeStatus` ganha apenas uma leitura.
- **Ordem de implantação:** migration, API, worker. A API nova sem a migration falha em toda mudança de status.
- **Revisão de segurança:** pelo menos dois dias úteis antes do deploy, com foco em HMAC e geração de secret.

## 12. Critérios de aceite técnicos

| ID | Critério |
| --- | --- |
| CT-1 | **(proposta da seção 4)** Gravar uma linha de outbox por webhook ativo interessado na mudança de status |
| CT-2 | Sem webhook interessado, ou com ele inativo, nenhuma linha é gravada |
| CT-3 | Se a inserção na outbox falha, status, histórico e estoque permanecem como antes |
| CT-4 | O HMAC calculado sobre o corpo recebido confere com `X-Signature` |
| CT-5 | Antes de completar 24 horas, ambas as secrets validam a requisição. A partir do instante de expiração, só a nova vale. Na proposta atual, rotacionar de novo nesse intervalo responde 409 e não altera nenhuma das duas |
| CT-6 | Um endpoint que sempre responde 503 recebe 6 envios, nos intervalos da seção 5.3, e gera um registro na DLQ. O número depende da hipótese da seção 5.3 |
| CT-7 | Um endpoint que não responde é interrompido em 10 segundos e reagendado |
| CT-8 | Acima de 64KB, rejeitar o envio sem truncar. Na proposta da seção 5.2, registrar na DLQ sem reverter a mudança de status |
| CT-9 | Somente ADMIN pode reenfileirar e a operação registra o usuário. OPERATOR recebe 403. Na proposta da seção 5.4, o replay mantém o `event_id` e replays concorrentes do mesmo registro recebem 409, exceto o único que reenfileira |
| CT-10 | Cadastrar URL `http` responde 400 `WEBHOOK_INVALID_URL` |
| CT-11 | Nem encerrar o worker durante um envio, nem falhar ao gravar o resultado com ele ativo, deixa um evento preso em `PROCESSING` |
| CT-12 | A criação retorna a secret. Na proposta da seção 6.1, somente a rotação também a retorna. Listagens, edições, histórico e logs não a expõem |
| CT-13 | A suíte atual (`tests/orders.test.ts`, `tests/auth.test.ts`) continua passando |

## 13. Riscos e mitigação

| Risco | Prob. | Impacto | Mitigação |
| --- | --- | --- | --- |
| Usuário autenticado gerencia webhooks de outro cliente, pois não há vínculo entre `User` e `Customer` | Alta | Alto | Não abrir a clientes externos antes de resolver a questão 1 do RFC |
| Endpoints lentos bloqueiam o envio sequencial e violam a meta de 10 segundos | Média | Alto | Acompanhar eventos vencidos; **(proposta)** se ocorrer, particionar por webhook, o que isola o endpoint lento e mantém a ordem por pedido em cada webhook |
| URL cadastrada aponta para a rede interna | Média | Alto | Levar à revisão de segurança; não seguir redirecionamentos |
| Erro na outbox impede mudanças de status | Baixa | Alto | Aplicar a migration antes da API; cobrir com CT-3 e CT-13 |
| Vazamento do banco expõe secrets | Baixa | Alto | Decidir cifragem em repouso na revisão de segurança |
| Evento em retry chega depois de outro mais novo | Média | Médio | Documentar o uso de `timestamp` e `from_status` pelo cliente |
| Crescimento da outbox sem arquivamento | Alta | Baixo | Índice em status e `createdAt`; planejar a rotina de 30 dias |
