# ADR-001: Registrar eventos em uma outbox no MySQL

## Status

Aceito, na reunião técnica ([09:08] Larissa). Decisores: Larissa, Diego e Bruno.

## Contexto

Clientes B2B precisam ser avisados quando o status de um pedido muda. Toda mudança de status passa por `OrderService.changeStatus`, em `src/modules/orders/order.service.ts`, que abre uma transação para ajustar estoque, atualizar `orders` e inserir em `order_status_history`.

Duas forças limitam a solução:

- A transação já é pesada. Uma chamada HTTP dentro dela faria um cliente lento segurar mudanças de status de outros pedidos ([09:04] Bruno).
- Não pode haver status alterado sem evento correspondente ([09:40] Bruno).

## Decisão

Gravar o evento na tabela `webhook_outbox` **dentro da mesma transação** que altera o pedido. Quando há webhook ativo interessado e a transação confirma, o evento existe; se ela é revertida, o evento some junto. Se a inserção na outbox falhar, a mudança de status também é revertida.

A gravação é feita por `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação em curso ([09:41] Bruno). O envio HTTP acontece depois, em outro processo ([ADR-002](ADR-002-worker-separado-em-polling.md)).

O filtro por status de interesse é aplicado na inserção: se nenhum webhook do cliente quer aquele status, nenhuma linha é gravada ([09:34] Bruno).

## Alternativas Consideradas

### Chamada HTTP síncrona no service de pedidos

- A favor: nenhuma tabela nem processo novo.
- Contra: a latência do cliente entra na transação, e um cliente fora do ar obrigaria a escolher entre reverter a mudança de status e perder o aviso.
- Descartada em [09:06] Diego.

### Redis Streams ou fila dedicada

- A favor: consumo reativo e sem carga de leitura no banco transacional.
- Contra: exige subir e operar mais infraestrutura com um time pequeno. Além disso, publicar em um segundo sistema não participa da transação do MySQL.
- Descartada em [09:07] Larissa e Diego. O argumento sobre a transação é consequência técnica, não foi dito na reunião.

## Consequências

**Positivas**

- Mudança de status e evento são atômicos, sem estado intermediário a reconciliar.
- Não há infraestrutura nova: usa o MySQL que já está em `docker-compose.yml`.
- Um cliente fora do ar não afeta a operação de pedidos.

**Negativas**

- `changeStatus` consulta os webhooks ativos e só escreve na outbox se houver interessado. Um erro na outbox passa a impedir a mudança de status.
- A tabela cresce continuamente. O índice em status e `created_at` mantém a leitura dos pendentes barata, mas o arquivamento das linhas entregues ficou fora desta entrega ([09:08] Diego).

**Trade-off:** aceitamos acoplar a disponibilidade da mudança de status à escrita em uma tabela local, para que uma mudança com destinatário interessado não seja confirmada sem o respectivo evento.
