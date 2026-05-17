# Desafio Final: Do Problema ao Deploy – Construção de um MVP Corporativo

## Visão Geral

Você e/ou sua equipe devem identificar um problema real (de mercado, social ou corporativo), desenhar uma solução de software do zero, documentar toda a estratégia técnica e de negócios, e entregar a aplicação rodando de forma isolada via containers.

O objetivo é entregar um **MVP (Minimum Viable Product) funcional** onde cada linha de código, escolha de infraestrutura, modelo de gestão e decisão de segurança sejam tecnicamente e corporativamente justificados.

---

## Árvore de Arquivos sugeridos do Repositório

```text
├── apps/                 # Código-fonte da aplicação (Backend / Frontend)
├── docker-compose.yml    # Orquestração das dependências com redes isoladas
├── Dockerfile            # Construção da imagem (Multi-stage + Non-root user)
├── .env.example          # Exemplo de variáveis de ambiente (sem credenciais reais)
├── README.md             # Instruções de execução e justificativas de desenvolvimento
├── BUSINESS.md           # Motivação, Análise de Mercado (Make vs. Buy) e Pitch
├── ARCHITECTURE.md       # Desenho de arquitetura e decisões de stack
├── TEST_PLAN.md          # Testes unitários e plano completo de testes
├── DELIVERY_MODEL.md     # Metodologia de entrega utilizada e justificativa
├── ROADMAP.md            # Plano de continuidade e Ciclo de vida do produto
└── SECURITY.md           # Plano de segurança corporativo e hardening para produção
```

---

## Detalhamento dos Entregáveis

### Pilar 1 — BUSINESS.md (Concepção de Negócio e Mercado)

**O que entregar:**

- **A Motivação:** Qual problema real este software resolve? Quem é o público-alvo?
- **Pesquisa de Mercado:** Já existem soluções (comerciais ou open-source) que resolvem esse problema? Liste pelo menos duas. Se não existirem, prove a lacuna de mercado.
- **Tese de Justificativa — Construir vs. Comprar (*Make vs. Buy*):** Se a solução já existe, por que a empresa deve investir desenvolvendo uma própria? Defenda com base em pelo menos um dos argumentos abaixo:
  1. **Redução de Custo a Longo Prazo (TCO):** Licenciamento de terceiros seria proibitivo na escala da empresa.
  2. **Customização Crítica:** As soluções de mercado não atendem a uma especificidade do modelo de negócios.
  3. **Soberania e Privacidade de Dados:** Regulações como LGPD exigem controle total interno dos dados.
  4. **Integração de Ecossistema:** A solução própria se integra ao ecossistema legado de forma que softwares terceiros não conseguiriam.
- **O Pitch Corporativo:** Como vocês apresentariam a viabilidade financeira e técnica para o C-level (CEO/CTO/CFO) obter aprovação de orçamento?
- **Modelo de Negócio:** O produto é B2C ou B2B? Como será vendido? Qual a estratégia de análise de mercado?
- **Geração de Valor:** Como o software gera valor mensurável? Se automatiza um processo, demonstre como o custo de operação cai em relação à execução manual.

**Guia de execução:**

1. Descreva o problema em uma frase: "Hoje, [público] precisa [fazer X] manualmente, o que custa [tempo/dinheiro/erro]."
2. Pesquise concorrentes no Google, Product Hunt, G2 e GitHub.
3. Monte uma tabela comparativa: seu produto vs. concorrentes (preço, funcionalidades, limitações).
4. Calcule o ROI: compare o custo de desenvolvimento + manutenção vs. licenciamento externo em 3 anos.
5. Elabore o pitch em formato de apresentação de 5 minutos (slides resumidos no próprio Markdown ou link para apresentação).

**Exemplo:**
> "Identificamos que 80% das clínicas de pequeno porte controlam agendamentos por WhatsApp e planilha. Soluções como Doctoralia custam R$ 400/mês por profissional. Nossa solução própria, desenvolvida internamente, atende ao requisito de integração com o prontuário eletrônico legado que nenhuma solução SaaS suporta, e zera o custo de licenciamento após 18 meses."

---

### Pilar 2 — ARCHITECTURE.md (Arquitetura e Decisões Técnicas)

**O que entregar:**

- **Desenho de Arquitetura:** Diagrama visual dos componentes (Frontend, Backend, Banco de Dados, APIs externas). Use Mermaid.js (direto no Markdown), Draw.io ou Figma.
- **Padrão Arquitetural:** Qual padrão foi escolhido (ex: Arquitetura Limpa, Hexagonal, MVC, Monolito Modular)? Por que separar o projeto nessas camadas específicas?
- **Escolha de Tecnologias:** Justifique a linguagem/framework e o banco de dados escolhido (Relacional vs. Não-Relacional) em detrimento de outras alternativas.

**Guia de execução:**

1. Liste todos os componentes do sistema (ex: React, Node.js, PostgreSQL, Redis).
2. Desenhe o fluxo de dados entre eles usando Mermaid.js:
   ```mermaid
   graph TD
     FE[Frontend React] --> API[Backend Node.js]
     API --> DB[(PostgreSQL)]
     API --> Cache[(Redis)]
   ```
3. Para cada componente, escreva uma justificativa de 2-3 linhas explicando o porquê da escolha.
4. Documente as camadas do padrão arquitetural escolhido e a responsabilidade de cada uma.

**Exemplo de justificativa:**
> "Escolhemos PostgreSQL em detrimento do MongoDB porque nossos dados têm relacionamentos fortes (Clientes → Pedidos → Itens) e precisamos de consistência transacional (ACID). Um banco não-relacional traria complexidade de joins sem benefício real para o nosso modelo de dados."

---

### Pilar 3 — README.md (Desenvolvimento e Código)

**O que entregar:**

- Código limpo, legível e seguindo as boas práticas da linguagem escolhida.
- Seção **"Decisões de Desenvolvimento"** detalhando a motivação de escolhas feitas no código (ex: padrões de projeto usados, estratégias de paginação, separação de responsabilidades).
- Instruções completas para rodar o projeto localmente e via Docker.

**Guia de execução:**

1. A cada decisão técnica relevante no código, registre no README:
   - O que foi feito.
   - Por que foi feito dessa forma.
   - Qual alternativa foi descartada e por quê.
2. Siga os padrões de nomenclatura e estrutura de pastas da linguagem.
3. Documente as variáveis de ambiente necessárias com base no `.env.example`.

**Exemplo:**
> "Usamos o padrão Repository para isolar a camada de acesso ao banco de dados da lógica de negócio. Isso permite trocar o PostgreSQL por outro banco no futuro sem alterar os serviços. Optamos por paginação cursor-based na rota `/orders` porque o cliente pode ter dezenas de milhares de registros, e paginação por offset degrada com volumes altos."

---

### Pilar 4 — Dockerfile & docker-compose.yml (Infraestrutura e Containerização)

**O que entregar:**

- **Dockerfile** com multi-stage build para reduzir o tamanho da imagem final.
- **Docker Compose** que sobe a aplicação e todas as dependências (banco de dados, cache, mensageria) com um único comando: `docker compose up`.
- **`.env.example`** com todas as variáveis necessárias. Nenhuma credencial real pode estar no repositório.

**Guia de execução:**

1. Estruture o Dockerfile em dois estágios: `builder` (instala dependências e compila) e `runner` (copia apenas o necessário).
2. No `docker-compose.yml`, crie uma rede interna e conecte todos os serviços a ela.
3. Exponha para o mundo externo apenas a porta da aplicação ou do proxy reverso.
4. Teste o deploy do zero: clone o repositório em uma pasta limpa e rode `docker compose up`. Deve funcionar sem nenhuma configuração adicional.

**Exemplo de estrutura do docker-compose.yml:**
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file: .env
    networks:
      - internal
  db:
    image: postgres:16-alpine
    networks:
      - internal   # sem "ports:" — banco não exposto ao host

networks:
  internal:
```

---

### Pilar 5 — TEST_PLAN.md (Garantia de Qualidade — QA)

**O que entregar:**

1. **Testes Unitários (no código):**
   - Cobertura obrigatória das regras de negócio principais (entidades e serviços centrais do MVP).
   - O comando para rodar os testes deve estar documentado e funcionar dentro do ambiente Docker.

2. **Plano de Testes Completo (em `TEST_PLAN.md`):**
   - **Testes Funcionais:** Mapeamento dos caminhos felizes e de exceção das principais funcionalidades (Critérios de Aceite).
   - **Plano de Testes de Usabilidade:** Como validar se a interface é intuitiva para o usuário final? Qual metodologia (ex: testes de guerrilha, observação controlada, heurísticas de Nielsen)?
   - **Plano de Testes de Carga e Estresse:**
     - Qual a volumetria que o sistema precisa suportar no cenário corporativo (ex: 10.000 requisições/min)?
     - Quais ferramentas serão usadas (K6, JMeter, Locust)?
     - Qual o comportamento esperado sob estresse (degradação controlada, auto-scaling)?

**Guia de execução:**

1. Para cada funcionalidade do MVP, escreva os critérios de aceite no formato:
   - **Dado** [contexto], **Quando** [ação], **Então** [resultado esperado].
2. Implemente testes unitários para cada regra de negócio crítica.
3. Para os testes de usabilidade, defina o perfil do usuário de teste, o roteiro de tarefas e as métricas de sucesso.
4. Para os testes de carga, defina os cenários no formato da ferramenta escolhida e documente o resultado esperado.

**Exemplo de critério de aceite:**
> "**Dado** que um usuário não autenticado tenta acessar `/dashboard`, **Quando** a requisição é feita, **Então** o sistema retorna HTTP 401 e redireciona para `/login`."

**Exemplo de script K6:**
```javascript
import http from 'k6/http';
export const options = { vus: 100, duration: '30s' };
export default function () { http.get('http://app:3000/api/health'); }
```

---

### Pilar 6 — SECURITY.md (Segurança e Hardening)

**O que entregar:**

1. **Segurança Prática (implementada no MVP):**
   - **Gerenciamento de Segredos:** Nenhuma credencial pode estar hardcoded no código ou commitada no Git. O `.env` deve estar no `.gitignore`.
   - **Privilégios Mínimos no Docker:** Os containers não podem rodar como `root`. O Dockerfile deve alternar para um usuário sem privilégios.
   - **Isolamento de Rede:** Banco de dados e dependências internas não expõem portas ao host. Comunicam-se apenas pela rede interna do Docker.
   - **Imagens Leves:** Use imagens base `alpine` ou `slim` para reduzir a superfície de ataque.

2. **Plano de Segurança para Produção (em `SECURITY.md`):**
   - **OWASP Top 10:** Como a aplicação se defende contra SQL Injection, XSS e como o CORS está configurado?
   - **Criptografia em Trânsito:** Como HTTPS/TLS será implementado (ex: Nginx/Traefik como reverse proxy, Cloudflare, AWS ACM)?
   - **Análise de Vulnerabilidades:** Quais ferramentas serão integradas ao pipeline de CI/CD (GitHub Dependabot, Snyk, SonarQube)?

**Guia de execução:**

1. Adicione ao `.gitignore` os arquivos: `.env`, `*.key`, `*.pem`, `secrets/`.
2. No Dockerfile, após instalar dependências, adicione:
   ```dockerfile
   RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
   USER appuser
   ```
3. No `SECURITY.md`, crie uma seção por ameaça do OWASP Top 10 e descreva a contramedida adotada.
4. Documente a estratégia de TLS com um diagrama de fluxo (Usuário → Nginx/Cloudflare → App).

**⚠️ Atenção:** Subir credenciais no GitHub ou rodar containers como `root` são critérios de desclassificação automática.

---

### Pilar 7 — DELIVERY_MODEL.md (Modelo de Gestão e Entrega)

**O que entregar:**

- **Framework Escolhido:** Qual modelo foi adotado (ex: Scrum, Kanban, XP, Scrumban)?
- **A Justificativa:** Por que esse modelo é ideal para o contexto do projeto e da equipe?
- **Evidências de Execução:** Link ou prints do board de tarefas (Trello, GitHub Projects, Jira).

**Guia de execução:**

1. No primeiro dia, defina o framework e crie o board de tarefas.
2. Quebre o escopo do MVP em tarefas atômicas (máximo 4h cada).
3. Documente os rituais praticados (ex: daily de 15 min, revisão ao final de cada dia).
4. Ao final, exporte ou tire print do board mostrando o progresso real.

**Exemplo de justificativa:**
> "Escolhemos Kanban porque o escopo do projeto mudou durante a pesquisa de mercado e precisávamos de flexibilidade para repriorizar sem quebrar um Sprint. O Trello nos permitiu visualizar gargalos de forma rápida e mover tarefas de Blocked para In Progress conforme desbloqueávamos dependências."

---

### Pilar 8 — ROADMAP.md (Plano de Continuidade e Ciclo de Vida)

**O que entregar:**

- **Faseamento pós-MVP:** Funcionalidades cortadas do MVP que são críticas para o futuro. Mapeie o escopo da Fase 2 (próximos 3 meses) e Fase 3 (próximos 6 meses).
- **Critérios para a Versão 1.0 (General Availability — GA):** O que define que este software saiu do estado de validação e chegou à maturidade de mercado? Defina critérios técnicos e de negócio (ex: alta disponibilidade, conformidade LGPD, app mobile nativo).
- **Estratégia de Desativação (End-of-Life):** Como o software seria descontinuado de forma segura no futuro, preservando os dados dos clientes?

**Guia de execução:**

1. Liste todas as funcionalidades que foram cortadas do MVP e classifique-as por prioridade (Must Have, Should Have, Could Have).
2. Agrupe as Must Have na Fase 2 e as Should Have na Fase 3.
3. Defina critérios mensuráveis para o GA (ex: "99,9% de uptime por 30 dias consecutivos", "Aprovação em auditoria de segurança externa").
4. Escreva um plano de migração de dados e encerramento de contas para o cenário de End-of-Life.

**Exemplo de tabela de faseamento:**

| Funcionalidade | Fase | Justificativa |
|---|---|---|
| Login via Google (OAuth) | MVP | Necessário para o fluxo mínimo |
| Relatórios em PDF | Fase 2 | Demandado pelo cliente, mas não bloqueia o valor central |
| App mobile nativo | Fase 3 | Requer platform team, inviável antes da validação do produto |

---

## Cronograma Sugerido de Execução

| Período | Foco |
|---|---|
| **Dias 1–2** | Pesquisa de mercado, definição do MVP, pitch de negócios, modelo de entrega, plano de testes e plano de segurança |
| **Dias 3–5** | Desenvolvimento do código + testes unitários em paralelo + justificativas arquiteturais |
| **Dia 6** | Dockerfiles, Docker Compose com isolamento de redes, validação do deploy do zero |
| **Dia 7** | Roadmap, revisão final de toda a documentação e entrega do repositório |

> **Regra de ouro:** Uma funcionalidade só está pronta quando tem teste unitário correspondente.

---

## Critérios de Avaliação

| Critério | Peso | Foco da Avaliação |
|---|---|---|
| **Arquitetura, Código e Testes Unitários** | **25%** | Separação em camadas, legibilidade e cobertura de testes nas regras de negócio |
| **Deploy, Docker e Segurança Prática** | **25%** | Docker Compose funcional, redes isoladas, containers non-root, sem credenciais no Git |
| **Análise de Mercado, Negócio e Continuidade** | **25%** | Mapeamento de concorrentes, tese Make vs. Buy, modelo de negócio e roadmap pós-MVP |
| **Estratégia de QA e Segurança Teórica** | **12.5%** | Viabilidade técnica dos planos de testes (carga/estresse) e do hardening para produção |
| **Governança e Modelo de Entrega** | **12.5%** | Justificativa da metodologia ágil e organização real do time no board de tarefas |
