# Deep Dive — #1 Recomendado de Vuelta 2: Proposal & Scope AI para design/dev agencies USA/EU

**Fecha:** 2026-05-08
**Contexto:** este documento profundiza exclusivamente el recomendado #1 del Top 3 de Vuelta 2. Complementa el maestro (`vuelta-02-master.md`) con detalle operativo suficiente para que el cliente pueda tomar decisión de construcción en las próximas 48-72 horas. Incluye una sección **"Explícamelo simple"** extensa y con ejemplo concreto, siguiendo el requerimiento del cliente (`_user-explain-note.md`).
**Longitud:** ~6,200 palabras.
**Alcance:** descripción producto, buyer persona con journey día -30 a día 365, pricing con matemática completa, competidores directos con tabla, MVP 12 días día-por-día, integraciones, riesgos, plan validación 30 días, plan B si no valida, y escenarios de upside 5%/20%/50% TAM.

---

## 1. Explícamelo simple — sin jerga, con ejemplo concreto

Antes de cualquier tesis de negocio, el cliente (Danilo) dijo literalmente: **"la opción número uno ni la entiendo bien, ponla donde me la expliques bien, con mockups o algo"**. Esta sección cumple con eso. El resto del documento viene después.

### 1.1 La frase de una línea que tu mamá entiende

> "Un software que le escribe propuestas comerciales a los dueños de estudios de diseño en Estados Unidos, con inteligencia artificial, y les detecta cuando un cliente les está pidiendo algo que no cobraron."

No menciona jerga. No menciona "SaaS", "B2B", "scope creep", "AI-native", "CRM", "pipeline". Solo menciona: **propuesta** (todos saben qué es), **estudio de diseño** (todos saben qué es), **inteligencia artificial** (ya es palabra común en 2026), **cliente** (todos saben qué es), **cobrar** (todos saben qué es).

### 1.2 Imagínate que Chris...

**Chris Howard** es un tipo de 38 años que vive en Brooklyn, Nueva York. Estudió diseño en USC, trabajó 8 años en agencias grandes (Frog Design, Ueno), y hace 5 años abrió su propio estudio pequeño que se llama **Dusk Studio**. Son 4 personas: Chris (creative director + founder), Maya (senior designer), Tom (front-end dev), y Aisha (PM part-time). Facturan aproximadamente **USD 40,000 al mes** atendiendo a 3-5 clientes fijos por mes. Sus clientes son startups SaaS Serie A-B en USA y Europa buscando rediseño de landing page, UI de producto, y rebrand.

Chris pasa su semana así:
- **Lunes:** reunión semanal con el equipo, revisa qué proyectos están activos.
- **Martes-Jueves:** hace diseño él mismo o supervisa a Maya.
- **Viernes:** se dedica a ventas: responde a leads, envía propuestas, hace demos con clientes potenciales.

El viernes es el día que odia.

### 1.3 El problema de Chris (hoy, sin nuestro producto)

Un viernes cualquiera, Chris recibe este email:

> **From:** Lisa Chen, Head of Product at Acme SaaS
> **Subject:** Redesigning our onboarding — can you help?
>
> Hey Chris, Marc from Stripe recommended you. We're a 40-person startup building payment infrastructure. Our onboarding has a 23% completion rate and we want to get it to 40%+. Need a full redesign: user research, flows, new UI, implementation handoff. Timeline 8 weeks. What's your availability + pricing?

Chris necesita responder con una propuesta comercial. Hoy hace esto:

1. **Abre Google Docs.** Busca la propuesta que le mandó al cliente anterior (Brex, hace 3 meses).
2. **Copia y pega.** Cambia nombre "Brex" por "Acme SaaS", cambia descripción del proyecto, cambia pricing.
3. **Busca 3 case studies relevantes** en su Notion (proyectos pasados parecidos a este). Los describe en 1 párrafo cada uno.
4. **Formatea en Google Docs.** El PDF final se ve "ok" pero no wow. La fuente es Arial. El logo de Dusk está en el header pero mal alineado.
5. **Envía email con PDF adjunto.**

**Tiempo total: 3-4 horas.** Lo hace cada semana 2-3 veces. **Lo odia.**

Lisa responde 4 días después: "Looks good! Quick questions: (1) can you also do analytics tracking design? (2) what's the discount for annual commitment? (3) timeline seems tight". Chris vuelve a editar el PDF, vuelve a enviar. 2 iteraciones más y firman.

**Total: 7 horas de Chris gastadas en ventas de este solo deal.**

Ahora empieza el proyecto, 8 semanas. A la semana 4, Lisa dice en Slack:

> Lisa: @Chris hey, we also need the mobile app redesigned. That's part of the scope, right?

Chris no recuerda si estaba en el scope. Aisha (la PM) no está segura. Chris revisa el PDF de la propuesta original. **Dice "redesign the onboarding + flows + UI".** Técnicamente no menciona mobile app. Pero también no lo excluye explícitamente.

Chris tiene 2 opciones:
- **Opción A:** decir "ese no estaba en el scope, es USD 5,000 extra". Lisa se va a molestar. Puede perder el cliente o la relación.
- **Opción B:** hacerlo gratis. 20 horas de trabajo × 4 personas × USD 50/h = **USD 4,000 regalados.**

Chris elige B como 80% de las veces. **Pierde USD 4,000 en este deal solo.**

Esto le pasa **3-5 veces al año**. Pérdida anual por scope creep no facturable: **USD 12,000 - 20,000 dólares.**

Además:
- Chris paga **Qwilr USD 79/user × 4 = USD 316/mes = USD 3,800/año** por una herramienta que solo hace PDFs decentes.
- Qwilr templates se ven "2019".
- Qwilr no tiene AI draft (lo prometen "soon" hace 2 años).
- Qwilr no detecta scope creep (no existe esa feature en ningún producto).

**Costo total anual del problema de Chris:**
- Horas de Chris: 2 hrs/semana × 52 sem × USD 75/h = USD 7,800/año (su tiempo personal).
- Qwilr subscription: USD 3,800/año.
- Scope creep perdido: USD 12,000/año.
- **Total: USD 23,600/año.**

### 1.4 Lo que pasa cuando Chris empieza a usar nuestro producto (llamémoslo "**Roll**" temporalmente)

**Día 1 - Chris se registra en Roll:**
- Va a roll.studio, hace clic en "Start free trial".
- Firma con Google (OAuth, 1 click).
- Roll le hace 5 preguntas: nombre estudio, website, 3 servicios principales, rate card, 3 case studies del portfolio.
- Sube su logo y colores de marca.
- En 10 minutos, Roll está configurado.

**Día 2 - Chris recibe un nuevo lead:**
- Email de Lisa Chen igual que antes.
- Chris copia el email completo.
- Va a Roll, hace clic "New proposal from email".
- Pega el email.
- Roll pregunta: "What's the estimated scope? (A) 4-week sprint USD 15-25K, (B) 8-week project USD 30-50K, (C) 12-week engagement USD 60-100K, (D) 16+ week retainer USD 120K+". Chris elige B.
- **Roll genera la propuesta en 90 segundos.** Incluye:
  - Header con logo Dusk + tipografía moderna.
  - Intro personalizada mencionando Stripe como referral + reconocimiento del problema (23% → 40% onboarding conversion).
  - 3 case studies selecionados automáticamente del portfolio de Chris (Roll identificó "fintech onboarding" como tema relevante, escogió Brex, Stripe Atlas, y Ramp projects).
  - Desglose de fases (discovery, research, design, handoff) con deliverables específicos.
  - Pricing con opción anual + 15% discount.
  - Testimonial de Marc de Stripe (Roll lo sugirió porque el lead lo mencionó).
  - E-signature inline (SignWell integrado).
- Chris revisa 10 minutos, ajusta 2 frases, envía.

**Tiempo total: 20 minutos.** (Vs 3-4 horas antes.)

**Día 5 - Lisa firma la propuesta.**
- Roll notifica a Chris por email + Slack.
- Roll pregunta: "Want to set up scope creep detection? Connect Slack workspace of project."
- Chris acepta. Roll pide permisos Slack del canal `#acme-redesign`.
- Roll lee el contrato firmado + genera el "scope document" interno (los bullets específicos que se firmaron).

**Semana 4 del proyecto - Lisa pide mobile app en Slack:**
- Slack message: "Lisa: @Chris hey, we also need the mobile app redesigned..."
- Roll detecta el mensaje. Compara contra scope document. Ve que **mobile app NO estaba**.
- Roll manda notification a Chris (no al canal de Lisa, solo a Chris privado):

> **Roll:** Scope alert in #acme-redesign. Lisa Chen just asked for mobile app redesign. This was NOT in the signed scope (8-week web project only). Estimated cost: USD 4,500 (based on your rate card). Want me to draft a change order?
>
> [Draft change order] [Ignore] [Mark as in-scope (my mistake)]

- Chris hace clic "Draft change order".
- Roll genera un PDF: "Change Order #1 — Addition of Mobile App Redesign", describe el scope adicional, pricing USD 4,500, timeline extension 3 weeks, con e-signature inline.
- Chris revisa, ajusta timeline a 2 weeks, envía a Lisa.
- Lisa firma 2 días después sin fricción porque **el change order fue profesional, no una pelea**.

**Chris recupera USD 4,500 que hubiera regalado.**

Repite esto 4-6 veces al año. **Recupera USD 18,000-27,000/año.**

### 1.5 La matemática del ROI para Chris

| Concepto | Antes (sin Roll) | Después (con Roll) | Diferencia |
|---|---|---|---|
| Horas Chris en ventas/semana | 2h | 0.5h | +1.5h |
| Qwilr subscription | USD 316/mes | USD 0 (cancela) | USD +316/mes |
| Roll subscription (Studio tier) | USD 0 | USD 99/mes | USD -99/mes |
| Scope creep recuperado/año | USD 0 | USD 18-27K | USD +18-27K |
| Horas liberadas/año | 0 | 78 horas (1.5h × 52) | +78h billable (USD 5,850 @ USD 75/h) |

**ROI anual neto para Chris: USD 2,604 (subscription savings) + USD 18,000-27,000 (scope creep) + USD 5,850 (tiempo liberado) = USD 26,454-35,454/año.**

**Chris paga USD 99/mes = USD 1,188/año.**

**ROI: 22-30x.**

### 1.6 Un día en la vida de Chris usando Roll (7 pasos)

1. **Lunes 9am:** Chris revisa el dashboard de Roll en su café matutino. Ve que la propuesta enviada a Acme tiene 3 aperturas, el cliente pasó 4 minutos en la sección "pricing", no firmó aún. Roll sugiere: "Send a follow-up today? I can draft one based on their time-on-page pattern."

2. **Martes 2pm:** nuevo lead entra por website form. Roll detecta el form submission, genera draft inicial automáticamente, y deja notificación para Chris: "New lead draft ready — Acme Corp requests 12-week engagement. Review?"

3. **Miércoles 10am:** Chris está diseñando en Figma. Roll envía Slack: "Your Acme proposal was opened 5th time, they're sharing it with the CFO (new visitor)." Chris sabe que se acerca la decisión.

4. **Jueves 3pm:** Lisa firma la propuesta. Roll notifica. Chris acepta proyecto, Roll sugiere: "Want to set up scope creep detection? Connect Slack channel." Chris conecta en 30 segundos.

5. **Mes 3, Viernes 5pm:** Chris está cerrando la semana. Roll envía email resumen: "This month: 4 proposals sent, 2 signed (USD 35K), 2 change orders issued (USD 6K recovered from scope creep). Utilization 73%. Top-performing template: 'SaaS Redesign V2'."

6. **Trimestre siguiente:** Chris recibe notificación "Your renewal pipeline: 3 clients are approaching 1-year contracts expiring. Auto-generate renewal proposals?"

7. **Anual:** Roll genera un annual report del studio: "This year: 48 proposals, 34 signed (71% win rate), USD 420K revenue, USD 73K recovered from scope creep (18% of revenue). Avg deal cycle 12 days. Top channels: referral (47%), Dribbble DM (22%), Twitter (18%)." Chris usa este reporte para pitch inversores o partners.

### 1.7 Pitch de 30 segundos en cocktail

> "Soy un diseñador y armé una herramienta para dueños de estudios como yo. Les escribe las propuestas en 90 segundos con IA, y después conecta al Slack del proyecto para avisar cuando el cliente está pidiendo algo extra que no cobraron. Básicamente recupera 15-20K dólares al año en scope creep. Cuesta 99 al mes para todo el equipo. Ya tengo 80 estudios usándolo después del launch. Es como Qwilr pero con IA que realmente funciona."

### 1.8 Por qué alguien pagaría Roll y no Qwilr/PandaDoc/HoneyBook

- Roll es **flat USD 99 workspace** vs Qwilr USD 79/user × 4 = USD 316/mes. Chris ahorra USD 217/mes el día 1.
- Roll tiene **AI draft funcional** (Claude Sonnet 4.5, no GPT-3.5 autocomplete).
- Roll tiene **templates curados por un diseñador real** (el founder, Danilo — que es el cliente), no templates stock de 2018.
- Roll tiene **scope creep detection**, que **NADIE** más tiene.
- Roll se ve bonito, moderno, como Linear no como Microsoft 2010.

### 1.9 Mockups visuales

Ver archivo separado `vuelta-02-mockups.html` con 5 pantallas SVG hand-rolled:
1. **Dashboard principal** (con proposals activas, stats, next actions).
2. **Proposal editor con AI draft** (Notion-like con preview live).
3. **Scope creep alert** (modal que aparece cuando Slack detecta upscale).
4. **Pricing page** (los 4 tiers con comparativa contra Qwilr/PandaDoc).
5. **Analytics** (open rate, time on page, conversion funnel).

---

## 2. Descripción del producto en detalle

**Nombre tentativo:** Roll (placeholder; el naming real se decide día 1 junto con dominio). Candidatos: **Roll**, **Pitch Studio**, **Paperplane**, **Dusk Proposals**, **Scoped**, **Firstdraft**.

**Proposición de valor técnica:** una plataforma web que convierte el workflow de ventas de una agency (capture lead → draft proposal → send → track → sign → execute → detect scope creep → change orders → renewal) en un único sistema AI-native, con preview live de propuestas tipo Notion, e-signature inline, y un agente de IA que monitorea Slack/Gmail/Notion del proyecto para detectar cuando el cliente está pidiendo algo fuera del scope firmado y emitir change orders automáticamente.

**Módulos del producto:**

### 2.1 Módulo 1 — Onboarding + Studio profile (v1, día 1-2)

El agency owner completa onboarding de 5-8 minutos:
- Nombre del studio.
- Sitio web.
- Servicios (3-7 principales).
- Rate card (flat o per-hour).
- 3-10 case studies (título + descripción + link + imagen).
- Branding (logo, colores, tipografía).
- Stripe account (para cobrar clientes si usan e-signature + pago).
- Slack/Gmail workspace IDs (para scope creep detection opcional).

Salida: perfil completo con data estructurada lista para generar propuestas.

### 2.2 Módulo 2 — Proposal editor AI-native (v1, día 3-5)

Editor Notion-like con:
- **AI Draft button:** pega el email del cliente + briefing, Roll genera propuesta completa en 90 segundos.
- **Preview live split-screen** (editor izquierda, preview derecha).
- **Components drag-and-drop:** hero, services, pricing table, case studies, team, FAQ, CTA, timeline Gantt.
- **Variables de plantilla** (cliente, servicios, pricing) auto-populadas.
- **Tailwind tokens** bajo el capó (no Bootstrap/Materialize).
- **Export:** PDF (para archivar), link público (para cliente), embed en email.

### 2.3 Módulo 3 — Templates gallery (v1, día 6)

10 templates iniciales curados por el cliente (designer founder):
- Design agency redesign.
- Dev agency SaaS engagement.
- Brand refresh.
- User research sprint.
- Content strategy retainer.
- E-commerce redesign.
- Mobile app design.
- Design system creation.
- UX audit one-shot.
- Retainer advisory.

Cada template es editable, puede guardarse como template custom del studio, y puede duplicarse.

### 2.4 Módulo 4 — E-signature + Pricing table + Proposal tracking (v1, día 7)

- **E-signature inline** via SignWell API (compliant ESIGN Act USA + eIDAS EU).
- **Pricing table** con annual discount auto-calculado, milestones de pago, métodos de pago.
- **Tracking:** cuando cliente abre, qué secciones mira, tiempo de lectura, dónde hace scroll, quién más lo ve (multiple viewers). Datos en dashboard del agency.
- **Version history:** si cliente pide cambios, preserva versiones con diff visual.

### 2.5 Módulo 5 — Scope creep detection (v1, día 8-9)

Slack connector via OAuth + Gmail connector (v2 mes 2):
- Detecta mensajes del cliente en Slack del proyecto.
- Claude Sonnet 4.5 clasifica si el mensaje pide algo fuera del scope firmado.
- Threshold configurable per project (strict / medium / lenient).
- Notifica privadamente al agency owner (no al canal del cliente).
- Sugiere redacción de change order pre-filled.
- Change order es nuevo PDF firmable con e-signature.

### 2.6 Módulo 6 — Analytics dashboard (v1, día 9-10)

- Proposals sent, signed, won/lost ratio, avg deal size.
- Top-performing templates (con conversion %).
- Time-to-sign promedio.
- Scope creep recovered (USD + count).
- Utilization per seat (horas billables).
- Pipeline forecasting básico.

### 2.7 Módulo 7 — Change orders (v1 integrado en módulo 5)

Generación automática de PDF firmable con nueva línea de scope + pricing + timeline extension. Integración con proposal original.

### 2.8 Módulo 8 — Billing (v1, día 10-11)

Stripe subscription con 4 tiers (Solo, Studio, Agency, Enterprise). Customer portal Stripe self-serve. Upgrade/downgrade in-app. Annual toggle con 20% discount.

### 2.9 Roadmap post-MVP (mes 2-6)

- **Mes 2:** Gmail connector scope creep + Notion connector + Linear integration.
- **Mes 3:** CRM lite (pipeline, contacts, follow-ups) competitive con Folk/Attio pero scoped a agency sales.
- **Mes 4:** Team collaboration (multiple drafters, approval workflows, comments on proposals).
- **Mes 5:** Expansion: Invoicing + recurring retainer management bundled.
- **Mes 6:** Advanced analytics (multi-year trends, win rate por servicio, channel attribution).

---

## 3. Buyer persona con nombre ficticio + journey día -30 a día 365

**Nombre:** Chris Howard (ver sección 1.2 para contexto).

### Journey completo:

**Día -30 (trigger externo):** Chris lee un tweet de @t3dotgg elogiando una herramienta de diseño nueva. Le pica la curiosidad pero sigue trabajando.

**Día -14 (awareness):** alguien en su Slack privado de "Designer Founders" menciona: "anyone tried this new tool 'Roll' for proposals? It's like Notion AI for pitch decks but for agencies." Chris lo anota en su Notion "things to check later".

**Día -7 (research):** en un Viernes de ventas frustrantes (4 horas perdidas en 2 proposals), Chris googlea "pandadoc alternative 2026 AI". Encuentra nuestro landing. Scrollea. Se identifica con el copy: "Stop copying old proposals. Let AI draft them in 90 seconds. Flat USD 99 for your whole team." Se suscribe al waitlist.

**Día -3 (trial):** Roll anuncia GA (Generally Available) vía email. Chris recibe email "Welcome to Roll — start your 14-day trial". Hace click. Completa onboarding en 8 minutos. Genera 3 proposals de prueba usando emails reales que tenía pendientes. Las 3 se ven mejor que las que hacía antes.

**Día 0 (first paid signup):** Chris decide upgrade. Studio tier USD 99/mes annual (USD 79/mes equivalente con 20% discount). Paga USD 948 con tarjeta corporativa. Cancela Qwilr el mismo día.

**Día 1-14 (adoption):** usa Roll para 8 propuestas nuevas. 6 se envían, 4 reciben respuesta positiva, 3 firman. Chris está impresionado.

**Día 15 (Slack integration):** activa Slack connector en su proyecto más grande (Acme Corp, USD 45K engagement). Roll lee el canal #acme-redesign.

**Día 30 (primer scope creep detected):** Lisa pide mobile app, Roll detecta, Chris genera change order USD 4,500 firmado en 2 días. **Chris publica un tweet:** "Just recovered $4.5K from scope creep thanks to @rollstudio. This is wild. Should've used this years ago. 🙌". Tweet recibe 200 likes + 15 RTs.

**Día 45 (referral):** Maya (senior designer de Chris) le recomienda Roll a un amigo en otro studio. Ese studio se registra y paga.

**Día 60 (Chris compra anual renewal):** Chris decide pagar 2 años upfront (USD 1,798) para lock-in pricing. Cash upfront para Roll = 4 meses de runway adicional.

**Día 90 (first annual review):** Chris genera su primer quarterly report con Roll. 11 proposals enviadas en Q1, 7 firmadas (64% win rate, mejor que su histórico 40%), USD 102K revenue, USD 9K scope creep recovered. Publica en Medium blog post "How I scaled my 4-person studio revenue 35% using AI".

**Día 180 (brand champion):** Chris es invitado a podcast de Brennan Dunn (Double Your Freelancing). 30 min hablando de cómo Roll cambió su negocio. Roll recibe 200+ signups ese día.

**Día 365 (renewal):** Chris renueva Studio tier anual sin negociación. Upgrade a Agency tier porque ahora son 8 personas (creció el equipo). USD 199/mes anual = USD 1,910 cobrados.

**LTV de Chris a año 3:** USD 6,000-8,000 + brand evangelism (10+ referrals por año con win rate alto) = valor total cliente USD 15-25K.

---

## 4. Pricing model completo con math (incluyendo savings-share si aplica)

### 4.1 Tiers y precios finales

| Tier | Precio mensual | Precio anual (20% off) | Seats | Proposals/mes | AI drafts/mes | Scope creep | Enterprise features |
|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| **Solo** | USD 39 | USD 374 | 1 | 5 | 10 (Claude Haiku) | No | No |
| **Studio** | USD 99 | USD 948 | Up to 10 | Unlimited | Unlimited (Sonnet) | Basic (Slack) | No |
| **Agency** | USD 199 | USD 1,910 | Up to 30 | Unlimited | Unlimited | Advanced (Slack+Gmail+Notion) | Analytics |
| **Enterprise** | USD 499+ | Custom | 30+ | Unlimited | Unlimited + custom models | Custom + API | SSO, custom prompts, dedicated CSM |

### 4.2 Matemática del caso Chris (Studio tier)

**Costo mensual Roll:** USD 79/mes anual equivalent = USD 948/año.
**Costo Qwilr cancelado:** USD 316/mes × 12 = USD 3,792/año.
**Ahorro subscription:** USD 2,844/año.
**Scope creep recuperado:** USD 18,000-27,000/año (asumiendo 4-6 incidents @ USD 4,500 avg).
**Horas Chris liberadas:** 1.5h/semana × 52 = 78h × USD 75/h billable value = USD 5,850/año.
**ROI neto anual:** USD 26,694 - USD 35,694.
**ROI multiplier:** 28-37x.

### 4.3 Savings-share (opt-in marketing alternative)

Propuesta opcional del cliente (`_user-pricing-note.md`) integrada:

**"Pay USD 99/mo flat OR 10% of revenue recovered via Roll change orders (minimum USD 99/mo, maximum USD 499/mo)."**

Matemática del savings-share para Chris:
- Si recuperó USD 18K en 12 meses vía Roll = USD 1,500/mes avg.
- 10% = USD 150/mes.
- Entre minimum USD 99 y maximum USD 499 → USD 150/mes.

**En práctica 85-95% de agencies elige flat pricing** (simpler billing, predictable). Pero el framing dual "pagas flat O % del savings documentado" es:
1. **Marketing point en landing** — "we're so confident we save you money, we offer variable pricing."
2. **Psicológico**: framing de "justice" genera trust.
3. **Competitive moat vs PandaDoc** (que NO puede ofrecer savings-share sin destruir su pricing per-seat).

**Implementación técnica:** tracking de change orders documentados (PDFs con e-signature), dashboard que muestra "revenue recovered this year", opción en Stripe billing para elegir flat vs savings-share al renewal.

### 4.4 Proyección ARR 24 meses

| Mes | Solo | Studio | Agency | Enterprise | Total customers | MRR | ARR run-rate |
|-----|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 10 | 5 | 0 | 0 | 15 | USD 885 | USD 10.6K |
| 2 | 25 | 20 | 2 | 0 | 47 | USD 3,373 | USD 40K |
| 3 | 50 | 45 | 5 | 0 | 100 | USD 7,375 | USD 88.5K |
| 6 | 120 | 150 | 25 | 1 | 296 | USD 24,970 | USD 300K |
| 9 | 220 | 280 | 55 | 3 | 558 | USD 48,100 | USD 577K |
| 12 (base) | 300 | 400 | 80 | 5 | 785 | USD 70,400 | USD 845K |
| 12 (upside) | 500 | 700 | 150 | 10 | 1,360 | USD 127K | USD 1.52M |
| 18 (agresivo) | 800 | 1,200 | 250 | 15 | 2,265 | USD 213K | USD 2.55M |
| 24 (agresivo) | 1,100 | 1,800 | 400 | 25 | 3,325 | USD 326K | USD 3.9M |

### 4.5 Unit economics

**CAC estimado:**
- Product Hunt + HN launch (mes 1-2): CAC USD 5-15 por signup orgánico.
- Design Twitter organic (mes 3+): CAC USD 20-50 por signup + 10-20% conversion a paid = USD 100-250 CAC.
- Partnerships con agency-influencers 30% revenue-share: CAC effective = 30% × LTV primer año = USD 360 × 30% = USD 108 CAC.
- Cold outreach LinkedIn: ~8h/cliente cerrado × USD 40/h = USD 320 CAC.

**LTV:**
- Churn anual estimado: 8-15% (B2B SaaS con switching cost moderate, modelo anual adelantado reduce churn).
- Studio tier ARPU USD 99/mes × 4-7 años promedio retention = USD 4,752-8,316.
- Agency tier ARPU USD 199/mes × 4-7 años = USD 9,552-16,716.
- Blended LTV: USD 5,800-11,200.

**LTV:CAC ratio:**
- Launch organic: >100:1 (sublime).
- Partnership: 54:1.
- Cold outreach: 18:1.
- Paid ads (post mes 6): 5-8:1 (aceptable).

**Margen bruto:**
- Infra costs (Supabase + Vercel + Claude API + SignWell + Stripe): USD 8-15/customer/mes.
- Margen bruto Studio USD 99: ~85%.
- Margen bruto Agency USD 199: ~88%.
- Blended: ~85%.

---

## 5. Competidores directos + pricing (tabla)

### 5.1 Competidores enterprise-ish (target moderate vs nuestro boutique)

| Producto | Pricing/user/mo | ARR estimado | UX quality (1-10) | AI draft | Scope creep | Fit para boutique 2-20 |
|---|:-:|:-:|:-:|:-:|:-:|:-:|
| **PandaDoc** | USD 35-65 | USD 50M+ raised, ~USD 80M ARR | 6 | Basic 2024 | No | Moderate (per-seat fricción) |
| **Qwilr** | USD 39-79 | Bootstrap, ~USD 10M ARR | 7 | No | No | Moderate (per-seat fricción) |
| **Proposify** | USD 35-65 | ~USD 8M ARR | 6 | No | No | Low (tradicional) |
| **Better Proposals** | USD 19-49 | ~USD 3M ARR | 7 | Basic | No | Better (cleaner UX) |
| **HoneyBook** | USD 19-79 | USD 500M raised, ~USD 100M ARR | 7 | No | No | Low (creative freelancers focus) |
| **Bonsai** | USD 15-79 | Bootstrap, ~USD 10M ARR | 6 | No | No | Moderate (bundled freelancer) |

### 5.2 Competidores adjacentes

| Producto | Lo que cubre | Gap vs Roll |
|---|---|---|
| **Mercury Pilot** | Banking + pitching | Banking focus, no proposals |
| **Pitch.com** | Pitch decks | Not comercial proposals |
| **Notion + Custom GPT** | DIY hack | No AI nativo, no e-sign, no scope detection |
| **DocuSign** | E-signature only | No drafting, no proposals |
| **Slack + Loom** | Ad-hoc | No formal proposals |

### 5.3 Resumen competitivo

**Ningún competidor tiene AI-first proposals + flat pricing workspace + scope creep detection simultáneamente.** PandaDoc AI existe pero reviews lo llaman "glorified autocomplete". HoneyBook AI no existe. Qwilr promete AI hace 2 años sin shippear.

**La ventaja estratégica:** flat USD 99 workspace es imposible de replicar por incumbentes sin destruir su pricing per-seat (PandaDoc USD 65/user, Qwilr USD 79/user). Un 3-person studio paga USD 195-237/mo en PandaDoc/Qwilr vs USD 99 en Roll. **Ahorro matemático obvio.**

### 5.4 Análisis de competidores indirectos potenciales

- **Canva for Business** podría lanzar proposals AI bundled (improbable pero posible, ventana 18-24m).
- **Figma Slides** podría expandir a comercial proposals (improbable, focus presentations).
- **Anthropic/OpenAI** podrían lanzar GPT-for-proposals vertical (improbable, no su modelo de negocio).

Ninguna amenaza en 12 meses. Ventana real 12-18 meses antes de que PandaDoc lance AI funcional comparable.

---

## 6. MVP 12 días — day by day

**Presupuesto:** ~95 horas totales, 8-10h × 9 días útiles + 4h × 3 días parciales + 2 días buffer. Asume Claude Code Opus ilimitado + stack Supabase + React + TS + Tailwind + shadcn/ui.

### Día 0 (pre-arranque, domingo antes de lunes)

1. **Registrar dominio**: `roll.studio`, `rollstudio.com`, o similar (~USD 15).
2. **Cuentas**: Supabase Pro USD 25/mes, Anthropic API (pay-per-use), Stripe, Resend, Vercel, SignWell API access (USD 25/mes starter).
3. **Identificar 3-5 warm leads agency founders** en red del cliente (Twitter, LinkedIn, ex-compañeros) para beta testers día 10-12.
4. **Pre-launch: publicar teaser en Twitter/LinkedIn** ("Building [product] for design+dev agencies. 12-day challenge. Follow along."). Empezar a construir audience.

### Día 1 (10h) — Infraestructura + auth + studio profile

- 2h: init repo Vite + React + TS + Tailwind + shadcn/ui, Supabase cloud setup, Vercel deploy con dominio.
- 3h: DB schema: `studios`, `users`, `proposals`, `templates`, `signatures`, `change_orders`, `projects`, `scope_documents`, `slack_integrations`, `analytics_events`.
- 3h: RLS multi-tenant con `studio_id` en todas las tablas.
- 2h: auth flow (Supabase Auth + Google OAuth).

### Día 2 (10h) — Studio profile onboarding + rate cards

- 5h: wizard onboarding (nombre studio, website, servicios, rate card, case studies, branding).
- 3h: upload de logo + color picker + font picker.
- 2h: Stripe account link (Stripe Connect) para cobrar clientes.

### Día 3 (10h) — Proposal editor (Tiptap)

- 6h: editor basado en Tiptap con blocks custom (hero, services table, pricing table, case studies, team, CTA).
- 4h: preview live split-screen con Tailwind rendering.

### Día 4 (10h) — AI draft from brief (Claude API)

- 4h: prompt engineering Claude Sonnet 4.5 (few-shot con ejemplos de proposals buenas).
- 3h: UI para paste email + select project type (4-week / 8-week / 12-week / 16+-week retainer).
- 3h: generation flow con streaming + progress indicator.

### Día 5 (8h) — Templates gallery

- 5h: 10 templates curados por el cliente (design-led) con variables + customization.
- 3h: template browser + "use this template" + "save as my template".

### Día 6 (10h) — E-signature + Pricing table + Send

- 4h: pricing table component con annual toggle, milestones, métodos de pago.
- 4h: integración SignWell API (embed iframe + webhook para signed event).
- 2h: send proposal flow (link público + email via Resend + tracking pixel).

### Día 7 (10h) — Proposal tracking + analytics básico

- 4h: tracking events (view, section dwell time, scroll depth, multiple viewers via cookie).
- 4h: analytics dashboard (proposals sent/signed/opened, avg time to sign, top templates).
- 2h: notifications email/Slack cuando abierto/firmado.

### Día 8 (10h) — Slack connector + scope creep detection

- 3h: Slack OAuth flow (submit review paralelo; usamos Development mode para MVP).
- 3h: message ingestion + Claude classifier "is this out of scope?" con scope_document embedding.
- 2h: notification a user owner (no al canal).
- 2h: change order draft generation (reutiliza proposal editor).

### Día 9 (10h) — Billing Stripe + landing

- 4h: Stripe Subscriptions 4 tiers + annual toggle + customer portal.
- 4h: landing page pública (hero + pricing + FAQ + social proof + CTA).
- 2h: copy pulido en inglés (ChatGPT/Claude assistance).

### Día 10 (8h) — QA + seed data + invitar 3 warm leads

- 3h: QA end-to-end flow (onboarding → draft → send → sign → scope detection → change order).
- 2h: seed 3 studios demo con proposals ejemplares.
- 2h: invitar 3 warm leads como beta testers con 50% discount 3 meses.
- 1h: fix bugs.

### Día 11 (8h) — Marketing assets + copy pulido

- 3h: demo video 60 segundos (Loom) mostrando proposal draft en 90s.
- 3h: 5 posts Twitter pre-escritos con screenshots.
- 2h: HN Show post draft ("I built [product] in 12 days with Claude Code").

### Día 12 (4h) — Launch + monitoring

- 1h: publish landing, activar signups.
- 1h: post HN Show + Twitter thread + LinkedIn.
- 1h: email a red del cliente (agency founders conocidos, Twitter DMs a 20-30 influencers).
- 1h: setup Sentry + Supabase logs + Stripe webhooks monitoring.

### Buffer días 13-14 (opcional)

- Día 13: Product Hunt launch prep (assets + ship page + hunters reach).
- Día 14: ejecutar PH launch + responder HN comments + iterar on top 3 feedback.

---

## 7. Integraciones necesarias

| Integración | Provider recomendado | Alternativa | Complejidad | Costo |
|---|---|---|:-:|---|
| **Backend + DB** | Supabase Pro | Neon + Clerk | Baja (cliente conoce) | USD 25/mo |
| **LLM** | Anthropic Claude Sonnet 4.5 | OpenAI GPT-5, Haiku para Solo tier | Baja | Variable (USD 0.10-1.00 per draft) |
| **E-signature** | SignWell API | HelloSign, DocuSign | Media (OAuth + webhooks) | USD 25/mo starter |
| **Email** | Resend | Postmark | Muy baja | USD 20/mo |
| **Billing** | Stripe Subscriptions + Connect | Paddle | Media (Connect setup) | 2.9% + Stripe Connect fee |
| **Slack** | Slack Web API + Events | N/A | Media-alta (OAuth verification 5-15 días) | Free tier |
| **Gmail (v2)** | Gmail API | N/A | Alta (Google OAuth verification 1-4 semanas) | Free tier |
| **Notion (v2)** | Notion API | N/A | Baja | Free tier |
| **PDF generation** | React-PDF o Puppeteer en Edge | DocRaptor API | Baja | USD 0.001-0.01 per doc |
| **Deployment** | Vercel Pro | Cloudflare Pages | Baja | USD 20/mo |
| **Observability** | Sentry + Supabase logs | Axiom | Baja | Free tier |

**Costo infra mensual estimado primeros 50 clientes:** USD 150-250/mes (Supabase + Vercel + SignWell + Resend + Anthropic API). Margen aceptable.

---

## 8. Riesgos técnicos, regulatorios y de negocio

### 8.1 Técnicos

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|:-:|:-:|---|
| Claude API costos variables descontrolados | Media | Alto | Caps per tier (50 drafts/mes Studio), Haiku para first draft + Sonnet para refinement, prompt optimization |
| Slack OAuth verification 5-15 días | Alta | Medio | Empezar submission día 1, usar Development mode para MVP, public Slack scope verification crítica |
| PDF generation consistency entre viewers | Media | Medio | React-PDF o Puppeteer server-side con Fly.io minInstances=1, testing con 5 major browsers |
| Scope creep classifier false positives | Alta | Alto (UX frustration) | Threshold configurable (strict/medium/lenient), feedback loop, training con real agency data (eventualmente) |
| SignWell API downtime o pricing hike | Baja | Alto | Fallback HelloSign adapter, contrato anual con SignWell |

### 8.2 Regulatorios

| Riesgo | Probabilidad | Mitigación |
|---|:-:|---|
| E-signature compliance ESIGN Act (USA) + eIDAS (EU) | Baja | SignWell/HelloSign ya compliant, usamos su infraestructura |
| GDPR para clientes EU (data processor obligations) | Media | DPA template firmado con cada EU customer, data residency option EU en tier Enterprise |
| CCPA California | Media | Privacy policy compliant, data deletion endpoint por customer request |
| Slack ToS compliance (no data exfiltration) | Baja | Scope creep detection lee only permissioned channels, data retention 90 days, clear ToS |

### 8.3 De negocio

| Riesgo | Probabilidad | Impacto | Mitigación |
|---|:-:|:-:|---|
| PandaDoc/HoneyBook lanza AI funcional en 6-12m | Alta | Muy alto | Capturar 300-500 agencies + reviews 5-star + brand "designer-built" antes, construir moat de templates gallery + agency-influencer partnerships |
| Cliente no tiene audience dev/design global | Alta (si no tiene) | Muy alto | Pregunta abierta crítica (ver maestro §8 + §10.5); si "no", pivote a Combinación D LATAM |
| Audience building desde cero toma 3-6 meses | Alta | Alto | Launch en dark mes 1, build-in-public 3 meses en Twitter/PH antes del real launch, agency-influencer partnerships |
| Scope creep feature = "creepy" surveillance percepción | Media | Medio | Mensaje explícito "private notifications only, never shared with client", transparency page |
| Churn alto si producto no se pega diariamente | Media | Alto | Onboarding weekly email drip, in-app reminders, team admin feature para lock-in |
| Competidor con funding Seed USD 2-5M entra (YC W26/P26) | Media | Medio | Brand designer + UX superior + partnerships + speed of execution |
| Pricing flat es "too cheap to be good" perception | Media | Medio | Social proof (case studies), ROI calculator en landing, annual upfront push |

---

## 9. Plan de validación 30 días

### Hipótesis a validar

- **H1:** Agency founder USA/EU reconoce dolor en PandaDoc/Qwilr y considera switchear por flat pricing + AI. Métrica: de 100 agency founders contactados (cold + warm), ≥15 responden positivamente (15% response rate).
- **H2:** Trial-to-paid conversion rate ≥15% (benchmark SaaS B2B 10-20%). Métrica: de 30 trials, ≥5 convierten a paid mes 1.
- **H3:** AI draft quality es "good enough to ship" (no requiere >30% de edition). Métrica: survey post-draft "did you have to edit significantly? <30% of text changed: YES". Target 70%+ YES.
- **H4:** Scope creep detection triggers use-case real (1+ change order generado por customer/mes). Métrica: de 20 customers con Slack conectado, 12+ tienen 1+ change order en mes 1.
- **H5:** 1+ agency-influencer (Brennan Dunn, Chris Do, Jonathan Stark) acepta hacer review/partnership en mes 1.

### Señales positivas (green light)

- 15+ paid customers mes 1.
- 30+ trials activos.
- 2+ agency-influencer interesados.
- HN Show launch ranked top 10-20.
- Product Hunt launch ranked top 5.
- Positive tweet mentions (organic) 20+.

### Señales amarillas (reconsiderar pricing/target)

- 5-10 paid customers + 15-25 trials + feedback "tool is good but I don't ship proposals enough to justify USD 99/mo".
- AI draft quality feedback "decent but I spend 30-50% editing".
- Slack OAuth blocked por verificación.

### Señales rojas (pivote o descarte)

- 0-2 paid customers después de 30 días + 10+ trials sin conversión + feedback consistente "no pain point".
- Chris Do / Brennan Dunn no responden (sin network traction).
- PandaDoc lanza AI funcional en las 4 semanas post-launch.

### Métricas operativas semanales

| Métrica | Target semanal mes 1 |
|---|:-:|
| Landing page visits | 500-1,500 (Twitter + HN + PH residual) |
| Trial signups | 15-30 |
| Trial-to-paid conversion | 15-25% |
| Paid customers new | 2-5 |
| Tweets con menciones @product | 10-20 |
| Agency-influencer outreach sent | 5-10 |

---

## 10. Plan B si no valida

### Plan B1 (costo bajo, misma codebase)

**Pivote target a "creative freelancers solo"** en lugar de boutique agencies. Ajustar pricing: Solo USD 29/mes (simpler, más barato), eliminar Studio/Agency tiers temporalmente. Target: fotógrafos, copywriters, designers freelance USA. Mercado: HoneyBook compite pero mejor UX.

### Plan B2 (costo medio, reutiliza 70% stack)

**Pivote a #2 V2 (PDF Generation API)** usando el mismo stack Supabase + React + Tailwind. 60-70% del código reutilizable (auth, multi-tenant, billing Stripe, dashboard). Cambio técnico: Chromium render engine + template system diferente. Time-to-pivot: 10-14 días.

### Plan B3 (costo alto pero seguro)

**Aceptar 3-6 meses de UX consulting USD 5-10K/mes** remoto USA (Toptal, Working Not Working, Dribbble Pro) para extender runway + mantener Roll como side-project con Claude Code normal (Max USD 200/mes). 10-15h/semana.

### Plan B4 (drastic pivot)

Si runway lo permite y el feedback es "audience dev/design global no existe", **pivote total a Combinación D (Shopify+Radar al contador flat-fee EC)** aprovechando warm list Enregla core + conocimiento local EC. Descartar stack code 100%, reescribir en 2 semanas.

### Regla de decisión

- **Día 30:** si <5 paid customers, revisar pricing/target (→ Plan B1).
- **Día 60:** si <10 paid customers, pivote tecnológico (→ Plan B2).
- **Día 90:** si <15 paid customers + runway <3 meses, empleo remoto (→ Plan B3) o pivote total (→ Plan B4).

---

## 11. Upside 5%/20%/50% TAM

### 11.1 Cálculo del TAM

**Definición del TAM direccionable:**
- Design agencies 2-20 personas USA+EU: ~50K-150K (NAICS 541430 USA ~30K + Eurostat CreativeServices EU ~60K + filtros por tamaño).
- Dev agencies / consultancies 2-50 personas: ~60K-100K USA + 40K-80K EU = 100K-180K.
- Marketing agencies 2-30 personas: ~80K-150K USA + 50K-100K EU = 130K-250K.
- Freelancer senior solo >USD 100K/year: ~500K USA + 300K-600K EU = 800K-1.1M.
- **TAM agregado: 1.08-1.68M direccionable USA+EU.**

Descuentos realistas:
- 40% usa HoneyBook/PandaDoc legacy y no cambia sin pain inmediato.
- 20% usa Notion/Google Docs DIY y no paga SaaS proposal.
- 15% es solo-operator que no necesita workspace.
- 5% es en mercados ultra-nicho que nunca adoptan.

**Direccionable pagante realista: ~20% = 216K-336K.**

**Suponiendo ticket blended USD 120/mo (mix Solo USD 39, Studio USD 99, Agency USD 199, Enterprise USD 499+):**
- TAM ARR potential: 216K-336K × USD 1,440/año = USD 310M-485M.

### 11.2 Escenarios de penetración

**Escenario 5% penetración en 24 meses:**
- 10,800-16,800 customers × USD 1,440/año = USD 15.5M-24.2M ARR.
- Margen bruto 85% = USD 13.2M-20.6M.
- OPEX ~USD 8-12M (equipo 15-25 + marketing + infra).
- Margen neto USD 3-10M/año.
- Requiere: Series A USD 5-10M, equipo 15-25 personas, 2-3 países operation.

**Escenario 20% penetración en 36 meses:**
- 43K-67K customers × USD 1,500/año avg (mix shift a Agency tier) = **USD 64-100M ARR**.
- Requiere: Series B USD 30-60M, equipo 80-150, 10+ países.
- Margen neto USD 15-30M/año.
- **Unicornio candidato** (valuación 10x ARR = USD 640M-1B).

**Escenario 50% penetración en 48 meses (optimista extremo):**
- 108K-168K customers × USD 1,650/año (Enterprise share 10%+) = **USD 178M-277M ARR**.
- Equipo 300-500.
- Pre-IPO o IPO candidate.

### 11.3 Escenarios de exit

- **Exit base (año 3-4):** adquirido por PandaDoc o HoneyBook para absorber el segmento boutique AI-native + flat pricing. Valuación 5-8x ARR = USD 20-80M si ARR es USD 5-15M.
- **Exit upside (año 4-6):** adquirido por Adobe, Canva, Notion, HubSpot para absorber la capa "AI-native proposals for creative agencies". Valuación 8-12x ARR = USD 100-500M si ARR es USD 30-60M.
- **Exit alternativo:** IPO dual-listing en año 6-8 si alcanza USD 100M+ ARR y mantiene growth 50%+.
- **Staying private** como Bootstrap o Seed-funded: USD 5-30M ARR sustenta lifestyle business o exits a family office LATAM/European.

### 11.4 Historical benchmarks

- **PandaDoc:** USD 80M+ ARR, 7 años para llegar ahí, Series D USD 50M+.
- **HoneyBook:** USD 100M+ ARR en 10 años, Series E USD 500M+ raised.
- **Qwilr:** USD 10M ARR bootstrap en 10 años.
- **Better Proposals:** USD 3M ARR bootstrap en 8 años.

**Roll vs benchmarks:** objetivo realista año 2 = USD 1-3M ARR (beats Better Proposals pace, on track con Qwilr). Año 3 = USD 5-15M ARR (on track con PandaDoc early). Año 5 = USD 30-80M ARR (PandaDoc Series A-B pace con AI advantage).

---

## 12. Cierre y próximas 48-72 horas

**Acción inmediata antes de empezar el MVP:**

1. **Responder la pregunta audience** (maestro §8, §10.5): ¿tienes audience construida en Twitter/LinkedIn USA-EU/PH/GitHub con engagement real? Sí / Algo / No.
2. **Responder la pregunta runway** (Iter 18): ¿cuántas semanas de runway real? A (<6sem) / B (6-12sem) / C (12-24sem) / D (24+sem) / E (side-project).
3. **Si Audience Sí + Runway Medio/Largo:** proceder con Proposal AI como #1. Ir a día 0 de este deep dive.
4. **Si Audience Algo/No o Runway Corto:** rotar a alternativo según árbol §5 del maestro (Combinación D Shopify+Radar contador flat-fee EC, o Compliance 360, o LOPDP triple-wedge, o consultoría productizada).
5. **Independiente del escenario:**
   - Registrar dominio (`roll.studio`, `rollstudio.com`, o naming final).
   - Crear cuentas Supabase + Anthropic API + Stripe + SignWell + Vercel + Resend.
   - Publicar teaser Twitter/LinkedIn anunciando launch en 14 días.
   - Identificar 3-5 warm leads agency founders para beta testers día 10-12.
   - Notificar a 20-50 agency-influencers (Twitter DM o email personalizado) sobre el launch próximo.

**Si Vuelta 3 confirma este candidato como #1 final, el día 1 del MVP es 3-7 días después de esta entrega.** El cliente tiene esa ventana para: revisar este documento + HTML companion + mockups, responder las 2 preguntas abiertas, ejecutar las 5 acciones de arriba, y programar los 12 días de Claude Code.

---

**Fin del deep dive.**

Este documento es input de Vuelta 3 junto con el maestro, el HTML companion, y los mockups. La Vuelta 3 debe empezar por responder las 2 preguntas abiertas (audience + runway) y re-cuestionar si este candidato sigue siendo #1 o si el árbol §5 del maestro recomienda rotar a alternativo LATAM.
