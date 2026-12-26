---
title: "14 — Radiografia da Banca Instituto Quadrix (2025–2026), Pegadinhas e Estratégia de Prova"
tags:
  - coren-sp
  - quadrix
  - estrategia
  - discursiva
  - pegadinhas
---

# Seção 14: Radiografia da Banca Instituto Quadrix (2025–2026), Padrões de Questões, Pegadinhas e Estratégia de Prova

---

## Perfil Empírico da Banca em Conselhos Profissionais (2025–2026)

O exame de provas aplicadas pelo **Instituto Quadrix** em 2025 e 2026 para cargos de TI e Conselhos de Enfermagem — **CRBio-01 (2026), CRQ-5 (2026), CRQ-9 (2026), CRF-PR (2026), CREFITO-17 (2026), COREN-AC (2026), CREMESE (2025), CRP-SP (2025), CFBio (2025) e CFO (2025)** — revela quatro traços operacionais consistentes:

1. **Agrupamento e divisão de itens:** os 120 itens agrupam-se sob comandos específicos ou cenários hipotéticos (subitem 11.2.1); em provas de TI com Inglês (CRBio-01 2026), os 40 itens básicos dividiram-se em **16 Português + 12 RLM + 12 Inglês**.
2. **Estilo de cobrança:** prioriza assertivas conceituais limpas e situações práticas curtas, testando precisão terminológica em vez de sintaxe obscura de frameworks.
3. **Distribuição C/E e parcimônia recursal:** no gabarito definitivo do CFBio 2025 para Analista de Sistemas (Código 401), observaram-se exatamente **60 Certos (50,0%) e 60 Errados (50,0%)** — 21C/19E em Básicos, 14C/16E em Complementares e 25C/25E em Específicos — com apenas **2 alterações** de gabarito pós-recurso (1,67%) e nenhuma anulação. Embora uma única prova não garanta paridade exata em todos os certames, isso desaconselha apostas enviesadas ("chutar tudo C" ou "tudo E") e confirma a parcimônia recursal da banca.
4. **Recursos bem fundamentados:** eventuais deslizes pontuais de redação de enunciado (como a menção imprecisa à Resolução Cofen nº 507/2016 no item 65 do COREN-AC 2026) exigem domínio rigoroso da fonte primária para interposição de recursos individualizados em **2 dias úteis (09–10/03/2027, sem limite de caracteres e sem envio de arquivos anexos)**.

---

## Modelagem Matemática da Estratégia Certo/Errado (`+1 / -1 / 0`)

No sistema de penalização da Quadrix (`+1,00` acerto, `-1,00` erro e `0,00` em branco ou marcação dupla), o valor esperado e o desvio-padrão por item com probabilidade real de acerto $p$ obedecem a:

$$\text{EV}(p) = p(+1) + (1 - p)(-1) = 2p - 1 \qquad\qquad \sigma(p) = \sqrt{4p(1 - p)}$$

- **Chute cego ($p = 50\%$):** entrega ganho esperado nulo ($\text{EV} = 0{,}00$) e injeta elevada dispersão ($\text{DP} = 4{,}47$ pontos em 20 itens), ampliando o risco de cair abaixo da nota de corte do Top 10 em AC.
- **Domínio parcial ($p \ge 65\%$):** omitir esses itens desperdiça ganho esperado relevante ($+0{,}30$ ponto por item).

### Classificação Ótima em Três Faixas (Simulados e Dia da Prova)
- **Nível 1 (alta confiança $\ge 80\%$):** **marcar sempre**.
- **Nível 2 (dúvida fundamentada por eliminação técnica, acurácia calibrada em simulados $\ge 60\%\text{–}65\%$):** **marcar**, buscando a zona competitiva de **95 a 110 itens marcados**.
- **Nível 3 (desconhecimento genuíno / chute 50/50):** **deixar em branco** para proteger o percentil inferior (P10) contra perdas de variância.

---

## Catálogo de Pegadinhas Comuns da Banca Quadrix (Evidências 2025–2026)

| Disciplina | Mecanismo Típico da Pegadinha | Evidência Literal em Provas Quadrix (2025–2026) |
| --- | --- | --- |
| **Língua Portuguesa** | Reescrita gramaticalmente correta que altera a relação sintática ou o sentido; justificativa equivocada de crase/pontuação; extrapolação por advérbio restritivo (*exclusivamente*) | CRBio-01 2026 (item 5): troca de *"a um ponto em que"* por *"a tal ponto que"* (altera relação sintática para consecutiva); COREN-AC 2026 (item 6): atribuir carga tributária *"exclusivamente"* a impostos estaduais |
| **RLM** | Ignorar permissão/proibição de repetição em contagem; confundir negação com equivalência da condicional; erro na diferença de 2ª ordem em sequências | CRQ-9 2026: sequência `5, 9, 15, 23, 33, ...` sugerindo próximo termo 43 (correto: 45); COREN-AC 2026 (item 27): equivalência contrapositiva da condicional |
| **Língua Inglesa** | Inverter sentido de *phrasal verb* ou expressão idiomática; atribuir valor de certeza absoluta ao modal `may` | CRBio-01 2026 (item 31): afirmar que *"fallen short of"* significa *"exceeded its own expectations"* (Errado) |
| **Office e IA Generativa** | Restrições inventadas em funções Excel; tratar referência mista (`$B2`) como absoluta; causa física falsa para alucinação; reduzir ML a regras fixas; confundir Transição com Animação | CAU-MA 2025: `PROCV` restrito a *"exatamente quatro colunas"* (Errado); CRQ-20 2026: `$B2` fixa linha e coluna (Errado); CRT-ES 2026: alucinação por *"superaquecimento na RAM"* (Errado); CRECI-RO 2026: ML depende *"exclusivamente de regras fixas"* (Errado) |
| **Legislação (LAI, LGPD, Cofen, 14.133)** | Inverter regra/exceção (sigilo como regra); criar grau de sigilo inexistente; condicionar todo tratamento na LGPD ao consentimento; restringir dado pessoal a sensível; retirar poder normativo do COFEN; trocar degrau de pena na Res. 507 | COREN-AC 2026: *"sigilo é regra"* na Lei 14.133 (item 54) e COFEN *"meramente consultivo"* (item 47); CRF-DF 2026: incluir grau *"moderado"* na LAI (Errado); CREFITO-17 2026: dado pessoal restrito a sensíveis (Errado); CREF-11 2026: conselho só trata dados com consentimento (Errado) |
| **Engenharia de Software e Ágil** | Misturar Scrum e Kanban; dar gestão de escopo ao Scrum Master; inverter Agregação com Composição; confundir finalidades dos diagramas UML | CREMESE 2025 (item 79): Kanban exige concluir tarefas *"antes de iniciar uma nova sprint"* (Errado); CRF-PR 2026: Scrum Master *"define escopo e aprova entregas"* (Errado); CRQ-9 2026: Composição como *"forma fraca de agregação"* (Errado); CRO-SP 2025: Diagrama de Classes descreve *"componentes físicos"* (Errado) |
| **Web, BD, Nuvem e Segurança** | Classificar HTML e CSS como linguagens de programação; atribuir manutenção da aplicação SaaS ao cliente; afirmar que um único controle neutraliza múltiplas vulnerabilidades; absolutizar NoSQL (*sempre melhor*) | CREMESE 2025: HTML e CSS chamados de *"linguagens de programação"*; CRP-SP 2025 (item 74): cliente mantém aplicação SaaS (Errado); CFO 2025: NoSQL *"sempre a melhor escolha"* e automação torna infra *"completamente segura"* (Errado); CREMESE 2025 (item 98): autenticação *"opcional"* (Errado); SQLi *"suficiente para impedir XSS e CSRF"* (Errado) |

---

## Anatomia da Prova Discursiva (Estudo de Caso) e Fórmula de Correção

Para o Código 401, a prova discursiva assume formato de **estudo de caso com múltiplos questionamentos** respondido em **texto dissertativo contínuo de 20 a 30 linhas**, valendo **100,00 pontos** com corte eliminatório em **50,00 pontos**.

### Precedentes Recentes da Quadrix em TI (3 quesitos `a`, `b`, `c`)
- **CRQ-5 2026 (Analista de Informática):** incidente de corrupção de banco de dados e falha física de armazenamento exigindo práticas de backup, procedimentos de recovery com integridade e medidas técnicas/administrativas de confiabilidade.
- **CRBio-01 2026 (Analista de TI):** aplicação do framework Scrum (responsabilidades de PO, Scrum Master e Developers, eventos e artefatos para planejamento, inspeção e adaptação).
- **CRP-SP 2025 (Especialista TIC):** conceito, técnicas de otimização de consultas SQL e exemplo prático de impacto organizacional.

### Fórmula Oficial de Pontuação (Subitem 12.3.4.4)

$$\text{Nota Discursiva} = \frac{(\text{CAC} \times 7) + (\text{OT} \times 1{,}5) + (\text{DLP} \times 1{,}5)}{0{,}3}$$

- **CAC** (Conteúdo e Atendimento ao Comando), **OT** (Organização Textual) e **DLP** (Domínio da Língua Portuguesa) variam de **`0,00` a `3,00`** (admitindo valores fracionados, como `2,50`, quando há média entre examinadores, segundo espelhos do concurso SEDES-DF 2026 da Quadrix).
- **Impacto unitário:**
  - Cada ponto inteiro de **CAC** vale **23,33 pontos** (teto: **70,00 pontos**).
  - Cada ponto inteiro de **OT** vale **5,00 pontos** (teto: **15,00 pontos**).
  - Cada ponto inteiro de **DLP** vale **5,00 pontos** (teto: **15,00 pontos**).

### Regras Anti-Zero (Subitem 12.3.4.5), Estrutura e Recurso
- Redigir em **prosa dissertativa contínua** (nunca em listas de tópicos), iniciando na **linha 1** com caneta transparente azul ou preta.
- Sem rasuras com corretivo (em erro, passar apenas um **traço simples**) e sem marcas identificadoras.
- Preencher entre **26 e 29 linhas** (margem segura acima do mínimo eliminatório de 20 linhas — só conta linha com ao menos uma palavra inteira, e espaçamento artificial zera a prova — sem ultrapassar a 30ª linha).
- **Estrutura recomendada:** introdução curta (3–4 linhas) + um parágrafo técnico aprofundado por quesito do comando (7–8 linhas cada, retomando explicitamente os termos da pergunta) + conclusão sintética (3 linhas).
- **Fase recursal (22–23/04/2027):** o **subitem 13.3 veda expressamente a redução da nota discursiva em recurso**; conferir no espelho de 20/04/2027 a conta aritmética exata, a contagem de linhas e a equivalência semântica de cada parágrafo frente ao padrão definitivo.

---

**Navegação:** [← 13 — Tópico 8: Segurança e Proteção de Dados](./13-esp-08-seguranca-protecao-dados.md) · [Índice](./index.md) · [Próximo: 15 — Checklist e Plano de Ação →](./15-checklist-plano-acao.md)
