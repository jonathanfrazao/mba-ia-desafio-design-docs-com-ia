# ADR-004: Assinar com HMAC-SHA256 e secret por endpoint

## Status

Aceito, na reunião técnica ([09:22] Sofia). A implementação passa por revisão de segurança antes do deploy ([09:46] Sofia).

## Contexto

Os webhooks levam dados de pedidos para fora da nossa infraestrutura. O cliente precisa confirmar que a requisição veio de nós e que o corpo não foi adulterado ([09:19] Sofia). Já houve cliente que vazou secret em log de aplicação ([09:22] Diego).

## Decisão

- Assinar o **corpo da requisição** com HMAC-SHA256 e enviar o resultado em `X-Signature`.
- Gerar uma **secret única por endpoint** de webhook, devolvida na criação ([09:31] Marcos).
- Permitir **rotação pela API**. A secret anterior continua válida por 24 horas em paralelo e depois deixa de valer ([09:21] Sofia).
- Aceitar somente URLs `https` ([09:23] Sofia).

### Como a convivência de 24 horas funciona

Quem assina somos nós e quem verifica é o cliente. Para que ele possa validar com a secret antiga ou com a nova, durante as 24 horas o `X-Signature` leva **as duas assinaturas**. A reunião definiu a janela, não esse mecanismo, que é proposta do [FDD](../FDD.md#assinatura) a validar com Sofia.

## Alternativas Consideradas

### Secret global da plataforma

- A favor: nada a armazenar por cliente.
- Contra: "se vaza uma, vaza tudo".
- Descartada em [09:21] Sofia.

### Rotação com troca imediata

- A favor: uma secret vazada morre na hora.
- Contra: toda entrega falharia na verificação até o cliente atualizar os sistemas dele.
- Alternativa plausível, não debatida. A janela de 24 horas em [09:21] Sofia a exclui.

## Consequências

**Positivas**

- O cliente verifica origem e integridade com bibliotecas comuns em qualquer linguagem.
- Um vazamento fica restrito a um endpoint, e a troca não interrompe entregas.

**Negativas**

- HMAC exige a secret em forma recuperável, então não dá para guardar só o hash, como se faz com senhas em `src/modules/auth/auth.service.ts`. A proteção em repouso não foi discutida e está em aberto no RFC.
- Quando a rotação é motivada por vazamento, a secret comprometida ainda vale por 24 horas.
- Só há espaço para uma secret anterior. Trocar duas vezes em menos de 24 horas quebraria a janela prometida, e recusar a segunda troca atrasa a reação a um novo vazamento. A escolha está em aberto no [RFC](../RFC.md#questões-em-aberto).
- A assinatura cobre só o corpo. O `X-Timestamp` não é autenticado, e sozinho não protege contra replay por quem consiga alterar headers.

**Trade-off:** aceitamos guardar segredos recuperáveis e prolongar por 24 horas a vida de uma secret trocada, em troca de verificação simples e de rotação sem interrupção.
