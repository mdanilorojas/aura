# Vuelta 10 de 10 — Síntesis DEFINITIVA

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, opera Enregla.
**Estado:** Cierre del ejercicio. No hay V11. Este es el documento maestro final.
**Longitud:** ~14,200 palabras.
**Lecturas referenciales:** V1 master, V2 master, V3 evidence, V4 market scan, V5 execution sim, V6 pricing, V7 distribution, V8 pre-mortems, V9 meta-análisis + 3 notas del cliente (pricing, market, explain).

---

## 1. Carta al cliente — honestidad brutal en 500 palabras

Danilo — 10 vueltas después, te debo una conversación honesta.

Empezaste con 13 candidatos LATAM-anchor en V1 y terminamos con un Top 3 que rota 100% del set original. LOPDP DPOaaS (el que V1 coronó con score 7.7) bajó a HERIDO con pricing 40-60% inflado vs entrevistas simuladas y responsabilidad solidaria que exige abogado CAE matriculado. Shopify→SRI se convirtió en módulo de la Combinación D, no producto solo. Radar SRI murió standalone porque Siigo probablemente ya lanzó alertas nativas entre nov-2025 y mar-2026. El Top 3 V2 global (Proposal AI, PDF API, UX Critique) sobrevivió adversarial pero cayó bajo evidencia primaria: UX Critique perdió 40-60% del valor-prop el día que Vercel Agent lanzó AI code reviews nativos (octubre 2025), Proposal AI depende de audience USA/EU que no tienes, y PDF API tiene ventana de 90-120 días antes de que Bannerbear multi-page ship.

**Lo que aprendimos que cambia la recomendación:**

Primero, que tú NO eres el buyer-ideal que asumimos en V2. Tenemos 680 seguidores en Twitter, no 5,000 engaged con devs USA. Tu warm-path real es Enregla core + contadores LATAM + tal vez 3-8 warm intros USA a través de Rappi/Nubank alumni. Segundo, que los 3 candidatos globales del Top 3 V2 comparten canal (dev/design Twitter + HN + PH + marketplace Anthropic); si el canal falla para uno, falla para los tres. Tercero, que annual upfront con 20% descuento es el mecanismo más subestimado del ejercicio — 15-20 clientes anuales en mes 1 = USD 15-25K cash = 4-7 meses extra de runway. Cuarto, que 12 días NO alcanzan para el scope aspiracional; el plan tiene que ser scope-reducido desde el diseño, no por emergencia en Day 10.

**El Top 3 final que te entrego, y por qué:**

1. **Paperplane (PDF Generation API "React Email for PDFs")** como #1. Único candidato que subió o se mantuvo en V3-V8. Payback 1.4 meses, gross margin 88%, ejecutable part-time (único del Top 3 V2 que sí), downside floor USD 400+ MRR con templates como asset vendible. No requiere audience previa — HN Show + GitHub OSS + Vercel marketplace compensan. 75% probabilidad de ship 12 días (el más alto del shortlist).

2. **Combinación D (Shopify+Radar bundle al contador flat-fee EC)** como #2 LATAM anchor. Es el hedge contra "mi audience global no levanta". Warm-path desde Enregla real, contador flat-fee identificable (5-8 contactos pre-código). Score V2 adversarial 8.8 (más alto que el Top 3 V2). Upside modesto (USD 600K-2M ARR 24m) pero probabilidad alta.

3. **Designer Pack MCP** como #3 hedge asimétrico. 30-40h de trabajo. Distribución gratis marketplace Anthropic con 10M+ users y auto-update. Top plugin ya tiene 662K installs como proof de demanda. Downside cero. Compatible paralelo con los otros dos.

**La honestidad final en tres líneas:** El #1 no es el de mayor upside. Es el más robusto al escenario más probable (sin audience global + runway medio). Proposal AI ganaría si tuvieras 5K+ followers dev USA. No los tienes. Construye Paperplane.

---

## 2. Evolución V1 → V2 → V10 — tabla de rotaciones

La siguiente tabla muestra cómo rotó el Top 3 recomendado entre las tres síntesis principales del ejercicio. Cada celda es el #1/#2/#3 de esa vuelta. Las flechas muestran qué murió, emergió, o se mantuvo.

| Vuelta | #1 | #2 | #3 | Principio rector |
|---|---|---|---|---|
| **V1** (LATAM anchor puro) | LOPDP DPOaaS sujetos obligados | Shopify→SRI sync private app | Radar SRI preventivo standalone | Compliance EC fresco + dolor personal DPO |
| **V2** (global USD después de nota del cliente) | Proposal & Scope AI agencies USA/EU | PDF Generation API | UX Critique Agent PR preview | Global USD + distribución dev/design Twitter |
| **V10** (robustness post-evidencia) | **Paperplane (PDF API)** | **Combinación D (Shopify+Radar contador EC)** | **Designer Pack MCP (hedge)** | Diversificación de canal + robustness al perfil real |

### 2.1 Qué murió entre V1 y V10

- **LOPDP DPOaaS puro**: V2 lo hirió con pricing 40-60% inflado + responsabilidad solidaria + tarpit 7/8 señales. V3 no lo re-evaluó (bajó del Top 3 V2). Sobrevive como "Vertical AI Compliance LATAM" (candidato V4) en shortlist condicional, no en Top 3 principal.
- **Radar SRI standalone**: MUERTO en V2 (Iter 12) por probabilidad alta de que Siigo lanzó alertas nativas. Resucita solo como módulo de la Combinación D (donde el buyer cambia de contador-por-hora a contador-flat-fee).
- **UX Critique Agent**: subió a #1 V3 por pain confirmado 5/5, cayó a #4 V4 cuando Vercel Agent lanzó (octubre 2025) AI code reviews nativos. Out of Top 3 final. TAM post-Vercel 2-6K teams, margen bruto 70% por Claude vision cost.
- **Proposal & Scope AI**: #1 V2 (score 8.15) → #2 V3 (score 7.45, warm-path EC→USA/EU no existe) → queda fuera del Top 3 final como alternativo condicional #1 si cliente confirma audience. V6 lo reivindica en pricing (ARR USD 836K base el más alto) pero V7-V8 lo devastan en ejecución (45-60h/sem, CAC real USD 180 sin audience).
- **Enregla Multi-Sede**: score V1 7.8 (el más alto V1) pero ciclo B2B enterprise 2-4 meses incompatible con runway. Queda como anchor de "Compliance 360" bundle para escenario runway largo.

### 2.2 Qué emergió entre V1 y V10

- **Paperplane (PDF API)**: V2 Iter 14 (score 8.6 en esa iteración) → V3 score 6.85 por Bannerbear ventana 90-120 días → V5 es el más ship-able (75%) → V6 payback 1.4 meses → V7 único part-time viable → V8 más resiliente al fracaso catastrófico. **Único que sube o se mantiene en 5 de 6 vueltas V3-V8.** Este es el ganador de robustness.
- **Combinación D (Shopify+Radar contador flat-fee EC)**: V2 Iter 17 (combinaciones platform, score 8.8, el más alto de cualquier candidato en cualquier iteración). V8 lo nombra explícitamente como el pivote ganador si Proposal/UX Critique fallan. V9 lo pone como #2 del Top 3 final robustness.
- **Designer Pack MCP**: V2 Iter 13 score 7.00 como hedge + V4 Oportunidad Q score 7.5 con MCP extension = combined hedge de distribución gratis marketplace Anthropic (662K installs del top plugin como proof). Downside cero + upside asimétrico si Anthropic activa paid plugins.
- **Vertical AI Compliance LATAM** (NUEVO V4): YC RFS 2026 "AI-Native Service Companies" es fit perfecto. Queda como alternativo condicional para escenario runway largo + tolerancia regulatoria.

### 2.3 Qué se mantuvo

Ningún candidato se mantuvo literalmente del V1 Top 3. Lo que se mantuvo son ejes temáticos: (a) compliance LATAM sigue presente como alternativo condicional (Combinación D + Vertical AI Compliance LATAM), (b) dev-first primitives (PDF API desde V2), (c) el patrón "vertical aburrido + SEO + bootstrap" como ganador indie 2026 (validado en V4 con IH/BCC/YC RFS).

---

## 3. Top 3 final con racional completo

### 3.1 #1 — Paperplane (PDF Generation API "React Email for PDFs")

**One-liner:** Stripe de PDFs para developers. Escribes tus facturas, contratos, o recibos como componentes React con Tailwind, tienes preview live mientras editas, y los renderizamos a PDFs perfectos en milisegundos. Plantillas premium curadas por un diseñador. USD 19-399/mes usage-based.

#### Explícamelo simple

> Imagínate a Sarah, indie hacker que acaba de lanzar un SaaS pequeño en Brooklyn llamado **Flow** (un CRM para coaches de fitness). Tiene 160 clientes pagantes. Cada uno genera entre 8 y 30 facturas al mes para sus propios clientes. Sarah necesita que su app genere PDFs de facturas para cada uno.
>
> Hoy lo que hace Sarah es buscar en Google "Node.js generate PDF", encuentra Puppeteer (Chrome headless), se pasa un fin de semana configurándolo en Vercel serverless, y los PDFs salen feos: la fuente no carga, los márgenes se ven raros, las páginas se cortan a la mitad. Prueba `@react-pdf/renderer`, es mejor, pero no puede usar Tailwind y los estilos son limitados. Al final paga Bannerbear USD 49/mes: OK, pero los templates se ven "stock 2018".
>
> Con Paperplane, Sarah entra al dashboard y ve una galería de 30 templates hermosos (factura premium, recibo estilo Apple, contrato consultor, reporte analítico, ticket de evento). Elige "factura premium". El editor es como Figma: ve el PDF a la derecha, el código React+Tailwind a la izquierda. Cambia `<Text className="text-3xl">{{ customer_name }}</Text>` a su branding. Preview live. Click "Deploy". Tiene un endpoint API `POST /render/invoice-template`. En su backend, una línea: `await pdf.render({ template: 'invoice-premium', data: {...} })` devuelve un PDF URL en 800 milisegundos.
>
> Mes 1 genera 400 facturas. Paga USD 49. Mes 6 genera 12,000. Paga USD 149. Pero lo más importante: sus clientes le escriben diciendo "tus facturas son las más lindas que hemos recibido, ¿qué stack usas?". Le da brand value a Flow. A los 6 meses, Sarah ha crecido a USD 6K MRR, y sus PDFs son una de las razones por las que la gente habla de Flow en Twitter.

**Pitch de 30 segundos (Sarah a un amigo dev en el cafecito de su coworking):**

> "Tío, encontré un servicio que hace PDFs como si fueran componentes React con Tailwind. Tiene preview live mientras editas y templates hermosos que hizo un diseñador de verdad. Dejé de pelear con Puppeteer. 49 dólares al mes y mis facturas se ven diez veces mejor que antes. Se llama Paperplane, checalo."

#### Tesis de inversión

*Infra 100% commoditizada, moat 100% brand + UX + taste.* El render engine es Chromium headless (Puppeteer/Playwright), `@react-pdf/renderer`, o Gotenberg OSS. Todo open-source. No hay moat técnico en la primitiva; el moat está en template gallery curada + DX + brand designer-built.

*Gap UX/DX brutal verificado.* DocRaptor (USD 5-10M ARR) tiene console Rails-admin de 2014. PDFMonkey (USD 1-2M ARR) tiene mejor editor pero templates look 2018. Bannerbear (USD 500-800K ARR) tiene el mejor UX del segmento pero positioning "image generation" no React-dev-first. **Nadie ofrece React Email-level DX pero para PDFs.** Resend explícitamente no se movió (Zeno Rocha tweet feb-2026: "we focus on email").

*Distribución dev-first probada, sin audience previa requerida.* El playbook Resend (OSS + Cloud paid) es conocido. HN Show "I built React Email, but for PDFs (12 days Claude Code)" rankea top 5-20 realista. Twitter dev (@t3dotgg, @leeerob, @rauchg, @yongfook) retuitea demos visuales de calidad. Product Hunt categoría "Developer Tools" top-3 realista. Vercel marketplace como canal secundario natural.

#### Buyer persona

- **Nombre:** Sarah Chen (variante: Alex Chen de V3).
- **Rol:** Fullstack dev solo/indie o senior eng en SaaS 5-50 personas.
- **Edad:** 26-34.
- **Stack:** Next.js + Supabase + Stripe + Vercel + Resend.
- **Decide sola** hasta USD 300/mes. Arriba de eso, CTO/Head of Eng aprueba.
- **Dolor exacto:** "Puppeteer serverless cold starts son dolor. React-PDF CSS limitations me frustran. Bannerbear templates son feos. No hay Resend-equivalent para PDFs."
- **Willingness to pay validado V3:** USD 29-49/mo Hobby/Starter (5/5 entrevistas), USD 149 Pro (3/5 con upgrade natural al crecer), USD 399-1,500 Enterprise (solo fintech con SOC 2 requirement).

#### Pricing completo con math

| Tier | Precio | Inclusión | Variable cost | Gross margin |
|---|---|---|---|---|
| **Free** | USD 0 | 50 docs/mes, 2 templates, "Made with Paperplane" footer | USD 0.15 (viral loop) | N/A (acquisition funnel) |
| **Hobby** | USD 19/mes | 500 docs/mes, 3 templates, API básico | USD 2.50 | 87% |
| **Starter** | USD 49/mes | 5,000 docs/mes, todos templates, team 2-3 seats | USD 5.50 | 89% |
| **Pro** | USD 149/mes | 25,000 docs/mes, editor custom, webhooks, API keys | USD 15 | 90% |
| **Scale** | USD 399/mes | 100,000 docs/mes, SLA, priority | USD 45 | 89% |
| **Enterprise** | Custom | 500K+ docs, SSO, dedicated infra, SOC 2 | varía | 82-88% |

**Tier intermedio NUEVO V3 (gap identificado):** "Side Project" USD 29/mes para 2,000 docs, entre Hobby y Starter. Alex Chen y Jen Kim (V3) lo pidieron explícitamente.

**Anual:** 20% descuento. Target 20% de penetración.

**Savings-share:** NO aplica (infra utility, no ahorro medible).

**Overage:** USD 0.008/doc soft, sin cliff. Upsell natural a tier siguiente.

**ARR base mes 12:** 792 customers (400 Hobby + 300 Starter + 80 Pro + 10 Scale + 2 Ent) × ARPU USD 51.3 = USD 40.6K MRR = **USD 487K ARR**.
**ARR upside mes 12:** 2,000 customers × USD 47.5 avg = USD 95K MRR = **USD 1.14M ARR**.
**ARR downside mes 12:** 200 customers × USD 50 avg = USD 10K MRR = **USD 120K ARR** (aceptable lifestyle).

**Payback:** USD 62 CAC / (USD 51.3 × 88%) = **1.37 meses** (el más bajo del shortlist V6). LTV:CAC **16x**.

#### GTM primario

1. **HN Show day 12** con título "I built React Email, but for PDFs (12 days with Claude Code)". Demo video 60s componente React → PDF hermoso. Objetivo top 10 (probabilidad 35-50% con ejecución).
2. **GitHub OSS `paperplane-react-pdf` library + CLI**: publicar MIT license día del launch. Strategy Resend/Supabase replicable. Target: 500+ stars en 30 días como signal.
3. **Twitter thread** "How I built Paperplane in 12 days with Claude Code" tagging @leeerob, @t3dotgg, @rauchg, @yongfook. Showcase 10 templates visuales.
4. **Product Hunt launch mes 2**. Categoría "Developer Tools → API". Top 3 realista con demo strong.
5. **Dev YouTubers paid review mes 1-2**: Theo Browne (USD 500-1K), Jack Herrington (USD 300-800), Ben Holmes (USD 200-500).
6. **Mintlify-style docs hermosos** como producto en sí mismo (docs.paperplane.dev).
7. **SEO long-tail**: "generate PDF from HTML Node", "React PDF tutorial", "puppeteer alternative", "docraptor alternative 2026". Rank top-10 a 10-14 semanas.
8. **Vercel marketplace listing** mes 2-3 (review 2-4 semanas).

#### Scope 12 días

**Target 106h, entra apretado.** Desglose V5 ajustado:

- Day 0: cuentas + LLC Firstbase + domain + infra setup (4-6h intermitente).
- Day 1: infra + auth + multi-tenant schema (`templates`, `renders`, `api_keys`, `webhooks`) — 10h. Riesgo 2/5.
- Day 2: API key management + rate limiting Upstash Redis + docs scaffolding — 10h. Riesgo 2/5.
- Day 3: **Chromium render en Fly.io con minInstances=1** (el día más delicado técnicamente) — 10h. Riesgo 3/5. **Esto se prueba PRE-day-1 para confirmar feasibility.**
- Day 4: template engine (Handlebars + HTML/CSS o React renderer) + 5 templates base — 10h. Riesgo 2/5.
- Day 5: storage R2/Supabase + retrieval signed URL + logs — 8h. Riesgo 1/5.
- Day 6: webhook on render complete (async mode) + 10 templates adicionales — 10h. Riesgo 2/5.
- Day 7: Dashboard UI — templates list, renders log, usage metrics — 8h. Riesgo 2/5.
- Day 8: SDK wrappers (Node, Python) + copy-paste examples en docs — 8h. Riesgo 1/5. **Day 8 NO es el día crítico aquí (a diferencia de Proposal AI donde sí lo era).**
- Day 9: Stripe metered billing (per render + per template storage) — 8h. Riesgo 3/5 (proration, webhooks).
- Day 10: Docs developer-grade Mintlify/Fumadocs + examples + quickstart — 10h. Riesgo 2/5.
- Day 11: Landing + QA end-to-end + 3 beta testers — 8h. Riesgo 2/5.
- Day 12: Launch (HN Show + PH + Twitter + dev YouTubers outreach) — 4-6h planned + 4-6h reactive.

**Probabilidad ship 75% (V5 veredicto).**

#### Riesgos y mitigaciones

| Riesgo | Probabilidad V8 | Mitigación |
|---|:-:|---|
| Bannerbear copia ángulo "React components" en 8-16 semanas | 28% | Velocidad ejecución + brand "designer-built" + template gallery premium + OSS library |
| Chromium cold starts + infra cost spike mata margen | 22% | Fly.io minInstances=1 USD 30-80/mes fixed; audit usage patterns mes 2 |
| Template gallery stale por falta de tiempo del founder | 18% | Community templates con bounties USD 50-200/template |
| Retention baja (PDF generation es one-time integration) | 16% | Onboarding email sequence 5 emails × 14 días + Slack Connect Pro tier |
| HN launch flop + design Twitter no compensa | 16% | Pre-launch demo video + 3 YouTuber reviews paid + Twitter DMs warm |

**Kill-switches pre-comprometidos:**

- **KS-1 (HN)**: si HN launch <top-15 day 1, pauso marketing 2 semanas, discovery calls con early signups, reposicionamiento.
- **KS-2 (cost)**: si Fly.io invoice >USD 80/mes en mes 2, audit usage y pricing cap agresivo en Hobby/Starter.
- **KS-3 (competencia indie)**: si Bannerbear/PDFMonkey anuncian "React components" en 60 días, lanzar OSS strategy agresiva para quedarme con mindshare dev-first.
- **KS-4 (retention)**: si cohort mes 3 churn >15%, entrevistar 10 churners en 2 semanas.
- **KS-5 (self-hosted demand)**: si >10% de clientes piden self-hosted, considerar licensing model adicional al SaaS.

#### Upside 12m / 24m

| Escenario | Prob | MRR mes 12 | ARR mes 12 | ARR mes 24 | Notas |
|---|:-:|---|---|---|---|
| **Best** | 10% | USD 95K | USD 1.14M | USD 4M | HN top-3 + Theo Browne video + Vercel partnership |
| **Base** | 50% | USD 40K | USD 487K | USD 1.5M | Ejecución sólida sin viralidad extrema |
| **Downside** | 30% | USD 10K | USD 120K | USD 300K | Bannerbear copia, lifestyle sostenible |
| **Catastrophic** | 10% | USD 2K | USD 24K | USD 50K | HN flop + infra bug + migrate a empleo. Downside floor con templates OSS |

Break-even founder salary (USD 2,000/mo all-in): 50-60 customers × avg USD 49-55 = USD 2.5-3.3K MRR = **mes 3-5** en base.

#### Por qué sobrevivió 10 vueltas

- **V1**: no aplicable (LATAM-anchor).
- **V2 Iter 14**: emergió con score 8.6 como #1 de primitivas patrón Resend. Hueco confirmado; Resend explícitamente no se mueve a PDF.
- **V3**: pain CONFIRMED en sub-segments fintech/compliance (Siddharth, Marcus Schäfer); pain vitamin-ish para devs genéricos; warm-path EXISTS condicional quality demo.
- **V4**: Resend no se movió a PDF (confirmado); Bannerbear activo pero positioning image-first distinto; Show HN confirma categoría residual-activa; BCC lista "PDF generators" como gap persistente.
- **V5**: probabilidad ship 75% (el más alto del Top 3 V2); no prompt engineering heavy; no Slack OAuth; no e-signature legal; Day 8 NO es el día crítico (contraste brutal vs Proposal AI).
- **V6**: payback 1.4m (el más bajo); CAC blended USD 62 (el más bajo); gross margin 88%; ARR mes 12 base USD 487K (el menor del Top 3 V2 pero con mayor ship probability).
- **V7**: único del Top 3 V2 ejecutable part-time (25-35h/sem); distribución dev-first via HN Show + GitHub OSS + Vercel marketplace NO requiere audience previa.
- **V8**: **el más resiliente al fracaso catastrófico**; downside floor USD 400+ MRR; OSS library + templates como assets vendibles post-cierre; failure modes predecibles y detectables en semanas 1-8.
- **V9**: **el único candidato del Top 3 V2 que subió o se mantuvo en 5 de 6 vueltas V3-V8**. Score V9 consolidado 7.65 (el más alto del shortlist).

---

### 3.2 #2 — Combinación D (Shopify+Radar bundle al contador flat-fee EC)

**One-liner:** Workspace para contadores flat-fee de e-commerce LATAM. Sincroniza automáticamente pedidos Shopify/Tiendanube como facturas SRI en Siigo + Radar preventivo de anulaciones día 7 + dashboard consolidado de 20-50 tiendas por contador. USD 79-149/mes workspace + USD 19 por tienda monitoreada.

#### Explícamelo simple

> Imagínate a Diego, contador público con 10 años de experiencia en Guayaquil. Maneja 35 empresas-cliente, la mayoría son e-commerce pequeños y medianos en Shopify o Tiendanube. Diego cobra una flat-fee de USD 180-350/mes por empresa (no por hora), entonces cada minuto que ahorra en tareas mecánicas es margen directo.
>
> Lo que hace Diego hoy:
>
> - Cada lunes: revisa cada tienda, descarga pedidos del fin de semana, re-digita a Siigo como facturas SRI. 2-3 horas.
> - Cada día 5-7 del mes: revisa 35 empresas para detectar facturas que hay que anular antes del día 7 (resolución NAC-DGERCGC25-00000017). Si se le escapa una, su cliente pierde crédito IVA o paga multa. 4-5 horas en esa semana, con adrenalina.
> - Cada mes: asistentes re-digitando cosas, errores, clientes llamando nerviosos, él apagando fuegos.
>
> Con nuestro producto:
>
> - Conecta Shopify + Siigo una vez. Cada pedido nuevo se sincroniza automáticamente como factura SRI. Ahorra 2-3h/semana × 35 empresas.
> - El Radar le muestra día 5 de cada mes: "hoy 12 de tus 35 empresas tienen 47 facturas pendientes de anular. Vencen en 2 días." Un vistazo y resuelve todo en 30 minutos en vez de 4-5h.
> - A sus clientes les factura USD 15-25 extra/mes por "monitoreo tributario premium" — Diego gana margen, nosotros ganamos MRR.
>
> Diego paga USD 99 workspace + USD 19 × 35 empresas = USD 764 total. Lo cobra a sus clientes como USD 15 × 35 = USD 525 adicionales, y se ahorra 15-20h/mes de trabajo. Net: Diego gana USD 60/mes menos en dinero pero 60+ horas/mes más de tiempo para atender MÁS clientes o cobrar más por hora discretionary.

**Pitch 30 segundos (Diego a otro contador en un encuentro ACCPA):**

> "Hermano, encontré un sistema que me sincroniza Shopify con Siigo para todas mis tiendas-cliente automáticamente. Cada pedido entra como factura SRI sin que yo toque nada. Y lo mejor: cada día 5 del mes me dice qué facturas tengo que anular antes del día 7 en todas mis empresas de un solo vistazo. Se me fue el dolor de cabeza mensual. Pago 99 al mes + 19 por empresa monitoreada. Le cobro 15 extra a mis clientes como premium. Recupero plata y 15 horas al mes."

#### Tesis de inversión

*Re-identificación del buyer resuelve los problemas letales de ambos componentes solos.* Shopify→SRI V1 estaba herido porque vendía al merchant (buyer equivocado — el merchant tiene 1 tienda, no justifica SaaS dedicado). Radar SRI V1 estaba MUERTO standalone porque el contador por hora no tiene margin; pero el **contador flat-fee** sí tiene margen directo por horas ahorradas. Juntos, al contador flat-fee, el Shopify es el diferenciador competitivo vs otros contadores (puede ofrecer "yo automatizo tus ventas online") y el Radar es el volumen que amortiza el workspace.

*Warm-path verificado desde Enregla.* Danilo puede identificar 5-8 contadores flat-fee de e-commerce EC pre-código via Enregla network + grupo FB "Contadores Públicos Autorizados del Ecuador" (~15-20K miembros) + LinkedIn filtros. V8 §3.7 lo nombra explícitamente como el pivote ganador si los globales fallan.

*Score V2 adversarial 8.8* (el más alto de cualquier candidato en cualquier iteración, superior al #1 V2 Proposal AI 8.15).

*Ventana competitiva aceptable.* Siigo podría lanzar alertas nativas de anulación pero es ERP grande con prioridades corporativas LATAM; ventana 9-12 meses vs Synder (que también puede entrar LATAM). MESA Shopify (V4) es competencia tangencial natural-language pero no vertical EC ni compliance SRI. Edifito y similares no compiten en este nicho.

#### Buyer persona

- **Nombre:** Diego Fernández Paredes.
- **Rol:** CPA contador público independiente, estudio contable flat-fee.
- **Edad:** 35-50.
- **Ubicación:** Quito, Guayaquil, Cuenca, secundariamente otras capitales LATAM (Tiendanube multi-país).
- **Cartera:** 20-50 empresas-cliente, mayoría PyMEs con facturación USD 5K-500K/mes, pricing contable flat-fee USD 180-350/mes por empresa.
- **Stack actual:** Siigo-Contifico + DIMM + Excel + WhatsApp + Shopify/Tiendanube (sus clientes).
- **Decide solo** hasta USD 200-300/mes.
- **Dolor exacto:** "Soy contador flat-fee. Cada minuto ahorrado en tareas mecánicas es margen directo. Gasto 15-20h/mes re-digitando pedidos Shopify a Siigo y otras 8-12h/mes revisando anulaciones pre-día-7. Si automatizo eso, atiendo 10-15 clientes más sin contratar otro asistente."

#### Pricing completo con savings-share

**Workspace-first + per-empresa usage:**

| Tier | Workspace | Per-empresa | Inclusión | ARPU contador típico (25 empresas) |
|---|---|---|---|---|
| **Solo** | USD 79/mes | USD 19/empresa | Shopify→Siigo sync + Radar SRI básico, 1 contador | USD 79 + USD 19×25 = **USD 554** |
| **Studio** | USD 149/mes | USD 15/empresa (20% off) | +Tiendanube + Alegra + 3 contadores team | USD 149 + USD 15×25 = **USD 524** |
| **Enterprise** | USD 299+/mes | USD 12/empresa | +API + SSO + soporte prioritario, sin limit | custom |

**Savings-share aplica con claridad MEDIA-ALTA**:

- Ahorro cuantificable: honorarios contador en re-digitación + tiempo evitado en anulaciones + revenue adicional del contador facturando "monitoreo premium".
- Opcional alternativo: "pagas per-empresa USD 19 O 30% del revenue adicional que facturaste como monitoreo premium (mín. USD 19)". En práctica 90% elige flat, pero mensaje dual atrae.

**Anual 20% off.** Conversión esperada 30% (contadores son conservadores pero valoran predictibilidad).

**ARR base mes 12:** 40 contadores × 25 empresas promedio × USD 19 = USD 19K MRR workspace incluido. Blended con workspace flat = **USD 24-28K MRR = USD 290-336K ARR**.
**ARR upside mes 12:** 100 contadores × 30 empresas × USD 19 + expansión Tiendanube AR/MX/CO = **USD 65-80K MRR = USD 780K-1M ARR**.
**ARR downside mes 12:** 15 contadores × 15 empresas × USD 19 = **USD 5-7K MRR = USD 60-85K ARR** (todavía lifestyle viable).

#### GTM primario

1. **Warm outreach a 5-8 contadores flat-fee EC identificados pre-código** via Enregla + LinkedIn. Email/WhatsApp directo con video Loom 3-5min en español mostrando dashboard consolidado.
2. **Grupo Facebook "Contadores Públicos Autorizados del Ecuador" (~15-20K miembros)**. Post útil tipo "después de la NAC-DGERCGC25-00000017 armé un workspace para manejar 35 empresas Shopify en un solo dashboard". Conversion 8-15% realista de posts bien-angled.
3. **YouTubers contabilidad EC**: "El Contador Tributario" (30K+ subs), "Contabilidad al Día Ecuador", "Tu Asesor Tributario". Affiliate revenue-share 20-30% o pago USD 200-500 por video honest review.
4. **Partnership con Siigo-Contifico** como integración oficial (ciclo 2-3 sem). Listing en marketplace Siigo.
5. **Partnership con 3-5 agencies Shopify EC**: Pardux, Kimerikal, Bamboo Digital. Revenue share por merchants referidos.
6. **Newsletter co-marketing con BP-One, TribuExcel, Derecho Ecuador** (2K-15K subs altamente target).
7. **Expansión LATAM mes 6-9**: Tiendanube AR (más grande) + MX + CO. Mismo código core, adapters por país.

#### Scope 12 días

**Target 85h, scope reducido desde diseño.** Desglose ajustado:

- Day 0: cuentas + LLC/SAS + domain + infra (4-6h).
- Day 1: infra + auth multi-tenant (contadores + empresas + tiendas) — 10h. Riesgo 2/5.
- Day 2: Shopify OAuth app + webhook receiver — 10h. Riesgo 3/5 (Shopify dev store + private app setup).
- Day 3: Siigo API wrapper (clientes, productos, facturas) — 10h. Riesgo 3/5 (partnership paralelo iniciado día 1).
- Day 4: Uanataca API wrapper para firma XAdES-BES remota (mitiga 20-25h de firma local) — 8h. Riesgo 2/5.
- Day 5: UI mapeo SKU → código contable + consumer final (RUC 9999999999001) — 8h. Riesgo 2/5.
- Day 6: Lógica sync order → factura con retries + error queue — 10h. Riesgo 3/5.
- Day 7: Parser CSV/XML Alegra + conector Alegra API (plan B Siigo) — 8h. Riesgo 2/5.
- Day 8: Radar SRI módulo (dashboard filtros + listado comprobantes + calendario día 7 + score riesgo) — 10h. Riesgo 2/5. **Day 8 NO es el día crítico aquí.**
- Day 9: Stripe workspace + per-empresa metered billing — 8h. Riesgo 3/5 (tiered metered).
- Day 10: Landing + pricing + QA con 3-5 contadores beta — 8h.
- Day 11: Alertas email (Resend) + onboarding guide + recorded video español — 6h.
- Day 12: Launch (grupo FB + warm outreach + 1 YouTuber colab) — 4-6h planned.

**Probabilidad ship 65-70% inferida** (infra conocida, no prompt engineering, partnerships paralelos).

#### Riesgos y mitigaciones

| Riesgo | Probabilidad | Mitigación |
|---|:-:|---|
| Siigo lanza alertas nativas SRI antes de mes 9 | 25-35% | Pivote rápido del Radar module a Vertical AI Compliance LATAM (mantener Shopify sync) |
| Partnership Siigo no cierra en 2-3 sem | 40% | v1 solo Alegra + CSV upload (plan B funcional) |
| Firma XAdES-BES Uanataca API falla | 15% | Fallback Eclipsoft o Veronica.ec |
| Tiendanube expansión encuentra fricción LATAM | 30% | Priorizar AR (Tiendanube home) mes 6-9 antes que MX/CO |
| Contadores flat-fee son segmento <30% del total EC | 50% | TAM ajustado: 200-500 contadores flat-fee realista; ARR base USD 290-336K adecuado |

**Kill-switches pre-comprometidos:**

- **KS-1 (Siigo nativo)**: si Siigo anuncia alertas anulación nativas en 90 días post-launch, pivote del Radar module a Vertical AI Compliance LATAM en 60 días manteniendo base Shopify sync.
- **KS-2 (warm list)**: si 3 de 5 contadores flat-fee piloto no confirman WTP USD 79+ workspace en entrevistas pre-código, pivote a Compliance 360 (LOPDP + Multi-Sede).
- **KS-3 (expansión LATAM)**: si penetración EC <20 contadores en mes 4, congelar expansión LATAM y focus EC + Colombia via warm list existente.

#### Upside 12m / 24m

| Escenario | Prob | MRR mes 12 | ARR mes 12 | ARR mes 24 |
|---|:-:|---|---|---|
| **Best** | 10% | USD 80K | USD 960K | USD 2.5M (expansión LATAM exitosa) |
| **Base** | 55% | USD 24-28K | USD 290-336K | USD 780K-1M |
| **Downside** | 25% | USD 5-7K | USD 60-85K | USD 180K |
| **Catastrophic** | 10% | USD 1-2K | USD 15-25K | Cerrar pivote Compliance 360 |

#### Por qué sobrevivió 10 vueltas

- **V1**: sus componentes (Shopify→SRI y Radar SRI) estaban en el Top 3 V1 como candidatos separados. Shopify #2 V1, Radar #3 V1.
- **V2 Iter 12**: Shopify HERIDO (buyer real = contador flat-fee), Radar MUERTO standalone (contador por hora no paga).
- **V2 Iter 17**: Combinación D emerge con score 8.8 (el más alto del ejercicio). Re-identificación del buyer resuelve problemas letales de ambos componentes.
- **V3**: no re-evaluado primarily (V3 se enfocó en Top 3 V2 global).
- **V4**: refuerzo implícito (MESA Shopify detectada como competencia tangencial, no directa; Tiendanube 180K tiendas LATAM validated).
- **V5**: no simulado explicitly (V5 simuló Top 3 V2 global); inferencia scope 12d factible 65-70%.
- **V8**: nombrado explícitamente como **pivote ganador** si Proposal/UX Critique fallan (§3.7: "Qué habría construido en cambio"). Warm-path real, competencia Siigo no tan rápida como Figma/Vercel.
- **V9**: score consolidado V9 7.05 (#2 por robustness + escenario C 35% probable).

---

### 3.3 #3 — Designer Pack MCP (hedge asimétrico)

**One-liner:** Pack gratuito de skills/plugins para Claude Code optimizado para UX/UI designers (Figma MCP servers, design token parsers, screenshot+annotation workflows, accessibility audits). Distribución gratis via marketplace oficial Anthropic (10M+ users, auto-update ON). Paid expansion USD 29-49/mo en sitio propio como tier "Pro" con MCP servers privados.

#### Explícamelo simple

> Imagínate a Raj, UX designer en una startup de Series B en San Francisco. Usa Claude Code diariamente. Sabe que hay un marketplace de Anthropic con plugins y MCP servers, pero los que existen están hechos por devs para devs: "Frontend Design" tiene 662,000 instalaciones pero está pensado para crear HTML/CSS bonito rápido, no para el workflow designer-first.
>
> Raj quiere cosas diferentes:
>
> - Importar su Figma file y que Claude use los tokens de colores/tipografía de su design system al generar UI.
> - Tomar screenshot de una pantalla de su app de producción y pedir "hazla accesible (WCAG AA)".
> - Parsear un Dribbble shot y pedirle a Claude "usa esta estética pero para mi app SaaS".
> - Generar variantes de un componente con Anthropic Skills hechos por otro designer con taste.
>
> Con Designer Pack MCP, Raj va al marketplace, tipea "design", encuentra el pack free con 4.9 estrellas y lo instala con un click. Auto-update ON: cada vez que Danilo mejora algo, todos los Rajs del mundo lo reciben automáticamente. El pack tiene 15 skills + 8 MCP servers. Todo gratis, todo open source.
>
> Raj lo usa 3 semanas, encanta, ve que hay un tier Pro USD 39/mo con MCP servers privados (ej: server que conecta directo a su Figma Enterprise + servers para auditar WCAG con modelo fine-tuned). Paga. Raj también se entera de que Danilo dicta un curso "Designing with Claude Code" USD 297 y se inscribe (es el tercer ingreso del pack).
>
> A los 6 meses, Danilo tiene 25K instalaciones gratis del plugin (top 1 en categoría designer), 180 suscriptores Pro = USD 7K MRR, y ha vendido 120 cursos = USD 35K one-time. Total asset 6 meses: USD 77K en trabajo de 15-20h/semana compatible con otro producto en paralelo.

**Pitch 30 segundos (Raj a otro designer en un cafecito de SF):**

> "Bro, si usas Claude Code, instala el Designer Pack. Tiene skills hechas por otro designer, entiende Figma tokens, parsea screenshots, hace WCAG audits. Es gratis, auto-update, el tipo que lo hizo tiene buen taste. Yo pago el Pro por los MCP servers privados, pero con el gratis ya haces mil cosas."

#### Tesis de inversión

*Marketplace Anthropic es un canal real con tracción dura verificada.* 150+ plugins, auto-update ON por default a 10M+ users Claude Code, plugin #1 "Frontend Design" acumula 662,133 installs. Submission form público. **Es un App Store real con hockey-stick.**

*Fit cliente 10/10 — Danilo es el author-arquetipo.* Designer-native tools hechas por designer. Taste visual es el moat (no replicable por dev generic).

*Downside cero, upside asimétrico.* 30-40h de trabajo (no 12 días completos). Si Anthropic nunca activa paid plugins, el pack sirve como credibility asset + lead gen para consultoría UX (USD 8-15K/mo) + course launch (USD 30-80K one-shot). Si Anthropic activa paid plugins en 6-12 meses (probabilidad 30-50% basado en roadmap), monetiza instantly a 500-3,000 users pagantes.

*Compatibilidad paralela total.* No compite con #1 Paperplane ni #2 Combinación D. Puede ejecutarse en paralelo 10-15h/sem sin stress de runway.

#### Buyer persona

- **Nombre:** Raj Patel (o María, Ana, Carlos — no importa).
- **Rol:** UX/UI designer trabajando con Claude Code diariamente.
- **Contexto:** ya usa Claude Code, ya sabe qué es MCP, ya evaluó plugins del marketplace. Segment identificable 330-530K users designer-adjacent (V2 estimado).
- **Dolor:** plugins del marketplace están hechos por devs para devs. No hay designer-native workflow con taste visual.

#### Pricing

| Tier | Precio | Distribución | Inclusión |
|---|---|---|---|
| **Free** | USD 0 | Marketplace Anthropic | 15 skills + 8 MCP servers designer-focused, auto-update |
| **Pro** | USD 29/mes o USD 49/mes | Sitio propio | MCP servers privados (Figma Enterprise connector, WCAG fine-tuned audit, style guide custom) + 1:1 Slack Connect con Danilo |
| **Team** | USD 99/mes | Sitio propio | Todo Pro + 5 seats + shared config team design system |

**Monetización indirecta adicional:**

- **Course "Designing with Claude Code"** USD 197-397 one-shot, mes 3-4. Target 80-200 ventas = USD 16-80K.
- **Consulting referrals** del pack top-1: 2-3 gigs/mes × USD 8-15K/mo retainer = USD 16-45K/mo upside mes 6.

#### GTM primario

1. **Submission al marketplace Anthropic** (free tier) — día 1 de ejecución. Review ~1-2 semanas.
2. **Twitter thread** "I built a designer-first Claude Code pack in a weekend" con demos visuales.
3. **Reddit r/ClaudeAI + r/UXDesign + Hacker News Show** — "Show HN: Designer-first Claude Code plugins with 15 skills".
4. **Design Twitter DMs** a Tobias van Schneider, Steve Schoger, Meng To (3-5 designers con audience).
5. **Cross-promo con usuarios Claude Code** top plugins — partnership silent sin formal deal.
6. **Monetización paralela:**
   - Mes 2-3: abrir paid tier en sitio propio con MCP servers privados.
   - Mes 3-4: lanzar course "Designing with Claude Code" via Teachable o Maven.
   - Mes 6: consulting inbound de referrals del pack top-1.

#### Scope (30-40h en 4-5 días, NO 12 días completos)

- Day 1: definir scope del pack (15 skills + 8 MCP servers); diseño de branding + docs — 8h.
- Day 2: build 8 MCP servers core (Figma tokens, screenshot+annotation, WCAG audit, Dribbble parser, color extractor, typography analyzer, accessibility checker, design system linter) — 10h.
- Day 3: build 15 skills (SKILL.md files con prompts curados + examples + workflows) — 10h.
- Day 4: docs hermosos (GitBook o Mintlify) + submission marketplace + demo video — 8h.
- Day 5: paid tier sitio propio + pricing page + Stripe + 3 MCP servers privados — 4h.

**Probabilidad ship: 90%+** (scope pequeño, dominio 100% del cliente).

#### Riesgos y mitigaciones

| Riesgo | Probabilidad | Mitigación |
|---|:-:|---|
| Anthropic nunca activa paid plugins | 50% | Monetización indirecta (course + consulting + paid tier sitio propio) |
| Discovery marketplace bajo (pack queda <3K installs) | 30% | Twitter + HN + design community outreach mes 1-2 |
| Calidad del pack no llega top-1 categoría designer | 25% | Iteración constante basada en feedback; cliente es author-arquetipo con taste |
| Anthropic cambia términos del marketplace | 15% | Backup distribution en GitHub + sitio propio |

**Kill-switches:**

- **KS-1 (adopción)**: si instalaciones <3K en mes 2 (proyección 5-15K semana 1 del plugin top-1 benchmark), pivotar 100% a consultoría + course y dejar pack en maintenance.
- **KS-2 (paid)**: si paid tier sitio propio <50 suscriptores mes 3, cerrar paid y focus en consulting inbound.

#### Upside 12m / 24m

| Revenue stream | Mes 12 base | Mes 12 upside | Mes 24 |
|---|---|---|---|
| Free plugin installs | 15K (credibility) | 50K | 100K+ |
| Pro tier paid | USD 2K MRR (180 × 29) | USD 10K MRR | USD 25K MRR |
| Course (one-shot) | USD 25K total | USD 80K | USD 150K |
| Consulting referrals | USD 40K/año | USD 120K/año | USD 250K/año |
| **Revenue total 12m** | **USD 90K** | **USD 310K** | **USD 600K+** |

Esto NO es ARR pure SaaS; es ingreso mixto indie. Compatible con #1 Paperplane en paralelo.

#### Por qué sobrevivió 10 vueltas

- **V2 Iter 13**: emergió como hallazgo fresco del marketplace Anthropic con 662K installs proof de demanda. Score 7.00 hedge condicional.
- **V4 Oportunidad Q**: score 7.5 con MCP servers extension. Merge con V2 #4.
- **V8**: nombrado como "qué habría construido en cambio" si Paperplane fracasara. Fit 10/10 + feasibility 10/10 + upside asimétrico.
- **V9**: #6 en ranking puro pero **ganador en EV ponderado por escenarios (6.6)**. Hedge bajo-riesgo compatible con todo.

---

## 4. Matriz de decisión 3×3

El cliente decide el #1 real según su perfil. La matriz abajo rota el ranking.

### 4.1 Matriz principal: Audience × Runway

|  | **Runway <6 sem (crisis)** | **Runway 6-24 sem (medio)** | **Runway 24+ sem (largo)** |
|---|---|---|---|
| **Audience Sí (1,500+ engaged USA/EU)** | **Consultoría productizada EC** (USD 1.5-2.5K × 2-3/mes) + **Paperplane** como side-project 15-20h/sem. NO Proposal AI puro. | **Proposal & Scope AI** como #1 ganador (score V2 8.15, buyer ideal, flat pricing moat, agency-influencer partnerships activables). Upside USD 1.25-2.5M ARR 24m. | **Proposal AI + Paperplane en paralelo** (umbrella brand "Paperplane"). Apuntar a YC S27 mes 6 con tracción USD 15-30K MRR. |
| **Audience Algo (500-1,500)** | **Consultoría productizada EC** + **Combinación D** como MVP warm-list 15-20h/sem. Construir audience 3 meses después. | **Combinación D** como #1 LATAM ganador (warm-path accesible, TTR 14-30d) + **Paperplane** como side-project para audience building gradual. | **Paperplane** como #1 principal + **Combinación D** como hedge LATAM + **Compliance 360** (Enregla Multi-Sede + LOPDP) como anchor regulatorio. |
| **Audience No (<500)** | **Consultoría productizada EC** + empleo UX remoto backup. Acepta que sin audience + sin runway = no es escenario de founder puro. | **Combinación D** como #1 (warm list Enregla accesible, LATAM anchor) + **Designer Pack MCP** como hedge paralelo 10-15h/sem. **Paperplane queda como #3 side-project.** | **Vertical AI Compliance LATAM** (triple-wedge EC+PE+CL) si cliente tolera complejidad regulatoria + levanta USD 20-30K setup O **Combinación D + Compliance 360** bundle. |

### 4.2 Caso especial — Escenario E (side-project con empleo paralelo)

Si el cliente acepta empleo full/part-time remoto USA/EU (USD 4-8K/mo) como runway ilimitado:

- **Ganador:** **Designer Pack MCP** (30-40h work, compatible 10-15h/sem post-empleo) + **Enregla Farma** (Multi-Sede + ARCSA + Difare) como medium-burn con cadencia lenta.

### 4.3 Matriz secundaria: Temperamento × Candidato

| Perfil | Paperplane | Combinación D | Designer Pack MCP |
|---|:-:|:-:|:-:|
| **Disciplinado** (ejecuta playbooks) | SÍ óptimo (dev-first playbook V7 denso) | SÍ óptimo (warm outreach + FB + YouTubers) | MARGINAL (playbook informal) |
| **Explorativo** (iterativo) | SÍ (iterate templates + features) | MARGINAL (warm list rigidity) | SÍ óptimo (iteración marketplace constante) |
| **Cauto** (evita riesgo) | SÍ (downside floor alto) | SÍ (TAM LATAM predecible) | SÍ (downside cero) |

### 4.4 Lectura práctica

- Si Danilo responde **"Audience No + Runway 6-24 semanas"** (el escenario más probable — 35% de distribución V9): **Combinación D #1 + Designer Pack MCP hedge paralelo + Paperplane como side-project #3**. Esta es la recomendación V10 default.
- Si Danilo responde **"Audience Sí + Runway Largo"** (10-15% probable): **Proposal AI #1 + Paperplane #2** (umbrella brand). Ejecución full-time + partnerships.
- Si Danilo responde **"Audience Algo/No + Runway Largo"**: **Paperplane #1 principal + Combinación D hedge + Compliance 360 anchor regulatorio**.

---

## 5. Plan 12 días del #1 (Paperplane)

### 5.1 Pre-flight Day 0 (domingo, 4-6h intermitentes)

**Objetivo:** dejar la plumbería no-código lista para que Day 1 sea 100% construcción.

- Domain `paperplane.dev` o `getpaperplane.com` (Namecheap USD 15/año).
- Supabase Pro (USD 25/mes), Vercel Pro (USD 20/mes), Anthropic prepago USD 50, Stripe Atlas USA LLC iniciado (USD 500 setup, 5-10 días), SignWell skip (no e-sig en PDF API), Resend USD 20/mes, Sentry free, Fly.io USD 25/mes para Chromium.
- Teaser Twitter/LinkedIn: "Building Paperplane: React Email for PDFs. 12 days Claude Code."
- Identificar 5 warm leads indie devs (Twitter + IndieHackers).
- Decidir naming final + trademark quick check.

**Bloqueador latente crítico:** Stripe activation. Si no está por Day 9, Plan B Paddle MoR.

### 5.2 Day-by-day plan

**Day 1 (lunes) — Infra + auth + schema — 10h. Riesgo 2/5.**
- Objetivo: repo vivo, auth Supabase Google OAuth, schema multi-tenant con tablas `workspaces`, `templates`, `renders`, `api_keys`, `webhooks`, RLS policies.
- Kill-switch: si RLS policies no pasan cross-tenant test al final del día, posponer email/password signup a Day 2. Solo Google OAuth MVP.
- Plan B: si Supabase storage bucket config falla, usar R2 Cloudflare como fallback (ambos OK para MVP).

**Day 2 (martes) — API keys + rate limiting + docs scaffolding — 10h. Riesgo 2/5.**
- Objetivo: usuario puede crear API key, revocarla, ver usage. Upstash Redis rate limiting configurado. Docs Mintlify base con quickstart.
- Kill-switch: si Upstash Redis no responde <50ms p95, fallback a Supabase row-based rate limiting (más simple, más lento, suficiente MVP).

**Day 3 (miércoles) — Chromium render engine — 10h. Riesgo 3/5 (día crítico técnico).**
- Objetivo: Fly.io machine con Chromium headless running, minInstances=1, POST `/render` acepta HTML string + devuelve PDF bytes. Latencia target <1.5s p95.
- **Kill-switch crítico:** probar esto PRE-day-1 (Day 0) con un spike de 2-3h. Si cold starts >4s consistentemente, pivote técnico a Browserless.io API (externa, USD 49-249/mo, menos control pero funcional).
- Plan B: si Chromium en serverless falla, migrar a `@react-pdf/renderer` pure Node (no Chromium); limita features pero funciona.

**Day 4 (jueves) — Template engine + 5 templates base — 10h. Riesgo 2/5.**
- Objetivo: React components + Tailwind → PDF via render engine. 5 templates base bien diseñados (invoice premium, receipt Apple-style, contract simple, report analytics, event ticket).
- Kill-switch: si template-to-PDF conversion produce output feo (fuentes mal, spacing raro), simplificar a HTML+inline-CSS temporal hasta Day 7.

**Day 5 (viernes) — Storage + retrieval + logs — 8h. Riesgo 1/5.**
- Objetivo: PDFs generados se guardan en R2/Supabase Storage, URL firmada con expiración. Logs table populated per render con metadata.
- Plan B: signed URLs no requeridos MVP; URLs públicas temporales aceptables.

**Day 6 (sábado, opcional) — Webhook async + 10 templates adicionales — 10h. Riesgo 2/5.**
- Objetivo: API endpoint async mode devuelve `render_id` inmediatamente, webhook POST cuando termina. 10 templates adicionales (total 15).
- **Checkpoint:** si Day 1-5 tienen deuda técnica acumulada, usar Day 6 para cleanup y saltar async mode a Day 11.

**Day 7 (lunes) — Dashboard UI — 8h. Riesgo 2/5.**
- Objetivo: UI con templates list, renders log con filtros, API keys management, usage metrics básico.
- **Founder shine:** aquí el UX design del cliente importa. Dashboard debe verse premium (no "otro dashboard shadcn default").

**Day 8 (martes) — SDK wrappers + code examples — 8h. Riesgo 1/5.**
- Objetivo: npm package `@paperplane/sdk` (TypeScript) + Python package. Quickstart con copy-paste code en docs.
- **NO es el día crítico aquí** (contraste brutal vs Proposal AI Day 8 Slack OAuth).

**Day 9 (miércoles) — Stripe metered billing — 8h. Riesgo 3/5.**
- Objetivo: checkout session, webhook `customer.subscription.updated` + `invoice.created`. Metered usage reporting (docs rendered/mo). Tier upgrade automático.
- **Kill-switch Stripe:** si Stripe account aún pending por Ecuador factor, Plan B Paddle MoR (cambio 4h migrating SDK). Decidir mañana Day 2.

**Day 10 (jueves) — Docs developer-grade + landing — 10h. Riesgo 2/5.**
- Objetivo: Mintlify/Fumadocs docs con 10+ páginas (quickstart, templates gallery, API reference, self-hosting guide hypothetical). Landing page con hero, pricing, FAQ.

**Day 11 (viernes) — QA end-to-end + beta testers — 8h. Riesgo 2/5.**
- Objetivo: 3 beta testers (warm indie devs) invitados con free Pro 3 meses. Bugs triage + fix críticos. Loom demo 60s final.
- Kill-switch: si QA revela bug crítico en Stripe webhook, Day 12 launch se postpone a Day 13.

**Day 12 (sábado o lunes siguiente) — Launch — 4-6h planned + 4-6h reactive.**
- HN Show post: "I built React Email, but for PDFs (12 days Claude Code)" — timing 8-9am PST.
- GitHub OSS `paperplane-react-pdf` library release (MIT license).
- Twitter thread con GIFs de 5 templates.
- Product Hunt submission schedule para week +2.
- Email warm list (30 indie devs).
- LinkedIn post.
- Monitoring Sentry + Stripe + Supabase + Fly.io dashboards open all day.

### 5.3 Kill-switches tempranos obligatorios

**Universal (aplica a todos los días):**
- Si cualquier día consume >12h reales (no 10h planeados + 2h buffer), cortar scope del día siguiente.
- Si 2 días consecutivos con riesgo >3/5 activated, pausar medio día para architecture review.

**Específicos Paperplane:**
- **KS-Stripe (Day 2)**: si Stripe Atlas LLC no está en review status activo, switch inmediato a Paddle como Plan B.
- **KS-Chromium (Day 3)**: si Fly.io render p95 >4s, pivote a Browserless.io o `@react-pdf/renderer` pure.
- **KS-Templates (Day 4-6)**: si templates iniciales se ven genéricos, pausar features y dedicar 4h de polish visual antes de seguir.
- **KS-Stripe fallback (Day 9)**: si Stripe activation still pending, launch con "paid waitlist" + manual Stripe invoice a primeros 10.

### 5.4 Plan B si Day 12 launch no sale con producto 100%

Los 3 escenarios más probables según V5/V8:

**Contingencia A (ship con scope reducido) — 45% prob:**
- Ship 7 de 15 templates en vez de 15. Marcar "20 more coming in weeks".
- Ship sin webhook async mode (solo sync). Agregar Day 14-16.
- Ship sin SDK Python (solo Node). Python Day 14-15.
- Launch como "beta" banner. Users forgiven.

**Contingencia B (delay 2-4 días) — 30% prob:**
- Shift launch a Day 14 o 16.
- Pre-launch más Twitter teasers durante delay.
- HN Show post sigue siendo el punto focal.

**Contingencia C (feature reduction mayor) — 15% prob:**
- Drop Chromium render, usar React-PDF pure (limita features pero ship).
- Drop tier Pro, solo Hobby USD 19 + Starter USD 49 MVP.
- Reposition "Paperplane MVP: only HTML templates, React components coming Q3".

**Contingencia D (delay catastrófico, pivote) — 10% prob:**
- Abrir el codebase como OSS + pivote a Designer Pack MCP + consulting.
- Acepta que Paperplane v1 murió; lessons learned para Paperplane v2.

---

## 6. Los 10 hallazgos más valiosos de las 10 vueltas

Los meta-insights que emergieron cruzando las vueltas. Cada uno con la evidencia que lo sustenta.

### Hallazgo 1 — Annual upfront con 20% discount es el mecanismo más subestimado del ejercicio

- **Evidencia:** V2 Iter 18 ("3 clientes DPOaaS anuales = USD 30K = runway B → D"). V6 §1.D modelado con math detallado (15-20 annual clients = USD 15-25K cash = 4-7 meses runway extra). V7 estrategia #1 de cash flow impact dias 1-30.
- **Implicación:** cualquier plan debe push annual upfront desde día 1. No táctica opcional; estructural.

### Hallazgo 2 — Audience global USA/EU del cliente dicta el ranking

- **Evidencia:** V3 §1.7 ("warm-path EC→USA/EU DOESN'T EXIST natural"). V7 §Conclusiones ("Proposal AI y UX Critique NO son viables part-time sin audience"). V8 §4.B ("60-75% probabilidad de fracasar juntos si sin audience"). V9 §4.2 Verdad Meta 2.
- **Implicación:** la pregunta de audience es la carta más importante del juego. Rota el Top 3 entero.

### Hallazgo 3 — Los mejores platform plays no son "junta 2 cosas" sino "desegmenta una persona"

- **Evidencia:** V2 Iter 17 Combinación D (Shopify+Radar al contador flat-fee) score 8.8 (el más alto). V8 §3.7 valida el patrón. Re-identificación del buyer resuelve problemas letales de ambos componentes solos.
- **Implicación:** pensar combinaciones por persona unificada, no por features juntadas.

### Hallazgo 4 — 12 días con scope-reducido desde el diseño, no por emergencia en Day 10

- **Evidencia:** V5 probabilidad ship 55%/75%/65% para Proposal/PDF/UX Critique; scope cuts suben Proposal a 75%. V5 §B 12 cuts listados.
- **Implicación:** el plan tiene que ser scope-reducido desde el diseño. Los cuts son features, no bugs.

### Hallazgo 5 — El Top 3 V2 tenía sesgo "Claude-Code-researcher-adversarial" > "UX-designer-solista-sin-audience"

- **Evidencia:** V9 §4.6 Verdad Meta 6. V8 §1.5 lección más dura ("yo entendía el producto. Pero el buyer no era yo"). V9 reconfigura Top 3 por robustness.
- **Implicación:** el producto que el cliente REALMENTE puede ejecutar ≠ el que maximiza score adversarial.

### Hallazgo 6 — "Cero competencia directa" es señal de mercado inmaduro, no de ventaja defensible

- **Evidencia:** V8 §3.5 lección más dura UX Critique ("la razón por la que Vercel/Figma no tenían feature nativo era que no valía la pena para ellos integrarlo todavía"). V4 confirma Vercel Agent lanzó oct 2025 exactamente sobre el gap que V2 identificó como "cero competencia".
- **Implicación:** cuando validas un mercado con tracción, los incumbents ven la señal y priorizan el roadmap. Ventana real 6-12 meses, no 18-24.

### Hallazgo 7 — AI vision con precision <80% tiene retention problem inherente

- **Evidencia:** V8 §3.5 lección UX Critique ("false positives matan retention"). V6 §3.B margen 70% vs 88% otros candidatos por Claude vision cost.
- **Implicación:** productos AI que dependen de judgment calls del modelo tienen precision floor alto que Claude no alcanza todavía consistently.

### Hallazgo 8 — Stripe Atlas USA LLC es pre-requisito no-negociable desde Ecuador

- **Evidencia:** V5 §Day 0 ("5-60% probabilidad de delay 2-7 días hábiles sin USA LLC. Existencial"). V6 §1.I.3 (Stripe NO acepta cuentas directas desde Ecuador).
- **Implicación:** LLC iniciada ANTES de Day 0 o Plan B Paddle como fallback. No es decisión de Day 5.

### Hallazgo 9 — Payback <2 meses es el señalizador de producto viable solista

- **Evidencia:** V6 comparativa — Proposal AI 2.9 meses (mediano), PDF API 1.4 meses (el mejor), UX Critique 0.8 meses per seat (mejor por métrica pero menor ARR).
- **Implicación:** payback largo mata flujo de caja del solista. Priorizar payback short-term sobre LTV long-term en elección de producto.

### Hallazgo 10 — Los 3 failure modes dominantes cross-candidato: canal compartido, vitamin disfrazado, copy por incumbentes en 6-12m

- **Evidencia:** V8 §4.B identifica los 3 riesgos estructurales compartidos del Top 3 V2.
- **Implicación:** el Top 3 final debe diversificar canal (1 global + 1 LATAM + 1 hedge), no concentrarlo (3 globales). Esta es la meta-decisión que V10 implementa.

---

## 7. Lista de descartados con razón de muerte

23 candidatos evaluados en 10 vueltas + 19 iteraciones. 20 descartados (3 sobreviven al Top 3 final). Razones:

### 7.1 Descartados V1 (mantienen descarte en V10)

| # | Candidato | Razón de muerte |
|---|---|---|
| 1 | **Dashboard obligaciones PyME EC** | Contador da el servicio gratis en retainer. Sin WTP independiente. Score 5.4 MUERTO. Resucita solo como lead magnet freemium en Combinación C. |
| 2 | **Third-party risk UAFE** | Ciclo B2B enterprise 3-8 meses incompatible con runway + 5 scrapers frágiles + riesgo legal del scraping + Plutto YC entrando con funding. MUERTO. |
| 3 | **Voice AI vertical español LATAM** | 30+ competidores globales con funding Series A+ + 15+ LATAM + costo variable Vapi/Retell USD 0.08-0.15/minuto mata margen tier entry. MUERTO. |
| 4 | **Facturador RIMPE móvil** | Firma XAdES-BES es monstruo técnico 25-40h sin librerías maduras + saturación 10+ productos locales USD 5-15/mes + pricing floor destruye margen. MUERTO. |
| 5 | **IESS Auto-Aviso** | 5 competidores activos + scraping IESS frágil + captcha + VPN/proxy cost USD 30-80/mes/cliente destruye margen. MUERTO. |
| 6 | **Ecuador Inc. (Stripe Atlas EC)** | Requiere abogado socio + convenio bancario + 5-15 días reales (no 72h) + ops humanas convierte SaaS+BPO con margen 40-60%. MUERTO. |
| 7 | **Inbound email API (patrón Resend)** | Resend ya lanzó Inbound Emails Q3-Q4 2025. Ventana cerrada. MUERTO. |
| 8 | **Property management LATAM** | Edifito domina LATAM con 4,000+ conjuntos + 15 jugadores activos EC + 20 años switching costs. MUERTO. |

### 7.2 Descartados V1 pivots globales iter-07

| # | Candidato | Razón de muerte |
|---|---|---|
| 9 | **Vanta-lite USA SMB state privacy** | 20+ competidores seed-Series A + Vanta/Drata bajaron pricing a SMB + lawyer USA USD 400-600/h requerido = USD 12-30K validación vs USD 200-500 en EC + ops USA 2-4 meses. MUERTO. |
| 10 | **Enregla Multi-Sede USA franchisee licensing** | Harbor Compliance + CorpNet con 15-20 años dataset granular + franchisors ciclo enterprise 18-24 meses + taxonomy 500-1K permit types requiere USD 20-70K legal research. MUERTO. |

### 7.3 Sobreviven solo en combinación/condicional

| # | Candidato | Estado |
|---|---|---|
| 11 | **ARCSA farmacias standalone** | MUERTO standalone; resucita solo en fusión "Enregla Farma" escenario E side-project. |
| 12 | **Enregla Multi-Sede** | Score V1 7.8 el más alto V1, pero ciclo B2B enterprise incompatible con runway <6m. Sobrevive solo en Compliance 360 bundle (Multi-Sede + LOPDP) escenario D runway largo. |

### 7.4 Descartados V2 adversarial

| # | Candidato | Razón de muerte |
|---|---|---|
| 13 | **Radar SRI standalone** | Probabilidad alta Siigo lanzó alertas nativas 2025-2026. Moat técnico 2-3 semanas copy. Out-group friction cliente no-contador. Economía revenue-share no cierra. MUERTO. Resucita solo como módulo Combinación D. |
| 14 | **Privacy-Ops regional 6-país LATAM** | Requiere 24-36 semanas + USD 50-100K capital + equipo 5-10 personas. No es 12 días solista. MUERTO. |
| 15 | **Contador Superpowers (Twin) como Top 3** | Posicionamiento frontal competitive con Siigo Contador (43K users + 30 años). Hereda problemas Radar con mayor ARPU sin resolver moat. MUERTO. |
| 16 | **LOPDP + PDF API combo (V2 Iter 17 Comb A)** | Buyers opuestos, canales opuestos, cross-sell <5%, scope 200h imposible. Score 3.4. MUERTO. |
| 17 | **Status + Changelog + Docs AI APIs bundle (Comb G)** | TAM nicho insuficiente + Mintlify domina docs hosting. MUERTO. |

### 7.5 Descartados V3-V9 por evidencia primaria o market scan

| # | Candidato | Razón de muerte |
|---|---|---|
| 18 | **Proposal & Scope AI (V2 #1)** | V3 warm-path EC→USA/EU DOESN'T EXIST natural. V4 Qwilr AI + PandaDoc AI acortaron ventana a 9-14m. V7 45-60h/sem full-time sin audience. V8 Modo 1 vitamin-disfrazado-de-painkiller (32% prob). **Queda como alternativo condicional #1 si cliente confirma audience. No en Top 3 final.** |
| 19 | **UX Critique Agent (V2 #3)** | V4 Vercel Agent lanzó oct 2025 AI code reviews nativos (ROJO CRÍTICO). V6 gross margin 70% por Claude vision cost. V8 false positives matan retention (30% prob) + Figma/Vercel feature nativo (22% prob). **Cae de #3 a #4 post-V4.** |
| 20 | **Vertical AI Compliance LATAM (NUEVO V4)** | Score V4 7.6, score V9 7.20. **Sobrevive como alternativo condicional escenario E** (tolerancia regulatoria + runway largo + setup humano USD 20-30K). No en Top 3 principal por dependencias operativas. |
| 21 | **CreatorOps para LinkedIn/X creators (V4 Oport T)** | Score 7.0. Fit 7/10. Pivote V2 #1 a vertical creator vs agency. Alternativo solo si V3 confirmaba acceso creator community > agency community. Descartado. |
| 22 | **PCI DSS SAQ Light (V4 Oport V)** | Score 7.1. Fit 6/10. Side-project hedge paralelo posible con Paperplane, pero no Top 3. Descartado como principal. |
| 23 | **Enregla Farma** | Canal Difare 8-14 meses viable solo con runway ilimitado. **Sobrevive solo como ganador escenario E side-project con empleo full-time paralelo.** No en Top 3 default. |

---

## 8. Qué hacer en las próximas 24 horas

Lista accionable inmediata. Priorizada por criticalidad.

### 8.1 Decisiones del cliente (1-2h)

1. **Responder la pregunta de audience** honestamente: ¿cuántos followers Twitter/LinkedIn USA-EU engaged tengo HOY? Número concreto, no aspiracional.
   - Si ≥1,500 → pivote a Proposal AI como #1 (escenario A de la matriz §4).
   - Si 500-1,500 → Paperplane #1 + Combinación D #2 (escenario B).
   - Si <500 → Combinación D #1 + Paperplane #3 side-project + Designer Pack MCP hedge (escenario C, el más probable).

2. **Responder la pregunta de runway** honestamente: ¿cuántas semanas de vida austera tengo sin MRR del producto?
   - <6 sem → consultoría productizada primero, producto después.
   - 6-24 sem → escenario B o C según audience.
   - 24+ sem → escenario largo (Proposal AI o Vertical AI Compliance LATAM).

3. **Responder la pregunta de temperamento**: disciplinado (ejecuta playbooks), explorativo (iterativo), o cauto (evita riesgo). Rota matriz §4.3.

### 8.2 Acciones técnicas (2-4h)

4. **Iniciar Stripe Atlas USA LLC hoy** (Firstbase.io, USD 500 setup, 5-10 días hábiles). Es pre-requisito para Day 9 de cualquier candidato con SaaS pricing. Sin LLC, Plan B Paddle MoR.

5. **Registrar dominio del #1 elegido** (USD 15/año Namecheap/Porkbun). Candidatos de nombres:
   - Paperplane: `paperplane.dev`, `getpaperplane.com`, `usepaperplane.com`.
   - Combinación D: `enrellena.com`, `contador.pro`, `flatfee.ec`.
   - Designer Pack MCP: `designer-pack.dev`, naming menos crítico (distribución marketplace).

6. **Verificar Chromium cold starts Fly.io con spike de 2h** (si Paperplane). Si p95 >4s, Plan B Browserless.io (externo, USD 49-249/mo). **Esta validación técnica evita desastre Day 3.**

### 8.3 Acciones GTM pre-launch (2-3h)

7. **Teaser público Twitter/LinkedIn**: "Building [product name]: React Email for PDFs (o workspace contador e-commerce EC). 12 days Claude Code. Follow along." Foto de pantalla vacía de Cursor/Claude Code.

8. **Identificar y emailar 5 warm leads** del candidato elegido:
   - Paperplane: 5 indie devs con SaaS visible (Twitter + IndieHackers).
   - Combinación D: 5 contadores flat-fee EC (LinkedIn + grupo FB).
   - Designer Pack MCP: 5 UX designers con Claude Code install visible (Twitter + LinkedIn).

9. **Decidir PH hunter** (4-6 semanas antes de launch esperado): DM a Chris Messina, Kevin William David, o Aaron O'Leary con pitch breve.

### 8.4 Acciones personales (30min)

10. **Calendarizar kill-switch reviews**: Day 4, Day 8, Day 12 en Google Calendar con reminder. Sin calendarización, los kill-switches se olvidan.

---

## 9. Qué hacer en las próximas 2 semanas

Plan concreto semana-por-semana para el escenario más probable (Audience No + Runway Medio = Combinación D como #1 + Designer Pack MCP hedge). Si el cliente confirma otra celda del árbol, rotar.

### 9.1 Semana 1 (días 1-7) — Build MVP + pre-marketing

**Build (40-50h):**
- Days 1-6 del plan 12 días de Combinación D (infra → Shopify OAuth → Siigo API → Uanataca firma → UI sync → retries).
- Validación paralela: cada día final, 30-min call con uno de los 5 contadores flat-fee warm leads para mostrar progreso y ajustar scope.

**Pre-marketing (10-15h):**
- Day 1: Twitter + LinkedIn teaser + IndieHackers milestone post.
- Day 3: Loom demo 3-min del progreso + posts grupo FB contadores.
- Day 5: email a 15 contadores más (amplificación warm list via referrals de los primeros 5).
- Day 7: primer YouTuber contabilidad EC contactado para colab mes 2.

**Check-points:**
- Día 4: ¿cuántos waitlist signups orgánicos? Target 20+. Si <10, pivote táctico GTM.
- Día 7: ¿Siigo API partnership confirmado? Si no, v1 solo Alegra + CSV upload (plan B activo).

### 9.2 Semana 2 (días 8-14) — Launch + iterate

**Build (30-40h):**
- Days 7-12 del plan: Radar SRI módulo + Stripe workspace/per-empresa billing + landing + QA + launch.
- 2-3 beta testers activos con feedback continuo.

**Launch & GTM (15-20h):**
- Day 12: launch formal.
  - Post grupo FB "Contadores Públicos Autorizados del Ecuador".
  - Email a 30 contadores warm (los 5 iniciales + 25 ampliados).
  - LinkedIn post personal.
  - Post en IndieHackers + Reddit r/Ecuador + r/Colombia.
  - WhatsApp groups contadores (1-2 accesibles via referencias).
- Day 13-14: follow-up a los que mostraron interés + calls + onboarding primeros pagantes.

**Target métricas semana 2:**
- 10+ signups.
- 3-5 trials activos.
- 1-2 paid customers.
- USD 200-800 MRR inicial.

### 9.3 Paralelo todas las 2 semanas — Designer Pack MCP hedge (10-15h total)

- Semana 1: Day 1-2 (4h) definición scope pack + diseño branding + submission form marketplace Anthropic preparado.
- Semana 2: Day 10-12 (4-6h) build 5-8 MCP servers core + 8 skills + docs básico + submission al marketplace.

**Este es el hedge que corre en paralelo sin bloquear Combinación D.** Si Combinación D levanta, el Designer Pack MCP es side-project orgánico. Si Combinación D no levanta, el pack cubre runway con consultoría inbound.

### 9.4 Semana 3-4 post-launch (días 15-28) — Iterate & scale

**Si Combinación D MRR >USD 1K mes 1:**
- Focus 80% en crecimiento (más contadores, más tiendas, partnership Siigo formal).
- Designer Pack MCP submission approval (1-2 sem normal).
- Expansión plan mes 2: YouTubers contabilidad EC affiliate, newsletter BP-One colab, preparar Tiendanube AR integration.

**Si Combinación D MRR <USD 500 mes 1:**
- **Kill-switch activado**: discovery calls intensivo 2 semanas. Si no pivote claro, rotar a Vertical AI Compliance LATAM (Escenario E con setup regulatorio) O empleo remoto USA/EU paralelo.
- Designer Pack MCP se vuelve backup principal + consultoría UX (USD 3-5K/mo).

**Métricas target mes 1 fin (día 28):**
- Base case: 6-12 contadores pagantes × 20 empresas avg × USD 19 = USD 2.3-4.6K MRR.
- Upside: 20+ contadores = USD 8-15K MRR.
- Downside: 2-4 contadores = USD 500-1K MRR → kill-switch.

---

## 10. Apéndice — research preservada y enlaces cruzados

### 10.1 Cross-referencias a las 19 iteraciones previas

Para no perder investigación valiosa, cada candidato del Top 3 final tiene enlaces a las iteraciones que lo trabajaron.

**Paperplane (PDF Generation API):**
- V2 Iter 14 §Primitivas patrón Resend — emergió con score 8.6 como #1 primitivas.
- V3 Parte 2 — 5 entrevistas simuladas (Alex Chen, Siddharth Rao, Rahul Desai, Marcus Schäfer, Jen Kim).
- V4 §9.5 PDF API CONFIRMADO — Resend no se movió a PDF.
- V5 §F Variante PDF API day-by-day — 75% ship probability.
- V6 §CANDIDATO #2 — pricing + unit economics completos.
- V7 §CANDIDATO 2 — 30 warm leads, 10 influencers, 10 newsletters, 5 podcasts.
- V8 §2 — pre-mortem con 5 modos de fallo.
- V9 §2 — score V9 consolidado 7.65 (#1 robustness).

**Combinación D (Shopify+Radar contador flat-fee EC):**
- V1 §5.2 + §5.3 — Shopify→SRI y Radar SRI como candidatos separados.
- V2 Iter 12 — Shopify HERIDO, Radar MUERTO standalone.
- V2 Iter 17 §Combinaciones — **Combinación D score 8.8** (el más alto del ejercicio).
- V4 (implícito) — MESA Shopify competencia tangencial.
- V8 §1.7 + §3.7 — explicit "qué habría construido en cambio" como pivote ganador.
- V9 §5.3 — Escenario C (LATAM + runway medio) como #1.

**Designer Pack MCP:**
- V2 Iter 13 §AI-native dev tools — marketplace Anthropic 150+ plugins, 662K installs proof.
- V4 Oportunidad Q — MCP servers extension.
- V8 §2.7 — "qué habría construido en cambio" del fracaso de PDF API.
- V9 §6 — hedge ganador en EV ponderado 6.6.

### 10.2 URLs críticas preservadas

**Regulación y fuentes oficiales Ecuador (Combinación D):**
- SRI facturación electrónica: https://www.sri.gob.ec/facturacion-electronica
- Resolución NAC-DGERCGC25-00000017 (anulaciones día 7): publicada julio 2025.
- SPDP portal (LOPDP): https://www.spdp.gob.ec/

**Software contabilidad EC (Combinación D):**
- Siigo-Contifico: https://www.siigo.com/ec/planes/
- Alegra: https://alegra.com/
- Pardux (Shopify EC): https://pardux.com/
- Uanataca (firma electrónica remota): https://uanataca.com/
- Eclipsoft (firma electrónica backup): https://eclipsoft.com/

**Competidores Paperplane:**
- DocRaptor: https://docraptor.com/
- PDFShift: https://pdfshift.io/
- PDFMonkey: https://pdfmonkey.io/
- Bannerbear: https://bannerbear.com/ (founder Jon Yongfook @yongfook)
- Gotenberg (OSS): https://gotenberg.dev/
- Resend (React Email): https://resend.com/ (founder Zeno Rocha @zenorocha)

**Marketplace y distribución Designer Pack MCP:**
- Anthropic plugins: claude.com/plugins
- Plugin top-1 "Frontend Design": 662,133 installs benchmark.
- Submission form: claude.ai/settings/plugins/submit
- Platform docs: platform.claude.com/plugins/submit

**Comunidades EC (Combinación D):**
- Grupo FB "Contadores Públicos Autorizados del Ecuador": ~15-20K miembros.
- Grupo FB "Contadores Ecuador": similar.
- Grupo FB "Club del Contador Ecuador": ~8K miembros.
- YouTuber "El Contador Tributario": 30K+ subs.

**Comunidades dev/design (Paperplane + Designer Pack MCP):**
- Hacker News: https://news.ycombinator.com/
- Indie Hackers: https://indiehackers.com/
- Dense Discovery: https://densediscovery.com/
- Bytes newsletter: https://bytes.dev/ (Phil Amour @philamour)
- Console dev newsletter: https://console.dev/
- Supabase Discord: https://supabase.com/discord
- Vercel Discord: https://vercel.com/discord

**Agency-influencers (Proposal AI fallback):**
- Chris Do (The Futur, 2M+ audience): thefutur.com
- Brennan Dunn (Double Your Freelancing, 50K subs): doubleyourfreelancing.com
- Jonathan Stark (Ditching Hourly): jonathanstark.com
- Bureau of Digital (2K+ agency owners): bureauofdigital.com

### 10.3 Lista completa de 23 candidatos evaluados (V1-V10)

V1 (13):
1. LOPDP-in-a-box → DPOaaS sujetos obligados
2. Enregla Multi-Sede
3. Dashboard obligaciones PyME EC
4. ATS+Radar SRI
5. ARCSA farmacias
6. Third-party risk UAFE
7. Shopify→SRI sync
8. Voice AI vertical español LATAM
9. Facturador RIMPE móvil
10. IESS Auto-Aviso
11. Ecuador Inc.
12. Inbound email API
13. Property management LATAM

V2 nuevos (10):
14. Proposal & Scope AI agencies
15. PDF Generation API (Paperplane)
16. UX Critique Agent PR preview
17. Designer Claude Code Pack
18. AIOps for AI coders
19. Private Claude Code marketplace
20. Linear/Jira MCP ship-a-spec
21. Changelog-as-a-service
22. Notion MCP writer
23. AI receipt extraction API

V4 nuevos condicionales:
- Vertical AI Compliance LATAM
- AI COO for design/dev agencies (ext #1)
- PCI DSS SAQ Light
- Designer MCP Servers Pack (merged con #17)
- CreatorOps para LinkedIn/X
- Screenshot API (bundle con #16)

V2 combinaciones (8):
- A-H (D = ganador: Shopify+Radar al contador flat-fee).

### 10.4 Metodología meta-reflexión

El ejercicio 10 vueltas siguió patrón: V1 desk research → V2 adversarial + expansión ejes → V3 evidencia primaria simulada → V4 market scan fresco → V5 simulación ejecución día-a-día → V6 pricing + unit economics → V7 distribución táctica accionable → V8 pre-mortems forenses → V9 meta-análisis cross-vueltas → V10 síntesis final.

**Cada vuelta debía mover research de zona de especulación a zona de evidencia.** V1 fue teoría. V2 adversarial + ejes nuevos. V3 evidencia primaria. V4 confirmación market 2026. V5-V6 rigor ejecutivo + financiero. V7-V8 táctica + autopsia. V9 integración. V10 decisión.

**Palabras totales estimadas del ejercicio:** ~110K palabras distribuidas.

**Entregables finales V10:**
1. `vuelta-10-definitivo.md` (este documento, ~14K palabras).
2. `vuelta-10-definitivo.html` (compañero visual humano-readable).
3. `vuelta-10-deep-dive.md` (deep dive Paperplane, ~7K palabras).
4. `vuelta-10-mockups.html` (mockups visuales Paperplane).

---

## 11. Cierre — lo que este documento no hace

V10 NO:

- Fuerza una respuesta única como si la decisión fuera lineal.
- Ignora la heterogeneidad de escenarios del cliente.
- Repite verbatim lo que V3-V8 ya dijo (referencia, no duplica).
- Produce plan "optimista sin scope cuts" — es scope-reducido desde diseño.
- Garantiza éxito. Probabilidades honestas, no promesas.

V10 SÍ:

- Entrega Top 3 con justificación transparente por qué cada uno está donde está.
- Declara #1 tentativo (Paperplane) con caveat honesto (rota si audience o LATAM preference).
- Muestra los otros 2 como alternativos condicionales con condiciones explícitas.
- Ofrece árbol de decisión 3×3 para rotar según perfil real.
- Provee mockups + explicación simple + plan 12 días + kill-switches del #1.
- Habilita pivotar tempranamente con signals objetivas (60 signups semana 4, etc).
- Mantiene candidatos históricos como shortlist condicional (Vertical AI Compliance LATAM, Compliance 360, Enregla Farma).

**La decisión final es del cliente, no del investigador.**

V10 entrega información, matrices, mockups, plan, y kill-switches. Danilo decide con autonomía y confianza.

---

**Fin del documento maestro definitivo.**

**Próxima acción:** Danilo lee el HTML companion (`vuelta-10-definitivo.html`), revisa el deep dive (`vuelta-10-deep-dive.md`) y los mockups (`vuelta-10-mockups.html`), responde honestamente las 3 preguntas pivotales (audience, runway, temperamento), elige la celda de la matriz §4, y empieza Day 0.

Sin V11. Este es el cierre del ejercicio.
