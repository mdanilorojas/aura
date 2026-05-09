# V2-Iter 14 de 20 — Primitivas patrón Resend que siguen abiertas (2026)

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, fuerte en diseño visual, operable global USD, 12 días Claude Code Opus ilimitado, Enregla en prod (Supabase + React/TS + Tailwind).
**Eje de esta iteración:** evaluar exhaustivamente 20 primitivas API-first donde el patrón "commodity primitive + god-tier UX + dev-first distribution" sigue teniendo oportunidad, **después** de que Vuelta 1 mató "Inbound Email API" porque Resend la lanzó Q3-Q4 2025.
**Objetivo operativo:** producir Top 5 primitivas con ranking, compararlas explícitamente al Top 3 de Vuelta 1 (LOPDP DPO-aaS, Shopify→SRI, Radar SRI), y decidir si alguna debería desplazar al #3 (Radar SRI) del Top 3 final.
**Nota metodológica:** esta iteración trabaja con desk research y conocimiento del estado del arte 2024-2026 (knowledge cutoff enero 2026). Los datos de ARR, pricing y funding se toman de reportes públicos (Sacra, Contrary Research, TechCrunch, HN, posts de fundadores en X, YC directory). Donde hay ambigüedad se marca explícitamente.

---

## 0. Framework de evaluación por primitiva

Para cada primitiva se aplica el mismo scorecard estructurado, diseñado para un UX designer solista con 12 días:

| Dimensión | Peso | Qué mide |
|---|---|---|
| **Commoditización** (1-10) | 12% | ¿La infraestructura está commoditizada (AWS SES, Chromium, Postgres)? 10 = totalmente abierta, 1 = red de moats técnicos |
| **Gap de UX/DX** (1-10) | 15% | ¿Los incumbentes tienen UX mediocre que un designer puede demoler? 10 = UX de 2012 todavía, 1 = Linear-level |
| **Feasibility 12d MVP** (1-10) | 15% | ¿Se puede shipear un MVP vendible en 12 días con Claude Code? 10 = trivial, 1 = años de infra |
| **ARR potential 24m** (1-10) | 12% | ¿Potencial de llegar a USD 500K-5M ARR en 24 meses? 10 = multi-millón claro, 1 = nicho modesto |
| **Saturación inversa** (1-10) | 10% | 10 = desierto, 1 = 20+ competidores con funding |
| **Distribución dev-first** (1-10) | 10% | ¿Probada en HN/Twitter/PH/GitHub sin paid ads? 10 = Resend/Supabase-level playbook conocido, 1 = requiere enterprise sales |
| **Pricing floor** (1-10) | 8% | ¿El pricing sostiene margen SaaS 70%+? 10 = $20-500/mes clean, 1 = <$5/mes pricing floor matado |
| **Moat defendible** (1-10) | 8% | ¿Se puede defender en 12-24 meses? 10 = content/brand/community moat posible, 1 = 0 moat |
| **Fit UX designer solista** (1-10) | 10% | ¿El gap es de diseño (no de infra)? 10 = puro design win, 1 = requiere equipo de infra |

**Score compuesto** se calcula ponderado. Luego se cruza con un **veredicto cualitativo** (GAP ABIERTO / GAP CERRADO / VENTANA ESTRECHA / MUERTA).

---

## 1. PDF generation API (html-to-pdf, React-pdf as-a-service)

### 1.1. Incumbentes y estado actual

| Producto | Pricing | ARR / tracción | UX quality (1-10) | Notas |
|---|---|---|---|---|
| **DocRaptor** | $15/mo 125 docs → $228/mo 3,500 docs → custom | Bootstrap, ~$5-10M ARR estimado (sin data pública reciente) | 4/10 | Site tiene look de 2014. Docs funcionales pero sin modernismo. El "convierte HTML a PDF" está bien pero la console es Rails-admin style. |
| **PDFShift** | $9/mo 500 creds → $99/mo 10K → $499/mo 100K | Bootstrap small team (~2-5 personas reportado en LinkedIn) | 5/10 | Landing moderno, docs decentes, pero el dashboard es básico. |
| **PDFMonkey** | Free 300/mo → $29/mo 1K → $119/mo 10K → $599/mo 100K | Bootstrap ~$1-3M ARR estimado | 6/10 | Feature killer: template editor visual drag-and-drop. Lo más cerca a "god-tier UX" del segmento hoy. Francés, bootstrap. |
| **Gotenberg** (OSS) | Free (self-host) / integradores cobran | GitHub 8K+ stars, Docker-first | 7/10 DX | API muy buena pero requiere self-hosting. No ofrece hosted. Ventana: "Gotenberg Cloud con god-tier UX" no existe todavía. |
| **Bannerbear** | $49/mo 300 creds → $149/mo 1K → $449/mo 10K | Bootstrap, Jon Yongfook reporta ~$40K+ MRR público (~$500K ARR) | 8/10 | Image + PDF + video generation. Muy pulido. Canal Twitter indie hacker dominante. Barrera: Jon ya tiene brand. |
| **Api2Pdf** | Pay-per-doc $0.0025-0.01 | Bootstrap | 3/10 | Pricing confuso, site viejo. Dead wood. |
| **HTML/CSS to PDF (htmlcsstoimage.com)** | $14/mo 1K → $49/mo 10K → $149/mo 100K | Bootstrap, ~$300K-1M ARR estimado | 7/10 | Simple, honesto, DX buena. |
| **react-pdf (library, Diego Muracciole)** | Free OSS | 14K+ stars | N/A library | Gap explícito: no hay "react-pdf.com" hosted. Nadie levantó la versión SaaS. |

### 1.2. ¿Commoditizable?

**Sí, 100%.** La infra es Chromium headless (Puppeteer/Playwright) o Weasyprint o wkhtmltopdf. Todos OSS. El "moat" es brand + UX + pricing + docs + templating.

**Tendencia 2024-2026:** varios productos agregaron AI (generación de templates desde prompt), pero ninguno lo hace con calidad de diseño. El uso real es boring: facturas, contratos, recibos, reportes PDF para export.

### 1.3. Gap de UX/DX específico

1. **Nadie ofrece React Email-level DX pero para PDFs**. Resend ganó en email porque React Email permite escribir `<Email>` components con Tailwind y preview live. Nadie tiene `<PDF>` con componentes Tailwind + preview live + hot reload + hosted render API. Esto es **un gap gigante que solo un designer puede ejecutar bien**.
2. **Template galleries feas.** PDFMonkey tiene templates pero look de 2018. Bannerbear es mejor pero más caro. Nadie ofrece una galería de templates gobernada por un designer (invoices premium, receipts, tickets, reports).
3. **Pricing que no commoditiza al uso pesado.** Todos cobran por documento generado. Para un user con spikes (Black Friday) el pricing se vuelve insostenible. Gap: pricing por "seats + usage razonable".
4. **No hay experiencia de edición.** Si el PDF sale mal, el usuario no puede editarlo en hosted UI. Debe re-generar. Gap: editor post-generación tipo Figma.

### 1.4. Feasibility 12 días MVP vendible

**Alta.** Stack:
- Supabase (auth + multi-tenant) — 6h
- Playwright/Puppeteer corriendo en Fly.io o Render con hot-wrap de Chromium — 12h
- React-PDF templates starter (5 templates: invoice, receipt, ticket, contract, report) — 16h
- Editor visual de templates (toggles + variables {{name}}) con preview live — 20h
- API REST `POST /render` + SDK TS/JS — 10h
- Billing Stripe con metered usage (per-doc) — 8h
- Landing + docs (Mintlify) — 10h
- Dashboard: usage logs, templates, API keys, team — 8h
- QA + deploy — 6h
- Buffer 10% — 10h

**Total: ~106h.** Apretado pero factible. Hay riesgo real: el rendering engine en serverless (cold starts de Chromium) es un rabbit hole. Mitigación: arrancar con siempre-on (Fly.io `minInstances=1`) a USD 20-30/mes fixed, y optimizar después.

### 1.5. Pricing típico + margen

- Hobby **$19/mes** 500 docs (acquire indie devs).
- Starter **$49/mes** 5K docs (sweet spot SMB).
- Pro **$149/mes** 25K docs + team + API keys + webhooks.
- Scale **$399/mes** 100K docs + SLA + priority support.
- Enterprise custom $1K-3K/mes.

**Margen:** cost per doc ~$0.0003 (Chromium CPU) → margen bruto 90%+ en tiers Starter/Pro, 70-80% en Scale.

### 1.6. Distribución probada

- **HN Show** post con ángulo "I built React Email, but for PDFs" (copia el framing de Resend): ranking top 5-20 realista. Historia clara: designer + Claude Code + 12 días.
- **Twitter dev (@t3dotgg, @leeerob, @rauchg, @yongfook):** DX-first demo de 30 segundos (componente React Tailwind → PDF hermoso). Viral-potential 10/10 si el diseño de los templates es premium.
- **Product Hunt:** categoría "Developer Tools". Si la galería de templates es visualmente top-tier, ranking top-3 realista.
- **GitHub OSS:** opcional publicar core OSS (CLI + librería React-PDF components) con hosted paid. Estrategia Resend/Supabase/Mintlify.
- **YouTube dev tutorials:** pagar 3-5 dev-YouTubers ($200-500) para videos "build your invoice generator in 5 minutes with [Product]".

### 1.7. Moat defendible 12-24m

- **Template gallery premium** (el moat que Figma Community construye): 100+ templates hermosos generados/curados por un designer. Difícil de copiar rápido.
- **Brand de diseño.** Un UX designer con taste construye brand que devs asocian con "PDFs lindos". Stripe.com aesthetic applied to docs.
- **OSS react-pdf-components wrapped**: si el cliente publica una librería OSS de componentes React-PDF con Tailwind, toma parte del mindshare de react-pdf oficial.
- **Riesgo:** Bannerbear y PDFMonkey pueden responder. Pero no tienen el vibe "React Email for PDFs" — están posicionados como tools transaccionales boring.

### 1.8. Ranking oportunidad: **9/10**

**Veredicto: GAP ABIERTO MUY GRANDE.** De las 20, esta es la más prometedora. Razones:
1. Infra 100% commoditizada (Chromium).
2. Gap de UX brutal (nadie hizo React Email for PDFs).
3. Feasibility 12d alta.
4. ARR potential $500K-3M en 24m (benchmark: Bannerbear ~$500K, PDFMonkey ~$1M — un producto mejor diseñado supera).
5. Fit UX designer 10/10.
6. Distribución probada (el playbook Resend es público).

---

## 2. Webhooks infrastructure (outbound con retry, observability, replay)

### 2.1. Incumbentes

| Producto | Pricing | ARR / funding | UX quality | Notas |
|---|---|---|---|---|
| **Svix** | Starter $490/mo 1M msg → Business $1,500/mo 5M → Enterprise custom. Free 50K/mo | YC W22, Seed 2022, Series A rumored 2024 | 6/10 | El "Stripe de webhooks". Producto sólido, docs buenos, pero pricing alto para SMB (mínimo real $490/mo). |
| **Hookdeck** | Free 100K events → Team $99 1M → Growth $299 5M → Business $999 25M | Bootstrap-ish, ~$2-5M ARR estimado | 7/10 | Best-in-class para inbound + outbound. UX clean. Competidor fuerte. |
| **Inngest** | Hobby free 50K steps → Pro $50/mo 250K → Scale $300/mo 2.5M | Seed 2022 + Series A 2024 ~$15M. Pivoted a "durable execution" más que webhooks | 8/10 | Ya no es "webhook infra", es background jobs / step functions. Ver §16. |
| **Windmill webhooks** | Incluido en Windmill Cloud | Bootstrap, Antoine Coulon | 7/10 | Parte de Windmill (workflow OSS). No puro webhooks. |
| **Webhook.site** | Free + $9/mo → $49/mo → custom | Bootstrap | 5/10 | Debugging only, no production. |
| **Pipedream** | Free + $29-199/mo | Bootstrap ish | 6/10 | Workflow automation con webhooks; no puro. |

### 2.2. ¿Commoditizable?

**Parcialmente.** La infra (queue + retry exponencial + DLQ + idempotency + signing HMAC) es bien conocida pero no trivial (30-60h de infra sólida). Svix la empaquetó bien; recrearla es trabajo serio.

**Moat parcial:** Svix tiene multi-región, compliance SOC2, y ecosistema Rust OSS (svix-webhooks). Difícil superarlo en puro producto.

### 2.3. Gap de UX/DX

1. **Hookdeck y Svix tienen UX decente pero no Linear-level.** Un redesign de nivel Vercel dashboard es posible pero el gap es menor que en PDF.
2. **Pricing alto para indie/startup.** Svix Starter $490/mo es prohibitivo. Gap para un "Svix-lite" con pricing $19-99/mo.
3. **Replay UX feo:** la mayoría de interfaces para "replay un evento" son form-based, no visuales.

### 2.4. Feasibility 12d MVP vendible

**Media-baja.** Webhook delivery a escala exige: queue reliable (Redis/SQS), retry exponencial, idempotency tokens, signing, dashboard logs con query performante, webhook signature verification SDK. Estimado: 100-140h. Apretado si además se agrega multi-region y compliance.

El riesgo técnico real: si un cliente integra y el producto pierde eventos, el churn es instantáneo y hay riesgo legal (órdenes de pago fallidas). Exige robustez que es el opuesto de "12 días con Claude Code".

### 2.5. Pricing y distribución

Pricing $29-299/mo típico. Distribución: HN + Twitter + docs. El gap está pero Svix + Hookdeck ya capturaron el mindshare de "webhook infra nombre que los devs reconocen".

### 2.6. Ranking oportunidad: **4/10**

**Veredicto: VENTANA CERRADA.** Svix y Hookdeck tomaron el mercado. El gap de UX es menor que en PDF. La infra es más difícil. No es juego de UX designer; es juego de infra + distribución.

---

## 3. Status pages

### 3.1. Incumbentes

| Producto | Pricing | ARR / tracción | UX quality | Notas |
|---|---|---|---|---|
| **Statuspage.io** (Atlassian) | $29/mo → $99/mo → $399/mo → Enterprise | Parte de Atlassian ~$4B+ rev | 5/10 | UX de 2015. Funcional pero feo. Dominó el segmento enterprise. |
| **Instatus** | $20/mo 5K subs → $40/mo 25K → $180/mo 250K | Bootstrap, Kamil Czujowski, ~$1M+ ARR | 8/10 | Best UX del segmento. Muy moderno. Indie hacker darling. |
| **BetterStack Status** | Incluido con Uptime $29/mo+ | YC, ~$5-15M ARR estimado | 7/10 | Bundle con monitoring; buena UX pero cautivo. |
| **Oneuptime** | OSS self-host / Cloud $99-499/mo | Bootstrap | 5/10 | OSS completo, UI overwhelming. |
| **Hund** | $29-399/mo | Bootstrap small | 4/10 | Viejo, feo. |
| **Cachet** | OSS self-host | GitHub 17K stars | 6/10 DX | Referencia OSS. |
| **Statusgator** | Solo monitoring de status pages de terceros $29-299/mo | Niche | N/A | Adyacente, no competitor directo. |

### 3.2. ¿Commoditizable? Sí.

Un status page es: componentes públicos + incidents + subscribers + notifications + embed widget + uptime metrics. Stack: Next.js + Supabase + Resend + Plausible. Trivial técnicamente.

### 3.3. Gap de UX

1. **Instatus ya hizo el trabajo de UX.** Este es el competidor más serio del gap "beautiful status page". Su UX es 8/10.
2. **Sub-nicho: status pages para AI APIs / LLM apps** no está cubierto (mostrar latencia p99 por modelo, token throughput, etc.). Gap específico pero estrecho.
3. **Status pages con design customization profundo** (como Framer-level) no existe. Todos tienen themes limitados.

### 3.4. Feasibility 12d

**Alta.** 70-90h para MVP. Pero el producto ya existe en Instatus muy bien ejecutado.

### 3.5. Ranking oportunidad: **5/10**

**Veredicto: VENTANA ESTRECHA.** Instatus ocupa el spot "status page bonito". Un designer puede shippear algo más bonito pero la diferencia marginal es pequeña y el mercado es commodity pricing. Posible wedge: "status pages para AI APIs" con métricas específicas (token/s, TTFB por modelo), pero TAM modesto.

---

## 4. Cron-as-a-service

### 4.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **Cronhub** | Free 2 jobs → $10/mo 50 → $40/mo 250 → $150/mo 1K | Bootstrap, small | 5/10 | Viejo, feo. |
| **EasyCron** | $9-49/mo | Bootstrap | 3/10 | Site de 2010s. |
| **Upstash QStash (cron)** | Pay-per-req (very cheap) | Upstash Series A, ~$5M+ ARR | 7/10 | Bundled con serverless messaging. DX decente. |
| **Inngest schedules** | Bundled con Inngest | Ver §16 | 8/10 | No solo cron; durable scheduling. |
| **Trigger.dev scheduled tasks** | Bundled con Trigger.dev free-$100+/mo | ~$5-10M ARR | 8/10 | Similar a Inngest. |
| **GitHub Actions cron** | Free en GitHub | N/A | 4/10 | Hack común. Barato pero no SaaS. |
| **Vercel cron** | Incluido con Pro $20/mo | Vercel $340M ARR | 7/10 | Bundled. |
| **Railway cron** | Incluido | Railway $20M+ ARR | 6/10 | Bundled. |
| **cron-job.org** | Free | Donations | 5/10 | Gratis, popular en indie. |

### 4.2. ¿Commoditizable? Sí.

Cron HTTP trigger es literalmente "1 linea". Node + cron library + HTTP POST. La competencia real es **bundled cron** (Vercel, Railway, Upstash, Inngest). Standalone cron está muerto.

### 4.3. Gap de UX

1. Casi nulo. Los bundled cron tienen UX decente. Los standalone (Cronhub, EasyCron) tienen UX mala pero el mercado los abandonó por Vercel cron.
2. **Sub-nicho: cron + observability + UI-first para non-devs** (marketers que quieren "hacer X cada Lunes 9am") podría tener gap, pero eso ya lo cubren Zapier, Make, n8n.

### 4.4. Ranking oportunidad: **3/10**

**Veredicto: MUERTA.** Standalone cron es pre-consolidado. Bundled cron mató el standalone. No es juego para un UX designer solista.

---

## 5. Feature flags para equipos pequeños

### 5.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **LaunchDarkly** | Enterprise $$$ | ~$200M+ ARR, IPO track | 6/10 | Enterprise-focused, caro. |
| **PostHog feature flags** | Included con PostHog free/$$ | PostHog ~$40M ARR 2025 | 8/10 | Bundled, DX excelente. |
| **Statsig** | Free up to limits → enterprise | ~$50M+ ARR post Series B | 7/10 | Product analytics + flags. |
| **Flagsmith** | OSS + Cloud free-$45-200+ | Bootstrap, ~$5M ARR estimado | 7/10 | OSS sólido. |
| **Unleash** | OSS + Cloud $75-$1K+ | Bootstrap, ~$10M+ ARR | 7/10 | OSS sólido. Enterprise-ish. |
| **GrowthBook** | OSS + Cloud free-$$$ | YC W22, ~$3-5M ARR | 7/10 | A/B tests + flags. |
| **Vercel Edge Config / flags SDK** | Bundled Vercel | N/A bundled | 7/10 | Nuevo, bundled con Next. |
| **DevCycle** | Free-$$$ | Bootstrap | 6/10 | Enterprise-ish. |
| **Hypertune** | Open beta | Bootstrap | 8/10 | Type-safe flags for TS. Nicho premium. |

### 5.2. Gap de UX

PostHog, Statsig, Vercel Flags ya tienen UX excelente. Hypertune apunta al nicho type-safe TS. Los jugadores enterprise (LaunchDarkly) son feos pero dominan enterprise con sales team.

El gap que queda: **"feature flags para indie devs a $0-19/mo"** con DX Linear-level. Pero PostHog y Vercel Flags ya ocupan el free tier.

### 5.3. Ranking oportunidad: **3/10**

**Veredicto: SATURADA.** Demasiados incumbentes con UX buena. No es juego UX designer. Gap cerrado.

---

## 6. Search API (Algolia alternative con UX mejor)

### 6.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **Algolia** | $0.5/1K ops desde ~$500/mo real | ~$170M ARR 2024 | 7/10 | Rey enterprise. Caro. |
| **Meilisearch Cloud** | $30-$$$ | ~$10M ARR estimado, Seed+Series A | 8/10 | Rust + open-source, dev-first. |
| **Typesense Cloud** | $9-$$$ | Bootstrap, ~$3M ARR | 7/10 | OSS fuerte. |
| **Orama** | Free-$$ | Seed 2024 | 7/10 | Serverless search, nuevo. |
| **Searchkit** | OSS + cloud | Small | 6/10 | Elasticsearch wrapper. |
| **Pinecone / Weaviate / Qdrant** | Various $$ | Series B-C | 6-7/10 | Vector DBs, adyacente pero no "search API". |

### 6.2. ¿Commoditizable?

**Parcialmente.** Meilisearch y Typesense hicieron la infra OSS. Hostearla es fácil. El moat está en: brand, docs, SDKs, UI-as-a-service (search-UI libraries).

### 6.3. Gap de UX

Meilisearch tiene UX decente pero no "wow". Typesense similar. Un wrapper con god-tier UI + semantic search (hybrid con vectors) + templates de UI (autocomplete, facets, instant search) podría ganar en un nicho.

**Riesgo fuerte:** hybrid search (keyword + vector) es donde todos van ahora. Esto ya no es puro "boring primitive". Requiere ML pipeline.

### 6.4. Feasibility 12d

**Baja.** Search infra de calidad es 3-6 meses de trabajo. Wrapping Meilisearch + UI custom es posible pero se nota "wrapper". Para compete con Algolia en quality, no hay shortcut en 12d.

### 6.5. Ranking oportunidad: **4/10**

**Veredicto: VENTANA ESTRECHA.** Gap real en UX pero barrera técnica alta. No es juego de designer solo. Meilisearch ya captura ese mindshare.

---

## 7. Translation-as-a-service (DeepL API + UX)

### 7.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **DeepL API** | $5.49/mo starter + usage, Pro $25+/mo, Advanced $70+ | Quality de traducción gold standard. |
| **Google Translate API** | Pay-per-char | Masiva. |
| **OpenAI / Claude** | Pay-per-token | LLMs dominan ahora para traducción alta calidad. |
| **Lokalise** | $120-$$$/mo | i18n platform, enterprise. |
| **Crowdin** | $40-$$$/mo | i18n platform. |
| **Phrase** | Enterprise | i18n platform. |
| **Tolgee** | OSS + Cloud $0-$$ | Developer-focused, dev-first. |
| **Languine** | Nuevo 2024-2025, Seed | CLI i18n + AI. |
| **Replexica / Lingo.dev** | Nuevo 2024-2025 | Dev-first i18n con LLMs. |

### 7.2. Gap de UX

Lokalise/Crowdin son enterprise y tienen UX compleja. Pero Lingo.dev, Replexica, Tolgee ya están en el segmento dev-first con buen momentum 2024-2025. El gap "dev-first i18n con UX linda" está **parcialmente ocupado**.

**Sub-nicho abierto:** i18n específicamente para **Spanish LATAM variants** (es-EC, es-MX, es-AR, es-CO — traducción/localización con variantes regionales). Nadie lo cubre bien. Pero TAM niche.

### 7.3. Ranking oportunidad: **4/10**

**Veredicto: VENTANA CERRÁNDOSE.** Lingo.dev y Replexica ya tomaron el ángulo "AI i18n dev-first". El sub-nicho LATAM existe pero TAM modesto.

---

## 8. Form builder API (headless forms)

### 8.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **Typeform** | $25-$$$/mo | ~$150M ARR | 8/10 | Rey de forms UX-first. |
| **Tally** | Free + $29/mo → $89/mo | Bootstrap ~$5M+ ARR | 9/10 | Indie hacker darling. |
| **Formspree** | Free → $10-$35/mo | Bootstrap | 6/10 | Dev-first, simple. |
| **Basin** | $9-39/mo | Bootstrap | 6/10 | Dev-first forms. |
| **Getform** | $19-$$$/mo | Bootstrap | 6/10 | Dev-first. |
| **Feathery** | $79-$$$/mo | Seed | 7/10 | Enterprise forms. |
| **Forms.app / Jotform / Paperform** | $30-$$$/mo | Large | 6-7/10 | End-user forms. |
| **Fillout** | $0-$90/mo | Bootstrap ~$3M+ ARR | 8/10 | Airtable-integrated, modern. |

### 8.2. Gap de UX

Tally y Fillout ya ganaron el segmento "beautiful forms for PMs". Formspree/Basin ganaron el segmento "dev-first headless". El gap restante es más delgado.

**Sub-nicho posible:** forms con AI-inside (form que auto-genera de prompt, forms con logic tipo Zapier). Pero Typeform AI ya hizo esto.

### 8.3. Feasibility 12d

Alta técnicamente, pero el mercado está saturado de alternatives y el designer solista compite contra Tally (Dutch team Marie + Filip) que ya es la referencia.

### 8.4. Ranking oportunidad: **3/10**

**Veredicto: SATURADA.** Tally + Fillout ocupan el segmento. Gap pequeño, TAM compartido, difícil romper.

---

## 9. OTP / passwordless simple API

### 9.1. Incumbentes

| Producto | Pricing | ARR / funding | UX | Notas |
|---|---|---|---|---|
| **Clerk** | Free 10K MAU → $25/mo + $0.02 MAU → custom | Series B 2024, ~$30-50M ARR | 9/10 | Auth rey dev-first 2024-2026. |
| **Stytch** | $249+/mo realistic | Series B | 7/10 | B2B2C auth. |
| **Auth0** | $$$$ enterprise | $400M+ ARR (Okta) | 5/10 | Enterprise, pesado. |
| **Supabase Auth** | Free + bundled | Bundled | 7/10 | Bundled con Supabase. |
| **WorkOS** | Usage-based | Seed+Series A | 8/10 | Enterprise-SSO focus. |
| **Kinde** | Free 10K → $25+/mo | Bootstrap Series A | 8/10 | Australian, dev-first. |
| **Descope** | Free → $$$ | Series A | 7/10 | No-code auth flows. |
| **Firebase Auth** | Free → paid | Bundled GCP | 6/10 | Bundled. |
| **Twilio Verify** (OTP only) | $0.05 per verify | Twilio $4B+ | 5/10 | Just OTP API. |

### 9.2. Gap de UX

Clerk es 9/10 UX. Kinde 8/10. Descope 7/10. El segmento auth está **muy saturado** 2024-2026. LaunchDarkly-level incumbentes.

**Sub-nicho posible: "Twilio Verify pero con UX god-tier + multi-channel (SMS + WhatsApp + email + TOTP)" como primitiva API simple**, no full-stack auth. Ocuparía un slot entre Twilio Verify (API-only, feo) y Clerk (full-stack, overkill). Pero TAM es difícil porque la mayoría quiere full-stack auth, no puro OTP.

### 9.3. Ranking oportunidad: **3/10**

**Veredicto: SATURADA.** Clerk ganó. OTP-only es slot modesto. No es fit UX designer solista.

---

## 10. URL shortener API

### 10.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **Dub.co** | Free → $24/mo → $79/mo → $199/mo → enterprise | Steven Tey, ~$500K-1M ARR reportado 2024, OSS + Cloud | 10/10 | Ya ganó. God-tier UX. |
| **Short.io** | $15-$$$/mo | Bootstrap | 6/10 | Viejo. |
| **Rebrandly** | Free → $29-$$$/mo | Bootstrap | 7/10 | Enterprise-ish. |
| **Bitly** | $8-$$$/mo enterprise | ~$80M+ ARR | 5/10 | Legacy, expensive. |
| **T.ly** | $5-$$$/mo | Bootstrap | 6/10 | Indie. |
| **Kutt.it** | OSS free | GitHub 9K stars | 6/10 | OSS option. |

### 10.2. Veredicto: **Dub.co ya ganó.** Ranking oportunidad: **1/10**.

Dub es el "Resend de URL shortener" canonical. Steven Tey lo hizo con open-source + god-tier UX + dev-first distribution. Ventana cerrada definitivamente.

---

## 11. Invoice generation API + hosted invoice page

### 11.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Stripe Invoicing** | Incluido con Stripe (0.4-0.5% fee adicional) | Rey absoluto si ya usas Stripe. |
| **Invoiced** | $299+/mo enterprise AR | B2B enterprise. |
| **Chargebee / Recurly** | $$$$ enterprise subscription + invoicing | Not puro invoicing. |
| **Invoice Ninja** | OSS + Cloud $12-$$/mo | Bootstrap. |
| **Zoho Invoice** | Free + $$$/mo | Bundled con Zoho. |
| **Wave** | Free + payments fees | Bootstrap. |
| **Hiveage** | $16-49/mo | Bootstrap viejo. |
| **Sliderule / Subscript / Maxio** | $$$ enterprise | SaaS financial ops. |

### 11.2. Gap

1. Stripe Invoicing domina el uso embebido en apps (si ya usas Stripe Billing).
2. Gap real: **"invoicing API standalone para apps que no usan Stripe Billing"** (gusto del diseño, data residency, compliance local). Pero Stripe es tan omnipresente que el buyer default es "usa Stripe Invoicing".
3. Sub-nicho: **"Resend for invoices"** con beautiful hosted invoice page + API + PDF + webhooks. Esto cruza con §1 (PDF API).

### 11.3. Feasibility 12d

Media-alta. 80-120h. Pero es casi un superset del PDF API (§1) con semántica de invoice (line items, tax, currency). **Mejor como feature del PDF API que como producto standalone.**

### 11.4. Ranking oportunidad: **4/10** standalone, **7/10** como feature dentro de PDF API

**Veredicto: MEJOR COMO WEDGE del PDF API.** Standalone muy difícil contra Stripe Invoicing. Como template vertical del PDF API es natural fit.

---

## 12. Receipt/e-commerce email primitives (branded transactional)

### 12.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Resend + React Email** | Free → $20-$$$/mo | Los rey del segmento. |
| **Postmark** | $15+/mo | Focus transactional, UX decente. |
| **Loops** | $0-$$$/mo + usage | Transactional + marketing hybrid. |
| **Customer.io** | $$$ | Marketing automation. |
| **Sendgrid** | Twilio | Enterprise heavy. |
| **Mailchimp transactional (Mandrill)** | $$ | Legacy. |

### 12.2. Gap

Resend ya ganó transactional con React Email. Nadie va a desplazarlo en 12d. El gap sub-nicho: **"receipt-specific email + PDF combo as-a-service"** — branded receipts con template galería. Esto otra vez cruza con §1.

### 12.3. Ranking oportunidad: **2/10** standalone

**Veredicto: MUERTA standalone.** Resend ocupa transactional. Receipt as specific vertical es feature de un producto más grande (PDF API).

---

## 13. Image/video processing API (Cloudinary alternative)

### 13.1. Incumbentes

| Producto | Pricing | ARR | UX | Notas |
|---|---|---|---|---|
| **Cloudinary** | Free 25K → $99/mo → $$$$ | ~$250M+ ARR, IPO track | 6/10 | Rey feo enterprise. |
| **imgix** | $75-$$$/mo | ~$30M+ ARR | 6/10 | Premium, dev-first-ish. |
| **Bunny.net** | Pay-per-use super cheap | ~$20M+ ARR | 7/10 | CDN + image ops. |
| **Uploadcare** | $30-$$$/mo | Bootstrap/Seed | 7/10 | Upload + transform. |
| **UploadThing** | Free → $10-$$$/mo | Theo/T3, YC-ish | 9/10 | Ganó el slot "dev-first upload + image for Next devs". |
| **ImageKit** | Free → $99-$$$/mo | Bootstrap | 7/10 | Good DX. |
| **Tigris** | Pay-per-use | Seed 2024 | 8/10 | S3 + image transform. |
| **Transloadit** | Pay-per-use | Bootstrap | 5/10 | Enterprise video/image. |
| **Bannerbear** | Ver §1 | Bootstrap | 8/10 | Generative images. |

### 13.2. ¿Commoditizable?

Sí. Sharp (Node), ffmpeg, ImageMagick, libvips son OSS maduros. CDN via Bunny + transformations custom.

### 13.3. Gap de UX

UploadThing ganó "dev-first image upload for Next.js devs" con UX 9/10. Cloudinary es feo pero incumbente. El gap: **"video processing (not image) con UX dev-first"** — ffmpeg-as-a-service con god-tier UX. Nadie domina esto todavía (Mux.com es enterprise streaming, no processing primitive).

**Sub-nicho específico:** OG image generation as-a-service. Vercel OG ya comió parte. Pero standalone API para "OG images for any platform" todavía hay gap (Bannerbear es la referencia).

### 13.4. Feasibility 12d

Baja para pelear con Cloudinary/Bunny. Media para nicho OG + video-transform-simple. Pero requiere infra de compute (ffmpeg es heavy).

### 13.5. Ranking oportunidad: **5/10**

**Veredicto: VENTANA ESTRECHA.** Demasiados incumbentes. UploadThing + Bunny + Cloudinary. Gap video existe pero barrera técnica alta.

---

## 14. Audit log as-a-service

### 14.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **WorkOS Audit Logs** | Usage-based | Enterprise-focused. |
| **Retool Audit** | Bundled Retool | Bundled. |
| **Trunc (audit log)** | Emerging | Seed. |
| **DataDog / Axiom** | Enterprise | Logs general. |

### 14.2. Gap

Nicho real pero **mercado B2B/enterprise**. Buyer es security officer, no dev. No es juego UX designer solo.

**Sub-nicho posible:** "Audit log as-a-service for SMB SaaS that needs SOC2" — ticket $99-499/mo. Pero ciclo B2B de 3-6 meses.

### 14.3. Ranking oportunidad: **4/10**

**Veredicto: VENTANA NICHE pero ciclo B2B incompatible con solo founder.**

---

## 15. Real-time primitives (pub/sub, presence, cursors)

### 15.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Pusher** | $49-$$$ | Legacy pero vivo. |
| **Ably** | $$-$$$ | Enterprise, ~$30M+ ARR. |
| **Supabase Realtime** | Bundled | Bundled. |
| **Liveblocks** | Free-$$$ | Series A 2024, ~$10M ARR | 9/10 UX. Collab cursors/multiplayer. |
| **PartyKit** | Free-$$/mo | Acquired by Cloudflare 2024. |
| **Hocuspocus / Yjs** | OSS | OSS realtime collab. |
| **Cloudflare Durable Objects** | Pay-per-use | Bundled CF. |

### 15.2. Gap

Liveblocks ganó "realtime collab primitive" con UX 9/10. PartyKit entró y CF adquirió. Supabase Realtime ocupa bundled. Ably/Pusher enterprise.

Gap nuevo: **presence + "Figma-level multiplayer" pero más sencillo API.** Liveblocks lo cubre bien. Difícil romper.

### 15.3. Ranking oportunidad: **3/10**

**Veredicto: SATURADA.** Liveblocks + PartyKit + Supabase. Gap cerrado.

---

## 16. Background jobs UI-first (Inngest, Trigger.dev, Hatchet)

### 16.1. Incumbentes

| Producto | Pricing | ARR / funding | Notas |
|---|---|---|---|
| **Inngest** | Free-$50-300-$$$ | Series A 2024, ~$15M, ~$5-15M ARR estimado | Durable execution, god-tier DX. |
| **Trigger.dev** | Free-$100-$$$ | YC + Seed, ~$5-10M ARR | v3 con workflows. |
| **Hatchet** | OSS + Cloud $$ | YC S24 | Task orchestration. |
| **Temporal** | Cloud $200+/mo | Series B, enterprise | Enterprise-heavy. |
| **Defer / Zeplo / Hookdeck Workflows** | $$ | Various small | Nicho. |
| **Windmill** | OSS + Cloud $0-$$ | Bootstrap | All-in-one workflow OSS. |
| **BullMQ** | OSS | Node queue library | N/A library. |

### 16.2. Análisis

Mercado MUY caliente 2024-2026. Trigger.dev + Inngest + Hatchet compitiendo agresivamente. Saturación visible. Barrera técnica ALTÍSIMA (durable execution + distributed systems + compensation + retries + idempotency).

**No es juego para UX designer solista.** Los founders de Inngest/Trigger son ex-infra engineers seniors. El moat es técnico, no de diseño.

### 16.3. Ranking oportunidad: **2/10**

**Veredicto: SATURADA + BARRERA TÉCNICA ALTA.** Pasa.

---

## 17. Documentation hosting (Mintlify, ReadMe, GitBook alternatives)

### 17.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Mintlify** | Free → $150-$550+/mo → enterprise | YC, ~$10M+ ARR 2024-2025 | 10/10. Rey dev docs. |
| **ReadMe** | $99-$399-$$$/mo | ~$50M+ ARR | Legacy enterprise. |
| **GitBook** | Free → $6-16-$$$/mo | ~$30M+ ARR | Docs + internal wikis. |
| **Docusaurus** | OSS (Meta) | OSS standard. |
| **VitePress / Nextra** | OSS | OSS. |
| **Docs.page** | Free Invertase | OSS + hosted. |
| **Fumadocs** | OSS | Nuevo, React/Next specialist. |

### 17.2. Análisis

Mintlify domina el segmento premium. El playbook exacto del patrón Resend. No hay ventana aquí.

Sub-nicho posible: **"changelog as docs" (dedicated changelog product)** — ver §18.

### 17.3. Ranking oportunidad: **2/10**

**Veredicto: SATURADA. Mintlify ya ganó.**

---

## 18. Changelog-as-a-service (sorpresa potencial)

### 18.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Canny changelog** | Bundled Canny $79-$$$/mo | Feedback + changelog. |
| **Beamer** | $59-$$$/mo | Changelog in-app. |
| **LaunchNotes** | $29-$$$/mo | Changelog-focused. |
| **Changelogfy** | $29-$$$/mo | Bootstrap. |
| **Headway** | $29-$$$/mo | Bootstrap. |
| **Featurebase / Upvoty** | $$/mo | Feedback-first, changelog secundario. |
| **Mintlify changelog** | Bundled | Mintlify has changelog pages. |

### 18.2. Gap

Mercado "changelog público + in-app widget" está fragmentado pero nadie domina con god-tier UX. LaunchNotes es el más moderno pero UX 7/10.

**Potencial sub-nicho:** "Changelog + AI-generated release notes from PR commits + beautiful public page + in-app widget" con DX dev-first. Nadie combina todo eso bien en 2026.

### 18.3. Feasibility 12d

**Alta.** 70-90h. Stack: Next + Supabase + GitHub webhook parser + Claude API para generar release notes + public page templates + embed widget.

### 18.4. Distribución

HN Show, PH, Twitter dev. Historia: "Claude writes your changelog from your PRs".

### 18.5. Ranking oportunidad: **7/10** — **SORPRESA**

**Veredicto: GAP ABIERTO MEDIANO.** No hay winner canonical. UX gap real. Feasibility alta. Pero TAM es modesto (changelog es nice-to-have, no must-have) — techo ARR ~$500K-1.5M en 24m.

---

## 19. SMS / WhatsApp API simple wrapper

### 19.1. Incumbentes

| Producto | Pricing | Notas |
|---|---|---|
| **Twilio** | Usage-based, complex | Dominante, UX 4/10 (odiado). |
| **MessageBird / Bird** | Usage-based | Enterprise. |
| **Infobip** | Enterprise | Enterprise. |
| **Plivo** | Usage-based | Cheaper Twilio alt. |
| **Vonage** | Usage-based | Enterprise. |
| **Telnyx** | Usage-based | Dev-first cheaper. |
| **WhatsApp Business API (Meta direct)** | Complex | Un horror operativo. |
| **Wati / Gallabox / AiSensy** (WhatsApp specific) | $$-$$$ | Enterprise-WhatsApp. |
| **Sendblue** (iMessage wrapper) | $$/mo | Nicho, YC. |

### 19.2. Análisis

Gap GIGANTE en "Twilio con UX de 2024" pero **barreras regulatorias y de compliance masivas**: 
- A2P 10DLC registration USA
- SMS spam compliance por país
- WhatsApp Business Solution Provider (BSP) status con Meta (requiere empresa, revenue minimum, approval)
- Costo variable por SMS/mensaje ($0.005-0.08) que commoditiza margen.

**No es juego para UX designer solista en 12d.** Se requiere BSP status Meta (3-9 meses), compliance USA (10DLC), etc.

### 19.3. Ranking oportunidad: **3/10** (barrera operativa, no técnica)

**Veredicto: VENTANA PERO NO PARA SOLO FOUNDER.** Requiere compliance + partnerships regulados.

---

## 20. AI-powered primitives (moderation, classification, summarization, titling)

### 20.1. Incumbentes y estado

| Producto | Pricing | Notas |
|---|---|---|
| **OpenAI Moderation API** | Free | Commodity baseline. |
| **Anthropic Claude moderation** | Pay-per-token | Commodity baseline. |
| **Perspective API (Google)** | Free | Text moderation. |
| **Hive AI** | Enterprise | Image/video moderation. |
| **Azure Content Safety** | Usage | Enterprise. |
| **Sightengine** | $29-$$$/mo | Image moderation. |
| **Unstructured.io** | Open-source + API | Document extraction. |
| **LlamaParse** | $-$$ | Document parsing. |
| **Reducto** | $-$$ | Document AI parsing, YC. |
| **Voxel51 / Roboflow** | $$$ | CV-specific. |
| **Langfuse / Langsmith** | OSS + $$ | LLM observability. |

### 20.2. Análisis de sub-nichos abiertos

1. **AI moderation for community SaaS** (Discord alt, forums, comments): OpenAI Moderation es free y suficiente para la mayoría. Gap pequeño.
2. **AI classification primitive** ("give me a label from these 10 options"): commoditizado 100% (Claude Haiku, GPT-4o-mini). Ya no es gap.
3. **AI summarization API** ("summarize this document/transcript"): commoditizado. Cada stack lo hace.
4. **AI titling/SEO metadata primitive**: muchos productos lo tienen como feature (SEObotAI, Clearscope). Standalone débil.
5. **AI tagging primitive** (structured extraction from text to JSON): commoditizado con structured output de OpenAI/Anthropic.
6. **AI eval / prompt management as a service** (Langfuse, PromptLayer, Helicone): mercado ya poblado. Saturado 2025-2026.
7. **AI "document understanding" primitive** (OCR + layout + semantic extraction) — Reducto, LlamaParse, Unstructured ya lo cubren. Mercado hot pero consolidado en 2024-2025.
8. **AI transcription as-a-service** (Whisper + speaker diarization + summarization) — AssemblyAI, Deepgram, Whisper direct. Commoditizado.
9. **SORPRESA POSIBLE: "AI receipt/invoice extraction" API with god-tier UX** para accounting automations. Hay jugadores (Mindee, Rossum, Docsumo) pero UX es enterprise.
10. **SORPRESA POSIBLE: "AI-powered content policy enforcer" para marketplaces/social con templates de policy** (regex-like para LLM). Nadie lo hace bien.

### 20.3. Feasibility 12d

Alta si es wrapper con UX linda. Baja si hay que competir con infra ML propia.

### 20.4. Ranking oportunidad: **5/10 promedio, 7/10 en sub-nichos específicos (receipt extraction, content policy)**

**Veredicto: GAP en sub-nichos + commodity riesgo** — las LLMs hacen muchos de estos directamente y nadie pide un wrapper. Pero UI/UX layer tiene oportunidad vertical.

---

## 21. Tabla consolidada — las 20 primitivas scored

Score compuesto 1-10 (más alto = mejor oportunidad para el cliente):

| # | Primitiva | Commodit. | Gap UX | Feas. 12d | ARR 24m | Sat. inv. | Distrib. | Pricing | Moat | Fit UX designer | **Score** | Veredicto |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|---|
| 1 | **PDF API (React-PDF hosted)** | 10 | 9 | 8 | 9 | 7 | 9 | 9 | 7 | 10 | **8.6** | GAP ABIERTO |
| 2 | Webhooks infra | 5 | 5 | 4 | 7 | 3 | 7 | 7 | 5 | 4 | 5.0 | VENTANA CERRADA |
| 3 | Status pages | 9 | 5 | 9 | 5 | 3 | 7 | 6 | 4 | 8 | 6.0 | VENTANA ESTRECHA |
| 4 | Cron-as-a-service | 10 | 3 | 9 | 3 | 2 | 5 | 4 | 2 | 5 | 4.1 | MUERTA |
| 5 | Feature flags SMB | 7 | 4 | 7 | 5 | 3 | 6 | 6 | 4 | 6 | 5.1 | SATURADA |
| 6 | Search API | 7 | 6 | 3 | 7 | 4 | 6 | 7 | 5 | 5 | 5.4 | V. ESTRECHA |
| 7 | Translation/i18n API | 7 | 5 | 5 | 5 | 4 | 6 | 6 | 4 | 6 | 5.2 | VENTANA CERRÁNDOSE |
| 8 | Form builder API | 9 | 3 | 7 | 6 | 2 | 7 | 6 | 3 | 7 | 5.4 | SATURADA |
| 9 | OTP / passwordless | 7 | 3 | 6 | 6 | 2 | 7 | 6 | 3 | 6 | 5.0 | SATURADA |
| 10 | URL shortener | 10 | 1 | 9 | 3 | 1 | 6 | 4 | 1 | 6 | 3.9 | MUERTA |
| 11 | Invoice API | 8 | 6 | 7 | 5 | 3 | 6 | 7 | 4 | 7 | 5.8 | WEDGE del #1 |
| 12 | Receipt/ecomm emails | 3 | 2 | 7 | 3 | 1 | 5 | 5 | 2 | 4 | 3.5 | MUERTA |
| 13 | Image/video processing | 7 | 5 | 4 | 7 | 3 | 6 | 7 | 5 | 6 | 5.4 | V. ESTRECHA |
| 14 | Audit log SMB | 8 | 6 | 6 | 5 | 5 | 4 | 6 | 6 | 5 | 5.5 | NICHE B2B |
| 15 | Realtime primitives | 6 | 4 | 3 | 6 | 2 | 6 | 6 | 4 | 5 | 4.7 | SATURADA |
| 16 | BG jobs UI-first | 4 | 4 | 2 | 8 | 2 | 6 | 7 | 6 | 3 | 4.6 | BARRERA ALTA |
| 17 | Docs hosting | 8 | 3 | 6 | 6 | 2 | 7 | 6 | 3 | 8 | 5.4 | SATURADA |
| 18 | **Changelog-as-a-service** | 9 | 7 | 9 | 5 | 6 | 7 | 6 | 5 | 9 | **6.9** | SORPRESA |
| 19 | SMS/WhatsApp wrapper | 5 | 8 | 2 | 8 | 4 | 6 | 6 | 5 | 5 | 5.4 | BARRERA REG. |
| 20 | AI primitives (niche) | 7 | 6 | 7 | 6 | 4 | 7 | 6 | 4 | 7 | 6.0 | SUB-NICHOS |

### 21.1. Top 5 consolidado

1. **PDF generation API (React Email for PDFs)** — **8.6**. Gap gigante, feasibility alta, fit UX designer 10/10. El candidato más claro.
2. **Changelog-as-a-service** — **6.9**. Sorpresa. Mercado fragmentado, UX gap real, feasibility alta.
3. **Status pages** — **6.0**. Instatus ya lo hizo muy bien pero todavía quedan sub-nichos (AI API status, design-customization deep).
4. **AI primitives en sub-nicho específico** — **6.0**. Receipt/invoice extraction AI API con UX beautiful, o "content policy API" para marketplaces.
5. **Invoice API standalone** — **5.8** (o mejor como wedge del #1). Sub-vertical del PDF API con semántica specific de invoicing + hosted invoice page.

**Sub-podio:**
- Audit log SMB (5.5) — niche pero B2B
- Image/video processing (5.4) — ventana estrecha
- Search API (5.4) — barrera técnica
- Form builder (5.4) — saturado
- SMS/WhatsApp (5.4) — barrera regulatoria

---

## 22. Deep dive del #1: PDF generation API (React Email for PDFs)

Dado que esta primitiva obtuvo el mejor score, merece deep dive adicional con lente de competir contra el Top 3 de Vuelta 1.

### 22.1. Posicionamiento diferenciado

**Nombre tentativo:** "Letterpress", "Pagely", "PrintKit", "Render", "DocKit", "PDFCraft", "Paperplane", "Roll". Elegir uno que combine feel premium + DX + memorable. Naming es parte crítica del playbook Resend.

**Copy de landing tipo Resend:**
> "PDFs built with React. Styled with Tailwind. Previewed live. Rendered in milliseconds."
> 
> "Stop wrestling with Chromium, CSS page-break rules, and enterprise billing. Write components, deploy API, ship PDFs."

**Tagline:** "The React way to build PDFs."

### 22.2. Diferenciadores clave de producto

1. **React PDF Components library OSS** (Tailwind-native): el hook Resend-style. GitHub stars + adoption pagada por Cloud API. Templates como `<Invoice>`, `<Receipt>`, `<Contract>`, `<Report>`, `<Ticket>` con variants.
2. **Preview live tipo React Email** (hot reload local + hosted preview). Nadie en PDF lo tiene bien.
3. **Template gallery premium curada por un designer** (Danilo). 30+ templates hermosas con un designer de brand. Esto es el killer moat de UX.
4. **Console dashboard UX Linear-level.** Tables con filters, search, logs of renders, webhooks, usage metering, team seats. Hoy todos los competidores tienen consolas admin-panel feas.
5. **Dev-first SDK:** TS primero, Python segundo, Go tercero. SDK usage: `pdf.render({ template: 'invoice', data: {...} })`. Compatibilidad Node/Deno/Bun.
6. **Edge-ready runtime:** Cloudflare Workers o Vercel Edge con Chromium-less rendering (via Typst, WeasyPrint, o ReactPDF puro Node library — no browser). Diferenciador DX real.
7. **Fair pricing:** $19/500, $49/5K, $149/25K. Half de Bannerbear.

### 22.3. GTM 45-90 días

- **Día 0:** GitHub repo público con react-pdf-components. Docs hermosos (Mintlify).
- **Día 1-7:** HN Show "I built React Email, but for PDFs" con demo video 60s (componente → PDF hermoso).
- **Día 1-14:** Twitter thread del playbook: "How we built [product] in 12 days with Claude Code" + showcase de templates.
- **Día 14-30:** Product Hunt launch categoría "Developer Tools".
- **Día 30-60:** Reach out a dev YouTubers (Theo Browne, Jack Herrington, Lee Robinson, Josh tried coding) para reviews (some paid $200-500, some organic).
- **Día 60-90:** Content SEO "how to generate PDF from HTML in Node", "React PDF tutorial", "best puppeteer alternative". Mintlify blog.
- **Canal secundario:** listings en awesome-lists (awesome-react, awesome-nodejs, awesome-api).

### 22.4. Upside ARR 24 meses

- **Base (conservative):** 200 clientes pagantes promedio $49 = $9.8K MRR = $117K ARR en 12m. Con expansion: $20-30K MRR = $240-360K ARR en 24m.
- **Upside (realista):** 500-1,000 clientes con tier mix $29-199 promedio $80 = $40-80K MRR = $480K-960K ARR en 24m.
- **Upside agresivo:** 2K+ clientes con viral HN + YouTube reviews + template gallery que se vuelve referencia = $100-150K MRR = $1.2-1.8M ARR en 24m. Benchmark: Bannerbear ~$500K ARR con peor posicionamiento, PDFMonkey ~$1M con UX decente.
- **Exit thesis:** adquirible por Vercel (add to Vercel PDF), por Supabase (Edge function PDF), por Stripe (complemento invoicing), o por un consolidador developer tools en año 3-4 por $5-20M.

### 22.5. Riesgos

- **Bannerbear responde.** Jon Yongfook es hands-on. Podría copiar el ángulo React-components en 2-3 meses. Mitigación: velocidad de ejecución + brand de designer superior.
- **Vercel o Supabase bundlea.** Vercel podría lanzar `@vercel/pdf` bundled. Mitigación: 12-18 meses de ventaja + standalone SaaS sigue siendo opción para multi-stack (no solo Next devs).
- **Chromium cost spike.** Si usage crece rápido, infra $ sube. Mitigación: pricing con usage-based cap + upsell Scale/Enterprise.
- **Migración a React-PDF puro (no Chromium).** React-PDF (Diego Muracciole library) es mucho más eficiente pero menos flexible CSS. Trade-off: v1 Chromium-based, v2 Typst/WeasyPrint/ReactPDF-pure para alta performance.
- **Template quality:** el diseño de las 30+ templates es el killer moat. Si Danilo no produce templates excelentes, el moat se evapora. Alto on-owner.

---

## 23. Comparación explícita con el Top 3 de Vuelta 1

Aquí está el ejercicio crítico: ¿alguna primitiva del Top 5 de Vuelta 2 merece desplazar al Top 3 final?

### 23.1. Tabla comparativa estricta

| Dimensión | Top 3 V1 #1 LOPDP DPO-aaS | Top 3 V1 #2 Shopify→SRI | Top 3 V1 #3 Radar SRI | **V2-iter14 #1 PDF API** | **V2-iter14 #2 Changelog** |
|---|---|---|---|---|---|
| **Geografía** | EC (sector salud, financiero, edu) | LATAM expandible | EC (contadores) | **Global USD día 1** | **Global USD día 1** |
| **Ticket** | $499-1,499/mo | $29-199/mo | $9/empresa | $19-399/mo | $19-99/mo |
| **Buyer** | DPO (profesional B2B) | E-commerce owner | Contador CPA | Developer indie/SMB | PM / dev of SaaS |
| **Ciclo venta** | 45-90d | 14-45d | 3-14d | 1-7d (self-serve) | 1-7d (self-serve) |
| **Moneda operación** | USD pero buyer local | USD/LATAM currencies | USD | **100% USD global** | **100% USD global** |
| **Feasibility 12d** | 9/10 (pure code) | 7/10 (XAdES dep.) | 8/10 (API Alegra) | **8/10 (Chromium serverless)** | **9/10 (simple stack)** |
| **ARR 12m base / upside** | $500K / $2.2M | $100K / $1.8M | $325K / $3.6M | $120K / $960K | $60K / $400K |
| **ARR 24m agresivo** | $2-4M | $2-4M LATAM | $3-5M | **$1.2-1.8M** | $400K-1M |
| **Moat** | Content legal + red DPOs + distribución local | App Store ranking + LATAM footprint | Distribución owned contadores | **Brand designer + template gallery + OSS** | **First-mover en gap UX** |
| **Ventana competitiva** | 18-24m (Vanta) | 6-12m (Synder) | 9-12m (Siigo) | **12-18m (Bannerbear/PDFMonkey responder)** | 12-18m |
| **Distribución probada** | Partnerships jurídicos + LinkedIn DPOs | Shopify App Store + contadores | Grupos FB contadores | **HN + Twitter + PH + YouTube + Mintlify** | HN + PH + Twitter |
| **Fit UX designer** | 6/10 (legal knowledge gate) | 7/10 (Shopify std UX) | 5/10 (contador domain) | **10/10** | **9/10** |
| **Runway resilience (ciclo corto?)** | Malo (45-90d) | Bueno (14-45d) | **Excelente (3-14d)** | **Excelente (1-7d)** | **Excelente (1-7d)** |
| **Dependencia humana externa** | Abogado LOPDP + DPOs contractors | Partnerships contadores | Partnerships contadores + Siigo | **Ninguna** | **Ninguna** |
| **Exit thesis** | Acquirer: Vanta/Drata/OneTrust $10-30M | Acquirer: Synder/Siigo $5-15M | Acquirer: Siigo/Alegra $3-10M | **Vercel/Supabase/Stripe $5-20M** | Canny/Linear $2-8M |

### 23.2. Análisis dimensión a dimensión

**ARR potential 24m:** 
- LOPDP: $2-4M (mejor entre V1). 
- Radar SRI: $3-5M upside (pero más volátil). 
- PDF API: $1.2-1.8M (realista), $2M+ upside agresivo. 
- V1 gana en upside puro.

**Feasibility 12d:** 
- LOPDP: 9 (pure code + 1 bloqueador humano resoluble). 
- PDF API: 8 (riesgo Chromium serverless). 
- Tied quasi.

**Moat defendible:** 
- LOPDP: moat local (content legal + DPOs + partnerships). **Muy fuerte.** 
- PDF API: moat de brand + template gallery + OSS. **Moderado.** 
- V1 gana.

**Fit UX designer:** 
- PDF API: **10/10**. 
- LOPDP: 6/10 (requiere dominar dominio legal que no es diseño). 
- **V2 gana decisivamente.**

**Runway resilience (si runway del cliente es corto):** 
- PDF API: 1-7d al primer dollar, viral posibilidad HN. 
- Radar SRI: 3-14d via grupos FB. 
- LOPDP: 45-90d. 
- **V2 gana para runway corto.**

**Dependencia humana externa:** 
- PDF API: 0 dependencies. 
- LOPDP: abogado + DPOs. 
- Shopify→SRI: contadores + Uanataca. 
- Radar SRI: Siigo + contadores. 
- **V2 gana decisivamente.**

**Geografía/moneda:** 
- PDF API: 100% USD global día 1. 
- LOPDP: EC first (USD ticket pero buyer local, riesgo crisis cambiaria reducido porque EC es dolarizado, aceptable). 
- Radar SRI: solo EC. 
- **V2 gana.**

### 23.3. Matriz ARR-potential × Feasibility × Moat (0-100 cada uno)

- **LOPDP:** ARR 80 × Feas 85 × Moat 80 = **544K** (unidades arbitrarias comparativas).
- **Shopify→SRI:** ARR 65 × Feas 70 × Moat 55 = **250K**.
- **Radar SRI:** ARR 75 × Feas 85 × Moat 60 = **382K**.
- **PDF API:** ARR 60 × Feas 75 × Moat 55 = **247K**.
- **Changelog:** ARR 35 × Feas 85 × Moat 45 = **134K**.

**LOPDP sigue siendo #1 cuantitativamente por ARR y moat.**

PDF API empata con Shopify→SRI. Queda abajo de LOPDP y Radar SRI.

### 23.4. ¿PDF API debería desplazar al #3 Radar SRI?

**Argumentos a favor del desplazamiento:**
1. PDF API tiene 0 dependencias humanas vs Radar SRI tiene 2 (Siigo + contadores).
2. PDF API es 100% USD global vs Radar SRI solo EC (techo TAM).
3. PDF API es perfect fit UX designer (10/10) vs Radar SRI 5/10.
4. Distribución HN/Twitter/PH es repetible globalmente; distribución FB grupos contadores EC es menos escalable.
5. Moneda de operación estable global USD: si el cliente busca global day 1 (explicitamente lo es según briefing), PDF API es el más limpio.

**Argumentos en contra:**
1. ARR potential 24m cuantitativo: Radar SRI puede llegar a $3-5M upside (contadores × empresas × $9), PDF API realista $1.2-1.8M.
2. Radar SRI tiene moat de distribución local que Siigo no puede replicar; PDF API compite directamente contra Bannerbear/PDFMonkey/DocRaptor (más jugadores).
3. Radar SRI tiene ciclo venta 3-14d (similar al PDF API) pero ticket modelo consolidado (per-empresa predecible).
4. Cliente viene de EC + conocimiento local = ventaja competitiva en Radar SRI que no tiene en PDF API global.
5. Saturación inversa: Radar SRI tiene 4/10 (poco saturado sub-nicho EC); PDF API tiene 7/10 (menos saturado que la mayoría pero con competidores visibles).

### 23.5. Veredicto final de esta iteración

**Análisis split decision.** Los argumentos están muy balanceados. La decisión depende de un criterio que no es evaluable en iter-14 aisladamente:

- **Si el runway del cliente es corto (< 3m)** → PDF API gana decisivamente (0 dependencias, viral upside HN, USD day 1, 1-7d time to first dollar).
- **Si el runway del cliente es mediano-largo (6+m)** → Radar SRI gana por upside ARR + moat local + conocimiento del cliente.
- **Si el cliente prioriza fit UX designer puro** (el briefing dice "fuerte en diseño") → PDF API gana claramente.
- **Si el cliente prioriza uso del dominio EC que ya conoce** → Radar SRI.

**Recomendación explícita para Vuelta 2:** 
- Mantener el Top 3 V1 como shortlist primario (LOPDP #1, Shopify #2, Radar SRI #3) porque son más defendibles en score compuesto ARR × Moat.
- **PROMOVER PDF API al lugar de #4 overall como "hedge global USD day-1"** — se mantiene como opción prioritaria si al responder la pregunta incómoda de §8 del master V1 el runway resulta ser corto o el cliente decide priorizar fit UX designer + moneda global.
- En la práctica, **esta primitiva merece entrar al Top 3 FINAL de Vuelta 2** si alguno de los siguientes cambios de contexto se confirma:
  - Runway del cliente < 3 meses.
  - El cliente prefiere operar 100% global USD desde día 1 sin ningún anchor EC.
  - El cliente no quiere depender de abogados LOPDP ni contadores (dependencias humanas).
  - El cliente valora "fit UX designer puro" sobre "moat regulatorio local".

Esas condiciones son plausibles y merecen ser verificadas en iter-15+.

---

## 24. La primitiva muerta que V1 NO marcó

Revisando V1 master doc: V1 ya marcó muerta "Inbound Email API" correctamente (Resend ya lanzó). Pero al revisar el texto completo de iter-01 §2.14 y las 15 primitivas allí listadas, **V1 NO revisó específicamente y dejó implícitamente vivas** las siguientes que esta iteración confirma muertas:

**Primitiva muerta oculta en V1: "OTP / passwordless API simple" (slot §2 iter-01 implicado en candidatos Resend-pattern).**

iter-01 §2 listó "realtime primitives" y "OTP/passwordless" como candidatos Resend-pattern. V1 nunca re-evaluó OTP explícitamente en las 9 iteraciones (no apareció en la matriz de 13 candidatos). Esta iteración confirma: **Clerk ganó decisivamente el segmento auth dev-first 2023-2026** (Series B, ~$30-50M ARR, UX 9/10, pricing dev-friendly). Kinde segundo con UX 8/10. El gap "OTP-only con UX god-tier" es slot modesto no atractivo para un designer solista.

**URL shortener API** también está implícitamente muerta. V1 tampoco lo evaluó en la matriz; iter-01 §2.9 lo dejó como candidato. Esta iter confirma: **Dub.co ganó decisivamente** con god-tier UX + OSS + dev-first distribution. Ventana cerrada 2024.

---

## 25. Sorpresas — primitivas que intuición dice saturadas pero gap sigue abierto

### 25.1. Sorpresa #1: **Changelog-as-a-service**

Score 6.9/10. Intuición: "changelog es aburrido, Canny + Beamer + LaunchNotes ya lo cubren". Realidad: ninguno tiene god-tier UX y ninguno combina "AI-generated release notes from PR commits + beautiful public page + in-app widget + embed SDK + webhook API" bien. Feasibility 12d alta (70-90h). Distribución dev-first probada. TAM techo modesto ($400K-1M ARR 24m) pero es ejecutable solo.

**Por qué es sorpresa:** está enterrado bajo "herramientas de feedback" (Canny, Featurebase) y "launch announcements" (Beamer, Headway). Nadie lo ha posicionado como "Mintlify for changelogs" con la misma coherencia de diseño. Un designer que ejecute esto puede tomar el slot.

**Relevancia para el cliente:** fit UX designer 9/10, distribución dev-first conocida (HN + PH + Twitter), USD global, 0 dependencias humanas. Si el cliente quiere un "wedge más pequeño y seguro" que PDF API, este es el candidato claro.

### 25.2. Sorpresa #2: **AI receipt/invoice extraction API con UX god-tier**

Score estimado 7/10 (dentro del slot §20 "AI primitives sub-nichos"). Intuición: "Mindee, Rossum, Docsumo, LlamaParse, Unstructured ya lo cubren". Realidad: todos tienen UX enterprise o dev-raw. Ninguno es "Stripe Atlas-level UX" para el caso uso "recibe imagen/PDF de recibo → devuelve JSON estructurado con vendor, date, line items, tax, total" con SDK TS hermoso + dashboard de logs.

Uber-enterprises (Mindee API se integra en Ramp, Navan, Rippling pero con UX enterprise). Hay espacio claro para un "Resend for receipt extraction API" con pricing transparente ($19-299/mo), docs hermosos, SDK beautiful, dashboard Linear-level.

**Por qué es sorpresa:** el mercado de "document extraction AI" parece saturado pero todos están en segment enterprise. El segmento dev-indie-SMB está vacío. Primer jugador con god-tier UX gana 6-12 meses.

**Riesgo:** precision de extracción requiere fine-tuning models; wrapping GPT-4 Vision directo puede no ser suficiente para calidad enterprise. Pero para MVP dev-indie es suficiente.

**Feasibility 12d:** media (80-100h). Stack: Supabase + Claude Vision API / GPT-4 Vision + schema validation + dashboard + SDK.

### 25.3. Sorpresa "mini": **Status pages para AI APIs específicamente**

Dentro del slot §3 status pages, el sub-nicho "status page tuned para AI APIs" (mostrando latencia p99 por modelo, token throughput, rate limit headroom, cost per request tracking) está vacío. TAM modesto pero específico. AI startups lanzando APIs internas/externas en 2025-2026 necesitan esto y hoy usan Instatus genérico.

No top 5 pero vale mencionar como wedge posible.

---

## 26. Cross-over findings: combinaciones prometedoras

Una observación que emerge del análisis: **PDF API + Invoice API + Changelog-as-a-service podrían ser el mismo producto en fases**.

Fase 1 (12 días): PDF API con React-PDF components. 5 templates iniciales (invoice, receipt, contract, report, ticket).
Fase 2 (mes 2-3): invoice API (superset del template invoice + hosted invoice page + webhook para pagos).
Fase 3 (mes 4-6): changelog-as-a-service (reutiliza React-PDF components para "public release notes PDFs" + widget embed).

Esto crea un moat horizontal de "React-based document generation platform" vs competir en 3 verticales separados. Pero empieza como un wedge claro (PDF API) y expande.

Nombre umbrella potencial: **"Render"**, **"Paperplane"**, **"Dispatch"**. Design-led brand.

---

## 27. Recomendación final de iter-14

### 27.1. Top 5 primitivas patrón Resend (ordenadas)

1. **PDF generation API (React Email for PDFs)** — score 8.6. Gap gigante, feasibility alta, fit UX designer 10/10, USD global día 1, 0 dependencias humanas.
2. **Changelog-as-a-service** — score 6.9. Sorpresa. Mercado fragmentado, UX gap real, feasibility muy alta, TAM modesto pero ejecutable solo.
3. **Status pages (con wedge AI APIs vertical)** — score 6.0. Instatus dominó genérico, sub-nicho AI APIs todavía vacío.
4. **AI primitives sub-nichos (receipt extraction, content policy API)** — score ~6-7 en sub-nichos específicos.
5. **Invoice API standalone o como feature del PDF API** — score 5.8 standalone, 7/10 como wedge del #1.

### 27.2. Muerta oculta en V1 (no marcada explícitamente)

- **OTP / passwordless API simple.** iter-01 §2 lo listó como candidato Resend-pattern pero V1 nunca lo evaluó en la matriz. Clerk ganó el segmento decisivamente. Ventana cerrada.
- (Bonus: URL shortener API también estaba implícitamente vivo. Dub.co ganó. Ventana cerrada.)

### 27.3. Sorpresas

- **Changelog-as-a-service:** intuición dice saturado, gap real sigue abierto. Primer candidato para wedge chico USD global.
- **AI receipt/invoice extraction API:** intuición dice "Mindee + LlamaParse + Unstructured" pero todos son enterprise. Segmento dev-indie vacío.

### 27.4. Veredicto sobre desplazamiento del Top 3 V1

**No desplaza al Top 3 V1 por score compuesto puro** (ARR × Feas × Moat mantiene LOPDP > Radar SRI > Shopify → PDF API).

**Pero PDF API merece status de "Top 3 CANDIDATE ALTERNATIVO"** — entra al Top 3 final de Vuelta 2 si se confirma cualquiera de:
1. Runway del cliente < 3 meses (necesita 0 dependencias humanas + self-serve checkout día 1).
2. Cliente prioriza explícitamente fit UX designer puro sobre moat regulatorio local.
3. Cliente prioriza explícitamente operación 100% global USD sin anchor EC.
4. Cliente prefiere techo ARR moderado pero ejecutable solo sobre techo alto con dependencias humanas.

**Si ninguna de esas condiciones se cumple**, Top 3 V1 sobrevive y PDF API entra como **#4 / hedge global** en la shortlist Vuelta 2.

**Si ≥2 de esas condiciones se cumplen**, PDF API entra al **#2 del Top 3 final Vuelta 2**, desplazando a Shopify→SRI (menos fit UX designer) y/o Radar SRI (más fit UX designer pero anchor EC).

### 27.5. Pregunta incómoda que esta iter levanta para el cliente

*"¿Prefieres un producto con techo ARR alto ($2-4M) que requiere dominar dominio legal ecuatoriano (LOPDP) y red de abogados, o un producto con techo ARR moderado ($1-2M) donde tu fuerza de diseñador se convierte directamente en el moat principal (PDF API con template gallery curada)?"*

Ambas son respuestas válidas. Depende del perfil del cliente y su tolerancia a tareas no-diseño.

---

## 28. Apéndice — productos y URLs citados en iter-14

### PDF generation
- DocRaptor: https://docraptor.com/
- PDFShift: https://pdfshift.io/
- PDFMonkey: https://www.pdfmonkey.io/
- Gotenberg: https://gotenberg.dev/
- Bannerbear: https://www.bannerbear.com/
- Api2Pdf: https://www.api2pdf.com/
- Htmlcsstoimage: https://htmlcsstoimage.com/
- React-PDF (OSS): https://react-pdf.org/

### Webhooks
- Svix: https://svix.com/
- Hookdeck: https://hookdeck.com/
- Inngest: https://www.inngest.com/
- Windmill: https://www.windmill.dev/
- Pipedream: https://pipedream.com/

### Status pages
- Statuspage.io: https://www.atlassian.com/software/statuspage
- Instatus: https://instatus.com/
- BetterStack: https://betterstack.com/
- Oneuptime: https://oneuptime.com/
- Hund: https://hund.io/
- Cachet: https://cachethq.io/

### Cron
- Cronhub: https://cronhub.io/
- EasyCron: https://www.easycron.com/
- Upstash QStash: https://upstash.com/docs/qstash
- Inngest: see above
- Trigger.dev: https://trigger.dev/
- cron-job.org: https://cron-job.org/

### Feature flags
- LaunchDarkly: https://launchdarkly.com/
- PostHog: https://posthog.com/
- Statsig: https://statsig.com/
- Flagsmith: https://flagsmith.com/
- Unleash: https://www.getunleash.io/
- GrowthBook: https://www.growthbook.io/
- Hypertune: https://www.hypertune.com/

### Search
- Algolia: https://www.algolia.com/
- Meilisearch: https://www.meilisearch.com/
- Typesense: https://typesense.org/
- Orama: https://orama.com/

### i18n/translation
- DeepL: https://www.deepl.com/
- Lokalise: https://lokalise.com/
- Crowdin: https://crowdin.com/
- Tolgee: https://tolgee.io/
- Lingo.dev: https://lingo.dev/
- Replexica: https://replexica.com/

### Form builder
- Typeform: https://www.typeform.com/
- Tally: https://tally.so/
- Formspree: https://formspree.io/
- Basin: https://usebasin.com/
- Getform: https://getform.io/
- Fillout: https://www.fillout.com/

### Auth / OTP
- Clerk: https://clerk.com/
- Stytch: https://stytch.com/
- Auth0: https://auth0.com/
- Supabase Auth: https://supabase.com/auth
- WorkOS: https://workos.com/
- Kinde: https://kinde.com/
- Descope: https://www.descope.com/
- Twilio Verify: https://www.twilio.com/docs/verify/api

### URL shortener
- Dub.co: https://dub.co/
- Short.io: https://short.io/
- Rebrandly: https://www.rebrandly.com/
- Bitly: https://bitly.com/
- T.ly: https://t.ly/
- Kutt.it: https://kutt.it/

### Invoicing
- Stripe Invoicing: https://stripe.com/invoicing
- Invoiced: https://invoiced.com/
- Invoice Ninja: https://invoiceninja.com/
- Chargebee: https://www.chargebee.com/
- Zoho Invoice: https://www.zoho.com/invoice/
- Wave: https://www.waveapps.com/

### Image/video
- Cloudinary: https://cloudinary.com/
- imgix: https://www.imgix.com/
- Bunny.net: https://bunny.net/
- Uploadcare: https://uploadcare.com/
- UploadThing: https://uploadthing.com/
- ImageKit: https://imagekit.io/
- Tigris: https://www.tigrisdata.com/
- Transloadit: https://transloadit.com/

### Audit log
- WorkOS Audit Logs: https://workos.com/audit-logs
- Trunc: https://trunc.org/
- Retool Audit: https://retool.com/

### Realtime
- Pusher: https://pusher.com/
- Ably: https://ably.com/
- Liveblocks: https://liveblocks.io/
- PartyKit: https://www.partykit.io/
- Cloudflare Durable Objects: https://developers.cloudflare.com/durable-objects/

### Background jobs
- Inngest: see above
- Trigger.dev: see above
- Hatchet: https://hatchet.run/
- Temporal: https://temporal.io/
- Windmill: see above

### Docs hosting
- Mintlify: https://mintlify.com/
- ReadMe: https://readme.com/
- GitBook: https://www.gitbook.com/
- Docusaurus: https://docusaurus.io/
- Nextra: https://nextra.site/
- Fumadocs: https://fumadocs.vercel.app/

### Changelog
- Canny: https://canny.io/
- Beamer: https://www.getbeamer.com/
- LaunchNotes: https://www.launchnotes.com/
- Changelogfy: https://changelogfy.com/
- Headway: https://headwayapp.co/
- Featurebase: https://featurebase.app/

### SMS / WhatsApp
- Twilio: https://www.twilio.com/
- MessageBird / Bird: https://bird.com/
- Infobip: https://www.infobip.com/
- Plivo: https://www.plivo.com/
- Vonage: https://www.vonage.com/
- Telnyx: https://telnyx.com/
- Sendblue: https://sendblue.co/
- Wati: https://www.wati.io/

### AI primitives
- OpenAI Moderation: https://platform.openai.com/docs/guides/moderation
- Perspective API: https://www.perspectiveapi.com/
- Hive AI: https://thehive.ai/
- Sightengine: https://sightengine.com/
- Unstructured.io: https://unstructured.io/
- LlamaParse: https://www.llamaindex.ai/llamaparse
- Reducto: https://reducto.ai/
- Mindee: https://www.mindee.com/
- Rossum: https://rossum.ai/
- Docsumo: https://www.docsumo.com/
- Langfuse: https://langfuse.com/
- Helicone: https://www.helicone.ai/
- AssemblyAI: https://www.assemblyai.com/
- Deepgram: https://deepgram.com/

---

**Fin iter-14.**

**Próxima acción sugerida para iter-15-20 de Vuelta 2:** validar runway real del cliente antes de re-ordenar Top 3. Si runway < 3m, PDF API asciende al #1-2 Top 3 final. Si runway ≥ 6m, Top 3 V1 sobrevive con PDF API como #4 hedge global.
