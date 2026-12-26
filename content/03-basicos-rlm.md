---
title: "03 — Conhecimentos Básicos: Raciocínio Lógico e Matemática"
tags:
  - coren-sp
  - conhecimentos-basicos
  - rlm
  - matematica
---

# Seção 03: Conhecimentos Básicos — Raciocínio Lógico e Matemática

Em provas de nível superior da Quadrix (como **CRBio-01 2026** com 12 itens e **COREN-AC 2026** com 10 itens), Raciocínio Lógico e Matemática (RLM) estrutura-se em dois ou três blocos temáticos ligados a situações hipotéticas.

---

## 1. Matemática Básica (Subtópicos 1.1 a 1.4)

### Conjuntos Numéricos e Diagramas de Venn
Nas operações com conjuntos numéricos ($\mathbb{N}, \mathbb{Z}, \mathbb{Q}, \mathbb{I}, \mathbb{R}$), a banca aplica frequentemente **Diagramas de Venn** para 2 ou 3 conjuntos (como na prova CRQ-9 2026), regidos pelo princípio da inclusão-exclusão — sempre preenchidos **da interseção mais interna para fora**:

$$|A \cup B| = |A| + |B| - |A \cap B|$$

$$|A \cup B \cup C| = |A| + |B| + |C| - |A \cap B| - |A \cap C| - |B \cap C| + |A \cap B \cap C|$$

### Razão, Proporção, Porcentagem e Regra de Três
- **Variações percentuais sucessivas são multiplicativas:** um acréscimo de 20% seguido de desconto de 20% resulta em $1{,}2 \times 0{,}8 = 0{,}96$ (queda líquida de 4%).
- **Regra de três composta:** isolar a grandeza procurada e classificar cada variável restante como direta ou inversamente proporcional a ela.

### Funções e Equações
- **1º grau:** $f(x) = ax + b$, com raiz $x = -\frac{b}{a}$ (crescente quando $a > 0$).
- **2º grau:** $f(x) = ax^2 + bx + c$, resolvida por Bhaskara ($\Delta = b^2 - 4ac$) e com vértice em $V = \left(-\frac{b}{2a},\; -\frac{\Delta}{4a}\right)$ (mínimo se $a > 0$, máximo se $a < 0$).

### Progressões Aritméticas (PA) e Geométricas (PG)

$$a_n = a_1 + (n - 1)r \qquad\qquad S_n^{\text{PA}} = \frac{(a_1 + a_n) \cdot n}{2}$$

$$a_n = a_1 \cdot q^{n - 1} \qquad\qquad S_n^{\text{PG}} = a_1 \frac{q^n - 1}{q - 1}\;(q \neq 1) \qquad\qquad S_\infty^{\text{PG}} = \frac{a_1}{1 - q}\;(|q| < 1)$$

---

## 2. Análise Combinatória e Probabilidade (Subtópicos 2.1 e 2.2)

Problemas de contagem — especialmente senhas numéricas com restrições de dígitos distintos ou paridade — figuram entre os itens mais recorrentes da Quadrix em 2026 (CRBio-01 e COREN-AC).

| Técnica | A Ordem Importa? | Fórmula | Aplicação Típica |
| --- | --- | --- | --- |
| **Princípio Fundamental da Contagem (PFC)** | Sim (etapas) | $n_1 \times n_2 \times \cdots \times n_k$ | Senhas com/sem repetição e restrições posicionais (ex.: 5 dígitos distintos de 0 a 9 = $10 \times 9 \times 8 \times 7 \times 6 = 30.240$, item 21 do COREN-AC 2026) |
| **Permutação simples / com repetição** | Sim (todos) | $P_n = n!$ / $P_n^{a,b} = \frac{n!}{a!b!}$ | Anagramas, ordenação integral de elementos em fila |
| **Arranjo simples** | Sim (subconjunto) | $A_{n,p} = \frac{n!}{(n - p)!}$ | Escolha de cargos distintos (presidente, secretário, tesoureiro) |
| **Combinação simples** | Não | $C_{n,p} = \frac{n!}{p!(n - p)!}$ | Comissões, grupos de trabalho e subconjuntos sem hierarquia |

### Probabilidade
- **Espaços equiprováveis:** $P(A) = \frac{\text{favoráveis}}{\text{possíveis}}$
- **União:** $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
- **Complementar:** $P(\bar{A}) = 1 - P(A)$ (estratégia padrão para eventos do tipo *"pelo menos um"*).
- **Probabilidade condicional:** $P(A \mid B) = \frac{P(A \cap B)}{P(B)}$
- **Eventos independentes:** $P(A \cap B) = P(A) \cdot P(B)$ (testado na situação de *"pedra, papel e tesoura"* do CRBio-01 2026).

---

## 3. Raciocínio Lógico (Subtópicos 3.1 a 3.3)

**Proposições** são sentenças declarativas passíveis de um único valor lógico (`V` ou `F`), excluindo-se frases interrogativas, exclamativas, imperativas e sentenças abertas sem quantificador. O domínio dos cinco conectivos, suas negações e equivalências responde diretamente a itens cobrados pela Quadrix em CRBio-01 2026 e COREN-AC 2026.

| Conectivo | Notação | Regra da Tabela-Verdade | Negação Equivalente | Equivalência Clássica |
| --- | --- | --- | --- | --- |
| **Conjunção ("e")** | $p \land q$ | `V` somente se ambas `V` | $\neg p \lor \neg q$ (De Morgan) | Comutativa e associativa |
| **Disjunção inclusiva ("ou")** | $p \lor q$ | `F` somente se ambas `F` | $\neg p \land \neg q$ (De Morgan) | $\neg p \to q$ |
| **Disjunção exclusiva ("ou... ou")** | $p \veebar q$ | `V` somente se valores diferentes | $p \leftrightarrow q$ | $(p \land \neg q) \lor (\neg p \land q)$ |
| **Condicional ("Se... então")** | $p \to q$ | `F` somente se `V → F` | $p \land \neg q$ (mantém 1ª e nega 2ª) | Contrapositiva: $\neg q \to \neg p$; Disjunção: $\neg p \lor q$ |
| **Bicondicional ("se e somente se")** | $p \leftrightarrow q$ | `V` somente se valores iguais | $p \veebar q$ | $(p \to q) \land (q \to p)$ |

### Diagramas Lógicos, Argumentação e Verdades/Mentiras
- **Proposições categóricas:**
  - Negação de *"Todo A é B"* ($A \subseteq B$) → **"Algum A não é B"** (jamais *"Nenhum A é B"*).
  - Negação de *"Nenhum A é B"* → **"Algum A é B"**.
- **Argumentação:** um argumento **dedutivo** é válido quando a verdade das premissas torna impossível a falsidade da conclusão (independentemente de as premissas serem faticamente verdadeiras), ao passo que a **indução** produz generalizações prováveis.
- **Verdades e mentiras (CRBio-01 2026):** a resolução mais rápida consiste em identificar **pares de declarações contraditórias** entre si.

---

## 4. Raciocínio Analítico e Espacial (Subtópicos 4.1 e 4.2)

- **Sequências numéricas, verbais e espaciais:** sempre teste diferenças de 1ª e 2ª ordens antes de buscar padrões exóticos.
  - *Exemplo real (CRQ-9 2026):* na sequência `5, 9, 15, 23, 33, ...`, os incrementos são `+4, +6, +8, +10`, levando ao próximo termo `33 + 12 = 45` (e não `43`, como afirmou o item falso).
- Inclui ainda **tabelas de associação lógica**, **calendários por aritmética modular ($\bmod 7$)** e **visualização de planificações e rotações espaciais**.

---

## 5. Análise de Dados (Subtópicos 5.1 e 5.2) e 6. Matemática Financeira (Subtópicos 6.1 e 6.2)

### Estatística Básica e Gráficos
- **Média aritmética:** soma dos valores dividida por $n$ (sensível a valores extremos).
- **Mediana:** exige ordenação prévia do conjunto (termo central se $n$ for ímpar; média dos dois centrais se $n$ for par).
- **Moda:** valor de maior frequência.
- **Gráficos de setores (COREN-AC 2026):** cada $1\%$ corresponde a $3{,}6^\circ$:
  $$\theta = \frac{\text{parte}}{\text{total}} \times 360^\circ$$

### Matemática Financeira
Aplicada pela Quadrix em contratos de TI (como na prova CREMESE 2025 para Analista de Sistemas) e em questões do CONTER 2026:

- **Juros simples:** $J = C \cdot i \cdot t$ e $M = C(1 + i \cdot t)$, com taxas proporcionais equivalentes.
- **Juros compostos:** $M = C(1 + i)^t$, cujas taxas equivalentes seguem $1 + i_{\text{maior}} = (1 + i_{\text{menor}})^k$ (ex.: $10\%$ a.m. em 2 meses gera $1{,}1^2 - 1 = 21\%$, e não $20\%$).
- **Descontos simples:**
  - **Desconto comercial (bancário / por fora):** incide sobre o valor nominal $N$:
    $$D_c = N \cdot d \cdot t \qquad\qquad A_c = N(1 - d \cdot t)$$
  - **Desconto racional (real / por dentro):** incide sobre o valor atual $A_r$:
    $$D_r = A_r \cdot i \cdot t \qquad\qquad A_r = \frac{N}{1 + i \cdot t}$$
  - **Relação entre os dois (mesma taxa e prazo):** sempre vale $D_c > D_r$ e $D_c = D_r(1 + i \cdot t)$.

---

**Navegação:** [← 02 — Língua Portuguesa](./02-basicos-lingua-portuguesa.md) · [Índice](./index.md) · [Próximo: 04 — Língua Inglesa →](./04-basicos-lingua-inglesa.md)
