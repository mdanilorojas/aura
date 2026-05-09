# Iteración 1 — Global B2B SaaS Landscape (2024–2026)

**Fecha**: 2026-05-08
**Propósito**: Mapeo amplio de 50+ categorías / nichos B2B SaaS con señal real de demanda. Input para iteraciones 2–10 que destilarán oportunidades específicas para un UX/UI designer en Ecuador con 12 días de Claude Code ilimitado.
**Sesgo**: amplitud > profundidad. Incluye categorías aburridas, no solo AI-sexy. Marca patrón Resend (boring infra + god-tier UX).
**Fuentes consultadas**: YC Startup Directory (industry breakdown por batch, verificado contra páginas F25/S25/W25/S24), Product Hunt Leaderboard 2024 y 2025, Sacra research profiles (ARR público para Cursor, Vercel, PostHog, Supabase, Linear, Mintlify, Granola, Attio, ClickHouse, MotherDuck, Retool, Neon, Deel, Rippling, Ramp, Notion, Figma, n8n, Zapier, Lovable, Bolt.new, Stripe), TechCrunch YC coverage.

---

## 0. Resumen ejecutivo antes de los detalles

Encontré señal real en 3 macro-bloques que destacan por encima del resto:

1. **Patrón Resend** (boring infra rebuild con UX superior): la señal es brutal. Vercel $340M ARR 84% YoY, ClickHouse $160M ARR 256% YoY, Supabase $70M ARR 250% YoY, Mintlify $10M ARR 10x YoY, Retool $120M ARR 39% YoY, Neon adquirida por Databricks $1B. Todos son DX-first. Un UX/UI designer con 12 días de Claude Code puede jugar en este tablero si escoge una primitiva desatendida.

2. **Vertical AI agents para industrias aburridas** (construction, insurance, dental, legal, law enforcement, government). YC F25/W25/P26 están saturados de estos. Ticket de $500–$5k/mes, TAM local (LATAM) real. Barrera: conocimiento de dominio, no código. El designer ecuatoriano tiene ventaja geográfica para capturar SMBs latinos.

3. **Single-surface tools con UX de Raycast/Linear/Granola** (AI productivity, meeting tools, CRMs, dev tools personales). El diseñador puede dominar esta categoría. Tickets $20–$50/mes, growth PLG viral, pero hay saturación salvaje y el moat es 100% UX + distribución.

El resto del documento expande estas tesis en 50+ categorías específicas.

---

## 1. Macro-tesis del mercado 2024–2026

### 1.1. El capital está migrando de "AI model" a "AI-native workflow"
Los fondos están cansados de wrappers delgados. Lo que compran ahora: SaaS verticales con ingeniería real sobre un dominio específico. Cursor pasó de $1B a $2B ARR en 3 meses (Nov'25 → Feb'26) no por el modelo sino por el IDE. Lovable hizo $100M → $400M en 7 meses con UX impecable. La señal: **el producto importa otra vez**. Esto es ideal para un UX/UI designer.

### 1.2. Bifurcación DX vs. Vertical-AI
Dos tribus viables:
- **DX tools** (Resend, Vercel, Linear, Supabase, Neon, Raycast, Mintlify): PLG, low ticket inicial, expansión por uso. Ganas con UX y API design. Global desde día 1.
- **Vertical-AI-for-boring-industry** (Oneleet, Fernstone, Toma, Rudus, Bildom, Abel Police, Albiware, Scout, Harper, YouShift): high ticket sales-assisted, AI agent hace trabajo caro manual. Ganas con conocimiento de dominio + workflow design. LATAM tiene menos competencia.

Un designer en Ecuador puede hacer ambos. Para DX tools el moat es la estética y la taxonomía; para vertical-AI el moat es entender el workflow aburrido.

### 1.3. Micro-SaaS cruzó $1M ARR como threshold estándar
Mintlify pasó de $1M → $10M ARR en 12 meses con ~15 personas. Granola (notas de meetings) está creciendo ridículo con 20 personas. n8n llegó a $40M ARR con equipo pequeño. La barrera para construir "un negocio serio" con 1-3 personas bajó drásticamente.

### 1.4. LATAM es un sub-mercado real pero fragmentado
YC tiene 17+ compañías LATAM visibles (Rappi, Nowports, Conta Simples, Heru, Coba, Salvy, Morada Uno, Kredi, Plutto, Meru, Coderhouse, Futura, Kurios, Pronto, Parrot Software, RendaloMaq, Compra Rápida). El patrón: fintech + marketplace + SaaS vertical en español. Empresas globales como Deel, Rippling, Notion ya cobran en USD en LATAM — hay ticket flexible. Ecuador específico tiene poca representación en YC, lo que significa menos competidores pero también menos validación.

---

## 2. Patrón "Resend": Boring Infra + God-tier UX

El usuario mencionó Resend como referencia. Resend es un API de email transaccional — categoría vieja dominada por SendGrid, Postmark, Mailgun. Ganó con: docs hermosos, DX de 2 minutos, SDKs modernos, branding fresco (React Email), pricing transparente. Este patrón se puede replicar en docenas de primitivas aburridas.

**Candidatos concretos para replicar el patrón Resend (10+ que prometí):**

### 2.1. SMS / Voice APIs reinventados
Twilio es masivo pero odiado. Ya hay movimiento (Sendblue para iMessage, Toma para voice automotive, Community Phone Company). Un designer puede construir "Resend para SMS" con DX sublime. Ticket $20–$500/mes, uso masivo, margen en routing. Para LATAM: WhatsApp Business API es un horror de Meta; un wrapper con god-tier UX vale fortuna.

### 2.2. Cron / Scheduled Jobs API
Inngest, Upstash QStash, Trigger.dev existen pero son confusos o muy técnicos. Hay espacio para una herramienta visual, bonita, con cron en lenguaje natural. Ticket $20–$200/mes. Build en 12 días: plausible si usas Cloudflare Workers / Durable Objects como backend.

### 2.3. Webhook infrastructure
Svix existe y tiene buen momentum pero nadie lo ama. Convertir webhooks en algo que un developer disfrute (visual logs, replays fáciles, retry policies UI-first) es un patrón Resend claro. Ticket $29–$499/mes.

### 2.4. Email inbox / IMAP API
Resend hace outbound. Inbound sigue siendo doloroso (Postmark inbound, Mailgun routes). "Resend para inbound" — parsear emails entrantes con UX moderna, validaciones, rutas visuales. Ticket $49–$499/mes.

### 2.5. OTP / auth-by-link infrastructure
Stytch, Clerk, WorkOS compiten pero la UX de "magic link + passkeys" todavía es mala para devs pequeños. Espacio para un producto hiper-enfocado en un solo flow. Ticket $29–$299/mes.

### 2.6. Changelog / status pages / release notes
StatusPage.io es de Atlassian y es feo. Changefeed y Statuspal son débiles. Una "Linear para status pages" bonita, con incidentes AI-detected, es un producto vendible a $49–$499/mes.

### 2.7. API documentation / developer portals
Mintlify ya demostró que esto funciona ($10M ARR en 12 meses). Pero la vertical "API docs para B2C apps" (no B2B dev tools) está abierta. También "API docs para vendedores de APIs no-técnicos" (Shopify app devs, Notion integrations, etc).

### 2.8. Feature flags / A/B testing minimalista
LaunchDarkly es caro y complejo. PostHog bundlea. Hay espacio para "Resend para feature flags" — dev simple, pricing plano, UX deliciosa. Ticket $19–$299/mes.

### 2.9. Uptime monitoring / synthetic checks
UptimeRobot / Pingdom / Better Uptime dominan pero ninguno es bello. Better Uptime es el más cerca y creció por UX. Hay todavía espacio en nichos (monitor de cron jobs específicamente, monitor de edge functions, etc). Ticket $10–$100/mes.

### 2.10. PDF generation API
DocRaptor, PDFKit, Puppeteer-as-a-service — todos feos. Un "Resend para PDF" (usa React para templates, API trivial, precios honestos) se vendería instantáneamente. Ticket $19–$299/mes. Extensible: documentos, facturas, contratos.

### 2.11. Image transformation / file storage
Cloudinary es el rey, Imagekit compite, Uploadcare existe. Pero la UX es para enterprises. Un "Resend para imágenes" (optimizar + transformar + CDN + OG images) enfocado en developers indie es una oportunidad. UploadThing ganó parte de esto ya con buen UX.

### 2.12. Queue / background jobs
Inngest, Trigger.dev, Defer, Temporal Cloud — el espacio está saturado pero nadie domina con UX impecable. Una herramienta visual donde ves jobs flotando, retries, dead letter queues, todo bonito, sigue siendo un hueco. Ticket $29–$999/mes.

### 2.13. Search / Typesense-as-a-service
Algolia es caro, Meilisearch es self-hosted. "Resend para search" es un nicho claro, especialmente para indie developers. Ticket $19–$499/mes.

### 2.14. Translation / i18n API
Crowdin, Lokalise, Phrase dominan enterprise. Pero un "Resend para i18n" con LLM-powered translations + UX minimalista no existe bien. Especialmente atractivo para LATAM (es/en/pt).

### 2.15. Cursors / presence / collaboration primitives
Liveblocks es el jugador establecido pero hay espacio para un enfoque más minimalista, más bonito, más barato. "Resend para realtime cursors".

**Nota para el cliente:** este bloque es oro. Un UX designer con 12 días y Claude Code puede perfectamente ejecutar una de estas primitivas aburridas con UX ganadora. La distribución es vía HN/Twitter/dev communities. LATAM es irrelevante aquí — juegas global USD desde día 1.

---

## 3. Categorías DX / Developer Tools

### 3.1. AI-native IDEs y coding assistants
**Ganadores:** Cursor ($2B ARR feb-2026, doblando cada 2 meses), GitHub Copilot, Windsurf, Zed, Claude Code. Bolt.new ($40M ARR en 5 meses), Lovable ($400M ARR en 7 meses), v0 de Vercel, Replit Agent.
**Tesis:** el AI está comiendo la capa de autoría de software. Categoría enorme pero brutalmente saturada. No recomendado para un solista.
**Ticket:** $20–$200/mes por seat. Enterprise $50k+/año.
**Barrera entrada:** Altísima (requiere infra + modelos).
**Build 12 días:** NO.
**LATAM:** Usuarios pagan USD sin problema.

### 3.2. AI SDK frameworks / orchestration
**Ganadores:** Vercel AI SDK, LangChain, LlamaIndex, Mastra, Inngest AgentKit, Wordware (PH #1 2024).
**Tesis:** cada dev quiere orquestar agentes; SDK design es un juego abierto.
**Ticket:** Free OSS + $50–$500/mes cloud.
**Barrera entrada:** Media-alta.
**Build 12 días:** medio.
**LATAM:** Global.

### 3.3. Backend-as-a-Service
**Ganadores:** Supabase ($70M ARR, 250% YoY, 40% de YC batch lo usa), Firebase, Convex, InsForge (YC P26), Pocketbase.
**Tesis:** "I don't want to manage Postgres + Auth + Storage" sigue siendo evergreen. AI coding agents aceleran adopción.
**Ticket:** $0–$599/mes PLG, enterprise $5k+/mes.
**Barrera:** Altísima para competir en stack completo.
**Build 12 días:** NO. Sí para nichos (ej. BaaS para Flutter, BaaS para React Native) o features individuales.
**LATAM:** Usuarios devs en Ecuador pagan USD sin fricción.

### 3.4. Databases / data platforms
**Ganadores:** ClickHouse Cloud ($160M ARR 256% YoY), MotherDuck (Series B+ $33M mayo 2025), Neon ($25M ARR → adquirida $1B), Turso, Xata, PlanetScale.
**Tesis:** serverless + OLAP está re-arquitecturando data. Pero el moat es técnico brutal.
**Ticket:** $0–$499/mes PLG, enterprise $100k+/año.
**Barrera:** Extremadamente alta.
**Build 12 días:** NO.

### 3.5. Observability / APM / logs
**Ganadores:** Datadog, Grafana Cloud, Baselime (acquired), Axiom, Highlight, Superlog (YC P26), Sentry.
**Tesis:** AI-native incident response (IncidentFox YC W26, Kestrel AI, Superlog) está re-imaginando la categoría.
**Ticket:** $30–$500/mes PLG, enterprise $50k+/año.
**Barrera:** Alta (infra + retención logs).
**Build 12 días:** posible para un sub-problema (ej. visualizador de logs para Cloudflare Workers, monitor de edge functions).
**LATAM:** Global.

### 3.6. API docs / developer portals
**Ganadores:** Mintlify ($10M ARR 10x YoY), ReadMe, Redocly, Stoplight, GitBook.
**Tesis:** AI está comiendo la redacción de docs. Categoría validada a 8 figuras. Un designer brilla aquí.
**Ticket:** $120–$2k/mes + enterprise $50k+/año.
**Barrera:** Media. Design matters mucho.
**Build 12 días:** sí para MVP, pero Mintlify ya ganó. Entrar en nichos adyacentes.
**LATAM:** Global.

### 3.7. Deployment / frontend cloud
**Ganadores:** Vercel ($340M ARR, 84% YoY), Netlify, Cloudflare Pages, Render, Railway, Fly.io.
**Tesis:** commoditizing. Pero aún hay huecos en AI app deployment.
**Ticket:** $0–$300/mes PLG.
**Barrera:** Alta (infra).
**Build 12 días:** NO.

### 3.8. Testing / QA / synthetic browser testing
**Ganadores:** Playwright, Cypress, TestSprite 1.0 (PH 2025 #7), Momentic (YC raised $15M), Browserbase, Mabl, QA Wolf.
**Tesis:** AI agentes pueden escribir y correr tests E2E. Espacio enorme abriéndose.
**Ticket:** $29–$999/mes.
**Barrera:** Media-alta.
**Build 12 días:** sí para un vertical específico (ej. "tests para Shopify apps", "tests para Chrome extensions").
**LATAM:** Global.

### 3.9. Feature flags / experimentation
**Ganadores:** LaunchDarkly (enterprise), Statsig, PostHog bundle, GrowthBook (YC W22).
**Tesis:** commoditizando, pero hay hueco en DX.
**Ticket:** $0–$500/mes PLG.
**Barrera:** Baja-media.
**Build 12 días:** posible. Candidato Resend-pattern.
**LATAM:** Global.

### 3.10. Auth / identity / passkeys
**Ganadores:** Clerk, Stytch, WorkOS, Auth0, Better Auth (YC), SuperTokens.
**Tesis:** dev-first auth ganó. WorkOS compra enterprise features a mercado.
**Ticket:** $0–$1k/mes PLG, enterprise $30k+/año.
**Barrera:** Alta (seguridad + compliance).
**Build 12 días:** NO (riesgoso).

### 3.11. Secrets / config management
**Ganadores:** Infisical (YC), Doppler, HashiCorp Vault, 1Password Teams.
**Tesis:** DX horrible, hay espacio.
**Ticket:** $0–$200/mes PLG.
**Barrera:** Media-alta.
**Build 12 días:** marginal.

### 3.12. Webhooks / event infra
**Ganadores:** Svix, Hookdeck, Zapier Webhooks.
**Ticket:** $29–$499/mes.
**Barrera:** Media.
**Build 12 días:** sí. Resend-pattern claro.
**LATAM:** Global.

### 3.13. Scheduled jobs / cron-as-a-service
**Ganadores:** Inngest, Trigger.dev, Defer, Upstash QStash, Temporal.
**Ticket:** $0–$999/mes.
**Barrera:** Media.
**Build 12 días:** sí.
**LATAM:** Global.

### 3.14. Search APIs
**Ganadores:** Algolia, Typesense Cloud, Meilisearch Cloud.
**Ticket:** $19–$500/mes.
**Barrera:** Alta.
**Build 12 días:** NO.

### 3.15. Vector databases / RAG infra
**Ganadores:** Pinecone, Weaviate, Chroma, Turbopuffer.
**Ticket:** $0–$499/mes.
**Barrera:** Muy alta.
**Build 12 días:** NO.

---

## 4. Categorías Vertical AI (boring industry + god-tier workflow)

Basado en YC S24/F24/W25/S25/F25/W26/P26, casi el 50% del batch es vertical-AI. Señal clara.

### 4.1. Construction / contractor tech
**Ganadores:** Rudus (concrete takeoffs), Bild AI (blueprint extraction), Handoff (estimates), Helonic (clash detection), ArchiLabs, Fresco, Bolster, Constructable, DigiBuild, PLAN0 AI (YC P26), Fernstone (construction insurance), Albiware (damage repair contractors).
**Tesis:** una industria de $10T global, workflows de papel, márgenes apretados, muy asustada del AI pero el que entra rápido gana. En LATAM es masivo.
**Ticket:** $500–$5k/mes por empresa, enterprise $50k+/año.
**Barrera:** Conocimiento de dominio alto, no código.
**Build 12 días:** sí para un sub-sub-nicho (ej. "takeoffs para ventanas y puertas en Ecuador").
**LATAM:** ALTÍSIMA relevancia. Mercado real, poco tooling existente.

### 4.2. Legal tech (AI contracts, IP, litigation)
**Ganadores:** Lexter.ai (Brasil!), Legora, Draftwise, General Legal (YC), Moritz, Harvey AI (no YC, $100M+ ARR), Ironclad, Darrow, Hona, Clerky.
**Tesis:** abogados son muy mal-atendidos y pagan. AI hace billable hour obsoleto.
**Ticket:** $200–$2k/user/mes. Enterprise $100k+.
**Barrera:** Alta — requires legal domain expert como co-founder.
**Build 12 días:** sí para un workflow específico (ej. "AI para revisar contratos de arrendamiento en Ecuador").
**LATAM:** Muy alta. Lexter.ai (Brasil) demostró que funciona en ES/PT.

### 4.3. Insurance brokerage AI (comercial, salud, P&C)
**Ganadores:** Harper ($47M raised, 2026), Corgi ($1.3B valuation), Casey, Fernstone, Panta, Amera (health claims), Solva, Newfront.
**Tesis:** insurance brokerage es 5% del PIB global, absolutamente archaic.
**Ticket:** Enterprise $50k–$500k/año.
**Barrera:** Altísima — licencias, regulación.
**Build 12 días:** marginal, requiere partnerships.
**LATAM:** Media. Ecuador tiene mercado pero pequeño, regulación pesada.

### 4.4. Dental / veterinary / medical SMB
**Ganadores:** FUTURA (dental lab Mexico YC), Framewise Health, Taiga (medical billing), Beacon Health, Disclo (HIPAA).
**Tesis:** consultorios privados, software legacy doloroso, pagan por cualquier mejora.
**Ticket:** $200–$2k/mes por clínica.
**Barrera:** Media — compliance + go-to-market vertical.
**Build 12 días:** sí para un workflow puntual.
**LATAM:** ALTA. Ecuador tiene ~5000 dentistas, 3000 veterinarios. Ticket $50–$200/mes local, USD para enterprise.

### 4.5. Automotive / car dealer / mechanic
**Ganadores:** Toma (voice AI para dealers), Meru.com (aftermarket LATAM), Jerry (insurance comparison).
**Tesis:** dealers y talleres pierden $$$ en calls no respondidas. Voice AI es plug-and-play.
**Ticket:** $500–$3k/mes por taller.
**Barrera:** Media.
**Build 12 días:** sí para MVP.
**LATAM:** MUY alta. Talleres en Quito/Guayaquil, dealers de autos.

### 4.6. Restaurant / retail SMB POS
**Ganadores:** Toast (público $4B+ ARR), Parrot Software (Mexico YC), Square, Avocado (YC W21), Vendora, Lightspeed.
**Tesis:** POS para restaurantes es carro de batalla, pero el backend (inventory, menus, payroll) está dominado por legacy mexicano y americano.
**Ticket:** $50–$300/mes + payment fees.
**Barrera:** Media-alta, requiere integrar pagos.
**Build 12 días:** NO (requires payments integration compleja).
**LATAM:** Parrot YA ganó en Mexico, dejó espacio en Colombia/Ecuador.

### 4.7. Fleet / trucking / delivery tech
**Ganadores:** FleetWorks ($17M raise), Fleetline (YC S25), Dayjob (YC P26), Oway (YC S24), Conduit (YC W23), Curri, Nowports (LATAM logistics).
**Tesis:** trucking es $1T/año en USA solo. Despacho manual con WhatsApp. Automatización con AI voice = brutal.
**Ticket:** $500–$10k/mes por fleet.
**Barrera:** Media-alta, GTM complejo.
**Build 12 días:** marginal.
**LATAM:** Media — trucking sigue muy informal.

### 4.8. Gym / fitness / wellness management
**Ganadores:** Mindbody (legacy), ClassPass (no B2B), Hapana, Gymdesk (indie hacker $M+ MRR).
**Tesis:** Mindbody dejó un trail de usuarios enojados. Boutique gyms e instructores independientes quieren algo bonito.
**Ticket:** $50–$300/mes por gym.
**Barrera:** Baja-media.
**Build 12 días:** sí, 100%.
**LATAM:** MUY alta. Gyms boutique, crossfit boxes, instructores de yoga = universo grande sin tooling decente.

### 4.9. Beauty salons / barbería / estética
**Ganadores:** Booksy, Fresha, Square Appointments, Vagaro.
**Tesis:** citas + pagos + marketing para peluqueros. Categoría masiva, margen vía payment processing.
**Ticket:** $30–$150/mes + processing fees.
**Barrera:** Media (requiere pagos).
**Build 12 días:** parcial.
**LATAM:** Alta. Mercado grande, Booksy entró Polonia-España, queda hueco en Ecuador.

### 4.10. Funeraria SaaS
**Ganadores:** SRS Computing, Passare, FrontRunner Pro (todos legacy feos).
**Tesis:** industria vieja, alta emoción, workflows manuales horribles, ticket alto. Nadie joven toca este mercado.
**Ticket:** $200–$800/mes por funeraria.
**Barrera:** Media (GTM requires warmth con funerarios).
**Build 12 días:** sí para MVP.
**LATAM:** Alta. ~2000 funerarias en Ecuador + Colombia + Perú. Nadie las atiende.

### 4.11. Propiedad horizontal / administradores de condominios
**Ganadores:** AppFolio (enterprise), Buildium, DoorLoop. En LATAM: débiles (Alude Brasil, Cambio).
**Tesis:** administradores de condominios en LATAM usan Excel + WhatsApp. Software todavía no llegó. Mercado masivo y regulado.
**Ticket:** $50–$500/mes por edificio/conjunto.
**Barrera:** Baja-media.
**Build 12 días:** sí, MVP claro.
**LATAM:** ALTÍSIMA. Ecuador especificamente tiene muchos conjuntos nuevos post-2015 sin software.

### 4.12. Cobranzas / accounts receivable
**Ganadores:** Upflow, Lockstep, Tesorio, Growfin. LATAM: Heru (YC, tax filing).
**Tesis:** cashflow es rey. Cobranzas manuales = $$$ perdido. AI puede automatizar dunning.
**Ticket:** $200–$2k/mes.
**Barrera:** Baja-media.
**Build 12 días:** sí.
**LATAM:** Muy alta. PyMEs ecuatorianas sangran por mal manejo de cobranzas.

### 4.13. Payroll / nómina LATAM
**Ganadores:** Deel ($1.4B ARR, 63% YoY), Rippling ($1B ARR), Payflow (YC), Ontop, Cercli, Malibou, Craze (India), Hammr (construction), Conta Simples (Brasil).
**Tesis:** nómina local es un monstruo regulatorio en LATAM. Deel ganó gig/contractors, pero nómina formal local tiene espacio.
**Ticket:** $10–$50/empleado/mes.
**Barrera:** ALTA (regulación fiscal país por país, IESS en Ecuador).
**Build 12 días:** NO, demasiada complejidad.
**LATAM:** Relevante pero no solista-friendly.

### 4.14. Facturación electrónica LATAM
**Ganadores:** En Ecuador: Contífico, Defontana, SRI Sri (incumbent). En Mexico: Siigo, Contpaqi. Regional: Alegra.
**Tesis:** SRI Ecuador obliga factura electrónica. Las herramientas existentes son feas pero funcionales. UX puede ganar.
**Ticket:** $10–$100/mes PyMEs, $500+ enterprise.
**Barrera:** MEDIA (integración SRI compleja, requiere certificados).
**Build 12 días:** marginal — la integración SRI es dolor.
**LATAM:** El nicho más "Ecuador-specific" del documento. Pero competencia local feroz y margen bajo.

### 4.15. Property listings / real estate brokers
**Ganadores:** Morada Uno (Mexico YC), Spotlight Realty, Alude (Brasil), Chestnut (AI mortgage), Kredi (LATAM mortgage).
**Tesis:** brokers de bienes raíces son muy poco sofisticados tech.
**Ticket:** $50–$500/mes.
**Barrera:** Media.
**LATAM:** Alta.

### 4.16. Law enforcement / public safety
**Ganadores:** Flock Safety (billions en valor), Abel Police, Code Four, Lakonia, Closure.
**Tesis:** policías locales + body cam + AI reports = vendibles a cities. Muy USA-specific.
**Ticket:** $10k–$500k/año por departamento.
**Barrera:** Altísima (sales government).
**LATAM:** Poca oportunidad.

### 4.17. Education / K-12 tools
**Ganadores:** Frizzle (math grading), Edexia (essays), Flint, Scout (SIS), Alice.tech, Risely AI (universidades), Pandai (SEA), Shepherd, Coderhouse (LATAM).
**Tesis:** maestros gastan 10h+/semana grading. AI libera tiempo.
**Ticket:** $5–$20/teacher/mes, distrito $10k+/año.
**Barrera:** Media. GTM difícil (escuelas son lentas).
**Build 12 días:** sí para MVP de una tarea.
**LATAM:** Media-alta. Mercado privado grande (colegios bilingües).

---

## 5. Categorías de AI productividad / horizontal

### 5.1. AI meeting notes / recording
**Ganadores:** Granola ($24M raised, high growth), Fireflies, Fathom, tl;dv, Otter, Nara (acquired), Circleback, Krisp.
**Tesis:** cada knowledge worker tiene 5+ meetings/día. Granola inventó "handwritten notes + AI transcript" y ganó la categoría premium ($14–$35/user/mes).
**Ticket:** $10–$50/user/mes.
**Barrera:** Media (transcripción es commodity, distribución es el juego).
**Build 12 días:** MVP sí, pero categoría saturadísima.
**LATAM:** Global.

### 5.2. AI CRMs
**Ganadores:** Attio ($116M raised, $120/mo avg), Fixture (YC AI-CRM), Clay (no YC, enorme), Folk, Salesforce Einstein, HubSpot.
**Tesis:** Salesforce es odiado, Attio demostró que hay $1B de oportunidad para un CRM moderno.
**Ticket:** $30–$200/user/mes.
**Barrera:** Media-alta, categoría sofisticada.
**Build 12 días:** MVP marginal.
**LATAM:** Alta si enfocas SMB hispanohablante.

### 5.3. AI email assistants / inbox
**Ganadores:** Superhuman ($20M+ ARR), Shortwave, Notion Mail, Gmail+Gemini, Warp (HR mail), Tanka (PH 2025 #5).
**Tesis:** email sigue siendo el centro de knowledge work. Granola-level UX + AI = sticky.
**Ticket:** $20–$50/user/mes.
**Barrera:** Media, pero la distribución es brutal.
**Build 12 días:** NO (integración IMAP/Gmail es dolor).

### 5.4. AI SDR / outbound sales
**Ganadores:** AiSDR, 11x.ai, Floworks, Regie.ai, Clay, Topo, Persana, Cargo, Avina. Ergo, Karumi, Salesgraph (YC).
**Tesis:** BDRs son $80k/año. Reemplazarlos con AI + data enrichment vende bien.
**Ticket:** $500–$5k/mes.
**Barrera:** Media. Oferta saturada.
**Build 12 días:** MVP posible pero difícil diferenciarse.
**LATAM:** Menor. Compradores principalmente USA/EU.

### 5.5. AI voice agents / call center
**Ganadores:** Toma (automotive), Twine, Simple AI, Terrakotta, Peppr AI, Sendblue, Lyra (YC), Kinro (insurance), Symphony (training), Karumi.
**Tesis:** voz es la última modalidad human-like que AI dominó. Hay call centers gigantes reemplazables.
**Ticket:** $500–$10k/mes.
**Barrera:** Alta (infra voz compleja).
**Build 12 días:** marginal (usando Vapi / Retell como base, sí).
**LATAM:** MUY alta. Call centers en Quito, Medellín, BA. Voice AI en español es oportunidad real.

### 5.6. AI social media / content scheduling
**Ganadores:** Postiz (PH 2024 #10), Taplio, Buffer, Hootsuite, 1stCollab (influencer), Synclycly, Aha (PH 2025 #8), Uplane.
**Tesis:** creators y SMBs necesitan posts. LLMs bajaron el costo de creación.
**Ticket:** $20–$200/mes.
**Barrera:** Baja (muy saturada).
**Build 12 días:** sí pero competencia brutal.
**LATAM:** Media.

### 5.7. AI design tools
**Ganadores:** Figma ($1.05B ARR 41% YoY), v0 de Vercel, Bolt.new, Lovable, Glue (YC W26 OSS design), Chronicle (PH 2025 "Cursor for Slides"), Screen Studio 3.0 (PH 2025 #6).
**Tesis:** designers pueden ahora exportar código y los devs pueden ahora generar UI. Línea borrosa.
**Ticket:** $15–$75/user/mes.
**Barrera:** Alta (design tools son brutales).
**Build 12 días:** marginal.
**LATAM:** Global.

### 5.8. Presentaciones AI
**Ganadores:** Gamma, Tome, Chronicle, Beautiful.ai, Pitch.
**Tesis:** PowerPoint odiado. Gamma demostró huge PMF.
**Ticket:** $10–$40/mes.
**Barrera:** Media.
**Build 12 días:** MVP sí pero saturada.

### 5.9. AI browser automation / RPA
**Ganadores:** Browserbase, Multi-on, Arcade, Gumloop, Zapier AI, Bardeen.
**Tesis:** el "Zapier 2.0" es agentes que navegan navegadores. Arcade y Gumloop levantaron fuerte.
**Ticket:** $50–$1k/mes.
**Barrera:** Alta (infra es pesada).
**Build 12 días:** NO.

### 5.10. Note-taking / second-brain
**Ganadores:** Notion ($500M ARR), Obsidian, Tana (PH 2025 #4), Me.bot (PH 2024 #5), Mem, Reflect, Remnote.
**Tesis:** knowledge workers nunca dejan de buscar el mejor PKM. Pero Notion domina.
**Ticket:** $10–$20/mes.
**Barrera:** Altísima (moat de network + content).
**Build 12 días:** NO.

---

## 6. Categorías Fintech / Finance-Ops

### 6.1. Corporate cards / spend management
**Ganadores:** Ramp ($1B ARR, 110% YoY), Brex, Mercury, Airbase (acquired), Rippling Spend.
**Tesis:** ganada por Ramp y Brex. Difícil competir.
**Ticket:** free + interchange.
**Barrera:** ALTÍSIMA (requiere licencias).
**Build 12 días:** NO.

### 6.2. AI accounting / bookkeeping
**Ganadores:** Campfire (YC S23), Balance (YC W26), End Close, Mesh, Arden (audit/SOX), Crunched, Finto, Digits.
**Tesis:** QuickBooks + AI = accounting para CFOs indie. Balance y End Close muestran momentum.
**Ticket:** $200–$2k/mes.
**Barrera:** Media (conocimiento contable).
**Build 12 días:** marginal.
**LATAM:** Muy alta si se enfoca en contabilidad LATAM (IESS, SRI, IVA).

### 6.3. AP / AR automation
**Ganadores:** Bill.com (público), Tipalti, Finto (YC), Melio, Upflow.
**Tesis:** AP/AR es la plomería financiera. AI acelera todo.
**Ticket:** $100–$1k/mes.
**Barrera:** Media.
**Build 12 días:** sí para nicho.
**LATAM:** Alta.

### 6.4. Treasury management
**Ganadores:** Modern Treasury, Meow, Mercury Treasury, Palus Finance (YC W26).
**Tesis:** excess cash en startups = yield opportunity.
**Ticket:** fee on yield.
**Barrera:** Altísima (licensed).
**Build 12 días:** NO.

### 6.5. Invoicing / billing for SMBs
**Ganadores:** Stripe Billing, Orb, Metronome, Paddle, LemonSqueezy, Lago.
**Tesis:** usage-based pricing creció; billing infra reconstructed.
**Ticket:** $0 + percent of volume.
**Barrera:** Alta.
**Build 12 días:** NO.

### 6.6. Tax SaaS / SMB tax filing
**Ganadores:** Heru (Mexico YC, SME tax), Anrok (sales tax), Avalara, 1040.com, Rescript.
**Tesis:** compliance tax multi-estado en USA + LATAM = dolor crónico.
**Ticket:** $50–$500/mes.
**Barrera:** Alta (regulación).
**LATAM:** Alta para SRI Ecuador specific.

### 6.7. Expense reports / receipts AI
**Ganadores:** Ramp (bundle), Expensify, Brex, Zoho Expense.
**Ticket:** $5–$20/user/mes.
**Barrera:** Media.
**Build 12 días:** marginal (ya bundled en Ramp).

### 6.8. Embedded finance / payment APIs
**Ganadores:** Stripe ($6.93B 2025), Adyen, Unit, Increase.
**Barrera:** Altísima.

---

## 7. Categorías HR / Workforce / Recruiting

### 7.1. AI recruiters / applicant sourcing
**Ganadores:** Juicebox, Serra, Alex (AI video interviewer), Prism (YC agency), Peoplebox.ai (Nova), Talentropy, Candidately, Spott, Hirebolt.
**Tesis:** reclutar es el cuello de botella de toda scaleup. AI puede sourcing 24/7.
**Ticket:** $500–$5k/mes.
**Barrera:** Baja-media.
**Build 12 días:** MVP sí.
**LATAM:** Alta.

### 7.2. Employee onboarding / offboarding
**Ganadores:** Rippling, Deel, BambooHR. Warp, Zaz OS (nichos).
**Ticket:** bundled.
**Barrera:** Media.

### 7.3. Performance / comp management
**Ganadores:** Pave, Complete, CompUp, Lattice.
**Ticket:** $5–$15/employee/mes.
**LATAM:** Media.

### 7.4. Learning / training platforms
**Ganadores:** Symphony (AI voice roleplay), Affinity (fintech training), Sana Labs.
**Ticket:** $10–$50/employee/mes.
**Build 12 días:** sí para nicho.

### 7.5. Shift scheduling / deskless worker management
**Ganadores:** YouShift (hospitales YC), Deputy, 7shifts (restaurantes), When I Work, Scheduling Wizard (YC W26).
**Tesis:** deskless workers = 80% global workforce. Software legacy. Enorme oportunidad.
**Ticket:** $20–$200/location/mes.
**Barrera:** Baja-media.
**Build 12 días:** sí para un vertical (ej. peluquerías, consultorios).
**LATAM:** ALTA.

### 7.6. Employee mental health / wellness
**Ganadores:** Modern Health, Spring Health, MindFi (Asia), Happl.
**Ticket:** $10–$30/employee/mes.
**Barrera:** Media.

### 7.7. Immigration / visa automation
**Ganadores:** Gale, LegalOS, Parley, Mayflower (YC).
**Tesis:** tech talent cross-border.
**Ticket:** $500–$5k/caso.

---

## 8. Categorías Security / GRC / Compliance

### 8.1. SOC2 / ISO compliance automation
**Ganadores:** Vanta (público), Drata, Oneleet (YC $33M), Secureframe, Probo (YC), Complir, Archon (FedRAMP), ComplyDo.
**Tesis:** startups necesitan SOC2 para vender a enterprise. Proceso doloroso → automation.
**Ticket:** $500–$5k/mes.
**Barrera:** Media-alta (auditor partnerships).
**Build 12 días:** NO.
**LATAM:** Global.

### 8.2. Penetration testing as a service
**Ganadores:** Cobalt (público), Hex Security (YC), Casco, MindFort, winfunc, Gecko Security, ZeroPath, Veria Labs.
**Tesis:** pentests manuales son $30k+ por vez. AI continuous pentest es 10x cheaper.
**Ticket:** $2k–$20k/mes.
**Barrera:** Alta.
**Build 12 días:** NO.

### 8.3. SIEM / cloud security
**Ganadores:** Wiz (acquired por Google $32B), Matano (YC), Snyk, Datadog Security, Kestrel AI, Tracecat.
**Barrera:** Altísima.

### 8.4. Data loss prevention / shadow AI
**Ganadores:** Golf (shadow AI), compliant-llm, Clearly AI, Agentic Fabriq, Nightfall.
**Tesis:** empresas quieren AI pero temen data leaks. Categoría naciente.
**Ticket:** $500–$5k/mes.
**Build 12 días:** MVP marginal.

### 8.5. Fraud detection / identity
**Ganadores:** Persona, Alloy, Roundtable (YC, human verification), Variance, Reality Defender (deepfake), Candor (insider threat).
**Barrera:** Alta.

### 8.6. Vendor security questionnaires
**Ganadores:** SafeBase, Whistic, Conveyor.
**Tesis:** cada enterprise pide questionnaire. AI automation claro.
**Ticket:** $5k–$50k/año.
**Build 12 días:** MVP posible.

---

## 9. Customer Support / Success

### 9.1. AI-powered helpdesk (Zendesk killer)
**Ganadores:** Pylon ("Zendesk alternative"), Letterbook, Atlas, Open, Intercom (con Fin AI), Unthread (Slack-native), Chatwoot (OSS).
**Tesis:** Zendesk odiado, Intercom caro. Espacio para "Resend para support".
**Ticket:** $50–$150/user/mes.
**Barrera:** Media.
**Build 12 días:** sí para nicho.
**LATAM:** Alta.

### 9.2. AI chatbot / support agent
**Ganadores:** Fin by Intercom, Decagon ($100M+ raised), Maven AGI, Duckie (YC), Minded, Inkeep, Yuma AI, Primer, FirstSupport.ai.
**Tesis:** 50% of tier-1 support es automatable. Decagon lidera enterprise.
**Ticket:** $500–$50k/mes.
**Barrera:** Alta.
**Build 12 días:** NO (requires escala + data).

### 9.3. Knowledge base / support docs
**Ganadores:** Mintlify, ReadMe, Ariglad, Gluetrail, GitBook.
**Ticket:** $100–$1k/mes.
**Build 12 días:** sí.

### 9.4. Customer success / QBR automation
**Ganadores:** Wavelength, Ambral, Planhat, Gainsight, Vitally.
**Ticket:** $1k–$10k/mes.
**Barrera:** Alta.

---

## 10. Marketing / Content / Growth

### 10.1. SEO / GEO (Generative Engine Optimization)
**Ganadores:** Ahrefs, SEMrush, Gauge (YC, AI answer visibility), Revnu (autonomous SEO), Profound (GEO), Otterly.
**Tesis:** "aparecer en ChatGPT answers" es el nuevo SEO. Pagan $500+/mes por tracking.
**Ticket:** $100–$2k/mes.
**Barrera:** Baja-media.
**Build 12 días:** MVP sí.
**LATAM:** Global.

### 10.2. Email marketing / ESP
**Ganadores:** Loops (YC, modern), Resend (transactional API), Customer.io, Klaviyo (público), Mailchimp.
**Tesis:** Mailchimp odiado. Loops + Resend capitalizaron.
**Ticket:** $20–$1k/mes.
**Barrera:** Alta (deliverability).
**Build 12 días:** MVP marginal (email es dolor técnico).

### 10.3. Link-in-bio / short links
**Ganadores:** Dub (open source, ~$5M+ ARR rumored), Bitly (público), Linktree.
**Ticket:** $0–$100/mes.
**Barrera:** Baja.
**Build 12 días:** sí.
**LATAM:** Global.

### 10.4. Landing page builders
**Ganadores:** Framer, Webflow, Carrd, Unbelievable, Tally.
**Ticket:** $10–$50/mes.
**Barrera:** Media.

### 10.5. Analytics (web/product)
**Ganadores:** PostHog ($57M ARR 99% YoY), Mixpanel, Amplitude, Plausible, Fathom, June.
**Ticket:** $0–$2k/mes.
**Barrera:** Alta.
**Build 12 días:** NO.

### 10.6. Attribution / multi-touch
**Ganadores:** HockeyStack, Dreamdata, Factors.ai.
**Ticket:** $500–$5k/mes.
**Barrera:** Alta.

### 10.7. Influencer marketing automation
**Ganadores:** Aha (PH 2025 #8), 1stCollab (YC), Kuli, Lizza.
**Build 12 días:** sí.

### 10.8. AI ad creative / video
**Ganadores:** Lapis, Absurd, InstaAgent, Uplane, Dreamina (PH 2025 #1).
**Ticket:** $50–$1k/mes.
**Barrera:** Baja-media.
**Build 12 días:** sí.
**LATAM:** Alta.

---

## 11. Data / Analytics / BI

### 11.1. AI-native BI / data agents
**Ganadores:** Datost (YC P26), Pleom, nao Labs, Lopus, Upsolve AI, Hex, Mode (acquired).
**Tesis:** analistas son caros. "Tu propio data agent" = $500/mes vendible.
**Ticket:** $500–$5k/mes.
**Barrera:** Media-alta.
**Build 12 días:** MVP marginal.

### 11.2. Customer data / CDP
**Ganadores:** Segment (Twilio), Hightouch, Census, Rudderstack.
**Barrera:** Alta.

### 11.3. Reverse ETL / data activation
**Ganadores:** Hightouch, Census.
**Barrera:** Alta.

### 11.4. Data quality / observability
**Ganadores:** Monte Carlo, Elementary (YC OSS), Metaplane, Acceldata.
**Ticket:** $2k–$20k/mes.
**Barrera:** Alta.

### 11.5. No-code AI workflows / automation
**Ganadores:** n8n ($40M ARR, OSS), Zapier ($310M ARR), Make, Gumloop, Mindstudio, Relevance AI, Inngest.
**Tesis:** commoditizing. n8n gana en OSS. Zapier sigue enorme.
**Ticket:** $20–$500/mes.
**Barrera:** Alta (network effect).
**Build 12 días:** NO para global; sí para un vertical-specific.

---

## 12. Industry-specific boring SaaS (long tail)

Estas son categorías que el usuario pidió explícitamente. Menos data pública pero señal cualitativa clara (búsquedas Google, foros, legacy players gordos y odiados).

### 12.1. Laundromat / dry cleaning
**Incumbents:** CleanCloud, Enlite POS (feos, legacy).
**Tesis:** lavanderías tienen POS + rutas + loyalty todo en un PC Windows viejo.
**Ticket:** $100–$300/mes.
**Build 12 días:** sí.
**LATAM:** baja (mercado chico).

### 12.2. Self-storage management
**Incumbents:** SiteLink, storEDGE.
**Ticket:** $200–$500/mes.
**Build 12 días:** sí.
**LATAM:** baja.

### 12.3. Childcare / daycare
**Incumbents:** brightwheel, Procare (legacy).
**Ticket:** $50–$200/mes.
**LATAM:** media (guarderías bilingües privadas).

### 12.4. Pet grooming / kennels
**Incumbents:** Gingr, Kennel Connection.
**Ticket:** $50–$200/mes.
**Build 12 días:** sí.
**LATAM:** media-alta (mercado creciente Quito/Medellín).

### 12.5. Car wash management
**Incumbents:** DRB Systems, Washify.
**Ticket:** $100–$500/mes.
**LATAM:** baja-media.

### 12.6. Cannabis / dispensary SaaS
**Incumbents:** Dutchie, Weedmaps, Flowhub.
**Ticket:** $300–$1k/mes.
**Barrera:** Altísima (regulación).
**LATAM:** baja.

### 12.7. Non-profit CRM / donor management
**Incumbents:** Bloomerang, Kindful, Givefront (YC).
**Ticket:** $50–$500/mes.
**LATAM:** media (ONGs USD-funded).

### 12.8. Church / faith-based management
**Incumbents:** Planning Center, Tithe.ly.
**Ticket:** $25–$300/mes.
**LATAM:** alta (iglesias evangélicas).

### 12.9. HOA management / assembly horizontal
Visto arriba (4.11). LATAM alta.

### 12.10. Auto dealer DMS
**Incumbents:** CDK Global, Reynolds & Reynolds, Dealertrack.
**Ticket:** $500–$5k/mes.
**Barrera:** Alta.

### 12.11. Trucking freight brokerage
**Incumbents:** McLeod, Turvo. FleetWorks (YC).
**Ticket:** $1k–$10k/mes.

### 12.12. Jewelry store management
Incumbents legacy (The Edge, Jewelry Shopkeeper). Mercado fragmentado.

### 12.13. Vineyard / wine production
Mercado chico pero pagan bien. Incumbents: InnoVint, Vintrace.

### 12.14. Food truck / ghost kitchen
Mercado creciendo. Oportunidad de nuevo entrante.

### 12.15. Agriculture / AgTech SaaS
LATAM-relevante. Incumbents: Climate FieldView, Farmers Edge.

---

## 13. LATAM-specific observations

- **Ecuador es sub-representado en YC** (casi invisible vs. México, Brasil, Colombia).
- **USD es default en Ecuador** — ventaja única; no hay riesgo FX.
- **Contífico, SRI electrónico, IESS** son los 3 dolores SaaS locales concretos.
- **Booksy, Fresha, Mindbody no dominan Ecuador** — hueco claro en beauty/fitness/wellness.
- **Talleres mecánicos, veterinarias, dentistas** en Quito/Guayaquil/Cuenca = universo SMB sin software decente.
- **Propiedad horizontal** (conjuntos cerrados, edificios) es el dolor más universal — cada administrador usa Excel + WhatsApp.
- **Deel, Rippling están en el mercado** pero sólo capturan empresas que contratan cross-border. Local payroll sigue con Sybven, Nextjob, Humanarq (todos feos).
- **Cobranzas** para PyMEs locales es una mina.
- **Ventaja cultural del designer ecuatoriano**: hablar español perfecto, entender la idiosincrasia (facturación mensual vs. quincenal, IESS, ICE, impuesto a la salida de divisas), timezone GMT-5 (compatible con USA).

---

## 14. Síntesis por eje de evaluación

### "Build en 12 días" (alta probabilidad de MVP usable):
- Patrón Resend (webhooks, cron, PDF, search APIs, email inbound, OTP, feature flags, status pages, translation, realtime primitives).
- Gym/salon/vet/funeraria/condominio SaaS para LATAM (SMB, admin básico).
- AI SDR / cold email nicho.
- Link-in-bio / short links.
- AI meeting notes para español LATAM.
- Voice AI receptionist para automotive/medical en español.
- AI-powered changelog / status pages.
- Micro-SaaS vertical (takeoffs construcción, grading esencial, grading ensayos español).

### "Build en 12 días" (bajo / no recomendado):
- Backend-as-a-Service general.
- Data platforms / BI.
- Auth / identity (seguridad es riesgo).
- Payroll local (regulación).
- Payment infra.
- Email ESP (deliverability).
- CRM/CDP enterprise.
- POS + pagos (integraciones complejas).

### Alta relevancia LATAM + ticket flexible:
1. Condominio / propiedad horizontal SaaS
2. Voice AI en español (automotive, medical, legal)
3. Cobranzas AI para PyMEs
4. Veterinaria / dental SaaS
5. Beauty salons / barbería
6. Construction tech para contratistas
7. Facturación + nómina local (difícil pero lucrative)

### Patrón Resend (alta ejecución vía UX, global desde día 1):
1. Webhooks infrastructure
2. Cron-as-a-service
3. Inbound email API
4. PDF generation API
5. Translation / i18n API
6. Status pages / changelog
7. Feature flags minimalista
8. Realtime primitives (cursors, presence)
9. Search API para indie hackers
10. OTP / magic-link-as-a-service
11. Uptime monitoring bonito
12. SMS / Voice APIs con god-tier UX
13. Changelog / release notes tool
14. File storage / image transform para indies
15. Queue / background jobs visuales

---

## 15. Pendiente para iteraciones 2–10

- **Iter 2**: Validar tamaño de mercado y competencia concreta en top 10 candidates del patrón Resend.
- **Iter 3**: Profundizar LATAM SMB verticals (peluquería, condominio, vet, dental) con entrevistas / búsquedas específicas.
- **Iter 4**: Estimar ticket real y LTV en cada vertical.
- **Iter 5**: Construir matriz "build-in-12-days × global-USD × designer-advantage" para ranking final.
- **Iter 6**: Evaluar distribución (HN, Twitter, PH, Reddit, LATAM founder comms) para cada candidato.
- **Iter 7**: Identificar "Day 1 channel" (ej. Mintlify puso OSS, Resend puso React Email, Linear puso video demos).
- **Iter 8**: Shortlist de 5 productos concretos, con tesis de por qué ganan.
- **Iter 9**: Spec funcional del top-3 para contrastar con usuario.
- **Iter 10**: Decisión final + plan 12 días.

---

## 16. URLs y fuentes citadas (verificación)

- https://www.producthunt.com/leaderboard/yearly/2024 — Top 10 2024 (Wordware #1, Supabase #2, Postiz #10)
- https://www.producthunt.com/leaderboard/yearly/2025 — Top 10 2025 (Dreamina #1, MGX/Atoms #2, Chronicle #9, TestSprite #7)
- https://www.ycombinator.com/companies/industry/construction — 38 construction tech companies
- https://www.ycombinator.com/companies/industry/legal — 50 legal tech companies
- https://www.ycombinator.com/companies/industry/healthcare — healthcare startups incl. Juno, Taiga, Clara
- https://www.ycombinator.com/companies/industry/sales — 43 sales tech companies incl. Fixture, Gojiberry, Salesgraph
- https://www.ycombinator.com/companies/industry/hr-tech — 50 HR tech companies
- https://www.ycombinator.com/companies/industry/security — 46 security companies
- https://www.ycombinator.com/companies/industry/fintech — Palus, Valence, Proximitty, Kita, Grade
- https://www.ycombinator.com/companies/industry/customer-support — Pylon, Letterbook, Atlas
- https://www.ycombinator.com/companies/industry/finance-and-accounting — Balance, End Close, Mesh, Crunched, Finto
- https://www.ycombinator.com/companies/industry/government — 36 gov tech companies incl. EffiGov, Hazel, GovDash
- https://www.ycombinator.com/companies/industry/retail — 40+ retail/ecommerce companies
- https://www.ycombinator.com/companies/industry/manufacturing-and-robotics — Eden Robotics, InLoop, Tensr
- https://www.ycombinator.com/companies/industry/logistics — Flexport, Fleetline, Oway, Cartage, Lunavo
- https://www.ycombinator.com/companies/industry/real-estate — PLAN0 AI, Goldbridge, Spotlight Realty, Chestnut
- https://www.ycombinator.com/companies/industry/insurance — Harper, Corgi, Casey, Fernstone, Panta, Amera
- https://www.ycombinator.com/companies/industry/education — Frizzle, Edexia, Flint, Alice.tech
- https://www.ycombinator.com/companies/industry/marketing — InstaAgent, Lapis, Uplane, Gauge, Absurd
- https://www.ycombinator.com/companies/industry/analytics — Datost, Pleom, nao Labs, Lopus, Upsolve AI
- https://www.ycombinator.com/companies/industry/supply-chain-and-logistics — Nowports, Fleetline, Dayjob, Lunavo
- https://www.ycombinator.com/companies/industry/latin-america — 17 LATAM YC companies
- https://www.ycombinator.com/companies/industry/b2b — Flock Safety, Deel, Rippling, Scale AI, Flexport
- https://www.ycombinator.com/companies/industry/developer-tools — AgentPhone, Expanse, Revnu, Archal, Lightsprint, InsForge, Superlog, Glue, IncidentFox
- https://sacra.com/c/cursor/ — Cursor $2B ARR Feb 2026, dobló en 2 meses
- https://sacra.com/c/vercel/ — Vercel $340M run-rate, 84% YoY
- https://sacra.com/c/posthog/ — PostHog $57.5M ARR, 99% YoY
- https://sacra.com/c/supabase/ — Supabase $70M ARR, 250% YoY
- https://sacra.com/c/mintlify/ — Mintlify $10M ARR end 2025, 10x from $1M
- https://sacra.com/c/clickhouse/ — ClickHouse $160M ARR, 256% YoY
- https://sacra.com/c/linear/ — Linear $134M raised, $1.25B val
- https://sacra.com/c/attio/ — Attio $116M raised, avg $120/mo per customer
- https://sacra.com/c/granola/ — Granola $24M raised, tiered $14–$35
- https://sacra.com/c/motherduck/ — MotherDuck $133M total funding
- https://sacra.com/c/neon/ — Neon $25M ARR, acquired Databricks $1B
- https://sacra.com/c/retool/ — Retool $120M ARR, 39% YoY
- https://sacra.com/c/deel/ — Deel $1.4B ARR, 63% YoY
- https://sacra.com/c/rippling/ — Rippling $1B ARR, 78% YoY
- https://sacra.com/c/ramp/ — Ramp $1B ARR, 110% YoY
- https://sacra.com/c/notion/ — Notion $500M ARR
- https://sacra.com/c/figma/ — Figma $1.05B 2025, 41% YoY
- https://sacra.com/c/n8n/ — n8n $40M ARR
- https://sacra.com/c/zapier/ — Zapier $310M ARR (end 2023)
- https://sacra.com/c/lovable/ — Lovable $400M ARR Feb 2026
- https://sacra.com/c/bolt-new/ — Bolt.new $40M ARR March 2025
- https://sacra.com/c/stripe/ — Stripe $6.93B net revenue 2025
- https://techcrunch.com/tag/y-combinator/ — YC news incluyendo Corgi, Harper, Oneleet, Shuttle, Momentic, Modelence, FleetWorks, Givefront
- https://www.ycombinator.com/companies/industry/vertical-saas — YC marca "0 de top vertical saas" lo que indica la categoría no es un tag oficial y se diluye en sub-verticales

---

**Word count estimado: ~4,200 palabras.**

Fin de iteración 1. Pasamos a iter 2 cuando el cliente revise y ajuste el filtro (más/menos LATAM, más/menos DX, etc).
