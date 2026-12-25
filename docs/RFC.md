# RFC: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
| --- | --- |
| Autor | Jonathan Frazão, a partir da reunião técnica conduzida por Larissa |
| Status | Em revisão |
| Data | 2026-12-21 (redação; a transcrição registra a reunião só como "quinta-feira, 09:00") |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (time de Pedidos), Diego (time de Plataforma), Sofia (Segurança) |

## Resumo executivo (TL;DR)

Propomos avisar clientes B2B por webhook sempre que o status de um pedido deles mudar. O evento é gravado em uma outbox no MySQL, na mesma transação da mudança de status. Um worker em processo separado aguarda 2 segundos entre ciclos de leitura da outbox e faz a chamada HTTPS assinada com HMAC-SHA256.

Falhas são retentadas em intervalos crescentes e depois vão para uma DLQ com replay manual. Trabalhamos com 6 envios em quase 15 horas, **hipótese a confirmar** na questão 4. A garantia é at-least-once. Não há infraestrutura nova, e a estimativa é de três sprints.

As decisões centrais estão fechadas. **Pedimos aos revisores atenção às [questões em aberto](#questões-em-aberto)**, principalmente às três primeiras.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para ser notificadas em tempo real. Hoje consultam `GET /orders` de tempos em tempos, o que deixa a integração lenta e cara. A Atlas sinalizou que pode migrar para um concorrente se isso não sair até o fim do trimestre. Para os três, qualquer atraso abaixo de 10 segundos já é tempo real.

O OMS não tem hoje nenhum mecanismo de evento, fila ou notificação externa. O ponto de partida é favorável: toda mudança de status depois da criação do pedido passa por um único método transacional, `OrderService.changeStatus`.

## Proposta técnica

```mermaid
flowchart LR
  subgraph API["Processo da API"]
    A[changeStatus] -->|mesma transação| O[(webhook_outbox)]
    C[CRUD de webhooks] --> E[(configuração)]
    R[Replay, role ADMIN] --> O
  end
  subgraph W["Processo do worker"]
    P[Polling de 2s] --> S[Assina e envia]
  end
  O --> P
  S -->|HTTPS| X[Endpoint do cliente]
  S -->|falha temporária: reagenda| O
  S -->|falha permanente| D[(webhook_dead_letter)]
  D --> R
```

1. **Captura.** `changeStatus` grava o evento na outbox antes de confirmar a transação. Só há gravação para webhooks ativos do cliente que assinam aquele status. O payload é gravado pronto, como retrato do momento.
2. **Entrega.** Um worker de instância única envia os eventos do mais antigo para o mais novo, com timeout de 10 segundos.
3. **Falha.** Na hipótese de seis envios (questão 4), os intervalos são 1m, 5m, 30m, 2h e 12h. Esgotadas as tentativas, o evento vai para a DLQ, de onde um administrador pode recolocá-lo na fila.
4. **Segurança.** URL sempre `https`, corpo assinado com uma secret por endpoint, e rotação com 24 horas de convivência entre as secrets.
5. **Autosserviço.** API para cadastrar, listar, editar e remover webhooks, trocar a secret e consultar as últimas 100 entregas.

O módulo segue os padrões do projeto. Fluxos, contratos, modelo de dados e erros estão no [FDD](FDD.md).

## Alternativas consideradas

| Alternativa | O que oferecia | Por que foi descartada |
| --- | --- | --- |
| Chamada HTTP síncrona em `changeStatus` | Nenhuma peça nova | Cliente lento travaria a transação, e cliente fora do ar forçaria rollback da mudança de status |
| Redis Streams | Consumo reativo | Mais infraestrutura para um time pequeno operar |
| Trigger no banco em vez de polling | Reação imediata | O MySQL não notifica processos externos, e a equipe aceitou o polling de 2 segundos. O atraso sob carga continua em avaliação |
| Worker dentro da API | Um deploy só | Reiniciar a API derrubaria as entregas |
| Garantia exactly-once | Cliente sem lógica de deduplicação | Exige coordenação dos dois lados, com complexidade desproporcional |

Contexto e consequências de cada escolha estão nos ADRs.

## Questões em aberto

### Precisam de resposta antes da implementação

Surgiram ao confrontar a transcrição com o código. A reunião não chegou a tratá-las, exceto o número de tentativas, que ficou ambíguo.

1. **Isolamento entre clientes** (Sofia, Marcos). Marcos disse que há usuários que representam o cliente, mas `User` não tem vínculo com `Customer` no schema. Com "qualquer role autenticada" no CRUD, um usuário pode ler ou alterar webhooks de outro cliente. *Proposta: não expor a clientes externos até haver esse vínculo.*
2. **Endpoint lento atrasa os demais** (Diego). Com envio sequencial, um único timeout consome os 10 segundos da meta. *Proposta: começar sequencial, medir o atraso da fila e particionar se a meta for violada.*
3. **URL apontando para a rede interna** (Sofia). Exigir `https` não impede o cadastro de um endereço interno. *Proposta: decidir na revisão de segurança se destinos privados serão bloqueados.*
4. **Contagem das tentativas** (Diego, Larissa). Os cinco intervalos e as "quase 15 horas" de Diego pedem 6 envios (14h36). O resumo de Larissa fala em "total 5 tentativas", que dariam 2h36. *Proposta: 6 envios, até a confirmação.*
5. **Secret em repouso e formato da assinatura na rotação** (Sofia). O HMAC exige secret recuperável, e a convivência de 24 horas pede um formato definido. *Proposta: duas assinaturas no mesmo header; a cifragem em repouso fica para a revisão.*
6. **Nova rotação antes de 24 horas** (Sofia). Guardamos só uma secret anterior, e uma segunda troca encurtaria a validade prometida à primeira. *Proposta: recusar com 409 até o fim da janela. O contra é não poder trocar de novo se a secret nova vazar.*

### Adiadas na reunião

7. **Rate limiting de saída.** Um cliente com 50 pedidos mudando em um minuto recebe 50 chamadas. Ficou como "observar e decidir depois".
8. **Aviso por e-mail** quando um webhook falha repetidamente. Possível próxima fase, depois de medir o impacto.
9. **Mais de um worker.** Exigirá particionar por `order_id` ou usar lock pessimista para manter a ordem.
10. **Restrição de role no CRUD.** Aberto a qualquer role "por enquanto".

### Identificada na revisão dos documentos

Também precisa de resposta antes da implementação.

11. **Remoção de webhook com eventos pendentes** (Larissa, Diego, Marcos). A reunião pediu o `DELETE`, sem dizer o que acontece com eventos pendentes, histórico e DLQ. O FDD propõe apagar tudo em cascata. Isso abre uma exceção à garantia de entrega e elimina a evidência guardada para depuração. *A confirmar: a exclusão em cascata é aceitável?*

## Impacto e riscos

**No sistema atual.** A única alteração em fluxo existente é em `changeStatus`, que consulta os webhooks ativos e só grava na outbox se houver destinatário interessado. Uma falha ao gravar na outbox passa a impedir a mudança de status, por decisão. Na operação, entra um segundo processo para implantar e monitorar.

| Risco | Efeito | Resposta |
| --- | --- | --- |
| Endpoint lento atrasa a fila | Meta de 10 segundos violada para outros clientes | Métrica de atraso; questão 2 |
| Acesso cruzado entre clientes | Exposição de dados de pedidos | Questão 1, bloqueante para acesso externo |
| Cliente ignora duplicatas | Processamento repetido do lado dele | Destaque no portal do desenvolvedor |
| Evento fora de ordem após retry | Cliente regride o status do pedido | Orientar o uso de `timestamp` e `from_status` |

**Prazo estimado.** Três sprints, com pelo menos dois dias úteis de revisão de segurança antes do deploy. A Atlas espera a entrega para o fim de novembro.

## Decisões relacionadas

- [ADR-001: Outbox no MySQL](adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker separado em polling](adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Retry com backoff e DLQ](adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: At-least-once com `X-Event-Id`](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões do projeto](adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção](adrs/ADR-007-snapshot-do-payload-na-insercao.md)
