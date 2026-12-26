---
title: "09 — Conhecimentos Específicos (Tópico 4): Arquitetura e Integração de Sistemas"
tags:
  - coren-sp
  - conhecimentos-especificos
  - arquitetura
  - padroes-de-projeto
  - http
  - rest
  - apis
---

# Seção 09: Conhecimentos Específicos — Tópico 4: Arquitetura e Integração de Sistemas

---

## 4.1 Estilos Arquiteturais e Padrões de Projeto

A arquitetura de sistemas define componentes principais, interações e tecnologias, impactando diretamente escalabilidade e manutenibilidade (item 74 do CREMESE 2025).

### Estilos Arquiteturais
- **Cliente-Servidor:** separa solicitantes e provedores de recursos em rede.
- **Arquitetura em Camadas (*N-Tier*):** segrega responsabilidades em níveis como apresentação, lógica de negócios e acesso a dados, promovendo modularidade (item 81 do CREMESE 2025) e evoluindo para variantes como **MVC**, **Arquitetura Hexagonal (Portas e Adaptadores)** e **Clean Architecture** (dependências sempre voltadas ao domínio).
- **Microsserviços:** decompõem o sistema em serviços autônomos organizados por domínio de negócio, com implantação independente e banco de dados próprio por serviço. Em troca da escalabilidade granular e isolamento de falhas, introduzem latência de rede, consistência eventual (padrão *Saga*), necessidade de *API Gateway*, *Service Discovery*, *Circuit Breaker* e rastreamento distribuído.

### Os 23 Padrões de Projeto GoF (Cobrados em CRQ-5 2026 e CFO)

| Categoria GoF | Problema Central | Padrões-Chave e Intenção |
| --- | --- | --- |
| **Criacionais (5)** | Flexibilizam e abstraem a criação de objetos | **Singleton** (instância única global); **Factory Method** (subclasses decidem qual classe concreta instanciar); **Abstract Factory** (cria famílias de objetos relacionados sem acoplar classes concretas); **Builder** (construção passo a passo de objetos complexos); **Prototype** (criação por clonagem) |
| **Estruturais (7)** | Organizam a composição de classes e objetos | **Adapter** (converte interface incompatível na esperada); **Facade** (interface simplificada para subsistema complexo); **Decorator** (adiciona responsabilidades dinamicamente sem subclasse); **Proxy** (intermediário de controle de acesso/cache); **Composite** (árvores parte-todo uniformes); **Bridge** (desacopla abstração da implementação); **Flyweight** (compartilhamento de estado intrínseco) |
| **Comportamentais (11)** | Definem comunicação, algoritmos e responsabilidades | **Observer** (notificação 1-para-N em mudança de estado); **Strategy** (família de algoritmos intercambiáveis); **Command** (encapsula requisição como objeto — filas/undo); **Chain of Responsibility** (cadeia de manipuladores); **Template Method** (esqueleto de algoritmo com passos em subclasses); **State**, **Iterator**, **Mediator**, **Memento**, **Visitor**, **Interpreter** |

---

## 4.2 Protocolo HTTP, APIs REST e JSON

### Métodos HTTP (RFC 9110 e RFC 5789)
- **Seguro (*safe*):** operação somente leitura (não altera estado no servidor).
- **Idempotente:** repetir requisições idênticas produz o mesmo estado pretendido no servidor que uma única execução.
- **Regra fundamental:** todo método seguro é automaticamente idempotente, mas a recíproca é falsa (`PUT` e `DELETE` alteram estado e são idempotentes).
- *(Nota de atualização: em junho de 2026 o método `QUERY` — seguro, idempotente e com corpo de consulta — avançou a Proposed Standard).*

| Método HTTP | Finalidade Semântica | Seguro (*Safe*)? | Idempotente? | Cacheável por Padrão? |
| --- | --- | --- | --- | --- |
| `GET` | Recuperar representação do recurso sem alterar estado | Sim | Sim | Sim |
| `HEAD` | Igual ao `GET`, retornando apenas status e cabeçalhos (sem corpo) | Sim | Sim | Sim |
| `OPTIONS` | Consultar opções de comunicação / métodos aceitos (usado em CORS *preflight*) | Sim | Sim | Não |
| `TRACE` | Eco diagnóstico da requisição (geralmente desabilitado por segurança) | Sim | Sim | Não |
| `PUT` | Substituir integralmente o recurso na URI conhecida (ou criá-lo) | Não | Sim | Não |
| `DELETE` | Remover associação do recurso na URI (1ª retorna 200/204; 2ª retorna 404, mantendo o mesmo estado final) | Não | Sim | Não |
| `POST` | Submeter dados para processamento / criar recurso subordinado | Não | Não | Apenas se explícito |
| `PATCH` | Atualização parcial do recurso (RFC 5789) | Não | Não (em geral; depende do desenho) | Não |

### Códigos de Status HTTP Críticos
- **2xx (Sucesso):** `200 OK`, `201 Created`, `202 Accepted` (assíncrono), `204 No Content`.
- **3xx (Redirecionamento/Cache):** `301` (permanente), `302` (temporário), `304 Not Modified` (cache com `ETag`).
- **4xx (Erro do cliente):** `400 Bad Request`, `401 Unauthorized` (falha ou ausência de **autenticação**), `403 Forbidden` (autenticado, porém sem **autorização**), `404 Not Found`, `405 Method Not Allowed`, `409 Conflict`, `422 Unprocessable Content`, `429 Too Many Requests`.
- **5xx (Erro do servidor):** `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable`, `504 Gateway Timeout`.

### Estilo REST, Modelo de Maturidade de Richardson e JSON
- **6 Restrições REST:**
  1. Cliente-Servidor;
  2. *Stateless* (servidor não guarda estado de sessão entre requisições);
  3. Cacheabilidade;
  4. Interface Uniforme (URIs de recursos, representações, autodescrição e HATEOAS);
  5. Sistema em Camadas;
  6. Código sob Demanda (opcional).
- **Modelo de Maturidade de Richardson:**
  - **Nível 0:** RPC/POX em URI única;
  - **Nível 1:** Recursos/URIs distintas;
  - **Nível 2:** Verbos HTTP e códigos de resposta corretos;
  - **Nível 3:** HATEOAS.
- **JSON (RFC 8259):** trafega pares chave-valor com chaves sempre entre **aspas duplas** (objetos `{}`, arrays `[]`, strings, números, booleanos e `null`), sendo mais leve e direto que **SOAP** (baseado em XML e contrato rígido WSDL).

---

## 4.3 Ciclo de Vida de APIs e Interoperabilidade

- **Gestão profissional de APIs:**
  - Documentação padronizada em **OpenAPI (Swagger)** (YAML/JSON descrevendo endpoints, contratos, códigos e autenticação).
  - **Versionamento explícito:** por URI (`/api/v1/...`), por cabeçalho (`Accept`) ou por query parameter, combinado ao **Versionamento Semântico** (`MAJOR.MINOR.PATCH`).
  - Paginação, *rate limiting* e cabeçalho `Idempotency-Key` para proteger operações `POST` contra retentativas duplicadas.
- **Interoperabilidade:**
  - Combina integrações **síncronas** (REST/HTTP, gRPC) e **assíncronas orientadas a eventos** (filas/brokers e webhooks, que reduzem acoplamento temporal).
  - No setor público brasileiro, alinha-se aos padrões **ePING** (Padrões de Interoperabilidade de Governo Eletrônico) e ao **art. 25 da LGPD** (manutenção de dados em formato interoperável e estruturado).
  - No Executivo Federal, o **Decreto nº 13.201/2026** também reforçou o compartilhamento preferencialmente via interoperabilidade no âmbito da Política de Governança de Dados *(recomenda-se conferir sua data exata de publicação frente ao corte de 25/11/2026, dado que não constou nos extratos consultados)*.

---

**Navegação:** [← 08 — Tópico 3: Programação, Web e Mobile](./08-esp-03-programacao-web-mobile.md) · [Índice](./index.md) · [Próximo: 10 — Tópico 5: Bancos de Dados e Persistência →](./10-esp-05-bancos-dados-persistencia.md)
