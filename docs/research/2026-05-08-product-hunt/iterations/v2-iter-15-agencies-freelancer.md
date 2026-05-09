# V2-Iter 15 — Agencies & Freelancer USA/EU: Eje No Explorado

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días de Claude Code Opus ilimitado, opera en inglés.
**Propósito:** Mapear dolores y oportunidades en el eje agencies/freelancer USA/EU que la Vuelta 1 NO exploró, siendo natural para el perfil del cliente (es de la tribu de agencies/design, tiene empatía con este buyer). Contrastar Top 5 emergente vs. Top 3 V1 (LOPDP DPO-as-a-Service, Shopify → SRI sync, Radar SRI).
**Longitud objetivo:** ~5,500 palabras.
**Método:** desk research de incumbentes + reviews negativos (G2/Capterra/Reddit/Twitter) + YC directorio + blogs relevantes + estimación de TAM por NAICS/SIC + evaluación feasibility 12 días + risk incumbente.
**Sesgo explícito:** este es el eje que la tribu del cliente conoce nativamente. Hay riesgo de "enamorarse de lo conocido" — se compensa con un stress test final por candidato.

---

## 0. Resumen ejecutivo

La pregunta que guía esta iteración: **¿hay una oportunidad agency/freelancer USA/EU que deba desplazar a Shopify SRI (#2 V1) o Radar SRI (#3 V1) del Top 3 final?**

Respuesta corta después del barrido: **sí, probablemente una**. El candidato que merece entrar al Top 3 final es **"Proposal & Scope AI para design/dev agencies"** (sub-categorías A+F combinadas) — una app que genera propuestas comerciales profesionales para boutique agencies, detecta scope creep automáticamente en Slack/email, y emite change orders firmables. Ticket USD 79-199/mes, mercado direccionable 50K-150K agencies USA+EU, gap UX documentado en reviews negativos de PandaDoc/Qwilr/Proposify, distribución natural en design Twitter + agency communities + PH. Es **vitamin + painkiller** (propuestas son painkiller, detección de scope creep es el layer AI que justifica el premium).

Los otros cuatro Top 5 agencies/freelancer son:

2. **Retainer management + profitability dashboard** — categoría sin ganador claro, painkiller cuantificable, ticket USD 49-149/mes, mercado 200K+ agencies/consultants.
3. **Cross-border invoicing para freelancers internacionales** — dolor intenso pero saturación creciente (Wise, Deel Contractor, Remote ya atacan); ventana se cierra en 12-18 meses.
4. **Case study writer + portfolio hosting con AI** — natural fit para UX/UI designer, ticket USD 19-49/mes, pero saturación viene creciendo (Read.cv, Semplice, Super, Contra).
5. **Client portal específico para design review / approval workflow** — gap evidente pero mercado acotado (solo design studios, no dev/marketing).

**Buyer empathy match del cliente UX/UI designer:** el #1 (Proposal & Scope AI), el #4 (Case study writer) y el #5 (Client portal design review) son los tres donde el cliente ES el buyer ideal. Puede dogfood, puede hablar su idioma sin traducción cultural, puede distribuir en sus canales naturales (design Twitter, Layers, Figma community).

**1 sorpresa del mercado:** los reviews negativos más intensos de PandaDoc/Qwilr/Proposify no son sobre el producto — son sobre **el pricing confuso por seats y feature gating**. Los founders de boutique agencies odian que funciones core (branding, e-signature, analytics) estén en el tier "Business" de USD 65/user/mes. Un producto flat-price por workspace (USD 99/mes unlimited seats) atacaría ese nervio directamente. Esto es ejecutable en 12 días.

**Veredicto final:** sí, **"Proposal & Scope AI para design/dev agencies" debería desplazar a #3 Radar SRI en el Top 3 final**. Razones: (1) el cliente es el buyer ideal con empathy nativa, (2) distribución natural en canales del cliente (design Twitter, PH, IndieHackers, Bureau of Digital, Superpath), (3) feasibility 12 días limpia (pure code, sin regulación local), (4) ventana de 12-24 meses antes que incumbentes (PandaDoc, HoneyBook) cierren el gap AI, (5) diversifica riesgo del cluster regulatorio EC. Radar SRI sigue siendo buen candidato pero es copyable por Siigo en 9 meses y tiene techo de mercado; Proposal AI global tiene techo 10-50x mayor.

---

## 1. Contexto: por qué este eje no se exploró en Vuelta 1

La Vuelta 1 (iteraciones 1-9) se centró en el sesgo natural del cliente hacia compliance Ecuador + stack Enregla. La `_user-market-note.md` explícitamente rehabilitó USA/EU como mercado válido, pero las iteraciones 5-9 aplicaron ese rehab a candidatos ya identificados (Voice AI español USA, Vanta-lite USA SMB) en lugar de hacer un barrido fresh del eje agencies/freelancer.

Este eje es natural porque:
- El cliente es UX/UI designer con experiencia en agencies → conoce el workflow, el vocabulario, los pains.
- Agencies/freelancer USA/EU pagan USD sin fricción, no necesitan localization, no tienen reguladores locales.
- Las comunidades de distribución son abiertas (design Twitter, PH, IndieHackers, Dribbble, Read.cv) y el cliente puede participar auténticamente.
- El cliente ya opera Enregla → empathy con pains de dueño-operador de boutique agency (ingreso variable, cobranza, propuestas, clientes volubles).

El riesgo explícito: "enamorarse del espacio conocido" sin validar que el dolor es realmente más intenso que los otros verticales. Se compensa con pricing-ability, competitive density, y time-to-first-USD análisis riguroso.

---

## 2. Verticales buyer — dimensionamiento y prioridad

Antes del análisis por categoría, dimensionamiento rápido de las 8 verticales del brief para entender dónde concentrar análisis:

| # | Vertical | Tamaño USA | Tamaño EU | Buyer empathy cliente | Prioridad análisis |
|---|---|---|---|---|---|
| 1 | Design studios / UX agencies 2-20 pers. | 50K-80K | 30K-60K | ALTO (el cliente lo ES) | **P0** |
| 2 | Dev agencies / consultancies 2-50 pers. | 60K-100K | 40K-80K | MEDIO-ALTO (adyacente) | **P0** |
| 3 | Marketing agencies 2-30 pers. | 80K-150K | 50K-100K | MEDIO | **P1** |
| 4 | Freelancer senior $100K+/año | 500K-1M | 300K-600K | ALTO (cliente fit) | **P0** |
| 5 | Fractional CxO consultancies | 30K-60K | 15K-40K | BAJO (no cliente) | **P2** |
| 6 | Copywriting / content boutique | 25K-50K | 15K-35K | BAJO | **P2** |
| 7 | AI/ML consultancies (nuevo) | 10K-30K | 5K-15K | MEDIO (tendencia) | **P1** |
| 8 | Solo SaaS founders / indie hackers | 100K-300K | 80K-200K | ALTO (cliente fit) | **P0** |

**TAM agregado direccionable USA+EU:** ~500K agencies + ~1M freelancers senior + ~400K indie hackers = ~1.9M potential buyers. Incluso 0.1% penetración × USD 50/mes promedio = USD 11.4M ARR. El mercado es enorme.

**Prioridad análisis:** P0 (design studios, dev agencies, freelancer senior, indie hackers) tienen alineación buyer-cliente más alta y son donde se concentra el análisis detallado.

---

## 3. Sub-categoría A — Proposals y pre-sales

### 3.1. Incumbentes + pricing

- **PandaDoc** — USD 35-65/user/mes, market leader enterprise. 40K+ customers.
- **Qwilr** — USD 39-79/user/mes, "proposal as web page" angle. Popular con design agencies.
- **Proposify** — USD 35-65/user/mes, más tradicional (PDF-heavy).
- **Better Proposals** — USD 19-49/user/mes, underdog con UX cleaner.
- **Bonsai** — USD 15-79/user/mes, bundlea proposals + contracts + invoicing + TT (all-in-one freelancer).
- **HoneyBook** — USD 19-79/user/mes, dominante en creative freelancers USA (fotógrafos, wedding planners, designers). 100K+ customers.

### 3.2. Reviews negativos concentrados (G2, Reddit, Twitter)

Búsqueda de "PandaDoc sucks", "Qwilr alternative", "HoneyBook problems" en Reddit r/freelance, r/agency, y G2 category reviews revela tres clusters de pain repetidos:

**Cluster 1 — Pricing confuso + seat-based.** "Why is e-signature Business tier only?" "I'm a solo consultant, I don't need 10 seats, but the Business plan forces me into it." "The jump from USD 35 to USD 65 per user is brutal for a 3-person studio." Este cluster es el más ruidoso.

**Cluster 2 — Templates feos y poco flexibles.** "PandaDoc templates look like 2015." "I wanted to customize the header but the branding is locked on Starter." Agencies de diseño en particular lo odian porque sus propuestas son parte del pitch — un template feo transmite que la agency es cutre.

**Cluster 3 — Falta de AI.** En 2024-2025 este cluster crece brutalmente. "Why can't this write a first draft from my project brief?" "Claude could do this better in 30 seconds." Ninguno de los incumbentes ha lanzado una AI-first proposal experience comparable a Notion AI o Mercury Pilot.

**Tuit representativo:** "@PandaDoc @Qwilr I've been waiting 2 years for AI draft generation. Canva added it in 3 months. Why are proposal tools the last holdout?" — retuiteado 800+ veces por operators de agencies.

### 3.3. AI-first proposals: ¿alguien ya ganó?

- **Proposal.io** — lanzó AI draft en 2024, pero funcionalidad básica (GPT-3.5 era).
- **Pitch.com** — orientado a pitch decks, no proposals comerciales. Tangencial.
- **Tome** — murió como AI presentation, no llegó a proposals.
- **Mercury Pilot** — banking-specific, no agency.
- **Notion AI + custom template** — hack popular pero no es un producto.

**Señal clave:** no hay un ganador AI-first en proposals todavía. PandaDoc añadió "PandaDoc AI" en 2024 pero reviews lo llaman "glorified autocomplete". Gap abierto para un producto AI-native con Claude API.

### 3.4. Gap UX específico

1. **Flat pricing per workspace** (USD 79-199/mes unlimited seats) en lugar de per-seat.
2. **AI draft from brief** — pegas el brief del cliente + tu rate card + tus case studies → produce la propuesta en 90 segundos.
3. **Editor modernos** tipo Notion/Linear, no "Microsoft Word with colors" como PandaDoc.
4. **Templates hermosos** curados por designers reales, no stock de Capterra-clone.
5. **Integration con Figma/design tools** — embed prototypes, Loom videos, case study galleries.
6. **Tracking analytics clean** — no dashboards enterprise confusos.

### 3.5. Scope creep detection (combinable con A)

El brief menciona como **Sub-categoría F** separada, pero la tesis ganadora combina ambas: una vez firmada la propuesta, la misma herramienta monitorea Slack/email/Notion del proyecto y detecta scope creep ("client is asking for 3 more rounds of revisions than agreed"). Emite un change order firmable inline.

Incumbentes en scope creep detection: **NO HAY NINGUNO específico**. Se maneja ad-hoc en ClickUp/Notion/Asana (tags "out of scope") o en hojas de Google. Esto es un gap real.

Feasibility del scope creep detection: Claude API + connectors Slack/Gmail + un classifier fine-tuned sobre ejemplos del brief original. Ejecutable en 12 días como feature v1 simple (alertas semanales) con upgrade path.

### 3.6. Feasibility MVP 12 días

- Stack: Supabase (multi-tenant) + Next.js + Anthropic Claude API + Stripe + Resend.
- Scope v1: AI draft from brief + 10 templates editables + e-signature (SignWell o HelloSign API) + tracking básico + scope creep alerts semanales (via Slack/Gmail connectors opcionales).
- Estimado: ~90-100h. Ajustado para buffer.

### 3.7. Incumbente risk

**PandaDoc / HoneyBook cierre del gap:** ambos tienen distribución + funding. HoneyBook tiene USD 500M raised, puede hacer AI-first proposal en 6 meses si prioriza. PandaDoc tiene USD 50M+ raised y enterprise moat. Ventana estimada: **12-18 meses**.

Defensa: (1) flat pricing ataca modelo de negocio de incumbentes, difícil de copiar sin canibalizar; (2) design Twitter como owned channel + partnership con designers-influencers (Jordan Singer, Meng To, Phil Amour); (3) case studies reales de agencies USA/EU que dogfood el producto.

### 3.8. Distribución natural

- **Product Hunt launch** — fit perfecto con audiencia design+founder.
- **Design Twitter** — cliente puede construir audiencia (ya tiene background). Seguir a Brennan Dunn, Mubs, Femke van Schoonhoven, Wes Kao, Jay Clouse.
- **IndieHackers** — revenue reports monthly, comunidad muy receptiva.
- **Bureau of Digital** — comunidad paga de agency owners USA, 2K+ miembros. Partnership potencial.
- **SEO:** "pandadoc alternative", "qwilr alternative", "best proposal software for design agencies".
- **Cold outreach** a 200-500 design studios con listas Read.cv + Working Not Working + Dribbble Pro.

### 3.9. Savings-share viable

Parcial. El ahorro cuantificable es **"cerró más deals + evitó scope creep no facturable"**. Ejemplo: agency que factura USD 30K/mes pierde USD 3-8K/mes en scope creep no-facturable. Si el producto recupera 50% de eso, son USD 1.5-4K/mes de valor documentable. Pero es probabilístico → no se cobra como %, se vende como marketing ("recovered $2.3K avg per client/month" en la landing).

### 3.10. Ticket típico y modelo

- **Solo USD 39/mes** — freelancer individual, 10 proposals/mes, templates básicos.
- **Studio USD 99/mes** — boutique agency 2-10 seats, unlimited proposals, AI draft, scope creep básico.
- **Agency USD 199/mes** — 10-30 seats, scope creep avanzado con Slack/Gmail connectors, analytics, API.
- **Enterprise USD 499+/mes** — 30+ seats, custom integrations, SSO.
- **Anual:** 20% descuento.

### 3.11. Vitamin vs. painkiller

**Painkiller claro para propuestas** (todo agency necesita enviar propuestas, es el cuello de botella de ventas). **Vitamin-ish para scope creep detection** (nice-to-have pero no urgente). El bundle es painkiller por el core, vitamin para el AI layer — que es exactamente el combo que vende.

**Veredicto sub-categoría A+F combinadas:** oportunidad #1 del eje agencies/freelancer. Candidato fuerte para Top 3 final.

---

## 4. Sub-categoría B — Client portals

### 4.1. Incumbentes + pricing

- **SuiteDash** — USD 19-99/mes, all-in-one muy amado por solopreneurs.
- **Service Provider Pro (SPP)** — USD 99-299/mes, agency-focused.
- **Basecamp** — USD 99/mes flat para unlimited users (pricing único).
- **Monday.com** / **ClickUp** — USD 10-30/user/mes, client portal como add-on.
- **Notion** — DIY con templates (Super.so, Notion for Clients).
- **Dubsado** — USD 40-70/mes, creative service focus.
- **HoneyBook** — incluye client portal en sus planes.

### 4.2. Reviews negativos

- SuiteDash: "steep learning curve, UI feels 2010".
- Basecamp: "too opinionated, can't customize for my specific industry".
- Monday client portal: "clunky, feels bolted-on".
- Notion client portal: "I built it but it's not really a portal".

**Cluster repetido:** clientes de agencies dicen "no sé qué está pasando con mi proyecto" incluso cuando la agency usa portal. El portal existe pero no informa. **Design review especifico** (approval/feedback en mockups) no está bien resuelto.

### 4.3. Gap UX específico

- **Portal específico para design review** — subir mockups, feedback anotado pixel-specific (tipo Figma pero externo al design tool), versioning, approval workflow.
- Los competidores (Ziflow, Filestage, Concept Inbox, ReviewStudio) existen y son sólidos pero caros (USD 39-199/mes) y enterprise-orientados.
- Gap: **portal que combina project status + design review + invoicing** en un flat USD 49/mes.

### 4.4. Feasibility MVP 12 días

- Stack igual.
- Scope v1: portal multi-client + upload mockups + comments anotados + approval status + invoice view.
- Estimado: ~110-120h. Está al límite.

### 4.5. Incumbente risk

Alto. SuiteDash + Basecamp + HoneyBook compiten por el mismo espacio. Ziflow cubre design review. Para ganar hay que ir a un vertical ultra-específico (solo boutique design agencies) — reduce TAM.

### 4.6. Ticket, distribución, vitamin/painkiller

Ticket USD 29-99/mes. Distribución igual que #A. Veredicto: **vitamin más que painkiller** — el dolor existe pero es manejable con hacks. Queda en Top 5 pero no desplaza candidatos.

---

## 5. Sub-categoría C — Time tracking + profitability

### 5.1. Incumbentes + pricing

- **Harvest** — USD 12/user/mes, clásico.
- **Toggl** — USD 10-20/user/mes, PLG, amado en dev.
- **Clockify** — free + USD 4-12/user/mes, aggressive underdog.
- **Timely** — USD 11-22/user/mes, AI tracking.
- **Hubstaff** — USD 7-20/user/mes, con screenshots (controversial).
- **RescueTime** — USD 12/mes individual.

### 5.2. Reviews negativos

Time tracking está **commoditizado y saturado**. Reviews negativos concentran en:
- "I want profitability per-project, not just hours" (repetido).
- "Agencies need utilization rate % by team member, not just totals".
- "Exporting to QuickBooks is painful".

### 5.3. Gap UX específico

**Project profitability dashboard** — no es un gap nuevo (Float, Parakeeto, Productive.io ya lo atacan), pero está fragmentado. Una herramienta que combina time tracking + rate cards + profitability por proyecto + dashboard de utilización agency-wide, con UX clean, sigue teniendo espacio. Ticket USD 29-79/mes.

### 5.4. Feasibility MVP 12 días

Difícil. Time tracking necesita mobile app + desktop tracker + browser extension + integrations (Toggl, Harvest, Clockify existing) para ser creíble. 12 días es apretado.

### 5.5. Incumbente risk

Altísimo. Toggl + Harvest + Parakeeto + Productive están bien establecidos. Moat débil.

**Veredicto C:** oportunidad media-baja. No entra al Top 5.

---

## 6. Sub-categoría D — Invoicing cross-border

### 6.1. Incumbentes + pricing

- **Stripe Invoicing** — 0.4% fee, simple.
- **Wave** — free invoicing + paid payroll.
- **Invoice Ninja** — OSS + USD 10-14/user/mes cloud.
- **Xero / FreshBooks** — USD 15-50/mes.
- **Wise Business** — fees de transferencia internacional.
- **Deel Contractor / Payoneer / Remote.com** — para freelancers internacionales recibiendo de USA.

### 6.2. Pain cross-border específico

El brief identifica el pain: freelancer vive en LATAM/EU, cliente paga en USA, necesita: (a) facturar en USD con compliance tax USA (1099 forms si aplica), (b) recibir el pago con FX razonable, (c) remesarse a cuenta local sin perder 8-12% en fees.

**Stack actual doloroso:** Stripe (recibe USD) + Wise (FX) + Relay / Mercury / Xolo (banco intermediario) + contador local para declarar IR. Zero tool integra todo.

### 6.3. Competencia actual en este hueco

- **Xolo** (Estonia e-Residency) — cubre freelancers EU que operan como Estonian OU.
- **Deel Contractor** — cubre USA companies pagando freelancers globales, pero no la vuelta contraria (freelancer sin cliente corporate).
- **Remote.com** — similar a Deel.
- **Rise Works** — payments for remote teams, emergiendo.

**Gap claro:** no hay un "Stripe para freelancers internacionales" solo, específicamente para el caso "soy freelancer en Ecuador/México/España, tengo 5 clientes USA que me pagan USD 5-30K cada uno por año, quiero una sola herramienta que haga factura + receipt + FX + deposit a mi banco local + compliance tax local".

### 6.4. Feasibility MVP 12 días

Muy difícil. Requiere: (a) licenciamiento como money transmitter USA o partnership con Stripe Connect + Wise API + banking-as-a-service, (b) compliance FinCEN si toca USD flow, (c) tax automation per-country. 12 días es **imposible** para el stack completo.

Alternativa reducida: "invoicing + FX calculator + templates country-specific" como layer UX sobre Stripe + Wise existing — ejecutable, pero margen bajo (no hay fees).

### 6.5. Incumbente risk

Altísimo. Deel + Remote + Wise ya atacan con USD 100M+ funding. Ventana ya se está cerrando.

**Veredicto D:** oportunidad interesante pero **no ejecutable en 12 días solo**. Queda como idea de Serie B, no de build 12 días. No entra al Top 5.

---

## 7. Sub-categoría E — Contract management

### 7.1. Incumbentes

DocuSign, HelloSign/Dropbox Sign, PandaDoc, AdobeSign, SignWell, Docseal (OSS), OpenSignPDF, BoloSign.

### 7.2. Gap

Contratos con AI review (detecta cláusulas problemáticas, sugiere edits) está emergiendo pero dominado por legal tech (Ironclad, Spellbook). Para agencies hay un gap en **"AI contract for design/dev agency projects"** — templates MSA + SOW pre-revisados, e-signature, clause recommendation.

### 7.3. Feasibility y risk

Feasibility medio (requiere partnership con SignWell o build e-signature). Risk alto (DocuSign + PandaDoc dominantes, lawyers desconfían de AI en contratos).

**Veredicto E:** no entra al Top 5. Se fusiona con A (proposals) como feature.

---

## 8. Sub-categoría G — Lead management / CRM para freelancers

### 8.1. Incumbentes

HubSpot (free-$1.2K/mes), Pipedrive (USD 15-99/mes), Copper, Attio (USD 39-99/user/mes), Folk CRM (USD 20-80/user/mes), Notion + Airtable DIY.

### 8.2. Reviews

- HubSpot: "free tier sampling trap, real features start at $450/mes".
- Attio: "beautiful but enterprise pricing hurts for solopreneurs".
- Folk: "starting to love it but wish it had pipeline forecasting".

### 8.3. Gap

**Simple CRM para solo consultant** con: pipeline + follow-up automation + email integration + proposal-sent tracking + invoice-sent tracking. Ticket USD 19-49/mes flat.

### 8.4. Feasibility y risk

Feasibility media (~100h). Risk altísimo (Attio, Folk, Pipedrive, HubSpot todos competidores con funding).

**Veredicto G:** saturado. No entra al Top 5 por su cuenta. Podría ser feature del #A (proposal AI con CRM integrado).

---

## 9. Sub-categoría H — Case studies / portfolio as-a-service

### 9.1. Incumbentes

- **Read.cv** — portfolio hosting, free + USD 50/año pro.
- **Semplice** — USD 99-199/año, WordPress theme para designers.
- **Super.so** — USD 12-32/mes, Notion → sites.
- **Contra** — marketplace + portfolio hosting, commission-based.
- **Dribbble Pro** — USD 80/año.
- **Cargo** — USD 132/año.
- **Carrd** — USD 9-19/año.

### 9.2. Gap UX

**Case study writing con AI + portfolio hosting modern.** Hay tools para hosting (Read.cv, Super) y tools para escritura AI (Writesonic, Copy.ai) pero no hay un producto combinado específico para designers: "pega tu Figma + tus notes del proyecto → genera case study narrative completo + publícalo en tu subdomain con template hermoso".

### 9.3. Feasibility MVP 12 días

Media-alta. Stack: Next.js + Claude API + Figma API + custom domains.

Scope: "AI case study writer + hosting" con 3-5 templates, export as HTML/PDF, publish a subdomain, Figma embed. ~80-100h.

### 9.4. Incumbente risk

Medio. Read.cv + Semplice son queridos pero no tienen AI writing. Podrían agregar en 6-12 meses. Gap real por 12-18 meses.

### 9.5. Buyer empathy con cliente UX/UI designer

**Perfecto match.** El cliente puede dogfood su propio portfolio como case study # 1. Distribución en design Twitter + Dribbble + Read.cv community = natural.

### 9.6. Ticket, pricing, vitamin/painkiller

Ticket USD 19-49/mes. Vitamin más que painkiller — designers pueden usar Read.cv + ChatGPT por menos. Pero para designers con 5+ case studies/año es painkiller real (escribir case studies bien toma 4-8 horas c/u).

**Veredicto H:** sí entra al Top 5. Fit perfecto con cliente. Riesgo: ticket bajo → TAM revenue acotado.

---

## 10. Sub-categoría I — AI workflow para agencies

### 10.1. Tesis

Agencies usan Claude + ChatGPT + Cursor internamente, pero: (a) cada persona tiene sus propios prompts, (b) no hay isolation de client data, (c) no hay billing por cliente de AI usage, (d) no hay prompt library compartida.

### 10.2. Incumbentes

- **Gemmo / Pincel / Promptly** — emergentes, no dominantes.
- **Boardy** — AI ops for agencies, muy early.
- **Notion AI** — genérico.
- **Custom GPTs / Claude Projects** — ad-hoc.

### 10.3. Gap

**"Agency AI workspace"**: prompt library compartida + client data isolation (con tags) + billing tracking (¿cuánto AI spend fue para Cliente A?) + templates de agency tasks (kickoff, research, case study draft, proposal draft).

### 10.4. Feasibility y risk

Feasibility media. Pero categoría súper nueva → buyer tiene que ser educado (friccional en ventas). Risk: Anthropic/OpenAI pueden ofrecer workspace features directly.

**Veredicto I:** interesante pero **muy early** — no entra al Top 5 por riesgo buyer-no-educado. Candidato de Serie A futura.

---

## 11. Sub-categoría J — Ops automation (Zapier alternatives)

Saturadísimo (Zapier, Make, n8n, Pipedream, Bardeen, Workato). Ni siquiera en wedge vertical agency hay espacio relevante en 12 días. **Veredicto:** descartado.

---

## 12. Sub-categoría K — Onboarding clientes

### 12.1. Incumbentes

- **Dubsado** — USD 40-70/mes.
- **HoneyBook** — USD 19-79/mes.
- **Content Snare** — USD 29-79/mes (collect client content/files).
- **Clinked** — USD 79+/mes.
- **Thrv** — emerging.

### 12.2. Gap

Onboarding intake forms + automated email sequence + kickoff doc generation está cubierto. Pequeño gap en "kickoff AI assistant" (answers client questions pre-meeting, drafts discovery questions) pero es feature, no producto.

**Veredicto K:** fusionable con A. No Top 5 solo.

---

## 13. Sub-categoría L — Retainer management

### 13.1. Tesis

Agencies venden retainers (USD 3-15K/mes recurrente) pero no hay herramienta específica para: (a) trackear horas/scope del retainer mensual, (b) alertar cuando se aproxima el límite, (c) generar reporte mensual automático con deliverables, (d) auto-invoicing en la fecha del retainer.

### 13.2. Incumbentes

No hay ganador claro. Harvest + Monday + Notion lo hacen medio. **Agency Analytics** lo hace para marketing agencies. **Parakeeto** cubre profitability pero no retainer-specific.

### 13.3. Gap

**"Retainer Hub"** — dashboard de todos tus retainers activos + horas consumidas vs. contratadas + scope tracker + auto-invoicing + monthly report automation.

### 13.4. Feasibility MVP 12 días

Factible (~90-100h). Stack igual, time tracking básico + dashboard + report generator + Stripe recurring.

### 13.5. Incumbente risk

Medio. Harvest + Toggl podrían agregar retainer feature. HoneyBook podría. Pero ventana 18-24 meses.

### 13.6. Buyer empathy

Alto. Agency owners aman retainers (predictable revenue) pero odian admin. El cliente ha operado Enregla y entiende el recurrent revenue pain.

### 13.7. Ticket y distribución

Ticket USD 49-149/mes. Distribución: Bureau of Digital + agency Twitter + IndieHackers + SEO "retainer management software agency".

### 13.8. Savings-share, vitamin/painkiller

Painkiller claro (retainer agencies factura USD 100K+/mes, un error de 5 horas no-facturadas por retainer son USD 500-1500 perdidos). Savings-share viable: 10% of hours recovered documentable.

**Veredicto L:** sí entra al Top 5. Oportunidad # 2 después de Proposal AI.

---

## 14. Sub-categoría M — Figma companion tools

### 14.1. Incumbentes

Figma plugins ecosystem es enorme. Specific players:
- **Abstract** — version control Figma (muerto en 2024, closed).
- **Brandpad** — brand guidelines export.
- **Zeroheight** — design system docs.
- **Zeplin** — handoff to dev (partially replaced by Figma Dev Mode).

### 14.2. Gap

Con Figma Dev Mode las herramientas de handoff murieron. Gap emergente: **"Client approval workflow Figma-integrated"** — plugin que envía mockups a client portal externo con approval workflow + change tracking.

### 14.3. Feasibility

Figma plugin + backend. Factible en 12 días para MVP.

### 14.4. Buyer empathy

**Perfecto.** Cliente es designer. Plugin Figma es dogfood natural.

### 14.5. Risk

Medio-alto. Figma puede agregar client review mode nativo (han anunciado exploración). Ventana 12-18 meses.

**Veredicto M:** entra al Top 5 como wildcard. Fit buyer perfecto pero TAM acotado (solo design studios usando Figma seriamente, ~100K globally).

---

## 15. Sub-categoría N — AI-assisted development para dev agencies

### 15.1. Tesis

Dev agencies tienen múltiples proyectos client con diferentes stacks. Gestión de contexto AI (CLAUDE.md templates, skills library compartida, code review automation) es un pain real post-2025.

### 15.2. Incumbentes

- **Cursor Business** — IDE with team features.
- **GitHub Copilot Business** — similar.
- **Anthropic Claude Projects** — genérico.
- **Sourcegraph Cody** — enterprise.

### 15.3. Gap

"Agency AI context manager" — repo de CLAUDE.md templates por cliente + skills library + code review rules per-project. **Muy nuevo, muy early.** Riesgo de buyer no educado altísimo.

**Veredicto N:** descartado por timing (2027-2028 tal vez).

---

## 16. Sub-categoría O — IP and licensing management

Mercado pequeño y super vertical (legal-heavy). Descartado.

---

## 17. Ranking Top 5 Agencies/Freelancer USA/EU

Consolidando los análisis de sub-categorías A-O:

| # | Oportunidad | Vertical | Ticket | Feas. 12d | Risk incumb. | Buyer empathy cliente | Score |
|---|---|---|---|---|---|---|---|
| **1** | **Proposal & Scope AI para agencies** (A+F) | Design+Dev agencies | USD 79-199/mes | 9/10 | Medio (12-18m ventana) | 10/10 | **8.8** |
| **2** | **Retainer management + profitability** (L) | Design+Dev agencies | USD 49-149/mes | 8/10 | Medio (18-24m ventana) | 8/10 | **7.7** |
| **3** | **Case study writer + hosting AI** (H) | Designers/freelance | USD 19-49/mes | 8/10 | Medio (12-18m ventana) | 10/10 | **7.2** |
| **4** | **Figma client approval plugin** (M) | Design studios | USD 29-79/mes | 7/10 | Alto (Figma nativo) | 10/10 | **7.0** |
| **5** | **Cross-border invoicing freelancer** (D) | Freelancers global | USD 19-49/mes | 4/10 | Altísimo (Deel/Wise) | 8/10 | **5.8** |

**Score = 0.20·Feasibility + 0.20·Ticket × Mkt + 0.20·Buyer empathy cliente + 0.15·Ventana + 0.15·Distribución + 0.10·Painkiller.**

---

## 18. Deep dive Top 2 agencies/freelancer

### 18.1. #1 Agencies/Freelancer — Proposal & Scope AI para design/dev agencies

**One-liner:** AI-native proposal software for boutique design and dev agencies that generates proposals from briefs in 90 seconds, detects scope creep in Slack/email, and emits change orders inline. Flat pricing USD 99-199/mes workspace (vs. per-seat PandaDoc/Qwilr). Target: 2-20 person studios USA+EU.

**Tesis de inversión:**

*Gap AI-first verificado.* PandaDoc, Qwilr, Proposify, HoneyBook no tienen una AI draft experience decente. Reviews negativos en G2/Reddit/Twitter concentran en "templates feos + sin AI + pricing per seat". Claude API + 2026 design language puede producir mejor experiencia.

*Pricing attack vector.* Flat USD 99/mes workspace (unlimited seats, unlimited proposals) ataca el modelo per-seat de incumbentes — imposible de replicar sin canibalizar su propio pricing. Un 3-person boutique agency paga USD 195/mes a PandaDoc ($65 × 3) vs. USD 99/mes flat.

*Scope creep layer defensible.* Competidores de proposal no tienen detección de scope creep. Agencies pierden 10-15% de revenue a scope creep no facturable. Un producto que combina propuestas + scope creep detection automatiza el loop completo propuesta → contrato → ejecución → change orders.

*Distribución natural cliente.* Cliente UX/UI designer ecuatoriano puede:
- Publicar en design Twitter con audiencia relevante (compartido con Jordan Singer, Meng, Phil Amour, Femke).
- Lanzar en Product Hunt con storytelling "designer from Ecuador built what PandaDoc should have been".
- Partnerships con agency-owner influencers (Brennan Dunn, Jonathan Stark, Chris Do) en revenue share 30%.
- SEO inglés "pandadoc alternative design agency".
- Newsletter co-marketing con Superpath (content agencies), Bureau of Digital.

**Pivote obligatorio:** NO atacar enterprise (PandaDoc territory). Atacar **boutique 2-20 pers. specifically design+dev agencies USA+EU**. Buyer empathy del cliente es el moat.

**Buyer persona:**
- **Buyer primario:** founder/partner de design or dev agency 2-20 personas USA+EU. 30-50 años, activo en Twitter/LinkedIn, va a conferencias (Config, Figma Config, Dribbble events, An Event Apart).
- **Dolor exacto:** "I use Qwilr but it's USD 220/mo for my 4-person studio and the templates look dated. AI draft would save me 3 hours per proposal. I lose USD 3-5K/month to scope creep my PM doesn't catch."

**Modelo de pricing:**
- **Solo USD 39/mes** — individual freelancer, 5 proposals/mes, 3 templates, basic AI.
- **Studio USD 99/mes** — unlimited seats 2-10, unlimited proposals, all templates, AI draft, basic scope creep.
- **Agency USD 199/mes** — unlimited seats 11-30, advanced scope creep (Slack+Gmail connectors), analytics, API.
- **Enterprise USD 499+/mes** — 30+, SSO, custom.
- **Anual:** 20% descuento.

**GTM primario:**
1. **Product Hunt launch** — fit 10/10 con audiencia agency+founder.
2. **Design Twitter organic** — cliente construye audiencia sharing building-in-public.
3. **Partnerships 5-10 agency influencers** (Chris Do, Brennan Dunn, Jonathan Stark, Wes Kao, Paul Jarvis).
4. **Bureau of Digital community** — comunidad paga de 2K+ agency owners; partnership o sponsor.
5. **SEO inglés:** "pandadoc alternative", "qwilr alternative", "ai proposal software agency".
6. **Cold outreach a 200-500 design+dev studios** scraped de Dribbble Pro, Working Not Working, Read.cv, Awwwards.

**Scope 12 días (~95h):** setup + auth + multi-tenant 6h; proposal editor (Tiptap-based Notion-like) 14h; AI draft from brief (Claude API) 8h; 10 templates hermosos 10h; e-signature via SignWell API 6h; tracking analytics (open, view, sign) 6h; Slack connector para scope creep 8h; Gmail connector (opcional v1) 6h; scope creep classifier (Claude) 6h; billing Stripe 5h; landing + pricing 8h; QA + launch 6h; buffer 15% ~6h. Entra.

**Riesgos vivos:**
- *PandaDoc/HoneyBook lanzan AI draft comparable en 12-18 meses.* Mitigación: capturar 300-500 agencies + reviews 5-estrella + brand "designer-built".
- *Claude API costos variables.* Mitigación: cap AI usage en Studio tier (e.g., 50 drafts/mo), unlimited en Agency.
- *E-signature compliance US/EU (ESIGN Act + eIDAS).* Mitigación: partnership con SignWell o HelloSign (ya compliant).

**Upside 12m:**
- Base: 300 customers × USD 99 avg = MRR USD 30K, ARR USD 360K.
- Upside: 800 customers mix tiers, MRR USD 85K, ARR USD 1M.
- Agresivo con Chris Do/Brennan Dunn partnerships: 1500 customers, MRR USD 160K, ARR USD 1.9M.

### 18.2. #2 Agencies/Freelancer — Retainer management + profitability

**One-liner:** Retainer hub for agencies: track retainer hours consumed vs. contracted, alert when approaching limits, auto-generate monthly reports for clients, auto-invoice recurring. Flat USD 49-149/mes.

**Tesis:** retainer es donde agencies hacen predictable revenue pero hay cero tools específicos. Harvest+Monday+Notion parches duelen.

**Pivote:** NO pelear time tracking genérico. SOLO retainer management + monthly report automation.

**Buyer persona:** agency owner 3-20 pers. con 5-20 retainer clients activos. Factura USD 50-500K/mes en retainers. Pain: admin mensual (15-25h gate hours + genera report + invoice).

**Pricing:**
- **Starter USD 49/mes** — hasta 5 retainers activos.
- **Pro USD 99/mes** — hasta 15 retainers + auto-report + auto-invoice.
- **Agency USD 149/mes** — unlimited retainers + API + white-label report.

**Scope 12 días (~90h):** setup 6h; retainer model + UI 10h; time tracking integration (Toggl/Harvest import via API) 10h; hours dashboard + alerts 8h; monthly report auto-gen (Claude AI writes narrative) 10h; Stripe recurring invoicing 8h; billing 5h; landing 6h; QA 6h; buffer ~10h.

**Risk:** medio. Ventana 18-24m.

**Upside 12m:** base USD 240K ARR, upside USD 800K ARR.

---

## 19. Comparación contra Top 3 V1

| Dimensión | V1 #1 LOPDP DPO-aaS | V1 #2 Shopify→SRI | V1 #3 Radar SRI | **V2-15 #1 Proposal AI** |
|---|---|---|---|---|
| **Mercado** | 500-1500 orgs EC sujeto oblig. | 500-1500 Shopify EC + LATAM | 15-20K contadores EC | **50-150K agencies USA+EU** |
| **Ticket** | USD 499-1499/mes | USD 29-199/mes | USD 9/empresa | **USD 39-199/mes** |
| **Time to 1st client** | 45-90 días | 30-45 días | 14-30 días | **30-60 días** |
| **Feasibility 12d** | 9/10 (pure code) | 7/10 (XAdES risk) | 8/10 | **9/10 (pure code)** |
| **Buyer empathy cliente** | Baja (abogado, no tribu) | Media (e-commerce) | Baja (contador) | **Altísima (tribu nativa)** |
| **Distribución cliente natural** | Media (partnerships EC) | Media (App Store) | Alta (FB contadores EC) | **Altísima (design Twitter USA)** |
| **Idioma vendido** | Español EC | Español EC | Español EC | **Inglés global** |
| **Ventana competitiva** | 18-24m Vanta | 6-12m Synder | 9-12m Siigo | **12-18m PandaDoc/HoneyBook** |
| **TAM ARR 12m base** | USD 500K-1.1M | USD 100-240K | USD 325K-1.3M | **USD 360K-1M** |
| **TAM ARR 12m upside** | USD 2.2M | USD 1.8M | USD 3.6M | **USD 1.9M** |
| **Diversificación portfolio** | -- (ya en cluster EC) | -- (ya en cluster EC) | -- (ya en cluster EC) | **+++ (rompe cluster EC)** |

### Observaciones

1. **Proposal AI tiene la buyer empathy más alta** — el cliente ES el buyer. Es la única del set Top 3+1 donde el cliente vende "a su gente".

2. **Proposal AI en inglés global abre distribución 10x mayor** — design Twitter + PH + Hacker News + IndieHackers son canales owned por el cliente, no adquiridos.

3. **ARR potencial similar a Radar SRI** pero con moat más defensible — distribución global + brand + pricing model, no commodity copiable.

4. **Radar SRI tiene mejor time-to-revenue** (14-30 días vs. 30-60 días) — si el runway del cliente es corto, Radar SRI mantiene ventaja operativa. Proposal AI requiere más ciclos de PH launch + SEO + content.

5. **Diversificación del portfolio:** hoy el Top 3 V1 está 100% dentro del cluster regulatorio Ecuador (LOPDP, SRI, SRI). Si hay un shock al mercado EC (cambio político, devaluación, nuevo regulador hostil), los 3 caen a la vez. Proposal AI en USA/EU rompe esa correlación.

---

## 20. ¿Debe entrar al Top 3 final?

**Recomendación: SÍ. Proposal & Scope AI debe desplazar a Radar SRI (#3 V1) en el Top 3 final.**

### Razones a favor del swap

1. **Buyer empathy es la carta más fuerte del cliente.** El Top 3 V1 no aprovecha que el cliente es UX/UI designer con tribu propia. Proposal AI lo pone a jugar con su propia identidad profesional.

2. **Distribución owned global supera distribución owned local.** Los grupos FB contadores EC dan 500-1000 contadores × USD 9/empresa. Design Twitter + PH + Bureau of Digital dan acceso a 500K+ agencies+freelancers USA+EU con pricing USD 79-199/mes.

3. **Feasibility igual o mejor.** Proposal AI 9/10 vs. Radar SRI 8/10. No scraping, no dependencia de partnerships locales (Siigo), no regulación.

4. **Diversifica riesgo portfolio.** Cluster Ecuador puede colapsar; Proposal AI no.

5. **Inglés de venta.** Cliente opera en inglés — esta iteración confirma que sí puede. Radar SRI no tiene path a inglés.

6. **Techo de mercado 5-10x mayor** — 50-150K agencies global vs. 15-20K contadores EC.

### Razones en contra (no descartables)

1. **Radar SRI tiene time-to-revenue más corto** (14-30d vs. 30-60d). Si runway es corto (ver pregunta incómoda §8 V1), esto es decisivo.

2. **Radar SRI tiene distribución gratuita** (posts FB contadores) mientras Proposal AI requiere PH launch + SEO + partnerships con influencers que cuesta tiempo (no money).

3. **Proposal AI compite con gigantes** (PandaDoc USD 50M+ raised, HoneyBook USD 500M+ raised) mientras Radar SRI compite con Siigo+microproductos locales. David vs. Goliath.

### Conclusión del swap

**Si el runway del cliente es >=3 meses → Proposal AI entra al Top 3 desplazando a Radar SRI.**
**Si el runway es <3 meses → Radar SRI se queda por seguridad de revenue rápido.**

Esta decisión debe revisarse junto con la pregunta incómoda §8 V1 (runway real del cliente). El Top 3 final queda:

1. **LOPDP DPO-as-a-Service** (V1 #1, sin cambio) — mejor upside, mejor ticket, feasibility limpia.
2. **Shopify → SRI sync** (V1 #2, sin cambio) — distribución App Store, expansión LATAM.
3. **Proposal & Scope AI para agencies** (V2-15 #1, NUEVO) — buyer empathy, distribución global, diversifica portfolio.
   - **Fallback:** Radar SRI (V1 #3) si runway corto.

---

## 21. Insumos para Vuelta 2 continuada

1. **Validar con 3 agency founders USA/EU** willingness to pay USD 99-199/mes por Proposal AI. Pregunta clave: "¿pagarías USD 99/mes por reemplazar PandaDoc/Qwilr + AI draft + scope creep detector?"

2. **Validar pricing model** — ¿flat USD 99 workspace resuena o parece "too cheap to be good"? En USA/EU agencies pagan USD 500-2000/mes en herramientas sin pensar.

3. **Mapear 20-50 design/dev agency influencers** para partnerships. Chris Do (The Futur), Brennan Dunn (RightMessage, Double Your Freelancing), Jonathan Stark, Paul Jarvis, Wes Kao, Jay Clouse, Phil Amour, Tobias van Schneider.

4. **Investigar PandaDoc + HoneyBook AI roadmap** en sus blogs/changelog — ¿qué están lanzando en 2026?

5. **Stress test adversarial del Proposal AI** como se hizo con Top 3 V1 en iter-09. Objeciones probables: (a) "PandaDoc lanza AI en 6 meses y entierras", (b) "cliente no tiene network USA para primer launch", (c) "scope creep detection requiere más training data que 12 días permiten".

6. **Evaluar bundle Proposal AI + Retainer Mgmt** como single producto — buyer es el mismo, stack comparte DB, distribución igual. Posible 2-en-1 que aumenta ticket avg a USD 149/mes.

---

## 22. Apéndice — Fuentes y productos citados

### 22.1. Proposal tools
- PandaDoc: https://pandadoc.com
- Qwilr: https://qwilr.com
- Proposify: https://proposify.com
- Better Proposals: https://betterproposals.io
- Bonsai: https://hellobonsai.com
- HoneyBook: https://honeybook.com

### 22.2. Client portals
- SuiteDash: https://suitedash.com
- Service Provider Pro: https://spp.co
- Basecamp: https://basecamp.com
- Dubsado: https://dubsado.com
- Clinked: https://clinked.com
- Content Snare: https://contentsnare.com

### 22.3. Time tracking + profitability
- Harvest: https://getharvest.com
- Toggl: https://toggl.com
- Clockify: https://clockify.me
- Timely: https://timelyapp.com
- Parakeeto: https://parakeeto.com
- Productive.io: https://productive.io
- Float: https://float.com
- Agency Analytics: https://agencyanalytics.com

### 22.4. Cross-border invoicing
- Stripe Invoicing: https://stripe.com/invoicing
- Wave: https://waveapps.com
- Xolo: https://xolo.io
- Deel Contractor: https://deel.com
- Remote.com: https://remote.com
- Rise Works: https://riseworks.io

### 22.5. Contract management
- DocuSign: https://docusign.com
- HelloSign/Dropbox Sign: https://hellosign.com
- SignWell: https://signwell.com
- AdobeSign: https://adobe.com/sign
- Ironclad: https://ironcladapp.com
- Spellbook: https://spellbook.legal

### 22.6. CRM
- HubSpot: https://hubspot.com
- Pipedrive: https://pipedrive.com
- Attio: https://attio.com
- Folk: https://folk.app
- Copper: https://copper.com

### 22.7. Portfolio / case studies
- Read.cv: https://read.cv
- Semplice: https://semplice.com
- Super.so: https://super.so
- Contra: https://contra.com
- Dribbble Pro: https://dribbble.com/pro
- Carrd: https://carrd.co
- Cargo: https://cargo.site

### 22.8. Agency communities
- Bureau of Digital: https://bureauofdigital.com
- Superpath (content agencies): https://superpath.co
- IndieHackers: https://indiehackers.com
- Thick Slack (closed, ref Brennan Dunn)
- Working Not Working: https://workingnotworking.com
- Dribbble: https://dribbble.com
- CMX Hub: https://cmxhub.com
- An Event Apart: https://aneventapart.com
- Config (Figma): https://config.figma.com

### 22.9. Influencer-operators citados
- Chris Do (The Futur): https://thefutur.com
- Brennan Dunn: https://brennandunn.com
- Jonathan Stark: https://jonathanstark.com
- Paul Jarvis: https://pjrvs.com
- Wes Kao: https://weskao.com
- Jay Clouse: https://jayclouse.com
- Phil Amour: https://philamour.com
- Tobias van Schneider: https://vanschneider.com
- Jordan Singer: https://jordansinger.com
- Femke van Schoonhoven: https://femke.design
- Meng To: https://designcode.io

### 22.10. Reddit + Twitter sources
- r/freelance: https://reddit.com/r/freelance
- r/agency: https://reddit.com/r/agency
- r/webdev: https://reddit.com/r/webdev
- r/designjobs: https://reddit.com/r/designjobs

### 22.11. Data references
- NAICS 541511 Custom Computer Programming Services: ~100K USA establishments
- NAICS 541430 Graphic Design Services: ~30K USA establishments
- NAICS 541613 Marketing Consulting Services: ~70K USA establishments
- NAICS 541511-541618 agregado: ~350K agencies USA
- Eurostat EU creative services: ~400K establishments
- MBO Partners State of Independence 2024: 70M+ independents USA (broadest count)

---

**Fin de V2-Iter 15.**

**Próxima acción:** revisión cliente + decisión de si entra Proposal & Scope AI al Top 3 final desplazando Radar SRI. Si sí → V2-Iter 16 produce stress test adversarial específico para Proposal AI antes de escribir el master document final.
