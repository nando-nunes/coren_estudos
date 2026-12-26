---
title: "12 — Conhecimentos Específicos (Tópico 7): Implantação e Sustentação de Aplicações"
tags:
  - coren-sp
  - conhecimentos-especificos
  - devops
  - containers
  - nuvem
  - ci-cd
  - observabilidade
---

# Seção 12: Conhecimentos Específicos — Tópico 7: Implantação e Sustentação de Aplicações

---

## 7.1 Ambientes, Contêineres e Computação em Nuvem

### Segregação de Ambientes
- Ambientes de **Desenvolvimento (DEV)**, **Testes/QA**, **Homologação (Staging)** e **Produção (PROD)** reduzem o risco de regressões e vazamentos.
- Boas práticas: paridade entre ambientes, externalização de configurações/segredos e **promoção de artefato imutável** (compilar uma única vez e promover o mesmo binário/imagem entre ambientes, evitando desvios entre homologação e produção).

### Contêineres vs. Máquinas Virtuais e Orquestração
- **Máquinas Virtuais (VMs):** virtualizam hardware via *Hypervisor* e executam um sistema operacional convidado completo por instância.
- **Contêineres (Docker):** virtualizam no **nível do sistema operacional**, compartilhando o **kernel do host**, com isolamento de processos por **`namespaces`** (PID, rede, filesystem, usuário) e limitação de recursos por **`cgroups`**.
  - Um `Dockerfile` constrói uma **Imagem imutável em camadas**; cada **Contêiner** é uma instância em execução com camada gravável efêmera, exigindo **Volumes** para persistência de dados.
- **Orquestração (Kubernetes):** gerencia *Pods*, *Deployments*, *Services*, *ConfigMaps*/*Secrets*, autorrecuperação e escalonamento automático em cluster.

### Computação em Nuvem (NIST SP 800-145)
- **5 características essenciais:**
  1. *On-demand self-service* (autoatendimento sob demanda);
  2. *Broad network access* (amplo acesso pela rede);
  3. *Resource pooling* (agrupamento de recursos);
  4. *Rapid elasticity* (elasticidade rápida);
  5. *Measured service* (serviço medido).
- **4 modelos de implantação:** Pública, Privada, Híbrida e Comunitária.
- **3 modelos de serviço (responsabilidade compartilhada):**
  - **IaaS:** provedor gere hardware/rede/virtualização; cliente administra SO, middleware, runtime e aplicações.
  - **PaaS:** provedor gere até SO e runtime; cliente gere código e dados.
  - **SaaS:** provedor gere inclusive a **atualização e manutenção da aplicação**, acessada pelo usuário via navegador — inverter isso foi pegadinha literal da Quadrix no **CRP-SP 2025 (item 74)**.

---

## 7.2 Integração e Entrega Contínuas (CI/CD), Implantação e Reversão (*Rollback*)

- **Integração Contínua (CI):** automatiza build, testes e análise estática a cada integração no repositório principal.
- **Entrega Contínua (*Continuous Delivery*):** garante artefatos sempre prontos para produção sob uma **aprovação manual** de publicação.
- **Implantação Contínua (*Continuous Deployment*):** promove **automaticamente** para produção toda mudança aprovada no pipeline.
- Plataformas integradas como **GitLab** (cobrado pela Quadrix em CRF-PR 2026) e **GitHub Actions** unificam repositórios Git, esteiras CI/CD, issues e controle de permissões.

### Estratégias de Implantação

| Estratégia de Implantação | Funcionamento | Downtime | Rollback | Trade-off Principal |
| --- | --- | --- | --- | --- |
| **Recreate (*Big Bang*)** | Derruba todas as instâncias antigas antes de subir as novas | Sim | Lento (redeploy) | Simples, mas interrompe o serviço; inadequado para alta disponibilidade |
| **Rolling Update** | Substitui instâncias em lotes incrementais | Zero | Moderado/lento (reverter lotes) | Sem infraestrutura duplicada, mas coexistem duas versões exigindo compatibilidade retroativa |
| **Blue-Green** | Dois ambientes idênticos (Blue ativo, Green novo); após testes, o Load Balancer/DNS chaveia 100% do tráfego | Zero | Instantâneo (retornar tráfego ao Blue) | Dobro de infraestrutura; alterações de banco exigem padrão *expand-migrate-contract* |
| **Canary Release** | Roteia pequena fatia de tráfego real (ex.: 1%–10%) à nova versão e amplia gradualmente conforme métricas | Zero | Rápido (drenar tráfego canário) | Menor raio de impacto (*blast radius*), porém exige roteamento avançado e observabilidade sólida |
| **Feature Flags (*Toggles*)** | Desacopla *deploy* (código em produção) de *release* (ativação controlada por flag) | Zero | Instantâneo (desligar flag) | Mitigação imediata sem redeploy; demanda governança para remover flags obsoletas |

---

## 7.3 Disponibilidade, Escalabilidade, Monitoramento e Diagnóstico de Falhas

### Disponibilidade, SLA, SLI e SLO
A disponibilidade quantifica a fração de tempo operacional a partir do Tempo Médio Entre Falhas (**MTBF**) e do Tempo Médio para Reparo (**MTTR**):

$$A = \frac{\text{MTBF}}{\text{MTBF} + \text{MTTR}}$$

- Um **SLA** (compromisso contratual baseado em indicadores **SLI** e metas internas **SLO**) de **99,9%** tolera aproximadamente **8,76 horas/ano** de indisponibilidade, exigindo eliminação de pontos únicos de falha (SPOF), balanceadores de carga, replicação e failover.

### Escalabilidade e Elasticidade
- **Escalabilidade vertical (*scale-up*):** amplia CPU/RAM de um nó.
- **Escalabilidade horizontal (*scale-out*):** adiciona réplicas em paralelo (exigindo aplicação *stateless* com sessão externalizada).
- **Elasticidade:** capacidade de escalar para fora e retrair rapidamente acompanhando variações de demanda.

### Observabilidade e Diagnóstico
- **Três Pilares da Observabilidade:**
  1. **Logs:** registros estruturados de eventos;
  2. **Métricas:** séries temporais (como Latência, Tráfego, Erros e Saturação);
  3. **Traces:** rastreamento distribuído de requisições entre serviços.
- Integrados a *health checks* (*liveness* / *readiness probes*) e diagnóstico estruturado em camadas.

---

**Navegação:** [← 11 — Tópico 6: Testes, Qualidade e Git](./11-esp-06-testes-qualidade-git.md) · [Índice](./index.md) · [Próximo: 13 — Tópico 8: Segurança e Proteção de Dados →](./13-esp-08-seguranca-protecao-dados.md)
