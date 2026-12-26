---
title: "07 — Conhecimentos Específicos (Tópico 2): Engenharia de Software e Métodos Ágeis"
tags:
  - coren-sp
  - conhecimentos-especificos
  - engenharia-de-software
  - uml
  - scrum
  - kanban
---

# Seção 07: Conhecimentos Específicos — Tópico 2: Engenharia de Software e Métodos Ágeis

---

## 2.1 Ciclo de Vida e Engenharia de Requisitos

### Modelos de Ciclo de Vida
Percorrem um espectro entre previsibilidade e adaptabilidade:
- **Cascata (*Waterfall*):** impõe fases sequenciais estanques; só se justifica quando os requisitos são estáveis e totalmente conhecidos de início.
- **Incremental:** entrega parcelas funcionais sucessivas.
- **Iterativo / Evolutivo:** refina o produto por ciclos e protótipos.
- **Espiral (Boehm):** ancora cada iteração na análise explícita de riscos.
- **Modelos Ágeis:** priorizam entregas frequentes de valor e resposta rápida a mudanças.

### Engenharia de Requisitos
- **Atividades:**
  1. **Elicitação:** entrevistas, workshops, prototipação, observação, análise documental e questionários.
  2. **Análise e negociação:** resolução de ambiguidades, conflitos e priorização.
  3. **Especificação:** casos de uso, histórias de usuário no formato *"Como [persona], quero [ação], para [valor]"* e critérios de aceitação.
  4. **Validação e gerenciamento:** revisões e rastreabilidade.
- **Classificação:**
  - **Requisitos Funcionais (RF):** descrevem os serviços e regras de negócio que o sistema deve executar.
  - **Requisitos Não Funcionais (RNF):** estabelecem restrições e atributos de qualidade (desempenho, segurança, confiabilidade, usabilidade e conformidade).

### Qualidade de Produto — ISO/IEC 25010:2023
A norma vigente **ISO/IEC 25010:2023** (revisão da edição de 2011) organiza a qualidade de produto de software em **9 características**:
1. **Adequação Funcional**
2. **Eficiência de Desempenho**
3. **Compatibilidade**
4. **Capacidade de Interação (*Interaction Capability*)** — antiga *Usabilidade*
5. **Confiabilidade**
6. **Segurança**
7. **Manutenibilidade**
8. **Flexibilidade (*Flexibility*)** — antiga *Portabilidade*
9. **Segurança Operacional (*Safety*)** — adicionada na revisão de 2023

---

## 2.2 Modelagem com UML 2.5.1

Padronizada pelo **OMG**, a especificação atual **UML 2.5.1** unificou os documentos de Infraestrutura e Superestrutura e organiza **14 diagramas** em dois conjuntos:
- **7 Estruturais:** Classes, Objetos (especificações de instância), Componentes, Implantação, Pacotes, Estrutura Composta e Perfil.
- **7 Comportamentais:** Casos de Uso, Atividades, Máquina de Estados e os **4 Diagramas de Interação** (Sequência, Comunicação, Visão Geral de Interação e Tempo).

O edital focaliza três diagramas principais:

| Diagrama UML | Categoria | Semântica e Regras Críticas (Foco da Quadrix) |
| --- | --- | --- |
| **Casos de Uso** | Comportamental | Captura o escopo funcional sob a perspectiva externa. Atores (pessoas, sistemas externos ou dispositivos) posicionam-se **fora** da fronteira do sistema e casos de uso (elipses) **dentro**. Direção das dependências: `<<include>>` (comportamento obrigatório/reutilizado) aponta do **caso de uso base → incluído**; `<<extend>>` (comportamento opcional em ponto de extensão) aponta do **caso de uso extensor → base** |
| **Classes** | Estrutural (Estático) | Representa classes (Nome, Atributos e Operações), visibilidades (`+` público, `-` privado, `#` protegido, `~` pacote) e relacionamentos: Associação, Dependência (tracejada), Generalização/Herança (triângulo vazado), Realização de Interface (tracejada + triângulo vazado), **Agregação** (losango vazado — relação todo-parte fraca/compartilhada, a parte existe independentemente) e **Composição** (losango preenchido — relação todo-parte forte/exclusiva com ciclo de vida acoplado; pegadinha literal na prova CRQ-9 2026) |
| **Sequência** | Comportamental (Interação) | Modela a ordem cronológica vertical das mensagens trocadas entre participantes (*lifelines*) em um cenário específico. Distingue mensagem síncrona (seta cheia), assíncrona (seta aberta), retorno (tracejada), destruição (`X`) e fragmentos combinados (`alt`, `opt`, `loop`, `par`). Não se confunde com o Diagrama de Classes (pegadinha Quadrix) |

---

## 2.3 Documentação e Manutenção de Software

- **Documentação de engenharia:** ADRs (registros de decisões arquiteturais), especificações OpenAPI, guias operacionais e diagramas essenciais existem para sustentar a manutenibilidade sem gerar artefatos obsoletos desconectados do código.
- **Tipos de manutenção — ISO/IEC/IEEE 14764:2022:**
  1. **Corretiva:** reparo de defeitos e falhas descobertos em produção.
  2. **Adaptativa:** adequação a mudanças do ambiente externo (novo SO, migração em nuvem ou mudança legal/tributária).
  3. **Perfectiva:** evolução de desempenho, experiência do usuário ou manutenibilidade, incluindo refatoração e melhoria de documentação.
  4. **Preventiva:** identificação e correção de pontos frágeis ou falhas latentes antes que se manifestem como incidentes críticos.

---

## 2.4 Métodos Ágeis: Scrum e Kanban

### Scrum (*Scrum Guide 2020* — tema da discursiva do CRBio-01 2026)
- **Fundamentos:** empirismo (**Transparência, Inspeção e Adaptação**) e pensamento Lean.
- **Scrum Team** (unidade coesa sem subtimes ou hierarquias — **3 responsabilidades**):
  - **Product Owner:** uma única pessoa que maximiza o valor do produto e gerencia/ordena o *Product Backlog*.
  - **Scrum Master:** promove a eficácia do Scrum, remove impedimentos e facilita eventos — **jamais** define escopo ou aprova entregas técnicas (pegadinha literal da Quadrix em CRF-PR 2026).
  - **Developers:** criam o *Sprint Backlog*, asseguram qualidade pela *Definition of Done* e adaptam o plano diariamente.
- **5 Eventos** (todos dentro do contêiner **Sprint**, de duração de até 1 mês):
  1. **Sprint** (contêiner);
  2. **Sprint Planning** (timebox máximo de 8 horas para Sprint de 1 mês);
  3. **Daily Scrum**;
  4. **Sprint Review**;
  5. **Sprint Retrospective**.
- **3 Artefatos e seus Compromissos Oficiais (Scrum Guide 2020):**
  - *Product Backlog* → **Product Goal**
  - *Sprint Backlog* → **Sprint Goal**
  - *Increment* → **Definition of Done (DoD)**

### Kanban
- Método evolutivo de gestão de **fluxo contínuo**, **sem papéis fixos nem Sprints obrigatórias**.
  - *Pegadinha comprovada da Quadrix (CREMESE 2025, item 79):* *"No método Kanban, todas as tarefas devem ser finalizadas antes de iniciar uma nova sprint"* → **Errado**.
- **Práticas centrais:** visualizar o trabalho, limitar o trabalho em progresso (**WIP**) para expor gargalos, gerir fluxo puxado (*pull*), explicitar políticas de transição e acompanhar métricas no **Cumulative Flow Diagram (CFD)**:
  - **Lead Time:** do pedido à entrega.
  - **Cycle Time:** do início da execução à entrega.
  - **Throughput:** vazão por período.
- **Lei de Little:**

$$\text{Lead Time} = \frac{\text{WIP}}{\text{Throughput}}$$

---

**Navegação:** [← 06 — Tópico 1: Administração, Ética e Legislação](./06-esp-01-administracao-etica-legislacao.md) · [Índice](./index.md) · [Próximo: 08 — Tópico 3: Programação, Web e Mobile →](./08-esp-03-programacao-web-mobile.md)
