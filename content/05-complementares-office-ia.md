---
title: "05 — Conhecimentos Complementares: Pacote Office e Inteligência Artificial"
tags:
  - coren-sp
  - conhecimentos-complementares
  - pacote-office
  - ia-generativa
---

# Seção 05: Conhecimentos Complementares — Pacote Office e Inteligência Artificial

Esta seção concentra **30 itens (25% da Prova Objetiva)** sobre apenas quatro subtemas (Word, Excel, PowerPoint e IA Generativa) e impõe o **maior piso eliminatório relativo** da prova objetiva: **8 pontos líquidos em 30 (26,67%)**, o que demanda ao menos **19 acertos** se todos os 30 itens forem marcados. Para profissionais de desenvolvimento de sistemas, negligenciar detalhes da interface em português do Pacote Office e da governança de IA no setor público representa risco eliminatório desnecessário.

---

## 1. Microsoft Word (Subtópico 1)

Referência: **Microsoft 365 / Word 2019–2024 em português**.

- **Estilos e Sumário:** a formatação estruturada por Estilos (`Página Inicial → Estilos`) assegura consistência visual e gera automaticamente o Sumário (`Referências → Sumário`).
- **Paginação e Seções:**
  - **Quebra de Página:** força o salto para a página seguinte mantendo a mesma configuração estrutural.
  - **Quebra de Seção:** permite alternar orientação (retrato/paisagem), colunas e cabeçalhos/rodapés independentes ao desmarcar **Vincular ao Anterior**.
  - Em `Inserir → Cabeçalho/Rodapé`, destacam-se as opções **Primeira Página Diferente** (omitir cabeçalho na capa) e **Páginas Ímpares e Pares Diferentes**.
- **Controlar Alterações (`Revisão → Controlar Alterações`):** alvo frequente da Quadrix (CRF-PR 2026, CRC-SP 2025 e CRP 2025). Exclusões aparecem tachadas e adições sublinhadas por cor de autor.
  - **Pegadinha crítica:** **desativar** o Controlar Alterações apenas interrompe o registro de novas edições, mas **não remove nem aceita automaticamente** as marcações anteriores, que só desaparecem quando explicitamente aceitas ou rejeitadas.
  - **Modos de exibição:** *Marcação Simples* (linha vermelha na margem) e *Todas as Marcações* (exibição completa na página ou em balões).
- **PDF:** a exportação (`Arquivo → Exportar → Criar Documento PDF/XPS` ou `Salvar Como`) preserva o layout; inversamente, o Word pode abrir um PDF para edição gerando uma **cópia convertida sem modificar o arquivo PDF original**.
- **Atalhos nativos do Word PT-BR (atenção a devs acostumados a IDEs em inglês):**
  - `Ctrl+B` — **Salvar** (não é negrito!)
  - `Ctrl+N` — **Negrito**
  - `Ctrl+S` — **Sublinhado** (não é salvar!)
  - `Ctrl+T` — **Selecionar todo o texto**
  - `Ctrl+L` — **Localizar**
  - `Ctrl+U` — **Substituir**
  - `Ctrl+Z` — **Desfazer**
  - `Ctrl+Y` — **Repetir / Refazer**
  - `Ctrl+K` — **Inserir hiperlink**

---

## 2. Microsoft Excel (Subtópico 2)

### Referências e Operadores (Excel PT-BR)
- **Referências de célula (CRQ-20 2026):**
  - **Relativa** (`B2`): ajusta linha e coluna ao copiar.
  - **Absoluta** (`$B$2`): trava coluna e linha.
  - **Mista:** `$B2` fixa apenas a coluna B (linha varia); `B$2` fixa apenas a linha 2 (coluna varia).
  - Alternáveis ciclicamente pela tecla `F4`.
- **Operadores de intervalo:**
  - Dois-pontos (`:`): intervalo contínuo (`A1:A5`).
  - Ponto e vírgula (`;`): separador de argumentos.
  - Espaço (` `): operador de interseção.

### Funções Essenciais e de Busca
- **Matemáticas, estatísticas e lógicas:** `SOMA`, `MÉDIA`, `MÁXIMO`, `MÍNIMO`, `MAIOR(matriz; k)`, `MENOR(matriz; k)`, `CONT.NÚM` (apenas números), `CONT.VALORES` (não vazias), `CONTAR.VAZIO`, `CONT.SE` (conta por critério — **não** obtém o maior valor, pegadinha real da Quadrix), `SOMASE`, `SOMASES`, `SE(teste; se_verdadeiro; se_falso)`, `E`, `OU`, `NÃO` e `SEERRO(valor; valor_se_erro)`, que intercepta `#N/D`, `#VALOR!`, `#REF!`, `#DIV/0!`, `#NÚM!`, `#NOME?` e `#NULO!` (cobrada pela Quadrix no CONTER 2026).
- **`PROCV(valor; matriz_tabela; núm_índice_coluna; [procurar_intervalo])`:** procura exclusivamente na **primeira coluna à esquerda** da matriz — sem exigir quantidade fixa de colunas ou valores numéricos (pegadinha literal da Quadrix em CAU-MA 2025) — e assume **correspondência aproximada (`VERDADEIRO`)** se o 4º argumento for omitido.
- **`PROCX` (Excel 365 / 2021+, indisponível no Excel 2016 e 2019):** pesquisa em qualquer direção (inclusive à esquerda e horizontalmente, substituindo `PROCV` e `PROCH`), adota **correspondência exata (`0`)** por padrão, aceita argumento nativo `[se_não_encontrada]` e retorna matrizes com múltiplas colunas.

### Códigos de Erro do Excel

| Código / Símbolo no Excel | Causa Oficial (Documentação Microsoft) |
| --- | --- |
| `#DIV/0!` | Divisão por zero (`0`) ou por célula vazia |
| `#N/D` | Valor de pesquisa não encontrado (ex.: em `PROCV`, `PROCX`, `CORRESP`) |
| `#NOME?` | Nome de função ou intervalo escrito incorretamente, ou texto sem aspas na fórmula |
| `#VALOR!` | Tipos de dados incompatíveis na operação (ex.: operador `+` aplicado a texto e número) |
| `#REF!` | Referência de célula inválida (ex.: linha ou coluna referenciada foi excluída) |
| `#NÚM!` | Valor numérico inválido em função ou operação matemática |
| `#NULO!` | Interseção especificada com espaço entre duas áreas que não se cruzam |
| `###` | **Não é erro de fórmula:** indica apenas largura de coluna insuficiente para exibir o valor |

### Classificação, Filtros, Tabela Dinâmica e Gráficos
- **Classificação e filtragem:** ocultam temporariamente registros fora do critério **sem excluí-los**.
- **Tabela Dinâmica (`Inserir → Tabela Dinâmica`):** agrega, cruza e resume grandes bases por *Linhas*, *Colunas*, *Valores* e *Filtros* sem alterar os dados de origem.
- **Gráficos:** barras/colunas comparam categorias; linhas exibem evolução temporal; pizza representa proporções de um todo; dispersão evidencia correlação entre duas séries numéricas.

---

## 3. Microsoft PowerPoint (Subtópico 3)

- **Faixa de Opções:** Página Inicial, Inserir, Design, Transições, Animações, Apresentação de Slides, Revisão e Exibir.
- **Slide Mestre (`Exibir → Slide Mestre`):** define centralizadamente fontes, cores, logotipos, rodapés e layouts propagados a todos os slides vinculados, assegurando padronização visual — **não** se confunde com aplicação de transições automáticas nem atua apenas sobre o slide em exibição.
- **Transições vs. Animações (CRT-ES 2026 da Quadrix):**
  - **Transições (guia Transições):** efeitos aplicados na passagem **de um slide para o outro** (ex.: transição *Transformar/Morph*).
  - **Animações (guia Animações):** efeitos aplicados a **elementos individuais dentro de um slide** (textos, imagens, formas e gráficos), nas categorias *Entrada*, *Ênfase*, *Saída* e *Trajetórias*, podendo múltiplos efeitos ser combinados no mesmo objeto.
- **Elementos e apresentação:** tabelas, imagens, gráficos, formas e **SmartArt** (diagramas de hierarquia e processos) são inseridos pela guia `Inserir`; **Anotações do Orador** (abaixo do slide) auxiliam o apresentador sem ficarem visíveis à plateia.
- **Atalhos de apresentação:** `F5` inicia do primeiro slide; `Shift+F5` inicia do slide atual.

---

## 4. Inteligência Artificial Generativa (Subtópicos 4.1 a 4.5)

Novidade estrutural do edital COREN-SP 2026, a IA Generativa já integra questões recentes da Quadrix em 2025 e 2026 (CRT-ES, CRECI-RO, CRF-DF, CRP-6).

### 4.1 Conceitos Básicos e Ferramentas (ChatGPT, Copilot, Gemini e Claude)
A IA Generativa compreende modelos de aprendizado de máquina e aprendizado profundo — com destaque para **Grandes Modelos de Linguagem (LLMs)** — treinados em grandes volumes de dados para gerar novos conteúdos (textos, código, imagens, áudio e vídeo) a partir de padrões estatísticos. Diferentemente de sistemas especialistas tradicionais, modelos baseados em aprendizado de máquina **não** dependem exclusivamente de regras fixas programadas manualmente (pegadinha literal da Quadrix em CRECI-RO 2026), tampouco se limitam ao meio científico (pegadinha CRP-6 2025).

| Ferramenta | Desenvolvedor | Escopo e Diferenciais Funcionais (2025–2026) |
| --- | --- | --- |
| **ChatGPT** | OpenAI | Plataforma generalista multimodal (texto, voz, imagem, vídeo, pesquisa, análise de arquivos e codificação via Codex) |
| **Microsoft Copilot** | Microsoft | Integrado ao Windows e ao Microsoft 365 (Word, Excel, PowerPoint, Outlook, Teams e Microsoft Graph); na modalidade corporativa com *Enterprise Data Protection* (EDP), prompts, respostas e dados organizacionais não são usados para treinar modelos fundacionais |
| **Gemini** | Google / Google DeepMind | Multimodal nativo com integração direta ao Google Workspace, busca e fluxos de pesquisa aprofundada (*Deep Research*) |
| **Claude** | Anthropic | Forte atuação em escrita técnica, revisão e análise de documentos extensos, programação (*Claude Code*) e *Artifacts* interativos |

### 4.2 Aplicações em Produtividade e 4.3 Elaboração de Comandos (Prompts)
- **Aplicações:** pesquisa exploratória, redação e revisão textual, síntese de documentos longos, extração estruturada de informações, análise de dados e apoio à programação.
- **Quatro elementos de um prompt bem construído (Microsoft Copilot e Google Gemini):**
  1. **Objetivo (*Goal*):** definido por verbo de ação explícito.
  2. **Contexto (*Context*):** situando cenário, papel e finalidade.
  3. **Fonte (*Source / Grounding*):** anexando o texto ou documento de referência com restrição explícita para responder apenas com base nele.
  4. **Formato/Expectativas (*Expectations*):** especificando estrutura (tabela, tópicos, JSON), extensão, tom e restrições.
- **Técnicas complementares:**
  - **Zero-shot:** solicita a tarefa sem exemplos.
  - **Few-shot:** fornece pares padronizados de entrada e saída para controlar formato e estilo (evitando excesso de exemplos que cause sobreajuste).
  - **Prompt chaining** (decomposição e encadeamento) e **system instructions** (instruções de sistema).
- **Parâmetros de geração:**
  - `max output tokens`: limita o tamanho da saída (~4 caracteres por token).
  - **Temperatura:** regula a aleatoriedade (valores próximos de `0` produzem respostas mais determinísticas e exatas; a documentação do Google ressalva que modelos mais recentes, como Gemini 3.6+ e 4, ignoram ajustes manuais de temperatura).

### 4.4 Verificação e 4.5 Limitações, Supervisão Humana e Proteção de Dados no Setor Público
- **Alucinação (*hallucination*):** geração plausível de fatos, normas ou citações inexistentes ou incorretas decorrente da natureza probabilística do modelo — **jamais** provocada por *"problemas físicos de superaquecimento na memória RAM"* (pegadinha literal da Quadrix em CRT-ES 2026).
- **Outras limitações e riscos:** desatualização da base de treinamento, janela de contexto finita, reprodução de vieses, falta de determinismo e exposição a ataques de **Prompt Injection** (`LLM01:2025` do OWASP Top 10 for LLMs v2025, direta ou indireta via documentos externos não confiáveis manipulados para exfiltrar dados ou subverter instruções). Toda saída exige verificação de precisão, consistência e fontes primárias sob **supervisão humana efetiva**.
- **Governança no setor público brasileiro:**
  - Submete-se à **LGPD** (arts. 6º, 7º, 11 e 46, incluindo avaliação de RIPD), à **LAI**, ao **Decreto nº 7.845/2012** (classificação de informações sigilosas) e às diretrizes do **Guia Unificado de IA para o Setor Público** (MGI/Governo Digital, que referencia o **NIST AI RMF**: *Govern, Map, Measure, Manage* e normativos do GSI/PR).
  - **Portaria MGI nº 3.485, de 24/04/2026** (vigência 60 dias após publicação no DOU de 28/04/2026 — vincula formalmente o MGI e órgãos em serviços compartilhados, atuando como referência nacional de governança pública de IA):
    - **Art. 16:** restringe o uso de IA generativa **exclusivamente a informações públicas**, proibindo compartilhar dados sigilosos, pessoais ou sensíveis, admitindo exceção apenas com avaliação prévia de riscos e garantias técnicas e contratuais de segurança e confidencialidade.
    - **Art. 15:** determina o registro explícito do uso de IA e a responsabilização humana pelos resultados.
    - **Art. 6º:** exige supervisão humana proporcional ao risco.

---

**Navegação:** [← 04 — Língua Inglesa](./04-basicos-lingua-inglesa.md) · [Índice](./index.md) · [Próximo: 06 — Tópico 1: Administração, Ética e Legislação →](./06-esp-01-administracao-etica-legislacao.md)
