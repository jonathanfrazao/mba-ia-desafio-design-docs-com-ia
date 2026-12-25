# ADR-002: Entregar por um worker em processo separado, com polling

## Status

Aceito, na reunião técnica ([09:10] Larissa, para o polling; [09:11] Diego e Larissa, para o processo separado).

## Contexto

Com os eventos na outbox ([ADR-001](ADR-001-outbox-no-mysql.md)), algo precisa lê-los e fazer as chamadas HTTP. Para os clientes, qualquer atraso abaixo de 10 segundos já é "tempo real" ([09:02] Marcos).

O projeto tem hoje uma única entry-point, `src/server.ts`, que sobe a API.

## Decisão

Criar uma segunda entry-point, `src/worker.ts`, executada por `npm run worker`, em processo próprio. Com polling de 2 segundos, ela busca um lote pequeno de eventos pendentes, do mais antigo para o mais novo, e os envia.

- O worker usa a mesma stack e a mesma `DATABASE_URL`, com sua própria instância de `PrismaClient` ([09:30] Bruno).
- Roda **uma única instância**. A ordem de entrega decorre disso: vale por pedido, não globalmente ([09:13] Larissa).

## Alternativas Consideradas

### Worker dentro do processo da API

- A favor: um deploy só.
- Contra: reiniciar a API derruba o worker junto.
- Descartada em [09:11] Diego.

### Trigger no banco para acionar o worker

- A favor: reação imediata.
- Contra: o MySQL não tem equivalente ao `LISTEN/NOTIFY` do Postgres. A trigger só executa SQL, e avisar um processo externo exigiria improviso.
- Descartada em [09:09] Diego.

### Vários workers em paralelo

- A favor: mais vazão, e um cliente lento não atrasa os demais.
- Contra: perde a ordem por pedido, a menos que se particione por `order_id` ou se use lock pessimista.
- Adiada em [09:13] Diego como "problema do futuro".

## Consequências

**Positivas**

- Reiniciar a API não interrompe entregas, e vice-versa.
- Com o worker livre e sem fila acumulada, a espera pelo próximo ciclo é de até cerca de 2 segundos. Processar o lote anterior pode aumentar esse atraso.
- Sem concorrência entre workers, o código dispensa locks.

**Negativas**

- Há mais um processo para implantar e monitorar.
- O worker consulta o banco a cada 2 segundos mesmo sem eventos.
- Com envio sequencial e timeout de 10 segundos ([09:42] Diego), poucos endpoints lentos no mesmo lote já estouram a meta de 10 segundos para os demais clientes. A reunião não tratou disso, e o ponto está em aberto no [RFC](../RFC.md#questões-em-aberto).
- A ordem por pedido vale para o primeiro envio. Se um evento falha e espera retry, o seguinte do mesmo pedido pode chegar antes.

**Trade-off:** aceitamos vazão limitada e uma instância única, em troca de simplicidade e de ordem por pedido no caminho feliz.
