# ADR-003: Retentar com backoff e mover falhas para uma DLQ

## Status

Aceito, na reunião técnica ([09:17] Larissa, para a política de retry; [09:18] Diego e [09:19] Larissa, para DLQ e replay).

## Contexto

Endpoints de clientes ficam fora do ar. Já houve um cliente com duas horas de indisponibilidade em manutenção planejada ([09:16] Diego). A política precisa cobrir janelas assim sem deixar eventos pendurados para sempre.

## Decisão

**Retry.** Após uma falha, reagendar com intervalos crescentes: **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas**. Falhando a última, a falha é permanente.

**DLQ.** Eventos com falha permanente vão para uma tabela própria, `webhook_dead_letter`, com payload, motivo e data.

**Replay.** O reprocessamento é manual, por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente. Exige role `ADMIN` e registra quem executou ([09:36] Sofia).

### Leitura adotada para "5 tentativas"

A reunião fechou "5 tentativas" e cinco intervalos, e as duas coisas só batem se as cinco forem **retentativas depois do envio inicial**, ou seja, até 6 chamadas HTTP. É a leitura coerente com "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego), já que a soma dos cinco intervalos é de 14h36.

Há um argumento contrário: no resumo final, Larissa falou em "total 5 tentativas" ([09:48] Larissa).

Se forem 5 chamadas no total, o intervalo de 12 horas nunca será usado e a janela cairá para 2h36. Os 6 envios são, portanto, uma **hipótese a confirmar**, pedida no [RFC](../RFC.md#questões-em-aberto).

## Alternativas Consideradas

### Três tentativas

- A favor: libera a fila mais cedo.
- Contra: esgotaria em cerca de 30 minutos, menos do que indisponibilidades já observadas.
- Proposta em [09:16] Bruno e descartada em [09:16] Diego.

### Retry indefinido com backoff

- A favor: nenhum evento é abandonado.
- Contra: se o cliente sumiu, o evento fica pendurado para sempre.
- Descartada em [09:15] Diego.

### Marcar como falho na própria outbox, sem tabela separada

- A favor: uma tabela a menos.
- Contra: mistura a fila de trabalho com o material de diagnóstico.
- Levantada em [09:17] Larissa e descartada em [09:18] Diego.

## Consequências

**Positivas**

- Cobre quedas de várias horas sem intervenção humana.
- A outbox continua sendo só fila, e a DLQ guarda evidência para depuração e replay.

**Negativas**

- Na hipótese adotada, os intervalos somam 14h36. O tempo de processamento e a espera na fila podem adiar o envio e alterar a ordem de chegada.
- Recuperar um evento da DLQ depende de alguém agir. O aviso por e-mail ao cliente foi deixado para outra fase ([09:37] Larissa).

**Trade-off:** aceitamos desistir depois de um teto e exigir ação manual, em troca de uma fila que nunca acumula eventos sem dono.
