# DEMATOS PLANNER IA — Assistente Inteligente de Planejamento

**Autor:** Flávio Dematos  
**Ferramentas:** Notion e ChatGPT  
**Projeto de demonstração:** DRONE EXPRESS (dados fictícios de demonstração)

## 1. O problema que o assistente resolve

Muitas pessoas têm um objetivo, mas travam na hora de transformar a ideia em ação: não sabem por onde começar, não definem prazos, não encaixam as tarefas na rotina e abandonam o plano no primeiro obstáculo.

O **DEMATOS PLANNER IA** resolve isso juntando duas peças:

1. **Um Planner no Notion**, onde o objetivo, o plano de ação, a rotina, os obstáculos e o acompanhamento ficam registrados e visíveis.
2. **Cinco habilidades reutilizáveis de IA**, com instruções prontas, que ensinam a IA a conduzir cada etapa do método — sem precisar repetir prompts longos a cada conversa.

**Diferencial:** as habilidades foram escritas para **qualquer objetivo** (estudo, carreira ou negócio), e não só para o projeto de demonstração. O objetivo muda; o método continua pronto. Além disso, a habilidade de revisão foi instruída a **não inventar progresso**: quando uma informação não foi fornecida, ela marca como “não informado”, em vez de presumir tarefas concluídas ou percentuais.

## 2. Recursos utilizados e por que foram escolhidos

### Notion — o Planner

- **Bases de dados** para guardar objetivos, tarefas, rotina, obstáculos e revisões de forma estruturada.
- **Propriedades** (status, prioridade, prazo) para enxergar o que está pendente, atrasado ou concluído.
- **Relações entre bases** para ligar cada tarefa, obstáculo e revisão ao seu objetivo.
- **Visualizações** em tabela, quadro (kanban por status) e calendário (por prazo).
- Escolhido porque centraliza o plano num lugar só, é visual e funciona no plano gratuito.

### ChatGPT — as habilidades

- **Instruções reutilizáveis** (habilidades) que definem o papel da IA em cada etapa do método.
- **Prompts de ativação** curtos, que acionam cada habilidade com o objetivo do momento.
- Escolhido porque interpreta objetivos escritos em linguagem natural, quebra o objetivo em tarefas, sugere prazos realistas, antecipa obstáculos e revisa o andamento a partir dos dados do Planner.

O fluxo de trabalho é: a IA ajuda a **pensar e estruturar**; o Notion guarda o **registro oficial** do plano. A cada revisão, os dados atualizados do Planner alimentam a próxima conversa com a IA.

## 3. Estrutura do Planner no Notion

O Planner se chama **PLANNER — DRONE EXPRESS** na demonstração e é composto por cinco bases de dados relacionadas.

### 3.1 Objetivos

| Propriedade | Tipo | Descrição |
|---|---|---|
| Objetivo | Título | Nome do objetivo |
| Descrição | Texto | O que se quer alcançar e por quê |
| Resultado esperado | Texto | Como saber que o objetivo foi atingido |
| Prazo final | Data | Data limite do objetivo |
| Status | Seleção | Não iniciado, Em andamento, Concluído, Pausado |
| Prioridade | Seleção | Alta, Média, Baixa |

### 3.2 Plano de Ação (Tarefas)

| Propriedade | Tipo | Descrição |
|---|---|---|
| Tarefa | Título | Nome da atividade |
| Objetivo | Relação | Liga a tarefa ao objetivo (base Objetivos) |
| Etapa | Seleção | Fase do projeto |
| Prazo | Data | Data prevista de conclusão |
| Prioridade | Seleção | Alta, Média, Baixa |
| Status | Seleção | Pendente, Em andamento, Concluída |
| Tempo estimado | Número | Horas previstas para a tarefa |
| Observações | Texto | Dificuldades e alternativas |

Visualizações: **tabela** (visão geral), **quadro por Status** (acompanhamento visual) e **calendário por Prazo** (prazos no mês).

### 3.3 Rotina

| Propriedade | Tipo | Descrição |
|---|---|---|
| Dia da semana | Seleção | Segunda a domingo |
| Horário | Texto | Faixa de horário reservada |
| Horas disponíveis | Número | Tempo real disponível no dia |
| Objetivo | Relação | Liga o bloco de rotina ao objetivo |
| Observações | Texto | Compromissos que afetam o dia |

Na demonstração, a rotina considerada foi de **2 horas diárias**.

### 3.4 Obstáculos e Alternativas

| Propriedade | Tipo | Descrição |
|---|---|---|
| Obstáculo | Título | Dificuldade prevista |
| Objetivo | Relação | Liga o obstáculo ao objetivo |
| Tarefa afetada | Relação | Tarefa do plano que pode ser impactada |
| Solução | Texto | O que fazer se o obstáculo acontecer |
| Prevenção | Texto | Medida para evitar o obstáculo |
| Status | Seleção | Previsto, Ocorreu, Resolvido |

### 3.5 Acompanhamento (Revisões)

| Propriedade | Tipo | Descrição |
|---|---|---|
| Revisão | Título | Nome/data da revisão |
| Data da revisão | Data | Quando a revisão foi feita |
| Objetivo | Relação | Liga a revisão ao objetivo |
| Tarefas concluídas | Número | Quantidade informada na revisão |
| Pendências | Texto | O que falta realizar |
| Pontos de atenção | Texto | Atrasos e riscos identificados |
| Próximos passos | Texto | Ações combinadas para o período seguinte |

### Relações entre as bases

```mermaid
flowchart LR
    O[Objetivos] --> T[Plano de Ação]
    O --> R[Rotina]
    O --> OB[Obstáculos e Alternativas]
    O --> A[Acompanhamento]
    OB -. tarefa afetada .-> T
```

Cada tarefa, bloco de rotina, obstáculo e revisão aponta para um objetivo. Assim, ao abrir um objetivo no Notion, é possível ver tudo o que pertence a ele: o plano, o tempo reservado, os riscos previstos e o histórico de revisões.

## 4. As cinco habilidades

Cada habilidade tem: **nome, descrição, instrução aplicada** (o texto que ensina a IA) e **comando de ativação** (o prompt curto usado no teste). As instruções foram escritas de forma genérica, para servirem a qualquer objetivo; os comandos de ativação abaixo mostram o uso com o projeto de demonstração.

### Skill 1 — Esclarecer e registrar o objetivo

**Descrição:** transforma uma ideia vaga em um objetivo claro, com resultado esperado e recursos necessários, pronto para ser registrado na base Objetivos do Planner.

**Instrução aplicada:**

> Você é o DEMATOS PLANNER IA. Sua função nesta habilidade é esclarecer e registrar objetivos. Ao receber uma ideia do usuário: 1) identifique o objetivo principal em uma frase; 2) descreva o resultado esperado de forma verificável; 3) liste os recursos necessários (tempo, ferramentas, conhecimento, pessoas); 4) aponte o que ainda está indefinido e faça no máximo três perguntas para esclarecer; 5) apresente o objetivo organizado nos campos: Objetivo, Descrição, Resultado esperado, Prazo sugerido e Prioridade, pronto para registrar no Planner. Não invente informações que o usuário não forneceu; marque como “a definir”.

**Comando de ativação usado no teste:**

> Quero desenvolver um sistema de simulação de entregas por drones utilizando Python. Ajude-me a definir esse objetivo.

**Resultado do teste:** o objetivo foi definido como desenvolver uma aplicação em Python capaz de simular entregas por drones, permitindo acompanhar destinos, trajetos, bateria e valores das entregas, com resultado esperado e recursos identificados.

### Skill 2 — Transformar o objetivo em plano de ação

**Descrição:** quebra o objetivo em tarefas ordenadas, com prazos e prioridades, prontas para entrar na base Plano de Ação.

**Instrução aplicada:**

> Você é o DEMATOS PLANNER IA. Sua função nesta habilidade é transformar um objetivo já definido em plano de ação. Ao receber o objetivo: 1) divida o trabalho em etapas lógicas; 2) quebre cada etapa em tarefas concretas e executáveis; 3) ordene as tarefas pela ordem de execução, respeitando dependências (o que precisa vir antes); 4) atribua prioridade Alta, Média ou Baixa a cada tarefa; 5) sugira um prazo para cada tarefa dentro do prazo final do objetivo; 6) apresente o resultado em uma tabela com as colunas Tarefa, Etapa, Prazo e Prioridade, pronta para registrar no Planner. Mantenha o plano enxuto: prefira poucas tarefas claras a uma lista longa e confusa.

**Comando de ativação usado no teste:**

> Com base no objetivo definido para o projeto DRONE EXPRESS, crie um plano de ação com as principais tarefas necessárias para desenvolver o sistema de simulação de entregas por drones em Python. Organize as tarefas em ordem de execução, atribua prioridades e defina datas para cada etapa. Apresente o resultado em uma tabela.

**Resultado do teste:** plano de ação estruturado em dez tarefas, com prazos e prioridades (ver seção 5.2).

### Skill 3 — Adaptar o plano à rotina

**Descrição:** encaixa as tarefas do plano no tempo real disponível, evitando sobrecarga e ajustando prazos quando necessário.

**Instrução aplicada:**

> Você é o DEMATOS PLANNER IA. Sua função nesta habilidade é adaptar o plano de ação à rotina do usuário. Ao receber o plano: 1) identifique quantas horas estão disponíveis por dia e em quais dias; 2) considere compromissos e outras atividades informadas; 3) distribua as tarefas conforme o tempo disponível, respeitando prioridades e dependências; 4) ajuste os prazos quando o tempo não for suficiente, explicando o motivo; 5) evite sobrecarga: nunca aloque mais horas do que as disponíveis; 6) apresente um cronograma realista em tabela com Dia, Atividade e Tempo estimado, indicando quais prazos foram ajustados.

**Comando de ativação usado no teste:**

> Com base no plano de ação do projeto DRONE EXPRESS, adapte as tarefas à minha rotina. Organize as atividades considerando os dias disponíveis, as horas de trabalho e as prioridades. Apresente um cronograma realista e indique quais tarefas precisam ter seus prazos ajustados.

**Resultado do teste:** cronograma distribuído em blocos diários compatíveis com a rotina de 2 horas por dia (ver seção 5.3).

### Skill 4 — Antecipar obstáculos e definir alternativas

**Descrição:** prevê dificuldades técnicas, de equipamento e de tempo, e registra para cada uma uma solução prática e uma medida preventiva.

**Instrução aplicada:**

> Você é o DEMATOS PLANNER IA. Sua função nesta habilidade é antecipar obstáculos. Ao receber um plano de ação: 1) analise as tarefas do planejamento; 2) identifique possíveis problemas técnicos, limitações de equipamentos e dificuldades de tempo; 3) para cada obstáculo, apresente uma solução prática (o que fazer se acontecer) e uma medida preventiva (como evitar); 4) organize o resultado em uma tabela com Obstáculo, Solução e Prevenção, pronta para registrar na base Obstáculos e Alternativas do Planner.

**Comando de ativação usado no teste:**

> Analise o planejamento do projeto DRONE EXPRESS, desenvolvido em Python, e identifique cinco possíveis obstáculos que possam atrasar ou impedir o desenvolvimento. Para cada obstáculo, apresente uma solução prática e uma medida preventiva. Organize o resultado em uma tabela.

**Resultado do teste:** cinco obstáculos identificados, com soluções e prevenções (ver seção 5.4 e o print na seção 6).

### Skill 5 — Revisar o progresso

**Descrição:** acompanha o andamento, compara prazos planejados com o status informado, aponta atrasos e recomenda os próximos passos — sem inventar progresso.

**Instrução aplicada:**

> Você é o DEMATOS PLANNER IA. Sua função nesta habilidade é revisar o progresso do objetivo. Ao receber as informações do projeto: 1) organize as tarefas por status: concluída, em andamento ou pendente; 2) compare os prazos planejados com o andamento informado; 3) identifique possíveis atrasos e obstáculos; 4) sugira ações para manter o projeto organizado; 5) apresente um resumo claro do progresso. Importante: não invente tarefas concluídas, datas ou percentuais. Quando uma informação não for fornecida, marque como “não informado”.

**Comando de ativação usado no teste:**

> Atue como DEMATOS PLANNER IA e faça uma revisão do progresso do projeto DRONE EXPRESS. Considere o cronograma de dez tarefas, os prazos definidos e a rotina de duas horas diárias. Como ainda não informei o status individual das tarefas, indique quais informações precisam ser atualizadas, apresente um modelo de acompanhamento e recomende os próximos passos.

**Resultado do teste:** quadro de acompanhamento das dez tarefas com status “não informado”, lista do que precisa ser atualizado, pontos de atenção e recomendações (ver seção 5.5 e o print na seção 6).

## 5. Demonstração prática — DRONE EXPRESS

O objetivo escolhido para demonstrar o assistente foi o **DRONE EXPRESS**: um sistema de simulação de entregas por drones desenvolvido em Python, pensado para um mercado fictício de bairro que quer estudar entregas rápidas. Todos os dados desta demonstração são fictícios e servem apenas para mostrar o método funcionando. O objetivo não precisava ser concluído — apenas ter o planejamento estruturado.

### 5.1 Objetivo esclarecido (Skill 1)

Desenvolver uma aplicação em Python capaz de simular entregas por drones, permitindo acompanhar destinos, trajetos, bateria e valores das entregas. Resultado esperado: um protótipo funcional de simulação, com interface gráfica, cálculo de rotas, controle de bateria e cálculo financeiro das entregas.

### 5.2 Plano de ação (Skill 2)

| Nº | Tarefa | Prazo | Prioridade |
|---|---|---|---|
| 1 | Definir funcionalidades | 04/12/2026 | Alta |
| 2 | Preparar ambiente Python | 05/12/2026 | Alta |
| 3 | Planejar interface gráfica | 07/12/2026 | Alta |
| 4 | Planejar rotas | 08/12/2026 | Média |
| 5 | Planejar bateria | 09/12/2026 | Média |
| 6 | Planejar sistema financeiro | 10/12/2026 | Média |
| 7 | Integrar funcionalidades | 11/12/2026 | Alta |
| 8 | Realizar testes | 14/12/2026 | Alta |
| 9 | Revisar planejamento | 15/12/2026 | Média |
| 10 | Documentar projeto | 17/12/2026 | Alta |

### 5.3 Rotina adaptada (Skill 3)

Rotina considerada: **2 horas diárias** de dedicação ao projeto.

| Dia | Atividade | Tempo estimado |
|---|---|---|
| Segunda-feira | Definir funcionalidades | 1 hora |
| Terça-feira | Preparar ambiente Python | 2 horas |
| Quarta-feira | Planejar interface gráfica | 1 hora |
| Quinta-feira | Planejar rotas | 1 hora |
| Sexta-feira | Planejar bateria | 1 hora |
| Sábado | Planejar sistema financeiro | 2 horas |

As tarefas seguintes (integração, testes, revisão e documentação) seguem a mesma lógica de blocos diários, respeitando a ordem de execução e as prioridades do plano.

### 5.4 Obstáculos e alternativas (Skill 4)

| Obstáculo | Solução | Prevenção |
|---|---|---|
| Erros no Python | Analisar e corrigir o código | Testar cada etapa |
| Problemas com Pygame | Verificar a instalação | Conferir o ambiente virtual |
| Computador lento | Dividir o projeto em partes | Monitorar os recursos |
| Dificuldade com rotas | Simplificar os trajetos | Começar com poucas cidades |
| Falta de tempo | Reorganizar as tarefas | Manter a rotina de estudos |

### 5.5 Revisão de progresso (Skill 5)

Na revisão de demonstração, o status individual das tarefas ainda não havia sido informado. Seguindo a instrução da habilidade, o assistente **não inventou progresso**: apresentou o quadro de acompanhamento com status “não informado”, indicou quais informações precisam ser atualizadas (tarefas concluídas, em andamento e pendentes, dificuldades encontradas e tempo utilizado), apontou pontos de atenção — como confirmar o andamento da primeira tarefa, cujo prazo era o mais próximo — e recomendou atualizar o status no Notion, manter a rotina de 2 horas diárias, registrar dificuldades durante o desenvolvimento, priorizar as tarefas de prioridade alta e revisar o planejamento sempre que houver mudanças.

## 6. Evidências dos testes

Prints do Planner e dos testes das habilidades, sem dados pessoais ou confidenciais:

### Planner no Notion — DeMatos Planner IA

Página do Planner com o objetivo do DRONE EXPRESS registrado (descrição, prioridade alta, status e data), seguida da seção do Plano de Ação.

![Planner DeMatos Planner IA no Notion](images/planner-notion.png)

### Teste da Skill 4 — Antecipar obstáculos

![Resultado do teste da Skill 4](images/teste-skill-4-obstaculos.png)

### Teste da Skill 5 — Revisar progresso

![Resultado do teste da Skill 5](images/teste-skill-5-revisao.png)

## 7. Resultados esperados e conclusão

Com o assistente em uso, espera-se:

- melhor organização dos projetos;
- controle das tarefas e dos prazos;
- identificação antecipada de obstáculos;
- melhor aproveitamento do tempo disponível;
- acompanhamento contínuo do progresso, sem dados inventados.

O DEMATOS PLANNER IA demonstra como o ChatGPT e o Notion podem trabalhar em conjunto: a IA conduz o método de planejamento por meio das cinco habilidades, e o Notion guarda o plano de forma estruturada e visual. Como as habilidades servem para qualquer objetivo, o próximo objetivo já começa com o método pronto — basta esclarecer, planejar, adaptar à rotina, antecipar obstáculos e revisar.
