---
title: "11 — Conhecimentos Específicos (Tópico 6): Testes e Qualidade de Software"
tags:
  - coren-sp
  - conhecimentos-especificos
  - testes-de-software
  - istqb
  - git
  - qualidade
---

# Seção 11: Conhecimentos Específicos — Tópico 6: Testes e Qualidade de Software

---

## 6.1 Fundamentos, Níveis e Técnicas de Teste (ISTQB CTFL v4.0)

### Cadeia Causal e Depuração
Segundo o syllabus **ISTQB CTFL v4.0 (v4.0.1)**:
- **Erro (*Error / Mistake*):** equívoco humano.
- **Defeito (*Defect / Bug*):** imperfeição introduzida no artefato ou código.
- **Falha (*Failure*):** comportamento observável fora do especificado durante a execução.
- **Testar vs. Depurar (*Debugging*):** testar evidencia falhas para expor defeitos; depurar é atividade de desenvolvimento voltada a localizar e corrigir a causa raiz.

### Os 7 Princípios de Teste
1. Testes demonstram a **presença**, não a ausência de defeitos;
2. Teste exaustivo é **impossível**;
3. **Teste antecipado (*Early Testing*)** reduz custo e esforço de correção (cobrado literalmente pela Quadrix no CREFITO-17 2026);
4. Defeitos tendem a se agrupar;
5. Testes se desgastam (**Paradoxo do Pesticida**), exigindo renovação contínua;
6. Testes dependem do contexto;
7. Ausência de defeitos não garante adequação ao negócio.

### Níveis de Teste

| Nível de Teste | Escopo Avaliado | Estratégias e Recursos Típicos |
| --- | --- | --- |
| **Unitário (Componente)** | Unidade isolada (função, método, classe) | Executado por desenvolvedores; rápido, automatizado, usa *mocks*/*stubs* |
| **Integração** | Interfaces e comunicação entre módulos ou serviços/APIs | Big Bang, Top-Down (usa *stubs* simulando módulos inferiores) e Bottom-Up (usa *drivers* simulando módulos superiores) |
| **Sistema / Funcional** | Sistema completo e integrado frente a RFs e RNFs | Ambiente espelhado de testes/homologação |
| **Aceitação** | Prontidão operacional e validação pelo negócio/usuário | UAT, testes Alfa (no ambiente do fornecedor) e Beta (com usuários em ambiente real) |

### Técnicas de Caixa-Preta, Caixa-Branca, Confirmação e Regressão
- **Técnicas de Caixa-Preta** (baseadas na especificação funcional, sem exigir conhecimento da implementação interna — cobrada literalmente pela Quadrix em CREFITO-17 2026):
  - **Particionamento de Equivalência:** classes válidas e inválidas com um representante por partição.
  - **Análise de Valor Limite (BVA):** nas fronteiras das partições — abordagem de **2 valores** (limite + adjacente fora) ou **3 valores** (adjacente dentro + limite + adjacente fora) no CTFL v4.0.
  - **Tabela de Decisão:** combinações de regras.
  - **Transição de Estados:** fluxos dependentes do histórico de estados.
- **Técnicas de Caixa-Branca (estruturais):** cobertura de instruções (*statement*) e de ramificações (*branch/decision* — **100% de cobertura de ramificação implica 100% de instruções**, mas o inverso não vale).
- **Teste de Confirmação (Reteste):** reexecuta o caso que falhou para validar a correção.
- **Teste de Regressão:** assegura que a mudança não quebrou funcionalidades existentes.

---

## 6.2 Automação de Testes, Revisão de Código e Gestão de Defeitos

- **Pirâmide de Testes:** concentra maior volume na base de testes **unitários** (rápidos e isolados), nível intermediário em **integração/APIs** e topo reduzido em **E2E/UI**.
- **Economia da automação:** automatizar um conjunto fixo de testes aumenta velocidade e repetibilidade, mas **não amplia automaticamente a cobertura** e impõe custo contínuo de manutenção dos scripts conforme a aplicação evolui.
- **TDD (*Test-Driven Development*):** ciclo **`Red → Green → Refactor`** — escreve-se um teste unitário que falha antes do código produtivo, implementa-se o mínimo para passar e refatora-se preservando os testes verdes.
- **Testes estáticos:** revisão de código (*Code Review*) e análise estática (linters, SonarQube, SAST) encontram defeitos **sem executar o código**, evoluindo em formalidade de revisões informais e *walkthroughs* até revisões técnicas por pares e inspeções formais com checklist e métricas.
- **Gestão de defeitos:** relatórios padronizados contendo identificador único, severidade, prioridade, passos de reprodução, resultado esperado vs. obtido, ambiente e status.

---

## 6.3 Versionamento com Git e Boas Práticas de Colaboração

O **Git** é um sistema de controle de versão **distribuído** no qual cada estação mantém cópia integral do histórico (item 78 do CREMESE 2025), operando em três áreas locais — **`Working Tree` → `Index / Staging Area` (`git add`) → `Repositório Local` (`git commit`)** — sincronizadas com o repositório remoto (`origin`).

| Comando Git | Semântica Oficial e Pegadinha de Prova |
| --- | --- |
| `git fetch` vs. `git pull` | `fetch` baixa atualizações do remoto **sem modificar** o branch local; `pull` combina `fetch` + `merge` (ou `rebase`) |
| `git merge` vs. `git rebase` | `merge` integra branches preservando a bifurcação no histórico; `rebase` reaplica commits sobre outra base criando histórico linear e alterando hashes (**não** deve ser usado em branches públicos compartilhados) |
| `git revert` vs. `git reset` vs. `git restore` | `git revert` cria um **novo commit** que desfaz alterações anteriores preservando o histórico (seguro em branches compartilhados); `git reset` move o ponteiro do branch reescrevendo o histórico (`--soft`, `--mixed` padrão, `--hard`); `git restore` restaura arquivos na Working Tree ou Index sem alterar o branch |
| `git cherry-pick` / `git stash` / `git reflog` | `cherry-pick` aplica um commit específico em outro branch; `stash` guarda modificações temporárias; `reflog` registra o histórico local de `HEAD` (permite recuperar commits após `reset`) |

- **Boas práticas colaborativas:** Pull Requests / Merge Requests com revisão obrigatória e *branch protection* (pipeline CI verde antes do merge), commits atômicos e semânticos, `.gitignore` protegendo credenciais e escolha coerente de fluxo (**Git Flow** para releases planejadas ou **GitHub Flow / Trunk-Based Development** para entrega contínua).

---

**Navegação:** [← 10 — Tópico 5: Bancos de Dados e Persistência](./10-esp-05-bancos-dados-persistencia.md) · [Índice](./index.md) · [Próximo: 12 — Tópico 7: Implantação e Sustentação →](./12-esp-07-implantacao-sustentacao.md)
