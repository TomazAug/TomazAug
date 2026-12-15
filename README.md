# Tomáz Silva

**Desenvolvedor de Sistemas @ Drop Viagens | Java · Spring Boot · React · MySQL | CRM, APIs e Integrações**

[LinkedIn](https://www.linkedin.com/in/tomazsilvati) · [Lattes](https://lattes.cnpq.br/9954938115738424) · [E-mail](mailto:tomazaugustoos@gmail.com)

## Sobre mim

Desenvolvedor full-stack responsável pelo CRM e pelo site da Drop Viagens, uma agência de viagens e milhas, em produção desde 2026. Trabalho de ponta a ponta: levantamento com quem usa o sistema, modelagem de dados, back-end, front-end, integrações, deploy e manutenção.

Formado no Ensino Médio pelo SESI e técnico em Desenvolvimento de Sistemas pelo SENAI São Paulo; hoje curso Ciência e Tecnologia na UFABC. Antes do mercado, passei seis anos em robótica competitiva com a equipe SESI Raidens, de onde veio meu primeiro contato sério com programação, visão computacional e trabalho em equipe.

📌 **Diferenciais:** integração de sistemas e APIs, modelagem de banco para relatórios e indicadores, controle de acesso multiempresa, operação de produção (deploy, rollback, backup) e uso disciplinado de agentes de IA.

## Como trabalho com agentes de IA

Uso Claude Code, Codex, Gemini e Antigravity no dia a dia. A IA acelera a escrita; as decisões, a revisão e a validação são minhas.

- **Contexto antes do código:** regras de arquitetura, convenções e restrições de cada área ficam versionadas no repositório (`CLAUDE.md`, regras por módulo), para o agente seguir o padrão do projeto.
- **Investigação documentada:** cada mudança relevante começa por um relatório de diagnóstico (causa-raiz, impacto, plano) antes da implementação.
- **Testes como critério:** só entra o que passa na suíte (mais de 1.400 testes no CRM) e é comparado com o baseline conhecido.
- **Produção com rede de segurança:** deploy por versão imutável (SHA do commit), rollback documentado, backup antes de alterar dados e trava de segredos antes de cada commit.
- **Validação humana:** reviso diffs, rodo localmente e confiro em produção antes de considerar uma entrega pronta.

## Stack

| Front-end | Back-end | Dados | DevOps | Práticas |
| --- | --- | --- | --- | --- |
| React 19 / Next.js | Java 21 / Spring Boot 3 | MySQL 8 | Docker / Docker Swarm | Arquitetura em camadas |
| TypeScript / JavaScript | Spring Security / JPA | PostgreSQL / SQLite | GitHub Actions / GHCR | Multi-tenant |
| Tailwind CSS / Radix UI | Node.js / Fastify | Prisma / Flyway | Caddy / Traefik | Testes automatizados |
| HTML / CSS / Thymeleaf | APIs REST / Webhooks (HMAC) | SQL nativo para relatórios | VPS Linux / systemd | LGPD e gestão de segredos |
| Acessibilidade (axe) | Jobs agendados / Outbox | Índices e integridade | Backup e rollback | Dev assistido por IA |

## Experiência recente

**Desenvolvedor de Software @ Drop Viagens e Turismo** (02/2026 – atual)

CRM multiempresa e site com checkout em produção, cobrindo atendimento por WhatsApp, funil de vendas, financeiro, metas e tráfego pago.

- Cerca de 730 rotas REST, 146 entidades JPA e 69 telas; código privado da empresa.
- Gateway próprio de WhatsApp em Node.js/TypeScript, com webhooks assinados (HMAC) e atualização em tempo real (SSE).
- Controle de acesso com Spring Security: 4 perfis, permissões por equipe e isolamento por empresa, com teste dedicado.
- Dashboards executivos e de tráfego pago (margem, metas, CPL, CAC, ROAS) com exportação Excel e PDF.
- 12 integrações externas (Meta Conversions API, Mercado Pago, Google Sheets, Gemini, AirLabs, Cloudflare R2), com outbox, retentativas e deduplicação.
- Pipeline com GitHub Actions publicando 4 imagens Docker; deploy em Docker Swarm por SHA, com rollback.
- Cerca de 1.400 testes automatizados (JUnit/MockMvc, Vitest, Playwright com axe).

**Desenvolvedor freelancer** (2026 – atual)

- **Bella's CRM**: sistema multi-tenant para uma clínica de estética, em produção (agenda, atendimentos, pacotes, estoque, formulários assinados e WhatsApp).

**Fundador @ Athlon Sports Group** (02/2025 – 12/2025) — plataforma de esporte e tecnologia para atletas.

## Projetos em destaque

**[AI Lesson Studio](https://github.com/TomazAug/ai-lesson-studio)** — transforma um roteiro em videoaula: um módulo de design instrucional divide o conteúdo em capítulos e cenas, gera slides em React renderizados no Chromium, narração cena a cena, legendas SRT/VTT e MP4 sincronizado pela duração real de cada áudio. `TypeScript` `React` `Node.js` `Playwright` `FFmpeg` `Docker`

**[Bella's CRM](https://github.com/TomazAug/bellas-crm-portfolio)** — CRM multi-tenant para clínica de estética, com perfis Administradora, Profissional e Recepção, JWT, Swagger, storage S3 e ambientes de dev, staging e produção. `Java` `Spring Boot` `MySQL` `React` `Docker`

**[Finance OS](https://github.com/TomazAug/finance-os)** — gestão financeira pessoal com faturas de cartão, parcelamentos, metas, alertas por worker e assistente de IA com confirmação de ações. `Next.js` `Prisma` `PostgreSQL` `Vitest` `Playwright`

**[New Athlon](https://github.com/TomazAug/new-athlon)** — PWA de treino com modo offline, fila de sincronização idempotente e segurança por linha (RLS). `Next.js` `Supabase` `Tailwind`

Outros: [Fut Society](https://github.com/TomazAug/fut-society) (Node + SQLite, sem dependências) · [Assessor Simples](https://github.com/TomazAug/assessor-simples) (Spring Boot) · [Escola MVC](https://github.com/TomazAug/escolamvc-academico) (projeto do técnico no SENAI)

## Robótica e publicação

- 📄 Coautor de *Visão computacional aplicada ao robô de resgate OBR* — Anais da Mostra Nacional de Robótica (MNR 2025): robô autônomo com Raspberry Pi 4, Python e OpenCV.
- 🏆 OBR 2025: Melhor Programação do Estado de São Paulo (Resgate) e vice-campeão regional · finalista nacional da MNR · 3 temporadas de FIRST LEGO League.

## Formação

- 🎓 Bacharelado em Ciência e Tecnologia — UFABC (em andamento)
- 🎓 Técnico em Desenvolvimento de Sistemas — SENAI São Paulo (2024–2025)
- ☁️ Google Cloud Computing Foundations (2024)
- 🌐 Inglês C2 — EF SET 88/100

## Contato

📧 tomazaugustoos@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/tomazsilvati)
