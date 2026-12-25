# Architecture Decision Records

Decisões arquiteturais do Sistema de Webhooks de Notificação de Pedidos, em formato MADR.
Arquivos seguem o padrão `ADR-NNN-titulo-em-kebab-case.md`.

| ADR | Decisão | Status |
| --- | --- | --- |
| [ADR-001](ADR-001-outbox-no-mysql.md) | Registrar eventos em uma outbox no MySQL, na transação da mudança de status | Aceito |
| [ADR-002](ADR-002-worker-separado-em-polling.md) | Entregar por um worker em processo separado, com polling de 2 segundos | Aceito |
| [ADR-003](ADR-003-retry-com-backoff-e-dlq.md) | Retentar com backoff 1m/5m/30m/2h/12h e mover para uma DLQ em tabela própria | Aceito |
| [ADR-004](ADR-004-hmac-sha256-com-secret-por-endpoint.md) | Assinar com HMAC-SHA256, secret por endpoint e rotação com 24h de convivência | Aceito |
| [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) | Garantir at-least-once, com deduplicação pelo cliente via `X-Event-Id` | Aceito |
| [ADR-006](ADR-006-reuso-dos-padroes-do-projeto.md) | Construir webhooks como mais um módulo, com os padrões existentes | Aceito |
| [ADR-007](ADR-007-snapshot-do-payload-na-insercao.md) | Gravar o payload já renderizado na outbox | Aceito |
