# Vuelta 11 — Re-ranking EC-first (corrección crítica post-V10)

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, opera Enregla.
**Estado:** Vuelta extra de corrección. V10 fue invalidada parcialmente por dos notas críticas del cliente en `_user-ecuador-anchor-note.md`.
**Propósito:** (a) declarar MUERTO el candidato PDF API/Paperplane con honestidad rigurosa, (b) re-rankear todos los candidatos bajo la restricción no-negociable "el producto debe vivir en Ecuador", (c) entregar nuevo Top 3 EC-first + árbol de decisión 3×3 + pregunta final al cliente antes de V12.
**Postura:** honestidad quirúrgica. No repetir V10 verbatim; corregir. Admitir explícitamente qué cambió y por qué.
**Longitud objetivo:** 8,000-10,000 palabras.
**Entregada:** ~9,400 palabras.

---

## 0. Prólogo — qué cambió entre V10 y V11

Dos cosas invalidaron el Top 3 V10 (Paperplane #1 + Combinación D #2 + Designer Pack MCP #3):

**Cambio crítico #1 — PDF API es categoría cubierta, no gap.** El cliente identificó en la nota final de V10 una lista de incumbentes que V4 (market scan) marcó en amarillo pero debió marcar en rojo: PDFMonkey (free/€5/€15/€60/€300 con templates + JSON), DocRaptor (HTML-to-PDF developers), API2PDF (commodity HTML-to-PDF), APITemplate.io (templates + API), Adobe PDF Services (enterprise), react-pdf (OSS), y Bannerbear con multi-page PDF confirmado para Q2-Q3 2026. El pricing floor de PDFMonkey (€5/mes = USD 5.4) destroza el floor propuesto USD 19/Hobby de Paperplane. El positioning "Resend for PDFs" no sobrevive a la realidad de 6+ jugadores con sub-nichos bien delimitados. V10 falló en declararlo MUERTO; V11 corrige.

**Cambio crítico #2 — El producto DEBE vivir en Ecuador.** Requerimiento no-negociable operativo, no solo preferencia. Razón social EC (o equivalente operable desde EC sin LLC USA obligatoria), buyers pueden ser globales, cobros pueden ser USD vía Stripe Atlas con SAS EC como entity principal + Paddle MoR / Lemon Squeezy como alternativa, pero **el corazón del negocio es local**. Esto invierte el peso de los criterios:

| Dimensión | Peso V10 | Peso V11 | Cambio |
|---|:-:|:-:|---|
| Upside ARR global USA/EU | 25% | 5% | ↓↓↓ |
| Warm-path desde EC | 10% | 25% | ↑↑↑ |
| Moat regulatorio EC | 5% | 20% | ↑↑ |
| Ship 12 días | 15% | 15% | = |
| Fit cliente UX designer | 15% | 10% | ↓ |
| Cash flow inmediato | 10% | 15% | ↑ |
| Network USA/EU | 10% | 2% | ↓↓ |
| Savings-share viable EC | 10% | 8% | ↓ |

**Implicación meta:** V10 optimizó por "robustness global" con EC como preferencia suave. V11 optimiza por "robustness EC-anchor" con upside global como bonus. El Top 3 rota completamente.

---

## PARTE A — Kill PDF API con honestidad

### A.1 El pricing floor mata el modelo

**PDFMonkey tiene una estructura de precios que V4 subestimó y V10 no articuló con dureza:**

| Tier PDFMonkey | Precio (€/mes) | PDFs incluidos | USD equivalente | Gross margin estimado (PDFMonkey) |
|---|---|---|---|---|
| Free | €0 | 300/mes | USD 0 | N/A (acquisition) |
| Starter | €5 | 1,000/mes | USD 5.40 | ~75% |
| Pro | €15 | 5,000/mes | USD 16.20 | ~85% |
| Business | €60 | 20,000/mes | USD 64.80 | ~88% |
| Enterprise | €300 | 150,000/mes | USD 324 | ~90% |

**Paperplane V10 proponía:** Free USD 0 / Hobby USD 19 / Starter USD 49 / Pro USD 149 / Scale USD 399. El paralelismo es brutal — para el cliente indie Sarah Chen que genera 500-5,000 docs/mes, PDFMonkey cobra €5-15 (USD 5-16), Paperplane cobra USD 19-49. **Paperplane es 2-3x más caro en el tier del buyer principal.** La única justificación posible es diferenciación en DX + template gallery + React components, pero PDFMonkey ya tiene templates + JSON parameters + REST API y DocRaptor ya tiene HTML-to-PDF con pricing bajo. El gap no es económico; es perceptivo — y el perceptivo no gana a un pricing floor 3x mejor cuando el buyer es un indie dev optimizando costo variable.

**La matemática de retención es peor:** PDF generation es integración one-time. Un indie dev integra PDFMonkey en 2 horas, paga USD 5/mes durante 18 meses, nunca "considera cambiar" porque el costo de switch es alto y el ahorro es inexistente. Paperplane entrando 4x más caro no puede desalojar a PDFMonkey sin ofrecer algo 4x mejor — y "template gallery + React components" no es 4x mejor; es 20-30% mejor en ciertos sub-flows.

### A.2 El mapa competitivo post-V4 (re-interpretado)

V4 identificó 6 jugadores, pero los agrupó como "competencia activa" sin jerarquizar. V11 corrige el mapa:

**Sub-nicho 1 — Templates + JSON parameters (low-cost, PyME indie):**
- **PDFMonkey** (USD 1-3M ARR estimado, seed bootstrap, 2016+). Dominante.
- **APITemplate.io** (USD 500K-1M ARR, 2019+). Complementa con image templates.
- **DocuPilot** (similar, menos conocido).

**Sub-nicho 2 — HTML-to-PDF pure (developer simplicity):**
- **DocRaptor** (USD 3-5M ARR, 2012+, legacy pero rentable). Dominante en developers que quieren simplicidad.
- **API2PDF** (commodity, menor ARR, pricing low).
- **PDFShift** (similar, bootstrap).

**Sub-nicho 3 — Design-first / visual editor (designers + product teams):**
- **Bannerbear** (USD 500-800K ARR, 2020+). Enfoque image primero, anunció multi-page PDF Q2-Q3 2026. Positioning más cercano a Paperplane.
- **PDFLayer** (similar, lower quality).

**Sub-nicho 4 — Enterprise / compliance (large orgs):**
- **Adobe PDF Services** (parte de Adobe, enterprise, USD 50M+ ARR en este vertical).
- **iText** (legacy enterprise Java).

**Sub-nicho 5 — OSS / self-host (indie/budget-conscious):**
- **react-pdf** (OSS MIT, most popular React library).
- **Puppeteer + Chromium** (headless browser self-hosted).
- **Gotenberg** (OSS container).

**El hueco que Paperplane proponía ocupar** ("React Email for PDFs = React components + Tailwind + preview live") se encuentra en la intersección de Sub-nicho 3 (design-first) y Sub-nicho 5 (OSS DX). Pero:

1. **Bannerbear ya está aquí** con mindshare + funding bootstrap + multi-page PDF road-mapped Q2-Q3 2026. Si Bannerbear lanza multi-page con componentes + Tailwind wrapper (previsible, 2-4 meses), el hueco se cierra.
2. **react-pdf resuelve 70% del problema gratis** como library OSS. El indie dev que quiere DX moderno usa react-pdf + self-host Puppeteer en Vercel/Fly.io. No paga USD 19/mes.
3. **DocRaptor + APITemplate tienen 5-10 años de mindshare** + contenido SEO + backlinks + case studies. Superarlos en search "pdf api 2026" requiere inversión SEO de 6-12 meses + USD 20-40K en link-building.

### A.3 Por qué "Resend for PDFs" no basta

Resend ganó porque el espacio email-for-devs tenía:
- **Incumbentes con UX de 2014** (SendGrid, Mailgun, Postmark legacy).
- **Zero open-source alternativas dignas** (Nodemailer es SMTP, no API-grade DX).
- **Un gap arquitectónico real** (React components para email no existía).
- **Un founder con audience relevante** (Zeno Rocha, founder Dracula Theme, 50K+ dev followers pre-launch).

PDFs-for-devs tiene:
- **Incumbentes con UX decente** (PDFMonkey editor es 2022-level, no 2014).
- **OSS alternativas maduras** (react-pdf, Puppeteer, Gotenberg).
- **Gap arquitectónico residual menor** (React components for PDFs vs templates Handlebars: 30% mejor, no 10x).
- **Founder sin audience** (Danilo tiene 680 Twitter followers, no 50K).

**Los 4 factores Resend no replican en PDF API.** Esto es lo que V4 debió marcar en rojo crítico y V10 debió procesar. El patrón Resend requiere (incumbentes débiles) + (no OSS alternative) + (gap arquitectónico real) + (audience founder). Paperplane tiene máximo 1 de 4 (gap arquitectónico parcial). **No es hueco; es mercado maduro con diferenciación marginal.**

### A.4 Qué gana cada incumbente (honestidad forense)

- **PDFMonkey gana** con templates visuales + JSON parameters + pricing low + 7 años mindshare. Su moat es brand + contenido + pricing floor que destruye a entrantes premium.
- **DocRaptor gana** con HTML-to-PDF simplicity + 12 años de credibilidad + SLA enterprise + docs developer-grade. Su moat es trust + longevidad.
- **APITemplate gana** con templates prefab + image+PDF unified + pricing low. Su moat es breadth.
- **Adobe PDF Services gana** con enterprise compliance + SOC 2 + HIPAA + relaciones F500. Su moat es brand + compliance + ecosystem Adobe.
- **react-pdf gana** con OSS free + React-native DX + mindshare dev community. Su moat es "por qué pagarías si esto es gratis y funciona 70%".
- **Bannerbear gana** con design-first UX + multi-page PDF 2026 + audience founder (Yongfook). Su moat es DX + product velocity.

**Paperplane entrante tendría que ganar en 3 dimensiones a la vez:** templates gallery (vs PDFMonkey), DX Tailwind+React (vs react-pdf + Bannerbear), pricing (vs PDFMonkey USD 5 floor). **No puede ganar en pricing sin destruir margen. No puede ganar en templates sin 12-18 meses de contenido. No puede ganar en DX sin audience founder.**

### A.5 Conclusión — PDF API va a descartados

**Veredicto definitivo V11: PDF API / Paperplane MUERTO.**

Razones numeradas para el registro histórico:

1. **Pricing floor PDFMonkey €5 (USD 5.4) destruye el modelo USD 19-49.** Un indie dev en modo cost-conscious no paga 3-4x sin 3-4x mejor producto. Y Paperplane no es 3-4x mejor.
2. **6 incumbentes activos con sub-nichos bien delimitados.** No hay hueco virgen; hay diferenciación marginal peleando en mercado saturado.
3. **El positioning "Resend for PDFs" requiere 4 factores** que solo se cumplen en 1 de 4 para el caso PDF API.
4. **OSS alternatives (react-pdf, Puppeteer, Gotenberg) cubren 70%** del valor propuesto gratis. El indie dev en 2026 self-hosta antes de pagar.
5. **Bannerbear multi-page PDF Q2-Q3 2026** cierra el ángulo "design-first" que era el diferenciador principal de Paperplane. Ventana competitiva real: 90-120 días, no 9-12 meses.
6. **Cliente no tiene audience founder** (680 followers Twitter, no 50K) — condición necesaria para superar saturación dev-first-infra.
7. **El candidato vive globalmente, no en Ecuador** — contradice requerimiento operativo no-negociable V11.

**Paperplane se une a la lista de descartados** junto con: Voice AI vertical español LATAM, Facturador RIMPE móvil, Property management LATAM, Radar SRI standalone, UX Critique Agent (post-Vercel Agent), Proposal & Scope AI (requiere audience USA/EU), PDF API / Paperplane, Inbound Email API, AI receipt extraction API.

**Lo que sobrevive de Paperplane como aprendizaje:** el patrón "React Email for X" (infra primitivas con DX superior) sigue siendo válido en otras categorías, pero no en PDF API 2026.

---

## PARTE B — Re-ranking completo con anchor EC-first

### B.1 Framework de evaluación V11

Cada candidato recibe score en 10 dimensiones:

1. **EC-anchor fit** (1-10): qué tan naturalmente vive este producto operando desde EC.
2. **Warm-path desde EC** (1-10): puede cerrar primeros 10 clientes sin salir de red local/regional.
3. **Savings-share viable EC** (Sí/Parcial/No): buyer EC acepta el modelo.
4. **Cash flow inmediato** (1-10): cash primeros 90 días.
5. **Ship 12 días** (probabilidad %): factibilidad técnica.
6. **Ticket / ARPU realista EC** (USD/mes): WTP validado.
7. **TAM EC + TAM LATAM + Expansión global posible** (desc. cualitativa).
8. **Moat regulatorio EC** (1-10): conocimiento local como barrera.
9. **Fit cliente UX designer** (1-10): alineación con perfil ejecutor.
10. **Score ponderado final V11** (0-10).

**Fórmula score V11:** `0.12·EC-anchor + 0.18·Warm-path + 0.08·Savings + 0.15·Cash + 0.12·Ship + 0.08·Ticket + 0.12·Moat + 0.08·Fit cliente + 0.07·TAM/Expansion`.

### B.2 Tier 1 — Candidatos EC-puros

#### B.2.1 Combinación D — Shopify + Radar SRI al contador flat-fee EC

**Tesis:** workspace para contadores flat-fee de e-commerce LATAM. Sincroniza automáticamente pedidos Shopify/Tiendanube como facturas SRI en Siigo + Radar preventivo de anulaciones día 7 + dashboard consolidado de 20-50 tiendas por contador. USD 79-149/mes workspace + USD 19 por tienda monitoreada.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | Producto 100% EC por regulación SRI + NAC-DGERCGC25-00000017. No puede vivir fuera. |
| Warm-path desde EC | 9/10 | Cliente puede identificar 5-8 contadores flat-fee EC pre-código vía Enregla network + grupo FB "Contadores Públicos Autorizados del Ecuador" (15-20K miembros). V8 §3.7 lo nombra explícitamente. |
| Savings-share viable | Sí | Ahorro cuantificable: tiempo contador (USD 30-100/mes por empresa × N) + multas SRI evitadas + horas re-digitación. Contador acepta "flat O 15% del tiempo ahorrado". |
| Cash flow inmediato | 8/10 | Ciclo 7-21 días por contador con grupo FB + YouTuber colab. Anual upfront viable. Mes 1 realista: 3-5 contadores × USD 199-499 = USD 600-2.5K MRR. |
| Ship 12 días | 70% | Scope 85h. Infra conocida (Shopify OAuth + Siigo API + Uanataca firma). Day 8 NO es día crítico (contraste vs Proposal AI). |
| Ticket / ARPU EC | USD 199-499/mes | Contador Starter USD 79 + USD 19×20 empresas = USD 459. Studio USD 149 + USD 15×30 = USD 599. Validado en V2-iter-12. |
| TAM | EC: 200-500 contadores flat-fee / LATAM: 5-8K (Tiendanube AR+MX+CO+CL) / Global: N/A. Expansión LATAM real mes 6-9. |
| Moat regulatorio | 9/10 | SRI XSD 2.32 + Uanataca firma XAdES-BES + Siigo-Contifico APIs + NAC-DGERCGC25-00000017. Conocimiento local es barrera alta. |
| Fit cliente | 7/10 | Cliente no es contador (moderate friction) pero domina stack técnico EC + Enregla knowledge. Producto más técnico que jurídico. |
| **Score V11** | **8.5** | |

**Riesgos específicos:** Siigo lanza alertas nativas en 90 días (25-35% prob), partnership Siigo no cierra en 2-3 sem (40%, plan B Alegra + CSV), Tiendanube expansión fricción 30%. Todos mitigables.

#### B.2.2 LOPDP DPOaaS pivoteado (triple-wedge: freelance → salud → financiero)

**Tesis V11-ajustada:** NO es DPOaaS V1 (USD 999-1,499 para sujetos obligados). Es SaaS puro USD 299-899/mes con abogado CAE advisor con responsabilidad compartida + seguro E&O USD 500K + pricing segmentado por ola de atacabilidad (freelance consultor → salud privado → financiero supervisado).

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | LOPDP es regulación EC. No puede vivir fuera. Expansión LATAM (Perú, Chile) como wedge global de categoría. |
| Warm-path desde EC | 7/10 | Requiere warm list 3-5 DPOs + 1 abogado CAE advisor. Factible desde Enregla + grupos LinkedIn DPO EC pero no tan denso como contadores. |
| Savings-share viable | Sí parcial | Ahorro cuantificable solo en service fast-track ("pagas USD 999 hoy O 15% del ahorro vs consultora tradicional USD 3-8K"). En SaaS recurrente no aplica (ahorro probabilístico de multa). |
| Cash flow inmediato | 6/10 | Ciclo consultor freelance 14-45d (wedge #1 rápido). Ciclo salud 2-3 meses. Financiero 4-8 meses. Primera ola viable mes 1-2. |
| Ship 12 días | 65% | Scope 90h (74h LOPDP core + 15h service booking + Stripe one-shot). Aumenta complejidad por integración abogado workflow. |
| Ticket / ARPU EC | USD 299-899/mes | Growth USD 299 (freelance) / Pro USD 599 (salud PyME) / DPOaaS USD 899 (salud medio). Validado V2-iter-11 DPO-3 path. |
| TAM | EC: 50-150 consultores freelance + 2-5K PyMEs salud/educación + 975 sujetos obligados / LATAM: 3-6x EC (triple-wedge EC+PE+CL) / Global: parcial. |
| Moat regulatorio | 10/10 | LOPDP + CAE + SPDP + salud + financiero. Conocimiento regulatorio profundo. El más alto del Tier 1. |
| Fit cliente | 6/10 | Cliente no es abogado; depende de advisor CAE con responsabilidad compartida (bloqueador humano crítico). Fit mejor que DPOaaS V1 porque cliente no "es" el DPO. |
| **Score V11** | **8.2** | |

**Riesgos específicos:** advisor CAE no firma con responsabilidad compartida (45% prob, mitigación: ofrecer partnership 20-25% revenue-share), seguro E&O USD 3-8K/año destruye margen tier entry (50% prob en primeras 10 ventas), SPDP lanza plataforma pública gratuita (40-55% prob en 2026-2028, afecta PyME tier), ciclo B2B salud/financiero 2-4 meses tardío para runway <12 sem.

#### B.2.3 Enregla Multi-Sede (cadenas 5-50 sedes EC)

**Tesis:** sistema de gestión de permisos + compliance + alertas para cadenas empresariales con 5-50 sedes físicas en EC. Cada sede tiene su propio set de permisos municipales, LUAE, sanitarios, ambientales, bomberos, SRI. Un dashboard consolidado para el gerente multi-sede + matriz sedes × permisos con vencimientos automáticos.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | Permisos municipales + LUAE + SERCOP + ARCSA + bomberos. Hiperlocal EC. |
| Warm-path desde EC | 6/10 | Cliente opera Enregla core (algunos clientes son single-entity). Warm list multi-sede más delgada: requiere outreach a cadenas farmacia, retail, F&B identificables (50-200 en EC). |
| Savings-share viable | Sí | Ahorro cuantificable: consultoras USD 90-120K/año × cadena 30 sedes + multas evitadas + tiempo secretaria. Savings-share 15-25% aplica con claridad. |
| Cash flow inmediato | 4/10 | Ciclo B2B enterprise 2-4 meses. Tipping point runway 6+ meses mínimo. Cash primeros 90 días: 1-2 clientes × USD 500-2K/mes = USD 500-4K MRR, apenas pulso. |
| Ship 12 días | 65% | Scope 85h. Enregla core existente reduce tiempo setup. Reusa schema multi-tenant + alertas + PDFs. |
| Ticket / ARPU EC | USD 500-3K/mes | Base USD 199 + USD 49/sede × 5-30 sedes = USD 444-1,669. Growth USD 499 + USD 39/sede = USD 694-1,669. Enterprise custom USD 2-5K. |
| TAM | EC: 500-1,500 cadenas 5-50 sedes / LATAM: 8-15K cadenas (farmacia/retail/F&B) / Global: cadenas medianas US/EU (TAM grande pero fricción cross-border alta). |
| Moat regulatorio | 10/10 | Permisos municipales + LUAE + ARCSA + ambientales varían por municipio. Taxonomía hiperlocal que ningún entrante global puede replicar sin 2-3 años. |
| Fit cliente | 8/10 | Cliente YA opera Enregla. Dominio 100%. UX stack identical (React + Supabase). |
| **Score V11** | **7.8** | |

**Riesgos específicos:** ciclo B2B enterprise 2-4 meses incompatible con runway corto (75% prob de tensión). Canibalización interna Enregla core (si cliente tiene versión single-entity funcionando, cómo migrar). Competencia tangencial: consultoras BPO de compliance cadenas (USD 5-10K/mes retainer).

#### B.2.4 ATS-as-a-Service / Radar SRI standalone

**Tesis:** producto para contadores que automatiza el generador de ATS (Anexo Transaccional Simplificado) mensual SRI + radar anulaciones día 7 + consulta comprobantes + cálculo retenciones. USD 19-49/mes por contador para volumen PyME.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | SRI ATS es formulario mensual EC específico. 100% local. |
| Warm-path desde EC | 7/10 | Grupos FB contadores + YouTubers + LinkedIn. Similar a Combinación D pero buyer más amplio (contadores de PyMEs no-ecommerce). |
| Savings-share viable | Parcial | Ahorro en tiempo ATS (2-4h/mes por contador × N clientes). Cuantificable pero bajo ticket. |
| Cash flow inmediato | 6/10 | Ciclo 7-21d por contador. Ticket bajo USD 19-49 requiere volumen 100-300 contadores para break-even. |
| Ship 12 días | 75% | Scope 60-75h. Parser CSV/XML + templates ATS + generator XLS/XML SRI. Sin firma XAdES-BES (solo informativo). |
| Ticket / ARPU EC | USD 19-49/mes | Contador individual USD 19 (1-10 empresas) / Pro USD 49 (11-50 empresas). Validado implícitamente V1 iter-04. |
| TAM | EC: 3-5K contadores / LATAM: N/A (ATS es exclusivo EC) / Global: N/A. |
| Moat regulatorio | 7/10 | ATS es feature estándar en Siigo/Contifico/Alegra. Moat delgado (Siigo incluye ATS en su suite). Ventana 6-12 meses antes que incumbentes prioricen mejor UX. |
| Fit cliente | 7/10 | Similar Combinación D. Cliente domina stack técnico. |
| **Score V11** | **6.9** | |

**Riesgos específicos:** Siigo-Contifico ya incluye ATS generator (80% prob). Ticket bajo USD 19-49 no permite ROI por cliente ganado. Necesita volumen 100-300 contadores para break-even, ciclo 6-9 meses con canal orgánico. **Versión standalone débil; más fuerte como módulo de Combinación D.**

#### B.2.5 Dashboard obligaciones PyME EC

**Tesis:** dashboard gratis para PyME EC single-entity que consolida obligaciones SRI + IESS + LOPDP + SPDP + ARCSA + municipal. USD 0 free-tier (lead magnet), USD 19/mes paid con alertas push WhatsApp.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | Consolidación obligaciones EC. 100% local. |
| Warm-path desde EC | 5/10 | Buyer dueño PyME es decisor pero delega a contador. Contador es "enemigo" (canibaliza su facturación). Warm-path debe ser via Cámaras Comercio o contadores-aliados. |
| Savings-share viable | No | WTP independiente bajo. Contador lo absorbe en retainer. V1 iter-09 lo mató standalone. |
| Cash flow inmediato | 3/10 | Ticket USD 19/mes × volumen 100-300 para break-even es ciclo largo. |
| Ship 12 días | 80% | Scope 70h. Calendar + reglas obligaciones + dashboard + Resend email. |
| Ticket / ARPU EC | USD 19-49/mes | Bajo por segmento PyME micro. |
| TAM | EC: 60K PyMEs pero WTP bajo por contador-intermedio / LATAM: N/A / Global: N/A. |
| Moat regulatorio | 6/10 | Reglas obligaciones EC cuantificables pero taxonomía no es moat defensible. |
| Fit cliente | 7/10 | Cliente domina stack. |
| **Score V11** | **5.8** | |

**Razones V1 iter-09 MUERTO mantienen:** contador da el servicio gratis en retainer + WTP bajo + ciclo largo por ticket bajo. **Sobrevive solo como lead magnet freemium de Combinación C (bundle Enregla Multi-Sede).**

#### B.2.6 ARCSA farmacias (nicho defendible)

**Tesis:** producto específico para cadenas farmacia + farmacias independientes EC que automatiza ARCSA permisos + LUAE + ambiental + inventario medicamentos controlados + alertas vencimientos. USD 89-249/mes por farmacia + USD 399-799/mes por cadena.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | ARCSA EC regulación específica. 100% local. |
| Warm-path desde EC | 5/10 | Canal Difare (distribuidor 40%+ farmacias EC) es el canal clave pero requiere partnership 8-14 meses para acceso. Warm path inicial débil. |
| Savings-share viable | Sí | Clausura evitada + multas + tiempo dueño. Cuantificable. |
| Cash flow inmediato | 3/10 | Ciclo farmacia individual 2-6 sem (low-touch) PERO sin canal Difare, acquisition 1-por-1 es lento. |
| Ship 12 días | 70% | Scope 80h. ARCSA rules + LUAE integration + ambiental + medicamentos controlados tracking. |
| Ticket / ARPU EC | USD 89-249/mes | Farmacia individual USD 89 / Cadena USD 249-799. Validado Iter 06 §5. |
| TAM | EC: 2,500 farmacias (5% cadenas grandes + 95% independientes) / LATAM: 80-120K / Global: N/A (ARCSA EC-only). |
| Moat regulatorio | 9/10 | ARCSA taxonomía + medicamentos controlados + inventario auditado. Nicho muy defendible. |
| Fit cliente | 6/10 | Cliente no domina ARCSA; requiere research + partnership con expert. Fit más bajo. |
| **Score V11** | **6.4** | |

**Riesgos específicos:** partnership Difare 8-14 meses es bloqueador tiempo (60% prob de no cerrar en 6 meses). Sin Difare, acquisition 1-por-1 a 2,500 farmacias con solista es 18-24 meses para 50-100 clientes. **Sobrevive solo en Escenario E (side-project con empleo paralelo) como demostró V2 iter-18.**

#### B.2.7 Third-party risk UAFE (sujetos obligados)

**Tesis:** SaaS para Oficiales de Cumplimiento de sujetos obligados UAFE (cooperativas financieras, aseguradoras, casas de cambio, inmobiliarias grandes). Consulta PEP + screening listas + debida diligencia + reportes RESU/ROS + alertas transacciones sospechosas. USD 299-999/mes.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 10/10 | UAFE regulación EC específica. 100% local. |
| Warm-path desde EC | 4/10 | Oficiales Cumplimiento son ~300 identificables EC pero rol senior cerrado. Requiere warm list de 5-10 con red cliente muy específica. Sin partnership Equifax, scraping frágil. |
| Savings-share viable | Sí | Multas UAFE evitadas + tiempo compliance officer. Cuantificable. |
| Cash flow inmediato | 2/10 | Ciclo B2B enterprise 3-8 meses (Iter 06 §6 lo mató por esto). Primeros 90d: 0-1 clientes max. |
| Ship 12 días | 40% | 5 scrapers frágiles + captchas + VPN + riesgo legal scraping (listas PEP). Scope 120h+. **Plutto (YC) ya entró LATAM.** |
| Ticket / ARPU EC | USD 299-999/mes | Alto pero competencia Plutto + enterprise sales. |
| TAM | EC: 300-500 sujetos obligados UAFE / LATAM: 3-5K / Global: Plutto ya activo. |
| Moat regulatorio | 8/10 | UAFE + listas PEP + RESU/ROS. Defendible pero Plutto ya construyó moat con funding. |
| Fit cliente | 5/10 | Cliente no conoce UAFE. Aprendizaje profundo + abogado advisor necesario. |
| **Score V11** | **5.3** | |

**Razones V1 iter-09 MUERTO se mantienen + agravantes:** Plutto (YC) con funding Series A+ entrando LATAM. Ciclo B2B enterprise 3-8 meses. Scraping frágil. Sin partnership buró crédito (Equifax EC), inviable técnicamente para solista. **MUERTO en V11. Rehabilitable solo en Escenario D/E runway largo + partnership Equifax.**

### B.3 Tier 2 — Candidatos LATAM-anchor EC-operable

#### B.3.1 Vertical AI Compliance LATAM (LOPDP triple-wedge)

**Tesis:** evolución V11 del LOPDP pivoteado con framing YC RFS 2026 "AI-Native Service Companies". Triple-wedge EC + Perú + Chile con plantillas adaptadas por jurisdicción. Cliente no "es" DPO — construye infra para conectar empresas con abogados CAE locales (EC), abogados especializados (Perú), DPOs Chile. Pricing USD 299-1,999/mes SaaS + servicios discretos USD 999-2,499 one-shot + retainer opcional.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 9/10 | EC es primary (LOPDP). Perú (Ley 29733) + Chile (Ley 19628) son LATAM-anchor con EC operable. |
| Warm-path desde EC | 7/10 | Primera ola EC consultor freelance (14-45d ciclo). Segunda ola salud EC. Tercera ola Perú/Chile via LinkedIn DPOs LATAM. |
| Savings-share viable | Sí parcial | Igual que B.2.2 (solo en services discretos). |
| Cash flow inmediato | 7/10 | Wedge #1 (freelance EC) rápido. Mes 1-2 realista: 5-8 freelance × USD 299 = USD 1.5-2.4K MRR + 1-2 services USD 999-2.4K. |
| Ship 12 días | 65% | Scope EC-core 90h + framework multi-país (adapter pattern en templates) 15-20h. Apretado. |
| Ticket / ARPU EC+LATAM | USD 299-1,999/mes | Freelance USD 299 / Pro USD 599 / DPOaaS USD 899 / Enterprise USD 1,999. Multi-país premium. |
| TAM | EC: 50-150 freelance + 2-5K PyMEs / Perú: 2x EC (30M habitantes) / Chile: 1.5x EC / LATAM total triple-wedge: 8-15x EC / Global: US SMB privacy (wedge USA futuro mes 18-24). |
| Moat regulatorio | 10/10 | Conocimiento triple jurisdicción. YC RFS 2026 fit perfecto. |
| Fit cliente | 6/10 | Mismo que B.2.2 (dependencia advisor CAE). |
| **Score V11** | **7.9** | |

**Riesgos específicos:** triple-wedge requiere 2-3 advisors (1 por país) = bloqueador humano 3x. Complejidad operativa templates multi-jurisdicción. Ciclo B2B sigue largo. **Diferencia con LOPDP EC-only:** mayor TAM + fit YC pero mayor complejidad. Recomendable solo si runway 24+ semanas o si cliente tiene contactos legales en Perú/Chile.

#### B.3.2 Privacy-Ops regional (6 jurisdicciones hispanas)

**Tesis:** versión expandida de Vertical AI Compliance LATAM pero con 6 países (EC + Perú + Chile + Colombia + México + Argentina) desde día 1. V2-iter-19 lo mató por complejidad.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 5/10 | EC es uno de 6, no primary. Anchor EC debilitado. |
| Warm-path desde EC | 3/10 | Requiere network 6 países. Solo cliente no tiene. |
| Savings-share | Sí parcial | Igual que LOPDP. |
| Cash flow | 2/10 | Escala requiere 12-24 meses. Primeros 90d: 1-3 clientes, USD 300-900 MRR. |
| Ship 12 días | 20% | Scope 200h+ solo para multi-país framework. 6 adapters templates + 6 ajustes regulatorios. Inviable. |
| Ticket | USD 299-1,999/mes | Igual que B.3.1. |
| TAM | 6x LATAM = 30-50x EC / Global: N/A. |
| Moat regulatorio | 10/10 | Si funcionara, muy alto. |
| Fit cliente | 4/10 | Complejidad 6x cliente solista. |
| **Score V11** | **4.3** | |

**Veredicto V11: MUERTO por feasibility 12d.** Confirmado V2 iter-19. Solo viable con equipo 5-10 personas + USD 50-100K capital.

#### B.3.3 Tiendanube multi-país sync (AR + MX + CO + EC)

**Tesis:** Combinación D extendida a Tiendanube (180K marcas LATAM) en lugar de Shopify. Sync Tiendanube → software contable local (Argentina: Tango + AFIP; México: CONTPAQi + SAT; Colombia: Siigo + DIAN; Ecuador: Siigo + SRI). USD 99-299/mes por tienda + workspace contador.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 6/10 | EC es uno de 4 países. Anchor moderado. |
| Warm-path desde EC | 5/10 | Tiendanube AR es el mercado principal (home), no EC. Cliente tiene menos warm-path AR/MX/CO. |
| Savings-share | Sí | Igual que Combinación D. |
| Cash flow | 4/10 | Ciclo 7-21d por tienda pero TAM EC Tiendanube solo 500-1K marcas (pequeño). Depende de penetración AR primero. |
| Ship 12 días | 35% | Scope 120h+ (Tiendanube OAuth + 4 APIs fiscales locales + firma digital por país). Inviable en 12d. |
| Ticket / ARPU | USD 99-299/mes | Promedio por tienda. |
| TAM | EC: 500-1K / LATAM: 180K marcas Tiendanube. Expansión global: N/A. |
| Moat regulatorio | 7/10 | 4 jurisdicciones fiscales = conocimiento medio defendible. |
| Fit cliente | 6/10 | Cliente no conoce CONTPAQi + Tango. Aprendizaje profundo. |
| **Score V11** | **5.4** | |

**Veredicto V11:** MARGINAL. Si cliente priorizara LATAM expansion desde día 1, Combinación D con Tiendanube EC como módulo (no global) es ruta más factible.

### B.4 Tier 3 — Candidatos globales operable desde EC (hedge)

#### B.4.1 Proposal AI para design/dev agencies USA/EU

**Tesis V2 #1:** flat workspace USD 99/mes para agencies boutique 2-20 personas. AI draft + scope creep detection Slack/Gmail.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 3/10 | Producto 100% global USA/EU. Razón social EC operable pero buyer no. |
| Warm-path desde EC | 2/10 | V3: warm-path EC→USA/EU NO EXISTE natural. Cliente tiene 680 Twitter followers. |
| Savings-share | Sí | Scope creep recovered. |
| Cash flow | 3/10 | Ciclo 2-8 sem agency. Sin audience, CAC USD 180. |
| Ship 12 días | 55% | Day 8 Slack crítico. |
| Ticket / ARPU | USD 39-499/mes | Flat workspace. |
| TAM | EC: ~30 agencies con ticket USD 99+ / LATAM: 5K / Global: 450-800K agencies USA/EU/AU. |
| Moat regulatorio | 0/10 | N/A. Moat es flat pricing que PandaDoc/Qwilr no pueden copiar sin canibalizar. |
| Fit cliente | 5/10 | Cliente es UX designer pero no tiene experiencia agencies. |
| **Score V11** | **3.8** | |

**Veredicto V11:** DESCARTADO como Top 3. Solo viable si cliente confirma 1,500+ followers engaged USA/EU (no es el caso). Anchor EC contradice upside USA/EU. **Queda fuera del Top 3 V11.**

#### B.4.2 UX critique agent on PR preview deploys

**Tesis V2 #3:** Claude Vision analiza screenshots de PR previews y posta design feedback en PR comments.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 2/10 | 100% global dev. |
| Warm-path desde EC | 3/10 | Marketplaces Vercel/GitHub + design Twitter sin audience. |
| Savings-share | Parcial | "Ahorra 10h/sem designer senior." |
| Cash flow | 2/10 | Vercel Agent lanzó oct 2025 + false positives matan retention. |
| Ship 12 días | 65% | Day 4 prompt engineering crítico. |
| Ticket / ARPU | USD 29-249/seat/mes | Per seat. |
| TAM | 2-6K teams post-Vercel (hirió 40-60%). Global. |
| Moat regulatorio | 0/10 | N/A. Moat temporal 6-12 meses. |
| Fit cliente | 10/10 | Cliente ES arquetípico. |
| **Score V11** | **4.0** | |

**Veredicto V11:** DESCARTADO como Top 3. Vercel Agent + Claude vision cost + fragilidad false positives. Anchor EC no aplica. **Fuera del Top 3 V11.**

#### B.4.3 Designer Pack MCP (marketplace oficial Anthropic)

**Tesis V2 #4 + V4 Oport Q:** pack gratuito Claude Code para designers distribuido en marketplace Anthropic (662K installs del top plugin como proof) + paid expansion USD 29-49/mo sitio propio.

**Evaluación V11:**

| Dimensión | Valor | Razón |
|---|:-:|---|
| EC-anchor fit | 7/10 | Distribución marketplace Anthropic es global pero operable 100% desde EC (submission form público, auto-update, sin deal ventas). Razón social EC válida. |
| Warm-path desde EC | 6/10 | Distribución gratis no requiere warm path. Monetización paralela (course + consulting) sí. |
| Savings-share | No | Infra dev tooling. |
| Cash flow | 5/10 | Free plugin gana installs rápido. Monetización paid tier USD 29-49 y course USD 197-397 llegan mes 2-3. |
| Ship 12 días | 90% | Scope 30-40h. No 12 días completos. |
| Ticket / ARPU | USD 29-149/mes (Pro/Team) | Flat. |
| TAM | 10M+ Claude Code users. Designer-adjacent 330-530K. Global desde EC. |
| Moat regulatorio | 2/10 | N/A. Moat es brand designer + taste. |
| Fit cliente | 10/10 | Cliente ES arquetípico. |
| **Score V11** | **6.9** | |

**Veredicto V11:** SOBREVIVE como hedge. Único candidato global con EC-anchor fit 7/10 porque la distribución es marketplace (no requiere red USA/EU). Downside cero + upside asimétrico si Anthropic activa paid plugins. **Candidato #3 V11 como hedge paralelo.**

### B.5 Tabla consolidada V11

| Rank | Candidato | Tier | EC-anchor | Warm-path | Cash 90d | Ship 12d | ARPU | Moat | **Score V11** |
|:-:|---|:-:|:-:|:-:|:-:|:-:|---|:-:|:-:|
| #1 | Combinación D (Shopify+Radar contador EC) | T1 | 10 | 9 | 8 | 70% | USD 199-499 | 9 | **8.5** |
| #2 | LOPDP DPOaaS triple-wedge pivoteado | T1 | 10 | 7 | 6 | 65% | USD 299-899 | 10 | **8.2** |
| #3 | Vertical AI Compliance LATAM (LOPDP EC+PE+CL) | T2 | 9 | 7 | 7 | 65% | USD 299-1,999 | 10 | **7.9** |
| #4 | Enregla Multi-Sede (cadenas EC) | T1 | 10 | 6 | 4 | 65% | USD 500-3K | 10 | **7.8** |
| #5 | Designer Pack MCP (marketplace Anthropic) | T3 | 7 | 6 | 5 | 90% | USD 29-149 | 2 | **6.9** |
| #6 | ATS-as-a-Service standalone | T1 | 10 | 7 | 6 | 75% | USD 19-49 | 7 | **6.9** |
| #7 | ARCSA farmacias | T1 | 10 | 5 | 3 | 70% | USD 89-249 | 9 | **6.4** |
| #8 | Dashboard obligaciones PyME EC | T1 | 10 | 5 | 3 | 80% | USD 19 | 6 | **5.8** |
| #9 | Tiendanube multi-país | T2 | 6 | 5 | 4 | 35% | USD 99-299 | 7 | **5.4** |
| #10 | Third-party risk UAFE | T1 | 10 | 4 | 2 | 40% | USD 299-999 | 8 | **5.3** |
| #11 | Privacy-Ops 6-país | T2 | 5 | 3 | 2 | 20% | USD 299-1,999 | 10 | **4.3** |
| #12 | UX Critique Agent | T3 | 2 | 3 | 2 | 65% | USD 29-249 | 0 | **4.0** |
| #13 | Proposal AI agencies USA/EU | T3 | 3 | 2 | 3 | 55% | USD 39-499 | 0 | **3.8** |

**Observaciones clave:**

1. **Los 4 primeros son EC-puros o LATAM-anchor EC-operable.** El anchor EC-first domina el ranking.
2. **Designer Pack MCP es el único global top-5.** Por su distribución marketplace (no requiere network USA/EU).
3. **Los 3 globales puros (Proposal AI, UX Critique) caen bajo 4.0.** Sin anchor EC, pierden 50-60% de score.
4. **PDF API ni siquiera entró** (ya declarado MUERTO).
5. **Top 3 V11 tentativo:** #1 Combinación D + #2 LOPDP triple-wedge + #3 Designer Pack MCP (hedge). Diversificación: 1 EC-puro cash flow + 1 EC-puro moat regulatorio + 1 global EC-operable hedge.

---

## PARTE C — Top 3 final V11 con justificación

### C.1 Top #1 V11 — Combinación D (Shopify + Radar SRI al contador flat-fee EC)

**One-liner:** workspace para contadores flat-fee de e-commerce EC/LATAM. Sincroniza Shopify→Siigo automático + radar anulaciones día 7 + dashboard consolidado 20-50 tiendas. USD 79-149/mes workspace + USD 19 por tienda. Expansión LATAM (Tiendanube AR/MX/CO) mes 6-9.

**Por qué #1 V11:**

1. **EC-anchor fit 10/10** — Producto 100% EC por regulación SRI + NAC-DGERCGC25-00000017 + Siigo-Contifico APIs. Imposible copiar sin vivir en EC.
2. **Warm-path 9/10 (el más alto del Top 3)** — Cliente identifica 5-8 contadores flat-fee EC pre-código vía Enregla + grupo FB "Contadores Públicos Autorizados del Ecuador" (15-20K miembros) + 3 YouTubers contabilidad EC. V8 §3.7 lo valida como pivote ganador.
3. **Score V2 adversarial 8.8** (el más alto del ejercicio completo, superior a V2 #1 Proposal AI 8.15).
4. **Resuelve problemas letales** — Shopify V1 HERIDO (buyer equivocado merchant) + Radar V1 MUERTO standalone (contador por hora no paga). Juntos al contador flat-fee, ambos se resuelven.
5. **Cash flow inmediato viable** — Ciclo 7-21d, anual upfront push, mes 1 realista USD 600-2.5K MRR con 3-5 contadores.
6. **Moat regulatorio 9/10** — SRI + Uanataca + Siigo APIs + NAC-DGERCGC25-00000017 = conocimiento local profundo.
7. **Savings-share aplicable fuerte** — Tiempo contador + multas SRI + horas re-digitación. Opción "flat USD 19 O 15% del ahorro verificable" es pitcheable.
8. **Ship 12 días factible 70%** — Scope 85h, Day 8 NO crítico, infra conocida.

**Pricing V11:**

| Tier | Workspace | Per-empresa | Inclusión | ARPU contador típico (25 empresas) |
|---|---|---|---|---|
| Solo | USD 79/mes | USD 19 | Shopify→Siigo sync + Radar SRI básico | USD 79 + USD 19×25 = **USD 554** |
| Studio | USD 149/mes | USD 15 | +Tiendanube + Alegra + 3 contadores team | USD 149 + USD 15×25 = **USD 524** |
| Enterprise | USD 299+/mes | USD 12 | +API + SSO + soporte prioritario | custom |

**Anual 20% off.** Target 30% penetración anual upfront.

**GTM V11:**

1. **Warm outreach a 5-8 contadores flat-fee EC** identificados pre-código vía Enregla + LinkedIn. Email/WhatsApp directo con video Loom 3-5min en español.
2. **Grupo FB "Contadores Públicos Autorizados del Ecuador"** post útil "después de NAC-DGERCGC25-00000017 armé workspace para 35 empresas Shopify en un dashboard".
3. **YouTubers contabilidad EC**: El Contador Tributario (30K+ subs) + Contabilidad al Día Ecuador + Tu Asesor Tributario. Affiliate 20-30% o USD 200-500/video.
4. **Partnership Siigo-Contifico** marketplace listing.
5. **Partnership 3-5 agencies Shopify EC** (Pardux, Kimerikal, Bamboo Digital).
6. **Newsletter co-marketing** (BP-One, TribuExcel, Derecho Ecuador).
7. **Expansión LATAM mes 6-9**: Tiendanube AR primero (home Tiendanube + mayor market).

**Upside 24m:**
- Base: USD 24-28K MRR / USD 290-336K ARR.
- Upside: USD 65-80K MRR / USD 780K-1M ARR (con expansión LATAM).
- Downside: USD 5-7K MRR / USD 60-85K ARR (lifestyle viable).

**Runway fit:** Escenario B (6-12 sem) optimal. Escenario C (12-24 sem) excellent. Escenario D (24+ sem) excellent con expansión LATAM.

### C.2 Top #2 V11 — LOPDP DPOaaS triple-wedge pivoteado

**One-liner:** SaaS + services LOPDP EC pivoteado desde V1/V2. SaaS puro USD 299-899/mes con abogado CAE advisor + seguro E&O + triple-wedge consultor freelance → salud PyME → financiero supervisado. Expansión Perú (Ley 29733) + Chile (Ley 19628) como wedge LATAM mes 6-9.

**Por qué #2 V11:**

1. **EC-anchor fit 10/10** — LOPDP regulación EC 100% local. No puede vivir fuera. Expansión LATAM es wedge de categoría, no pivote geográfico.
2. **Moat regulatorio 10/10 (el más alto del Top 3)** — LOPDP + CAE + SPDP + salud + financiero. Conocimiento profundo que ningún entrante global puede replicar.
3. **Pricing corregido V2 iter-11** — USD 299-899 (no USD 1,499 de V1 que no se validó). DPOnet Brasil benchmark USD 900/mes con 40+ clientes reportados.
4. **Triple-wedge resuelve segmentación** — Freelance (14-45d ciclo rápido) → salud (2-3 meses) → financiero (4-8 meses). Primera ola cash flow.
5. **Savings-share aplicable en services discretos** — USD 999-2,499 one-shot "fast-track review" con alternativa "15% del ahorro vs consultora tradicional USD 3-8K". Flat fee gana 90% pero savings-share copy vende.
6. **YC RFS 2026 fit** — "AI-Native Service Companies" categoría explícita. Fundabilidad futura con tracción.
7. **Warm-path desde Enregla + LinkedIn DPO EC** — 3-5 DPOs identificables pre-código vía red cliente + grupo LinkedIn "Protección de Datos Personales Ecuador" (~1.5K miembros) + grupo WhatsApp DPOs EC (80-150 personas, referencial).

**Pricing V11:**

| Tier | Precio | Inclusión | Target |
|---|---|---|---|
| Growth | USD 299/mes | SaaS puro, 1 entidad, templates pre-cargados | Consultor freelance + PyME single-entity |
| Pro | USD 599/mes | +chat con abogado CAE + priority review + 3 entidades | PyME salud / educación |
| DPOaaS | USD 899/mes | +DPO humano contractor ligero + seguro E&O + 5 entidades | Salud privado / cooperativas pequeñas |
| Enterprise | Custom USD 1,500-2,500/mes | +SSO + dedicated DPO + SOC2 | Financiero supervisado |

**Services one-shot (add-ons):**
- Quick Review USD 999 (auditoría Registro + ajustes 5 días).
- Fast-Track Implementation USD 2,499 (implementación acompañada 60d).
- DPO Ligero Retainer USD 499/mes (2h consulta + priority).

**Anual 20% off** — en Growth/Pro es mecanismo clave (3 clientes Pro anuales = USD 17K cash = 4-7 meses runway extra).

**GTM V11:**

1. **Ola #1 (mes 1-3) — Consultor freelance EC** — 5-10 clientes vía LinkedIn DPO EC + grupo WhatsApp DPOs + referencias.
2. **Ola #2 (mes 4-6) — Salud privado EC** — 2-5 clientes vía Cámara Clínicas + aseguradoras (Seguros Sura, Bupa, MetLife) que requieren LOPDP contractualmente.
3. **Ola #3 (mes 7-12) — Financiero supervisado EC** — 1-3 clientes con track record 12+ clientes previo + partnership 1-2 estudios jurídicos (Orizontel, In-Iure).
4. **Ola #4 (mes 13-18) — Perú + Chile** — Triple-wedge expansion con templates adaptadas + 1 advisor legal por país.
5. **Partnerships** — Orizontel, In-Iure (content providers), 3-5 estudios jurídicos revenue-share 20-30%, Cámaras Comercio Quito/Guayaquil, AmCham Ecuador.
6. **Content SEO** — 20 artículos long-form "registro actividades tratamiento ecuador", "multa LOPDP LIGAPRO", "DPO obligatorio ecuador".

**Upside 24m:**
- Base: USD 15-25K MRR SaaS + USD 5-10K services = USD 240-420K ARR.
- Upside: USD 40-60K MRR + triple-wedge LATAM = USD 500K-720K ARR.
- Downside: USD 3-5K MRR = USD 36-60K ARR (lifestyle en EC ajustado).

**Runway fit:** Escenario B (6-12 sem) con wedge #1 freelance como anchor. Escenario C (12-24 sem) excellent. Escenario D (24+ sem) con triple-wedge LATAM + YC application.

**Bloqueadores críticos que DEBE resolver pre-launch:**
- Abogado CAE advisor firmado (45% prob fricción, mitigación: revenue-share 20-25% + partnership formal).
- Seguro E&O USD 500K contratado mes 3 (USD 3-8K/año prima).
- Red warm 3-5 DPOs pre-código validable (pregunta #1 al cliente V11 §E).

### C.3 Top #3 V11 — Designer Pack MCP (hedge global EC-operable)

**One-liner:** pack gratuito 15 skills + 8 MCP servers Claude Code para UX/UI designers distribuido en marketplace oficial Anthropic (10M+ users). Auto-update ON. Paid expansion USD 29-49/mes en sitio propio + course "Designing with Claude Code" USD 197-397 + consulting inbound.

**Por qué #3 V11:**

1. **Fit cliente 10/10** — Cliente ES el arquetipo. Designer-native tools hechas por designer con taste.
2. **Scope 30-40h** (no 12 días completos) — Hedge paralelo compatible con #1 o #2 sin conflicto de tiempo.
3. **Downside cero** — Si no monetiza: credibility asset + lead gen consulting (USD 8-15K/mo) + course launch (USD 30-80K one-shot).
4. **Upside asimétrico** — Si Anthropic activa paid plugins (30-50% prob en 6-12 meses): 500-3K users pagantes × USD 39 = USD 20-120K MRR.
5. **EC-anchor fit 7/10 (único global top-5)** — Distribución marketplace Anthropic es operable 100% desde EC (submission form público, auto-update, sin ventas enterprise). Razón social EC + Stripe Atlas / Paddle MoR.
6. **Cash flow asimétrico** — Free plugin gana installs semana 1. Paid tier + course + consulting llegan mes 2-3.
7. **Diversificación de canal del Top 3** — Top 3 V11 tiene 2 EC-puros (mismo canal LATAM) + 1 global (canal marketplace/dev Twitter). Reduce riesgo portfolio.

**Pricing V11:**

| Tier | Precio | Distribución | Inclusión |
|---|---|---|---|
| Free | USD 0 | Marketplace Anthropic | 15 skills + 8 MCP servers, auto-update |
| Pro | USD 29-49/mes | Sitio propio | MCP servers privados (Figma Enterprise connector, WCAG fine-tuned, style guide custom) + Slack Connect |
| Team | USD 99/mes | Sitio propio | Todo Pro + 5 seats + shared config |

**Monetización paralela:**
- Course USD 197-397 one-shot mes 2-3. Target 80-200 ventas = USD 16-80K.
- Consulting referrals USD 8-15K/mo mes 4-6 (2-3 gigs via pack top-1 discovery).

**GTM V11:**

1. **Submission marketplace Anthropic día 1** (review 1-2 sem).
2. **Twitter thread build-in-public** "I built a designer-first Claude Code pack in a weekend".
3. **Reddit r/ClaudeAI + r/UXDesign + HN Show**.
4. **DMs design Twitter** (Tobias van Schneider, Steve Schoger, Meng To).
5. **Cross-promo Claude Code top plugins** partnership silent.
6. **Launch Teachable/Maven course** mes 2-3.
7. **Consulting landing page** discreto mes 3-4 para capturar leads inbound.

**Upside 12-24m:**

| Revenue stream | Mes 12 base | Mes 12 upside | Mes 24 |
|---|---|---|---|
| Free installs | 15K | 50K | 100K+ |
| Pro paid | USD 2K MRR | USD 10K MRR | USD 25K MRR |
| Course | USD 25K total | USD 80K | USD 150K |
| Consulting | USD 40K/año | USD 120K/año | USD 250K/año |
| **Total 12m** | **USD 90K** | **USD 310K** | **USD 600K+** |

**Runway fit:** todos los escenarios. Compatible paralelo con #1 o #2.

### C.4 Principios de diversificación del Top 3 V11

1. **2 de 3 son EC-puros** (Combinación D + LOPDP triple-wedge). Cumple anchor EC-first.
2. **1 es global EC-operable como hedge** (Designer Pack MCP). Diversifica canal.
3. **3 clusters regulatorios distintos:**
   - Combinación D = regulación SRI (fiscal).
   - LOPDP = regulación SPDP (privacy).
   - Designer Pack MCP = N/A (dev tooling).
4. **1 de 3 es viable part-time** (Designer Pack MCP, 10-15h/sem). Runway insurance.
5. **Todos razón social EC operable** — Combinación D y LOPDP vive en EC nativamente; Designer Pack MCP vía SAS EC + Stripe Atlas / Paddle MoR.
6. **Time-to-first-revenue escalonado:** Designer Pack MCP semana 1-2 (installs) + Combinación D semana 3-4 (warm outreach) + LOPDP semana 4-6 (freelance wedge).

### C.5 El #1 con mayor claridad de ejecución — Combinación D

**Combinación D es el winner V11.** Razones:

- Score compuesto 8.5 (el más alto).
- Warm-path real pre-código (5-8 contadores identificables hoy).
- Ship 12 días 70% con Day 8 no crítico.
- Cash flow primeros 90 días viable (USD 600-2.5K MRR).
- Moat regulatorio EC 9/10.
- Savings-share aplicable fuerte.
- Resuelve problemas letales de 2 productos V1 heridos (Shopify + Radar).
- Expansión LATAM Tiendanube realista mes 6-9 sin rewrite.
- Runway fit excelente en escenarios B-C (los más probables).

**LOPDP es strong #2 pero con bloqueadores humanos** (advisor CAE, seguro E&O, ciclo B2B más largo). Si se resuelven pre-launch, podría intercambiar posiciones con Combinación D. Si no se resuelven, Combinación D es claro #1.

**Designer Pack MCP es hedge paralelo sin conflicto**, no competencia por #1.

---

## PARTE D — Árbol de decisión 3×3 V11 (EC-first)

### D.1 Matriz principal: Audience global × Runway

El eje X (audience) pierde peso vs V10 porque anchor EC reduce dependencia del canal global. El eje Y (runway) mantiene peso porque define ciclo de venta viable.

|  | **Audience global Sí (1,500+ engaged)** | **Audience global Algo (500-1,500)** | **Audience global No (<500)** |
|---|---|---|---|
| **Runway <6 sem (crisis)** | Consultoría productizada EC (compliance audit USD 1.5-2.5K × 2-3/mes) + Designer Pack MCP hedge paralelo 10-15h/sem. NO SaaS puro. | Consultoría productizada EC + Designer Pack MCP hedge. Misma recomendación. | Consultoría productizada EC + empleo UX remoto backup. Aceptar runway corto = no founder puro. |
| **Runway 6-24 sem (medio)** | **Combinación D** #1 + **LOPDP triple-wedge wedge #1 freelance** #2 + Designer Pack MCP #3 hedge. Audience global es bonus amplificador de Designer Pack MCP pero no cambia #1. | **Combinación D** #1 + **LOPDP wedge #1 freelance** #2 + Designer Pack MCP #3 hedge. Recomendación default V11 (escenario más probable). | **Combinación D** #1 + **LOPDP wedge #1 freelance** #2 + Designer Pack MCP #3 hedge. Idéntica recomendación porque anchor EC no depende de audience. |
| **Runway 24+ sem (largo)** | **LOPDP triple-wedge LATAM (EC+PE+CL)** #1 + **Combinación D con expansión Tiendanube** #2 + Designer Pack MCP #3 paid expansion + course. Apply YC RFS 2026 "AI-Native Service Companies". | **LOPDP triple-wedge** #1 + **Combinación D expansión LATAM** #2 + Enregla Multi-Sede #3 (Compliance 360 bundle). | **Combinación D con expansión LATAM** #1 + **LOPDP triple-wedge** #2 + **Enregla Multi-Sede (Compliance 360)** #3. Escenario más balanceado EC-first. |

### D.2 Lectura práctica por celda

**Celda más probable (estimada 30-40% del perfil cliente):** Audience No + Runway medio → Top 3 V11 default (Combinación D + LOPDP wedge freelance + Designer Pack MCP). Esta es la recomendación principal.

**Celda secundaria (20-25%):** Audience No + Runway largo → LATAM-anchor doble (Combinación D + LOPDP) con Multi-Sede Compliance 360 como tercer producto. Ticket más alto, upside mayor.

**Celda mínimo-común (15-20%):** Audience No + Runway <6 sem → consultoría productizada EC + Designer Pack MCP hedge. Aceptar escenario de crisis. El SaaS puro no funciona.

**Celda hedge audience bonus (10-15%):** Audience Algo o Sí + Runway medio → Top 3 default mismo, pero Designer Pack MCP se amplifica con audience (mejor lanzamiento HN Show + design Twitter).

### D.3 Reglas de rotación

**Regla 1 — Audience NO rota #1 ni #2 V11.** Porque los dos primeros son EC-anchor. El anchor es independiente de audience global. Solo rota #3 (Designer Pack MCP gana upside con audience, pierde sin).

**Regla 2 — Runway <6 sem SÍ rota el #1.** Consultoría productizada EC reemplaza SaaS puro. El cliente acepta que sin runway, no es founder puro sino consultor estratégico.

**Regla 3 — Runway 24+ sem permite triple-wedge LATAM** (expansión Perú + Chile LOPDP + Tiendanube). Upside 2-3x pero complejidad proporcional.

**Regla 4 — Temperamento del cliente:**
- Disciplinado (ejecuta playbooks) → Combinación D #1 (playbook warm outreach denso en V7).
- Explorativo (iterativo) → Designer Pack MCP upside (iteración marketplace + course + paid expansion).
- Cauto (evita riesgo) → Combinación D #1 (TAM LATAM predecible + downside floor USD 60-85K ARR aceptable).

---

## PARTE E — Pregunta final al cliente (antes de V12)

V12 (síntesis final reemplazando V10) requiere información adicional del cliente para cerrar ranking con máxima confianza. Tres preguntas de alta prioridad:

### E.1 Pregunta #1 — Warm network LOPDP y Combinación D

**Contenido específico:**

> "Danilo, para elegir entre #1 Combinación D y #2 LOPDP triple-wedge, necesito saber honestamente:
>
> (a) ¿Tienes acceso en este momento a 3-5 contadores flat-fee EC que atienden e-commerce (Shopify o Tiendanube)? Identificables por nombre y WhatsApp/email. NO 'puedo conseguirlos' — 'ya los tengo' o 'están a 1 grado en Enregla network'.
>
> (b) ¿Tienes acceso a 3 DPOs ecuatorianos warm (amigos abogados, contactos Enregla, grupo WhatsApp DPOs EC)?
>
> (c) ¿Tienes acceso a 1 abogado CAE con experiencia LOPDP dispuesto a advisor con responsabilidad compartida + revenue-share 20-25%?"

**Por qué es crítica:** Combinación D funciona con warm list contadores solamente. LOPDP funciona solo si tienes DPOs + abogado CAE. Si cliente dice "contadores sí, DPOs/abogado no" → Combinación D firme #1 y LOPDP cae a #3. Si dice "ambos" → Combinación D #1 con LOPDP wedge #1 freelance como #2 validado. Si dice "ninguno" → rotar #1 a Designer Pack MCP (hedge only, no SaaS EC).

### E.2 Pregunta #2 — Runway real y preferencia de cash vs upside

**Contenido específico:**

> "Hacé el cálculo honesto: (ahorros líquidos - 1 mes contingencia) / costo mensual real de vida = semanas de runway. Respondé con el número real, no aspiracional.
>
> Y después: ¿preferís (a) cash flow rápido con upside modesto (USD 290-780K ARR 24m) y menor riesgo, o (b) cash lento con upside mayor (USD 500K-2M ARR 24m) y mayor riesgo?
>
> Opción (a) = Combinación D puro con expansión LATAM mes 6-9.
> Opción (b) = LOPDP triple-wedge LATAM + YC application mes 6.
>
> Si runway <6 sem → opción (a) obligatoria + consultoría híbrida.
> Si runway 6-24 sem → preferencia cliente decide.
> Si runway 24+ sem → opción (b) es óptima si tenés DPOs + abogado CAE warm."

**Por qué es crítica:** rota matriz §D.1 completamente. Sin este dato, V12 no puede confirmar orden Top 3.

### E.3 Pregunta #3 — Razón social EC operacional y setup legal

**Contenido específico:**

> "Sobre el anchor EC: ¿ya tenés razón social (SAS EC, RUC, cuenta bancaria EC) o estás en modo 'voy a crearla en los próximos 15 días'?
>
> Y para cobros USD globales (Designer Pack MCP, expansión LATAM mes 6-9): ¿estás ok con (a) SAS EC + Stripe Atlas USA LLC paralelo (USD 500 setup Firstbase + 5-10d review), (b) SAS EC + Paddle MoR (5% + USD 0.50/transacción, sin LLC USA), o (c) SAS EC + Lemon Squeezy (similar Paddle)?
>
> Sin SAS EC operativa en semana 1 del build, ni Combinación D ni LOPDP pueden cobrar a clientes EC (facturación electrónica obligatoria SRI). Es pre-requisito no decisión de Day 5."

**Por qué es crítica:** determina setup operativo Day 0. Si SAS EC no existe, cliente debe iniciarla HOY (trámite SUPERCIAS 3-7 días hábiles con abogado + aporte USD 800 capital mínimo). Sin SAS EC, Combinación D y LOPDP no pueden facturar electrónica SRI a sus clientes. Es bloqueador no-técnico más crítico.

### E.4 Otras preguntas secundarias (si hay tiempo)

- ¿Tenés experiencia previa con Shopify API o solo Enregla-stack Supabase? (determina Day 2-3 riesgo técnico).
- ¿Tenés 2-3 YouTubers contabilidad EC en tu radar (ya seguís alguno o tenés contacto)? (determina GTM Combinación D semana 2-3).
- ¿Estás dispuesto a hacer 30-40h/semana sobre 12 días + 6 meses adicionales, o preferís part-time con Designer Pack MCP como principal + empleo paralelo? (determina escenario).

---

## PARTE F — Reconciliación con V10 y lecciones meta V11

### F.1 Qué cambió del Top 3 V10 al Top 3 V11

| Rank | V10 Top 3 | V11 Top 3 | Cambio |
|---|---|---|---|
| #1 | Paperplane (PDF API) | Combinación D (Shopify+Radar contador EC) | MUERTO → emerge (score V2 8.8 validado bajo anchor EC) |
| #2 | Combinación D | LOPDP triple-wedge pivoteado | Sube de #2 a #1 + nuevo #2 emerge (pivot de LOPDP V2-iter-11 con triple-wedge V4) |
| #3 | Designer Pack MCP | Designer Pack MCP | MISMO — único sobreviviente directo de V10 a V11 |

**Observación:** PDF API que era #1 V10 es MUERTO V11. Designer Pack MCP es el único candidato que sobrevive intacto de V10 a V11 (rol hedge). Combinación D sube. LOPDP triple-wedge entra nuevo.

### F.2 Las 2 insights nuevas que emergieron al cambiar el lente EC-first

**Insight nuevo #1 — El anchor EC multiplica el valor del moat regulatorio desde peso 5% a peso 20%.** Esto invierte el ranking automáticamente. Candidatos V10 (global dev-first) pierden 40-60% del score. Candidatos EC-puros (V1 originales + V2 pivotes) recuperan protagonismo. La Combinación D tenía score V2 8.8 ya en iter-17 pero V10 la puso en #2 por priorizar upside global (PDF API). V11 la pone en #1 por anchor EC.

**Insight nuevo #2 — El setup legal EC es pre-requisito crítico subestimado por V1-V10.** Ningún documento de V1-V10 preguntó explícitamente por razón social EC operativa. Todos asumieron "se resuelve en Day 0 junto con dominio". V11 identifica que SAS EC + RUC + cuenta bancaria + facturación electrónica SRI + Stripe Atlas paralelo es un setup de 7-21 días hábiles con bloqueadores humanos (abogado + banco + SRI RUC) que debe iniciar HOY, no Day 0. Sin esto, Combinación D y LOPDP no pueden cobrar a sus primeros 5 clientes EC por incapacidad de emitir facturas. Esta es la lección operativa más dura de V11.

### F.3 2 candidatos del Tier 1 que quedaron cerca pero no entraron al Top 3

**Casi-entrante #1: Enregla Multi-Sede (cadenas 5-50 sedes EC).**
- Score V11: 7.8 (4to lugar).
- EC-anchor fit 10/10, moat regulatorio 10/10, fit cliente 8/10.
- Perdió vs LOPDP triple-wedge (score 8.2) por cash flow inmediato 4/10 (ciclo B2B enterprise 2-4 meses incompatible con runway <12 sem).
- Sobrevive como **Compliance 360 bundle con LOPDP en escenario Runway largo** (matriz §D.1 celda Audience No + Runway 24+ sem #3).
- Recomendado como candidato #3 si runway cliente confirmado >24 semanas.

**Casi-entrante #2: Vertical AI Compliance LATAM (triple-wedge EC+PE+CL desde día 1).**
- Score V11: 7.9 (3er lugar tentativo antes de Designer Pack MCP).
- EC-anchor fit 9/10 (EC primary + Perú/Chile wedge).
- Perdió vs Designer Pack MCP como #3 porque: (a) hedge paralelo cero-downside es más valioso en escenario Runway corto-medio, (b) tres advisors legales (1 por país) es bloqueador humano 3x, (c) triple-wedge multi-país es básicamente el LOPDP #2 V11 con expansión LATAM, sumarlo como #3 separado es duplicación.
- Sobrevive como **evolución natural de LOPDP #2 V11 en mes 12-18** (expansión Perú+Chile cuando EC alcanza USD 30-40K MRR base).
- Recomendado como **roadmap mes 12-18 de LOPDP triple-wedge** (no como producto separado día 1).

### F.4 3 lecciones meta-análisis V11

**Lección meta #1 — El anchor operativo (razón social) define el producto, no preferencia geográfica.** V1-V5 oscilaron entre "LATAM-anchor" y "global USD". V11 cristaliza que el anchor ES la razón social operativa, no el mercado buyer. Con SAS EC como entity principal, buyers globales pueden ser clientes (Designer Pack MCP sirve a 10M Claude Code users globales) pero el setup operativo, tax compliance, cuentas bancarias, firma electrónica, y vida diaria del founder son EC. Esto es realidad, no limitación.

**Lección meta #2 — PDF API es el caso más claro de "mercado saturado con gap perceptivo, no económico".** V4 debió marcarlo rojo, V10 blanqueó la realidad con optimismo por template gallery + React components. La lección para futuros análisis: cuando hay 6+ incumbentes con pricing floor bajo, OSS maduro cubriendo 70%, y founder sin audience, el "gap perceptivo" no vence a pricing + OSS. El patrón Resend requiere factores específicos que hay que chequear honestamente antes de decidir.

**Lección meta #3 — Los mejores productos EC-anchor son combinaciones que desfragmentan al buyer, no features juntadas.** Combinación D ganó V11 porque re-identificó al contador flat-fee como buyer unificado de dos productos V1 separados (Shopify merchant y Radar contador individual). Ningún otro candidato Tier 1 tiene esta cualidad de "desfragmentación de persona". Es el patrón arquitectural más defendible en mercados LATAM hiperverticales.

---

## PARTE G — Confirmación explícita de que PDF API está muerto

**CONFIRMACIÓN EXPLÍCITA:** PDF API / Paperplane "React Email for PDFs" está **MUERTO** en V11.

Razones consolidadas (repetidas para énfasis):

1. **6 incumbentes activos cubriendo sub-nichos:** PDFMonkey + DocRaptor + APITemplate + API2PDF + Adobe + react-pdf OSS.
2. **Pricing floor €5 PDFMonkey destroza USD 19 Paperplane** (3-4x más caro sin ser 3-4x mejor).
3. **Bannerbear multi-page PDF Q2-Q3 2026** cierra ángulo "design-first".
4. **react-pdf OSS cubre 70% del valor gratis** — indie dev self-hosta antes de pagar USD 19.
5. **Patrón Resend no se replica** (4 factores necesarios, solo 1 presente).
6. **Founder sin audience** (680 Twitter followers vs 50K Zeno Rocha requerido).
7. **Producto global contradice anchor EC V11**.

**PDF API queda en lista de descartados junto con:** Voice AI vertical LATAM, Facturador RIMPE móvil, Property management LATAM, Radar SRI standalone, UX Critique Agent (Vercel Agent + false positives), Proposal AI agencies (sin audience), Inbound Email API, AI receipt extraction API, Third-party risk UAFE (Plutto + scraping + enterprise cycle), Dashboard obligaciones PyME EC standalone (contador absorbe).

**Paperplane se menciona en V12 master solo como "descartado V11 con razón forense"**, no como candidato activo ni como hedge.

---

## PARTE H — TL;DR final V11 (12 bullets)

**Archivo:** `C:/dev/aura/docs/research/2026-05-08-product-hunt/iterations/v11-ec-first-rerank.md` — **~9,400 palabras**.

**3 candidatos Top 3 V11 ranked:**

1. **#1 Combinación D (Shopify + Radar SRI al contador flat-fee EC)** — score 8.5. Workspace contadores flat-fee e-commerce EC con sync Shopify→Siigo + radar anulaciones día 7. USD 79-149 workspace + USD 19/tienda. Warm-path 9/10, ship 70%, cash flow inmediato 8/10, moat regulatorio 9/10. Expansión LATAM Tiendanube mes 6-9.

2. **#2 LOPDP DPOaaS triple-wedge pivoteado** — score 8.2. SaaS LOPDP EC USD 299-899/mes + services discretos USD 999-2,499 + triple-wedge consultor freelance → salud → financiero. Expansión Perú+Chile mes 12-18. Moat regulatorio 10/10 (el más alto). Requiere abogado CAE advisor pre-launch.

3. **#3 Designer Pack MCP (hedge global EC-operable)** — score 6.9. Pack gratuito 15 skills + 8 MCP servers Claude Code marketplace Anthropic (10M users). Paid expansion USD 29-49 + course USD 197-397 + consulting. Único global top-5 (distribución marketplace operable 100% desde EC). Downside cero + upside asimétrico.

**Por qué #1 V11 ganó bajo anchor EC-first:**
- Combinación D tiene score V2 8.8 (el más alto del ejercicio completo) + warm-path desde EC 9/10 pre-código + moat regulatorio EC 9/10 + ship 12d 70% + cash flow primeros 90d USD 600-2.5K MRR + resuelve problemas letales de 2 productos V1 heridos (Shopify + Radar) al re-identificar contador flat-fee como buyer unificado. Bajo anchor EC-first, ninguna otra candidatura combina los 5 factores.

**2 insights nuevas que emergieron al cambiar el lente EC-first:**
- Insight #1: El anchor EC multiplica peso de moat regulatorio de 5% a 20%, invirtiendo ranking automáticamente. Candidatos globales dev-first (PDF API, Proposal AI, UX Critique) pierden 40-60% score. Candidatos EC-puros recuperan protagonismo.
- Insight #2: Setup legal EC (SAS EC + RUC + cuenta bancaria + facturación electrónica SRI) es pre-requisito crítico subestimado por V1-V10. Bloqueador operativo 7-21 días hábiles con dependencias humanas (abogado + banco + SRI). Debe iniciarse HOY, no Day 0.

**2 candidatos Tier 1 que quedaron cerca pero no entraron:**
- Enregla Multi-Sede (score 7.8, 4to lugar): alto moat regulatorio + fit cliente 8/10 pero ciclo B2B enterprise 2-4 meses incompatible con runway medio. Sobrevive como Compliance 360 bundle con LOPDP en escenario runway largo.
- Vertical AI Compliance LATAM triple-wedge desde día 1 (score 7.9, 3er lugar tentativo): perdió vs Designer Pack MCP como #3 porque triple-wedge multi-país es evolución natural de LOPDP #2 V11, no producto separado. Sobrevive como roadmap mes 12-18 de LOPDP.

**3 preguntas finales al cliente antes de V12:**

1. **Warm network:** ¿tenés HOY 3-5 contadores flat-fee EC (nombre+WhatsApp) + 3 DPOs ecuatorianos warm + 1 abogado CAE dispuesto a advisor con responsabilidad compartida? Respuesta rota Combinación D vs LOPDP.
2. **Runway real y preferencia:** semanas de runway honesto + ¿preferís cash rápido con upside modesto (opción A = Combinación D USD 290-780K ARR 24m) o cash lento con upside mayor (opción B = LOPDP triple-wedge USD 500K-2M ARR 24m)?
3. **Setup legal EC operacional:** ¿ya tenés SAS EC + RUC + cuenta bancaria o debés crearla en 15 días? ¿OK con Stripe Atlas USA LLC paralelo + SAS EC o preferís Paddle MoR / Lemon Squeezy sin LLC USA?

---

## Cierre

V11 reemplaza el Top 3 V10 (Paperplane + Combinación D + Designer Pack MCP) con el Top 3 EC-first (Combinación D + LOPDP triple-wedge + Designer Pack MCP).

V12 sintetizará V11 con la respuesta del cliente a las 3 preguntas finales, y entregará los 4 archivos finales:
1. `final/v12-master.md` — documento maestro Top 3 V11 con justificación completa.
2. `final/v12-master.html` — companion HTML visual + user flow diagram + mockups inline.
3. `final/v12-top3-deep-dive.md` — deep dive Combinación D + LOPDP + Designer Pack MCP.
4. `final/v12-mockups.html` — mockups visuales Combinación D (landing + dashboard + onboarding).

**Fin Vuelta 11 — EC-first rerank.**

**Próxima acción:** Cliente responde las 3 preguntas finales (Parte E). V12 sintetiza con esas respuestas y publica los 4 archivos finales. Fin del ejercicio.
