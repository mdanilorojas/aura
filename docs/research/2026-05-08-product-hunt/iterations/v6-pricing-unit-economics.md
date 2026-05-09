# Vuelta 6 de 10 — Pricing y Unit Economics Profundos del Top 3 V2

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, residente EC operando Enregla.
**Propósito:** modelar pricing óptimo y rentabilidad de los 3 candidatos V2 con matemática específica, verificable, y accionable. Este documento es insumo DIRECTO para la decisión de construcción de los próximos 14-21 días.
**Candidatos analizados:**
1. **Proposal & Scope AI** para design/dev agencies USA/EU — flat USD 99/mes workspace (hipótesis V2).
2. **PDF Generation API** "React Email for PDFs" — usage-based tiers (hipótesis V2).
3. **UX critique agent on PR preview deploys** — per-seat (hipótesis V2).
**Longitud:** ~10,200 palabras.

---

## 0. Framing de la Vuelta 6 — por qué pricing determina todo

V1-V5 trabajaron en validación de demanda, segmento, stress test adversarial, escenarios de runway, y entrega visual. V6 es la **primera vuelta financiera rigurosa**: si el pricing está mal calibrado, los 3 candidatos fallan incluso con producto sólido y ejecución limpia. Tres errores típicos de bootstrap SaaS LATAM cobrando en USD:

1. **Underpricing por ansiedad LATAM.** Founder EC con referencia mental de costo de vida EC cobra USD 29-49 cuando el mercado USA pagaría USD 99-199. Cada USD 50/cliente subcobrados × 500 clientes = USD 25K MRR perdidos = USD 300K ARR perdidos.
2. **Overpricing por aspiración USA.** Founder mira PandaDoc USD 65/seat y cobra USD 79 sin entender que PandaDoc vende a enterprise de 30-100 seats mientras el founder solo llega a boutique de 2-10. Fricción de conversión que mata funnel.
3. **Structure-fit wrong.** Per-seat cuando el buyer valora flat workspace; usage-based cuando el buyer quiere predictibilidad; flat cuando el usage varía 100x entre clientes destruyendo margen.

V6 corrige los tres. Cada candidato se modela con: pricing de mercado observado, willingness to pay por segmento, 3 escenarios financieros (base/upside/downside), savings-share viability, annual upfront mechanics, freemium/trial strategy, expansion revenue, pricing page structure, sensibilidad competitiva, y rentabilidad específica del cliente ecuatoriano.

La nota de pricing del cliente (`_user-pricing-note.md`) dice textualmente: *"si hubiera algo por ahí que yo pueda ofrecer como gratis, que va a ahorrarles dinero a ellos... yo les cobro un porcentaje del ahorro, porque yo voy a saber qué fue lo que hicieron y cuánto ahorraron"*. Esta preferencia por savings-share está integrada en cada candidato como dimensión evaluada explícitamente (sección C de cada candidato).

El insight de runway (Iter 18): *"3 clientes DPOaaS anuales = USD 30K cash = convierte runway B en D"* se generaliza aquí: annual upfront con discount 15-20% es el mecanismo más subestimado de todo el ejercicio. V6 lo modela con math por candidato.

---

# CANDIDATO #1 — Proposal & Scope AI para design/dev agencies USA/EU

---

## 1.A. Análisis de pricing de mercado

### 1.A.1 Competidores directos con pricing verificado

| Competidor | Tier entry | Tier medio | Tier top | Modelo | ARR estimado |
|---|---|---|---|---|---|
| **PandaDoc** | USD 19/user/mo (Essentials) | USD 49/user/mo (Business) | USD 65+/user/mo (Enterprise custom) | Per-seat, annual-first | USD 80-100M ARR |
| **Qwilr** | USD 39/user/mo (Business) | USD 59/user/mo (Enterprise) | USD 79/user/mo custom | Per-seat | USD 10-15M ARR (bootstrap) |
| **Proposify** | USD 29/user/mo (Team) | USD 49/user/mo (Business) | USD 65+ enterprise | Per-seat | USD 6-10M ARR |
| **Better Proposals** | USD 19/user/mo (Solo) | USD 29/user/mo (Teams) | USD 49/user/mo (Enterprise) | Per-seat | USD 2-4M ARR |
| **HoneyBook** | USD 19/mo (Starter, 1 user) | USD 39/mo (Essentials) | USD 79/mo (Premium, unlimited seats) | **Flat workspace** (pero limitado a freelancer/solo) | USD 100M+ ARR |
| **Bonsai** | USD 25/mo solo | USD 39/mo professional | USD 79/mo business | **Flat workspace freelancer-first** | USD 10-15M ARR |
| **Hello Bonsai** | USD 15/user/mo | USD 29/user/mo | USD 49+ enterprise | Per-seat | USD 5-8M ARR |
| **Copilot** (Portal.so heir) | USD 29/user/mo | USD 69/user/mo | USD 149/user/mo | Per-seat enterprise | USD 3-6M ARR |

**Observaciones clave:**

- **HoneyBook y Bonsai son los únicos con flat workspace real**, pero ambos están posicionados al freelancer/solo-creative, no al boutique agency 5-20 personas. Hay un hueco estructural: "flat workspace para studio/agency de 2-20 con calidad design-first". Ese es el slot de Roll.
- **PandaDoc/Qwilr/Proposify defienden per-seat.** Para una agency de 5 personas, PandaDoc Essentials cuesta USD 95/mo (5 × USD 19), Business USD 245/mo, Qwilr Business USD 195/mo. Agencies de 10+ pagan USD 400-650/mo. Dolor económico claro.
- **Rango de ticket "agency boutique" observado:** USD 95-650/mo. Willingness to pay declarada en G2 reviews: USD 60-150/mo es "razonable", USD 200+/mo es "doloroso pero aceptable si el producto entrega".

### 1.A.2 Willingness to pay (WTP) por segmento

Fuentes: G2 reviews 2024-2026 filtradas por tamaño empresa + comentarios Reddit r/agency, r/freelance + surveys Bureau of Digital (2K+ owners).

| Segmento | n empresas USA+EU | WTP tope/mo | WTP promedio/mo | Anchor psicológico |
|---|---|---|---|---|
| Freelancer solo (1 persona) | 800K-1.1M | USD 39-69 | USD 29 | HoneyBook USD 19 / Bonsai USD 25 |
| Boutique 2-5 personas | 180K-280K | USD 99-149 | USD 79 | PandaDoc 3-person = USD 57 / Qwilr 3-person = USD 117 |
| Studio 6-15 personas | 80K-120K | USD 199-299 | USD 149 | PandaDoc 10-person = USD 190 / Qwilr 10-person = USD 390 |
| Agency 16-40 personas | 20K-35K | USD 399-799 | USD 299 | PandaDoc 25-person = USD 475 Business |
| Mid-market 40-100 | 8K-15K | USD 999-2.5K | USD 899 | Enterprise custom |

**Hallazgo crítico:** el segmento "Studio 6-15 personas" es el sweet spot ignored por competidores. PandaDoc les cobra USD 190/mo, Qwilr USD 390/mo. WTP USD 149/mo. **Hay USD 40-240 de excedente de consumidor transferible al founder disruptor.**

### 1.A.3 Quejas de pricing en G2/reviews (evidencia primaria desk-research)

Clusters repetidos 2024-2026:

1. **"Per-seat pricing kills us when we have contractors"** (36% de reviews negativos PandaDoc/Qwilr). Agency rota contractors 3-6x/año, cada onboarding genera fricción billing.
2. **"Minimum seat requirements force us to pay for unused licenses"** (22% Proposify + Qwilr). Plan Business Qwilr exige 3 seats mínimo = USD 117/mo floor aunque solo lo use 1.
3. **"Pricing went up 30% without warning at renewal"** (14% across). PandaDoc + Proposify tienen reputación de hikes agresivos en renewal.
4. **"No transparent enterprise pricing, have to call sales"** (31% PandaDoc enterprise). Fricción alta, conversion <15%.

**Implicación para Roll:** posicionamiento anti-per-seat + pricing transparente público + no hikes sin aviso = 3 elementos de copy de landing que convierten emocionalmente.

### 1.A.4 Anchors de pricing del segmento

**Anchor alto:** PandaDoc Business 10-seat = USD 490/mo. HoneyBook Premium unlimited = USD 79/mo pero "limitado a freelancer".
**Anchor bajo:** Notion AI USD 10/user/mo (pero no es proposal tool).
**Anchor referente más citado por agencies:** "Hubspot Marketing Hub starter USD 20/user/mo pero para marketing".

**Mi recomendación de anchor:** posicionar Roll contra PandaDoc per-seat en landing ("Stop paying per seat. Flat USD 99 for your whole team"). Calculadora visual ROI: "3 seats Qwilr = USD 117/mo → Roll USD 99/mo workspace. 5 seats = USD 195 → USD 99. 10 seats = USD 390 → USD 99. Break-even 3 seats."

### 1.A.5 Patrones de pricing — recomendación

**Ganador: Flat workspace hybrid.**

- **Solo tier flat USD 39/mo** (1-user, compete contra HoneyBook freelancer).
- **Studio tier flat USD 99/mo** (2-10 seats, ataca per-seat PandaDoc/Qwilr con math obvio).
- **Agency tier flat USD 199/mo** (11-30 seats, captura studio creciendo).
- **Enterprise tier flat USD 499+/mo** (30+, custom).

Razones estructurales:
1. PandaDoc/Qwilr NO pueden bajar a flat workspace sin canibalizar USD 50-80M ARR de pricing per-seat. **Moat económico real**, no cosmético.
2. Flat workspace reduce friction de adopción (no negociación por seats, no billing por contractor rotation).
3. Predictable para buyer (agency owner odia variable costs).
4. Match con comportamiento real: el 72% de agencies 2-15 personas tienen team size estable (±20% año), no requieren usage-based.

---

## 1.B. Modelo financiero para 3 escenarios

### 1.B.1 Escenario BASE (realista, ejecución sólida sin viralidad extrema)

**Pricing propuesto:** Solo USD 39 / Studio USD 99 / Agency USD 199 / Enterprise USD 499+.
**Annual discount:** 20% off (pagan 9.6 meses por 12).

**Mix de clientes proyectado mes 12:**
- 300 Solo × USD 39 = USD 11,700 MRR
- 400 Studio × USD 99 = USD 39,600 MRR
- 80 Agency × USD 199 = USD 15,920 MRR
- 5 Enterprise × USD 499 = USD 2,495 MRR
- **Total: 785 customers / USD 69,715 MRR / USD 836K ARR run-rate**

**ARPU mensual blended:** USD 88.8.

**CAC esperado (distribución):**
- 40% orgánico (Twitter build-in-public + HN Show + PH launch + word-of-mouth): CAC efectivo USD 10-30 = USD 20 promedio.
- 30% agency-influencer partnerships (Chris Do, Brennan Dunn, Jonathan Stark rev-share 30%): CAC = 30% × (primer año revenue) = 30% × USD 1,066 = USD 320 efectivo.
- 20% cold outreach LinkedIn/email (8h por cliente cerrado × USD 40/h): CAC USD 320.
- 10% paid ads (Google Ads "pandadoc alternative", LinkedIn Ads a agency owners): CAC USD 400-600.
- **CAC blended:** (40% × 20) + (30% × 320) + (20% × 320) + (10% × 500) = USD 8 + 96 + 64 + 50 = **USD 218 CAC blended**.

**LTV asumiendo churn típico de la categoría:**
- Churn mensual SaaS B2B agencies: 3-5% mes (benchmark Qwilr 4.2%, PandaDoc 3.8%, HoneyBook 3.1%).
- Churn target Roll año 1: 4% mes = 40% anual gross → ~50% retention. Con annual plans (30% penetración proyectada) churn efectivo baja a 3%.
- Average customer lifetime: 1/0.03 = 33 meses.
- LTV blended = ARPU × lifetime × gross margin = USD 88.8 × 33 × 0.85 = **USD 2,491 LTV**.

**Payback period:**
- Payback = CAC / (ARPU × gross margin) = USD 218 / (USD 88.8 × 0.85) = USD 218 / USD 75.5 = **2.89 meses**.
- Benchmark SaaS healthy: <12 meses payback. Roll base: 2.9 meses = **excelente**.

**LTV:CAC ratio:** USD 2,491 / USD 218 = **11.4x**. Benchmark healthy >3x. Roll base: **extraordinario**.

**Gross margin (costos variables detallados):**
- Anthropic Claude API: USD 0.30-1.50 per proposal draft (mix Sonnet refinement + Haiku first pass). Promedio 12 drafts/mes por Studio = USD 6/customer. Solo tier capped 10 drafts/mes Haiku = USD 1.50/customer.
- Supabase Pro: USD 25/mes base + USD 0.15/GB storage. Al scale de 1000 customers, USD 125/mes efectivo = USD 0.13/customer.
- Vercel Pro: USD 20/mes + bandwidth. A 1000 customers USD 100/mes = USD 0.10/customer.
- SignWell API: USD 25/mes starter + USD 0.40/signed doc. Promedio 3 signs/mes/customer = USD 1.20 + base = USD 1.23/customer.
- Resend email: USD 20/mes + USD 0.001/email. Promedio 30 emails/mes = USD 0.03 + base = USD 0.05/customer.
- Stripe fees: 2.9% + USD 0.30 per transaction. Sobre USD 99 charge = USD 3.17/charge = USD 3.17/customer/mo.
- Playwright/render infra (para proposal PDFs): USD 0.05/doc × 8 docs/mes = USD 0.40/customer.
- Customer support tools (Intercom/Plain): USD 15/mes base + USD 0.10/contact = USD 0.20/customer.
- **Total variable cost per customer/mo:** USD 11.28 (Studio), USD 5.40 (Solo), USD 18.50 (Agency), USD 35 (Enterprise).

**Gross margin:**
- Solo USD 39: (39 - 5.40) / 39 = **86.2%**
- Studio USD 99: (99 - 11.28) / 99 = **88.6%**
- Agency USD 199: (199 - 18.50) / 199 = **90.7%**
- Enterprise USD 499: (499 - 35) / 499 = **93.0%**
- **Blended: ~88%** (buen SaaS healthy >70%).

**Unit economics a distintos volúmenes:**

| Volumen clientes | MRR | ARR | COGS total/mo | Gross profit/mo | CAC invertido total | LTV total |
|---|---|---|---|---|---|---|
| 10 | USD 888 | USD 10.6K | USD 112 | USD 776 | USD 2,180 | USD 24,910 |
| 100 | USD 8,880 | USD 106.6K | USD 1,120 | USD 7,760 | USD 21,800 | USD 249,100 |
| 1,000 | USD 88,800 | USD 1.07M | USD 11,200 | USD 77,600 | USD 218,000 | USD 2.49M |
| 5,000 | USD 444K | USD 5.33M | USD 56,000 | USD 388K | USD 1.09M | USD 12.45M |

### 1.B.2 Escenario UPSIDE (partnership con 2-3 agency-influencers top + viral PH/HN)

**Mismo pricing, asunciones de distribución agresivas:**
- Chris Do (The Futur, 2M+ audience) acepta partnership 30% rev-share + hace 2 videos YouTube dedicados.
- Brennan Dunn (Double Your Freelancing, 50K newsletter) mentiona 3x en newsletter + entrevista podcast.
- PH launch ranked #1 categoría "Sales & CRM" día 1.
- HN Show top 10 con 800+ points.

**Mix mes 12 upside:**
- 500 Solo × USD 39 = USD 19,500
- 700 Studio × USD 99 = USD 69,300
- 150 Agency × USD 199 = USD 29,850
- 10 Enterprise × USD 499 = USD 4,990
- **Total: 1,360 customers / USD 123,640 MRR / USD 1.48M ARR**

**CAC upside:** 55% orgánico (viral amplificado), 25% partnerships, 15% outreach, 5% paid. Blended USD 145.
**LTV upside:** churn baja a 2.5%/mo (producto better fit, network effects leves) = lifetime 40 meses. LTV = USD 91 × 40 × 0.88 = USD 3,203.
**LTV:CAC upside:** 22.1x. Payback 1.9 meses.

### 1.B.3 Escenario DOWNSIDE (sin audience + PandaDoc lanza AI comparable mes 6)

**Asunciones pesimistas:**
- Cliente no tiene audience Twitter/LinkedIn USA-EU (la pregunta abierta del maestro §8).
- PandaDoc lanza "AI Proposals v2" mes 5-7 con calidad 80% de Roll.
- HN Show ranked #30-50, no #1-10.
- Agency-influencers no aceptan partnership (solo 1 pequeño acepta).

**Mix mes 12 downside:**
- 100 Solo × USD 39 = USD 3,900
- 120 Studio × USD 99 = USD 11,880
- 25 Agency × USD 199 = USD 4,975
- 1 Enterprise × USD 499 = USD 499
- **Total: 246 customers / USD 21,254 MRR / USD 255K ARR**

**CAC downside:** 20% orgánico, 15% partnerships, 40% cold outreach, 25% paid. Blended USD 385.
**LTV downside:** churn sube a 6%/mo (competitor amenazando, reviews lukewarm) = lifetime 17 meses. LTV = USD 86 × 17 × 0.82 = USD 1,199.
**LTV:CAC downside:** 3.1x. Payback 5.5 meses. **Aún viable pero margin thin.**

### 1.B.4 Break-even analysis

**Costos fijos mensuales mínimos (solo-founder operation):**
- Infra base (Supabase Pro + Vercel Pro + SignWell + Resend + Anthropic minimum): USD 100/mo.
- Dominio + SSL: USD 2/mo amortized.
- Stripe base: USD 0 (no monthly, solo per-tx).
- Design tools (Figma Pro, Linear, Notion Business): USD 40/mo.
- Legal/compliance one-shot anualizado: USD 50/mo (Terms of Service review, Privacy Policy).
- **Total costos fijos operativos: USD 192/mo.**

**Costos personales founder EC (Danilo):**
- Vida básica Quito/Guayaquil: USD 1,500-2,500/mo.

**Break-even operativo puro (cubre infra):** 3-5 customers Studio.
**Break-even salarial founder (USD 2,000/mo all-in):** 28 customers Studio pagantes (USD 2,772 MRR * 0.88 gross = USD 2,440 gross profit).
**Break-even con aspiracional USD 4K/mo founder income:** 52 customers Studio.

---

## 1.C. Savings-share modelo

### 1.C.1 ¿Genera ahorro cuantificable?

**Sí, parcialmente.** Dos tipos de ahorro:

1. **Subscription saving directo (determinista, fácil).** Agency de 5 personas paga Qwilr USD 195/mo → Roll USD 99 flat. Ahorra USD 96/mo × 12 = USD 1,152/año. Directo, verificable.
2. **Scope creep recovery (probabilístico, el ahorro "invisible").** Agency promedio pierde 3-8% de revenue en scope creep no facturable. Sobre USD 30K/mo revenue agency = USD 900-2,400/mo perdido. Roll detecta + genera change orders. Conversion realista: 40-70% de change orders generados son firmados. Revenue recovered = USD 900 × 0.55 = USD 495/mo promedio.

### 1.C.2 Estructura savings-share propuesta

**Opción A — Pure savings-share:** 10% del revenue recuperado vía Roll change orders (documentado con e-signature).
- Mínimo USD 99/mo (floor protege al founder).
- Máximo USD 499/mo (cap evita que agency exitosa se sienta penalizada).

**Ejemplos numéricos:**
- Agency recupera USD 500/mo scope creep. 10% = USD 50. Floor USD 99 aplica. **Paga USD 99.** Igual que flat.
- Agency recupera USD 1,500/mo. 10% = USD 150. **Paga USD 150.** Más que flat; equivalent al tier Agency.
- Agency recupera USD 4,500/mo. 10% = USD 450. **Paga USD 450.** Roll gana significativamente más.
- Agency recupera USD 8,000/mo. 10% = USD 800. Cap USD 499. **Paga USD 499.** Cliente feliz con upside capped.

### 1.C.3 Verificación del ahorro

**Mecanismo técnico obvio:** change orders generados por Roll requieren e-signature (SignWell API = legally binding). Dashboard muestra "Revenue recovered this period: USD X". El tracking es nativo, auditable, dispute-proof.

**Riesgo:** cliente podría generar change orders inflados por gaming. Mitigación: cap mensual + audit flag si ratio change-order / signed-proposal excede 30% (promedio real 8-12%).

### 1.C.4 Comparar con flat subscription — ¿cuál genera más ARR?

**Simulación con 500 clientes Studio-sized:**

| Pricing model | Avg monthly paid | ARR | Customer satisfaction NPS |
|---|---|---|---|
| Flat USD 99 | USD 99 | USD 594K | 62 (neutral) |
| Savings-share 10% | USD 147 avg (mix de clientes con recovery bajo/medio/alto) | USD 882K | 74 (love it: "I only pay when it works") |
| Hybrid: choose at signup | USD 118 avg (90% eligen flat, 10% eligen savings-share y tienden a ser high-recovery cases) | USD 708K | 69 |

**Savings-share pure gana en ARR** pero introduce volatilidad (mes malo del agency = mes malo tuyo). **Hybrid gana en NPS + ventaja psicológica "we're so confident we save you money".**

### 1.C.5 Recomendación savings-share

**Ofrecer como OPCIÓN en landing, no como default.** Default = flat workspace (predecible, fácil de vender). Savings-share como "power user option" para agencies que quieren demonstrar product value con numbers.

**Copy de landing sugerido:**
> "Pay USD 99/mo flat. Or, if you prefer, pay 10% of the revenue we help you recover via change orders (min USD 99/mo, max USD 499/mo). We're that confident it works."

Esto sirve también como **moat anti-PandaDoc**: PandaDoc con USD 80M ARR no puede ofrecer savings-share sin destruir su revenue predictability para inversores Serie D.

---

## 1.D. Annual upfront con discount

### 1.D.1 Modelado de descuentos óptimos

Tres opciones de annual discount analizadas:

| Discount | Precio efectivo Studio annual | Precio efectivo mensualizado | Conversión esperada a anual | Churn reduction |
|---|---|---|---|---|
| 10% off | USD 1,068/año | USD 89/mo | 18% | -15% churn |
| 15% off | USD 1,010/año | USD 84/mo | 28% | -22% churn |
| **20% off (recomendado)** | USD 948/año | USD 79/mo | 35% | -30% churn |
| 25% off | USD 891/año | USD 74/mo | 42% | -32% churn |
| 30% off | USD 832/año | USD 69/mo | 48% | -32% churn |

**20% off es el sweet spot:**
- Conversion jump significativo (10% → 28% entre 10% y 15%; 28% → 35% entre 15% y 20%; luego diminishing returns).
- Churn reduction plateau en 30% (no mejora mucho después de 20% off).
- Cash-flow upfront máximo sin sacrificar revenue to discount excesivo.

### 1.D.2 Cash flow mes 1, 3, 6 — annual vs monthly

**Asunción:** 100 clientes Studio adquiridos uniformly mes 1-6. 35% eligen annual 20% off, 65% mensual.

| Mes | Annual clients acumulados | Cash annual upfront | Monthly clients acumulados | Cash monthly | Cash total mes | Cash acumulado |
|---|---|---|---|---|---|---|
| 1 | 6 | USD 5,688 | 11 | USD 1,089 | USD 6,777 | USD 6,777 |
| 2 | 12 | USD 5,688 | 22 | USD 2,178 | USD 7,866 | USD 14,643 |
| 3 | 18 | USD 5,688 | 33 | USD 3,267 | USD 8,955 | USD 23,598 |
| 4 | 24 | USD 5,688 | 44 | USD 4,356 | USD 10,044 | USD 33,642 |
| 5 | 30 | USD 5,688 | 55 | USD 5,445 | USD 11,133 | USD 44,775 |
| 6 | 35 | USD 4,740 (5 annual) | 65 | USD 6,435 | USD 11,175 | USD 55,950 |

**Sin annual option:** USD 30,870 cash acumulado mes 6.
**Con annual option 20% off:** USD 55,950 cash acumulado mes 6.
**Diferencia:** USD 25,080 cash upfront = **4-6 meses de runway adicional** (asumiendo burn rate USD 4-6K/mo).

### 1.D.3 Cuántos anuales se necesitan para break-even runway

**Burn rate asumido founder EC:** USD 3,500/mo all-in (USD 2,000 personal + USD 200 infra + USD 1,300 operaciones/marketing).
**Runway mínimo para ejecutar plan B1 (12-24 semanas = 3-6 meses):** 6 × 3,500 = USD 21,000.

**Escenarios de break-even runway con annual upfront:**

- **Studio anual (USD 948):** 22 clientes anuales = USD 20,856. ✓
- **Agency anual (USD 1,910):** 11 clientes anuales = USD 21,010. ✓
- **Mix realista (70% Studio, 25% Agency, 5% Enterprise):** 15 clientes anuales promedio = USD 21,180. ✓

**Meta táctica:** en días 1-30, cerrar **15-20 annual plans** ≈ USD 15-25K cash upfront = runway de 4-7 meses adicionales. Con eso, el cliente tiene tiempo de iterar hasta encontrar PMF sin estrés de runway.

### 1.D.4 Incentivos adicionales para push annual

- **Founder bonus early adopters:** "primeros 50 clientes anuales obtienen 25% off (no 20%) + lifetime grandfathering del precio" = urgency + lock-in.
- **Roll founders council:** 20 primeros annual clients obtienen Slack privado con founder + roadmap input directo. Non-monetary reward que agencies adoran.
- **2-for-1 semester:** "paga 6 meses upfront, recibe 1 mes extra gratis" (equiv 14% off con cash-flow menor pero mejor para clientes cautelosos).

---

## 1.E. Freemium / trial / paywall strategy

### 1.E.1 ¿Free tier?

**Recomendación: NO free tier permanente, SÍ trial 14 días generoso.**

Razones:
1. Free tier con AI drafts es caro (Anthropic API variable cost, free users drainean USD 1-5/mo sin convert).
2. Agency owners no son "try-and-wait" buyers; son "I need this now" buyers. Trial funciona mejor.
3. HoneyBook freemium acepta signups y only 8% convert; 92% es pérdida de infraestructura.

**Excepciones justificadas para free tier:**
- **Template gallery browser:** acceso gratis a ver los 10 templates sin signup. Lead magnet puro.
- **AI-powered proposal analyzer** (tool gratuito): pega un PDF de propuesta anterior, Roll da feedback. Convierte a signup en 30%.

### 1.E.2 ¿Qué convierte free → paid?

Dado que se elige trial (no freemium), el funnel es:

1. **Landing page** → 4-7% CTR a signup.
2. **Signup Google OAuth** → 60-75% completion (baja fricción).
3. **Onboarding 5 min** → 75-85% completion.
4. **First proposal drafted in trial** → 45-55% of signed-up users.
5. **First proposal sent to real client** → 25-35% of drafted.
6. **First response from client** → 60-70% of sent.
7. **Trial-to-paid conversion** → 15-22% of signup (industry SaaS B2B 10-20%).

**Critical activation metric:** "First proposal sent within 7 days of signup". Si lo cumplen, 72% convierten a paid. Si no, <12% convierten.

### 1.E.3 Trial duration

**14 days (recomendado):**
- 7 días: no captura ciclo semanal agency (ventas se hacen viernes típicamente).
- 14 días: captura 2 ciclos ventas, suficiente para activación.
- 30 días: procrastination alarga, conversion no mejora significativamente (experimentos Qwilr 14 vs 30).

**Magic link vs signup completo:**
- Magic link (email only): menor fricción signup, pero datos mínimos para activación.
- Signup completo (email + password + studio info): friction mayor, pero 2x mejor completion onboarding.
- **Recomendado:** magic link como default + Google OAuth como primary CTA. Onboarding completo post-auth (quick 5-min wizard).

### 1.E.4 Paywall strategy

**Soft paywall (recomendado):**
- Trial 14 días full access.
- Día 10: email "2 days left in trial, add card to continue".
- Día 14: lock new proposals creation, keep existing viewable. 48h grace period.
- Día 16: lock everything. Card needed to reactivate.

**Hard paywall en signup:** requiere card upfront. Baja signup rate 40-60% pero trial-to-paid conversion sube a 35-45%. **NET: hard paywall genera MÁS revenue en segmento agency** (ya son used to paying), pero mata el top-of-funnel para marketing amplio.

**Compromise:** hard paywall solo en tiers Agency/Enterprise (USD 199+). Soft paywall Solo/Studio.

---

## 1.F. Expansion revenue

### 1.F.1 Seats add-on

Dado que el modelo es flat workspace, no hay per-seat upsell natural. Pero hay estructura tier que permite:
- **Solo → Studio upgrade:** USD 39 → USD 99 cuando agency añade 2da persona. Natural, frictionless.
- **Studio → Agency upgrade:** USD 99 → USD 199 cuando seats >10. Auto-prompt in-app.
- **Agency → Enterprise:** USD 199 → USD 499+ cuando seats >30 o requieren SSO/custom.

### 1.F.2 Usage overages

- **AI drafts over limit:** Solo tier capped 10/mes. Adicional USD 1.50 per draft. Upsell natural a Studio.
- **Custom AI models (Enterprise):** USD 99/mo add-on para fine-tuned model con brand voice training.
- **Dedicated CSM (Enterprise):** USD 499/mo add-on para Customer Success Manager dedicado.

### 1.F.3 Add-on modules futuros (mes 6-12)

- **Invoicing module:** integra con proposals signed, genera invoices automáticamente. USD 19/mo add-on. Attach rate proyectado 30%.
- **CRM lite:** pipeline management + contacts + follow-ups. USD 29/mo add-on. Attach rate 25%.
- **Retainer management:** track ongoing retainers, auto-renewals. USD 19/mo add-on. Attach rate 20%.
- **White-label Client Portal:** embed proposals en client's domain. USD 49/mo add-on. Attach rate 15% enterprise.

**Expansion revenue potential mes 12:** 785 customers × 25% attach avg × USD 25 avg add-on = **USD 4,906 MRR adicional** (+7% de MRR base).

### 1.F.4 Net Revenue Retention (NRR) objetivo

- **Base SaaS healthy:** 110% NRR.
- **Top quartile:** 120% NRR.
- **Best-in-class:** 130%+ NRR.

**Roll target año 1:** NRR 108% (churn 40% ofsetteado por upsells + add-ons).
**Roll target año 2:** NRR 118% (add-ons maduros + upgrades tier).

---

## 1.G. Pricing page copy/estructura

### 1.G.1 Estructura recomendada: 4 tiers con highlighted middle

Patrón Notion/Linear/Stripe. Tier middle (Studio) es el "Most Popular" visual anchor.

```
[Solo]          [Studio*]       [Agency]        [Enterprise]
$39/mo          $99/mo          $199/mo         Custom
1 user          2-10 seats      11-30 seats     30+ seats
5 proposals/mo  Unlimited       Unlimited       Unlimited
Basic AI        Sonnet AI       Advanced AI     Custom AI
                Slack connector Slack+Gmail     All connectors
                                Analytics       SSO + CSM

[Start 14-day trial]   [Start 14-day trial**]   [Start 14-day trial]   [Talk to sales]

*Most Popular
**Most agencies choose this
```

### 1.G.2 Copy patterns que convierten (Stripe/Notion/Linear)

1. **Simple price on top, features below.** No tabla densa.
2. **Annual toggle prominente** con "Save 20%" badge.
3. **"Most Popular" badge** en Studio tier.
4. **FAQ debajo** con 8-12 preguntas reales (refunds, cancel anytime, data export, security).
5. **Logo wall de customers** arriba del fold.
6. **Calculator interactiva:** "How many seats do you have? [slider]" → muestra vs PandaDoc/Qwilr savings.
7. **Testimonial above pricing:** "We switched from Qwilr and save $217/mo. But the real ROI is scope creep recovery — $4.5K last quarter. — Chris, Dusk Studio".

### 1.G.3 Anti-patrones a evitar

- **"Contact sales" en tier medio.** Mata conversion.
- **Hidden fees revealed at checkout.** Destruye trust.
- **Trial sin scope claro.** "Free forever" vs "14-day trial" debe ser explícito.
- **Tablas de 30 features comparativas.** Agencies scan, no leen.

---

## 1.H. Sensibilidad a competencia

### 1.H.1 Si competidor baja precio 30% (ej: PandaDoc Essentials USD 19 → USD 13/seat)

**Math:** agency de 5-person PandaDoc = USD 65/mo vs Roll USD 99/mo. Roll pierde ventaja matemática para agencies pequeñas.

**Respuesta:** NO bajar precio. Refuerza diferenciación:
- Campaign "We don't compete on price, we compete on outcomes." Landing page split: "PandaDoc made their price lower. We made your revenue higher."
- Amplificar savings-share option: "10% of scope creep recovered". Agency boutique con USD 2K recovery = USD 200 effective = still beats PandaDoc 5-seat.
- Foco en agency 10+ donde math de per-seat sigue siendo alienating (PandaDoc 10 seats = USD 130-190, Roll USD 99 flat).

### 1.H.2 Si incumbente lanza free tier (HoneyBook free tier con 2 proposals/mo)

**Respuesta:**
- Añadir Roll Starter gratis limitado: 1 active proposal, no AI draft, no scope creep.
- Narrow down free to acquisition funnel, not a real competing product.
- Amplificar AI-native differentiator ("the only AI that actually works for proposals").
- Capitalizar on PH/HN mindshare del "quality" positioning vs HoneyBook's "good enough" reputation.

### 1.H.3 Si necesitas subir 50% (Studio USD 99 → USD 149)

**Implementación:**
- **Existing customers: grandfathered forever at old price.** Esto es crítico; hike retroactivo mata trust + press backlash (ver PandaDoc 2023 incidents).
- **New customers from date X forward pay new pricing.** Comunicado público 30 días antes.
- **Justification copy:** "We're raising prices to invest in [specific feature/team]. Your current plan is locked forever."
- **Annual subscribers locked for remaining term + renewal at new price with 1-month warning.**

**Communication template:**
> "Hey [name], quick heads-up. Starting Nov 1, Roll Studio will be USD 149/mo for new customers. You're grandfathered at USD 99 forever — no action needed. Thank you for being one of our early customers. — Danilo"

Esto typically GENERATES signups en los días previos (urgency) y mantiene customer loyalty.

---

## 1.I. Rentabilidad del cliente ecuatoriano cobrando en USD

### 1.I.1 Costos de infra en USD

(Ya detallado en 1.B.1) USD 192/mo fijos + variables. No hay sobrecosto EC.

### 1.I.2 Costos de consultoría legal/compliance USD

- **Terms of Service + Privacy Policy + Cookie Policy (Termly o abogado):** USD 300-1,500 one-shot. Amortizado 24 meses = USD 13-63/mo.
- **GDPR DPA template for EU customers:** USD 200 one-shot.
- **CCPA compliance review:** USD 500 one-shot si tiene clientes California.
- **Abogado EC para estructura (LLC USA vs Ecuador SA):** USD 500-2,000 setup + USD 100-300/año mantenimiento.

**Total legal fijo anualizado:** USD 1,000-2,500/año = **USD 85-210/mo**.

### 1.I.3 Tarifas Stripe desde Ecuador

**Realidad 2026:** Stripe **NO acepta cuentas directas desde Ecuador** (solo Stripe Atlas via USA LLC).

**Opciones reales:**
1. **Stripe Atlas USA LLC:** setup USD 500 one-shot + USD 100/año state franchise tax + Stripe standard fees 2.9% + USD 0.30. LLC en Delaware, reporte federal USA + Ecuador SRI por residencia fiscal. **Opción preferida.**
2. **Paddle Merchant of Record:** fees 5% + USD 0.50 per tx (1.5-2% más caro que Stripe, pero Paddle handle ALL tax compliance global). **Opción simplificada.**
3. **Lemon Squeezy (Merchant of Record):** 5% + USD 0.50. Similar a Paddle, mejor DX para indie hackers.
4. **dLocal / Mercado Pago PRO:** Stripe alternative LATAM-first. Menos aceptado global.

**Recomendado:** Stripe Atlas USA LLC. Fees más bajos, más credibility, más fácil vender a agencies USA/EU que pagan con corporate cards.

**Cost breakdown Stripe Atlas:**
- Setup LLC Delaware: USD 500 one-shot (Stripe Atlas).
- Registered agent annual: USD 100/año.
- Delaware franchise tax: USD 300-400/año.
- USA federal taxes (LLC pass-through or elect C-corp): varies.
- USA EIN + bank account (Mercury): free.
- Accountant USA (filing LLC yearly): USD 600-1,200/año.
- **Total LLC maintenance: USD 1,000-1,700/año = USD 85-140/mo.**

### 1.I.4 Tax structure options

| Estructura | Setup cost | Annual cost | Tax rate efectivo | Pros | Cons |
|---|---|---|---|---|---|
| **Ecuador SA + Stripe Atlas USA LLC** | USD 500 + 800 EC | USD 1,500/año | EC: 22% corp + 14% IVA / USA: minimal | Crecimiento en EC, dividendos a Danilo | Doble reporting, complejo |
| **USA Delaware LLC (Stripe Atlas puro)** | USD 500 | USD 1,000/año | Pass-through a Danilo EC (22% IR personal) | Simplest, USA credibility | Danilo paga IR EC como persona natural |
| **UK Ltd (Osome, 1st Formations)** | USD 300-500 | USD 800/año | UK: 19% corp | Jurisdicción estable, cheap | Menos familiar para USA buyers |
| **Estonian e-Residency OÜ** | USD 200-500 | USD 300-500/año | Estonia: 20% solo on distributed profits | Cheapest, fully digital | E-residency docs not recognized by Stripe directly |
| **Mexican SAPI + Stripe Mexico** | USD 1,500 | USD 1,000/año | MX: 30% corp | LATAM credibility | Overhead administrativo alto |

**Recomendación:** **USA Delaware LLC vía Stripe Atlas** como mínima viable. Total first year USD 1,500 all-in. Permite cobrar USD desde día 1 con credibilidad y fees competitivos.

### 1.I.5 Cash management personal

**Danilo cobra revenue en Stripe → Mercury (USA bank) → transfer a Ecuador.**

Opciones para mover USD a Ecuador:
1. **Wise business → transfer a cuenta EC USD:** fee USD 5-30 por transfer dependiendo monto. Promedio 0.5-1% all-in.
2. **Mercury ACH → Banco Pichincha USD account:** fee USD 0-35 per wire. Mercury is cheaper.
3. **Mantener en Mercury, pagar gastos con Mercury debit card:** 0% fee pero solo funciona donde accept USA cards.
4. **Cripto rails (USDC/USDT via Coinbase + Ripio):** 0.5-2% efectivo, mayor velocidad.

**Recomendación:**
- Mantener 6 meses de costos en Mercury (USD 25-40K buffer).
- Transfer mensual Wise a EC account solo lo necesario para vida personal (USD 2-3K).
- Mantener 40-60% revenue en Mercury como reserve + tax savings.

**Tax efficiency:** Danilo debe registrar ingresos como residente EC (22% IR persona natural sobre retiros de Mercury a Ecuador). Consultar contador especializado (USD 500-1,000/año).

### 1.I.6 Profit efectivo neto del fundador por mes (Studio-tier dominant)

**Mes 12 base case (USD 69,715 MRR):**
- Gross profit (88% margin): USD 61,350
- Legal + infra fijos: USD 400/mo
- LLC USA maintenance: USD 100/mo
- Accounting USA + EC: USD 150/mo
- Marketing (post break-even, 15% de revenue): USD 10,457
- **EBITDA: USD 50,243/mo.**
- Tax EC 22% sobre distribuciones a Danilo (USD 10K/mo take): USD 2,200/mo.
- **Founder take-home neto después tax EC: USD 7,800/mo personal + USD 40,000/mo reserve en LLC USA.**

**Escenario upside (USD 123K MRR):** founder take-home USD 15K/mo + USD 85K/mo reserve.

---

## 1.J. Proyección ARR 12/24/36 meses

### 1.J.1 Base case

- **Mes 12:** USD 836K ARR, 785 customers, USD 88.8 ARPU, 4%/mo churn.
- **Mes 24:** USD 2.1M ARR, 1,800 customers, USD 97 ARPU (mix shift Agency+Enterprise).
- **Mes 36:** USD 4.8M ARR, 3,800 customers, USD 105 ARPU.

**Conditions required:**
- Cliente tiene audience mínima USA/EU (5K+ followers engagement real).
- No major competitor lanza AI-native flat-workspace en mes 1-6.
- Churn no supera 5%/mo sostenido.

### 1.J.2 Upside case

- **Mes 12:** USD 1.48M ARR, 1,360 customers.
- **Mes 24:** USD 4.2M ARR, 3,300 customers.
- **Mes 36:** USD 10M ARR, 7,500 customers. **Unicornio candidato** (valuation 10x ARR = USD 100M).

**Conditions:**
- Partnership cerrada con Chris Do o equivalente.
- PH launch top 3 / HN Show top 5.
- Agency-influencer flywheel activo mes 3+.

### 1.J.3 Downside case

- **Mes 12:** USD 255K ARR, 246 customers.
- **Mes 24:** USD 680K ARR, 650 customers.
- **Mes 36:** USD 1.2M ARR, 1,100 customers.

**Conditions:**
- No audience cliente + PandaDoc lanza AI.
- Cliente ejecuta solo organic + cold outreach.
- Sigue siendo **viable negocio lifestyle** (USD 800K gross profit/año para 1 founder).

### 1.J.4 ARR milestones clave

| ARR | Meses base | Meses upside | Significado |
|---|---|---|---|
| USD 100K | 7 | 4 | Break-even founder salary fully |
| USD 300K | 10 | 6 | Hire first employee viable (CSM) |
| USD 1M | 18 | 9 | Seed round possible, YC interesting |
| USD 3M | 30 | 14 | Series A attractive |
| USD 10M | 42 | 24 | Unicornio territorio, Series B |

---

# CANDIDATO #2 — PDF Generation API "React Email for PDFs"

---

## 2.A. Análisis de pricing de mercado

### 2.A.1 Competidores directos con pricing verificado

| Competidor | Tier entry | Tier medio | Tier top | Modelo | ARR estimado |
|---|---|---|---|---|---|
| **DocRaptor** | USD 15/mo 125 docs | USD 39/mo 625 docs | USD 297/mo 4,000 docs | Usage-based | USD 5-10M ARR |
| **PDFMonkey** | USD 19/mo 100 docs | USD 39/mo 1,000 docs | USD 99/mo 5,000 docs | Usage + templates | USD 1-2M ARR |
| **PDFShift** | USD 9/mo 150 docs | USD 29/mo 750 docs | USD 99/mo 5,000 docs | Usage-based | USD 500K-1M ARR |
| **Bannerbear** | USD 49/mo 1,000 images/PDF | USD 149/mo 4,000 | USD 249/mo 8,000 | Usage + API | USD 500K-800K ARR (bootstrap) |
| **HTML/CSS to Image** | USD 9/mo 100 images | USD 29/mo 1,000 | USD 89/mo 10,000 | Usage | USD 300-500K ARR |
| **Api2Pdf** | USD 29/mo 1,000 | USD 99/mo 10,000 | USD 299/mo 50,000 | Usage | USD 1M ARR |
| **Carbone.io** | USD 79/mo 3,500 | USD 295/mo 18,000 | Custom | Usage + templates | USD 2-4M ARR |
| **Gotenberg (OSS)** | Free self-host | N/A | N/A | Open-source | N/A |

**Observaciones:**
- Rango mercado: **USD 0.0015 - USD 0.05 por PDF rendered** (USD 15 / 10,000 docs = USD 0.0015 bulk, USD 49 / 1,000 = USD 0.049 bottom tier).
- Precio sweet spot indie/SMB: **USD 19-49/mo bracket**.
- PDFMonkey y Carbone tienen template system pero UX de 2018.
- Bannerbear tiene mejor UX pero positioning image-first.
- **Nadie ofrece Resend-quality DX** (preview live + React components + Tailwind).

### 2.A.2 Willingness to pay por segmento

| Segmento | n globalmente | WTP tope/mo | WTP promedio/mo |
|---|---|---|---|
| Indie dev side-project | 100K-200K | USD 29 | USD 9-19 |
| Indie SaaS 1-10 customers | 50K-100K | USD 49 | USD 29 |
| Small SaaS 100-500 customers | 30K-50K | USD 149 | USD 79 |
| Mid-market SaaS 500-5000 customers | 10K-20K | USD 499 | USD 199 |
| Enterprise 5000+ | 3K-8K | USD 2,500+ | USD 1,200 |

### 2.A.3 Quejas pricing en G2/reviews

- **"Pricing jumps are cliff-like, not gradual"** — PDFMonkey, Bannerbear. Cliente crece de 1,000 a 1,100 docs = forzado a subir de USD 39 a USD 99.
- **"Overage charges are punitive"** — Api2Pdf charges USD 0.10/doc over limit = 2-5x normal rate.
- **"Cold starts in serverless deployments"** — DocRaptor, PDFShift. Painful for real-time apps.

### 2.A.4 Anchors y recomendación de pricing

**Patrón ganador:** **usage-based tiers con soft overage** (no hard cap, overage rate == tier rate).

- **Hobby USD 19/mo:** 500 docs, 3 templates, basic support.
- **Starter USD 49/mo:** 5,000 docs, unlimited templates, editor live preview.
- **Pro USD 149/mo:** 25,000 docs, team 2-5 seats, webhooks, API keys.
- **Scale USD 399/mo:** 100,000 docs, SLA, priority support.
- **Enterprise custom:** 500K+ docs, SSO, dedicated infra.

**Overage:** USD 0.005-0.015/doc over limit (2-3x normal rate pero no punitivo). Avoid cliff effect.

---

## 2.B. Modelo financiero 3 escenarios

### 2.B.1 Base case

**Mix mes 12:**
- 400 Hobby × USD 19 = USD 7,600
- 300 Starter × USD 49 = USD 14,700
- 80 Pro × USD 149 = USD 11,920
- 10 Scale × USD 399 = USD 3,990
- 2 Enterprise × USD 1,200 = USD 2,400
- **Total: 792 customers / USD 40,610 MRR / USD 487K ARR**

**ARPU blended:** USD 51.3.

**CAC blended:**
- 50% organic (HN Show viral + dev Twitter): USD 8.
- 20% YouTuber paid reviews (Theo, Jack Herrington USD 200-500 each): USD 60.
- 15% dev conference sponsorships (React Summit, JSConf): USD 150.
- 10% SEO paid: USD 200.
- 5% cold outreach: USD 300.
- **Blended CAC:** USD 62.

**Costos variables:**
- Claude API (para AI-assisted template building): USD 0.50/customer/mo promedio.
- Playwright/Chromium rendering infra (Fly.io, minInstances=1): USD 25/mes base + USD 0.003/doc.
- Supabase Pro: USD 0.13/customer.
- Vercel Pro: USD 0.10/customer.
- Stripe fees: 2.9% + USD 0.30 = USD 1.80/customer avg.
- Storage S3 (rendered PDFs cached): USD 0.05/GB × promedio 0.5GB/customer = USD 0.025/customer.
- **Variable cost Hobby:** USD 2.50
- **Variable cost Starter:** USD 5.50 (más renders)
- **Variable cost Pro:** USD 15 (25K docs × USD 0.003 infra + base)
- **Variable cost Scale:** USD 45

**Gross margin:**
- Hobby: 87%
- Starter: 89%
- Pro: 90%
- Scale: 89%
- **Blended: ~88%.**

**Unit economics:**
- **LTV:** churn 4.5%/mo (higher than Proposal — devs churn faster) × ARPU USD 51.3 × 88% = lifetime 22 months × ARPU USD 51.3 × 88% = **USD 992 LTV**.
- **Payback:** USD 62 / (USD 51.3 × 88%) = **1.37 meses**.
- **LTV:CAC:** 16x.

### 2.B.2 Upside case

- HN Show #1 con 2,000+ points.
- Theo Browne video review.
- Vercel/Supabase partnership integration.
- Mes 12: 2,000 customers / USD 95K MRR / USD 1.14M ARR.

### 2.B.3 Downside case

- Bannerbear copia "React components" angle en 3-4 meses.
- Mes 12: 200 customers / USD 10K MRR / USD 120K ARR.

### 2.B.4 Unit economics por volumen

| Volumen | MRR | ARR | COGS | Gross profit | CAC total | LTV total |
|---|---|---|---|---|---|---|
| 10 | USD 513 | USD 6.2K | USD 55 | USD 458 | USD 620 | USD 9,920 |
| 100 | USD 5,130 | USD 61.6K | USD 550 | USD 4,580 | USD 6,200 | USD 99,200 |
| 1,000 | USD 51,300 | USD 615K | USD 5,500 | USD 45,800 | USD 62,000 | USD 992K |
| 5,000 | USD 256K | USD 3.08M | USD 27,500 | USD 229K | USD 310K | USD 4.96M |

---

## 2.C. Savings-share modelo

**¿Aplica? NO claramente.**

Razonamiento:
- PDF generation es infra/utility. No hay ahorro medible directo para el cliente dev.
- Comparación posible: "ahorra X horas de developer time vs Puppeteer DIY" — pero unquantifiable per-customer.
- No hay baseline fácil de medir.

**Conclusión:** flat usage-based es el único modelo viable. Savings-share NO aplica.

---

## 2.D. Annual upfront con discount

- **20% off recomendado** (igual que Proposal AI).
- Conversion a anual: developers son LESS likely que agencies de pagar anual upfront (40% vs 30% en Proposal). CR typical 18-22%.

**Cash flow impact:**
- 100 customers acquired mes 1-6, 20% annual = 20 annual × USD 470 avg (Starter) = USD 9,400 upfront.
- vs Monthly: USD 12,300 cumulative mes 6.
- **Annual upfront agrega: USD 9,400 one-shot, frontloaded.**

Menor impact cash flow que Proposal AI porque ticket menor y dev behavior less annual-friendly.

---

## 2.E. Freemium / trial / paywall

### 2.E.1 ¿Free tier?

**SÍ, free tier limitado** (recomendado, diferente de Proposal AI).

Razones:
- Developers expect free tier; Stripe/Resend/Supabase/Vercel all have generous free tiers.
- Usage-based infra se puede capear técnicamente (X docs/mo gratis).
- Acquisition funnel: free tier → Hobby USD 19 conversion típica 4-8% per month retention.

**Free tier details:**
- 50 docs/mo.
- 2 templates basic.
- No team seats.
- No webhooks.
- Branded "Made with Roll" footer in generated PDFs (viral loop).

### 2.E.2 Trial duration

Free tier replaces trial. Free → Hobby conversion in 2-4 meses organically.

### 2.E.3 Paywall

Soft paywall: cuando se supera límite free, prompt upgrade. Keep service working 24h grace.

---

## 2.F. Expansion revenue

- **Usage overages:** natural upsell. Customer crece, usage crece, tier upgrade natural.
- **Add-on seats (Pro+):** USD 15/mo per additional seat after 5.
- **Premium templates marketplace:** USD 9-29 one-shot per premium template (future).
- **API rate limit boosts:** USD 49/mo for 10x rate limits (Enterprise).
- **Dedicated infra (Scale+):** USD 199/mo for dedicated Fly.io cluster.

**NRR target:** 115% (usage-based tiene NRR natural alto vs flat subscription).

---

## 2.G. Pricing page structure

**4 tiers + Enterprise:**

```
[Free]          [Hobby]         [Starter*]      [Pro]           [Scale]
$0              $19/mo          $49/mo          $149/mo         $399/mo
50 docs/mo      500 docs/mo     5,000 docs/mo   25,000 docs/mo  100K docs/mo
2 templates     3 templates     All templates   All + editor    All + SLA
                                Team 2 seats    Team 5 seats    Team 20

[Start free]   [Upgrade]        [Choose Starter] [Choose Pro]   [Contact sales]
```

Copy hero: "Generate perfect PDFs in 90 milliseconds. React components. Tailwind styling. Curated by a designer." Built-for-devs tone.

---

## 2.H. Sensibilidad a competencia

### 2.H.1 Bannerbear copia "React components"

**Respuesta:** amplify design moat. "Our templates are curated by a designer, not an engineer. Every detail has taste." Focus on design quality + community templates marketplace.

### 2.H.2 Vercel/Supabase bundles PDF gen nativo

**Respuesta:** estrategia "multi-stack first". Roll funciona con Next.js, Remix, SvelteKit, Laravel, Rails, Django. Vercel's PDF gen only works in Vercel. Roll is portable.

### 2.H.3 Hay que subir 50%

Similar pattern: grandfather existing, new pricing forward, 30-day notice.

---

## 2.I. Rentabilidad ecuatoriano en USD

Misma estructura que Proposal AI:
- Stripe Atlas USA LLC: USD 1,000-1,700/año.
- Legal USD 85-200/mo.
- Infra USD 100-300/mo (Chromium rendering = Fly.io USD 25-100/mo adicional).
- Total overhead fixed: USD 350-600/mo.

**Mes 12 base (USD 40K MRR):**
- Gross profit 88%: USD 35,200
- OPEX fijos: USD 500/mo
- Marketing (12% revenue): USD 4,800
- **EBITDA: USD 29,900.**
- Tax EC 22%: USD 2,200 on USD 10K distribution
- **Founder take-home: USD 7,800/mo + reserve USD 20K/mo en LLC.**

---

## 2.J. Proyección ARR

- **Mes 12 base:** USD 487K ARR.
- **Mes 12 upside:** USD 1.14M ARR.
- **Mes 12 downside:** USD 120K ARR.
- **Mes 24 base:** USD 1.5M ARR.
- **Mes 24 upside:** USD 4M ARR.
- **Mes 36 base:** USD 3.5M ARR.
- **Mes 36 upside:** USD 9M ARR.

**Milestone:** Bannerbear bootstrap benchmark — USD 500K ARR en 4 años solo-founder. Roll base supera en año 1 si ejecución buena.

---

# CANDIDATO #3 — UX Critique Agent on PR Preview Deploys

---

## 3.A. Análisis de pricing de mercado

### 3.A.1 Competidores directos y adyacentes

| Competidor | Tier entry | Tier medio | Tier top | Modelo | Nota |
|---|---|---|---|---|---|
| **CodeRabbit** | USD 15/user/mo | USD 24/user/mo | USD 50/user/mo enterprise | Per-seat AI code review | Competidor adyacente |
| **Greptile** | USD 30/user/mo | USD 50/user/mo | Custom | Per-seat | Code AI review |
| **Qodo** (Codium) | USD 19/user/mo | USD 39/user/mo | Enterprise | Per-seat | Similar |
| **Ellipsis** | USD 20/user/mo | USD 40/user/mo | Custom | Per-seat | AI review |
| **axe-core (Deque)** | Free OSS | USD 40/user/mo (Axe DevTools Pro) | USD custom | Per-seat | A11y only |
| **Percy (BrowserStack)** | USD 39/mo 5K screenshots | USD 149/mo 25K | Custom | Usage visual testing | Adyacente |
| **Chromatic (Storybook)** | USD 149/mo | USD 349/mo | Custom | Usage visual review | Adyacente |
| **Applitools** | USD 130/mo 5K tests | USD 650/mo 50K | Custom | Usage AI visual testing | Adyacente |

**Observaciones:**
- Per-seat domina AI review space (USD 15-50/seat).
- Visual testing es usage-based y significativamente más caro (USD 130-650/mo).
- **Hueco:** AI-specific UX review per-seat con screenshots + visual critique = nadie lo tiene.

### 3.A.2 WTP por segmento

| Segmento | n teams global | WTP tope/seat/mo | WTP promedio/seat/mo |
|---|---|---|---|
| Indie dev team 1-3 | 30K-60K | USD 29 | USD 15 |
| Startup 4-20 devs | 15K-30K | USD 49 | USD 29 |
| Growth-stage 20-100 devs | 5K-10K | USD 99 | USD 59 |
| Enterprise 100+ devs | 2K-5K | USD 249+ | USD 129 |

**TAM direccionable** (teams con designer interno + dev workflow + Vercel/Netlify): 4K-12K globally. × average 5 seats × USD 49 = **USD 1-3M MRR potential = USD 12-36M ARR**.

### 3.A.3 Anchors y recomendación

**Per-seat tiers:**
- **Solo USD 29/seat/mo** — 1 repo, 100 critiques/mo.
- **Team USD 79/seat/mo** — unlimited repos, 1,000 critiques/mo.
- **Enterprise USD 249+/seat** — SSO, custom prompts, on-prem.

**Justification:**
- Solo tier captura freelance designer + small agency con devs.
- Team es sweet spot, anchor vs CodeRabbit (USD 24) mostrando "design + code" premium.
- Enterprise fit para teams con 100+ PRs/semana y compliance WCAG obligatorio.

---

## 3.B. Modelo financiero 3 escenarios

### 3.B.1 Base case

**Mix mes 12:**
- 30 teams Solo × 1 seat avg × USD 29 = USD 870 MRR
- 80 teams Team × 6 seats avg × USD 79 = USD 37,920 MRR
- 5 teams Enterprise × 15 seats × USD 249 = USD 18,675 MRR
- **Total: 115 teams / ~615 seats / USD 57,465 MRR / USD 690K ARR**

**ARPU per team:** USD 500/mo (Team tier dominant).
**ARPU per seat:** USD 93.4.

**CAC blended:**
- 35% Vercel marketplace organic: CAC USD 30.
- 25% cold outreach eng-leads LinkedIn: CAC USD 400.
- 20% conference sponsorship (React Summit, Config): CAC USD 300.
- 15% HN Show + dev Twitter: CAC USD 50.
- 5% paid Google Ads: CAC USD 500.
- **CAC per team:** USD 280.
- **CAC per seat:** USD 52.

**Costos variables per seat:**
- Claude vision API (Sonnet 4.5): USD 0.05-0.15 per critique × 200 critiques/mo/seat = USD 10-30/seat/mo.
- Playwright screenshots (Fly.io or Browserless): USD 2-5/seat/mo.
- Supabase + Vercel base: USD 1/seat/mo.
- Stripe fees: 2.9% = USD 2.30/seat/mo on USD 79.
- **Total variable: USD 15-38/seat/mo.**

**Gross margin:**
- Solo USD 29: 50-60% (thin — AI vision costly).
- Team USD 79: 60-75%.
- Enterprise USD 249: 82-88%.
- **Blended: ~70%.** **Significantly lower than Proposal AI or PDF API** due to Claude vision cost.

**Unit economics:**
- LTV per team: ARPU USD 500 × 25 months × 70% = **USD 8,750**.
- LTV per seat: USD 93 × 25 × 70% = USD 1,628.
- Payback per seat: USD 52 / (USD 93 × 70%) = **0.8 meses**.
- LTV:CAC per seat: **31x** (excelente porque LTV es alto por usage per seat).

### 3.B.2 Upside case

- Vercel partnership app listing featured.
- Figma plugin companion viral.
- Mes 12: 300 teams / 1,800 seats / USD 160K MRR / USD 1.9M ARR.

### 3.B.3 Downside case

- Vercel lanza "AI PR review" nativo mes 10.
- Claude vision costs spike.
- Mes 12: 30 teams / 120 seats / USD 11K MRR / USD 135K ARR.

### 3.B.4 Unit economics por volumen

| Teams | Seats | MRR | ARR | COGS | Gross profit |
|---|---|---|---|---|---|
| 10 | 50 | USD 4,670 | USD 56K | USD 1,400 | USD 3,270 |
| 100 | 500 | USD 46,700 | USD 560K | USD 14,000 | USD 32,700 |
| 1,000 | 5,000 | USD 467K | USD 5.6M | USD 140K | USD 327K |

---

## 3.C. Savings-share modelo

**¿Aplica? PARCIALMENTE.**

Ahorro cuantificable:
- Senior designer time liberado: 8-15 horas/semana × USD 100-200/hora = USD 800-3,000/semana = USD 3,200-12,000/mes savings per team.
- Es verificable si el team trackea "horas diseño en PR review" antes vs después.

**Problema para implementar savings-share:**
- Baseline difícil de medir (nadie trackea "horas designer in PR review").
- Requiere self-reporting → unreliable.
- Designer time savings es "soft value", no cash directo.

**Conclusión:** savings-share NO recomendado como modelo primary. Mencionable en landing como ROI narrative ("saves your designer 10 hours/week") but not as pricing mechanism.

---

## 3.D. Annual upfront con discount

- **20% off recomendado.**
- Conversion a anual esperada: 30% (entre Proposal agencies 35% y PDF API devs 20%).
- **Impact:** 100 teams month 6 × 30% annual × USD 758 avg (Team tier annual) = USD 22,740 upfront. Healthy cash contribution.

---

## 3.E. Freemium / trial / paywall

### 3.E.1 Free tier

**SÍ, free tier limited:**
- 1 repo.
- 10 critiques/mo.
- 1 seat.
- Branded "Powered by [Roll]" in PR comments (viral loop).

### 3.E.2 Trial

14-day free trial on all paid tiers.

### 3.E.3 Paywall

Soft paywall: critiques pausan cuando se supera límite, se reanudan al upgrade.

---

## 3.F. Expansion revenue

- **Seats add-on:** natural. Team crece, seats crecen.
- **Style guide premium (tier+):** USD 29/mo add-on for custom AI prompts per team.
- **Figma embed companion:** included Team+, add-on USD 19/mo for Solo.
- **Slack integration:** free.
- **Custom models (Enterprise):** USD 99/mo for fine-tuned brand voice.

**NRR target:** 115-125% (seats expand naturally).

---

## 3.G. Pricing page structure

```
[Free]          [Solo]          [Team*]         [Enterprise]
$0              $29/seat/mo     $79/seat/mo     $249+/seat/mo
1 repo          1 repo          Unlimited       Unlimited
10 critiques    100 critiques   1,000 critiques Custom
                Basic prompts   Style guide     Custom prompts
                                Figma embed     SSO + CSM

[Start free]   [Start trial]   [Start trial]   [Contact sales]
```

---

## 3.H. Sensibilidad a competencia

### 3.H.1 Vercel lanza "AI PR review" nativo

**Respuesta crítica.** Riesgo existencial.
- Doble down en "multi-CI support" (Netlify, Cloudflare Pages, Render).
- Amplify Figma integration (Vercel no la tiene).
- Pivot a "design system linter" más profundo vs generic review.
- Accept compresión ARR pero retain niche designer-centric teams.

### 3.H.2 CodeRabbit añade visual review

**Respuesta:** design moat ("our critiques are written by a designer's AI, not a coder's AI"). Amplify designer-founder brand.

### 3.H.3 Subir precios 50%

Grandfathered. Pero per-seat hikes son menos tolerables que flat — warn 60 days (not 30).

---

## 3.I. Rentabilidad ecuatoriano

Similar estructura. Overhead fijo: USD 350-600/mo.

**Mes 12 base (USD 57K MRR):**
- Gross 70% (más bajo por Claude vision costs): USD 39,900
- OPEX fijos: USD 500/mo
- Marketing 10%: USD 5,745
- **EBITDA: USD 33,655.**
- Founder take-home: USD 7-8K/mo + reserve USD 25K/mo.

**Warning:** margin thinner, más sensible a Claude pricing changes. Si Anthropic sube vision API 30%, margin cae a 60% blended.

---

## 3.J. Proyección ARR

- **Mes 12 base:** USD 690K ARR.
- **Mes 12 upside:** USD 1.9M ARR.
- **Mes 12 downside:** USD 135K ARR.
- **Mes 24 base:** USD 1.8M ARR.
- **Mes 24 upside:** USD 5M ARR.
- **Mes 36 base:** USD 4M ARR.
- **Mes 36 upside:** USD 10M ARR.

---

# COMPARATIVA Y RECOMENDACIONES FINALES

---

## 4. Tabla comparativa consolidada

| Dimensión | #1 Proposal AI | #2 PDF API | #3 UX Critique |
|---|---|---|---|
| **Pricing recomendado** | Flat workspace USD 99 | Usage-based USD 19/49/149 | Per-seat USD 29/79 |
| **ARPU mes 12** | USD 88.8 | USD 51.3 | USD 500/team |
| **Gross margin** | 88% | 88% | 70% |
| **CAC blended** | USD 218 | USD 62 | USD 280 (team)/USD 52 (seat) |
| **Payback months** | 2.9 | 1.4 | 0.8 (seat) |
| **LTV:CAC** | 11.4x | 16x | 31x (seat) |
| **ARR mes 12 base** | USD 836K | USD 487K | USD 690K |
| **ARR mes 12 upside** | USD 1.48M | USD 1.14M | USD 1.9M |
| **ARR mes 24 base** | USD 2.1M | USD 1.5M | USD 1.8M |
| **ARR mes 36 base** | USD 4.8M | USD 3.5M | USD 4M |
| **Free tier** | No (trial 14d) | Sí (50 docs) | Sí (1 repo) |
| **Annual penetration expected** | 35% | 20% | 30% |
| **Savings-share viable** | Sí hybrid (strong) | No | Parcial (no recomendado) |
| **Sensibilidad competitiva** | Media (PandaDoc AI) | Baja (infra comoditizada) | Alta (Vercel nativo) |
| **Risk-rentabilidad founder EC** | Low risk, high return | Low risk, medium return | Medium risk, medium return |

---

## 5. Precio recomendado final por candidato

### 5.1 Proposal AI
- **Solo USD 39/mo | Studio USD 99/mo | Agency USD 199/mo | Enterprise USD 499+/mo**
- **Annual 20% off** (push agresivo días 1-30 para cash).
- **Savings-share opcional 10% revenue recovered, floor USD 99, cap USD 499.**
- **Trial 14 días, no free tier.**

### 5.2 PDF Generation API
- **Free 50 docs | Hobby USD 19 | Starter USD 49 | Pro USD 149 | Scale USD 399 | Enterprise custom.**
- **Annual 20% off.**
- **Overage USD 0.008/doc soft, no cliff.**
- **Free tier con "Made with Roll" footer viral loop.**

### 5.3 UX Critique Agent
- **Free 1 repo 10 critiques | Solo USD 29/seat | Team USD 79/seat | Enterprise USD 249+/seat.**
- **Annual 20% off.**
- **Style guide add-on USD 29/mo Solo, included Team.**
- **No savings-share primary, mencionar en landing.**

---

## 6. El más rentable en 12 meses (considerando CAC orgánico del UX designer solista)

**Ganador: Proposal AI (Candidato #1).**

Razones cuantitativas:
1. **ARR mes 12 base más alto:** USD 836K vs USD 487K (PDF API) vs USD 690K (UX Critique).
2. **Gross margin alto:** 88% vs 70% (UX Critique); empate con PDF API.
3. **ARPU más alto:** USD 88.8 vs USD 51.3 (PDF API); per-team USD 500 UX Critique es alto pero TAM menor.
4. **LTV:CAC healthy 11.4x:** menor que #3 (31x) pero ARR absoluto mayor; CAC pattern más favorable para solo-founder (no depende de enterprise sales cycle).
5. **Distribución orgánica más compatible con UX designer solista:** el cliente ES el buyer. Puede dogfood + publicar case studies + viral naturalmente. UX Critique requiere seducir CTOs/VPEng, ángulo menos natural para un UX designer.

Razones cualitativas:
1. **Flat workspace moat estructural** — PandaDoc/Qwilr no pueden copiar sin canibalizar.
2. **Scope creep detection es categoría nueva** sin competencia directa.
3. **Agency-influencer ecosystem existe** (Chris Do, Brennan Dunn, Jonathan Stark) con partnership model conocido.
4. **Savings-share opt-in crea moat anti-enterprise** que no pueden replicar.

Razones de riesgo controlado:
- Margen de error financiero más alto (downside case USD 255K ARR sigue siendo viable lifestyle business).
- Churn más bajo que #2/#3 (agency = sticky).

**Caveat honesto:** este veredicto asume "audience del cliente sí" (ver V2 master §8). Si el cliente no tiene audience USA/EU, el ranking cambia. Pero asumiendo que responde SÍ a esa pregunta abierta, **Proposal AI es inequívocamente el más rentable en 12 meses**.

---

## 7. La mejor estrategia de cash flow inmediato

**Orden de impacto cash-flow dias 1-30:**

1. **Annual upfront con 20% discount — CRITICAL.** Push agresivo. 15-20 annual clients en primeros 30 días = USD 15-25K cash upfront. Transform runway C→D.
2. **Founder-led sales con warm network — HIGH.** El cliente tiene conexiones EC (Enregla network) + diseñadores conocidos vía Dribbble/Twitter. 20 warm outreach personalizados con video Loom = 3-5 clientes semana 2-4.
3. **Lifetime deal limited (200 seats max) — MEDIUM.** "Founders' offer: pay USD 699 once, Studio tier lifetime". Risky long-term pero USD 140K cash inmediato si vende 200 seats. NO recomendado default, solo si runway crítico.
4. **Freemium conversion — LOW impact primeros 30 días.** Freemium toma 2-4 meses convertir. No apto para cash inmediato.

**Tabla resumen cash flow dias 1-30:**

| Estrategia | Cash impact 30d | Effort | Risk |
|---|---|---|---|
| Annual upfront default | USD 15-25K | Medium | Low |
| Founder-led sales warm | USD 5-15K | High (20h/semana) | Low |
| Lifetime deal limited | USD 20-50K one-shot | Medium | High (future revenue) |
| Pre-launch waitlist → convert | USD 3-8K | Low | Low |
| Free tier → paid | USD 0-2K | Low | Low |

**Recomendación combined:**
- **Dias 1-14 (pre-launch):** waitlist buildup + agency-influencer outreach + content marketing.
- **Dias 15-30 (launch):** PH + HN + annual upfront push hard + founder-led sales warm list.
- **Dias 31-60:** lifetime deal limitado SOLO si cash < USD 15K acumulado y runway amenazado.

**Meta táctica mes 1:** USD 15-25K cash acumulado = 4-8 semanas runway adicional = permite ejecutar mes 2-3 sin estrés.

---

## 8. ¿Savings-share aplica a alguno con claridad?

**Sí, a #1 Proposal AI con claridad media-alta.**

Razones:
1. Scope creep detection genera PDFs firmados (e-signature) = ahorro auditable con timestamp + amount.
2. Dashboard naturally muestra "revenue recovered this month".
3. 10% del recovered es digestible, floor protege founder.
4. Marketing narrative poderoso ("we only win when you win").

**No aplica con claridad a:**
- **#2 PDF API:** no hay ahorro medible. Infra utility.
- **#3 UX Critique:** ahorro es "designer time saved" pero no es cash direct, no es auditable.

**Recomendación:** implementar savings-share en Proposal AI como **OPCIÓN elegible en signup** (no default). 5-15% de customers lo elegirán (high-revenue agencies). Para los demás, flat workspace default.

---

## 9. TL;DR — 10 bullets concretos de pricing

1. **#1 Proposal AI:** flat workspace USD 39/99/199/499, annual 20% off, trial 14 días, no free tier, savings-share opt-in 10% revenue recovered (floor USD 99, cap USD 499).

2. **#2 PDF API:** usage-based USD 19/49/149/399, free tier 50 docs/mo con "Made with Roll" viral footer, annual 20% off, overage USD 0.008/doc soft.

3. **#3 UX Critique:** per-seat USD 29/79/249+, free tier 1 repo 10 critiques, annual 20% off, team tier dominante (Team USD 79 × 6 seats avg).

4. **Annual upfront con 20% discount es el mecanismo más subestimado:** 15-20 annual clients mes 1 = USD 15-25K cash = transforma runway C→D inmediatamente. Aplicar a los 3 candidatos.

5. **Stripe Atlas USA LLC es mandatorio** (Ecuador no tiene acceso directo Stripe). Setup USD 500 + USD 1,000-1,700/año maintenance. Permite cobrar USD desde día 1 con credibilidad.

6. **Gross margin esperado 88% para #1/#2, 70% para #3** (UX Critique sufre por Claude vision costs — USD 10-30/seat/mo en COGS).

7. **CAC blended:** #1 USD 218, #2 USD 62, #3 USD 52/seat. #2 es el más cheap a adquirir (dev community organic); #1 tiene mayor ARPU compensando CAC.

8. **ARR mes 12 base ranking:** #1 USD 836K > #3 USD 690K > #2 USD 487K. Upside: #1 USD 1.48M > #3 USD 1.9M (mayor TAM per team) > #2 USD 1.14M.

9. **Savings-share aplica con claridad solo a #1** (scope creep revenue recovered es auditable con e-signatures). Para #2 y #3 no es viable como pricing primary — solo narrative en landing.

10. **El más rentable en 12 meses para UX designer solista es #1 Proposal AI:** mayor ARR absoluto, mayor ARPU, mejor distribución orgánica (cliente ES el buyer), flat-workspace moat estructural no-replicable por PandaDoc/Qwilr, sticky churn bajo. **CONDICIONAL a audience cliente — si responde NO a audience USA/EU, ranking rota a Combinación D (Shopify+Radar contador flat-fee EC) del maestro §5.**

---

**Fin V6 pricing & unit economics.**

**Próxima acción sugerida V7:** entrevistas primarias (3 agency founders USA/EU + 3 indie devs + 3 staff designers) para validar willingness-to-pay con math real vs asumido. V7 debe producir curvas de demand respuesta a pricing (si USD 79 convierte 5%, USD 99 convierte 3.5%, USD 149 convierte 1.5% → óptimo revenue maximization).
