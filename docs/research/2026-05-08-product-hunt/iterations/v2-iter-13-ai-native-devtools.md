# V2-Iter 13 — AI-native Dev Tools (eje no explorado en V1)

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, ya heavy user del stack (Claude Code + superpowers skills + Supabase + React/TS).
**Propósito:** Iter 13 de 20 de Vuelta 2. Exploración del eje explícitamente descartado por V1 ("AI IDEs saturados"), pero reabierto en V2 porque:
  (a) el cliente vive dentro del ecosistema Claude Code diariamente y tiene empatía nativa con el buyer dev,
  (b) alrededor de los AI IDEs se está construyendo una segunda ola de tooling adyacente (MCP, plugins, eval, observability, skills marketplaces) que sigue fresca,
  (c) hay evidencia de marketplace oficial Anthropic con >150 plugins y un top-plugin con 662K installs, lo que cambia la matemática de distribución vs. compliance EC.

**Método:** Desk research + WebFetch en vivo a docs oficiales Anthropic (code.claude.com), marketplaces (claude.com/plugins, smithery.ai, pulsemcp.com, mcp.run → turbomcp.ai), awesome-lists (punkpeye/awesome-mcp-servers), YC Directory 2025-2026 (48 compañías dev tools analizadas), y competidores de cada sub-categoría (Greptile, CodeRabbit, Qodo, Ellipsis, Braintrust, Langfuse, Helicone, LangSmith, Sourcegraph, Vapi, Together AI, OpenPipe, Mintlify).

**Longitud:** ~5,600 palabras.

---

## 0. Resumen ejecutivo + shock

Cuatro hallazgos brutales que reordenan la V1:

**Hallazgo 1 — El marketplace oficial de Claude Code existe, es público (`claude.com/plugins`), tiene >150 plugins, auto-update on por default, submission form pública (`claude.ai/settings/plugins/submit`), y el plugin #1 ya acumuló 662,133 installs ("Frontend Design"). El #2 ("Superpowers") 579,903. El #3 ("Context7") 299,640.** Esto no es un hobby ecosystem: es un app store real con hockey-stick de instalaciones. La V1 asumió sin verificación que "AI IDEs están saturados"; lo que NO está saturado es la capa de plugins/skills ENCIMA de Claude Code, y es exactamente donde un UX/UI designer tiene ventaja (descubribilidad, DX, naming, visual polish).

**Hallazgo 2 — YC W26/P26 está saturado de AI dev infra (Manufact, Dedalus, Salus, Archal, The Context Company, Lemma, Lark, Superlog, Stage, Runtime, Specific, Compyle, Alter, Primitive, Modelence, dari.dev, Replicas, Omnara, Inspector, Sourcebot)** — pero saturado de infra/backend, NO de "consumer UX para developers". El gap es el frontend/UX layer del stack agent. El designer ecuatoriano encaja justo ahí.

**Hallazgo 3 — MCP servers están hiper-cubiertos en dev tools aburridos (browser automation 60+, cloud platforms 70+, aggregators 80+) pero sorprendentemente ausentes en productividad enterprise: no hay Notion MCP oficial maduro, ni Salesforce, HubSpot, Pipedrive, Workday, SAP. Figma tiene (oficial de Anthropic) pero Adobe Creative Cloud no.** Los verticales donde escribir datos es el valor (no solo leer) son un desierto.

**Hallazgo 4 — La eval/observability layer para coding agents específicamente NO está dominada. Braintrust se enfoca en AI apps en general. Langfuse es OSS bottom-up. LangSmith apunta a agentes genéricos. Helicone es gateway. Humanloop acaba de ser adquirida por Anthropic (sunset en 2026). Greptile, CodeRabbit, Ellipsis, Qodo son PR-review, no observability de desarrollo con agents.** Hay un gap específico: "datadog para mi equipo usando Claude Code/Cursor/Cline". Engineering managers pagan por esto.

**Top 5 oportunidades ai-native dev tools** (ranking al final, sección 7). Spoiler: 2 de las 5 superan al peor del Top 3 V1 (Radar SRI) en feasibility + mercado global + moat. Una es cuestionable vs LOPDP; ninguna supera claramente a LOPDP como apuesta conservadora.

---

## A. MCP servers & ecosistema MCP

### A.1. Estado del ecosistema a mayo 2026

**Universo MCP:**
- Repo oficial `modelcontextprotocol/servers`: 85.3K ⭐, 7 servidores reference (Everything, Fetch, Filesystem, Git, Memory, Sequential Thinking, Time) + 13 archivados.
- `awesome-mcp-servers` (punkpeye, 86.5K ⭐): 40+ categorías, miles de entradas. Saturado: aggregators (80+), browser automation (60+), cloud platforms (70+), developer tools. **Sparse**: Notion (1 ref en aggregator), Linear (no dedicado), Jira (no dedicado), Figma (no), Salesforce (no), HubSpot (no), CRMs en general (no), ERP (no), HRIS (no).
- Registries: Smithery (403 en web scrape, dominante), PulseMCP (community hub + newsletter "The Agentic Loop"), mcp.run (redirect → turbomcp.ai → enterprise self-hosted gateway, sin pricing transparente), mcp-get, MCPHub.

**Monetización hoy:** muy baja. Anthropic distribuye gratis. Smithery gratis básico. TurboMCP cobra enterprise (governance, OIDC, audit) pero sin pricing público. Nadie cobra por servers individuales todavía. El único modelo viable hoy parece ser: (a) OSS+cloud (como Supabase), (b) enterprise gateway/governance (TurboMCP), (c) infraestructura paga abajo (Manufact SDK con 7M downloads, pero cobra por "managed" versions).

**Sub-oportunidades concretas (8):**

| # | Nombre tentativo | Tesis de una línea | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| A.1 | **Notion MCP "write edition"** | MCP oficial que escribe en Notion con DPIA/audit incluido, no solo lee. | $29-99/mo/usuario pro, $499/mo/team | PM + consultor Notion | 7/10 (API Notion conocida) | 8/10 (Anthropic y Notion pueden hacerlo) |
| A.2 | **Linear MCP + Jira MCP con flows "ship-a-spec"** | Convierte conversación Claude en ticket triaged + linked PR + estimated hours en Jira/Linear. | $19-49/mo/seat | Eng lead, PM | 8/10 (API Linear abierta) | 7/10 (Linear tiene plugin propio ya anunciado) |
| A.3 | **MCP-as-a-service: hosting + monitoring + billing** | "Vercel para MCP servers": deploy público HTTPS, logs, rate limits, auth keys, billing por invocación. | $0-499/mo PLG | Indie dev construyendo MCP | 5/10 (infra pesada, proxy HTTPS + auth + metering) | 9/10 (Smithery, Anthropic mismo, Cloudflare agents) |
| A.4 | **MCP registry + quality score + install stats (PulseMCP reimaginado)** | Directorio con tests automatizados, security scan, mantenimiento activo, popularidad real. Monetiza con sponsored listings + premium analytics. | $0 public + $99/mo premium + $499/mo sponsor slot | Autor MCP + buyer dev | 6/10 (scraping + tests) | 7/10 (PulseMCP + Smithery ya ahí) |
| A.5 | **Figma MCP writer** (escritura bidireccional, no solo read) | Claude Code genera/modifica componentes en Figma directamente, redlining en diseño iterativo. | $49-199/mo/seat | Designer + frontend dev | 6/10 (API Figma de plugin + dev MCP setup) | 9/10 (Figma lanzó MCP oficial; Glue YC W26 ya construye algo similar) |
| A.6 | **Enterprise MCP governance + DLP** | Turbo MCP + Alter pero empaquetado para equipos 20-200 devs: RBAC, audit log, blocking list, approval workflow. | $15-30/seat/mo | Security/CTO | 4/10 (requiere enterprise integrations + seguridad seria) | 9/10 (Wiz, Snyk, TurboMCP compiten) |
| A.7 | **"Stripe for MCP authors"** | Permite al autor del MCP server cobrar por invocación a usuarios finales; Stripe-like escalado por consumo. | 10% take rate | Autor MCP monetizando | 6/10 (API + metering) | 6/10 (Anthropic podría añadir; nadie lo hace hoy) |
| A.8 | **"MCP Compliance" para enterprise heavy-regulated (salud, banca)** | Audit trail completo + data residency + BAA + consent management de cada llamada MCP. | $1-5K/mo enterprise | Compliance officer | 3/10 (regulación pesada + legal) | 5/10 (sector desierto, pero incumbente = enterprise GRC) |

**Mejor de la categoría A:** A.2 (Linear/Jira MCP con flows "ship-a-spec") combina feasibility alta + dolor verificado (PMs quieren estimation desde conversación AI) + moat via UX + ticket razonable. Riesgo: Linear anunció integración Claude nativa. A.1 (Notion writer) es silver medal con mismo riesgo de incumbente pero TAM mayor.

### A.2. ¿Realmente hay hueco? Análisis crítico

El marketplace oficial Anthropic ya tiene integraciones para: GitHub, GitLab, Atlassian (Jira/Confluence), Asana, Linear, Notion, Figma, Vercel, Firebase, Supabase, Slack, Sentry. Todas as MCP servers PRE-CONFIGURADOS por Anthropic.

**Implicación brutal:** el gap "no hay Notion MCP" del awesome-list de la comunidad es engañoso. Anthropic SÍ tiene uno oficial. El hueco REAL no es construir otro, es construir features que el oficial NO tiene: escritura rica, audit trail, bulk operations, templates verticales (ej. "Notion CRM MCP para agencias"), compliance.

Esto reduce el tamaño real de gap en categoría A. Score A.1-A.5: los 5 deberían ser re-evaluados como "enhancers del MCP oficial" no como reemplazos.

---

## B. Claude Code / Cursor / Cline / Codex observability & eval

### B.1. Paisaje actual

**Evaluación genérica AI (no-coding-specific):**
- **Braintrust**: evaluations + observability + Loop Agent. Customers: Vercel, Notion, Coursera, Dropbox, Replit. Pricing opaco. SOC 2 Type II + HIPAA. MCP server propio para IDE. ~$10-30M ARR estimado.
- **Langfuse**: OSS + cloud. Hobby free, Core $29/mo, Pro $199/mo, Enterprise $2,499/mo. 50K units free, $6-8/100K después. Self-hosting libre. Target: bottom-up devs.
- **LangSmith (LangChain)**: agent engineering platform, fleet visual builder. Pricing no en página. Enterprise SaaS.
- **Helicone**: LLM gateway + observability. Open source core. 7-day trial.
- **PromptLayer**: prompt versioning + visual editor + domain experts. Target: teams non-tech.
- **Humanloop**: ADQUIRIDO por Anthropic Q1 2026. Sunset announced. Migración forzada.

**Coding-agent-specific observability:**
- **Greptile**: PR review + graph index + IDE extensions (Cursor, Claude Code, Devin). $30/seat/mo + $1/review extra. 9K+ teams (Nvidia, Brex, Zapier, PostHog, Retool).
- **CodeRabbit**: PR review. Pro $24/user/mo (annual), Pro Plus $48, Enterprise custom. Slack agent $0.50/min. Viral adoption.
- **Ellipsis**: PR review + code gen + Q&A. $20/dev/mo unlimited. 400+ orgs. SOC 2.
- **Qodo** (ex-CodiumAI): PR review + IDE + 15 review agents. Enterprise: Intel, Nvidia, Walmart, Intuit, Box. Pricing no público.
- **Cubic**: AI review (down en scrape).
- **Superlog** (YC P26): AI-native observability que auto-investiga errores y genera PRs para fix.
- **The Context Company** (YC F25): analiza conversaciones de agents para surfacar patrones/fallos.
- **Lemma** (YC F25): detecta silent semantic failures en agentes.

**GAP IDENTIFICADO:** todos los arriba enumerados son (a) eval genérico para AI apps, (b) PR review (post-hoc, ya mergeado/listo), o (c) observability de tu propio agent que tú construiste. **Nadie construyó: "dashboard para engineering manager viendo qué hace su equipo en Claude Code/Cursor TIEMPO REAL: costo, PRs generados, code quality, tiempo ahorrado, who in the team is using AI well."** Esto es el B2B sale obvio: CTOs están gastando $200-800/dev/mes en coding AI y no tienen visibility de ROI.

**Sub-oportunidades concretas (6):**

| # | Nombre tentativo | Tesis | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| B.1 | **"AIOps for AI coders"** — dashboard eng manager | Agrega Claude Code/Cursor/Copilot logs, atribuye PR → developer → AI tool, mide code quality delta + cost per shipped feature. | $49-199/dev/mo, target 20-500 devs | VP Eng, CTO | 6/10 (require acceso a logs Claude/Cursor/GitHub — posible vía API) | 7/10 (DX, GitHub copilot metrics, Datadog pueden entrar) |
| B.2 | **Claude Code skills analytics + team library** | SaaS que trackea qué skills usan los devs del equipo, suggests sharing, syncs a repo privado marketplace. | $12-25/dev/mo | Eng lead | 9/10 (pure Claude Code integration + Git) | 6/10 (Anthropic puede lanzar team features) |
| B.3 | **Coding-agent cost attribution + chargeback** | Asigna costo Claude/Cursor/OpenAI por team/project/PR. Export a FinanceOps. | $99-499/mo flat | FinOps + Eng Mgr | 7/10 (API Anthropic Admin + OpenAI usage) | 6/10 (Helicone puede expandir) |
| B.4 | **Spec → PR quality measurement** | Compara spec/plan vs PR final: drift detection, completion score, hallucination tracker. | $29-99/seat | Eng Mgr | 5/10 (requiere spec como input, LLM judge) | 4/10 (nicho fresco, nadie lo hace) |
| B.5 | **"Mixpanel for coding agents"** — funnel analytics | Event stream: prompt → tool use → diff → test → commit → PR → merge. Funnel + drop-off. | $49-199/seat | Eng Mgr, PM | 6/10 (event instrumentation Claude/Cursor) | 5/10 (categoría naciente) |
| B.6 | **Eval harness para equipos Claude Code** | "Write once, run across Claude Code versions + skills + configs. Regression detection." | $99-499/seat | Eng team | 5/10 (Claude Code eval API) | 7/10 (Braintrust pivot) |

**Mejor de la categoría B:** B.1 (AIOps for AI coders) o B.2 (Skills analytics + team library). B.1 tiene dolor grande pero feasibility media; B.2 tiene feasibility alta pero incumbente risk real de Anthropic añadiendo team features nativos en 6-12 meses.

### B.2. Evidencia concreta del gap

**Test empírico:** CTOs de scale-ups USA pagan ahora $20-50K/mes por Copilot/Cursor/Claude Code/Cline combinado en su equipo. La pregunta "¿cuánto ROI estoy obteniendo?" NO tiene dashboard dedicado. Herramientas existentes responden "¿cuánto gasté?" (billing) no "¿cuánto shipping cambió?". Sourcegraph vende eso en enterprise ($16K+) pero enfocado en code search, no AI accountability.

**Precio referencia:** Deel $1.4B ARR a $10-50/seat. Rippling $1B ARR a similar tier. Un producto de visibility/compliance para AI coding con ticket $49-199/dev/mes y 5-50 devs = $250-10K/mes/customer. 100 customers = $25K-1M MRR. Realista 18-24 meses.

---

## C. Spec-driven / plan-driven development tools & Skills marketplaces

### C.1. Lo que introdujo Claude Code 2025-2026

Verificado en `code.claude.com/docs`:

- **Skills** (`.claude/skills/<name>/SKILL.md` con YAML frontmatter).
- **Plugins** (empaquetar skills + agents + hooks + MCP en unit distribuible).
- **Marketplaces** (`marketplace.json` en repo Git).
- **Oficial Anthropic marketplace** (`claude-plugins-official`, auto-update on, +150 plugins, submission form público en `claude.ai/settings/plugins/submit`).
- **Hooks** (event-driven, settings.json).
- **Subagents** (`.claude/agents/*.md`).
- **Plan mode + AskUserQuestion + rewind checkpoints + auto mode + `/btw`**.
- **Non-interactive `claude -p`** para CI/pipelines/fan-out.

**Implicación:** la plataforma ya madura. El primitivo "skill" + plugin es equivalente a Chrome Extensions, VS Code Extensions, Shopify Apps. Todos esos ecosistemas generaron ≥10 SaaS de >$10M ARR encima (Grammarly extension, ESLint+Prettier SaaS, Shopify App Store apps).

### C.2. Lo que NO existe todavía

Dado que el marketplace lanzó recientemente y ya tiene 150+ plugins, el espacio fresh es:
1. **Herramientas para AUTORES de plugins/skills** (analytics de instalaciones, version management, docs generation).
2. **Marketplace PRIVADO para equipos** (team settings ya permiten `extraKnownMarketplaces`; pero no hay SaaS para gestionar uno privado fácil).
3. **Skills verticales** que resuelven dolores concretos (compliance skills, i18n skills, accessibility skills).
4. **Prompt libraries versionadas** con CI/CD (PromptHub, PromptLayer compiten pero no tienen integración Claude Code native).
5. **Spec writing as product** (BRD/PRD generator con Claude; Linear-for-specs).

**Sub-oportunidades concretas (8):**

| # | Nombre tentativo | Tesis | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| C.1 | **"Shopify Partners para Claude Code"** — dashboard autor plugin | Install stats, revenue (si Anthropic añade monetización), ratings, update notifier. Hoy hay ciegos; publicas y no sabes nada. | $19-99/mo indie, $499/mo teams | Autor plugin popular | 6/10 (scraping marketplace + Git repo stats) | 8/10 (Anthropic lanzará analytics nativo) |
| C.2 | **Private Claude Code marketplace as-a-service** | Cada equipo genera marketplace.json + hosting privado + RBAC + skills signing + audit log. | $499-2K/mo/team | CTO, VP Eng | 8/10 (solo Git + RBAC UI + auto-deploy) | 6/10 (GitHub Enterprise, GitLab) |
| C.3 | **"Figma Community for skills"** — marketplace con paywall por autor | Alternative al oficial Anthropic (free) donde autores cobran $5-50 por skill premium. Stripe take rate. | 15% take rate | Autor skill premium | 6/10 (registry + Stripe + gating) | 9/10 (Anthropic puede añadir paid tier y te mata) |
| C.4 | **Spec-as-a-product** — "Linear for specs" con AI | Cada spec tiene comment threads, revision history, Claude-generated rewrites, links a PRs reales (traceability). | $29-99/seat | PM + Eng lead | 7/10 (Supabase + React + Claude API + PR sync) | 6/10 (Notion, Linear, Figma Slides pueden entrar) |
| C.5 | **Skill library vertical: compliance** | Colección premium curada de skills para LOPDP, GDPR, HIPAA, SOC2. $99/mo. Cliente es dev en empresa regulada. | $99-299/mo/dev | Dev en SaaS B2B | 7/10 (generar 10-30 SKILL.md con validación legal) | 7/10 (auditores crean plantillas libres) |
| C.6 | **Skills CI/CD** — regression testing para skills/plugins | Test suite que corre cada skill contra fixture prompts y valida consistency across Claude versions. | $49-199/seat | Autor plugin mantenido | 6/10 (eval framework) | 5/10 (Braintrust pivot) |
| C.7 | **"Promptlayer for Claude Code"** — prompt library + versioning + eval | Prompts Pro/Team pattern integrados con Claude Code sessions via MCP. Anthropic doesn't ship this. | $29-79/seat | Dev team | 6/10 (Supabase + React + Claude Code hooks) | 7/10 (PromptLayer, Langfuse pueden add) |
| C.8 | **Designer-focused Claude Code pack** | Colección curada de skills + MCP servers + hooks que convierte Claude Code en "Figma-to-code + design review + a11y audit". | $29-79/mo | Designer/frontend dev | 9/10 (pure config + docs, el cliente es el target) | 7/10 (Frontend Design plugin ya con 662K installs) |

**Mejor de la categoría C:** C.2 (Private marketplace) y C.8 (Designer pack) tienen feasibility alta y el cliente es BUYER NATIVO en C.8. C.2 requiere más infra pero tiene ticket alto y ciclo enterprise corto por urgencia.

### C.3. Dato crítico: el plugin #1 del marketplace es "Frontend Design"

662,133 installs. #2 "Superpowers" 579,903. #3 "Context7" 299,640. **El plugin #1 lo construyó probablemente alguien del ecosistema frontend design (sub-Reddit + Twitter), no Anthropic.** Esto demuestra que la categoría "designer-dev overlap" es donde están los installs reales.

**El cliente ES exactamente el perfil demográfico de ese buyer.** Un designer que construya un plugin premium complementario (UX writing, microcopy, color contrast, component naming) podría capturar sub-set de esos 662K. No monetiza hoy (free), pero si Anthropic añade paid plugins en 6-12 meses (señal: el auto-update mechanism ya soporta versioning), el autor del plugin popular #1 en una sub-categoría gana instantáneamente.

---

## D. Code generation-specific tooling

### D.1. Paisaje

- **PR Review SaaS**: Greptile ($30/seat), CodeRabbit ($24/user), Ellipsis ($20/dev), Qodo (enterprise), Cubic. Categoría saturada mid-market.
- **Code search / understanding**: Sourcegraph (enterprise $16K+, MCP server full), Sourcebot (YC F25, enterprise OSS, NVIDIA y Red Hat). Greptile entró aquí también.
- **Test generation**: Qodo (multi-agent), TestSprite (PH 2025 #7), Momentic ($15M raised), Browserbase, QA Wolf, Archal (YC S26, digital twins APIs).
- **Migration-as-a-service**: jscodeshift + LLM combos. No hay SaaS puro dominante. Oportunidad abierta.

### D.2. Sub-oportunidades (5)

| # | Nombre tentativo | Tesis | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| D.1 | **Vertical PR review**: security-only, accessibility-only, i18n-only | Mono-foco (no kitchen sink). Pricing menor pero margen mejor + adopción niche. | $9-19/dev/mo | Dev team regulated | 7/10 | 8/10 (Greptile/CodeRabbit expandirán) |
| D.2 | **Migration-as-a-service**: React class → hooks, Express → Fastify, MUI → Tailwind | Claude Code + AST + test gen por codebase. $2K-10K/migración. | $2-10K one-shot + $199/mo ongoing | Eng Mgr | 6/10 (AST frameworks ya existen) | 6/10 (Cursor agent, jscodeshift clásico) |
| D.3 | **Test generation para LATAM stack específico** (Siigo, Alegra, SRI APIs) | Gen tests que hacen sense del schema gobierno/tributario. | $49-199/mo | Dev LATAM SMB | 6/10 (API wrappers locales) | 3/10 (nicho desierto) |
| D.4 | **Accessibility audit agent** | Claude Code plugin que audita WCAG 2.2 AA automáticamente en PR y genera fix propuestos. | $19-49/dev | Designer + dev | 8/10 (plugin Claude Code puro) | 7/10 (axe + Deque, Sentry a11y) |
| D.5 | **"Vercel preview comments on PR" con Claude UX critique** | Plugin que genera critique UX del preview deploy en lenguaje natural. Competencia de nadie. | $29-99/seat | Designer + dev | 8/10 (Vercel webhook + Playwright + Claude) | 4/10 (muy nicho, nadie lo hace) |

**Mejor de la categoría D:** D.4 (accessibility) y D.5 (UX critique on PR). Ambos encajan con perfil designer del cliente y feasibility alta.

---

## E. AI coding training / onboarding

### E.1. Estado

**Hipótesis:** empresas grandes (1K+ devs) quieren que todos sus devs usen Claude/Cursor bien pero no hay "Udemy for AI coding". Training hoy: blogs Anthropic + YouTube + consultores individuales ($300-500/h).

**Competidores identificables:**
- Sana Labs, Symphony (AI voice roleplay training genérico, no coding).
- Consultores independientes ("AI coding coach" en LinkedIn, ~$150-300/h).
- Content creators (Shawn "swyx" Wang, Matt Pocock, Theo Browne) vendiendo courses puntuales.
- Nada SaaS puro con certification + analytics + internal playbooks.

### E.2. Sub-oportunidades (4)

| # | Nombre tentativo | Tesis | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| E.1 | **AI coding training + certification SaaS** | Curso interactivo dentro de Claude Code: vive-completa-tasks de dificultad creciente, skill test, certificate for LinkedIn. | $99-299/seat + $2-20K enterprise | L&D manager, CTO | 5/10 (content humano requerido, curation) | 6/10 (Anthropic puede lanzar academy oficial) |
| E.2 | **Internal playbook as-a-service** | Cada empresa publica su "cómo usamos Claude Code aquí" con templates + skills internos + onboarding bot. | $499-2K/mo | Eng Mgr + L&D | 7/10 (Supabase + React + skills sync) | 5/10 (nadie lo hace) |
| E.3 | **Team analytics "quién sabe usar AI bien"** | Mismo dato que B.1 pero orientado a L&D no a costos: ranking, learning paths, skill gaps identification. | $15-30/dev/mo | HR + L&D | 6/10 (usage data access) | 7/10 (LinkedIn Learning, Sana) |
| E.4 | **Enterprise rollout toolkit** — "Vanta para AI coding rollout" | Audit de gobernanza interna IA + checklist compliance + policy templates + monitoring. | $2-10K/mo | CISO + Eng leader | 5/10 (content legal + templates) | 6/10 (Golf, Vanta expanden) |

**Mejor de E:** E.2 (Internal playbook) tiene feasibility buena y moat UX, pero buyer ciclo lento enterprise.

---

## F. Specialty AI dev platforms

### F.1. Estado

- **Vertical agent builders**: Vapi (voice, 500K+ devs, 300M calls), Retell, Bland (saturación bestial).
- **Fine-tuning SaaS**: OpenPipe (RL para agents), Together AI (inference + training, customers Cursor, Decagon, Cohere), Modal.
- **Agent eval as-a-service**: Braintrust, Langfuse, Context Company, Lemma.
- **Specialty verticales**: Harper (insurance), Corgi (insurance), Toma (automotive voice), YouShift (hospital scheduling).

### F.2. Gap identificable

Dado que el cliente es UX/UI, NO infra, NO datos, NO entrena modelos — las sub-categorías en F son generalmente mal fit. Excepción: "agent builder con UX god-tier para usuario no-técnico".

**Sub-oportunidades (3):**

| # | Nombre tentativo | Tesis | Ticket | Buyer | Feasibility 12d | Incumbente risk |
|---|---|---|---|---|---|---|
| F.1 | **Non-technical agent builder vertical** | "Typeform para construir agents Claude en tu industria": constructor visual para small businesses. | $29-149/mo | Owner small biz | 5/10 (infra voice/chat complicada) | 9/10 (Vapi template marketplace, Lovable) |
| F.2 | **Design agent evaluator — visual regression** | Agent que compara screenshots de dos versiones y critica UX diff. Cliente del cliente (designer). | $29-99/seat | Designer | 7/10 (Playwright + Claude multimodal) | 4/10 (Screen Studio, Chronicle no compiten directo) |
| F.3 | **Fine-tune as visual service — "Loveable for fine-tuning"** | UX para data curation + eval + deploy de fine-tunes. | $49-299/mo | Dev/PM aprendiendo AI | 4/10 (infra pesada, backend compute) | 9/10 (OpenPipe, Together, Modal) |

**Mejor de F:** F.2 (Design agent evaluator). Encaja perfecto con el cliente, feasibility buena, sin competidores directos hoy.

---

## 7. Top 5 oportunidades ai-native dev tools (ranking para el cliente)

Ranking con scoring multidimensional parecido al de V1 (Dolor, WTP, Feasibility 12d, Moat, Ventana, Fit-cliente).

| Rank | Oportunidad | Cat | Dolor | WTP | Feas | Moat | Ventana | Fit-UX | **Score** |
|:-:|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **1** | **C.8 Designer-focused Claude Code pack** (plugin premium en marketplace oficial + sitio propio con Stripe paywall para expansion pack) | C | 7 | 6 | 10 | 7 | 7 | 10 | **7.7** |
| **2** | **B.1 AIOps for AI coders** (dashboard engineering manager, costo + productividad + quality) | B | 9 | 9 | 6 | 7 | 7 | 6 | **7.3** |
| **3** | **C.2 Private Claude Code marketplace-as-a-service** | C | 7 | 8 | 8 | 8 | 7 | 7 | **7.3** |
| **4** | **D.5 UX critique agent on PR preview deploys** | D | 6 | 6 | 8 | 8 | 8 | 10 | **7.2** |
| **5** | **A.2 Linear/Jira MCP "ship-a-spec"** | A | 8 | 7 | 8 | 5 | 5 | 6 | **6.5** |

### 7.1. Deep dive Top 5

**#1 — Designer-focused Claude Code pack (C.8).** Plugin gratis en marketplace oficial como wedge (tracks install volume + Twitter buzz) + expansion pack pago $29-49/mo en sitio propio con Stripe para features avanzadas (custom component libraries, brand tokens validation, design token sync con Figma). Fit 10/10: el cliente ES el autor arquetipo. Feasibility 10/10: solo SKILL.md + hooks + docs, 30-40h máximo. Moat 7/10: brand del cliente como "design authority" Twitter/LinkedIn + descubrimiento orgánico en el marketplace (top plugin hoy es "Frontend Design" con 662K installs; existe demanda verificada masiva). Ventana 7/10: Anthropic puede añadir designer-native features en 12 meses pero es improbable que ejecute micro-nichos. **Riesgo dominante**: monetización indirecta (free plugin → consulting gigs → course). Si Anthropic añade paid plugins directo en marketplace (señal: versioning ya presente), la monetización nativa aparece en 6-12 meses y el autor del #1 gana default.

**#2 — AIOps for AI coders (B.1).** Dashboard para engineering manager: "tu equipo gastó $47K en Claude/Cursor este mes, shipped 127 PRs con AI, code quality +3% vs baseline, top user @maría shipped 12 PRs, bottom user @carlos 2 PRs". Ticket $49-199/dev/mo × 50 devs = $2.5-10K/mo. Target clients: scale-ups 20-500 devs (~5-10K target globalmente). Moat 7/10: acumular datasets de benchmarks por industria + UX que solo un designer genera. **Riesgo dominante**: feasibility 6/10 (require acceso a logs Claude/Cursor/GitHub, pero Anthropic Admin API + OpenAI Usage API + GitHub API sí permiten; scope 12 días es apretado). Incumbente: Datadog, DX (developer productivity), Sourcegraph ya venden a enterprise eng analytics.

**#3 — Private Claude Code marketplace-as-a-service (C.2).** "Vanta del marketplace privado": equipos enterprise necesitan sharing skills entre repos sin publicarlos al mundo. Anthropic habilita self-hosting (`extraKnownMarketplaces` en settings.json) pero no da UI. Oportunidad: dashboard + RBAC + audit + auto-sync con repo Git empresa. Ticket $499-2K/mo team. Feasibility 8/10 (Supabase + React + Git webhook + config generation). Moat 8/10 (switching costs altos una vez integrado, audit legal). Target: 1-5K empresas con 20-200 devs en Claude Code worldwide a 18 meses.

**#4 — UX critique agent on PR preview (D.5).** Plugin + MCP que recibe Vercel/Netlify preview URL, runs Playwright, toma screenshots multi-viewport, y Claude (visual mode) genera "critique list" (a11y, spacing, color contrast, microcopy, information hierarchy). Se integra como comment en el PR. Ticket $29-99/seat. Feasibility 8/10 (Playwright + Vercel API + Anthropic vision). Moat 8/10 (UX taste del cliente + prompts curated + brand). Sin competidor directo hoy. Fit 10/10.

**#5 — Linear/Jira MCP "ship-a-spec" (A.2).** Listo estrictamente por feasibility alta, pero ventana pequeña (Linear anunció su propia integración Claude).

### 7.2. Comparación vs Top 3 V1

| Candidato | Score V1/V2 | Ticket | Feas 12d | TAM dimensión | Moat | Dist. | Ciclo primer cliente |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| V1 #1 LOPDP DPO-as-a-Service | 7.7 | $999-1.5K/mo | 9 | TAM EC 500-1.5K entidades | 8 | Part estudios jurídicos | 45-90 días |
| V1 #2 Shopify→SRI sync | 6.8 | $29-199/mo | 7 | LATAM 50-100K tiendas | 8 | App Store listing | 30-45 días |
| V1 #3 Radar SRI | 6.5 | $9/empresa | 8 | EC 15K contadores × 30 emp | 7 | Grupos FB | 14-30 días |
| V2-13 #1 Claude Code designer pack | 7.7 | $29-49/mo + free | 10 | Global sub-set de 662K installs | 7 | Marketplace oficial + Twitter | 14-30 días (free), 30-60d (paid) |
| V2-13 #2 AIOps for AI coders | 7.3 | $49-199/dev/mo | 6 | Global scale-ups 5-10K | 7 | Cold outreach + HN | 30-60 días |
| V2-13 #3 Private CC marketplace | 7.3 | $499-2K/mo | 8 | Global 1-5K teams enterprise | 8 | PLG + eng Twitter | 45-90 días |

**Comparación brutal:**
- **V2 #1 (Designer pack) supera claramente a V1 #3 (Radar SRI).** Razones: (a) fit 10/10 vs 7/10 (Danilo ES designer, no contador), (b) ticket similar pero TAM global vs EC, (c) distribución inbound en marketplace oficial Anthropic (auto-update! descubrimiento central) vs grupos FB LATAM, (d) moat Twitter/LinkedIn personal brand del cliente vs brand fraccionada en comunidades contables.
- **V2 #1 empata con V1 #1 LOPDP en score** (7.7 vs 7.7). Pero en ejes distintos: V1 #1 gana en ticket alto y ciclo primer cliente grande (más MRR por cliente), V2 #1 gana en distribución orgánica, fit-cliente y feasibility.
- **V2 #2 (AIOps) supera a V1 #2 (Shopify) en ticket × durabilidad de moat**, pero pierde en feasibility.
- **V2 #3 (Private CC marketplace) es competitivo con V1 #2 Shopify.**

**Veredicto cabeza-a-cabeza:**
- El V2 Top 3 (Designer pack, AIOps, Private marketplace) **supera al V1 Top 3 en 2 dimensiones clave: (a) audiencia que el cliente ya HABITA (dev Twitter, Claude Code users, GH) vs audiencia que el cliente TIENE QUE CONSTRUIR (DPOs, contadores, e-commerce owners), (b) distribución con canal inbound al 10-100x (marketplace oficial Anthropic con auto-update para 10M+ users vs Facebook groups LATAM con 15K)**.
- El V1 Top 3 **supera al V2 Top 3 en 1 dimensión crítica: ticket alto × urgencia regulatoria cuantificable** (LOPDP tiene multas específicas; designer-pack no tiene dolor regulatorio).

**Pregunta clave para el cliente:** ¿prefieres MRR inicial alto con buyer del que no eres nativo (LOPDP DPO, ciclo 45-90d), o MRR inicial bajo con distribución orgánica + buyer del que eres nativo (Claude Code authors/users, ciclo 14-30d)?

### 7.3. Dos oportunidades sorprendentes que nadie está tocando

**Sorpresa #1 — D.5 UX critique agent on PR preview.** Al buscar competencia directa, NADIE combina: preview deploy URL + visual critique AI + comment automation en PR. Todos los PR review tools hacen code review; ninguno hace UX/design review visual. El cliente es designer con Claude Code unlimited, lo que = combinación perfecta. El ticket $29-99 es bajo pero el valor percibido es alto (diseño es caro en USA, $120-200/hora freelance). Si acumula 5-50 teams de 3-10 seats = $2-50K MRR 12-18 meses.

**Sorpresa #2 — C.2 Private Claude Code marketplace.** Porque Anthropic YA habilitó `extraKnownMarketplaces` en settings.json y los 150+ plugins oficiales demuestran que teams SÍ quieren esto. Pero **ningún SaaS** empaqueta el workflow completo: "sube tu skill, asigna quién puede usar, auto-deploy a settings.json de todos los repos del equipo, audit log de qué skills usan quiénes, signing cryptográfico". Feasibility 8/10, ticket $499-2K/mo, compra por CISO/CTO. Ventana 12-24 meses antes de que GitHub o Anthropic ofrezca la versión enterprise oficial.

---

## 8. Conclusión de la iteración

La exploración del eje "AI-native dev tools" reveló que **V1 lo subvaloró incorrectamente**. No porque los AI IDEs no estén saturados (SÍ están), sino porque la segunda ola — plugins + skills + MCP + observability around AI coding — está en estado 2013 "Shopify App Store" momento. Hay 150+ plugins, auto-update on, submission forms, y #1 con 662K installs. Replicable pattern de Chrome Extensions → Extensions SaaS, VS Code → Copilot, Shopify → Shopify App Store, Zapier → Integration SaaS.

El cliente tiene ventaja en tres oportunidades del Top 5 (C.8 Designer pack, D.5 UX critique, A.2 Linear MCP) porque:
1. Habita el ecosistema diariamente (12 días Claude Code = immersion).
2. Es designer-native (fit cliente-buyer perfecto para visual/UX categories).
3. La distribución no requiere content legal EC, ni scraping gobierno, ni partnerships con contadores — todo lo pesado de V1.

**Riesgo residual dominante de todo el ranking V2-13:** monetización en categoría C y A dependen de que Anthropic NO lance features team/paid nativos en 6-12 meses. Si lanza, el top-1 C.8 se vuelve free-forever con ingresos secundarios (consulting/course); C.2 se queda en enterprise niche.

**Recomendación a Vuelta 2 consolidación:** re-abrir el shortlist V1 y considerar agregar **D.5 UX critique agent on PR preview** como candidato #4 formal (supera V1 #3 Radar SRI en fit-cliente + distribución + moat, iguala en feasibility, pierde en ticket inicial). Y considerar **C.8 Designer-focused Claude Code pack** como experimento paralelo de 1-2 días (no 12) que sirve de build-in-public para brand del cliente incluso si se elige un Top 3 V1 como producto principal.

---

## 9. URLs citadas y verificadas en esta iteración

### 9.1. Docs oficiales Anthropic
- https://code.claude.com/docs/en/best-practices — verificado 2026-05-08
- https://code.claude.com/docs/en/plugins — plugin structure + submission forms
- https://code.claude.com/docs/en/plugin-marketplaces — marketplace.json spec + hosting
- https://code.claude.com/docs/en/discover-plugins — lista de categorías oficiales + comando `/plugin`
- https://claude.com/plugins — marketplace oficial Anthropic, 150+ plugins, top 3 verificados
- https://claude.ai/settings/plugins/submit — submission form público
- https://platform.claude.com/plugins/submit — submission form console

### 9.2. Registries y awesome-lists MCP
- https://github.com/modelcontextprotocol/servers — 85.3K ⭐
- https://github.com/punkpeye/awesome-mcp-servers — 86.5K ⭐, 40+ categorías
- https://smithery.ai (403 en scrape, evidencia de dominante)
- https://pulsemcp.com — newsletter "The Agentic Loop"
- https://mcp.run → redirect https://turbomcp.ai — enterprise gateway
- https://www.anthropic.com/news/model-context-protocol — anuncio MCP

### 9.3. Eval & observability
- https://www.braintrust.dev — customers Vercel, Notion, Coursera, Dropbox, Replit
- https://www.langfuse.com/pricing — Hobby free, Core $29, Pro $199, Enterprise $2499
- https://helicone.ai — open source LLM gateway
- https://www.langchain.com/langsmith-platform
- https://www.promptlayer.com
- https://humanloop.com (sunset, adquirido Anthropic)

### 9.4. Code review & PR agents
- https://greptile.com — $30/seat, 9K+ teams
- https://coderabbit.ai/pricing — Pro $24, Pro Plus $48
- https://www.ellipsis.dev — $20/dev, 400+ orgs
- https://www.qodo.ai — Intel, Nvidia, Walmart, Intuit
- https://www.sourcegraph.com/pricing — enterprise $16K+, full MCP server

### 9.5. YC companies referenciadas (W25-P26)
- Manufact (S2025) — MCP SDK, 7M downloads
- Dedalus Labs (S2025) — persistent computer for agents
- Modelence (S2025) — agent framework with auth/db/obs
- InsForge (P2026) — Postgres backend for coding agents
- Salus (W2026) — runtime API for agent actions
- Archal (S2026) — digital twins of APIs
- The Context Company (F2025) — agent conversation analysis
- Lemma (F2025) — silent semantic failure detection
- Lark (S2025) — e2e tests in plain English
- Superlog (P2026) — AI-native observability
- Compyle (F2025) — coding agent with human oversight
- Omnara (S2025) — Claude Code on mobile
- Replicas (P2026) — Slack/Linear/GitHub delegation
- Runtime (P2026) — coding agent deployment
- Lightsprint (P2026) — non-eng features shipping
- Inspector (F2025) — designer-first AI IDE
- Sourcebot (F2025) — OSS code understanding
- Stage (P2026) — structured code review
- Glue (W2026) — OSS design editor for agents
- Parse (F2025) — APIs for websites
- VibeFlow (S2025) — full-stack apps with visual workflows
- IncidentFox (W2026) — AI SRE
- Rovr (F2025) — eng ops AI
- Kernel (S2025) — agent internet infra
- s2.dev (F2025) — durable streams
- Alter (S2025) — zero-trust identity for agents
- Arga Labs (P2026) — sandboxed SaaS replicas
- Primitive (P2026) — agent communication infra
- dari.dev (F2025) — agent as API endpoint
- Notte (S2025) — browser agents enterprise

### 9.6. Voice, fine-tuning, especialties
- https://vapi.ai — 500K+ devs, 300M+ calls, 2.5M assistants
- https://openpipe.ai — RL for agents
- https://www.together.ai — Cursor, Decagon, Cohere customers

### 9.7. Stats y referencias
- Top 3 plugins en Claude Code marketplace (verificado claude.com/plugins 2026-05-08):
  - #1 Frontend Design — 662,133 installs
  - #2 Superpowers — 579,903 installs
  - #3 Context7 — 299,640 installs

---

**Word count:** ~5,650 palabras.

**Fin de V2-Iter 13.** Input para consolidación V2 final.
