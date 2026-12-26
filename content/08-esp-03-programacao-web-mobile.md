---
title: "08 — Conhecimentos Específicos (Tópico 3): Programação e Desenvolvimento Web e Mobile"
tags:
  - coren-sp
  - conhecimentos-especificos
  - algoritmos
  - poo
  - web
  - mobile
  - acessibilidade
---

# Seção 08: Conhecimentos Específicos — Tópico 3: Programação e Desenvolvimento Web e Mobile

---

## 3.1 Algoritmos, Estruturas de Dados e Paradigmas

- **Programação estruturada:** lógica construída exclusivamente por **sequência**, **seleção** (`if`/`else`/`switch`) e **iteração** (`for`/`while`), complementadas por modularização, passagem de parâmetros (por valor vs. por referência) e recursão com condição de parada.
- **Análise assintótica de complexidade em pior caso (Big-O):**
  - $O(1)$ constante: acesso indexado em vetor ou hash sem colisão.
  - $O(\log n)$ logarítmica: busca binária em vetor ordenado, árvores balanceadas.
  - $O(n)$ linear: busca sequencial.
  - $O(n \log n)$: MergeSort, HeapSort e caso médio do QuickSort.
  - $O(n^2)$ quadrática: BubbleSort, InsertionSort, SelectionSort e pior caso do QuickSort.

| Estrutura de Dados | Organização e Disciplina | Complexidade Típica | Aplicação Principal |
| --- | --- | --- | --- |
| **Array (Vetor)** | Memória contígua indexada | Acesso $O(1)$; inserção/remoção no meio $O(n)$ | Acesso posicional direto |
| **Lista Ligada** | Nós conectados por ponteiros | Inserção/remoção na ponta $O(1)$; busca $O(n)$ | Coleções dinâmicas sem realocação contígua |
| **Pilha (*Stack*)** | LIFO (*Last-In, First-Out*) | `push`/`pop` $O(1)$ | Pilha de chamadas, desfazer (*undo*), análise sintática |
| **Fila (*Queue*)** | FIFO (*First-In, First-Out*) | `enqueue`/`dequeue` $O(1)$ | Mensageria, agendamento, busca em largura (BFS) |
| **Tabela Hash** | Chave mapeada para bucket via função hash | Busca/inserção média $O(1)$, pior caso $O(n)$ | Caches, dicionários, índices de igualdade |
| **Árvores Balanceadas (AVL, Rubro-Negra) e B+-Tree** | Hierárquica acíclica; B+-Tree multi-via | Busca $O(\log n)$ | Índices de SGBDs relacionais e sistemas de arquivos |
| **Grafo** | Vértices e arestas (direcionado/ponderado) | Percursos BFS/DFS $O(V + E)$ | Redes, dependências, roteamento, bancos de grafos |

---

## 3.2 Programação Orientada a Objetos (POO) e Tratamento de Exceções

A POO organiza sistemas em **classes** (moldes) e **objetos** (instâncias com estado e comportamento), apoiada nos pilares recorrentemente cobrados pela Quadrix (CFO 2025, CRO-SP 2025 e CRC-SP 2025):

- **Abstração:** isola propriedades essenciais ao domínio ocultando detalhes irrelevantes.
- **Encapsulamento:** protege o estado interno por modificadores de acesso (`private`, `protected`, `public`), expondo apenas operações controladas.
- **Herança:** expressa especialização (*é-um*), devendo ceder espaço à **composição** (*tem-um*) quando se busca reúso sem acoplamento rígido.
- **Polimorfismo:** permite que uma mesma interface assuma comportamentos distintos via:
  - **Sobrecarga (*overloading*):** mesmo nome e assinaturas distintas na mesma classe, resolvido em **compilação**.
  - **Sobrescrita (*overriding*):** subclasse redefine método herdado, resolvido dinamicamente em **execução**.
- **Classes abstratas vs. Interfaces e SOLID:**
  - **Classes abstratas:** não instanciáveis; podem manter estado de instância, construtores e métodos concretos misturados a abstratos (sujeitas à herança simples em Java/C#).
  - **Interfaces:** especificam contratos puros que uma classe pode implementar em multiplicidade, favorecendo desacoplamento e os princípios **SOLID** (*Single Responsibility*, *Open/Closed*, *Liskov Substitution*, *Interface Segregation*, *Dependency Inversion*).
- **Tratamento de exceções:** segrega o fluxo nominal da recuperação de falhas via `try` (código monitorado), `catch` (captura ordenada da exceção **mais específica para a mais genérica**), `finally` (execução garantida para liberação de recursos) e `throw`. Sob a ótica da **OWASP (A10:2025)**, falhas devem ser tratadas em modo *fail-safe* **sem vazar stack traces internos** ao cliente.

---

## 3.3 Desenvolvimento Web: HTML, CSS, JavaScript, Responsividade, Usabilidade e Acessibilidade

> **Pegadinha literal da Quadrix (CREMESE 2025):** **HTML** é linguagem de marcação (estrutura semântica do DOM) e **CSS** é linguagem de folhas de estilo (apresentação visual); **apenas JavaScript é linguagem de programação**.

- **HTML5:** elementos semânticos (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`, `<footer>`) e formulários associados a `<label for="...">` habilitam SEO e tecnologias assistivas.
- **CSS3 e Responsividade:** Box Model (`content`, `padding`, `border`, `margin`, controlado por `box-sizing: border-box`), especificidade de seletores (`inline > #id > .classe/:pseudo-classe/[atributo] > tag`), **Flexbox** (layout unidimensional) e **CSS Grid** (bidimensional), combinados com `viewport`, unidades relativas (`%`, `rem`, `vw`/`vh`), *Media Queries* e abordagem *Mobile-First*.
- **JavaScript:** executa tanto no navegador quanto no servidor via **Node.js** (item 71 do CREMESE 2025), utilizando escopo de bloco (`let`/`const` vs. `var`), *closures* e concorrência assíncrona *single-threaded* via *Event Loop*, *Promises* e `async`/`await`.

### Usabilidade — 10 Heurísticas de Jakob Nielsen
1. Visibilidade do status do sistema;
2. Correspondência entre sistema e mundo real;
3. Controle e liberdade do usuário (desfazer/cancelar);
4. Consistência e padronização;
5. Prevenção de erros;
6. Reconhecimento em vez de memorização;
7. Flexibilidade e eficiência de uso (atalhos);
8. Estética e design minimalista;
9. Auxílio para reconhecer, diagnosticar e recuperar-se de erros;
10. Ajuda e documentação.

### Acessibilidade Web (WCAG 2.2, LBI, eMAG e ABNT)
- **WCAG 2.2 (W3C, retrocompatível com 2.0 e 2.1):** agrupa **13 diretrizes** sob **4 princípios (POUR)**, nos níveis de conformidade **A**, **AA** (padrão regulatório) e **AAA**:
  - **Perceptível:** texto alternativo, legendas, contraste.
  - **Operável:** acesso completo por teclado, tempo suficiente, foco visível.
  - **Compreensível:** legibilidade, previsibilidade, prevenção de erros.
  - **Robusto:** compatibilidade com leitores de tela e WAI-ARIA.
- **Ordenamento brasileiro:**
  - **Art. 63 da LBI (Lei nº 13.146/2015):** torna obrigatória a acessibilidade em sítios governamentais e empresariais.
  - **eMAG 3.1:** especialização governamental com atalhos padronizados, barra de acessibilidade e mapa do sítio.
  - **Normas técnicas:** **ABNT NBR 17225:2025** (web, alinhada à WCAG 2.2) e **ABNT NBR 17060:2022** (aplicativos móveis).

---

## 3.4 Fundamentos de Aplicações Mobile (Nativas, Híbridas, Multiplataforma e PWA)

A seleção de arquitetura móvel equilibra desempenho, acesso a hardware e custo de manutenção entre quatro modelos distintos:

| Abordagem Mobile | Tecnologias Típicas | Arquitetura / Renderização | Vantagens | Limitações |
| --- | --- | --- | --- | --- |
| **Nativa** | Swift (iOS), Kotlin/Java (Android) | Código compilado diretamente para APIs e UI nativas do SO | Desempenho máximo, acesso integral a sensores/biometria/NFC, UX fiel ao SO | Duas bases de código independentes, maior custo e prazo |
| **Híbrida (WebView)** | Apache Cordova, Ionic (WebView) | HTML/CSS/JS empacotado em contêiner nativo renderizado em WebView; hardware via plugins | Base web única, publicação nas lojas, menor curva inicial | Desempenho inferior em gráficos complexos e dependência de plugins |
| **Multiplataforma (*Cross-Platform* Nativa)** | Flutter (Dart com motor gráfico próprio) e React Native (JS/TS mapeado para componentes nativos) | Base única sem WebView, compilada ou ponteada diretamente para renderização nativa | Desempenho próximo ao nativo e *hot reload*; consultoria do setor estima redução de 30% a 50% no custo frente a dois apps nativos | Recursos nativos específicos ainda podem exigir módulos Swift/Kotlin |
| **PWA (*Progressive Web App*)** | HTML/CSS/JS + Service Workers + Manifest + HTTPS | Executa via navegador com instalação leve e suporte offline | Atualização instantânea fora das lojas, indexável por SEO | Acesso restrito a hardware avançado (ex.: NFC/Bluetooth LE no iOS) e menor descoberta em lojas |

---

**Navegação:** [← 07 — Tópico 2: Engenharia de Software e Ágeis](./07-esp-02-engenharia-software-ageis.md) · [Índice](./index.md) · [Próximo: 09 — Tópico 4: Arquitetura e Integração →](./09-esp-04-arquitetura-integracao.md)
