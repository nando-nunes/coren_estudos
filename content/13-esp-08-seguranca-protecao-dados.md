---
title: "13 — Conhecimentos Específicos (Tópico 8): Segurança e Proteção de Dados"
tags:
  - coren-sp
  - conhecimentos-especificos
  - seguranca-da-informacao
  - owasp
  - lai
  - lgpd
---

# Seção 13: Conhecimentos Específicos — Tópico 8: Segurança e Proteção de Dados

---

## 8.1 Princípios de Segurança, Autenticação, Autorização e Gestão de Sessões

- **Tríade CID + atributos complementares:**
  - **Confidencialidade:** acesso restrito a autorizados;
  - **Integridade:** proteção contra modificação não autorizada;
  - **Disponibilidade:** acesso confiável quando necessário;
  - **Autenticidade:** comprovação de identidade;
  - **Não Repúdio:** garantido por assinatura digital com chave privada.
- **Autenticação vs. Autorização (CREMESE 2025, item 99):**
  - **Autenticação:** verifica *quem* o usuário é — combina fatores distintos (algo que sabe, possui ou é) em **MFA**; protocolos federados: **OpenID Connect (OIDC)** sobre JSON/JWT e **SAML 2.0** sobre XML.
  - **Autorização:** define *o que* o usuário pode fazer — modelos **RBAC** / **ABAC** e delegação via **OAuth 2.0** (fluxo recomendado: **Authorization Code + PKCE**; *Implicit* e *Password* são obsoletos).
  - *Pegadinha literal da Quadrix (CREMESE 2025, item 98):* criptografia forte **jamais** torna a autenticação opcional.
- **Gestão de sessões (OWASP):**
  - ID de sessão com alta entropia, regenerado após o login (evita *Session Fixation*), encerrado no logout e limitado por timeouts.
  - **Flags obrigatórias em cookies de sessão:**
    - `HttpOnly`: bloqueia leitura por JavaScript/XSS;
    - `Secure`: trafega apenas em HTTPS;
    - `SameSite=Strict` ou `Lax`: mitiga CSRF.
  - **JWT (`Header.Payload.Signature`):** assinado para integridade, mas seu payload é apenas codificado em **Base64URL** (não criptografado por padrão); deve ter vida curta combinada a *refresh tokens* revogáveis.

---

## 8.2 Transparência, Acesso à Informação (LAI) e Proteção de Dados (LGPD)

> Este subtópico reúne as atualizações legislativas de **2025 e 2026** com maior probabilidade de gerar itens inéditos na prova.

### Lei de Acesso à Informação — LAI (Lei nº 12.527/2011 atualizada pela Lei nº 15.141/2025)

- **Diretrizes (art. 3º):** publicidade como preceito geral e sigilo como exceção; divulgação proativa independente de requerimentos (transparência ativa); uso de TIC; cultura de transparência; controle social.
- **Transparência ativa (art. 8º):** divulgação em sítios oficiais (formatos abertos, estruturados, legíveis por máquina e acessíveis) de estrutura, repasses, despesas, licitações/contratos, programas e FAQs (dispensa de internet apenas para municípios de até **10.000 habitantes**, mantida divulgação orçamentária em tempo real).
- **Novidade crítica para o COREN-SP — Lei nº 15.141, de 02/06/2025:**
  - Acresceu o **art. 8º-A** (transparência de pessoal em Serviços Sociais Autônomos destinatários de recursos federais);
  - Acresceu o **art. 8º-B**, dirigido expressamente aos **conselhos de fiscalização profissional**: devem divulgar, de forma **nominal e individualizada**, a lista das parcelas remuneratórias e indenizatórias, ainda que eventuais, incluídos auxílios, ajudas de custo, gratificações, jetons e quaisquer outras vantagens pecuniárias recebidas pelos empregados em virtude de condições específicas.
- **Transparência passiva (arts. 10 a 16):**
  - Vedadas exigências sobre os **motivos determinantes** do pedido (art. 10, § 3º).
  - Busca e fornecimento gratuitos (ressarcimento restrito ao custo de reprodução, com isenção para hipossuficientes — art. 12).
  - **Prazo de resposta (art. 11):** imediato ou até **20 dias**, prorrogável por **+10 dias** mediante justificativa expressa.
  - **Recursos (arts. 15 e 16):** **10 dias** para recorrer à autoridade superior, que decide em **5 dias**; no Executivo Federal, cabem ainda recursos à CGU (5 dias) e à Comissão Mista de Reavaliação de Informações (**CMRI**).
- **Restrições e graus de sigilo (arts. 21 a 31):**
  - Informações sobre **violação de direitos humanos** por agentes públicos **jamais** podem ter acesso restringido (art. 21, parágrafo único).
  - Existem **somente 3 graus de sigilo** (pegadinha Quadrix CRF-DF 2026: inventou o grau *"moderado"*), com prazos máximos contados da produção (art. 24, § 1º):
    - **Ultrassecreta:** 25 anos;
    - **Secreta:** 15 anos;
    - **Reservada:** 5 anos.
  - **Informações pessoais** relativas à intimidade, vida privada, honra e imagem (art. 31): acesso restrito independentemente de classificação pelo prazo máximo de **100 anos** da produção; dispensa consentimento (§ 3º) apenas para: (I) prevenção/diagnóstico médico de pessoa física ou legalmente incapaz; (II) estatísticas e pesquisas científicas de evidente interesse público previstas em lei, vedada identificação; (III) ordem judicial; (IV) defesa de direitos humanos; e (V) proteção do interesse público e geral preponderante. Não pode prejudicar apuração de irregularidades do titular nem recuperação de fatos históricos relevantes (§ 4º).
- **Responsabilidades (arts. 32 a 34):** ilícitos do art. 32 geram responsabilidade funcional (mínimo suspensão na Lei nº 8.112/1990 e possível improbidade); privados com vínculo sofrem advertência, multa, rescisão, suspensão de licitar/contratar até 2 anos e declaração de inidoneidade (art. 33); órgãos/entidades públicos respondem diretamente pelos danos, assegurado direito de regresso em caso de dolo ou culpa (art. 34).

### Lei Geral de Proteção de Dados Pessoais — LGPD (Lei nº 13.709/2018 atualizada pela Lei nº 15.352/2026)

- **Escopo e exclusões (EC nº 115/2022 e art. 4º):** direito fundamental; regula tratamento de dados pessoais de **pessoa natural** em meio físico ou digital, excluindo dados de pessoa jurídica e tratamentos exclusivamente particulares/não econômicos, jornalísticos/artísticos ou de segurança pública/defesa/repressão penal.
- **Conceitos essenciais (art. 5º):**
  - **Dado pessoal (I):** informação relacionada a pessoa natural identificada ou identificável (**não** se restringe a dados sensíveis — pegadinha Quadrix CREFITO-17 2026).
  - **Dado pessoal sensível (II):** origem racial/étnica, convicção religiosa, opinião política, filiação sindical ou a organização religiosa/filosófica/política, dado de saúde ou vida sexual, dado genético ou biométrico vinculado a pessoa natural (*dados financeiros e geolocalização não compõem esse rol*).
  - **Dado anonimizado (III/XI):** perde associação direta ou indireta com meios razoáveis e deixa de ser dado pessoal salvo se reversível (art. 12) ≠ **dado pseudonimizado** (reassociável com informação adicional apartada, portanto **permanece dado pessoal** — cobrado pela Quadrix em CREFITO-17 2026).
  - **Agentes de tratamento (IX):** exclusivamente o **Controlador** (decide) e o **Operador** (trata em nome do controlador) — **não inclui o Encarregado (DPO)** (canal de comunicação com titulares e ANPD).
- **Princípios (art. 6º — boa-fé + 10 princípios):** finalidade, adequação, necessidade (minimização), livre acesso, qualidade dos dados, transparência, segurança, prevenção, não discriminação e responsabilização e prestação de contas.
- **Bases legais:**
  - **Dados comuns (art. 7º — 10 hipóteses):** consentimento; obrigação legal/regulatória; execução de políticas públicas pela Administração; estudos por órgão de pesquisa; execução de contrato; exercício regular de direitos; proteção da vida; tutela da saúde; legítimo interesse; proteção do crédito.
  - **Dados sensíveis (art. 11):** consentimento específico e destacado (I) ou uma das **7 hipóteses** sem consentimento (II, alíneas "a" a "g": obrigação legal; tratamento compartilhado para políticas públicas; órgão de pesquisa; exercício regular de direitos inclusive em contrato; proteção da vida; tutela da saúde; garantia da prevenção à fraude e à segurança do titular em identificação/autenticação eletrônica) — **excluem-se legítimo interesse e proteção do crédito**.
  - *Pegadinha literal da Quadrix (CREF-11 2026):* um conselho profissional **não** depende exclusivamente de consentimento para tratar dados.
- **Direitos do titular (arts. 18 e 19):** confirmação, acesso, correção, anonimização/bloqueio/eliminação, portabilidade, informação sobre compartilhamentos e revogação; prazo de resposta **imediata** em formato simplificado ou em até **15 dias** em declaração completa.
- **Poder Público (arts. 23–30):** finalidade pública e competências legais, publicidade das hipóteses, indicação de Encarregado e formato interoperável (art. 25). O **art. 26, § 1º** veda transferir dados pessoais a entidades privadas, salvo em **4 exceções vigentes**: (I) execução descentralizada; (III) dados acessíveis publicamente; (IV) previsão legal ou contrato/convênio comunicado à ANPD; (V) prevenção de fraudes e segurança do titular *(inciso II vetado)*. Empresas públicas e sociedades de economia mista em regime de concorrência seguem o regime privado, salvo quando executam políticas públicas (art. 24).
- **Responsabilidade, Incidentes e Sanções:**
  - **Art. 42, § 1º:** operador responde **solidariamente** com o controlador ao descumprir a LGPD ou as instruções lícitas do controlador *(atenção à troca por "subsidiariamente")*. Excludentes do art. 43: não realizou o tratamento; não houve violação à lei; culpa exclusiva do titular ou de terceiro.
  - **Incidentes (art. 48 + Resolução CD/ANPD nº 15/2024):** risco ou dano relevante exige comunicação à ANPD e aos titulares em **3 dias úteis** do conhecimento (complementação em até **20 dias úteis**).
  - **Sanções (art. 52):** advertência, multa simples (até 2% do faturamento no Brasil, teto de R$ 50 milhões por infração), multa diária, publicização, bloqueio, eliminação, suspensão parcial do banco ou da atividade (até 6 meses, prorrogável) e proibição parcial ou total. Pelo **art. 52, § 3º**, órgãos e entidades públicas **não sofrem multas pecuniárias** (incisos II e III), sujeitando-se às demais sanções administrativas (I, IV, V, VI, X, XI e XII).
- **Alteração legislativa obrigatória de 2026 — Lei nº 15.352, de 25/02/2026 (conversão da MP nº 1.317/2025):** alterou os arts. 5º (VIII e XIX), 55-A e 55-C da LGPD, transformando a ANPD em **Agência Nacional de Proteção de Dados (ANPD)**, autarquia de natureza especial vinculada ao Ministério da Justiça e Segurança Pública sob o regime das agências reguladoras (Lei nº 13.848/2019), com autonomia funcional, técnica, decisória, administrativa e financeira, patrimônio próprio, sede e foro no DF, além de instituir Procuradoria, Auditoria e a carreira de Especialista em Regulação de Proteção de Dados.

---

## 8.3 Validação de Entradas e Prevenção a SQLi, XSS e CSRF (OWASP Top 10:2025)

### OWASP Top 10:2025
- **A01:** Broken Access Control
- **A02:** Security Misconfiguration
- **A03:** Software Supply Chain Failures
- **A04:** Cryptographic Failures
- **A05:** Injection
- **A06:** Insecure Design
- **A07:** Authentication Failures
- **A08:** Software or Data Integrity Failures
- **A09:** Security Logging & Alerting Failures
- **A10:** Mishandling of Exceptional Conditions

### Defesas Essenciais
- **Validação de entradas:** obrigatória **no servidor** (controles apenas no front-end são trivialmente ignorados via `curl`, como ilustra o Cenário #3 do OWASP A01:2025), empregando listas de permissões (*allow-list*) sintáticas e semânticas sobre formulários, cabeçalhos, APIs, webhooks e uploads.
- **SQL Injection (A05:2025):** defesa primária = **consultas parametrizadas (*Prepared Statements / Bind Variables*)** isolando código de dados (item 100 do CREMESE 2025), somadas ao menor privilégio no banco.
- **Cross-Site Scripting — XSS (A05:2025):** modalidades *Refletido*, *Armazenado* e *Baseado em DOM*; defesas = **codificação de saída sensível ao contexto (*context-aware output encoding*)**, uso de *sinks* seguros no DOM, sanitização de HTML, cabeçalho **CSP (`Content-Security-Policy`)** e cookies `HttpOnly`.
- **Cross-Site Request Forgery — CSRF:** envio forjado de requisições autenticadas explorando cookies enviados automaticamente pelo navegador; defesas = **tokens anti-CSRF** validados no servidor, cookies `SameSite=Strict`/`Lax`, checagem de `Origin`/`Referer` e métodos `GET` estritamente livres de alteração de estado.
- **Pegadinha literal da Quadrix:** proteção contra SQL Injection **não** impede XSS nem CSRF.

---

## 8.4 Comunicação Segura, Credenciais, Dependências e Vulnerabilidades

- **Comunicação segura e criptografia:**
  - HTTPS sobre **TLS** (preferencialmente **TLS 1.3**; SSL e TLS 1.0/1.1 são obsoletos), cabeçalho **HSTS** e criptografia em repouso (**AES-256**), banindo protocolos em texto claro (FTP/SMTP sem TLS).
  - **Simétrica:** chave única compartilhada, rápida para volumes (ex.: AES).
  - **Assimétrica:** par chave pública/privada para troca de chaves e assinatura digital (ex.: RSA/ECC).
  - **Hash criptográfico:** função unidirecional para integridade (ex.: SHA-256).
- **Armazenamento de senhas e segredos (OWASP):**
  - Proibidos: texto claro, criptografia reversível e hashes rápidos (`MD5`, `SHA-1`, `SHA-256` simples).
  - Prescrito: hashing adaptativo com *salt* único e fator de trabalho — **`Argon2id`** como primeira opção, seguido de `bcrypt` e `scrypt` (ou `PBKDF2-HMAC-SHA256` quando exigido padrão FIPS).
  - Segredos da aplicação e chaves de API residem em cofres de segredos (*Secrets Managers / Vaults*) com rotação periódica, nunca em repositórios Git.
- **Gestão de dependências e vulnerabilidades (A03:2025 e A08:2025):**
  - Inventário de componentes (**SBOM**), análise de dependências (**SCA**), testes estáticos (**SAST**) e dinâmicos (**DAST**, ex.: OWASP ZAP), rastreamento de CVEs/CVSS, correção ágil de patches e *hardening* da esteira CI/CD.
  - **WAF (*Web Application Firewall*):** agrega defesa em profundidade contra ataques como XSS (item real da Quadrix em CREFITO-17 2026), **sem substituir** a correção do código-fonte.

---

**Navegação:** [← 12 — Tópico 7: Implantação e Sustentação](./12-esp-07-implantacao-sustentacao.md) · [Índice](./index.md) · [Próximo: 14 — Análise da Banca Quadrix →](./14-analise-banca-quadrix.md)
