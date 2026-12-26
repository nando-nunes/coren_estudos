---
title: "10 — Conhecimentos Específicos (Tópico 5): Bancos de Dados e Persistência"
tags:
  - coren-sp
  - conhecimentos-especificos
  - bancos-de-dados
  - sql
  - nosql
  - backup-recovery
---

# Seção 10: Conhecimentos Específicos — Tópico 5: Bancos de Dados e Persistência

---

## 5.1 Bancos Relacionais vs. Não Relacionais, Modelagem, Normalização e Integridade

### Relacionais vs. NoSQL e Teorema CAP
- **SGBDs Relacionais** (PostgreSQL, SQL Server, MySQL, Oracle): organizam dados em tabelas com esquema rígido (*schema-on-write*), chaves primárias (PK) e estrangeiras (FK), integridade referencial forte e transações **ACID**.
- **Bancos NoSQL:** priorizam flexibilidade de esquema (*schema-on-read*) e escalabilidade horizontal em **4 modelos clássicos**:
  1. **Chave-Valor:** Redis, DynamoDB;
  2. **Documento:** MongoDB (JSON/BSON);
  3. **Família de Colunas:** Cassandra, HBase;
  4. **Grafo:** Neo4j.
- **Pegadinha literal da Quadrix (CFO 2025):** *"Os bancos de dados NoSQL são sempre a melhor escolha para grandes volumes de dados, independentemente do tipo de aplicação"* → **Errado** (a escolha depende do perfil de consultas, consistência exigida e estrutura dos relacionamentos).
- **Teorema CAP:** diante de uma **Partição de rede (P)**, o sistema distribuído precisa escolher entre **Consistência (C)** ou **Disponibilidade (A)**, contrastando o modelo eventual **BASE** com o **ACID** clássico.

### Modelagem, Normalização e Integridade
- **Níveis de modelagem:**
  1. **Modelo Conceitual** (MER/DER: entidades, atributos e cardinalidades `1:1`, `1:N`, `N:N`);
  2. **Modelo Lógico** (tabelas, PKs, FKs e tabelas associativas para `N:N`);
  3. **Modelo Físico** (tipos, índices e particionamento).
- **Normalização** (combate redundâncias e anomalias de inserção, atualização e exclusão):
  - **1FN:** atributos atômicos, sem grupos repetitivos.
  - **2FN:** 1FN + elimina dependências parciais em PK composta.
  - **3FN:** 2FN + elimina dependências transitivas entre atributos não-chave.
  - **BCNF:** todo determinante é superchave.
- **Integridade:**
  - **Domínio:** `CHECK` / tipos;
  - **Entidade:** PK única e `NOT NULL`;
  - **Referencial:** FK válida ou nula, com regras `CASCADE` / `RESTRICT` / `SET NULL`;
  - **Semântica:** regras de negócio.

---

## 5.2 Linguagem SQL (DDL, DML, DQL, DCL e TCL)

- **Sublinguagens:**
  - **DDL:** `CREATE`, `ALTER`, `DROP`, `TRUNCATE`
  - **DML:** `INSERT`, `UPDATE`, `DELETE`
  - **DQL:** `SELECT`
  - **DCL:** `GRANT`, `REVOKE`
  - **TCL:** `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT`

### Ordem Lógica de Execução (Foco da Quadrix — CRQ-9 2026)
1. **`FROM` e `JOIN`:** montam o conjunto relacional aplicando as condições do `ON`.
2. **`WHERE`:** filtra linhas individuais **antes** do agrupamento e **não** aceita funções de agregação.
3. **`GROUP BY`:** forma os grupos; toda coluna não agregada do `SELECT` deve constar no `GROUP BY`.
4. **`HAVING`:** filtra grupos agregados (aceita `COUNT`, `AVG`, `SUM` e subconsultas).
5. **`SELECT`:** projeta expressões e aliases, seguido por `DISTINCT`.
6. **`ORDER BY`:** ordena o resultado final (aceita aliases do `SELECT`), seguido por `LIMIT`/`OFFSET`.

### Junções e Armadilhas com `NULL`
- `INNER JOIN` retorna apenas correspondências mútuas; `LEFT JOIN` preserva todas as linhas da tabela à esquerda.
- **Armadilha clássica:** colocar filtro sobre coluna da tabela à direita na cláusula `WHERE` descarta os `NULL` e converte o `LEFT JOIN` em `INNER JOIN` — tais filtros pertencem ao `ON`.
- `COUNT(*)` conta linhas contendo nulos; `COUNT(coluna)` ignora `NULL`.
- Testes de nulidade exigem `IS NULL` / `IS NOT NULL`.
- Subconsultas com `EXISTS` evitam a armadilha do `NOT IN` quando o conjunto interno contém `NULL`.

---

## 5.3 Transações, Níveis de Isolamento, Índices e Otimização de Consultas

### ACID
- **Atomicidade:** tudo ou nada via `COMMIT`/`ROLLBACK`.
- **Consistência:** preservação das restrições.
- **Isolamento:** controle de concorrência.
- **Durabilidade:** persistência pós-commit via WAL.

### Níveis de Isolamento (Padrão ANSI SQL-92)

| Nível de Isolamento (ANSI SQL-92) | *Dirty Read* | *Non-Repeatable Read* | *Phantom Read* | Notas de Implementação Real |
| --- | --- | --- | --- | --- |
| `READ UNCOMMITTED` | Permitida | Permitida | Permitida | PostgreSQL executa como *Read Committed*; SQL Server permite via `NOLOCK` |
| `READ COMMITTED` | Prevenida | Permitida | Permitida | Padrão em PostgreSQL, Oracle e SQL Server |
| `REPEATABLE READ` | Prevenida | Prevenida | Permitida no ANSI | Padrão em MySQL InnoDB; PostgreSQL e InnoDB também previnem fantasmas via MVCC/next-key locks, mas *Snapshot Isolation* ainda permite *Write Skew* |
| `SERIALIZABLE` | Prevenida | Prevenida | Prevenida | Máximo isolamento (locks de intervalo ou SSI no PostgreSQL); evita *Write Skew* ao custo de menor concorrência |

### Índices e Otimização de Consultas (Tema Discursivo CRP-SP 2025 e CRQ-5 2026)
- **Tipos de índices:**
  - **B+-Tree:** igualdade, intervalos, `ORDER BY` e prefixo `LIKE 'abc%'`;
  - **Hash:** igualdade pura;
  - **GIN / GiST:** texto e `JSONB`;
  - **Clusterizado** (define ordem física) vs. **não clusterizado**.
- **Trade-off:** índices aceleram leituras, mas encarecem escritas (`INSERT`/`UPDATE`/`DELETE`) e consomem espaço.
- **Boas práticas de tuning:**
  - Inspecionar planos de execução (`EXPLAIN` / `EXPLAIN ANALYZE`) para eliminar *Full Table Scans* desnecessários;
  - Evitar `SELECT *` em favor de índices de cobertura (*covering index*);
  - Escrever predicados **SARGable** (sem aplicar funções sobre colunas indexadas no `WHERE`, como `YEAR(data) = 2026`, e evitando curinga inicial `LIKE '%termo'`);
  - Respeitar o **prefixo à esquerda** em índices compostos;
  - Manter estatísticas do otimizador atualizadas.

---

## 5.4 Administração, Backup/Recuperação e Persistência em Aplicações

- **Administração segura:** RBAC, princípio do menor privilégio (`GRANT`/`REVOKE`), credenciais segregadas para a aplicação e trilhas de auditoria.
- **Métricas de negócio de Backup e Recovery (Estudo de caso discursivo CRQ-5 2026):**
  - **RPO (*Recovery Point Objective*):** limita a **perda aceitável de dados** em tempo → define a **frequência** dos backups.
  - **RTO (*Recovery Time Objective*):** limita o **tempo tolerável de parada** → determina a **velocidade de restauração**.

| Tipo de Backup | Dados Copiados | Janela / Espaço | Peças para Restaurar | Risco / Perfil |
| --- | --- | --- | --- | --- |
| **Completo (*Full*)** | 100% dos dados selecionados | Longa / Alto | 1 (somente o Full) | Base obrigatória; janela longa em produção |
| **Incremental** | Alterações desde o último backup de **qualquer tipo** | Curta / Baixo | Full + todos os incrementais na ordem | Cadeia dependente: 1 elo corrompido compromete os seguintes |
| **Diferencial** | Alterações desde o último backup **Completo** | Média crescente / Intermediário | Apenas 2 peças (último Full + último Diferencial) | Equilibra RTO rápido com crescimento acumulado no ciclo |
| **Log de Transações / PITR** | Registros contínuos de log/WAL | Quase contínua | Full + (Diff/Inc) + Logs até o instante desejado | Minimiza RPO permitindo restauração *Point-in-Time* |

- **Boas práticas institucionais:** **regra 3-2-1-1-0** (3 cópias, 2 mídias distintas, 1 *offsite*, 1 imutável/*air-gapped* contra ransomware e 0 erros em testes periódicos de restauração), criptografia e verificação de integridade.
- **Camada de persistência em aplicações:**
  - *Connection pools*, padrões **DAO** (operações CRUD encapsuladas por tabela) e **Repository** (coleção de entidades de domínio), e frameworks **ORM** (Hibernate/JPA, Entity Framework, SQLAlchemy) mapeando classes e associações (`1:1`, `1:N`, `N:N`).
  - **Carregamento Lazy vs. Eager:**
    - **Lazy** (sob demanda): pode disparar o **problema N+1** (1 consulta pai + N consultas filhas), mitigado por `JOIN FETCH` ou *batch loading*.
    - **Eager:** carrega associações de imediato, com risco de tráfego excessivo.

---

**Navegação:** [← 09 — Tópico 4: Arquitetura e Integração](./09-esp-04-arquitetura-integracao.md) · [Índice](./index.md) · [Próximo: 11 — Tópico 6: Testes, Qualidade e Git →](./11-esp-06-testes-qualidade-git.md)
