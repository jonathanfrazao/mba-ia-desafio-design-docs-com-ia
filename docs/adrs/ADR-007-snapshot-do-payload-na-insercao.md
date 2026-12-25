# ADR-007: Gravar o payload renderizado na inserção

## Status

Aceito, no trecho final da reunião técnica ([09:52] Larissa, Diego e Bruno). Marcos e Sofia já tinham saído da call.

## Contexto

Entre a mudança de status e a entrega podem passar horas, por causa do retry ([ADR-003](ADR-003-retry-com-backoff-e-dlq.md)). Nesse intervalo o pedido pode mudar outra vez. A dúvida era se a outbox guardaria o payload pronto ou só o `order_id` ([09:51] Bruno).

## Decisão

Montar o payload no momento da inserção e gravá-lo na outbox. O worker envia o que foi gravado, sem reler o pedido.

O payload é enxuto: identificação do evento e do pedido, status anterior e novo, cliente e `total_cents`. Os itens do pedido ficam de fora ([09:43] Diego).

## Alternativas Consideradas

### Guardar só o `order_id` e renderizar no envio

- A favor: linhas menores e dados sempre atuais.
- Contra: um evento de `PAID` entregue com atraso descreveria um pedido que já está em outro estado.
- Descartada em [09:52] Larissa.

### Incluir os itens do pedido

- A favor: poupa uma consulta ao cliente.
- Contra: infla o payload. Quem precisar de detalhes consulta `GET /orders/:id`.
- Descartada em [09:43] Diego.

## Consequências

**Positivas**

- O evento descreve o momento em que ocorreu, mesmo entregue horas depois.
- O worker não consulta `orders`, e todas as retentativas levam o mesmo conteúdo.

**Negativas**

- Os dados ficam repetidos na outbox e, em caso de falha, na DLQ.
- Corrigir um erro de formato não corrige eventos já gravados.
- O tipo `JSON` do MySQL não preserva a ordem das chaves. O worker deve serializar uma única vez e assinar exatamente a string que envia.

**Trade-off:** aceitamos duplicar dados e armazenar mais, em troca de eventos fiéis ao instante da mudança.
