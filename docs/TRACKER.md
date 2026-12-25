# Tracker de Rastreabilidade

Liga cada item dos documentos à sua origem na reunião (`TRANSCRICAO.md`) ou no código.

**Como ler**

- **ID:** prefixo do documento mais o identificador usado nele. `PRD-FR-01` é o `FR-01` do PRD. Itens sem numeração própria no documento receberam um ID aqui.
- **Localização:** quando a origem é mais de uma fala, elas vêm separadas por ponto e vírgula.
- **Tipo `Proposta`**, ou "proposta" no resumo: detalhe acrescentado na redação, que ninguém disse na reunião. A localização aponta a fala ou o arquivo que o tornou necessário. São os itens a conferir primeiro na revisão.
- **"Interpretação" e "hipótese a confirmar"** no resumo: a reunião tratou do assunto, mas a leitura exata é nossa. Quando só parte do item é acréscimo, o resumo diz qual.
- **Tipo `Questão em aberto`:** depende de decisão do time.
- **Riscos e integrações:** probabilidade e impacto são avaliação da redação. As linhas `Integração` com fonte no código descrevem o encaixe no que já existe, não decisões da reunião.
- **Sem marcação:** dito ou aprovado na reunião, ou observado no código.

São 214 itens. A transcrição fundamenta 185 (86,4%) e o código fundamenta 29 (13,6%).

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| PRD-OBJ-01 | docs/PRD.md | Objetivo | Notificar em menos de 10 segundos; medir até o início do primeiro envio é interpretação | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo | Não perder notificações; a métrica com meta zero é proposta | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-03 | docs/PRD.md | Objetivo | Atender os três clientes solicitantes; webhook ativo em 3 de 3 é meta proposta | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-04 | docs/PRD.md | Objetivo | Entrega em três sprints (estimativa); Atlas espera fim de novembro | TRANSCRICAO | [09:46] Larissa; [09:45] Marcos |
| PRD-CEN-01 | docs/PRD.md | Requisito Funcional | Cenário: assinar só SHIPPED e DELIVERED | TRANSCRICAO | [09:33] Marcos |
| PRD-CEN-02 | docs/PRD.md | Requisito Não Funcional | Cenário: duas horas de manutenção planejada | TRANSCRICAO | [09:16] Diego |
| PRD-CEN-03 | docs/PRD.md | Requisito Funcional | Cenário: investigar falha pelo histórico | TRANSCRICAO | [09:34] Marcos |
| PRD-CEN-04 | docs/PRD.md | Requisito Não Funcional | Cenário: secret vazada em log do cliente | TRANSCRICAO | [09:22] Diego |
| PRD-CEN-05 | docs/PRD.md | Requisito Funcional | Cenário: administrador reprocessa falha prolongada | TRANSCRICAO | [09:18] Diego |
| PRD-FE-01 | docs/PRD.md | Fora de escopo | Aviso por e-mail, adiado | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-02 | docs/PRD.md | Fora de escopo | Painel visual, projeto do frontend | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-03 | docs/PRD.md | Fora de escopo | Limite de taxa de envio, observar | TRANSCRICAO | [09:39] Larissa |
| PRD-FE-04 | docs/PRD.md | Fora de escopo | Webhooks de entrada | TRANSCRICAO | [09:02] Marcos |
| PRD-FE-05 | docs/PRD.md | Fora de escopo | Ordenação global e múltiplos workers | TRANSCRICAO | [09:13] Diego; [09:14] Marcos |
| PRD-FE-06 | docs/PRD.md | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | [09:08] Diego |
| PRD-FE-07 | docs/PRD.md | Fora de escopo | Itens do pedido na notificação | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Notificar webhooks interessados na mudança de status | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Cadastrar webhook, com secret gerada e devolvida | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Editar webhook | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Remover webhook; destino dos eventos pendentes em aberto | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Filtrar por lista de status | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Trocar secret com 24 horas de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Consultar as últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Cinco intervalos. Seis envios são hipótese a confirmar | TRANSCRICAO | [09:17] Diego; [09:17] Larissa; [09:48] Larissa |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Guardar falhas permanentes com conteúdo, motivo e data | TRANSCRICAO | [09:18] Diego |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Reprocessamento por administrador, com registro do autor | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Conteúdo da notificação | TRANSCRICAO | [09:43] Diego |
| PRD-FR-13 | docs/PRD.md | Requisito Funcional | Identificar evento e webhook em cada envio | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência abaixo de 10 segundos, até o início do envio (interpretação) | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Evento e status gravados juntos quando há webhook interessado | TRANSCRICAO | [09:06] Diego; [09:34] Bruno; [09:40] Bruno |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Garantia at-least-once; limite na remoção do webhook em aberto | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | HMAC-SHA256 com secret por webhook | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-05 | docs/PRD.md | Restrição | Somente URLs https | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-06 | docs/PRD.md | Restrição | Limite de 64KB, com erro e sem truncar | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Timeout de 10 segundos | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Entrega em processo separado da API | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-09 | docs/PRD.md | Restrição | Ordem só por pedido e com um worker | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-10 | docs/PRD.md | Requisito Não Funcional | ADMIN no replay e qualquer role autenticada no CRUD. Estender a regra do CRUD ao histórico é proposta | TRANSCRICAO | [09:36] Sofia; [09:36] Marcos; [09:37] Sofia |
| PRD-NFR-11 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões do projeto | TRANSCRICAO | [09:30] Larissa |
| PRD-DEP-01 | docs/PRD.md | Dependência | Dois dias úteis de revisão de segurança | TRANSCRICAO | [09:46] Sofia |
| PRD-DEP-02 | docs/PRD.md | Dependência | Deduplicação documentada no portal | TRANSCRICAO | [09:26] Marcos |
| PRD-DEP-03 | docs/PRD.md | Dependência | Confirmar prazo com os clientes | TRANSCRICAO | [09:47] Marcos |
| PRD-DEP-04 | docs/PRD.md | Dependência | Sessão de revisão do design antes de codar | TRANSCRICAO | [09:50] Larissa |
| PRD-DEP-05 | docs/PRD.md | Dependência | Segundo processo em produção, mesmo banco | TRANSCRICAO | [09:11] Diego |
| PRD-R-01 | docs/PRD.md | Risco | Perder a Atlas por atraso | TRANSCRICAO | [09:00] Marcos |
| PRD-R-02 | docs/PRD.md | Risco | Acesso a webhooks de outro cliente; usuário sem vínculo com cliente | CODIGO | `prisma/schema.prisma` |
| PRD-R-03 | docs/PRD.md | Risco | Cliente lento atrasa os demais (proposta, deriva de envio sequencial e timeout) | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| PRD-R-04 | docs/PRD.md | Risco | Cliente não trata repetições | TRANSCRICAO | [09:25] Sofia |
| PRD-R-05 | docs/PRD.md | Risco | Vazamento de secret no cliente | TRANSCRICAO | [09:22] Diego |
| PRD-R-06 | docs/PRD.md | Risco | Pico de mudanças sobrecarrega o cliente | TRANSCRICAO | [09:38] Diego |
| PRD-CA-01 | docs/PRD.md | Critério de aceite | Envio começa em menos de 10 segundos (marco: interpretação) | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | docs/PRD.md | Critério de aceite | Status não assinado não gera notificação | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-03 | docs/PRD.md | Critério de aceite | Cliente confirma autenticidade com a secret | TRANSCRICAO | [09:20] Sofia |
| PRD-CA-04 | docs/PRD.md | Critério de aceite | Cenário proposto de recuperação automática após manutenção de duas horas | TRANSCRICAO | [09:16] Diego; [09:17] Diego |
| PRD-CA-05 | docs/PRD.md | Critério de aceite | Secret antiga vale por 24 horas; nova troca no intervalo em aberto | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-06 | docs/PRD.md | Critério de aceite | Histórico com resultado, conteúdo, resposta e tempo | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-07 | docs/PRD.md | Critério de aceite | Replay só por administrador, com autoria | TRANSCRICAO | [09:36] Sofia |
| PRD-CA-08 | docs/PRD.md | Critério de aceite | URL http recusada | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-09 | docs/PRD.md | Critério de aceite | Pedidos funcionam com o cliente fora do ar | TRANSCRICAO | [09:04] Bruno |
| PRD-TESTE-01 | docs/PRD.md | Critério de aceite | Testes de integração com Vitest, Supertest e MySQL (proposta) | CODIGO | `tests/orders.test.ts` |
| PRD-TESTE-02 | docs/PRD.md | Critério de aceite | Testes ponta a ponta da entrega | TRANSCRICAO | [09:46] Larissa |
| PRD-TESTE-03 | docs/PRD.md | Critério de aceite | Regressão de autenticação e pedidos (proposta, ver também PRD-TESTE-01) | CODIGO | `tests/auth.test.ts` |
| PRD-TESTE-04 | docs/PRD.md | Critério de aceite | Revisão de segurança antes do deploy | TRANSCRICAO | [09:46] Sofia |
| PRD-TESTE-05 | docs/PRD.md | Proposta | Validar recebimento, assinatura e deduplicação com os três clientes | TRANSCRICAO | [09:00] Marcos; [09:20] Sofia; [09:26] Larissa |
| RFC-PROP-01 | docs/RFC.md | Decisão | Captura na outbox dentro da transação | TRANSCRICAO | [09:06] Diego |
| RFC-PROP-02 | docs/RFC.md | Decisão | Entrega por worker único, polling de 2 segundos | TRANSCRICAO | [09:09] Diego; [09:12] Diego |
| RFC-PROP-03 | docs/RFC.md | Decisão | Retry e DLQ com replay | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| RFC-PROP-04 | docs/RFC.md | Decisão | HTTPS, assinatura e rotação de secret | TRANSCRICAO | [09:22] Sofia; [09:23] Sofia |
| RFC-PROP-05 | docs/RFC.md | Decisão | API de autosserviço | TRANSCRICAO | [09:33] Bruno; [09:34] Marcos |
| RFC-ALT-01 | docs/RFC.md | Alternativa descartada | Chamada síncrona no service de pedidos | TRANSCRICAO | [09:04] Bruno; [09:06] Diego |
| RFC-ALT-02 | docs/RFC.md | Alternativa descartada | Redis Streams | TRANSCRICAO | [09:07] Larissa; [09:07] Diego |
| RFC-ALT-03 | docs/RFC.md | Alternativa descartada | Trigger no banco | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | docs/RFC.md | Alternativa descartada | Worker dentro da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| RFC-QA-01 | docs/RFC.md | Questão em aberto | Isolamento entre clientes; User sem vínculo com Customer | CODIGO | `prisma/schema.prisma` |
| RFC-QA-02 | docs/RFC.md | Questão em aberto | Endpoint lento atrasa os demais (proposta, deriva do worker único) | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em aberto | URL para a rede interna (proposta, vai além da exigência de https) | TRANSCRICAO | [09:23] Sofia |
| RFC-QA-04 | docs/RFC.md | Questão em aberto | Contagem: 5 ou 6 envios; intervalos frente a "total 5 tentativas" | TRANSCRICAO | [09:17] Diego; [09:48] Larissa |
| RFC-QA-05 | docs/RFC.md | Questão em aberto | Secret em repouso e formato na rotação (não discutidos; formato é proposta) | TRANSCRICAO | [09:21] Sofia; [09:46] Sofia |
| RFC-QA-06 | docs/RFC.md | Questão em aberto | Nova rotação antes de 24 horas (proposta de recusar) | TRANSCRICAO | [09:21] Sofia |
| RFC-QA-07 | docs/RFC.md | Questão em aberto | Rate limiting de saída | TRANSCRICAO | [09:38] Diego; [09:39] Larissa |
| RFC-QA-08 | docs/RFC.md | Questão em aberto | Aviso por e-mail | TRANSCRICAO | [09:37] Marcos; [09:37] Larissa |
| RFC-QA-09 | docs/RFC.md | Questão em aberto | Mais de um worker | TRANSCRICAO | [09:13] Bruno; [09:13] Diego |
| RFC-QA-10 | docs/RFC.md | Questão em aberto | Restrição de role no CRUD | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-11 | docs/RFC.md | Questão em aberto | Remoção de webhook com eventos pendentes (não discutida; cascata é proposta) | TRANSCRICAO | [09:33] Bruno; [09:18] Diego |
| RFC-IMP-01 | docs/RFC.md | Restrição | Falha na outbox impede a mudança de status | TRANSCRICAO | [09:40] Bruno |
| RFC-RISCO-01 | docs/RFC.md | Risco | Endpoint lento viola a meta de latência (proposta) | TRANSCRICAO | [09:42] Diego; [09:02] Marcos |
| RFC-RISCO-02 | docs/RFC.md | Risco | Acesso cruzado entre clientes | CODIGO | `src/middlewares/auth.middleware.ts` |
| RFC-RISCO-03 | docs/RFC.md | Risco | Cliente ignora duplicatas | TRANSCRICAO | [09:24] Diego; [09:26] Marcos |
| RFC-RISCO-04 | docs/RFC.md | Risco | Evento fora de ordem após retry (proposta, deriva de retry e ordenação) | TRANSCRICAO | [09:12] Diego; [09:15] Diego |
| RFC-PRAZO-01 | docs/RFC.md | Restrição | Três sprints com revisão de segurança | TRANSCRICAO | [09:47] Larissa |
| FDD-OT-01 | docs/FDD.md | Objetivo | Nenhuma mudança com webhook interessado sem evento | TRANSCRICAO | [09:34] Bruno; [09:40] Bruno |
| FDD-OT-02 | docs/FDD.md | Objetivo | Primeiro envio em menos de 10 segundos (marco: interpretação) | TRANSCRICAO | [09:02] Marcos |
| FDD-OT-03 | docs/FDD.md | Objetivo | Nenhum HTTP dentro da transação | TRANSCRICAO | [09:04] Bruno |
| FDD-OT-04 | docs/FDD.md | Objetivo | Falha termina em entrega ou DLQ, enquanto o webhook estiver cadastrado (ressalva proposta) | TRANSCRICAO | [09:15] Diego |
| FDD-OT-05 | docs/FDD.md | Objetivo | Corpo verificável por HMAC | TRANSCRICAO | [09:20] Sofia |
| FDD-OT-06 | docs/FDD.md | Objetivo | Reuso dos padrões existentes. Evitar novas dependências é proposta | TRANSCRICAO | [09:29] Bruno; [09:30] Larissa |
| FDD-ESC-01 | docs/FDD.md | Restrição | A máquina de estados não tem transição de destino PENDING | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-ESC-02 | docs/FDD.md | Restrição | A criação grava PENDING diretamente, sem passar por changeStatus | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-01 | docs/FDD.md | Decisão | Tabela de configuração: url, secret, cliente, ativo | TRANSCRICAO | [09:21] Bruno |
| FDD-DADOS-02 | docs/FDD.md | Decisão | Tabela webhook_outbox com status e índices | TRANSCRICAO | [09:06] Diego; [09:08] Diego |
| FDD-DADOS-03 | docs/FDD.md | Decisão | Tabela webhook_dead_letter | TRANSCRICAO | [09:18] Diego |
| FDD-DADOS-04 | docs/FDD.md | Proposta | Tabela de entregas, para sustentar o histórico pedido | TRANSCRICAO | [09:34] Marcos |
| FDD-DADOS-05 | docs/FDD.md | Decisão | Chaves UUID | TRANSCRICAO | [09:51] Larissa |
| FDD-DADOS-06 | docs/FDD.md | Proposta | Uma linha de outbox por webhook de destino | TRANSCRICAO | [09:33] Bruno |
| FDD-DADOS-07 | docs/FDD.md | Proposta | orderId sem FK, pois pedidos podem ser excluídos | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-DADOS-08 | docs/FDD.md | Proposta | Cascade a partir de Customer, pois erro de FK vira 500 | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-DADOS-09 | docs/FDD.md | Proposta | id da outbox é o event_id | TRANSCRICAO | [09:25] Diego |
| FDD-DADOS-10 | docs/FDD.md | Proposta | Remover webhook apaga em cascata pendentes, histórico e DLQ (a confirmar) | TRANSCRICAO | [09:33] Bruno |
| FDD-FLUXO-01 | docs/FDD.md | Decisão | publishWebhookEvent com o tx da transação | TRANSCRICAO | [09:41] Bruno |
| FDD-FLUXO-02 | docs/FDD.md | Decisão | Filtro por status na inserção | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-03 | docs/FDD.md | Decisão | Payload gravado pronto | TRANSCRICAO | [09:52] Larissa |
| FDD-FLUXO-04 | docs/FDD.md | Decisão | Lote pequeno, dos mais antigos primeiro, a cada 2 segundos | TRANSCRICAO | [09:08] Diego; [09:09] Diego |
| FDD-FLUXO-05 | docs/FDD.md | Proposta | Limite de 64KB verificado no worker, não na transação | TRANSCRICAO | [09:23] Sofia; [09:40] Bruno |
| FDD-FLUXO-06 | docs/FDD.md | Proposta | PROCESSING volta a PENDING no início de cada ciclo, com espera de 1 minuto | TRANSCRICAO | [09:08] Diego; [09:24] Diego |
| FDD-FLUXO-07 | docs/FDD.md | Proposta | Não seguir redirecionamentos, para manter https | TRANSCRICAO | [09:23] Sofia |
| FDD-FLUXO-08 | docs/FDD.md | Decisão | Retry em cinco intervalos; total de 6 envios é hipótese a confirmar | TRANSCRICAO | [09:17] Diego; [09:17] Larissa |
| FDD-FLUXO-09 | docs/FDD.md | Decisão | Replay manual devolve o evento à fila. Manter o event_id é proposta | TRANSCRICAO | [09:18] Diego; [09:25] Diego |
| FDD-FLUXO-10 | docs/FDD.md | Proposta | Webhook desativado: eventos já gravados seguem | TRANSCRICAO | [09:34] Bruno |
| FDD-FLUXO-11 | docs/FDD.md | Proposta | Replay com atualização condicional, para não reenfileirar duas vezes | TRANSCRICAO | [09:18] Diego; [09:36] Sofia |
| FDD-FLUXO-12 | docs/FDD.md | Proposta | Tratar 2xx como sucesso e registrar o resultado no histórico | TRANSCRICAO | [09:34] Marcos; [09:42] Diego |
| FDD-FLUXO-13 | docs/FDD.md | Proposta | Aguardar 2 segundos depois do lote, sem garantia de consulta a cada 2 segundos sob carga | TRANSCRICAO | [09:09] Diego; [09:12] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato | POST /webhooks, com customerId no corpo (caminho proposto) | TRANSCRICAO | [09:31] Marcos; [09:32] Larissa |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato | GET /webhooks por cliente (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato | PATCH /webhooks/:id (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato | DELETE /webhooks/:id (caminho proposto) | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato | POST /webhooks/:id/rotate-secret (caminho proposto) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato | GET /webhooks/:id/deliveries | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato | POST /admin/webhooks/dead-letter/:id/replay | TRANSCRICAO | [09:35] Diego; [09:36] Larissa |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato | Headers do envio ao cliente | TRANSCRICAO | [09:44] Diego; [09:44] Sofia |
| FDD-CONTRATO-09 | docs/FDD.md | Contrato | Corpo do evento order.status_changed | TRANSCRICAO | [09:43] Diego |
| FDD-CONTRATO-10 | docs/FDD.md | Contrato | Prefixo /api/v1 | CODIGO | `src/app.ts` |
| FDD-CONTRATO-11 | docs/FDD.md | Contrato | Paginação da listagem (proposta) | CODIGO | `src/shared/http/response.ts` |
| FDD-CONTRATO-12 | docs/FDD.md | Proposta | Duas assinaturas no header durante a rotação | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-13 | docs/FDD.md | Proposta | Limitar a resposta armazenada aos primeiros 4.096 caracteres | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-14 | docs/FDD.md | Proposta | Aplicar ao histórico a mesma permissão do CRUD, sujeita à revisão do isolamento | TRANSCRICAO | [09:34] Marcos; [09:36] Marcos; [09:37] Sofia |
| FDD-ERRO-01 | docs/FDD.md | Contrato | WEBHOOK_NOT_FOUND | TRANSCRICAO | [09:28] Bruno |
| FDD-ERRO-02 | docs/FDD.md | Contrato | WEBHOOK_INVALID_URL | TRANSCRICAO | [09:28] Bruno; [09:23] Sofia |
| FDD-ERRO-03 | docs/FDD.md | Contrato | WEBHOOK_SECRET_REQUIRED citado como exemplo. Não enviar e registrar na DLQ é proposta | TRANSCRICAO | [09:28] Bruno; [09:22] Sofia; [09:18] Diego |
| FDD-ERRO-04 | docs/FDD.md | Proposta | WEBHOOK_DEAD_LETTER_NOT_FOUND | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-05 | docs/FDD.md | Proposta | WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED | TRANSCRICAO | [09:29] Larissa |
| FDD-ERRO-06 | docs/FDD.md | Proposta | WEBHOOK_DELIVERY_TIMEOUT | TRANSCRICAO | [09:42] Diego |
| FDD-ERRO-07 | docs/FDD.md | Proposta | WEBHOOK_DELIVERY_UNREACHABLE | TRANSCRICAO | [09:14] Larissa |
| FDD-ERRO-08 | docs/FDD.md | Proposta | WEBHOOK_DELIVERY_REJECTED para resposta fora de 2xx (convenção proposta) | TRANSCRICAO | [09:29] Larissa; [09:34] Marcos |
| FDD-ERRO-09 | docs/FDD.md | Proposta | WEBHOOK_PAYLOAD_TOO_LARGE | TRANSCRICAO | [09:24] Larissa |
| FDD-ERRO-10 | docs/FDD.md | Proposta | WEBHOOK_ROTATION_IN_PROGRESS, para preservar as 24 horas | TRANSCRICAO | [09:21] Sofia; [09:22] Sofia |
| FDD-RES-01 | docs/FDD.md | Requisito Não Funcional | Timeout de 10 segundos por envio | TRANSCRICAO | [09:42] Diego |
| FDD-RES-02 | docs/FDD.md | Proposta | Encerrar a instância antiga do worker antes da nova | TRANSCRICAO | [09:12] Diego |
| FDD-RES-03 | docs/FDD.md | Proposta | Desligamento gracioso, no modelo da API | CODIGO | `src/server.ts` |
| FDD-RES-04 | docs/FDD.md | Proposta | Após erro no ciclo, registrar a falha e continuar no ciclo seguinte | TRANSCRICAO | [09:09] Diego; [09:29] Bruno |
| FDD-OBS-01 | docs/FDD.md | Requisito Não Funcional | Logs estruturados com Pino | TRANSCRICAO | [09:29] Bruno |
| FDD-OBS-02 | docs/FDD.md | Proposta | Métricas a partir de logs e tabelas do módulo | TRANSCRICAO | [09:39] Diego |
| FDD-OBS-03 | docs/FDD.md | Proposta | event_id como correlação e ligação com http_request | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-OBS-04 | docs/FDD.md | Requisito Não Funcional | Log de quem executou o replay | TRANSCRICAO | [09:36] Sofia |
| FDD-OBS-05 | docs/FDD.md | Proposta | Atraso medido até o início do envio (interpretação dos 10 segundos) | TRANSCRICAO | [09:02] Marcos |
| FDD-OBS-06 | docs/FDD.md | Proposta | Monitorar a fila vencida e os eventos sem primeiro envio | TRANSCRICAO | [09:02] Marcos; [09:09] Diego |
| FDD-OBS-07 | docs/FDD.md | Proposta | Medir sucesso e duração por webhook, volume por minuto e entradas na DLQ | TRANSCRICAO | [09:34] Marcos; [09:38] Diego; [09:18] Diego |
| FDD-OBS-08 | docs/FDD.md | Proposta | Logs do ciclo do worker, sucesso, reagendamento, falha permanente e erro de lote | TRANSCRICAO | [09:29] Bruno; [09:15] Diego |
| FDD-INT-01 | docs/FDD.md | Integração | Chamada em changeStatus, após gravar o histórico | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-02 | docs/FDD.md | Integração | Novas classes de erro; NotFoundError fixa o código | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-03 | docs/FDD.md | Integração | Schema lança erro de domínio, pois validate gera VALIDATION_ERROR | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-04 | docs/FDD.md | Integração | authenticate e requireRole reutilizados | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-05 | docs/FDD.md | Integração | Novas rotas no roteador principal | CODIGO | `src/routes/index.ts` |
| FDD-INT-06 | docs/FDD.md | Integração | Mascarar secret e previousSecret nos logs (proposta) | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-07 | docs/FDD.md | Integração | src/worker.ts e npm run worker (a criar) | TRANSCRICAO | [09:11] Larissa |
| FDD-INT-08 | docs/FDD.md | Integração | Instância própria de PrismaClient por processo | CODIGO | `src/config/database.ts` |
| FDD-INT-09 | docs/FDD.md | Integração | Worker carrega env.ts, que exige JWT_SECRET | CODIGO | `src/config/env.ts` |
| FDD-INT-10 | docs/FDD.md | Integração | Módulo em src/modules/webhooks (a criar) | TRANSCRICAO | [09:27] Bruno; [09:28] Bruno |
| FDD-DEP-01 | docs/FDD.md | Dependência | Node.js 20 ou superior | CODIGO | `package.json` |
| FDD-DEP-02 | docs/FDD.md | Dependência | MySQL 8.0 | CODIGO | `docker-compose.yml` |
| FDD-DEP-03 | docs/FDD.md | Dependência | Revisão de segurança pelo menos dois dias úteis antes do deploy | TRANSCRICAO | [09:46] Sofia |
| FDD-DEP-04 | docs/FDD.md | Proposta | Aplicar a migration antes da API e iniciar o worker em seguida | TRANSCRICAO | [09:40] Bruno; [09:11] Diego |
| FDD-CT-01 | docs/FDD.md | Critério de aceite | Uma linha por webhook ativo interessado (proposta de modelagem) | TRANSCRICAO | [09:33] Marcos; [09:34] Bruno |
| FDD-CT-02 | docs/FDD.md | Critério de aceite | Sem interessado, nenhuma linha | TRANSCRICAO | [09:34] Bruno |
| FDD-CT-03 | docs/FDD.md | Critério de aceite | Falha na outbox reverte tudo | TRANSCRICAO | [09:40] Bruno |
| FDD-CT-04 | docs/FDD.md | Critério de aceite | HMAC confere com o corpo recebido | TRANSCRICAO | [09:20] Sofia |
| FDD-CT-05 | docs/FDD.md | Critério de aceite | Duas secrets válidas por 24 horas; 409 em nova rotação é proposta | TRANSCRICAO | [09:21] Sofia |
| FDD-CT-06 | docs/FDD.md | Critério de aceite | Seis envios com resposta 503 e depois DLQ (hipótese a confirmar) | TRANSCRICAO | [09:17] Diego; [09:48] Larissa |
| FDD-CT-07 | docs/FDD.md | Critério de aceite | Interrupção em 10 segundos | TRANSCRICAO | [09:42] Diego |
| FDD-CT-08 | docs/FDD.md | Critério de aceite | Acima de 64KB, erro sem envio. DLQ sem retry é proposta | TRANSCRICAO | [09:23] Sofia; [09:24] Larissa |
| FDD-CT-09 | docs/FDD.md | Critério de aceite | Replay com autoria e ADMIN. Preservar o event_id e devolver 409 para concorrentes são propostas | TRANSCRICAO | [09:18] Diego; [09:25] Diego; [09:36] Sofia; [09:36] Larissa |
| FDD-CT-10 | docs/FDD.md | Critério de aceite | URL http responde WEBHOOK_INVALID_URL | TRANSCRICAO | [09:23] Sofia; [09:28] Bruno |
| FDD-CT-11 | docs/FDD.md | Critério de aceite | Nenhum evento preso em PROCESSING (proposta) | TRANSCRICAO | [09:24] Diego |
| FDD-CT-12 | docs/FDD.md | Critério de aceite | Secret devolvida na criação (reunião) e na rotação; sem exposição em listagens, edições, histórico ou logs (proposta) | TRANSCRICAO | [09:31] Marcos; [09:21] Sofia; [09:22] Diego |
| FDD-CT-13 | docs/FDD.md | Critério de aceite | Regressão de pedidos como critério proposto, ver também FDD-CT-13-AUTH | CODIGO | `tests/orders.test.ts` |
| FDD-CT-13-AUTH | docs/FDD.md | Proposta | Regressão de autenticação como parte do CT-13 | CODIGO | `tests/auth.test.ts` |
| FDD-RISCO-01 | docs/FDD.md | Risco | Acesso cruzado por falta de vínculo User e Customer | CODIGO | `prisma/schema.prisma` |
| FDD-RISCO-02 | docs/FDD.md | Risco | Endpoints lentos bloqueiam a fila (proposta) | TRANSCRICAO | [09:12] Diego; [09:42] Diego |
| FDD-RISCO-02-MIT | docs/FDD.md | Proposta | Particionar por webhook se endpoints lentos violarem a meta; a reunião citou order_id só para escalar | TRANSCRICAO | [09:13] Diego; [09:42] Diego |
| FDD-RISCO-03 | docs/FDD.md | Risco | URL para a rede interna (proposta) | TRANSCRICAO | [09:23] Sofia |
| FDD-RISCO-04 | docs/FDD.md | Risco | Erro na outbox impede mudança de status | TRANSCRICAO | [09:40] Bruno |
| FDD-RISCO-05 | docs/FDD.md | Risco | Vazamento do banco expõe secrets (proposta) | TRANSCRICAO | [09:21] Bruno |
| FDD-RISCO-06 | docs/FDD.md | Risco | Evento em retry chega fora de ordem (proposta) | TRANSCRICAO | [09:12] Diego |
| FDD-RISCO-07 | docs/FDD.md | Risco | Crescimento da outbox | TRANSCRICAO | [09:07] Bruno; [09:08] Diego |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Outbox no MySQL, na mesma transação | TRANSCRICAO | [09:06] Diego; [09:08] Larissa |
| ADR-001-TO | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Disponibilidade da mudança de status acoplada à outbox | TRANSCRICAO | [09:40] Bruno |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker separado, polling de 2 segundos | TRANSCRICAO | [09:10] Larissa; [09:11] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa descartada | Vários workers em paralelo, adiado | TRANSCRICAO | [09:13] Diego |
| ADR-002-CTX | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Única entry-point atual do projeto | CODIGO | `src/server.ts` |
| ADR-003 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Decisão | Retry com backoff e DLQ em tabela própria | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Três tentativas | TRANSCRICAO | [09:16] Bruno; [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-03 | docs/adrs/ADR-003-retry-com-backoff-e-dlq.md | Alternativa descartada | Marcar falha na própria outbox | TRANSCRICAO | [09:17] Larissa; [09:18] Diego |
| ADR-004 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Decisão | HMAC-SHA256, secret por endpoint e rotação | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Alternativa descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TO | docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md | Trade-off | Secret recuperável, ao contrário das senhas com hash | CODIGO | `src/modules/auth/auth.service.ts` |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Decisão | At-least-once com X-Event-Id | TRANSCRICAO | [09:25] Diego; [09:26] Larissa |
| ADR-005-TO | docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md | Trade-off | Deduplicação passa ao cliente | TRANSCRICAO | [09:25] Sofia |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Decisão | Reuso máximo dos padrões existentes | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Alternativa descartada | Injetar repository no OrderService | TRANSCRICAO | [09:41] Bruno; [09:41] Diego |
| ADR-006-CTX | docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md | Integração | Estrutura de módulo tomada como modelo | CODIGO | `src/modules/customers/customer.routes.ts` |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Snapshot do payload na inserção | TRANSCRICAO | [09:52] Larissa; [09:52] Bruno |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa descartada | Renderizar no envio | TRANSCRICAO | [09:51] Bruno; [09:52] Larissa |
