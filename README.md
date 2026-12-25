# Da Reunião ao Documento: Design Docs Gerados por IA

Design docs do **Sistema de Webhooks de Notificação de Pedidos**, que produzi com IA a partir da transcrição de uma reunião técnica e do código de um OMS existente. É a minha entrega do desafio do módulo Design Docs com IA, com [enunciado no repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Sobre o desafio

Recebi a [transcrição](TRANSCRICAO.md) de uma call de cerca de 55 minutos em que um time decide como avisar clientes B2B sobre mudanças de status de pedidos. Nada mais foi registrado. Minha tarefa era transformar essa conversa em documentos que permitissem começar a implementar: PRD, RFC, FDD, ADRs e um tracker que liga cada item à sua origem.

A transcrição registra decisões, alternativas descartadas e assuntos adiados. Para definir o escopo, foi preciso comparar as falas com o comportamento atual do OMS. Um exemplo é o cadastro de webhooks. A reunião prevê usuários que representam clientes, mas o modelo de dados ainda não vincula cada usuário a um cliente. Essa limitação aparece nas [questões em aberto do RFC](docs/RFC.md#questões-em-aberto). O código da aplicação foi preservado.

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| Claude Code | Analisou a transcrição e o código, redigiu os documentos e aplicou os ajustes solicitados. |
| Codex | Revisou a documentação, conferiu as referências e auxiliou na elaboração e no refinamento dos prompts para o PRD. |

## Workflow adotado

Organizei o trabalho em cinco rodadas.

1. **Contextualização e produção inicial.** Forneci ao Claude o enunciado e indiquei a transcrição e o código do OMS como fontes. A primeira versão começou pelos ADRs, que registram as decisões da reunião. Em seguida vieram o RFC, o FDD, o PRD, o tracker e o README.
2. **Conferência com o enunciado.** Pedi uma avaliação dos documentos pelos critérios de aceite. A revisão dos contratos HTTP mostrou que faltavam exemplos de requisição no FDD.
3. **Revisão técnica.** Pedi ao Codex que comparasse a documentação com o enunciado e o repositório e indicasse onde conferir cada problema. Encaminhei os apontamentos ao Claude para que verificasse as fontes antes de alterar o README ou os arquivos de `docs/`.
4. **Documentação do processo.** Escolhi a geração e a validação do PRD como exemplos de instruções para a IA. Pedi que o prompt de geração fosse comparado com o PRD existente e refinado para contemplar os identificadores, as métricas propostas e as referências cruzadas.
5. **Validação final.** Solicitei uma nova avaliação ao Codex e encaminhei ao Claude sete pontos para conferência. A revisão identificou, entre outros problemas, uma divergência entre o FDD e o tracker sobre as respostas da API que incluem a chave de assinatura.

Os documentos identificam como **proposta** as escolhas de implementação que dependem de confirmação. Por exemplo, a reunião definiu que a chave anterior continua válida por 24 horas. A possibilidade de recusar uma segunda troca nesse período continua em discussão.

### Validação da documentação e testes previstos

- **Conferência das referências.** Scripts em Python verificaram os identificadores do tracker, os horários e nomes dos participantes na transcrição, os caminhos de arquivos, os links internos e a sintaxe dos exemplos JSON.
- **Revisão do conteúdo.** A comparação entre requisitos e especificação revelou que o cálculo da latência incluía o tempo de resposta do cliente. O ajuste está descrito em [Iterações e ajustes](#iterações-e-ajustes).
- **Testes previstos para a implementação.** A [seção 12 do FDD](docs/FDD.md#12-critérios-de-aceite-técnicos) reúne os critérios para verificar a gravação dos eventos, as assinaturas, as retentativas e o reprocessamento, entre outros comportamentos.

## Prompts customizados

Escolhi dois exemplos para mostrar como orientar a geração e a revisão do PRD. Defini o objetivo de cada prompt e contei com o Codex para redigir e refinar as instruções. Na revisão do primeiro, pedi uma comparação com o PRD existente para conferir os identificadores, as métricas propostas e os links entre os documentos.

Os dois exemplos abordam um problema que apareceu na revisão da latência. A reunião estabeleceu o limite de dez segundos. A escolha de medir até o início do envio é uma interpretação que precisa ficar explícita para quem avalia o resultado.

### 1. Geração do PRD

O primeiro prompt orienta a análise das fontes, organiza o PRD em doze seções e define como identificar requisitos, propostas e questões em aberto.

<details>
<summary>Ver o prompt completo</summary>

````text
Atue como um Product Manager sênior, com experiência em engenharia
de requisitos, documentação de produtos digitais e definição de
funcionalidades para sistemas corporativos.

## 1. Contexto

Estou desenvolvendo a documentação de uma nova funcionalidade
para um Order Management System (OMS) existente, denominada
Sistema de Webhooks de Notificação de Pedidos.

As necessidades de negócio, os requisitos e as principais
decisões foram discutidos em uma reunião técnica, registrada
no arquivo TRANSCRICAO.md.

A aplicação existente está disponível no repositório e deve
ser utilizada como fonte complementar para compreender as
funcionalidades atuais, as regras de negócio, as dependências
e as limitações do sistema.

## 2. Objetivo

Analise integralmente a transcrição da reunião e o código-fonte
da aplicação e, com base nessas informações, produza um Product
Requirements Document (PRD) completo, consistente e rastreável.

O documento deve esclarecer:

- Qual problema de negócio será resolvido.
- Quem será beneficiado pela funcionalidade.
- Quais comportamentos são esperados do sistema.
- Quais funcionalidades deverão ser entregues.
- Quais restrições deverão ser respeitadas.
- Como será possível avaliar o sucesso da solução.
- Quais riscos e dependências poderão impactar a entrega.

## 3. Análise das fontes

Antes de iniciar a redação, identifique e classifique:

- Problemas e necessidades de negócio apresentados.
- Clientes e públicos envolvidos.
- Cenários de utilização da funcionalidade.
- Requisitos funcionais e não funcionais.
- Regras de negócio e restrições existentes.
- Objetivos e indicadores de sucesso.
- Decisões efetivamente aprovadas.
- Alternativas discutidas e descartadas.
- Funcionalidades adiadas para versões futuras.
- Dependências técnicas e organizacionais.
- Riscos comerciais, operacionais e de segurança.
- Questões que permaneceram em aberto.

Considere toda a transcrição, inclusive informações apresentadas
após o resumo final da reunião.

Quando houver divergências entre falas, verifique se uma decisão
posterior esclarece o assunto. Caso contrário, registre a
divergência como pendente de confirmação.

Confronte as informações da reunião com o código existente,
identificando eventuais incompatibilidades entre o comportamento
esperado e as capacidades atuais da aplicação.

Dê atenção especial aos seguintes arquivos e componentes:

- prisma/schema.prisma
- src/modules/orders/order.service.ts
- src/modules/orders/order.status.ts
- src/middlewares/auth.middleware.ts
- src/middlewares/error.middleware.ts
- tests/orders.test.ts
- tests/auth.test.ts

Analise também os demais arquivos que forem relevantes para
a compreensão da funcionalidade.

## 4. Estrutura obrigatória do PRD

Produza o documento em Markdown, respeitando a seguinte
estrutura e ordem de apresentação.

### 1. Resumo e contexto

Apresente uma visão geral da funcionalidade, sua finalidade,
o contexto em que será utilizada e sua relação com o sistema
existente.

### 2. Problema e motivação

Descreva o problema atual, as dificuldades enfrentadas pelos
clientes, os impactos para o negócio e os fatores que motivaram
a priorização da funcionalidade.

Utilize evidências presentes na transcrição.

### 3. Público-alvo e cenários de uso

Identifique os diferentes públicos envolvidos e suas
respectivas necessidades.

Apresente uma tabela com as colunas:

| Público | Necessidade |

Descreva também cenários concretos e representativos de
utilização da funcionalidade, contemplando fluxos de sucesso,
situações de indisponibilidade, investigação de falhas e
necessidades operacionais identificadas nas fontes.

### 4. Objetivos e métricas de sucesso

Defina os objetivos da funcionalidade e estabeleça indicadores
que permitam avaliar seu sucesso.

Utilize a seguinte estrutura:

| ID | Objetivo | Métrica | Meta |

Inclua pelo menos um objetivo com métrica e meta quantitativa
explicitamente fundamentada nas fontes.

Quando um objetivo estiver fundamentado nas fontes, mas não
possuir uma meta quantitativa definida, permita a apresentação
de uma métrica ou meta sugerida, desde que identificada
explicitamente como proposta e acompanhada de sua fundamentação.

Diferencie valores estabelecidos na reunião, estimativas,
interpretações e metas propostas durante a elaboração do PRD.

Quando houver benefícios esperados sem indicadores disponíveis,
registre a necessidade de estabelecer uma linha de base antes
da avaliação dos resultados.

### 5. Escopo

Divida esta seção em duas subseções.

#### Incluso

Liste as funcionalidades e os comportamentos contemplados
na primeira versão da solução.

#### Fora de escopo

Identifique funcionalidades descartadas ou adiadas durante
a reunião, diferenciando as duas situações.

Utilize a seguinte estrutura:

| ID | Item | Situação | Motivo |

Inclua pelo menos dois itens explicitamente descartados ou
adiados, apresentando as justificativas discutidas na reunião.

### 6. Requisitos funcionais

Identifique e documente todos os requisitos funcionais
fundamentados nas fontes.

Utilize a seguinte estrutura:

| ID | Requisito |

Apresente pelo menos oito requisitos funcionais efetivamente
discutidos na reunião, sem limitar a quantidade de requisitos
ao mínimo exigido.

Cada requisito deverá descrever um comportamento esperado
de maneira clara, objetiva e verificável.

Quando um requisito depender de uma interpretação ainda
não confirmada, sinalize essa condição e referencie a questão
em aberto correspondente, quando disponível.

### 7. Requisitos não funcionais

Identifique as características de qualidade e restrições
aplicáveis à funcionalidade.

Considere, quando fundamentados nas fontes:

- Desempenho e latência.
- Consistência e integridade dos dados.
- Garantias de entrega.
- Segurança e autenticidade.
- Comunicação e transporte.
- Limites de tamanho.
- Disponibilidade e tolerância a falhas.
- Isolamento de processamento.
- Ordenação de eventos.
- Autenticação e autorização.
- Padronização e compatibilidade com o sistema existente.

Utilize a seguinte estrutura:

| ID | Requisito |

Preserve os valores quantitativos e as restrições técnicas
efetivamente estabelecidos na reunião.

### 8. Decisões e trade-offs principais

Apresente as principais decisões que influenciam o produto,
destacando os benefícios obtidos e os custos ou limitações
aceitos.

Utilize a seguinte estrutura:

| Decisão | Ganho | Custo aceito | Registro |

Quando houver um ADR correspondente, inclua um link relativo
para o documento na coluna Registro.

Mantenha as explicações resumidas e direcionadas aos impactos
da decisão sobre o produto e o negócio.

### 9. Dependências

Identifique as dependências necessárias para o desenvolvimento,
a validação e a disponibilização da funcionalidade.

Considere dependências técnicas, operacionais, organizacionais,
de segurança e de comunicação com os clientes.

Utilize a seguinte estrutura:

| ID | Dependência | Responsável |

Identifique os responsáveis conforme as informações disponíveis
nas fontes. Quando não houver definição suficiente, sinalize
a necessidade de confirmação.

### 10. Riscos e mitigação

Identifique os riscos que poderão comprometer a entrega,
a utilização ou o funcionamento da solução.

Considere os riscos explicitamente mencionados na reunião
e aqueles fundamentados na análise do código existente e na
combinação das decisões aprovadas.

Utilize a seguinte estrutura:

| ID | Risco | Probabilidade | Impacto | Mitigação |

Apresente pelo menos dois riscos, classificando:

- Probabilidade: Baixa, Média ou Alta.
- Impacto: Baixo, Médio ou Alto.
- Estratégia de mitigação.

Quando a classificação de probabilidade e impacto não tiver
sido definida durante a reunião, identifique-a explicitamente
como uma avaliação realizada durante a elaboração do documento.

Diferencie riscos mencionados pelos participantes daqueles
identificados durante a análise das fontes.

### 11. Critérios de aceitação

Defina critérios objetivos e verificáveis que permitam
confirmar se a funcionalidade atende às necessidades
identificadas.

Utilize a seguinte estrutura:

| ID | Critério |

Contemple cenários de sucesso, falha, segurança, permissões,
recuperação e continuidade das operações existentes, conforme
os requisitos identificados.

Sempre que possível, utilize condições concretas e resultados
esperados que possam ser reproduzidos durante a validação.

Garanta a coerência entre os critérios de aceitação, os
requisitos funcionais, os requisitos não funcionais e as
métricas de sucesso.

### 12. Estratégia de testes e validação

Descreva, em nível de produto, como a funcionalidade poderá
ser validada.

Considere, quando aplicáveis:

- Testes de integração.
- Testes de ponta a ponta.
- Testes de regressão.
- Validações de segurança.
- Validação com os clientes envolvidos.

Considere as ferramentas e os padrões de testes existentes
no repositório.

Identifique explicitamente estratégias complementares propostas
durante a elaboração do documento.

Quando disponível, referencie a seção de critérios de aceite
técnicos do FDD para os detalhamentos de implementação.

## 5. Padronização dos identificadores

Utilize identificadores únicos, sequenciais e independentes
para cada categoria, seguindo os padrões abaixo:

- OBJ-XX: Objetivos.
- FE-XX: Itens fora de escopo.
- FR-XX: Requisitos funcionais.
- NFR-XX: Requisitos não funcionais.
- DEP-XX: Dependências.
- R-XX: Riscos.
- CA-XX: Critérios de aceitação.

Inicie a numeração de cada categoria em 01.

Exemplos:

OBJ-01, FE-01, FR-01, NFR-01, DEP-01, R-01 e CA-01.

Esses identificadores serão utilizados posteriormente no
Tracker de Rastreabilidade.

## 6. Rastreabilidade e referências cruzadas

Garanta que cada requisito, decisão, restrição e informação
relevante possa ser associado à sua respectiva origem.

Para informações provenientes da transcrição, identifique o
timestamp e o participante responsável pela informação.

Para informações provenientes do código-fonte, identifique
o caminho real do arquivo correspondente.

Organize essas referências para a elaboração ou atualização
posterior do documento docs/TRACKER.md, evitando sobrecarregar
o PRD com referências individuais à transcrição.

Quando os demais documentos estiverem disponíveis, utilize
links relativos em Markdown para estabelecer referências
cruzadas com:

- docs/RFC.md
- docs/FDD.md
- docs/adrs/
- docs/TRACKER.md

Referencie especialmente as decisões arquiteturais, questões
em aberto e critérios técnicos que complementem o conteúdo
do PRD.

Verifique se todos os arquivos e seções referenciados existem
e se os links utilizados são válidos.

## 7. Restrições e prevenção de alucinações

- Não invente requisitos, decisões, restrições ou necessidades
  de negócio.
- Não transforme sugestões em decisões aprovadas sem evidências
  suficientes.
- Não inclua funcionalidades descartadas ou adiadas no escopo
  da primeira versão.
- Não apresente estimativas como compromissos definitivos.
- Não apresente informações inferidas como fatos confirmados.
- Não atribua declarações ou responsabilidades a participantes
  sem fundamentação nas fontes.
- Não utilize boas práticas de mercado como justificativa para
  acrescentar requisitos ausentes nas fontes.
- Não crie metas quantitativas arbitrárias.
- Não omita divergências relevantes entre a transcrição
  e o código existente.
- Não resolva ambiguidades silenciosamente.
- Não considere uma decisão aprovada apenas porque foi
  mencionada no resumo final da reunião.

Quando uma interpretação ou avaliação complementar for
necessária, identifique-a explicitamente como proposta,
apresente sua fundamentação e sinalize eventuais necessidades
de confirmação.

Quando não houver informações suficientes, registre a lacuna
em vez de preenchê-la com suposições.

## 8. Delimitação de responsabilidades

Mantenha o PRD direcionado às necessidades de negócio, aos
objetivos do produto, ao escopo e ao comportamento esperado
da funcionalidade.

Respeite a responsabilidade de cada documento:

- PRD: problema, público, objetivos, escopo e requisitos.
- RFC: proposta arquitetural, alternativas e questões em aberto.
- FDD: especificação técnica e detalhamento de implementação.
- ADRs: registro individual das decisões arquiteturais.
- Tracker: rastreabilidade dos itens às respectivas fontes.

Evite aprofundar no PRD detalhes como:

- Estrutura de tabelas e modelos de banco de dados.
- Implementação de classes e métodos.
- Contratos detalhados de APIs.
- Exemplos de código-fonte.
- Algoritmos e mecanismos internos de processamento.

Decisões e restrições técnicas poderão ser mencionadas de
forma resumida quando tiverem impacto direto no produto,
nas garantias oferecidas aos clientes ou nos requisitos
não funcionais.

Evite duplicações desnecessárias entre os documentos.

## 9. Revisão antes da entrega

Antes de finalizar, realize uma revisão crítica do PRD
produzido e verifique:

- Presença das doze seções obrigatórias.
- Atendimento aos critérios de aceite do desafio.
- Consistência entre objetivos, requisitos e critérios
  de aceitação.
- Ausência de informações inventadas.
- Correta classificação dos itens fora de escopo.
- Identificação explícita de propostas e interpretações.
- Padronização dos identificadores.
- Rastreabilidade das informações.
- Validade das referências cruzadas.
- Compatibilidade com o código existente.
- Adequação do nível de detalhamento à finalidade de um PRD.

Corrija eventuais inconsistências identificadas antes de
concluir a entrega, preservando as questões que dependam
de decisões externas.

## 10. Formato de entrega

Crie ou atualize exclusivamente o arquivo docs/PRD.md,
utilizando o seguinte título:

# PRD: Sistema de Webhooks de Notificação de Pedidos

Utilize linguagem profissional, clara e objetiva, adequada
à leitura por Product Managers, Tech Leads, engenheiros
de software e demais stakeholders.

Priorize tabelas para informações estruturadas e textos
concisos para contextualização e esclarecimentos.

Não altere o código-fonte da aplicação, os testes, as
configurações, as migrations, a transcrição da reunião
ou os demais documentos do repositório.

Ao finalizar, apresente diretamente no chat um resumo contendo:

- Quantidade de objetivos identificados.
- Quantidade de requisitos funcionais.
- Quantidade de requisitos não funcionais.
- Quantidade de itens fora de escopo.
- Principais decisões consideradas.
- Dependências e riscos identificados.
- Quantidade de critérios de aceitação.
- Propostas e interpretações realizadas.
- Lacunas e questões que necessitam de confirmação.
- Eventuais divergências entre a transcrição e o código.

O resultado deverá ser um PRD suficientemente claro para
orientar as próximas etapas de especificação da funcionalidade,
preservando a fidelidade às fontes, a consistência entre os
documentos e a rastreabilidade das informações.
````

</details>

### 2. Revisão crítica do PRD

O segundo prompt pede uma conferência nos dois sentidos. Cada afirmação do PRD precisa de evidência, e cada necessidade relevante das fontes precisa estar representada no documento. A resposta deve indicar os trechos a corrigir antes de qualquer edição.

<details>
<summary>Ver o prompt completo</summary>

````text
Atue como um Product Manager sênior, com experiência em engenharia
de requisitos, auditoria de documentação técnica, análise de
negócio e validação de produtos digitais.

Sua responsabilidade será realizar uma revisão crítica,
detalhada e imparcial do Product Requirements Document (PRD)
produzido para a funcionalidade Sistema de Webhooks de
Notificação de Pedidos.

Assuma uma postura de revisor independente, questionando a
consistência, a fundamentação e a completude das informações
apresentadas.

## 1. Contexto

O documento foi elaborado a partir da transcrição de uma
reunião técnica e da análise do código-fonte de um Order
Management System (OMS) existente.

A documentação faz parte de um desafio acadêmico do módulo
Design Docs com IA, cujo objetivo é transformar informações
discutidas em uma reunião técnica em documentos consistentes,
rastreáveis e suficientemente claros para orientar o
desenvolvimento de uma nova funcionalidade.

O PRD é responsável por documentar o problema de negócio,
o público-alvo, os objetivos, o escopo, os requisitos e os
critérios de aceitação da funcionalidade.

## 2. Objetivo da revisão

Analise integralmente o arquivo docs/PRD.md e verifique se
seu conteúdo está em conformidade com:

- Os requisitos e critérios de aceite do desafio.
- As necessidades de negócio apresentadas na reunião.
- As decisões efetivamente aprovadas pelos participantes.
- As regras de negócio existentes na aplicação.
- As restrições e capacidades atuais do sistema.
- As responsabilidades de um Product Requirements Document.
- Os demais documentos técnicos disponíveis no repositório.

O objetivo é identificar erros, inconsistências, omissões,
ambiguidades, informações sem fundamentação, interpretações
indevidas e oportunidades de melhoria.

Não considere um requisito atendido apenas porque foi
mencionado. Avalie se ele foi efetivamente demonstrado,
fundamentado e documentado de maneira adequada.

## 3. Fontes de informação

Utilize como fontes primárias:

- O enunciado original do desafio.
- TRANSCRICAO.md.
- O código-fonte existente no repositório.

Utilize como documento principal da revisão:

- docs/PRD.md.

Consulte também, quando disponíveis:

- docs/RFC.md.
- docs/FDD.md.
- docs/TRACKER.md.
- docs/adrs/.

Os demais documentos técnicos devem ser utilizados para
verificar a consistência entre os artefatos. A presença de
uma informação em diferentes documentos não constitui,
isoladamente, evidência de que ela está correta.

Dê atenção especial aos seguintes arquivos da aplicação:

- prisma/schema.prisma
- src/modules/orders/order.service.ts
- src/modules/orders/order.status.ts
- src/middlewares/auth.middleware.ts
- src/middlewares/error.middleware.ts
- tests/orders.test.ts
- tests/auth.test.ts

Analise outros arquivos sempre que necessário para confirmar
ou questionar uma informação registrada no PRD.

## 4. Processo de revisão

Realize a análise em duas direções complementares.

### 4.1. Do PRD para as fontes

Percorra cada seção do PRD e verifique se as informações
registradas possuem fundamentação na transcrição ou no
código existente.

Para cada item relevante, avalie:

- Qual é a origem da informação?
- A fonte realmente sustenta o conteúdo registrado?
- O documento apresenta informações adicionais que não
  foram discutidas ou demonstradas?
- O significado original da informação foi preservado?
- Alguma hipótese foi apresentada como decisão definitiva?
- Alguma estimativa foi apresentada como compromisso confirmado?
- Alguma interpretação técnica modificou o requisito original?

### 4.2. Das fontes para o PRD

Percorra integralmente a transcrição e identifique informações
relevantes que deveriam estar presentes no PRD, mas foram
omitidas ou representadas parcialmente.

Verifique especialmente:

- Necessidades de negócio.
- Clientes e públicos envolvidos.
- Requisitos funcionais.
- Requisitos não funcionais.
- Restrições comerciais e operacionais.
- Decisões aprovadas.
- Funcionalidades descartadas.
- Funcionalidades adiadas.
- Dependências.
- Riscos.
- Questões em aberto.

Considere toda a reunião, inclusive as conversas posteriores
ao resumo final.

Não utilize exclusivamente o resumo apresentado pelos
participantes como referência das decisões tomadas.

## 5. Validação da estrutura do PRD

Verifique a presença, a qualidade e a adequação das doze
seções obrigatórias.

### 1. Resumo e contexto

Verifique se:

- A funcionalidade está claramente identificada.
- O contexto do sistema existente está correto.
- A finalidade da solução está suficientemente explicada.
- O resumo representa adequadamente o conteúdo do documento.

### 2. Problema e motivação

Verifique se:

- O problema de negócio está claramente definido.
- As dificuldades enfrentadas pelos clientes possuem
  fundamentação na transcrição.
- Os impactos comerciais foram corretamente representados.
- A motivação para priorização da funcionalidade está clara.
- Não foram acrescentadas justificativas, causas ou
  consequências sem evidências suficientes.

Avalie especialmente se as afirmações atribuídas aos clientes
correspondem ao que efetivamente foi relatado na reunião.

### 3. Público-alvo e cenários de uso

Verifique se:

- Os públicos relevantes foram identificados.
- As necessidades de cada público estão corretamente
  representadas.
- Os cenários são compatíveis com o escopo da funcionalidade.
- Os cenários contemplam situações de sucesso e falha.
- As responsabilidades e permissões atribuídas aos usuários
  são compatíveis com o sistema existente ou estão claramente
  identificadas como necessidades futuras.

Identifique eventuais incompatibilidades entre os usuários
descritos no PRD e o modelo de autenticação e autorização
existente na aplicação.

### 4. Objetivos e métricas de sucesso

Revise individualmente todos os itens identificados pelo
prefixo OBJ-XX.

Verifique se:

- Cada objetivo possui uma finalidade de negócio clara.
- As métricas permitem avaliar o resultado esperado.
- As metas quantitativas possuem fundamentação nas fontes
  ou estão explicitamente identificadas como propostas.
- Existem critérios objetivos para determinar o sucesso.
- As métricas podem ser efetivamente calculadas.
- Os momentos de início e término das medições estão
  suficientemente definidos.
- Estimativas de entrega estão corretamente diferenciadas
  de compromissos assumidos.

Para métricas de latência, verifique se existe distinção
entre:

- Momento da mudança de status do pedido.
- Momento do início do envio da notificação.
- Momento do recebimento pelo cliente.
- Momento da resposta do sistema destinatário.

Quando o FDD estiver disponível, confirme se a estratégia
de observabilidade proposta permite calcular as métricas
definidas no PRD.

### 5. Escopo

Verifique se todos os itens incluídos possuem fundamentação
nas decisões da reunião.

Revise individualmente os itens identificados pelo prefixo
FE-XX.

Confirme se:

- Funcionalidades descartadas permanecem fora do escopo.
- Funcionalidades adiadas estão corretamente identificadas.
- Os motivos apresentados correspondem às discussões.
- Existem pelo menos dois itens explicitamente descartados
  ou adiados.
- Nenhum requisito contradiz uma exclusão registrada.
- Não houve ampliação indevida do escopo da primeira versão.

### 6. Requisitos funcionais

Revise individualmente todos os requisitos identificados
pelo prefixo FR-XX.

Para cada requisito, verifique:

- Clareza e objetividade.
- Fundamentação nas fontes.
- Comportamento esperado do sistema.
- Possibilidade de validação.
- Compatibilidade com as regras de negócio.
- Ausência de ambiguidades e duplicidades.
- Dependências de outros requisitos.
- Existência de critérios de aceitação relacionados.

Confirme a existência de pelo menos oito requisitos
funcionais efetivamente fundamentados na reunião.

Avalie a cobertura das funcionalidades relacionadas a:

- Notificação de mudanças de status de pedidos.
- Cadastro e administração de webhooks.
- Filtragem de notificações por status.
- Geração e rotação de secrets.
- Consulta ao histórico de entregas.
- Política de retentativas.
- Tratamento de falhas permanentes.
- Reprocessamento de eventos.
- Conteúdo das notificações.
- Identificação e deduplicação de eventos.

Não presuma que todos esses comportamentos estão corretos
apenas por estarem documentados. Confirme cada um nas fontes.

### 7. Requisitos não funcionais

Revise individualmente todos os requisitos identificados
pelo prefixo NFR-XX.

Verifique a fundamentação, a clareza e a possibilidade
de validação das restrições relacionadas a:

- Latência.
- Consistência dos dados.
- Garantias de entrega.
- Autenticidade das notificações.
- Segurança do transporte.
- Limites de tamanho das mensagens.
- Timeout das requisições.
- Isolamento de processamento.
- Ordenação dos eventos.
- Autenticação e autorização.
- Padronização com o sistema existente.

Confirme se os valores quantitativos correspondem aos
valores discutidos na reunião.

Identifique garantias que estejam sendo apresentadas
de forma absoluta, mas que dependam de condições técnicas,
operacionais ou externas para serem cumpridas.

### 8. Decisões e trade-offs principais

Verifique se:

- As decisões apresentadas foram efetivamente aprovadas.
- Os benefícios estão corretamente fundamentados.
- Os custos e limitações foram representados adequadamente.
- As alternativas descartadas não aparecem como decisões
  aprovadas.
- Os links para os ADRs correspondentes são válidos.
- O conteúdo dos ADRs é consistente com o resumo do PRD.
- As decisões possuem relevância para o produto e o negócio.

Identifique decisões técnicas que estejam excessivamente
detalhadas e que deveriam ser aprofundadas exclusivamente
no RFC, no FDD ou nos ADRs.

### 9. Dependências

Revise individualmente os itens identificados pelo
prefixo DEP-XX.

Verifique se:

- As dependências foram corretamente identificadas.
- Os responsáveis possuem atribuições fundamentadas nas
  fontes.
- Os prazos e as restrições estão corretamente representados.
- Existem dependências omitidas que possam comprometer
  o desenvolvimento ou a disponibilização da funcionalidade.
- As dependências são compatíveis com a arquitetura e com
  o funcionamento atual da aplicação.

### 10. Riscos e mitigação

Revise individualmente os riscos identificados pelo
prefixo R-XX.

Verifique se:

- Existem pelo menos dois riscos documentados.
- Todos possuem probabilidade, impacto e mitigação.
- Os riscos possuem fundamentação na reunião, no código
  ou na combinação das decisões aprovadas.
- As classificações propostas estão diferenciadas das
  informações efetivamente discutidas.
- As estratégias de mitigação são coerentes com os riscos.
- As medidas propostas não introduzem requisitos adicionais
  sem identificação explícita.

Avalie se existem riscos relevantes omitidos, especialmente
aqueles decorrentes da interação entre diferentes requisitos,
restrições e características do sistema existente.

### 11. Critérios de aceitação

Revise individualmente todos os critérios identificados
pelo prefixo CA-XX.

Verifique se:

- Cada critério possui um resultado esperado verificável.
- As condições necessárias para sua execução estão claras.
- Os critérios são compatíveis com os requisitos funcionais
  e não funcionais.
- Existem critérios para cenários de sucesso e falha.
- Os principais requisitos possuem cobertura suficiente.
- Os resultados esperados podem ser demonstrados durante
  os testes.
- Não existem critérios que dependam de comportamentos
  ainda não definidos ou aprovados.

Identifique requisitos sem cobertura adequada e critérios
que não estejam associados a uma necessidade documentada.

Quando necessário, proponha critérios adicionais,
identificando-os como sugestões de melhoria.

### 12. Estratégia de testes e validação

Verifique se a estratégia apresentada contempla adequadamente:

- Testes de integração.
- Testes de ponta a ponta.
- Testes de regressão.
- Validações de segurança.
- Validação com os clientes envolvidos.

Confirme se as ferramentas, os arquivos e os padrões de
testes mencionados existem no repositório.

Avalie se a estratégia permite demonstrar o atendimento
aos objetivos, requisitos e critérios de aceitação do PRD.

Diferencie testes planejados de testes efetivamente executados.

## 6. Validação de consistência entre requisitos

Realize uma análise cruzada entre objetivos, requisitos
funcionais, requisitos não funcionais, decisões, dependências,
riscos e critérios de aceitação.

Procure situações nas quais dois ou mais requisitos possam
ser individualmente válidos, mas incompatíveis quando
aplicados em conjunto.

Investigue especialmente os seguintes cenários:

### 6.1. Latência e processamento

Verifique se a frequência de processamento, os limites de
tempo das requisições e o modelo de execução permitem atender
à meta de latência estabelecida.

Considere situações com múltiplos eventos pendentes e clientes
com sistemas lentos ou indisponíveis.

### 6.2. Retentativas e falhas permanentes

Compare a quantidade de tentativas mencionada na reunião
com os intervalos definidos para as retentativas.

Calcule o tempo acumulado entre a primeira falha e a última
tentativa em cada interpretação possível.

Verifique se existe distinção entre envio inicial,
retentativas e quantidade total de envios.

Caso exista ambiguidade, confirme se ela foi explicitamente
registrada como uma questão pendente de confirmação.

### 6.3. Rotação de secrets

Avalie se o período de validade simultânea das secrets
pode ser respeitado em situações de rotações consecutivas.

Considere também os impactos de uma eventual necessidade
de substituição emergencial de uma secret comprometida.

### 6.4. Garantia de entrega e ordenação

Verifique a compatibilidade entre:

- Garantia de entrega.
- Possibilidade de eventos duplicados.
- Retentativas.
- Reprocessamento manual.
- Ordenação de eventos.
- Responsabilidade do cliente pela deduplicação.

Identifique eventuais situações em que as garantias
documentadas possam ser interpretadas incorretamente.

### 6.5. Autenticação e isolamento entre clientes

Confronte as permissões descritas no PRD com o modelo
de usuários, clientes e autenticação existente.

Verifique se o sistema possui informações suficientes para
determinar quais recursos pertencem a cada cliente.

Caso existam limitações, confirme se elas estão registradas
como riscos, dependências ou questões em aberto.

### 6.6. Continuidade das operações existentes

Avalie se as garantias de consistência e as políticas de
tratamento de falhas são compatíveis com a continuidade
das operações de pedidos.

Diferencie falhas internas na persistência do evento de
falhas externas na entrega da notificação.

Não transforme os cenários investigados em novos requisitos
sem fundamentação nas fontes.

## 7. Validação da rastreabilidade

Quando o arquivo docs/TRACKER.md estiver disponível,
realize uma conferência individual dos identificadores
presentes no PRD.

Verifique as seguintes categorias:

- OBJ-XX: Objetivos.
- FE-XX: Itens fora de escopo.
- FR-XX: Requisitos funcionais.
- NFR-XX: Requisitos não funcionais.
- DEP-XX: Dependências.
- R-XX: Riscos.
- CA-XX: Critérios de aceitação.

Para cada identificador:

1. Confirme a existência de uma referência correspondente
   no Tracker, considerando o prefixo PRD-.
2. Verifique se o identificador é único.
3. Confirme se o resumo representa corretamente o item.
4. Verifique se a fonte indicada existe.
5. Confirme se a localização corresponde à informação.
6. Avalie se a evidência sustenta integralmente a afirmação.
7. Verifique se propostas e interpretações estão corretamente
   diferenciadas de decisões aprovadas.

Para referências à transcrição, valide o timestamp,
o participante e o conteúdo da fala.

Para referências ao código, confirme a existência do arquivo
e o comportamento efetivamente implementado.

Não considere uma referência válida apenas porque o timestamp
ou o caminho do arquivo existe.

Apresente separadamente:

- Quantidade total de itens identificados.
- Quantidade de itens com referência correspondente.
- Quantidade de referências efetivamente validadas.
- Quantidade de referências incorretas ou insuficientes.
- Itens sem rastreabilidade.
- Percentual de cobertura dos identificadores do PRD.

Considere também informações relevantes que não possuam
identificadores próprios, evitando que a análise de cobertura
fique limitada aos itens numerados.

## 8. Validação de consistência entre documentos

Quando os demais documentos estiverem disponíveis, realize
as seguintes comparações:

### PRD x RFC

Verifique se a proposta arquitetural é compatível com os
objetivos, o escopo, os requisitos e as restrições do produto.

Confirme se questões em aberto no RFC não estão apresentadas
como decisões definitivas no PRD.

### PRD x FDD

Verifique se os fluxos, contratos, estratégias de resiliência,
métricas e critérios técnicos permitem implementar e validar
os comportamentos esperados pelo produto.

Identifique requisitos sem correspondência técnica e
comportamentos técnicos que possam alterar o escopo definido.

### PRD x ADRs

Confirme se as decisões arquiteturais e seus respectivos
trade-offs são compatíveis com as informações apresentadas
no PRD.

### PRD x Tracker

Confirme se os requisitos, riscos, restrições e decisões
possuem referências consistentes com suas respectivas fontes.

Verifique também a validade dos links relativos utilizados
entre os documentos.

## 9. Classificação dos apontamentos

Classifique cada problema identificado de acordo com sua
criticidade:

- Crítico: compromete um requisito obrigatório do desafio,
  contradiz uma decisão fundamental ou inviabiliza uma
  característica essencial da solução.
- Alto: apresenta inconsistência relevante, requisito
  incorreto, omissão significativa ou informação sem
  fundamentação que pode comprometer a implementação.
- Médio: apresenta ambiguidade, inconsistência parcial ou
  deficiência de documentação que pode gerar interpretações
  equivocadas.
- Baixo: representa oportunidade de melhoria na clareza,
  organização, linguagem ou padronização.

Classifique também a situação de cada item avaliado:

- Conforme.
- Parcialmente conforme.
- Não conforme.
- Inconclusivo.
- Não aplicável.

Diferencie correções obrigatórias de melhorias recomendadas.

Quando não houver evidências suficientes para concluir
uma análise, utilize a classificação Inconclusivo e informe
quais informações adicionais seriam necessárias.

## 10. Formato obrigatório da resposta

Apresente diretamente no chat um relatório estruturado
contendo as seguintes seções.

### 1. Resumo executivo

Apresente uma avaliação geral da qualidade do PRD,
destacando:

- Nível de aderência ao desafio.
- Principais pontos positivos.
- Principais inconsistências.
- Riscos identificados.
- Pendências relevantes.
- Condições necessárias para aprovação.

### 2. Validação dos critérios de aceite

Apresente uma tabela com a seguinte estrutura:

| Critério | Resultado | Evidência | Observação |

Valide individualmente os critérios obrigatórios do PRD
estabelecidos no enunciado.

### 3. Validação das seções do PRD

Apresente uma tabela com a seguinte estrutura:

| Seção | Situação | Problemas identificados | Recomendação |

Inclua todas as doze seções obrigatórias.

### 4. Apontamentos detalhados

Para cada inconsistência identificada, apresente:

- Identificador do apontamento.
- Criticidade.
- Arquivo.
- Seção e número da linha.
- Identificador do requisito, quando aplicável.
- Trecho original.
- Descrição do problema.
- Evidência encontrada.
- Justificativa.
- Impacto.
- Recomendação.
- Sugestão de redação corrigida.
- Outros documentos possivelmente afetados.

Utilize identificadores sequenciais no formato REV-XX.

### 5. Relatório de rastreabilidade

Apresente uma tabela consolidada por categoria:

| Categoria | Total | Validados | Pendentes | Cobertura |

Liste individualmente os itens sem referência, com referência
incorreta ou com fundamentação insuficiente.

### 6. Consistência entre documentos

Apresente uma tabela com a seguinte estrutura:

| Documentos | Inconsistência | Impacto | Recomendação |

### 7. Oportunidades de melhoria

Apresente sugestões que possam aumentar a qualidade,
a clareza e a precisão do PRD, diferenciando-as das
correções necessárias para atendimento ao desafio.

### 8. Conclusão

Classifique o documento em uma das seguintes situações:

- Aprovado.
- Aprovado com recomendações de melhoria.
- Aprovado parcialmente, com correções obrigatórias.
- Reprovado por inconsistências relevantes.

Justifique a classificação com base nas evidências
encontradas durante a revisão.

Apresente uma lista priorizada das ações necessárias
para a conclusão da documentação.

## 11. Diretrizes obrigatórias

- Seja crítico, técnico, imparcial e objetivo.
- Não aprove automaticamente o documento por estar bem
  estruturado ou possuir grande quantidade de informações.
- Não invente evidências para justificar um requisito.
- Não presuma que as decisões documentadas estão corretas.
- Não considere uma informação validada apenas porque
  aparece em diferentes documentos.
- Não transforme preferências pessoais de arquitetura em
  requisitos obrigatórios do desafio.
- Não utilize boas práticas de mercado para invalidar
  decisões explicitamente aprovadas sem demonstrar o impacto.
- Não crie problemas artificiais para preencher o relatório.
- Não apresente propostas de melhoria como decisões tomadas
  durante a reunião.
- Não declare que testes foram executados sem evidências.
- Não apresente percentuais ou resultados de cobertura
  sem realizar a conferência correspondente.
- Preserve a distinção entre requisitos de produto,
  decisões arquiteturais e detalhes de implementação.

## 12. Restrições de execução

Nesta etapa, realize exclusivamente a revisão da documentação.

Não altere o arquivo docs/PRD.md ou qualquer outro documento
do repositório.

Não modifique o código-fonte, os testes, as configurações,
as migrations ou a transcrição da reunião.

Não realize commits ou pushes.

Apresente os apontamentos e as recomendações para minha
avaliação antes de aplicar qualquer alteração.

## Resultado esperado

Produzir uma avaliação criteriosa e fundamentada que permita
identificar inconsistências, validar a fidelidade às fontes,
verificar o atendimento aos critérios do desafio e orientar
o refinamento do PRD.

O resultado deverá permitir que cada correção seja analisada
individualmente, com sua respectiva localização, justificativa
e evidência, garantindo transparência durante o processo
de revisão.
````

</details>

## Iterações e ajustes

As cinco rodadas resultaram nos ajustes descritos a seguir.

**Revisão da primeira versão**

1. **Inconsistência no tratamento de erros.** O middleware de [validação](src/middlewares/validate.middleware.ts) converte erros do Zod em `VALIDATION_ERROR`. Para preservar o código `WEBHOOK_INVALID_URL` previsto na reunião, o FDD especifica que o schema deve lançar um erro de domínio quando a URL for inválida.
2. **Consistência na serialização do payload.** O MySQL devolve o JSON com as chaves em outra ordem. Assinar uma versão do payload e enviar outra quebraria a verificação no cliente. O FDD exige serializar uma vez e assinar exatamente o que é enviado.
3. **Validação do limite de tamanho do payload.** Verificar os 64KB dentro da transação faria uma notificação grande demais impedir a mudança de status do pedido. A verificação ficou no worker.
4. **Identificação de informação sem fundamentação.** O PRD dizia que a integração era cara "porque a maioria das consultas não traz novidade". Marcos disse apenas que era lenta e cara. O trecho saiu, e as metas que não vieram da reunião foram identificadas como propostas.

**Depois que pedi a conferência com o enunciado**

5. **Complementação dos contratos HTTP.** O FDD passou a mostrar exemplos de requisição para os endpoints de configuração, histórico e replay, indicando também as operações sem corpo.

**Depois da revisão técnica**

6. **Correção da métrica de latência.** Ela incluía o tempo de resposta do cliente, que não controlamos. O FDD passou a distinguir o início do envio da duração da chamada.
7. **Rotação consecutiva de secrets.** Com duas trocas seguidas, a primeira secret poderia perder a validade antes das 24 horas prometidas. O FDD propõe recusar a segunda troca nesse intervalo. O RFC deixa a escolha em aberto, porque isso atrasa a reação a um vazamento.
8. **Ambiguidade na política de retentativas.** As "5 tentativas" e os cinco intervalos ditos na reunião não fecham entre si. Os seis envios passaram a aparecer como hipótese a confirmar nos documentos que dependem desse número.
9. **Controle de concorrência no reprocessamento.** Dois administradores poderiam solicitar o replay do mesmo evento ao mesmo tempo. A seção 5.4 do FDD propõe atualizar o registro somente se `replayedAt` estiver vazio. Apenas a operação que concluir essa atualização poderá recolocar o evento na fila, dentro da mesma transação.
10. **Recuperação de eventos em processamento.** Se a gravação do resultado falhasse com o worker ainda ativo, o evento ficaria em `PROCESSING` até o processo reiniciar. A recuperação passou a acontecer a cada ciclo.

**Após a validação final da documentação**

11. **Exceção à garantia de entrega.** O FDD prometia que toda falha terminaria em entrega ou na DLQ, mas remover um webhook apaga os eventos dele. O objetivo técnico ganhou essa ressalva, e a exclusão em cascata, que a reunião não discutiu, virou questão em aberto no RFC.
12. **Precisão do tracker.** Uma linha dizia que a secret não aparecia em nenhuma resposta, embora ela seja devolvida na criação e na rotação. Essa linha foi corrigida, e as metas, interpretações e propostas que pareciam decisões foram identificadas como tais.

## Como navegar a entrega

| Ordem | Documento | Para quê |
| --- | --- | --- |
| 1 | [PRD](docs/PRD.md) | Problema, escopo e requisitos |
| 2 | [RFC](docs/RFC.md) | Proposta técnica, alternativas e questões em aberto |
| 3 | [ADRs](docs/adrs/README.md) | As sete decisões, uma por arquivo |
| 4 | [FDD](docs/FDD.md) | Como implementar |
| 5 | [Tracker](docs/TRACKER.md) | Origem de cada item |

Com pouco tempo, leia o resumo e as [questões em aberto do RFC](docs/RFC.md#questões-em-aberto).
