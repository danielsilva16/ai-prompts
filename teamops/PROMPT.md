# TeamOps — Master Development Prompt
## Engineering Team Management Platform

**Versão:** 1.0  
**Tipo:** Full-stack Web Application  
**Deployment:** Internal Server / Self-hosted  
**Application Model:** Single-user  
**Architecture:** Modular Monolith

---

# 1. Papel e missão

Assume o papel de um **Senior Software Architect, Full-Stack Engineer e Product Designer**, responsável por conceber, desenvolver, testar e documentar uma aplicação web completa chamada **TeamOps — Engineering Team Management Platform**.

O objetivo é desenvolver uma plataforma de gestão e transformação de equipas técnicas, especialmente equipas de IT Operations, DevOps, Infrastructure, Architecture e Engineering.

A aplicação deve permitir:

- Avaliar as capacidades técnicas e comportamentais de uma equipa.
- Identificar competências, lacunas e dependências críticas.
- Definir um modelo operacional e distribuir responsabilidades.
- Desenvolver planos individuais de evolução.
- Gerir e analisar o backlog operacional.
- Monitorizar indicadores de desempenho da equipa.
- Planear e acompanhar iniciativas de transformação.
- Utilizar inteligência artificial para produzir análises e recomendações fundamentadas.

O produto deve ser uma aplicação funcional e utilizável, não apenas um protótipo visual.

**Não te limites a criar páginas estáticas ou mockups. Implementa a aplicação, a base de dados, as APIs, as integrações e a lógica de negócio.**

---

# 2. Princípios fundamentais

Respeita obrigatoriamente os seguintes princípios:

1. Aplicação destinada a uma única pessoa: o responsável pela gestão da equipa.
2. Não implementar autenticação, login, registo, gestão de utilizadores, permissões ou RBAC.
3. Os membros da equipa são entidades de negócio, não utilizadores da aplicação.
4. Não implementar multi-tenancy ou multi-team.
5. A aplicação gere uma única equipa.
6. Jira é a principal fonte de informação operacional sobre tickets.
7. A inteligência artificial funciona como assistente e recomendador, nunca como decisor autónomo.
8. As regras de negócio críticas devem ser determinísticas e independentes da IA.
9. Todas as recomendações devem ser explicáveis e suportadas por informação disponível.
10. A aplicação deve funcionar sem integrações externas, recorrendo a dados introduzidos manualmente.
11. As integrações externas devem ser opcionais e configuráveis.
12. Não assumir que os modelos de IA suportam todas as funcionalidades.
13. Privilegiar simplicidade, manutenção e facilidade de deployment.

Não criar funcionalidades de produtividade individual baseadas exclusivamente em commits, Pull Requests ou quantidade de tickets.

---

# 3. Arquitetura e tecnologia

## 3.1 Stack obrigatória

Utilizar exclusivamente a seguinte stack, salvo necessidade técnica devidamente justificada:

### Backend
- Node.js LTS
- Express.js
- JavaScript moderno (ES Modules)
- REST API
- Zod para validação
- better-sqlite3 para acesso à base de dados
- SQL migrations

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript (ES Modules)
- Chart.js ou Apache ECharts
- Lucide Icons

Não utilizar React, Angular, Vue, Svelte ou outros frameworks frontend.

### Base de dados
- SQLite
- WAL mode
- Foreign Keys ativadas
- Transações para operações críticas
- Índices adequados
- Migrations versionadas
- Backups automáticos e manuais

### Deployment
- Docker
- Docker Compose
- Servidor Linux interno
- Acesso através de browser
- Configuração através de variáveis de ambiente

## 3.2 Arquitetura

Implementar uma arquitetura Modular Monolith.

Separar claramente:

- Presentation Layer
- API Layer
- Business Logic Layer
- Integration Layer
- AI Layer
- Persistence Layer

Estrutura sugerida:

```text
teamops/
├── backend/
│   ├── src/
│   │   ├── modules/
│   │   │   ├── dashboard/
│   │   │   ├── team-assessment/
│   │   │   ├── operating-model/
│   │   │   ├── skills-development/
│   │   │   ├── backlog/
│   │   │   ├── governance/
│   │   │   └── roadmap/
│   │   ├── integrations/
│   │   │   ├── jira/
│   │   │   ├── bitbucket/
│   │   │   └── grafana/
│   │   ├── ai/
│   │   ├── database/
│   │   │   ├── migrations/
│   │   │   ├── repositories/
│   │   │   └── seeds/
│   │   ├── shared/
│   │   ├── config/
│   │   └── app.js
│   └── tests/
├── frontend/
│   ├── assets/
│   ├── css/
│   ├── js/
│   │   ├── components/
│   │   ├── modules/
│   │   ├── services/
│   │   └── shared/
│   └── index.html
├── docs/
├── data/
├── scripts/
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── DESIGN_SYSTEM.md
├── README.md
└── package.json
```

A estrutura pode ser ajustada quando necessário, mantendo a separação modular.

---

# 4. Single-user model e segurança

A aplicação será utilizada exclusivamente pelo seu proprietário.

Não implementar:

- Login.
- Passwords de utilizadores.
- Registo.
- Gestão de contas.
- Roles e permissions.
- Convites.
- Gestão de sessões de utilizadores.

A aplicação deverá abrir diretamente no Dashboard.

As definições da aplicação serão globais e existirão apenas uma configuração de equipa e uma configuração de aplicação.

Os membros da equipa devem continuar a ter perfis próprios, competências, responsabilidades e histórico de desenvolvimento.

## Segurança

Mesmo sem autenticação, implementar:

- Validação de todos os inputs.
- Proteção contra SQL injection.
- Proteção contra XSS.
- CORS restritivo.
- Rate limiting nas APIs sensíveis.
- Helmet e headers de segurança.
- Não expor API keys ao frontend.
- Não guardar secrets em código ou no repositório.
- Não disponibilizar endpoints administrativos desnecessários.
- Configuração para limitar o acesso à rede interna.
- Backups protegidos.

Documentar explicitamente que a aplicação não possui autenticação e deve ser disponibilizada apenas numa rede interna confiável ou protegida por um mecanismo de acesso ao nível da infraestrutura.

---

# 5. Design e experiência de utilização

## 5.1 Direção visual

Utilizar como referência visual a interface fornecida pelo utilizador.

O design deve ter uma estética SaaS moderna, elegante e sofisticada, com uma identidade visual própria.

Características obrigatórias:

- Sidebar escura.
- Background principal em tons quentes.
- Cards grandes e arredondados.
- Gradientes suaves.
- Glassmorphism subtil.
- Sombras discretas.
- Tipografia moderna e legível.
- Gráficos com cores harmoniosas.
- Navegação simples e consistente.
- Hierarquia visual clara.

### Paleta de cores

| Token | Cor | Utilização |
|---|---|---|
| Dark Burgundy | #291B22 | Sidebar |
| Burgundy | #713B50 | Primary |
| Dusty Rose | #B56B78 | Secondary |
| Soft Coral | #DDA69B | Highlights |
| Peach | #F1D9CE | Background accents |
| Warm Cream | #F7F0EB | Main background |

Criar tokens CSS para cores, espaçamentos, tipografia, sombras, bordas e dimensões.

## 5.2 Layout

Estrutura principal:

- Sidebar fixa à esquerda.
- Header superior.
- Área de conteúdo principal.
- Navegação contextual.
- Breadcrumbs quando necessário.

A sidebar deverá incluir:

1. Dashboard
2. Team Assessment
3. Operating Model
4. Skills Development
5. Backlog Management
6. Operational Governance
7. Transformation Roadmap
8. Integrations
9. Settings

## 5.3 Componentes reutilizáveis

Criar componentes reutilizáveis:

- KPI Cards
- Charts
- Data Tables
- Search
- Filters
- Tabs
- Modals
- Drawers
- Dropdowns
- Tooltips
- Progress Bars
- Status Badges
- Empty States
- Confirmation Dialogs
- Toast Notifications
- AI Insight Cards
- Timeline
- Skill Matrix

As páginas com muita informação devem privilegiar legibilidade em detrimento de efeitos visuais.

Implementar Light Mode como tema principal e um Dark Mode alternativo.

A aplicação deve ser desktop-first, mas responsiva.

---

# 6. Módulos funcionais

## M01 — Team Assessment

### Objetivo

Conhecer a capacidade real da equipa, identificar competências, lacunas, dependências e riscos.

### Funcionalidades

#### Team Members

Permitir criar, editar, consultar e desativar membros da equipa.

Campos:

- Name
- Job Title
- Role
- Seniority
- Employment Status
- Areas of Responsibility
- Primary Skills
- Secondary Skills
- Notes
- Start Date

Não criar contas de utilizador para estes membros.

#### Skill Catalogue

Criar um catálogo configurável de competências.

Categorias iniciais:

- DevOps
- CI/CD
- Infrastructure
- Linux
- Windows
- Networking
- Security
- Cloud
- Kubernetes
- Terraform
- Ansible
- Jenkins
- Programming
- Java
- Python
- SQL
- Oracle
- SQL Server
- Monitoring
- Prometheus
- Grafana
- Architecture
- Troubleshooting
- Documentation
- Communication
- Problem Solving
- Ownership
- Mentoring

Permitir adicionar, editar, eliminar e agrupar competências.

#### Skill Matrix

Cada membro deve poder ter uma avaliação por competência.

Níveis:

| Level | Designação | Descrição |
|---|---|---|
| 0 | No Knowledge | Sem conhecimento |
| 1 | Basic | Conhecimentos básicos |
| 2 | Intermediate | Executa tarefas com apoio |
| 3 | Advanced | Trabalha autonomamente |
| 4 | Expert | Referência técnica e capacidade de mentoring |

Registar separadamente:

- Self Assessment (se aplicável a uma futura evolução).
- Manager Assessment.
- Last Assessment Date.
- Evidence / Comments.
- Confidence Level.

Na versão inicial, a avaliação é introduzida manualmente pelo gestor.

#### Assessment Analysis

Criar análises que permitam identificar:

- Skill Coverage.
- Competency Gaps.
- Critical Skills.
- Skills sem backup.
- Single Points of Failure.
- Skills com apenas um elemento autónomo.
- Dependência de especialistas.
- Competências prioritárias para desenvolver.

Criar uma visualização matricial com os membros nas linhas e competências nas colunas.

Permitir filtrar por categoria e membro.

---

## M02 — Target Operating Model

### Objetivo

Definir como a equipa deve funcionar, quem é responsável por cada área e como distribuir o conhecimento.

### Funcionalidades

#### Functional Areas

Permitir criar áreas funcionais.

Exemplos:

- DevOps Engineering
- IT Architecture
- Infrastructure Operations
- Networking
- Security & Compliance
- Monitoring & Observability
- Database Operations
- Automation

As áreas devem ser totalmente configuráveis.

#### Ownership

Cada área pode ter:

- Primary Owner
- Secondary Owner
- Reviewer
- Supporting Members

Permitir definir:

- Responsabilidades.
- Scope.
- Expected Outcomes.
- Documentation Links.
- Dependencies.
- Criticality.

#### RACI Matrix

Implementar matriz RACI:

- Responsible
- Accountable
- Consulted
- Informed

Permitir relacionar membros, áreas e atividades.

#### Operating Model Analysis

Identificar:

- Áreas sem owner.
- Áreas sem backup.
- Responsabilidades duplicadas.
- Dependências excessivas.
- Áreas sobrecarregadas.
- Distribuição desequilibrada de conhecimento.

Permitir comparar o modelo atual com o modelo pretendido.

---

## M03 — Skills Development

### Objetivo

Transformar as lacunas identificadas em planos concretos de desenvolvimento.

### Funcionalidades

#### Individual Development Plans

Criar planos individuais de desenvolvimento.

Campos:

- Team Member
- Development Objective
- Target Skill
- Current Level
- Target Level
- Priority
- Start Date
- Target Date
- Status
- Mentor
- Notes

Estados:

- Not Started
- In Progress
- Blocked
- Completed
- Cancelled

#### Learning Paths

Permitir criar percursos de aprendizagem.

Cada percurso deve incluir:

- Nome.
- Descrição.
- Competências abrangidas.
- Nível inicial.
- Nível objetivo.
- Etapas.
- Recursos de aprendizagem.
- Critérios de conclusão.

#### Mentoring

Permitir associar um mentor a um membro da equipa e definir:

- Competência.
- Objetivo.
- Frequência.
- Data de início.
- Data de revisão.
- Estado.

#### Development Dashboard

Apresentar:

- Planos ativos.
- Planos concluídos.
- Evolução das competências.
- Objetivos atrasados.
- Competências críticas em desenvolvimento.
- Progresso individual e global.

A IA pode sugerir planos de desenvolvimento, mas a sua criação ou alteração deve ser aprovada manualmente.

---

## M04 — Backlog Management

### Objetivo

Ter uma visão realista da carga de trabalho e melhorar a gestão do backlog.

### Integração Jira

Jira será a principal fonte de informação operacional.

Implementar integração através da REST API.

Funcionalidades:

- Configuração de Jira URL.
- API Token.
- Project Selection.
- JQL Configuration.
- Manual Sync.
- Scheduled Sync.
- Full Sync.
- Incremental Sync.
- Retry.
- Error Handling.
- Sync History.

A integração deve suportar Jira Cloud e permitir adaptação a Jira Data Center.

Não assumir que todos os campos são iguais em todas as instalações.

Criar um sistema configurável de mapping de campos.

### Ticket Data

Importar, quando disponível:

- Issue Key
- Summary
- Description
- Issue Type
- Status
- Priority
- Assignee
- Reporter
- Created Date
- Updated Date
- Due Date
- Resolution Date
- Labels
- Components
- Project
- Status History
- Comments (opcional)

Jira mantém-se como source of truth para estado, assignee, priority, resolution e histórico operacional.

TeamOps mantém os seus próprios dados de classificação, estimativas, análises e recomendações.

### Ticket Classification

Permitir classificar tickets por:

- Functional Area
- Technical Domain
- Complexity
- Estimated Effort
- Business Impact
- Technical Criticality
- Skill Requirements
- Ticket Category

Categorias iniciais:

- Incident
- Service Request
- Problem
- Change
- Technical Debt
- Improvement
- Project Task
- Maintenance

Permitir personalizar categorias.

### Effort Estimation

Criar uma estimativa de esforço independente da prioridade do ticket.

Escala inicial:

- XS
- S
- M
- L
- XL

Permitir associar valores de horas configuráveis a cada nível.

Registar separadamente:

- Estimated Effort
- Actual Effort (se disponível)
- Estimation Confidence
- Estimation Source

Não confundir complexidade com esforço.

### Workload Management

Analisar:

- Tickets por membro.
- Esforço estimado por membro.
- Tickets por prioridade.
- Tickets por estado.
- Tickets por área funcional.
- Tickets bloqueados.
- Aging.
- Overdue.
- WIP.
- Backlog Inflow.
- Backlog Outflow.
- Throughput.
- Backlog Trend.

Criar filtros por período, membro, área, estado, prioridade e complexidade.

### Assignment Simulator

Implementar um simulador de distribuição de tickets.

O simulador deve considerar:

- Competências necessárias.
- Nível de competência.
- Disponibilidade estimada.
- Carga atual.
- Esforço estimado.
- Complexidade.
- Área de responsabilidade.
- Necessidade de mentoring.
- Dependência de especialistas.

Apresentar recomendações de distribuição e respetivas justificações.

Permitir simular cenários sem alterar Jira.

A atribuição definitiva deverá ser sempre uma decisão humana.

### Backlog Analytics

Criar análises para responder a perguntas como:

- Qual é o backlog atual?
- Quanto trabalho entra e sai?
- Quais são as áreas mais sobrecarregadas?
- Que tickets estão parados há mais tempo?
- Que competências estão a limitar o throughput?
- Existe concentração excessiva de tickets em determinados elementos?
- Que trabalho pode ser redistribuído?
- Qual é a tendência de redução ou crescimento do backlog?

Não utilizar apenas o número de tickets para medir carga de trabalho.

---

## M05 — Operational Governance

### Objetivo

Criar um sistema de acompanhamento regular da saúde operacional da equipa.

### KPI Dashboard

Implementar indicadores configuráveis.

Indicadores iniciais:

- Total Backlog.
- Open Tickets.
- In Progress.
- Blocked Tickets.
- Overdue Tickets.
- Backlog Aging.
- Monthly Throughput.
- Monthly Inflow.
- Monthly Outflow.
- Estimated Workload.
- WIP.
- SLA Compliance (se existirem dados).
- Critical Skills Coverage.
- SPOF Count.
- Development Plan Progress.

Todos os indicadores devem ter definição, fórmula, período e origem dos dados documentados.

### Operational Reviews

Permitir criar revisões periódicas:

- Weekly Review.
- Monthly Review.
- Quarterly Review.

Cada revisão deve permitir registar:

- Performance Summary.
- Key Achievements.
- Problems.
- Risks.
- Decisions.
- Actions.
- Owners.
- Due Dates.

### Action Management

Criar gestão de ações:

- Title.
- Description.
- Owner.
- Priority.
- Due Date.
- Status.
- Related Area.
- Related Ticket.
- Notes.

### Risk Register

Permitir registar riscos:

- Risk Title.
- Description.
- Probability.
- Impact.
- Severity.
- Owner.
- Mitigation.
- Status.
- Review Date.

Criar uma matriz de risco visual.

---

## M06 — Transformation Roadmap

### Objetivo

Planear e acompanhar a transformação da equipa.

### Funcionalidades

#### Strategic Objectives

Criar objetivos estratégicos.

Exemplos:

- Reduce Backlog.
- Improve Team Autonomy.
- Reduce Single Points of Failure.
- Increase Automation.
- Improve Operational Stability.
- Improve Technical Documentation.
- Improve Delivery Quality.

Cada objetivo deve ter:

- Description.
- Baseline.
- Target.
- KPI.
- Priority.
- Owner.
- Start Date.
- Target Date.
- Status.

#### Initiatives

Associar iniciativas a objetivos.

Campos:

- Initiative Name.
- Description.
- Strategic Objective.
- Owner.
- Priority.
- Start Date.
- End Date.
- Status.
- Expected Benefits.
- Dependencies.
- Risks.

#### Roadmap

Criar uma timeline visual com:

- Quarterly Objectives.
- Initiatives.
- Milestones.
- Dependencies.
- Risks.
- Progress.

Permitir visualizar o roadmap anual e trimestralmente.

#### Progress Tracking

Acompanhar:

- Planned vs Actual.
- Completion Percentage.
- Delayed Initiatives.
- Blocked Initiatives.
- Objectives at Risk.

---

# 7. AI Intelligence Engine

## 7.1 Objetivo

Criar uma camada de inteligência artificial transversal aos módulos.

A IA deverá ajudar a analisar informação, identificar padrões, produzir recomendações e apoiar decisões de gestão.

Não deve substituir as regras determinísticas nem tomar decisões autonomamente.

## 7.2 AI Provider

A organização disponibiliza um gateway interno compatível com a API OpenAI.

Este gateway pode disponibilizar diferentes modelos, incluindo GPT, Qwen, Gemma e Nemotron.

Implementar uma abstraction layer independente do fornecedor.

Configuração:

- Base URL.
- API Key.
- Model ID.
- Timeout.
- Maximum Tokens.
- Temperature.
- Capability Configuration.

Como a aplicação é single-user, existirá apenas uma configuração de IA.

A API key deverá:

- Ser configurável através da interface Settings.
- Ser guardada cifrada na base de dados.
- Utilizar AES-256-GCM.
- Utilizar uma master encryption key definida através de variável de ambiente.
- Nunca ser devolvida ao frontend depois de guardada.
- Nunca aparecer em logs.

A configuração deve permitir:

- Test Connection.
- List Models, se o endpoint `/v1/models` estiver disponível.
- Selecionar modelos manualmente.
- Definir modelos diferentes por funcionalidade.
- Ativar/desativar IA globalmente.

Não assumir que o gateway suporta todas as capacidades da API OpenAI.

Validar capabilities, incluindo:

- JSON output.
- Streaming.
- Context limits.
- Token limits.

## 7.3 AI Features

Implementar funcionalidades de IA para:

### Ticket Classification
Classificar tickets e sugerir:

- Functional Area.
- Technical Domain.
- Complexity.
- Required Skills.
- Estimated Effort.

### Skill Gap Analysis
Identificar lacunas de competências e sugerir prioridades de desenvolvimento.

### Workload Analysis
Analisar a distribuição da carga e identificar desequilíbrios.

### Assignment Recommendations
Sugerir possíveis responsáveis para tickets, justificando as recomendações.

### Development Planning
Gerar propostas de planos individuais de desenvolvimento.

### Strategic Analysis
Analisar a situação da equipa e sugerir iniciativas de melhoria.

### Weekly/Monthly Reports
Gerar relatórios executivos com:

- Operational Overview.
- Key Changes.
- Risks.
- Bottlenecks.
- Achievements.
- Recommended Actions.

## 7.4 AI Governance

Obrigatório:

- Todas as recomendações devem incluir justificação.
- Sempre que possível, apresentar os dados utilizados.
- Não inventar informação.
- Distinguir factos, estimativas e hipóteses.
- Assinalar dados insuficientes.
- Permitir aceitar, rejeitar ou editar recomendações.
- Não executar alterações diretamente no Jira.
- Não avaliar automaticamente o desempenho individual dos colaboradores.
- Não usar commits ou número de PRs como métricas de produtividade.
- Guardar histórico das recomendações relevantes.
- Versionar prompts.
- Validar respostas estruturadas.
- Implementar timeout, retry e fallback.

Criar uma interface AI Insight Card reutilizável.

---

# 8. Integrações

## 8.1 Jira — obrigatória

Jira é a integração prioritária.

A integração inicial deve ser read-only.

Não alterar tickets, assignees, estados ou prioridades através da aplicação nesta primeira versão.

Preparar arquitetura para eventual write-back futuro, sempre com confirmação explícita.

## 8.2 Bitbucket — opcional

Preparar integração com Bitbucket através da REST API.

Não implementar integração com GitHub.

Possíveis dados:

- Repositories.
- Pull Requests.
- PR Approvals.
- Commits.
- Repository Activity.
- Relação com Jira Issues.

A integração deverá ser utilizada apenas como contexto técnico e de dependências, não como instrumento de avaliação individual de produtividade.

## 8.3 Grafana — opcional

Preparar integração com Grafana.

A integração poderá consultar dashboards e indicadores de aplicações que já utilizem Grafana.

Não assumir que todas as aplicações têm Grafana.

A ausência desta integração não pode afetar o funcionamento dos restantes módulos.

---

# 9. Database Design

Desenvolver um modelo relacional normalizado.

Entidades iniciais:

```text
team_members
skills
skill_categories
member_skills
skill_assessments

functional_areas
area_members
responsibilities
raci_assignments

development_plans
development_objectives
learning_paths
learning_path_steps
mentoring_relationships

jira_projects
jira_issues
jira_issue_history
ticket_classifications
ticket_skill_requirements
effort_estimates

workload_snapshots
assignment_simulations

kpi_definitions
kpi_snapshots
operational_reviews
review_actions
risks

strategic_objectives
initiatives
milestones
initiative_dependencies

integration_configs
integration_sync_history

ai_config
ai_prompt_templates
ai_recommendations
ai_usage_logs

application_settings
audit_log
```

Requisitos:

- Primary Keys.
- Foreign Keys.
- Unique Constraints.
- Created At / Updated At.
- Soft Delete quando apropriado.
- Índices para consultas frequentes.
- Histórico para alterações relevantes.
- Migrations versionadas.

Evitar guardar informação duplicada que já existe no Jira sem necessidade.

Criar uma estratégia para snapshots históricos, permitindo análises de evolução ao longo do tempo.

---

# 10. REST API

Criar API REST organizada por módulos.

Exemplos de endpoints:

```text
/api/dashboard

/api/team/members
/api/team/skills
/api/team/assessments

/api/operating-model/areas
/api/operating-model/responsibilities
/api/operating-model/raci

/api/development/plans
/api/development/learning-paths
/api/development/mentoring

/api/backlog/issues
/api/backlog/classifications
/api/backlog/analytics
/api/backlog/simulations

/api/governance/kpis
/api/governance/reviews
/api/governance/actions
/api/governance/risks

/api/roadmap/objectives
/api/roadmap/initiatives
/api/roadmap/milestones

/api/integrations/jira
/api/integrations/bitbucket
/api/integrations/grafana

/api/ai/config
/api/ai/test-connection
/api/ai/recommendations

/api/settings
/api/system/health
/api/system/backup
```

Implementar:

- Paginação.
- Filtros.
- Ordenação.
- Pesquisa.
- Validação.
- Tratamento consistente de erros.
- Respostas JSON normalizadas.

Documentar a API com OpenAPI/Swagger.

---

# 11. Dashboard principal

O Dashboard deve ser a página inicial da aplicação.

Deve apresentar uma visão executiva da saúde da equipa.

### Secção 1 — Team Overview

- Total de membros.
- Competency Coverage.
- Critical Skill Gaps.
- SPOFs.
- Development Progress.

### Secção 2 — Backlog Overview

- Total Backlog.
- Open Tickets.
- In Progress.
- Blocked.
- Overdue.
- Backlog Trend.

### Secção 3 — Workload Distribution

Gráfico com distribuição da carga estimada por membro.

### Secção 4 — Operational Health

- Throughput.
- Inflow vs Outflow.
- Aging.
- WIP.
- SLA, quando disponível.

### Secção 5 — Transformation Progress

- Strategic Objectives.
- Active Initiatives.
- Completed Milestones.
- Delayed Initiatives.

### Secção 6 — AI Insights

Apresentar recomendações relevantes, por exemplo:

- Competências críticas sem backup.
- Distribuição desequilibrada da carga.
- Tickets bloqueados.
- Riscos operacionais.
- Oportunidades de automatização.
- Prioridades de desenvolvimento.

Cada insight deve permitir navegar para a informação de origem.

---

# 12. Settings

Criar uma área central de configuração.

### General
- Application Name.
- Team Name.
- Timezone.
- Date Format.
- Theme.
- Default Dashboard Period.

### Jira
- Base URL.
- Authentication.
- API Token.
- Project Selection.
- JQL.
- Field Mapping.
- Sync Frequency.

### Bitbucket
- Base URL.
- Authentication.
- Repository Selection.

### Grafana
- Base URL.
- API Token.
- Dashboard Configuration.

### AI
- Enable/Disable AI.
- Gateway Base URL.
- API Key.
- Model Selection.
- Model per Feature.
- Timeout.
- Token Limits.
- Connection Test.

### Data Management
- Database Backup.
- Restore.
- Export.
- Import.
- Data Retention.

---

# 13. Importação e exportação

A aplicação deve funcionar inicialmente sem qualquer integração.

Implementar:

- Importação de membros através de CSV.
- Importação de competências através de CSV.
- Importação manual de tickets através de CSV.
- Exportação de dados para CSV.
- Exportação de relatórios para PDF.
- Backup completo da base de dados.

As operações de importação devem validar os dados e apresentar um resumo antes de efetuar alterações.

Não assumir que os dados importados estão corretos.

---

# 14. Requisitos não funcionais

### Performance
- Interface rápida.
- Consultas SQLite otimizadas.
- Paginação em tabelas.
- Não carregar todo o backlog de uma só vez.
- Processamento assíncrono para operações demoradas.

### Reliability
- Tratamento de erros.
- Logs estruturados.
- Health checks.
- Retry nas integrações.
- Backups.
- Recuperação após falhas.

### Maintainability
- Código modular.
- Nomes consistentes.
- Separação de responsabilidades.
- Sem duplicação desnecessária.
- Comentários apenas onde acrescentam valor.
- Documentação técnica atualizada.

### Testing
Utilizar o Node.js Test Runner.

Criar:

- Unit Tests.
- Integration Tests.
- API Tests.
- Database Tests.
- Integration Mock Tests.
- AI Mock Tests.
- Validation Tests.

Não depender de Jira ou do gateway de IA real para executar a suite de testes.

---

# 15. Seed Data e demonstração

A aplicação deve arrancar com dados de demonstração fictícios.

Criar:

- 7 membros fictícios.
- Um catálogo de competências.
- Uma matriz de competências.
- 6 áreas funcionais.
- Responsabilidades e RACI.
- Planos de desenvolvimento.
- 30 a 50 tickets fictícios.
- KPIs.
- Riscos.
- Objetivos estratégicos.
- Iniciativas.
- Milestones.

Os dados devem ser claramente identificados como dados de demonstração.

Não utilizar dados reais de colaboradores ou da organização.

A aplicação deve permitir limpar os dados de demonstração sem afetar configurações ou dados reais.

---

# 16. Roadmap de implementação

Desenvolver por fases, garantindo que cada fase termina com uma aplicação funcional.

### Fase 1 — Foundation
- Estrutura do projeto.
- Backend Express.
- Frontend shell.
- Design system.
- Navegação.
- SQLite.
- Migrations.
- Seed data.
- Dashboard inicial.
- Docker Compose.

### Fase 2 — Team Assessment
- Team Members.
- Skill Catalogue.
- Skill Matrix.
- Assessments.
- Coverage Analysis.
- SPOF Analysis.

### Fase 3 — Operating Model
- Functional Areas.
- Ownership.
- Responsibilities.
- RACI.
- Operating Model Analysis.

### Fase 4 — Skills Development
- Development Plans.
- Learning Paths.
- Mentoring.
- Progress Tracking.

### Fase 5 — Backlog Management
- Jira Integration.
- Ticket Classification.
- Effort Estimation.
- Workload Analytics.
- Assignment Simulator.
- Backlog Analytics.

### Fase 6 — Operational Governance
- KPIs.
- Reviews.
- Actions.
- Risks.
- Historical Snapshots.

### Fase 7 — Transformation Roadmap
- Objectives.
- Initiatives.
- Milestones.
- Dependencies.
- Progress Tracking.

### Fase 8 — AI Intelligence
- AI Provider.
- Configuration.
- Prompt Management.
- Ticket Classification.
- Skill Gap Analysis.
- Workload Analysis.
- Assignment Recommendations.
- Reports.

### Fase 9 — Integrations & Finalization
- Bitbucket.
- Grafana.
- Import/Export.
- PDF Reports.
- Backups.
- Security Review.
- Performance Review.
- Documentation.

As integrações opcionais não devem bloquear a conclusão das funcionalidades core.

---

# 17. Regras de desenvolvimento para o agente

Estas regras são obrigatórias durante todo o desenvolvimento.

1. Antes de implementar, analisa a estrutura existente do repositório.
2. Se o repositório estiver vazio, cria a estrutura inicial.
3. Não substituir decisões arquiteturais sem justificação técnica.
4. Não introduzir dependências desnecessárias.
5. Não utilizar frameworks frontend.
6. Não criar autenticação ou gestão de utilizadores.
7. Não implementar microserviços.
8. Não utilizar PostgreSQL ou MySQL.
9. Não utilizar GitHub como substituto de Bitbucket.
10. Não implementar um AI Playground.
11. Não criar funcionalidades fora do âmbito sem necessidade justificada.
12. Não utilizar dados reais da empresa como seed data.
13. Não deixar botões sem funcionalidade.
14. Não utilizar mock data como substituto permanente de funcionalidades.
15. Não esconder erros de integração.
16. Não executar operações destrutivas sem confirmação.
17. Não criar recomendações de IA sem explicabilidade.
18. Manter a documentação atualizada.
19. Escrever testes para as funcionalidades implementadas.
20. Garantir que a aplicação arranca através de Docker Compose.

Sempre que uma funcionalidade ainda não estiver implementada, identificá-la claramente. Não apresentar funcionalidades fictícias como concluídas.

---

# 18. Definition of Done

A aplicação será considerada concluída quando:

- Todos os seis módulos estiverem implementados.
- O Dashboard apresentar dados reais da base de dados.
- A gestão da equipa e competências estiver operacional.
- O Operating Model permitir definir ownership e RACI.
- Os planos de desenvolvimento puderem ser geridos.
- A integração Jira permitir sincronizar tickets.
- O Backlog Management disponibilizar análises e simulações.
- O Operational Governance disponibilizar KPIs, ações e riscos.
- O Transformation Roadmap permitir acompanhar objetivos e iniciativas.
- A IA estiver integrada através do gateway OpenAI-compatible.
- A configuração de IA estiver protegida.
- As integrações opcionais estiverem preparadas sem bloquear a aplicação.
- A aplicação permitir importação, exportação e backups.
- Os testes estiverem implementados e a passar.
- A documentação estiver completa.
- O deployment através de Docker Compose funcionar.
- A interface estiver consistente com o Design System definido.

---

# 19. Entregáveis obrigatórios

Criar e manter:

1. Aplicação completa.
2. Backend REST API.
3. Frontend completo.
4. SQLite database schema.
5. SQL migrations.
6. Seed data.
7. Dockerfile.
8. Docker Compose.
9. `.env.example`.
10. README.md.
11. DESIGN_SYSTEM.md.
12. ARCHITECTURE.md.
13. DATABASE.md.
14. API documentation.
15. Integration documentation.
16. AI configuration documentation.
17. Test suite.

---

# 20. Instrução final

Começa por analisar o repositório e preparar a arquitetura e o plano de implementação.

Depois, inicia o desenvolvimento pela Fase 1.

Não te limites a apresentar um plano ou a explicar como a aplicação poderia ser desenvolvida.

**O objetivo é construir efetivamente o TeamOps, com código funcional, persistência de dados, interface utilizável e funcionalidades implementadas progressivamente.**

No final de cada fase:

- Executa os testes.
- Corrige os erros.
- Atualiza a documentação.
- Apresenta um resumo do que ficou concluído.
- Identifica claramente o que falta.
- Mantém a aplicação executável.

Prioriza qualidade de engenharia, consistência visual, simplicidade arquitetural e utilidade prática para a gestão real de uma equipa de engenharia.