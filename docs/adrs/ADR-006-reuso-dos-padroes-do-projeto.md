# ADR-006: Construir webhooks com os padrões existentes do projeto

## Status

Aceito, na reunião técnica ([09:30] Larissa).

## Contexto

A base tem convenções consistentes, e o time quer que webhooks seja "um módulo igual aos outros":

| Padrão | Onde está |
| --- | --- |
| Módulo com controller, service, repository, routes e schemas | `src/modules/customers/`, `src/modules/orders/` |
| Erros de domínio com `statusCode` e `errorCode` | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` |
| Tratamento central de `AppError`, Zod e Prisma | `src/middlewares/error.middleware.ts` |
| Validação de entrada com Zod | `src/middlewares/validate.middleware.ts` |
| Autenticação e autorização por role | `src/middlewares/auth.middleware.ts` |
| Logger Pino | `src/shared/logger/index.ts` |
| Identificadores UUID | `prisma/schema.prisma` |

## Decisão

Criar `src/modules/webhooks/` com a mesma estrutura e reutilizar esses componentes, sem biblioteca nova de log, erro ou validação. Códigos de erro do módulo usam o prefixo `WEBHOOK_` ([09:29] Larissa). O replay da DLQ reaproveita `requireRole('ADMIN')` ([09:36] Larissa). As novas tabelas usam UUID ([09:51] Larissa).

## Alternativas Consideradas

### Injetar o repository de webhooks no `OrderService`

- A favor: segue a injeção por construtor usada em `src/app.ts`.
- Contra: acopla pedidos ao módulo inteiro, quando basta uma função que receba a transação.
- Levantada em [09:41] Bruno e preterida em [09:41] Diego.

### Serviço separado, com stack própria

- A favor: isolamento total de deploy e de falhas.
- Contra: duplicaria padrões e quebraria a transação única exigida pelo [ADR-001](ADR-001-outbox-no-mysql.md).
- Alternativa plausível, não debatida.

## Consequências

**Positivas**

- A curva de aprendizado é pequena, e a revisão segue critérios já conhecidos.
- Erros do módulo saem no formato padrão sem alterar o middleware central.

**Negativas**

- Herdamos limites dos padrões atuais, que exigem cuidado na implementação:
  - `NotFoundError` fixa o código `NOT_FOUND`. `WEBHOOK_NOT_FOUND` precisa estender `AppError` diretamente.
  - `validate` converte todo erro do Zod em `VALIDATION_ERROR`. Para a URL inválida responder `WEBHOOK_INVALID_URL`, o schema precisa lançar o erro de domínio.
  - O logger ainda não mascara `secret`.
- `User` não tem vínculo com `Customer` em `prisma/schema.prisma`. O modelo de acesso atual não impede um usuário autenticado de gerenciar webhooks de outro cliente.

**Trade-off:** aceitamos as limitações dos padrões atuais, em troca de consistência e de menos código novo.
