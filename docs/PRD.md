# PRD: Sistema de Webhooks de Notificação de Pedidos

## 1. Resumo e contexto

O OMS passará a avisar sistemas de clientes B2B, por webhook, sempre que o status de um pedido deles mudar. O cliente cadastra uma URL, escolhe os status que interessam e recebe uma chamada assinada a cada mudança.

A feature responde a um pedido formal de três clientes e foi definida em reunião entre produto, engenharia e segurança. A proposta técnica está no [RFC](RFC.md) e a especificação no [FDD](FDD.md).

## 2. Problema e motivação

Atlas Comercial, MaxDistribuição e Nova Cargo precisam saber quando seus pedidos mudam de status. Hoje eles consultam `GET /orders` de tempos em tempos para descobrir se algo mudou. Segundo os próprios clientes, isso deixa a integração lenta e cara.

O risco comercial é concreto: a Atlas indicou que pode migrar para um concorrente se a entrega não ocorrer até o fim do trimestre.

## 3. Público-alvo e cenários de uso

| Público | Necessidade |
| --- | --- |
| Equipe de integração do cliente B2B | Receber mudanças de status sem consultar a API e confiar na origem delas |
| Usuário do OMS que representa o cliente | Cadastrar e manter webhooks |
| Administrador do OMS | Reprocessar entregas que falharam em definitivo |

**Cenários**

1. **Acompanhar a expedição.** Um cliente assina apenas `SHIPPED` e `DELIVERED`. Quando um pedido é enviado, o sistema dele é avisado em segundos. As demais mudanças não geram chamada.
2. **Manutenção planejada.** O sistema do cliente fica duas horas fora do ar. As notificações do período são reenviadas depois, sem ação de ninguém.
3. **Investigar uma falha.** O cliente afirma não ter recebido um aviso. Quem o representa consulta o histórico e vê o que foi enviado e o que o sistema dele respondeu.
4. **Secret vazada.** O cliente encontra a secret em um log próprio, gera outra pela API e tem 24 horas para atualizar os sistemas sem perder notificações.
5. **Falha prolongada.** Esgotadas as retentativas, um administrador recoloca o evento na fila quando o cliente volta.

## 4. Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| OBJ-01 | Notificar em tempo real, na definição dos clientes | Tempo entre a mudança de status e o início do primeiro envio | Abaixo de 10 segundos |
| OBJ-02 | Não perder notificações | Mudanças de status com webhook interessado e sem evento registrado | Zero |
| OBJ-03 | Atender quem pediu | Clientes solicitantes com webhook ativo | 3 de 3: Atlas, MaxDistribuição e Nova Cargo |
| OBJ-04 | Acompanhar o prazo estimado | Entrega em produção | Estimativa de 3 sprints. A Atlas espera a entrega até o fim de novembro |

OBJ-01 e OBJ-04 trazem números ditos na reunião. O prazo de OBJ-04 é estimativa de Larissa, ainda a confirmar com os clientes. Medir OBJ-01 até o início do envio é interpretação deste documento, já que o recebimento depende também do sistema do cliente. As metas de OBJ-02 e OBJ-03 são a forma mensurável que este documento propõe para o que foi pedido.

A redução das consultas a `GET /orders` é um efeito esperado, mas a reunião não trouxe volume atual nem meta. Vale medir a linha de base antes do lançamento.

## 5. Escopo

### Incluso

- Notificação de mudança de status de pedido, do OMS para o cliente.
- Cadastro, listagem, edição e remoção de webhooks por API, com filtro de status.
- Assinatura das mensagens e troca de secret.
- Retentativas automáticas, fila de falhas permanentes e reprocessamento por administrador.
- Histórico das últimas entregas.

### Fora de escopo

| ID | Item | Situação | Motivo |
| --- | --- | --- | --- |
| FE-01 | Aviso por e-mail quando o webhook falha repetidamente | Adiado | Possível próxima fase, depois de medir o impacto |
| FE-02 | Painel visual para o cliente | Descartado nesta entrega | Projeto separado, do time de frontend |
| FE-03 | Limite de taxa de envio por cliente | Adiado | Observar e decidir se virar problema |
| FE-04 | Webhooks de entrada, do cliente para o OMS | Descartado | Os clientes querem receber, não enviar |
| FE-05 | Ordenação global e múltiplos workers | Adiado | Os clientes não pediram ordem global. A equipe adiou a discussão de escala |
| FE-06 | Arquivamento de eventos já entregues | Adiado | Rotina posterior, na ordem de 30 dias |
| FE-07 | Itens do pedido na notificação | Descartado | Inflaria a mensagem; detalhes em `GET /orders/:id` |

## 6. Requisitos funcionais

| ID | Requisito |
| --- | --- |
| FR-01 | Notificar os webhooks interessados quando o status de um pedido do cliente mudar |
| FR-02 | Cadastrar webhook informando cliente, URL e lista de status. A secret é gerada pelo sistema e devolvida na criação |
| FR-03 | Listar os webhooks de um cliente |
| FR-04 | Editar um webhook |
| FR-05 | Remover um webhook. O destino dos eventos pendentes e do histórico está em aberto (questão 11 do [RFC](RFC.md#questões-em-aberto)) |
| FR-06 | Filtrar por status: cada webhook recebe apenas os que escolheu |
| FR-07 | Trocar a secret pela API, mantendo a anterior válida por 24 horas |
| FR-08 | Consultar as últimas 100 entregas de um webhook, com resultado, conteúdo, resposta e tempo de resposta |
| FR-09 | Retentar entregas com falha em intervalos crescentes: 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas. O total de 6 envios é hipótese a confirmar (questão 4 do [RFC](RFC.md#questões-em-aberto)) |
| FR-10 | Guardar em separado as entregas com falha permanente, com conteúdo, motivo e data |
| FR-11 | Permitir que um administrador reprocesse uma falha permanente, registrando quem o fez |
| FR-12 | Enviar em cada notificação: identificador e tipo do evento, data e hora, id e número do pedido, status anterior e novo, cliente e valor total |
| FR-13 | Identificar o evento e o webhook de origem em cada envio, para deduplicação e roteamento pelo cliente |

## 7. Requisitos não funcionais

| ID | Requisito |
| --- | --- |
| NFR-01 | **Latência:** primeiro envio iniciado em menos de 10 segundos após a mudança |
| NFR-02 | **Consistência:** quando há webhook ativo interessado, a mudança de status e o evento são gravados na mesma transação. Sem destinatário, a mudança é confirmada sem criar evento |
| NFR-03 | **Garantia de entrega:** at-least-once. O cliente pode receber repetições e as reconhece pelo identificador do evento. Vale enquanto o webhook estiver cadastrado (questão 11 do [RFC](RFC.md#questões-em-aberto)) |
| NFR-04 | **Autenticidade:** mensagens assinadas com HMAC-SHA256, com secret exclusiva por webhook |
| NFR-05 | **Transporte:** somente URLs `https` |
| NFR-06 | **Tamanho:** mensagens de até 64KB. Acima disso é erro, sem truncar |
| NFR-07 | **Timeout:** 10 segundos por envio |
| NFR-08 | **Isolamento:** a entrega roda em processo separado da API |
| NFR-09 | **Ordenação:** por pedido, enquanto houver um só worker. Não vale entre um evento em retentativa e os seguintes |
| NFR-10 | **Autorização:** reprocessamento exige role `ADMIN`; o CRUD de configuração aceita qualquer usuário autenticado. A mesma regra para consultar o histórico é proposta, sujeita à revisão de isolamento entre clientes |
| NFR-11 | **Padronização:** seguir a estrutura, o tratamento de erros e os logs já usados no projeto |

## 8. Decisões e trade-offs principais

| Decisão | Ganho | Custo aceito | Registro |
| --- | --- | --- | --- |
| Gravar o evento junto com a mudança de status e enviar depois | A captura é atômica e um cliente lento não bloqueia pedidos | Falha ao registrar o evento impede a mudança | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Consultar a fila a cada 2 segundos, com um só worker | Simplicidade e ordem por pedido no primeiro envio, sujeita às limitações de NFR-09 | Vazão limitada | [ADR-002](adrs/ADR-002-worker-separado-em-polling.md) |
| Desistir após um teto de tentativas | As retentativas automáticas têm limite | Recuperação manual depois do teto: 14h36 com 6 envios, na hipótese adotada, ou 2h36 com 5 | [ADR-003](adrs/ADR-003-retry-com-backoff-e-dlq.md) |
| Secret por webhook, com 24 horas de convivência na troca | Vazamento restrito e troca sem interrupção | Secret vazada ainda vale por 24 horas | [ADR-004](adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md) |
| Aceitar repetições em vez de garantir entrega única | Solução simples e padrão de mercado | O cliente precisa deduplicar | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |

## 9. Dependências

| ID | Dependência | Responsável |
| --- | --- | --- |
| DEP-01 | Revisão de segurança do código, com pelo menos 2 dias úteis antes do deploy | Sofia |
| DEP-02 | Documentação no portal do desenvolvedor, com destaque para a deduplicação | Marcos |
| DEP-03 | Confirmação do prazo com os clientes | Marcos |
| DEP-04 | Revisão do design antes do início do código | Larissa, Bruno e Diego |
| DEP-05 | Um segundo processo em produção, com acesso ao mesmo banco | Engenharia |

## 10. Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| R-01 | Perder a Atlas por atraso na entrega | Média | Alto | Três sprints com a revisão de segurança já incluída, e escopo contido |
| R-02 | Um usuário acessar webhooks de outro cliente. O sistema não registra a qual cliente um usuário pertence | Alta | Alto | Não liberar o acesso direto a clientes até definir esse vínculo |
| R-03 | Um cliente com sistema lento atrasar as notificações dos demais | Média | Alto | Medir o atraso desde o primeiro dia; separar as filas se a meta for violada |
| R-04 | Cliente não tratar repetições e processar a mesma mudança duas vezes | Média | Médio | Destaque no portal do desenvolvedor |
| R-05 | Vazamento de secret do lado do cliente | Média | Médio | Secret por webhook e troca pela API |
| R-06 | Pico de mudanças sobrecarregar o sistema do cliente | Baixa | Médio | Acompanhar envios por minuto e reavaliar o limite de taxa |

Probabilidade e impacto são avaliação deste documento. A reunião citou os riscos R-01, R-04, R-05 e R-06, sem classificá-los. R-02 e R-03 surgiram da análise do código e da combinação das decisões.

## 11. Critérios de aceitação

| ID | Critério |
| --- | --- |
| CA-01 | Quando um pedido muda para `SHIPPED`, o envio ao webhook que assina esse status começa em menos de 10 segundos |
| CA-02 | O mesmo webhook não recebe nada quando o pedido muda para `PROCESSING` |
| CA-03 | O cliente confirma a autenticidade da mensagem usando só a secret recebida no cadastro |
| CA-04 | Com o sistema do cliente fora do ar por duas horas, as notificações do período chegam depois, sem intervenção |
| CA-05 | Após a troca da secret, a antiga funciona por 24 horas e depois deixa de funcionar. O que acontece com uma nova troca nesse intervalo está em aberto (questão 6 do [RFC](RFC.md#questões-em-aberto)) |
| CA-06 | O histórico mostra sucesso ou falha, conteúdo, resposta e tempo de cada entrega |
| CA-07 | Um administrador reprocessa uma falha permanente e a ação fica registrada em seu nome. Um operador não consegue |
| CA-08 | Cadastrar uma URL `http` é recusado com erro claro |
| CA-09 | Mudar o status de um pedido continua funcionando com o sistema do cliente fora do ar |

## 12. Estratégia de testes e validação

- **Integração**, com Vitest e Supertest sobre MySQL real, como em `tests/orders.test.ts`: evento gravado com a mudança de status, reversão conjunta em caso de falha, filtro por status, cadastro e permissões.
- **Ponta a ponta**, com um servidor HTTP local no papel do cliente: assinatura, retentativas, timeout, falha permanente e reprocessamento. Os intervalos de retentativa são simulados, não esperados.
- **Regressão:** a suíte atual de pedidos e autenticação deve continuar passando.
- **Segurança:** revisão de Sofia sobre HMAC e geração de secrets antes do deploy.
- **Validação com clientes:** confirmar com os três solicitantes que recebem, verificam a assinatura e deduplicam. Esta etapa é proposta deste documento.

Os critérios técnicos detalhados estão na [seção 12 do FDD](FDD.md#12-critérios-de-aceite-técnicos).
