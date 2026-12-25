# ADR-005: Garantir at-least-once com deduplicação por X-Event-Id

## Status

Aceito, na reunião técnica ([09:26] Larissa).

## Contexto

O worker pode enviar um evento e não ficar sabendo que o cliente o recebeu: a resposta se perde, o timeout estoura, ou o processo cai antes de gravar o resultado. Nesses casos é preciso escolher entre reenviar, com risco de duplicar, e desistir, com risco de perder.

## Decisão

Garantir entrega **at-least-once**. Cada evento recebe um UUID quando entra na outbox, enviado no header `X-Event-Id` e no campo `event_id` do corpo. O identificador **não muda** entre retentativas, e o cliente descarta repetições por ele ([09:25] Diego). Mantê-lo também no replay da DLQ é proposta do FDD (seção 5.4).

## Alternativas Consideradas

### Exactly-once

- A favor: o cliente não precisaria tratar duplicatas.
- Contra: exige coordenação dos dois lados e é muito mais complexo.
- Descartada em [09:25] Diego, que citou Stripe e GitHub como referência do modelo adotado.

### At-most-once

- A favor: nenhuma duplicata e nenhum retry.
- Contra: perde eventos em qualquer falha, o que contradiz o objetivo da feature.
- Alternativa plausível, não debatida.

## Consequências

**Positivas**

- Na dúvida, o worker reenvia. Retomar o trabalho depois de uma queda fica simples e seguro.
- O mesmo identificador rastreia o evento da outbox ao sistema do cliente.

**Negativas**

- A deduplicação passa a ser responsabilidade do cliente ([09:25] Sofia).
- Quem ignorar essa regra pode processar a mesma mudança duas vezes. Marcos se comprometeu a destacá-la no portal do desenvolvedor ([09:26] Marcos).
- A garantia vale enquanto o webhook estiver cadastrado. A reunião não tratou do que acontece com eventos pendentes quando ele é removido. O ponto está em aberto no [RFC](../RFC.md#questões-em-aberto).

**Trade-off:** aceitamos transferir a deduplicação para o cliente, em troca de não perder eventos e de manter o worker simples.
