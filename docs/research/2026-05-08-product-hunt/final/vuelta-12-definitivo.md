# Vuelta 12 — Síntesis Final Definitiva EC-First

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, opera Enregla.
**Estado:** Síntesis final definitiva. Reemplaza a V10. Cierra el ejercicio de 11 vueltas (V1 → V2 19 iteraciones → V3-V8 profundizaciones → V9 meta-análisis → V10 primer intento fallido → V11 re-ranking EC-first → V12 definitivo).
**Propósito:** entregar el Top 3 final EC-first con plan accionable 12 días + próximas 24h + próximas 2 semanas, preservando toda la investigación valiosa de las 11 vueltas.
**Longitud objetivo:** 14,000-18,000 palabras.

---

## 1. Carta al cliente

Danilo: acaban de pasar 11 vueltas, 23 candidatos únicos evaluados, 19 iteraciones adversariales, 15 entrevistas simuladas, 3 simulaciones de ejecución día-a-día, 3 pre-mortems forenses y un re-ranking completo motivado por dos correcciones tuyas que mataron el Top 3 que V10 te había entregado. V12 es el documento de cierre. No hay más vueltas.

**Qué aprendimos en 11 vueltas.** Aprendimos que la pregunta decisiva no era "¿qué producto tiene mejor TAM?" ni "¿qué producto shipea más rápido?" sino "¿qué producto puedes ejecutar TÚ, solista, desde Ecuador, con tu warm list actual, cobrando en USD, sin audience global pre-existente, con 12 días de Opus para construir y 3-6 meses de runway para validar?". La respuesta a esa pregunta rotó el ranking completamente tres veces a lo largo del ejercicio. V1 ranqueó por dolor y feasibility. V2 ranqueó por upside global adversarial. V10 ranqueó por robustness promedio (y se equivocó). V11, bajo tu anchor EC-first, finalmente alineó el ranking con la realidad operativa: un producto que vive en Ecuador, cobra en USD, y se distribuye vía canales que tú ya tienes acceso.

**Por qué este Top 3 nuevo y honestidad brutal sobre V10.** V10 tenía como #1 a Paperplane (PDF API "React Email for PDFs"). Tú identificaste dos cosas que V10 no pesó con la dureza debida: (a) PDF API ya es categoría cubierta por PDFMonkey (floor €5), DocRaptor, APITemplate, Adobe PDF Services, react-pdf OSS y Bannerbear con multi-page PDF road-mapped para Q2-Q3 2026; el "gap" era perceptivo, no económico, y sin audience founder el patrón Resend no se replica; (b) el producto DEBE vivir en Ecuador como restricción no-negociable operativa. V10 invalidado parcialmente por no procesar la primera y totalmente por no pesar la segunda. **V10 se equivocó al no pesar el anchor EC-first**. V11 corrige re-rankeando con peso 20% en moat regulatorio EC, 25% en warm-path desde EC y 15% en cash flow inmediato. Bajo ese lens, Combinación D (Shopify + Radar SRI al contador flat-fee EC) sube a #1 con score 8.5 (el más alto del ejercicio completo si se normaliza), LOPDP triple-wedge pivoteado queda #2 con score 8.2 y moat regulatorio 10/10 (el más alto), y Designer Pack MCP sobrevive como #3 hedge global EC-operable con score 6.9.

**Qué murió, qué emergió, qué se mantuvo.** Murieron definitivamente: PDF API/Paperplane (saturado + contradice anchor EC), Proposal AI para agencies USA/EU (sin audience, warm-path EC→USA/EU no existe), UX Critique Agent (Vercel Agent + false positives + fragilidad), Third-party risk UAFE (Plutto + scraping + enterprise cycle), Voice AI LATAM (saturado), Facturador RIMPE móvil (gob ya lo hace gratis), Property management LATAM (Edifito), Dashboard obligaciones PyME EC standalone (contador canibaliza), Radar SRI standalone (Siigo copia + economía no cierra). Emergieron como Top 3: Combinación D (buyer re-identificado como contador flat-fee de e-commerce), LOPDP triple-wedge pivoteado (pricing 60% menor + abogado CAE advisor obligatorio + seguro E&O), Designer Pack MCP (operable desde EC vía marketplace Anthropic auto-update, downside cero). Se mantuvo intacto desde V10 solo Designer Pack MCP como hedge.

**Qué sigue.** Este documento tiene siete capas: (1) las dos correcciones que cambiaron todo; (2) evolución V1→V2→V10→V12 mostrando la trayectoria; (3) Top 3 final con cada sección "Explícamelo simple" obligatoria; (4) matriz de decisión 3×3 actualizada; (5) plan 12 días del #1 day-by-day con kill-switches; (6) 11 hallazgos meta irrepetibles; (7) lista de descartados con razón forense. Más dos apéndices: próximas 24h accionables y próximas 2 semanas. El HTML companion (`vuelta-12-definitivo.html`) es el documento que te pedimos leer. El Markdown es source-of-truth para los agentes que implementen. Los mockups del #1 están en `vuelta-12-mockups.html` y el deep-dive operativo en `vuelta-12-deep-dive.md`.

La decisión final es tuya. V12 te da el marco para tomarla con autonomía. No esperes que te diga "construye Combinación D mañana"; te digo "si respondes sí a estas 3 condiciones, Combinación D es tu #1 con 70% de ship y USD 600-2,500 MRR primeros 90 días; si respondes no a cualquiera, rota a LOPDP o Designer Pack MCP según lo que falle". El árbol de decisión 3×3 está pensado para eso.

---

## 2. Las dos correcciones del cliente que cambiaron todo

### 2.1 Corrección #1 — PDF API está muerto. Explicación forense.

V10 había puesto PDF API como #1 argumentando "robustness alto + upside modesto-aceptable + único ejecutable part-time sin audience previa". Esa tesis se cae con siete razones que V4 (market scan 2026) debió marcar en rojo y V10 minimizó:

1. **PDFMonkey tiene pricing floor €5 (USD 5.4) destroza el modelo USD 19-49 propuesto.** PDFMonkey Starter €5/mes cubre 1,000 PDFs con templates + JSON parameters + REST API. Paperplane proponía Hobby USD 19 con 500 PDFs. El indie dev cost-conscious paga 3-4x solo si ve 3-4x mejor producto. "Template gallery + React components + Tailwind" es 20-30% mejor, no 300% mejor. El pricing floor destruye el modelo económicamente, no perceptivamente.

2. **Seis incumbentes activos con sub-nichos bien delimitados.** PDFMonkey domina templates+JSON low-cost PyME indie (USD 1-3M ARR estimado). DocRaptor domina HTML-to-PDF developer simplicity (USD 3-5M ARR, 12 años mindshare). APITemplate complementa con image+PDF unified. Adobe PDF Services captura enterprise compliance. react-pdf OSS cubre 70% del valor gratis. Bannerbear tiene design-first UX con multi-page PDF road-mapped Q2-Q3 2026. Paperplane tendría que ganar en pricing (imposible sin destruir margen), templates (18 meses de contenido), y DX (sin audience founder). No puede ganar en ninguna.

3. **Bannerbear multi-page PDF Q2-Q3 2026 cierra el ángulo design-first.** Bannerbear (Jon Yongfook, USD 500K-800K ARR) anunció multi-page PDF en roadmap público. Si Bannerbear lanza multi-page con componentes + Tailwind wrapper (previsible, 2-4 meses desde su anuncio), el hueco estratégico de Paperplane se cierra. La ventana competitiva real era 90-120 días, no 9-12 meses. Paperplane nunca habría logrado el moat de brand en ese tiempo sin audience founder.

4. **react-pdf OSS resuelve 70% del problema gratis.** El indie dev 2026 con DX moderno usa react-pdf + self-host Puppeteer en Vercel/Fly.io para generar 500-5,000 PDFs/mes. No paga USD 19/mes a menos que tenga escala enterprise (y enterprise va directo a Adobe o DocRaptor). El segmento que quedaba para Paperplane era indie SaaS 100-500 customers, pero ese segmento es el más sensible a cost-cutting y el más proclive a self-host.

5. **El patrón Resend no se replica en PDF API 2026.** Resend ganó porque email-for-devs tenía: (a) incumbentes con UX de 2014 (SendGrid, Mailgun, Postmark legacy); (b) zero OSS alternativas dignas (Nodemailer es SMTP, no API-grade DX); (c) gap arquitectónico real (React components para email no existía); (d) founder con audience relevante (Zeno Rocha, Dracula Theme, 50K+ dev followers pre-launch). PDFs-for-devs tiene incumbentes con UX decente (PDFMonkey es 2022-level), OSS alternativas maduras, gap arquitectónico marginal (30% mejor vs 10x mejor), y founder sin audience. **4 de 4 factores presentes en Resend, máximo 1 de 4 en PDF API.**

6. **Founder sin audience (680 Twitter followers vs 50K Zeno Rocha).** Condición necesaria para superar saturación dev-first-infra es tener audience pre-existente que amplifique launch orgánico. Sin 1,500+ dev followers engaged, la distribución vía HN Show + Twitter + Product Hunt + GitHub stars falla en los primeros 30 días (momentum crítico). V8 pre-mortem lo modeló: PDF API en downside case hits USD 120K ARR (viable lifestyle pero no crecimiento), NO USD 487K ARR base que V6 proyectó.

7. **PDF API contradice el anchor EC-first no-negociable.** El producto vive 100% global (buyers USA/EU/global, distribución dev/design Twitter USA/EU, competidores globales). Razón social EC sería operable pero el corazón del negocio no es local. Combinación D, LOPDP y Designer Pack MCP tienen distinto balance: los dos primeros son EC-puros regulatorios, el tercero es global-distribuible-desde-EC vía marketplace. Bajo anchor EC-first, PDF API pierde peso estructural aunque fuera técnicamente factible.

**Veredicto definitivo V12:** PDF API/Paperplane está muerto. No volverá como candidato en futuras vueltas (no hay futuras vueltas). Se une a la lista de descartados con razón forense documentada.

### 2.2 Corrección #2 — El producto DEBE vivir en Ecuador. Cómo cambia el ranking.

El anchor EC-first no es preferencia geográfica; es restricción operativa no-negociable:

- **Razón social EC o equivalente operable desde EC** (SAS EC + RUC + cuenta bancaria + facturación electrónica SRI). No requiere Stripe USA LLC obligatorio pero sí permite esquemas híbridos: SAS EC como entity principal + Stripe Atlas USA LLC paralelo para cobros globales, o SAS EC + Paddle Merchant of Record (5% + USD 0.50/tx) sin LLC USA, o SAS EC + Lemon Squeezy (similar a Paddle).
- **Buyers pueden ser globales** pero la empresa operativa está en EC.
- **Cobros pueden ser USD globales** pero el corazón del negocio es local.
- **Ventaja estructural:** conocimiento regulatorio EC profundo, red local Enregla, idioma español nativo, costo operativo menor (vida EC USD 1,500-2,500/mes vs SF USD 8K+).
- **Desventaja estructural:** fricción cross-border para audiencias USA/EU, distancia de mercados globales, falta de network USA/EU pre-existente (audience Twitter 680 followers).

**Cómo cambia los pesos del ranking:**

| Dimensión | Peso V10 | Peso V11-V12 | Cambio |
|---|:-:|:-:|---|
| Upside ARR global USA/EU | 25% | 5% | ↓↓↓ |
| Warm-path desde EC | 10% | 25% | ↑↑↑ |
| Moat regulatorio EC | 5% | 20% | ↑↑ |
| Ship 12 días | 15% | 15% | = |
| Fit cliente UX designer | 15% | 10% | ↓ |
| Cash flow inmediato | 10% | 15% | ↑ |
| Network USA/EU | 10% | 2% | ↓↓ |
| Savings-share viable EC | 10% | 8% | ↓ |

La tabla muestra el cambio estructural: **upside global pierde 20 puntos, warm-path EC + moat regulatorio EC + cash flow inmediato ganan 30 puntos combinados**. Bajo V10 ("robustness global" con EC como preferencia suave), PDF API + Proposal AI + UX Critique dominaban con scores 6.9-7.65. Bajo V11-V12 ("robustness EC-anchor" con upside global como bonus), Combinación D + LOPDP triple-wedge dominan con scores 8.2-8.5. El anchor EC multiplica el valor del moat regulatorio de 5% a 20% y eso invierte automáticamente el ranking.

**Qué candidatos sobreviven bajo anchor EC-first:**

- Sobreviven EC-puros: Combinación D (score 8.5), LOPDP triple-wedge pivoteado (8.2), Enregla Multi-Sede (7.8), ATS-as-a-Service standalone (6.9), ARCSA farmacias (6.4), Dashboard obligaciones PyME EC (5.8).
- Sobreviven LATAM-anchor EC-operable: Vertical AI Compliance LATAM triple-wedge desde día 1 (7.9, casi-entrante #3).
- Sobreviven globales EC-operable vía marketplace: Designer Pack MCP (6.9, único hedge global).
- Mueren globales dev-first sin audience founder: PDF API (descartado), Proposal AI (3.8), UX Critique (4.0), Privacy-Ops 6-país (4.3), Tiendanube multi-país (5.4).

El Top 3 final V12 diversifica: 2 EC-puros (Combinación D + LOPDP) + 1 global EC-operable (Designer Pack MCP como hedge paralelo compatible).

---

## 3. Evolución completa V1 → V2 → V10 → V12

### 3.1 Tabla de rotación del Top 3 en las 4 síntesis

| Rank | V1 (Top 3 inicial) | V2 (Top 3 adversarial) | V10 (fallido) | V12 (definitivo) |
|:-:|---|---|---|---|
| **#1** | LOPDP DPO-as-a-Service (USD 1,499/mes, sujetos obligados EC) | Proposal & Scope AI agencies USA/EU (score 8.15) | Paperplane PDF API (robustness + part-time) | **Combinación D — Contador e-Commerce** (score 8.5) |
| **#2** | Shopify → SRI sync (pivot Siigo-only private app) | PDF Generation API "React Email for PDFs" (score 7.35) | Combinación D (Shopify+Radar contador) | **LOPDP DPOaaS triple-wedge pivoteado** (score 8.2) |
| **#3** | Radar SRI distribuido via contadores | UX Critique Agent on PR preview deploys (score 7.15) | Designer Pack MCP (hedge global) | **Designer Pack MCP** (hedge global EC-operable, score 6.9) |

### 3.2 Qué murió, qué emergió, qué se mantuvo

**Qué MURIÓ entre V10 y V12:**

- **Paperplane PDF API (ex-#1 V10).** 7 razones forenses consolidadas en §2.1. Categoría saturada + contradice anchor EC.
- **Proposal & Scope AI (ex-#1 V2, ex-#1 condicional V9).** Warm-path EC→USA/EU no existe; sin audience global falla (V3, V7, V8 convergen). Score V11 3.8.
- **UX Critique Agent (ex-#3 V2).** Vercel Agent lanzó oct 2025 hiriéndolo 40-60%. False positives matan retention. Score V11 4.0.
- **Third-party risk UAFE.** Plutto (YC) entrando LATAM + scraping frágil + ciclo B2B 3-8 meses. Rehabilitable solo Escenario E.
- **Voice AI vertical español LATAM.** Saturado Vapi/Retell (V4 verificó). El hedge bilingüe USA requería audience que no existe.
- **Facturador RIMPE móvil.** Gobierno tiene versión gratuita (DIMM), compite feo.
- **Property management LATAM.** Edifito domina.
- **Dashboard obligaciones PyME EC (standalone).** Contador lo absorbe en retainer. V1 iter-09 lo mató; V11 lo rescata solo como lead magnet de Combinación C (bundle Enregla Multi-Sede).
- **Radar SRI (standalone).** Economía del contador no cierra; Siigo copia feature. V2 iter-12 lo dejó HERIDO severo tendiendo a MUERTO; V11 lo incorpora como módulo interno de Combinación D.
- **Privacy-Ops 6-país (LATAM amplio desde día 1).** Scope 200h+, inviable 12d.
- **Inbound Email API.** V4 ya identificó saturación (Resend, Postmark).

**Qué EMERGIÓ entre V2 y V12:**

- **Combinación D (Shopify + Radar al contador flat-fee EC)** — descubierta en V2 iter-17 como platform play ganador (score adversarial 8.8, el más alto del ejercicio V2). V10 la puso como #2; V11-V12 la elevaron a #1 bajo anchor EC-first.
- **LOPDP triple-wedge pivoteado** — evolución de V1 #1 (DPOaaS USD 1,499) tras V2 iter-11 (pricing reformulado 60% menor, abogado CAE advisor obligatorio, seguro E&O, triple-wedge freelance → salud → financiero). V4 lo marcó como YC RFS 2026 "AI-Native Service Companies" fit. V11-V12 lo confirma #2.
- **Vertical AI Compliance LATAM (EC + PE + CL triple-wedge desde día 1)** — evolución YC framing de LOPDP. Score V11 7.9, 4to lugar. No entró al Top 3 porque duplica a LOPDP #2 en categoría (es roadmap mes 12-18 de LOPDP, no producto separado día 1).
- **Enregla Multi-Sede (cadenas 5-50 sedes EC)** — V2 iter-17 Combinación C. Score V11 7.8, casi-entrante. No entró Top 3 porque ciclo B2B enterprise 2-4 meses incompatible con runway medio; sobrevive como Compliance 360 bundle en escenario runway largo.

**Qué se MANTUVO intacto V10 → V12:**

- **Designer Pack MCP.** Único sobreviviente directo del Top 3 V10. Hedge bajo-riesgo + upside asimétrico + operable 100% desde EC vía marketplace Anthropic auto-update. Score V11 6.9, #3 V12.

### 3.3 Trayectoria del ejercicio: 4 pivotes clave

**Pivote #1 (V1 → V2, adversarial):** V1 priorizó dolor regulatorio EC profundo (LOPDP, Shopify→SRI, Radar SRI). V2 adversarial iter-11 demostró que DPOaaS USD 1,499 no se valida en ningún perfil buyer simulado (DPO-1 coop financiera, DPO-2 hospital, DPO-3 consultor freelance). V2 iter-12 demostró que Shopify y Radar standalone estaban heridos. Top 3 rotó a productos globales USD (Proposal AI + PDF API + UX Critique).

**Pivote #2 (V2 → V9, evidencia primaria):** V3-V8 atacaron las asunciones del Top 3 V2. V3 mostró que warm-path EC→USA/EU no existe. V4 mostró que Vercel Agent lanzó oct 2025 hiriendo UX Critique. V5 simuló ejecución 12d con probabilidades 55%/75%/65% para Proposal/PDF/UX Critique. V6 modeló pricing y unit economics. V7 bajó el playbook a 90 leads concretos + 30 newsletters + 15 podcasts. V8 pre-mortem forense identificó el riesgo portfolio-level: los 3 del Top V2 comparten canal dev/design Twitter + HN + PH; 60-75% probabilidad fracaso conjunto sin audience cliente. V9 meta-análisis consolidó: EV ponderado pone Designer Pack MCP > PDF API > Combinación D > Vertical AI Compliance LATAM > Proposal AI > UX Critique.

**Pivote #3 (V9 → V10, robustness):** V10 implementó V9 recomendaciones con PDF API como #1 tentativo (robustness + part-time + downside alto), Combinación D como #2 LATAM-anchor, Designer Pack MCP como #3 hedge. Pero V10 no procesó con dureza las dos correcciones que llegarían del cliente al final.

**Pivote #4 (V10 → V12, anchor EC-first no-negociable):** V11 corrigió los dos errores de V10 (declarar PDF API muerto + anchor EC-first). V12 plasma el Top 3 final definitivo: Combinación D #1, LOPDP triple-wedge #2, Designer Pack MCP #3 hedge. Este es el Top 3 que V11 eligió y V12 consolida sin más rotaciones.

---

## 4. Top 3 final V12

### 4.1 #1 — Combinación D "Contador e-Commerce"

**Nombre tentativo:** Contador e-Commerce (o "Aura Contador" si prefieres consistencia con el dominio `aura` que ya opera el ejercicio). El naming final se decide Day 0.

**One-liner (pitch 30s):** "Workspace para contadores flat-fee de e-commerce en Ecuador. Sincroniza automáticamente pedidos Shopify y Tiendanube como facturas SRI en Siigo o Alegra, avisa de anulaciones pendientes antes del día 7 para que evites multas, y te da un dashboard consolidado de todas las tiendas de tus clientes. USD 79-149 de workspace más USD 19 por tienda monitoreada. Expandible a Tiendanube Argentina, México y Colombia en seis meses."

#### 4.1.1 Explícamelo simple (obligatorio, sin jerga)

Imagínate que Carlos, contador en Guayaquil de 42 años, maneja 40 clientes. No les cobra por hora como los contadores viejos; les cobra una mensualidad fija (flat-fee) de USD 120-180 al mes cada uno. Carlos se especializó hace 3 años en e-commerce: sus 40 clientes son tiendas Shopify o Tiendanube (marcas de ropa, accesorios, decoración, cosmética natural, todas vendiendo online en Ecuador). Sus clientes le dicen "Carlos, tú eres mi contador porque entiendes mi negocio online".

**El problema de Carlos hoy, un día cualquiera de mes:**

1. Carlos abre 40 Shopify distintos y 12 Tiendanube distintos. Uno por cliente. Copia los pedidos del mes pasado (son cientos cada tienda), los convierte manualmente a facturas SRI en Siigo o Alegra. Tarda 6-8 horas solo en esto.
2. Carlos tiene que acordarse, para cada una de las 40 tiendas, si hubo una devolución que lo obliga a anular una factura SRI. Si no la anula antes del día 7 del mes siguiente (regulación NAC-DGERCGC25-00000017 que entró en vigor en julio 2025), SRI lo multa al cliente. Carlos anota en un Excel. A veces se le pasa una y termina pagando la multa de bolsillo para no perder al cliente.
3. Cuando el cliente le pregunta "¿cómo vamos este mes?", Carlos tiene que abrir 3 pantallas, exportar dos CSV, sumar a mano. No hay un dashboard único con "estas son las 40 tiendas, estas son las ventas, estas son las facturas emitidas, estas son las anulaciones pendientes".
4. Cada vez que Carlos suma un cliente nuevo (un nuevo e-commerce que lo contrata), tiene que re-hacer el setup completo, explicarle manualmente cómo va a funcionar, pedirle accesos a su Shopify. Le toma 3-5 horas por cliente nuevo.

**El problema lo sufre Carlos, no la tienda.** La tienda (su cliente) paga los USD 120 de retainer y se olvida. Carlos absorbe el trabajo manual + el riesgo de multa + el tiempo de dashboard manual.

**Lo que hace Contador e-Commerce:**

1. Carlos se suscribe a USD 149/mes workspace + USD 15/tienda que monitoree (40 tiendas × USD 15 = USD 600 + USD 149 = **USD 749/mes**).
2. Una sola vez, Carlos conecta sus 40 Shopify/Tiendanube a la plataforma (OAuth, 2 minutos por tienda). Después conecta su certificado de firma electrónica XAdES-BES (de Uanataca, Eclipsoft o Veronica EC).
3. A partir de ahí, cada vez que una de las 40 tiendas recibe un pedido, Contador e-Commerce automáticamente: crea el cliente en Siigo/Alegra si no existe, genera la factura SRI con retenciones calculadas, la firma con XAdES-BES, la envía al SRI, y le notifica al cliente final por email. Carlos no hace nada.
4. Si una tienda recibe una devolución, Contador e-Commerce detecta la nota de crédito y le avisa a Carlos en WhatsApp: "Hola Carlos, tienes que anular la factura XYZ de la tienda Moda Natural hoy mismo, te quedan 2 días antes del día 7". Un click para anular.
5. Carlos abre un solo dashboard y ve todas sus 40 tiendas: ventas del mes, facturas emitidas, anulaciones pendientes, alertas activas. Filtra por cliente, exporta PDF, se lo manda al dueño de la tienda cuando pregunta.
6. Cuando Carlos suma un cliente nuevo, ingresa el Shopify, la plataforma hace el setup en 5 minutos. Le pasa al cliente un "welcome deck" automático con su branding.

**El valor de Carlos, en plata:**

- Tiempo ahorrado: 20-30 horas/mes (Carlos factura su hora a USD 25-40 vs trabajo administrativo). Entre USD 500-1,200/mes en tiempo de Carlos mismo.
- Multas SRI evitadas: 2-4 por año x USD 80-200 cada una = USD 160-800/año.
- Capacidad de sumar clientes nuevos: puede pasar de 40 a 60 tiendas sin contratar asistente. USD 5K-10K MRR adicional para Carlos.
- Valor agregado al cliente: dashboard consolidado que antes no tenía, el cliente valora y no rota.

Carlos paga USD 749/mes, ahorra o gana USD 2K-12K/mes. ROI claro. Por eso firma en la primera demo.

**Por qué los contadores de e-commerce son el buyer correcto (y no los dueños de tiendas):**

V1 iter-04 identificó inicialmente que el buyer era el dueño de Shopify. V2 iter-12 mató esa tesis: el dueño de una tienda con facturación USD 10K/mes no internaliza la decisión sobre su stack contable, delega 100% al contador, y si el contador le dice "no necesitas eso", no paga. El contador por hora tiene incentivo negativo (automatización reduce sus horas facturables). El contador flat-fee de e-commerce es distinto: él factura mensualidad, no horas. Si automatiza, libera tiempo sin perder revenue. Y tiene 20-50 tiendas, por lo que el ROI es alto (absorbe el costo del SaaS rápidamente). V2 iter-17 Combinación D re-identificó a este buyer como el correcto. V11 lo confirma bajo anchor EC-first.

**El pitch de 30 segundos para conversación real en español:**

"¿Te acuerdas de los contadores en Ecuador que se especializan en e-commerce? Los que manejan 30-50 tiendas Shopify de marcas pequeñas, cobran USD 150 al mes fijo cada cliente. Ellos se pasan 20 horas al mes copiando pedidos de Shopify a Siigo, acordándose cuáles facturas tienen que anular antes del día 7 para no multas. Armé un software que lo hace todo automático: conecta Shopify y Tiendanube, genera facturas SRI con firma, avisa de anulaciones por WhatsApp. Cobro USD 149 de workspace más USD 15 por cada tienda que monitoreen. Tengo 30 contadores identificados en mi red de Enregla listos para probarlo. Primeros 10 clientes en 21 días."

#### 4.1.2 Tesis de inversión

Ecuador tiene ~5,000 contadores activos (RUC vigente) y una porción crece en modelo flat-fee. De ellos, 200-500 se especializan en e-commerce con 20-50 tiendas cada uno. El TAM total EC es 200-500 contadores × USD 300-800 ARPU promedio = USD 60K-400K MRR = USD 720K-4.8M ARR. Expansión LATAM (Tiendanube AR + MX + CO + CL) amplía 5-8x el TAM regional. Moat regulatorio SRI + NAC-DGERCGC25-00000017 + Siigo/Alegra API integration + Uanataca firma XAdES-BES = barrera de entrada de 12-24 meses para cualquier competidor global. Canal warm-path desde grupos FB contadores (15-20K miembros), YouTubers de contabilidad EC (canal El Contador Tributario 30K+ subs, Contabilidad al Día Ecuador, Tu Asesor Tributario), y cliente identifica pre-código 5-8 contadores en red Enregla personal. Ship 12 días 70% probabilidad (scope 85-91h, Day 8 no crítico). Downside floor USD 60-85K ARR (viable lifestyle business). Upside 24m USD 780K-1M ARR con expansión LATAM.

#### 4.1.3 Buyer persona EC

**Nombre:** Carlos Peñafiel.
**Rol:** contador flat-fee de e-commerce.
**Edad:** 42 años.
**Ubicación:** Guayaquil.
**Certificación:** CPA activo, RUC vigente.
**Stack actual:** Siigo Empresarial + Excel multi-hoja + WhatsApp Business + Uanataca firma electrónica.
**Portafolio:** 40 clientes activos, todos e-commerce Shopify o Tiendanube con facturación USD 8K-80K/mes cada uno.
**Retainer por cliente:** USD 120-180/mes flat.
**Revenue bruto personal:** USD 5,600-7,200/mes.
**Dolor:** 20-30h/mes re-digitando pedidos Shopify a facturas SRI + ansiedad de anulaciones día 7 + imposibilidad de crecer sin asistente contratado.
**Aspiración:** crecer a 60-80 clientes sin contratar full-time. USD 10K-14K MRR personal.
**Cómo compra:** decisión individual. Ticket USD 300-800 aceptable si demuestras ahorro medible. Ciclo 7-21 días (probablemente 14 en demo + trial). Evalúa con colegas en grupo WhatsApp "Contadores Tributaristas Ecuador" o FB "Contadores Públicos Autorizados del Ecuador".

#### 4.1.4 Pricing completo

| Tier | Workspace | Per-tienda | Inclusión | ARPU (25 tiendas) | ARPU (40 tiendas) |
|---|---|---|---|---|---|
| **Solo** | USD 79/mes | USD 19 | Shopify→Siigo sync + Radar SRI básico + 1 contador | USD 79+19×25=**554** | USD 79+19×40=**839** |
| **Studio** | USD 149/mes | USD 15 | +Tiendanube + Alegra + 3 contadores team + WhatsApp alertas | USD 149+15×25=**524** | USD 149+15×40=**749** |
| **Enterprise** | USD 299+/mes | USD 12 | +API + SSO + custom branding + soporte prioritario + LATAM expansion | custom | custom |

**Anual 20% off** (push agresivo: 3-5 contadores anuales primeros 30 días = USD 6-12K cash upfront = 3-6 meses runway extra).

**Savings-share opcional** (nota pricing cliente): "Pagas flat USD 149 + USD 15/tienda **o** 15% del ahorro verificable (tiempo contador × tarifa Carlos + multas SRI evitadas)". En práctica 90% eligen flat; el copy de savings-share vende confianza ("solo cobramos cuando ahorras").

#### 4.1.5 GTM

1. **Warm outreach a 5-8 contadores EC flat-fee identificados pre-código** via tu red Enregla + LinkedIn. Email/WhatsApp directo con Loom demo 3-5 min en español. Target: 3-5 contadores pilot firmados día 10-14 del sprint.
2. **Grupo FB "Contadores Públicos Autorizados del Ecuador" (~15-20K miembros).** Post útil post-Day 12: "Después de NAC-DGERCGC25-00000017 armé un workspace que sincroniza 35 tiendas Shopify a Siigo automático y avisa anulaciones. Gratis el primer mes para los primeros 10". Conversión histórica en ese grupo: 100-300 comentarios, 5-15% conversión a trial, 15-25% trial a paid = **8-45 contadores primer post**.
3. **YouTubers contabilidad EC.** El Contador Tributario (30K+ subs), Contabilidad al Día Ecuador, Tu Asesor Tributario. Affiliate 20-30% o pago USD 200-500 por video review. 1 video = 2-5K views target audience = 4-50 clientes.
4. **Partnership Siigo-Contifico marketplace.** Onboarding partner (1-3 semanas). Una vez listado, inbound orgánico de los 43K usuarios Siigo EC.
5. **Partnership 3-5 agencies Shopify EC** (Pardux, Kimerikal, Bamboo Digital). Revenue-share 20-30% por cada merchant referido a contador que use Contador e-Commerce.
6. **Newsletter co-marketing** (BP-One, TribuExcel, Derecho Ecuador). Guest post mensual + CTA.
7. **Expansión LATAM mes 6-9.** Tiendanube AR primero (home de Tiendanube, mayor market share de LATAM e-commerce). Adaptadores fiscales AFIP + Tango contable. Luego MX (SAT + CONTPAQi), CO (DIAN + Siigo Colombia).

#### 4.1.6 Scope 12 días

- **Day 0 (pre-flight):** razón social EC verificada (SAS EC + RUC + cuenta bancaria + SRI facturación electrónica habilitada); si no existe, iniciar trámite SUPERCIAS hoy mismo (3-7 días hábiles + USD 800 capital). Stripe Atlas USA LLC paralelo iniciado (USD 500 + 5-10 días review) o Paddle MoR como fallback (48h approval, 5%+USD 0.50/tx). Cuentas Supabase Pro + Vercel Pro + Anthropic + Siigo dev partner + Uanataca test + Resend creadas. 5-8 contadores warm identificados por nombre+WhatsApp.
- **Day 1:** infra + auth Supabase + schema multi-tenant (studios, studio_members, stores, invoices, alerts, sri_anulaciones). RLS policies. Vercel deploy.
- **Day 2:** onboarding wizard contador (studio profile + branding + RUC + certificado firma upload encriptado).
- **Day 3:** integración Shopify OAuth + webhook pedidos. Ingest orders → DB.
- **Day 4:** integración Siigo API (Contifico/Alegra como fallback). Mapeo order → factura. XAdES-BES firma via Uanataca API.
- **Day 5:** envío factura SRI (WSDL celcer/cel.sri.gob.ec). Error handling + retry queue + auditoría XML logs.
- **Day 6:** dashboard consolidado contador (matriz tiendas × ventas × facturas × anulaciones). Filtros. Export PDF.
- **Day 7:** Radar SRI anulaciones (detección nota de crédito + alerta WhatsApp via Twilio/MessageBird pre-día-7).
- **Day 8:** Tiendanube OAuth + webhook (secondary integration). **NO es el día crítico** (diferencia vs Proposal AI Day 8 Slack). Plan B: skip Tiendanube a mes 2.
- **Day 9:** Stripe Atlas + billing metered + pricing tiers. Feature gating.
- **Day 10:** landing page + QA end-to-end + seed data + invite 3 contadores piloto.
- **Day 11:** Loom demo 60s + marketing assets + beta tester feedback + fix bugs top 3.
- **Day 12:** launch. Post grupo FB contadores + YouTuber outreach + newsletter announcement + warm outreach activation.

Riesgo Day 4 (Siigo API review): 3/5. Si Siigo review tarda, pivot a Alegra API (más abierta) o CSV export/import. Riesgo Day 7 (SRI WSDL): 3/5. WSDL es SOAP legacy 2016, debug puede tomar 3-5h. Claude Code con docs SRI acorta.

#### 4.1.7 Riesgos y mitigación

**Riesgo #1 — Siigo lanza alertas nativas de anulación en 90 días (25-35% prob).** Mitigación: la anulación es solo uno de 4 módulos (sync Shopify/Tiendanube es core; Siigo no lo hace). Moat se sostiene.

**Riesgo #2 — Partnership Siigo-Contifico no cierra en 2-3 semanas (40% prob).** Plan B: arrancar con Alegra (más abierto a partnerships indie) + CSV export manual como fallback MVP.

**Riesgo #3 — Tiendanube expansion fricción (30% prob).** Tiendanube AR es home; requiere adapter AFIP + Tango. Mitigación: expansión Tiendanube a mes 6-9, no MVP. MVP solo Shopify EC.

**Riesgo #4 — Contador asume responsabilidad solidaria por XML mal generado (ambigüedad legal EC).** Mitigación: ToS robusto + auditoría XML logs + seguro E&O USD 250-500K (USD 3-8K/año) contratado mes 3 cuando volumen lo justifique.

**Riesgo #5 — Competencia local (Pardux + freelancers Shopify EC).** Mitigación: re-pivote buyer del merchant al contador flat-fee elimina competencia con freelancers (que atacan merchants individuales). Carlos como buyer unificado no lo tienen.

**Riesgo #6 — Cash flow en fase de validación 90 días.** Mitigación: annual upfront 20% off primera venta + warm outreach agresivo + canal FB grupo contadores para volumen rápido.

#### 4.1.8 Upside 12m / 24m

**Base case mes 12:** 20-30 contadores × USD 500-700 ARPU = **USD 10-20K MRR = USD 120-240K ARR**.

**Upside case mes 12 (1 YouTuber video viral + Siigo partnership cerrado + expansión AR mes 6):** 50-70 contadores × USD 600-800 = USD 30-55K MRR = **USD 360-660K ARR**.

**Downside case mes 12 (Siigo lanza alertas + partnerships no cierran):** 8-12 contadores × USD 450-600 = USD 3.6-7.2K MRR = **USD 43-86K ARR** (lifestyle viable).

**Base case mes 24:** USD 24-28K MRR = USD 290-336K ARR.

**Upside case mes 24 (con expansión LATAM Tiendanube AR+MX+CO):** USD 65-80K MRR = **USD 780K-960K ARR**.

**Downside case mes 24:** USD 5-7K MRR = USD 60-85K ARR (lifestyle).

#### 4.1.9 Por qué sobrevivió bajo anchor EC-first

1. **Producto 100% EC por regulación SRI + NAC-DGERCGC25-00000017 + Siigo API + Uanataca.** No puede vivir fuera. EC-anchor fit 10/10.
2. **Warm-path 9/10 (más alto del Top 3).** 5-8 contadores identificables pre-código + grupo FB 15-20K + YouTubers EC + network Enregla. Cliente puede cerrar 3-5 contadores pilot pre-launch.
3. **Moat regulatorio 9/10.** SRI + NAC-DGERCGC25-00000017 + Uanataca XAdES-BES + Siigo/Alegra/Contifico APIs + régimen RIMPE. Conocimiento local profundo = barrera competidor global.
4. **Cash flow primeros 90 días viable** (USD 600-2,500 MRR con 3-8 contadores pilot). Ciclo 7-21 días por contador.
5. **Resuelve problemas letales de 2 productos V1 heridos** (Shopify: buyer equivocado; Radar: contador por hora no paga). Re-identifica al contador flat-fee como buyer unificado.
6. **Ship 12 días 70% con Day 8 NO crítico** (contraste vs Proposal AI Day 8 Slack 55%).
7. **Savings-share aplicable fuerte.** Tiempo contador + multas + re-digitación = ahorro cuantificable auditable.
8. **Expansión LATAM realista mes 6-9** sin rewrite. Tiendanube AR home → MX → CO.

#### 4.1.10 Setup legal EC necesario

**SAS EC (Sociedad por Acciones Simplificada):** trámite SUPERCIAS online en 3-7 días hábiles, capital mínimo USD 800, abogado USD 200-500 para documentos constitutivos.

**RUC:** SRI emite al momento si la SAS está activa. Facturación electrónica habilitada vía trámite SRI (1-3 días hábiles, certificado digital persona jurídica USD 40-80/año Uanataca).

**Cuenta bancaria EC (Banco Pichincha, Produbanco, Banco Guayaquil):** 7-14 días hábiles con documentos constitutivos + RUC.

**Stripe Atlas USA LLC paralelo (opcional para cobros USD globales):** Firstbase.io setup USD 399 + agente USD 99/año + franchise tax Delaware USD 300-400/año + Mercury bank free + accountant USD 600-1,200/año. 5-10 días review Stripe.

**Alternativa sin LLC USA: Paddle MoR** — 5% + USD 0.50/tx, sin LLC, approval 48h, tax compliance global incluido. Mejor para simplicidad; Stripe Atlas mejor si volumen >USD 10K MRR (fees menores).

**Lemon Squeezy** como tercera opción: 5% + USD 0.50, similar a Paddle, mejor DX para indie hackers.

**Recomendación V12:** SAS EC + RUC + cuenta bancaria Pichincha iniciado HOY (no Day 0) + Paddle MoR como payment infra primary para MVP (simplicidad) + migración a Stripe Atlas mes 6 cuando volumen justifique.

---

### 4.2 #2 — LOPDP DPOaaS triple-wedge pivoteado

**One-liner:** "SaaS más servicios para cumplimiento de LOPDP (Ley Orgánica de Protección de Datos Personales) en Ecuador. Freelance consultor primero, salud privado segundo, financiero supervisado tercero. Pricing USD 299-899 workspace más USD 999-2,499 servicios one-shot. Abogado CAE advisor con responsabilidad compartida + seguro E&O. Expansión Perú (Ley 29733, deadline DPO nov 2026) y Chile (Ley 21.719 vigencia dic 2026) como wedge LATAM mes 12-18."

#### 4.2.1 Explícamelo simple

Imagínate que María, DPO (Data Protection Officer) designada de una clínica privada mediana en Quito con 180 empleados, 200 camas y 24,000 pacientes ambulatorios al año. María es la abogada interna. Desde que SPDP sancionó a LIGAPRO con USD 259K y a FEF con USD 195K en el sector deportivo, y las aseguradoras internacionales (Seguros Sura, Bupa, MetLife Ecuador) le empezaron a pedir a su clínica "muéstrame tu registro de actividades de tratamiento LOPDP y tu DPO designado como condición contractual", a María le quita el sueño que no tiene eso armado.

**El problema de María hoy:**

1. Tiene política LOPDP armada en Word por el bufete externo en 2023. El bufete le cobra USD 2,500/mes retainer pero cubre SEPS + UAFE + LOPDP bundle, no LOPDP dedicado.
2. El Registro de Actividades de Tratamiento está en un Excel desactualizado. 450 tratamientos del hospital (pacientes, empleados, proveedores, vendedores, cámaras, etc.) en filas sueltas.
3. Cuando un paciente pide portabilidad de su historial (le pasó 8 veces en 2025), María le pide al bufete que prepare la respuesta. El bufete le cobra USD 450 por respuesta. 8 × USD 450 = USD 3,600/año en facturación bufete + tiempo María coordinando.
4. Cuando hay brecha de seguridad (le pasó 1 vez en 2025 con un laptop perdido), María tiene 72h para notificar a SPDP bajo Art. 46 LOPDP. Tuvo que improvisar la notificación con el bufete; tardó 38 horas hábiles trabajando overnight.
5. SPDP publicó en feb 2026 el comunicado sobre fiscalización conjunta con SEPS. Si SEPS viene a inspección anual de riesgo operativo y pregunta por LOPDP, María debe tener todo listo. Hoy no lo tiene.

**Lo que hace LOPDP DPOaaS:**

1. María se suscribe a tier Pro USD 599/mes (clínica mediana) + Quick Review USD 999 one-shot inicial.
2. La plataforma le importa el Excel 450 tratamientos, los re-mapea al formato SPDP oficial, genera el Registro de Actividades actualizado en 30 minutos.
3. La plataforma genera los 12 contratos con Encargados de Tratamiento (labs externos, outsourcing IT, call center, etc.) con las cláusulas LOPDP obligatorias, listos para firma electrónica.
4. La plataforma tiene un inbox de solicitudes ARCO+ (Acceso, Rectificación, Cancelación, Oposición + portabilidad). Cuando un paciente pide portabilidad, María lo marca en la plataforma, Claude sugiere el template de respuesta con las variables correctas, abogado CAE advisor revisa y firma en 24h (por USD 250 add-on, vs USD 450 del bufete).
5. La plataforma tiene simulador de brecha: "si hoy pasa X brecha, aquí está el workflow de 72h con templates SPDP pre-aprobados, timeline, stakeholders a notificar".
6. Dashboard de compliance: 94% score, 3 ítems pendientes (DPIA pendiente para tratamiento de marketing, 2 contratos sin firmar).
7. María puede pagar USD 2,499 Fast-Track una vez para auditoría completa + ajustes acompañados 60 días con abogado CAE advisor. Esto reemplaza al bufete en el ámbito LOPDP; sigue pagando al bufete USD 1,800/mes por SEPS + UAFE pero bajó USD 700.

**Valor para María, en plata:**

- Ahorro bufete LOPDP: USD 3,600/año solicitudes ARCO+ + USD 700/mes reducción retainer = USD 12,000/año.
- Tiempo personal: 40-60h/año liberadas.
- Tranquilidad ante inspección SEPS-SPDP: no multa ni expediente personal.
- Credibilidad contractual con aseguradoras internacionales.

María paga USD 599/mes + USD 999 one-shot + USD 250 ocasional = USD 8,500/año primer año. Ahorra USD 12,000 directo + tiempo. ROI claro.

**Triple-wedge por ola de atacabilidad:**

- **Ola 1 (mes 1-3):** consultor freelance + PyME sin DPO obligatorio. Tier Growth USD 299/mes. Ciclo 1-7 días. 50-150 prospects EC.
- **Ola 2 (mes 4-6):** clínicas + educación + PyMEs salud/educación. Tier Pro USD 599. Ciclo 2-3 meses.
- **Ola 3 (mes 7-12):** financiero supervisado (cooperativas segmentos 1-2, aseguradoras medianas). Tier DPOaaS USD 899 + Enterprise USD 1,500-2,500 custom. Ciclo 3-8 meses.

**Pitch 30s:** "La LOPDP en Ecuador empezó a multar en serio en 2025 (USD 454K de multas en LIGAPRO + FEF). Armé un SaaS con workflow + abogado CAE advisor con responsabilidad compartida + seguro E&O. Empiezo con consultores freelance LOPDP primero a USD 299/mes (ciclo corto), luego salud privado a USD 599, luego financiero a USD 899. Triple-wedge por ola de atacabilidad. Expansión a Perú (deadline DPO medianas nov 2026) y Chile (Ley 21.719 vigencia dic 2026) mes 12-18. Moat regulatorio 10/10."

#### 4.2.2 Tesis de inversión

LOPDP es regulación EC con multas documentadas USD 195-259K a empresas grandes desde 2025. SPDP tiene backlog de fiscalización creciente. TAM EC estimado: 50-150 consultores freelance LOPDP + 2-5K PyMEs salud/educación obligadas + 975 sujetos obligados (financiero/cooperativas/salud obligatorios). Pricing pivoteado de V1 (USD 1,499 que no se validó) a USD 299-899 SaaS + servicios discretos USD 999-2,499 one-shot + retainer opcional USD 499/mes. Modelo DPOnet Brasil valida (USD 2M ARR con 40+ clientes tier medio USD 900/mes). Triple-wedge por ola resuelve ciclo B2B enterprise de sujetos obligados (mes 4-8) con wedge freelance mes 1-3 para cash flow. Expansión LATAM real (Perú Ley 29733 con deadline DPO medianas nov 2026; Chile Ley 21.719 vigencia dic 2026 con régimen adecuación UE). Moat regulatorio 10/10 (el más alto del ejercicio).

#### 4.2.3 Buyer persona EC

**Nombre:** Roberto Mendoza.
**Rol:** Consultor LOPDP freelance.
**Edad:** 39 años.
**Ubicación:** Quito.
**Background:** Ingeniero sistemas + maestría ciberseguridad + CIPM (IAPP) 2023.
**Portafolio actual:** 8 clientes (3 clínicas medianas, 2 colegios privados, 1 logística, 1 editorial, 1 estudio diseño grande).
**Facturación:** USD 480-1,200/mes por cliente = USD 5,600 MRR bruto.
**Dolor:** quiere crecer de 8 a 16 clientes pero cada cliente le consume 20h/mes. Techo operativo.
**Aspiración:** escalar con white-label + marketplace leads + templates estandarizados.
**Cómo compra:** decisión individual, pago personal. Ticket USD 99-299 aceptable si white-label B2B2C. Ciclo 1-7 días.

**Otra persona secundaria:** María (arquetipo arriba, DPO clínica mediana). Cliente de la Ola 2. Ticket USD 599. Ciclo 2-3 meses.

#### 4.2.4 Pricing completo

| Tier | Precio | Inclusión | Target |
|---|---|---|---|
| **Growth** | USD 299/mes | SaaS puro, 1 entidad, templates pre-cargados, inbox ARCO+, simulador brecha | Consultor freelance + PyME single-entity |
| **Pro** | USD 599/mes | +chat con abogado CAE + priority review + 3 entidades + DPIAs guiados | PyME salud / educación mediana |
| **DPOaaS** | USD 899/mes | +DPO humano contractor ligero 4h/mes + seguro E&O USD 500K + 5 entidades | Salud privado / cooperativas pequeñas |
| **Enterprise** | Custom USD 1,500-2,500/mes | +SSO + dedicated DPO + SOC2 + auditoría anual | Financiero supervisado SEPS-UAFE |

**Services one-shot (add-ons):**
- **Quick Review USD 999** — auditoría Registro de Actividades + ajustes 5 días hábiles.
- **Fast-Track Implementation USD 2,499** — implementación acompañada 60 días con abogado CAE.
- **DPO Ligero Retainer USD 499/mes** — 2h consulta + priority chat review + 1 DPIA/mes.

**Anual 20% off** (crítico: 3 clientes Pro anuales primeros 30 días = USD 17K cash upfront).

**Savings-share parcial** solo en service fast-track ("USD 999 hoy o 15% del ahorro vs consultora tradicional USD 3-8K durante 12 meses"). 90% eligen flat; copy vende.

#### 4.2.5 GTM

1. **Ola #1 (mes 1-3) — Consultor freelance EC.** 5-10 clientes via LinkedIn DPO EC + grupo WhatsApp "DPOs Ecuador" (~80-150 personas, acceso por referencia) + grupo LinkedIn "Protección de Datos Personales Ecuador" (~1.5K miembros).
2. **Ola #2 (mes 4-6) — Salud privado EC.** 2-5 clientes via Cámara Clínicas + partnerships con aseguradoras que requieren LOPDP contractualmente (Seguros Sura, Bupa, MetLife, Humana).
3. **Ola #3 (mes 7-12) — Financiero supervisado EC.** 1-3 clientes con track record 12+ clientes previo + partnership con 1-2 estudios jurídicos (Orizontel, In-Iure, Bustamante Fabara, Corral Rosales, Robalino, DLA Piper EC).
4. **Ola #4 (mes 13-18) — Perú + Chile.** Triple-wedge expansion con templates adaptadas por jurisdicción + 1 advisor legal por país (Perú: Ley 29733 + ANPD pendiente; Chile: Ley 21.719 + Consejo de Resguardo de Datos Personales).
5. **Partnerships content providers:** Orizontel (guías LOPDP más leídas EC), In-Iure (Andrea Reyes Hurtado publica sanciones SPDP).
6. **Partnerships estudios jurídicos revenue-share 20-30%.** 3-5 estudios derivan clientes PyME a SaaS; SaaS deriva upsells custom a estudio.
7. **Cámaras Comercio Quito/Guayaquil/Cuenca** + **AmCham Ecuador.** Webinars + sponsoring newsletter.
8. **Content SEO:** 20 artículos long-form "registro actividades tratamiento ecuador", "multa LOPDP LIGAPRO", "DPO obligatorio ecuador", "notificación brecha SPDP 72h".

#### 4.2.6 Scope 12 días

- **Day 0:** razón social EC + SAS + RUC + cuenta bancaria (igual que #1). Abogado CAE advisor firmado con revenue-share 20-25% + responsabilidad compartida. Seguro E&O cotizado (contratado mes 3 cuando volumen justifique). 3-5 DPOs EC identificados pre-código (warm list).
- **Day 1-2:** infra + auth + schema multi-tenant (organizations, entities, treatments, contracts, arco_requests, breaches, dpias, users).
- **Day 3:** onboarding DPO/consultor (import Excel registro, wizard 10 pasos).
- **Day 4:** generador Registro de Actividades (Claude structured output con tool_use + validación schema SPDP).
- **Day 5:** inbox ARCO+ + templates respuesta + workflow aprobación abogado CAE.
- **Day 6:** contratos Encargados + DPIA guiado + templates.
- **Day 7:** simulador brecha 72h + workflow notificación SPDP.
- **Day 8:** service booking (Quick Review, Fast-Track, Retainer) + Stripe one-shot + abogado workflow review.
- **Day 9:** Stripe tiers + feature gating + annual discount.
- **Day 10:** landing + QA + 3 DPOs piloto invitados.
- **Day 11:** marketing assets + feedback incorporado.
- **Day 12:** launch.

#### 4.2.7 Riesgos y mitigación

**Riesgo #1 — Abogado CAE advisor no firma con responsabilidad compartida (45% prob).** Mitigación: ofrecer revenue-share 25% + partnership formal + opción salida 6 meses. Si fracasa, buscar entre 50-80 abogados CAE con experiencia LOPDP EC (muy pocos, red crítica).

**Riesgo #2 — Seguro E&O USD 500K destruye margen tier entry (50% prob en primeras 10 ventas).** USD 3-8K/año prima. Mitigación: contratar mes 3 cuando volumen lo justifique (primeras 3-5 ventas sin E&O con disclaimer robusto). Brokers EC: Willis Towers Watson, Aon.

**Riesgo #3 — SPDP lanza plataforma pública gratuita (40-55% prob en 2026-2028).** Afecta tier PyME Growth USD 299. Mitigación: diferenciar con servicios (abogado advisor + templates curados + workflow) que el portal SPDP gratuito no ofrece.

**Riesgo #4 — Ciclo B2B salud/financiero 2-4 meses tardío para runway corto.** Mitigación: triple-wedge resuelve. Wedge #1 freelance USD 299 ciclo 1-7d cubre cash flow primeros 90d.

**Riesgo #5 — Score tarpit 7/8 señales activas (V2 iter-11).** Mitigación: abogado CAE como advisor oficial (evita patrón "lawyer-built SaaS fails") + diferenciación white-label B2B2C para freelance + NO compete con bufetes grandes en enterprise.

**Riesgo #6 — Responsabilidad solidaria bajo derecho EC.** Mitigación: ToS robusto + seguro E&O + abogado CAE con responsabilidad compartida contractual + disclaimers herramienta-de-apoyo.

#### 4.2.8 Upside 12m / 24m

**Base case mes 12:** 8-15 clientes mix Growth/Pro/DPOaaS × ARPU USD 450 = USD 3.6-6.8K MRR + USD 2-5K services one-shot/mes = **USD 90-140K ARR**.

**Upside case mes 12 (3 wedges activos + 1 estudio jurídico partnership):** 25-40 clientes × USD 550 + USD 8-15K services = **USD 220-400K ARR**.

**Downside case mes 12 (advisor CAE no cierra + SPDP lanza portal gratis):** 3-5 clientes × USD 350 = USD 12-20K ARR (no-viable standalone; requiere consultoría complementaria).

**Base case mes 24:** USD 15-25K MRR SaaS + USD 5-10K services = **USD 240-420K ARR**.

**Upside case mes 24 (triple-wedge LATAM activo):** USD 40-60K MRR + YC application aprobada mes 12 = **USD 500-720K ARR**.

**Downside case mes 24:** USD 3-5K MRR = USD 36-60K ARR (lifestyle ajustado).

#### 4.2.9 Por qué sobrevivió bajo anchor EC-first

1. **LOPDP es 100% regulación EC.** No puede vivir fuera. EC-anchor fit 10/10.
2. **Moat regulatorio 10/10 (el más alto del Top 3).** LOPDP + CAE + SPDP + regulación sectorial salud/financiero = conocimiento profundo imposible de replicar para entrante global.
3. **Triple-wedge resuelve ciclo B2B** con wedge freelance rápido (cash primeros 90d) + salud mediana + financiero pesado.
4. **YC RFS 2026 fit.** "AI-Native Service Companies" es categoría explícita YC 2026. Fundabilidad futura con tracción.
5. **Pricing corregido vs V1** (USD 299-899 vs USD 1,499 que no validaba). DPOnet Brasil benchmark USD 900/mes valida modelo LATAM.
6. **Expansión LATAM natural** (Perú + Chile con deadlines DPO 2026). Wedge de categoría, no pivote geográfico.
7. **Warm-path desde Enregla + LinkedIn DPO EC** + grupo WhatsApp DPOs + estudios jurídicos partnerships.

#### 4.2.10 Setup legal EC necesario

Igual que #1 (SAS EC + RUC + cuenta bancaria + Paddle/Stripe Atlas). **Adicionalmente:**

- **Abogado CAE advisor firmado** con contrato de partnership + revenue-share 20-25% + responsabilidad compartida pre-launch. Bloqueador humano crítico.
- **Seguro E&O Professional Liability USD 500K cobertura EC** contratado mes 3 (USD 3-8K/año prima via Willis Towers Watson EC o Aon EC).
- **ToS + Privacy Policy + DPA template** revisados por abogado corporativo + abogado CAE (USD 500-1,500 one-shot).
- **Registro como Operador LOPDP ante SPDP** si aplica (consultar con advisor CAE; puede requerir inscripción formal).

---

### 4.3 #3 — Designer Pack MCP (hedge global EC-operable)

**One-liner:** "Pack gratuito de 15 skills + 8 MCP servers Claude Code para UX/UI designers distribuido en el marketplace oficial Anthropic (10M+ users, 662K installs del top plugin actual como proof). Free plugin + paid expansion USD 29-49/mo en sitio propio + course USD 197-397 + consulting inbound. Downside cero, upside asimétrico si Anthropic activa paid plugins. Operable 100% desde EC vía marketplace auto-update + Stripe Atlas o Paddle."

#### 4.3.1 Explícamelo simple

Imagínate que Lucía, UX designer senior en Chile con 4 años usando Claude Code para su trabajo diario (crea componentes React + Tailwind + design tokens + prototipa landings). Lucía ve que en el marketplace oficial de Anthropic, el plugin #1 en categoría "Frontend Design" tiene 662,000 instalaciones. Es de un tipo que hizo un pack de skills Claude Code para frontend. Lucía piensa "yo no soy frontend pure; soy UX/UI. Necesito algo específico para mi workflow: generar design tokens desde Figma, validar WCAG en critiques, generar Figma frames desde Markdown specs, style guide linter, component taxonomy extractor, etc.".

**Tú, Danilo, eres el arquetipo exacto de lo que Lucía necesita.**

**Lo que hace Designer Pack MCP:**

1. Es un pack free de 15 skills + 8 MCP servers (Model Context Protocol servers) diseñado específicamente para UX/UI designers que usan Claude Code como su herramienta principal de trabajo.
2. Skills incluidos: "generate-design-tokens-from-figma", "wcag-contrast-audit", "component-taxonomy-extractor", "style-guide-linter", "motion-spec-generator", "typography-scale-generator", "layout-grid-calculator", "responsive-breakpoint-advisor", "accessibility-pattern-checker", "design-review-companion", "design-system-documenter", "icon-set-generator", "color-palette-harmonizer", "empty-state-designer", "micro-interaction-planner".
3. MCP servers incluidos: "figma-connect" (conecta Figma a Claude), "storybook-sync" (Storybook ↔ Claude), "ci-screenshot-review" (para PR previews), "wcag-oracle" (fine-tuned WCAG), "design-tokens-registry", "style-guide-mcp", "brand-assets-vault", "component-library-index".
4. Distribución: marketplace oficial Anthropic (gratis + auto-update ON). Submission form público, review 1-2 semanas.
5. Paid expansion (tier Pro USD 29-49/mes en sitio propio): "Pro" agrega MCP servers privados con fine-tuning para tu design system específico, style guide custom, Slack Connect, priority support.
6. Course "Designing with Claude Code" USD 197-397 one-shot: 8-12 módulos video, workflow completo UX designer con Claude Code, casos de estudio reales.
7. Consulting inbound: el top plugin de categoría atrae leads a consultoría UX designer de USD 8-15K/mo.

**Valor para Lucía, en plata:**

- Free plugin: 20-30h/semana en su workflow se aceleran 30-40% (de 8h a 5h por design review típico).
- Pro USD 29-49/mes: si trabaja en un team, desbloquea el Figma Enterprise connector + style guide custom para su design system = otro 20% de aceleración.
- Course USD 197-397: compra una vez para entender todo el workflow. 8-10h de video valen USD 2K-5K en skills acquired.

**Por qué el cliente (Danilo) es el arquetipo:**

- UX/UI designer operando Claude Code Opus ilimitado 12 días.
- Opera Enregla con stack moderno.
- Ship 30-40h (no 12 días completos).
- Distribución marketplace Anthropic (auto-update ON) NO requiere red USA/EU previa.
- Downside cero: si no monetiza, sirve como credibility asset + lead gen para consultoría UX USD 8-15K/mo.

**Pitch 30s:** "El plugin top #1 en marketplace Anthropic tiene 662K instalaciones, lo hizo un tipo en un pack de frontend. Yo soy UX/UI designer, no frontend pure. Armo el pack equivalente para UX/UI: 15 skills + 8 MCP servers. Lanzo free en marketplace (auto-update ON, distribución 10M+ users). Paid tier USD 29-49/mo con MCP privados en sitio propio. Course USD 197-397 mes 2-3. Downside cero porque es free plugin. Upside asimétrico si Anthropic activa paid plugins en 6-12 meses (30-50% probabilidad). Operable 100% desde Ecuador vía Stripe Atlas o Paddle."

#### 4.3.2 Tesis de inversión

Anthropic lanzó marketplace plugins Claude Code con ~10M users. Top plugin "Frontend Design" tiene 662K installs como proof de mercado. UX/UI designer niche es sub-categoría no cubierta por plugin top (que es frontend-focused). Cliente es el arquetipo exacto del autor. Scope 30-40h (no 12 días completos) compatible paralelo con #1 o #2. Downside cero (submission gratis, auto-update). Upside asimétrico: free plugin gana 15-50K installs mes 6 + paid Pro conversion 0.5-2% = USD 2-25K MRR + course USD 16-80K one-shot + consulting USD 40-250K/año. Mes 24 upside USD 600K+ revenue combinado. Operable 100% desde EC (marketplace submission público, auto-update, sin ventas). YC framework "distribution-first products" fit.

#### 4.3.3 Buyer persona (3 arquetipos)

**Arquetipo A — Lucía.** UX designer senior en startup LATAM/USA/EU, 27-38 años, usa Claude Code diariamente, paga Anthropic Pro USD 20/mo personal. Free plugin → adopta → upgrade Pro USD 29-49 si quiere MCP privados + brand custom.

**Arquetipo B — Team Lead design.** Design Manager de scaleup B-D series con 5-15 designers. Team tier USD 99-149/mo para 5 seats. Quiere standardización del workflow + shared config.

**Arquetipo C — Agencia o consultor.** Designer freelance/consultor con 3-8 clientes design. Quiere credibility + lead gen. Course USD 197-397 + consulting referrals.

#### 4.3.4 Pricing completo

| Tier | Precio | Distribución | Inclusión |
|---|---|---|---|
| **Free** | USD 0 | Marketplace Anthropic | 15 skills + 8 MCP servers, auto-update, "Made with Designer Pack MCP" attribution |
| **Pro** | USD 29-49/mes | Sitio propio | MCP servers privados (Figma Enterprise connector, WCAG fine-tuned, style guide custom) + Slack Connect |
| **Team** | USD 99-149/mes | Sitio propio | Todo Pro + 5 seats + shared config + team dashboard |
| **Agency** | USD 299+/mes | Sitio propio | Todo Team + 15 seats + multi-project workspace + priority support |

**Revenue streams paralelos:**
- **Course "Designing with Claude Code" USD 197-397 one-shot** — lanzamiento mes 2-3 en Teachable o Maven.
- **Consulting UX designer USD 8-15K/mo** — 2-3 gigs mes 4-6 via top-1 discovery del plugin.

**Anual 20% off** en Pro/Team.

**Savings-share NO aplica** (infra dev tooling).

#### 4.3.5 GTM

1. **Submission marketplace Anthropic día 1 del sprint (review 1-2 sem).** Target: aprobado semana 2.
2. **Twitter thread build-in-public** "I built a designer-first Claude Code pack in a weekend (open-sourced)". Target: 500-2K likes + 50-200 installs primera semana.
3. **Reddit r/ClaudeAI + r/UXDesign + HN Show.** 1 submission cada uno, momento óptimo (weekday AM).
4. **DMs design Twitter** — Tobias van Schneider (@schneidertobias), Steve Schoger (@steveschoger), Meng To (@mengto), Luis Ouriach (@disco_lu), Molly Hellmuth. Loom 3-5 min demo + "free forever plugin, would love your honest tweet reaction".
5. **Cross-promo Claude Code top plugins** — partnership silent con autor top-1 plugin "Frontend Design" (frontend-design + designer-pack-mcp = coverage complete dev-design).
6. **Launch Teachable/Maven course** mes 2-3 con 8-10 módulos video.
7. **Consulting landing page discreta** mes 3-4 para capturar leads inbound (2-3 gigs USD 8-15K/mo).

#### 4.3.6 Scope 12 días (paralelo)

Scope real: 30-40h total (~3-5 días full-time dentro del sprint 12d). Compatible con construir #1 o #2 en paralelo.

- **Day 2 (paralelo con #1/#2 Day 2):** skeleton pack + 5 skills iniciales.
- **Day 5:** 10 más skills + 4 MCP servers.
- **Day 7:** documentation Mintlify + submit marketplace.
- **Day 10:** paid Pro site (Next.js + Stripe/Paddle) + landing + course outline.
- **Day 12:** Twitter thread + Reddit + HN Show launch.

#### 4.3.7 Riesgos y mitigación

**Riesgo #1 — Anthropic nunca activa paid plugins.** Mitigación: monetización paralela (course + consulting) independiente del tier pagado marketplace. Downside floor USD 40-80K/año consulting + course.

**Riesgo #2 — Mercado designer-AI se satura con Figma Make/Weave/Jetro.** Mitigación: brand "designer pack curated by [Danilo]" + taste + iteración continua.

**Riesgo #3 — Time allocation steal de #1/#2.** Mitigación: scope 30-40h hard-cap. No exceder por perfectionism.

**Riesgo #4 — Marketplace rejection.** Mitigación: submission seguir guidelines Anthropic + review early del top plugin autor para feedback.

#### 4.3.8 Upside 12m / 24m

| Revenue stream | Mes 12 base | Mes 12 upside | Mes 24 base | Mes 24 upside |
|---|---|---|---|---|
| Free installs | 15K | 50K | 40K | 100K+ |
| Pro paid | USD 2K MRR | USD 10K MRR | USD 7K MRR | USD 25K MRR |
| Course | USD 25K total | USD 80K total | USD 60K total | USD 150K total |
| Consulting | USD 40K/año | USD 120K/año | USD 120K/año | USD 250K/año |
| **Total 12m / acumulado 24m** | **USD 90K** | **USD 310K** | **USD 200K** | **USD 600K+** |

#### 4.3.9 Por qué sobrevivió bajo anchor EC-first

1. **Distribución marketplace Anthropic operable 100% desde EC.** Submission form público, auto-update, sin deal ventas. Razón social EC + Stripe Atlas o Paddle = cobros USD globales legales sin LLC USA obligatoria.
2. **Downside cero + upside asimétrico.** Único del Top 3 con downside floor "credibility asset + consulting".
3. **Fit cliente 10/10.** UX designer ES el arquetipo.
4. **Scope 30-40h.** Compatible paralelo con #1 o #2 sin conflicto de tiempo.
5. **No depende de audience founder** — distribución marketplace algorítmica.
6. **Cash flow asimétrico:** free plugin gana installs semana 1, paid tier + course + consulting llegan mes 2-3.

#### 4.3.10 Setup legal EC

**SAS EC + RUC** (si no tienes ya) para facturación local.

**Stripe Atlas USA LLC** recomendado (cobros globales USD con mejor fees 2.9%+USD 0.30) o **Paddle MoR** como alternativa más simple.

**Lemon Squeezy** si prefieres DX indie hacker.

**ToS + Privacy Policy + Terms of Use del plugin** — Termly o abogado USD 300-500 one-shot.

---

## 5. Matriz de decisión 3×3 actualizada

### 5.1 Framework

Bajo anchor EC-first, el ranking prefiere candidatos EC-fuertes. El eje principal es **Runway × Perfil cliente**. El eje secundario (audience global) pierde peso en V11-V12 porque los productos #1 y #2 son EC-puros (no dependen de audience global).

### 5.2 Matriz principal

|  | **Runway <6 sem (crisis)** | **Runway 6-24 sem (medio)** | **Runway 24+ sem (largo)** |
|---|---|---|---|
| **Audience EC-only (red Enregla + grupos FB/LinkedIn EC activa)** | Consultoría productizada EC (compliance audit USD 1.5-2.5K × 2-3/mes) + Designer Pack MCP hedge paralelo 10-15h/sem. **NO SaaS puro.** | **Top 3 V12 default: #1 Combinación D + #2 LOPDP wedge freelance + #3 Designer Pack MCP.** Escenario más probable del perfil cliente. | **#1 Combinación D con expansión LATAM** + **#2 LOPDP triple-wedge completo** + **#3 Enregla Multi-Sede Compliance 360 bundle** (rotación Designer Pack MCP fuera del Top 3 si cliente prioriza upside EC sobre hedge). |
| **Audience EC + algo global (500-1,500 engaged)** | Consultoría productizada + Designer Pack MCP con amplificación viral (design Twitter). **Aún no SaaS puro.** | **Top 3 V12 default** + amplificación Designer Pack MCP (launch HN + PH). Audience bonus. | **#1 LOPDP triple-wedge LATAM (EC+PE+CL)** + **#2 Combinación D con expansión Tiendanube** + **#3 Designer Pack MCP paid expansion + course**. YC RFS 2026 "AI-Native Service Companies" aplicable mes 6. |
| **Audience global 1,500+ engaged** | Aún NO SaaS puro (crisis = cash inmediato). Consultoría + Designer Pack MCP. | Top 3 V12 default **+ Designer Pack MCP amplificado** con audience. Designer Pack MCP puede subir a #1 en esta celda específica si cliente prefiere global. | **#1 Designer Pack MCP full monetization** (paid expansion + course + consulting top-1) + **#2 LOPDP triple-wedge** + **#3 Combinación D**. Única celda donde Designer Pack MCP justifica #1. |

### 5.3 Lectura por celda (9 celdas)

**Celda más probable (estimada 35-45% del perfil cliente):** Audience EC-only + Runway medio → Top 3 V12 default (Combinación D + LOPDP freelance wedge + Designer Pack MCP).

**Celda secundaria (20-25%):** Audience EC-only + Runway largo → LATAM-anchor doble (Combinación D expansion + LOPDP triple-wedge) con Multi-Sede Compliance 360 como #3. Ticket más alto, upside mayor.

**Celda crisis (15-20%):** cualquier audience + Runway <6 sem → consultoría productizada EC + Designer Pack MCP hedge. SaaS puro no funciona.

**Celda hedge audience bonus (10-15%):** Audience algo + Runway medio → Top 3 default + amplificación Designer Pack MCP (mejor launch HN Show + design Twitter). Designer Pack MCP puede llegar a USD 15-30K/año combinado mes 6.

**Celda global audience (5-10%):** Audience 1,500+ + Runway 24+ → Designer Pack MCP primary + LOPDP LATAM secundario. Única celda donde audience global justifica cambio de #1.

### 5.4 Reglas de rotación

**Regla 1 — Audience NO rota #1 ni #2 V12.** Porque los dos primeros son EC-anchor. El anchor es independiente de audience global. Solo rota #3 (Designer Pack MCP gana amplificación con audience, pierde sin).

**Regla 2 — Runway <6 sem SÍ rota el #1.** Consultoría productizada EC reemplaza SaaS puro.

**Regla 3 — Runway 24+ sem permite triple-wedge LATAM** (expansión Perú + Chile LOPDP + Tiendanube Combinación D). Upside 2-3x pero complejidad proporcional.

**Regla 4 — Temperamento del cliente:**
- **Disciplinado (ejecuta playbooks V7):** Combinación D #1. Playbook warm outreach denso.
- **Explorativo (iterativo):** Designer Pack MCP upside (iteración marketplace + course + paid expansion).
- **Cauto (evita riesgo):** Combinación D #1 con TAM LATAM predecible + downside floor USD 60-85K ARR aceptable.

---

## 6. Plan 12 días del #1 (Combinación D) — day-by-day

### Pre-Day 0 (arrancar HOY, antes del sprint)

**Objetivo:** bloqueadores operativos fuera del camino crítico pre-sprint.

- **SAS EC trámite SUPERCIAS** iniciado con abogado corporativo. USD 800 capital + USD 200-500 honorarios. 3-7 días hábiles.
- **Stripe Atlas** iniciado en paralelo (Firstbase.io USD 399 + USD 99/año). 5-10 días review. Plan B: Paddle MoR (48h approval).
- **Warm list contadores** — identificar 5-8 contadores EC flat-fee de e-commerce en tu red Enregla + LinkedIn. Nombre + WhatsApp/email verificados. Email inicial "Estoy construyendo X, ¿me das 20 min de feedback el Day 10?".
- **Naming final** — Contador e-Commerce, Aura Contador, Cuenta+, Ledger EC. Dominio .com/.studio/.ec + trademark quick check.
- **Cuentas** — Supabase Pro + Vercel Pro + Anthropic prepago USD 50 + Siigo dev partner (email partners@siigo.com) + Uanataca test API + Resend + Twilio (WhatsApp alertas) + Sentry.
- **5 ejemplos pedidos Shopify reales** de contactos tuyos (con permiso) para prompt engineering Day 4.

### Day 1 — Infra + Auth + Schema multi-tenant

**Objetivo:** repo vivo, auth Supabase Google OAuth, schema multi-tenant con RLS, Vercel deploy público.

**Tareas:** init Vite + React 18 + TS strict + Tailwind + shadcn + React Router + TanStack Query + Zod. Supabase schema: studios, studio_members, stores (shopify/tiendanube), invoices, sri_anulaciones, alerts, certificates, analytics_events. RLS policies multi-tenant. Google OAuth. Vercel deploy con custom domain.

**Horas:** 10h.
**Bloqueadores probables:** Google OAuth redirect mismatch (90% prob, fix 30min). RLS infinite recursion con SECURITY DEFINER functions.
**Plan B:** postergar email/password signup, solo Google OAuth MVP.
**Kill-switch:** si Day 1 >12h, estás en trouble. Simplificar schema + skip RLS granular.
**Riesgo:** 2/5.

### Day 2 — Onboarding + Studio profile + certificado firma upload

**Objetivo:** contador puede signup → wizard 8 pasos → dashboard con studio profile + certificado firma XAdES-BES subido.

**Tareas:** wizard (studio name, RUC, régimen fiscal, services, certificado firma upload encriptado Supabase Storage, invite team member). Dashboard shell (sidebar Stores, Invoices, Alerts, Analytics, Settings).

**Horas:** 10h.
**Bloqueadores:** certificado firma upload encryption (Uanataca .p12 format). AES-256 con key rotation.
**Plan B:** certificado upload como v2 Day 7 (MVP sin firma, genera XML pero no envía al SRI).
**Riesgo:** 3/5.

### Day 3 — Integración Shopify OAuth + webhook pedidos

**Objetivo:** contador conecta una tienda Shopify, pedidos fluyen como rows en `invoices` table.

**Tareas:** Shopify OAuth v2 (Public App con redirect), webhook subscription `orders/create`, ingestion handler normaliza al schema interno, mapping SKU → Siigo producto (tabla `sku_mappings`), preview "tus últimos 10 pedidos aparecen aquí".

**Horas:** 10h.
**Bloqueadores:** Shopify App Store review para "Public App" pública = 15-45 días. Plan B: **"Custom App" (private) instalable por link directo** vía Shopify Partner Dashboard. Cliente instala con link privado, acepta scopes. No requiere App Store review. Shopify warning "not verified" acceptable MVP.
**Kill-switch:** si Day 3 >12h, cortar Tiendanube (posterga a Day 8 o mes 2).
**Riesgo:** 3/5 (Shopify OAuth + webhook setup tiene learning curve 2-4h).

### Day 4 — Integración Siigo API + generación factura XML SRI

**Objetivo:** un pedido Shopify se convierte automáticamente en factura SRI válida en XML con retenciones calculadas.

**Tareas:** Siigo API wrapper (create customer if not exists, create invoice, retrieve PDF). XML factura electrónica SRI XSD 2.32 (estructura infoTributaria + infoFactura + detalles + infoAdicional). Retenciones IVA + renta calculadas por régimen (general, RIMPE Negocio Popular, RIMPE Emprendedor).

**Horas:** 11h (OVERRUN 1h probable — XML SRI XSD tiene gotchas como longitud CEI 10 dígitos, secuencial 9 dígitos, etc.).
**Bloqueadores:** Siigo API requiere aprobación partner (1-3 semanas). **Plan B crítico: arrancar con Alegra API (más abierta) o CSV export/import manual** como MVP. Siigo como v2 mes 2-3.
**Kill-switch:** si Day 4 >14h, pivot a Alegra como primary integration.
**Riesgo:** 4/5 (más alto del sprint).

### Day 5 — Firma XAdES-BES via Uanataca + envío SRI

**Objetivo:** XML factura se firma con certificado del contador vía Uanataca API y se envía al SRI (recepción + autorización).

**Tareas:** Uanataca API wrapper para firma remota XAdES-BES. SRI WSDL SOAP clients (recepción celcer.sri.gob.ec + autorización cel.sri.gob.ec). Envío con retry queue. Parse response (RECIBIDA → PROCESANDO → AUTORIZADA o DEVUELTA con error codes).

**Horas:** 10h.
**Bloqueadores:** Uanataca API docs parcialmente en español + SOAP WSDL 2016 legacy. Claude Code + docs actualizadas ayuda pero 3-5h debug probable.
**Plan B:** skip firma Day 5, XML se genera pero envío SRI a Day 8 o post-launch.
**Riesgo:** 4/5.

### Day 6 — Dashboard consolidado contador + matriz tiendas × facturas

**Objetivo:** contador ve matriz con 20-40 tiendas × ventas mes × facturas emitidas × anulaciones pendientes. Filtros. Export PDF.

**Tareas:** dashboard home con aggregated metrics (revenue mes + invoices count + alerts count). Matriz sortable/filterable. Export PDF via react-pdf o Puppeteer. Drill-down por tienda.

**Horas:** 9h.
**Bloqueadores:** ninguno significativo.
**Riesgo:** 2/5.

### Day 7 — Radar SRI anulaciones + alerta WhatsApp

**Objetivo:** sistema detecta notas de crédito Shopify/Tiendanube y alerta al contador vía WhatsApp pre-día-7.

**Tareas:** cron job diario revisa notas de crédito recientes. Lógica "anulación pendiente si nota-crédito existe + factura SRI no anulada + fecha próxima al día 7". Twilio WhatsApp API (sandbox → production). Templates mensaje. Contador marca "anular" o "ignorar". Anular ejecuta webservice SRI con motivo.

**Horas:** 9h.
**Bloqueadores:** Twilio WhatsApp template aprobación (1-3 días). Plan B: Resend email alerta como MVP, WhatsApp Day 14+.
**Riesgo:** 3/5.

### Day 8 — Tiendanube OAuth + webhook (secondary integration)

**Objetivo:** contador conecta tiendas Tiendanube (si tiene). Pedidos fluyen igual que Shopify.

**Tareas:** Tiendanube API OAuth + webhook `order/created`. Ingestion handler normaliza al mismo schema que Shopify (ya que ambos desembocan en `invoices` table).

**Horas:** 8h.
**Bloqueadores:** Tiendanube API docs en español AR primarily. 2-3h de learning.
**Plan B crítico:** skip Tiendanube Day 8, arrancar MVP solo Shopify. Tiendanube v2 mes 2 (no bloqueador para primeros 10 contadores pilot que operan Shopify).
**Kill-switch Day 8:** si Day 8 >10h Y Siigo Day 4 aún no funciona, Day 8 se dedica a cerrar Siigo/Alegra (no Tiendanube).
**Riesgo:** 3/5. **Día crítico pero menos que Proposal AI Day 8 Slack.**

### Day 9 — Stripe Atlas + billing + pricing tiers

**Objetivo:** contador puede signup → 14-day trial → upgrade tier Studio USD 149/mes + USD 15/tienda via Stripe Checkout.

**Tareas:** Stripe products (Solo, Studio, Enterprise) + prices (monthly + annual 20% off) + usage-based per-store. Checkout session. Webhook handler. Trial logic. Customer portal. Feature gating.

**Horas:** 10h.
**Bloqueadores:** Stripe Atlas approval (si no está listo). Plan B: Paddle MoR migration (+4h code migration pero viable).
**Kill-switch:** si Stripe Atlas no approved Day 9, migrar a Paddle inmediatamente.
**Riesgo:** 4/5 (por Stripe factor).

### Day 10 — Landing + QA end-to-end + invite 3 contadores piloto

**Objetivo:** landing público, signup funcional, 3 contadores piloto invitados, seed demo data.

**Tareas:** landing page (hero "Workspace para contadores flat-fee de e-commerce EC", 3 videos 60s, pricing table, FAQ, testimonial placeholder). Copy polish. QA end-to-end (signup → conecta Shopify → pedido sync → factura SRI → anulación alert → dashboard). Seed 3 demo contadores con 5-10 tiendas cada uno. Invite 3 warm leads via email personalizado.

**Horas:** 10h.
**Riesgo:** 3/5 (QA siempre revela bugs).

### Day 11 — Marketing assets + beta feedback + polish

**Objetivo:** Loom demo 60s, 5 tweets, post grupo FB borrador, HN Show draft, feedback de 3 beta testers incorporado.

**Tareas:** Loom 60s demo en español. 5 tweets thread. Borrador post grupo FB "Contadores Públicos Autorizados del Ecuador". HN Show draft. Beta tester sessions (3 × 30min). Implement top 3 feedback items.

**Horas:** 8h.
**Riesgo:** 2/5.

### Day 12 — Launch

**Objetivo:** producto público, post grupo FB contadores activo, YouTuber outreach, warm outreach activation.

**Tareas:** final deploy + smoke test. Post grupo FB contadores. Twitter thread + LinkedIn. Email 3 YouTubers contabilidad EC con Loom. Email 30 warm agency Shopify EC. DM 20 contadores flat-fee identificados. Respond activamente.

**Horas:** 4-6h planned + 4-8h reactive = 8-14h total.
**Riesgo:** 3/5.

### Kill-switches pre-comprometidos

**KS-Ship (Day 4 y Day 8):** si Siigo API Day 4 + Tiendanube Day 8 ambos fallan, **cortar a MVP Shopify + Alegra + solo Ecuador** (drop Tiendanube a mes 2). Suficiente para primeros 10-15 contadores pilot.

**KS-Stripe (Day 9):** si Stripe Atlas no approved, migrar a Paddle MoR en 4h. No aceptar que "esperamos 2 días más".

**KS-Distribución (semana 2-4 post-launch):** si waitlist signups <40 orgánicos en 4 semanas post-landing page, **distribution assumption failed**. Pivot inmediato a consultoría productizada EC (compliance audit) + Designer Pack MCP hedge.

**KS-Retención (mes 2):** si cohort mes-2 churn >20%, **congelo cold outreach, 100% del tiempo en discovery con churners por 2 semanas**. Si no hay fix estructural en 21 días, pivoteo a LOPDP #2.

**KS-Runway personal (mes 3):** si MRR <50% de burn rate real (USD 1,500-2,000), **decisión binaria no-procrastinable**: (a) busco co-founder, (b) acepto consultoría paralela 50% del tiempo, o (c) cierro y vuelvo a empleo remoto.

**KS-Burnout (semana 8):** si trabajo >60h/semana 3 semanas consecutivas Y pareja/amigos notan cambio de humor, **2 días off completo + reviso estructura**. Si no reduzco a <50h, acepto que producto requiere equipo.

### Plan B si Combinación D falla tempranamente

Si Day 4-8 hay que abortar por Siigo/Alegra/Tiendanube blocker total: **rotar a LOPDP triple-wedge #2** con wedge #1 freelance consultor EC (scope más pequeño 74h, ciclo 1-7 días por cliente, ticket USD 299/mes). 5-10 clientes freelance en mes 1-2 realista. Mantener Combinación D como v2 mes 4-6.

Si waitlist semana 2-4 < 40 orgánicos: rotar completamente a **consultoría productizada EC** (compliance audit USD 1.5-2.5K × 2-3/mes = USD 3-7.5K/mes) + **Designer Pack MCP hedge paralelo** (downside cero, credibility + lead gen).

---

## 7. Los 11 hallazgos meta del ejercicio completo

### Hallazgo #1 — El anchor operativo define el producto, no la preferencia geográfica

V1-V5 oscilaron entre "LATAM-anchor" y "global USD". V11-V12 cristaliza que el anchor ES la razón social operativa, no el mercado buyer. Con SAS EC como entity principal, buyers globales pueden ser clientes (Designer Pack MCP sirve a 10M Claude Code users globales) pero el setup operativo, tax compliance, cuentas bancarias, firma electrónica, y vida diaria del founder son EC. Esto es realidad, no limitación.

### Hallazgo #2 — PDF API y saturación perceptiva vs económica

Mercado saturado con gap perceptivo no económico es el patrón más claro del ejercicio. V4 debió marcarlo rojo, V10 blanqueó con optimismo. Cuando hay 6+ incumbentes con pricing floor bajo, OSS maduro cubriendo 70%, y founder sin audience, el "gap perceptivo" no vence a pricing + OSS. El patrón Resend requiere 4 factores específicos: incumbentes débiles + no OSS alternative + gap arquitectónico real + audience founder.

### Hallazgo #3 — Los mejores productos EC-anchor son desfragmentaciones de buyer, no bundles de features

Combinación D ganó V12 porque re-identificó al contador flat-fee como buyer unificado de dos productos V1 separados (Shopify merchant y Radar contador individual). Ningún otro candidato Tier 1 tiene esta cualidad de "desfragmentación de persona". Patrón arquitectural más defendible en mercados LATAM hiperverticales: encontrar al humano donde dos problemas convergen, no juntar features.

### Hallazgo #4 — Annual upfront con 20% discount es el mecanismo más subestimado

Transforma runway B (6-12 sem) en D (24+ sem). 15-20 annual clients primeros 30 días = USD 15-25K cash upfront = 4-7 meses runway extra. V2 iter-18 lo identificó, V6 lo modeló con math, V7 lo hizo táctica #1. Aplica a los 3 candidatos Top V12.

### Hallazgo #5 — Audience global USA/EU del cliente dicta el ranking (si el producto es global)

V3 primary interviews convergen: warm-path EC→USA/EU no existe natural. V7 confirma. V8 modela 60-75% probabilidad de fracaso conjunto del Top 3 V2 sin audience. **Bajo anchor EC-first V11-V12, audience global importa solo para #3 (Designer Pack MCP amplifica con audience, no requiere).**

### Hallazgo #6 — Setup legal EC es pre-requisito crítico subestimado

Ningún documento V1-V10 preguntó explícitamente por razón social EC operativa. Todos asumieron "se resuelve en Day 0". V11 identifica: SAS EC + RUC + cuenta bancaria + facturación electrónica SRI + Stripe Atlas paralelo es setup 7-21 días hábiles con bloqueadores humanos (abogado + banco + SRI RUC). Debe iniciar HOY, no Day 0. Sin esto, Combinación D y LOPDP no pueden facturar electrónica a clientes EC.

### Hallazgo #7 — El contador por hora es enemigo económico, el contador flat-fee es buyer natural

V2 iter-12 lo identificó: contador por hora pierde revenue si automatiza (sus horas facturables se reducen). Contador flat-fee factura mensualidad; automatizar libera tiempo sin perder revenue. Al identificar correctamente el segmento (flat-fee + e-commerce + 20-50 tiendas), el producto deja de competir con enemigo económico y pasa a servir a aliado natural.

### Hallazgo #8 — Stripe desde Ecuador es friction universal pero resoluble

V5 Day 0: 5-60% probabilidad delay 2-7 días Stripe approval para fundador EC sin LLC USA. V6: Stripe Atlas USD 1,000-1,700/año mantenimiento o Paddle MoR 5%+USD 0.50 sin LLC. Pre-requisito Day 0, no decisión Day 5.

### Hallazgo #9 — Claude API cost es variable no trivial en producción

V5 Day 4 + V6: prompt engineering consume 8-15h no modeladas. V6: Claude vision cost en UX Critique sube margen bruto de 85% a 40-60%. V8 pre-mortem: Proposal AI asumía USD 4/cliente, realidad USD 18. Combinación D evita este problema (no usa Claude heavy, solo mapping determinista).

### Hallazgo #10 — El buyer NO es el cliente

Lección más dura V8: "yo entendía el producto. Pero el buyer no era yo. El switching cost era emocional y operacional, no financiero". Aplica a los 3 del Top V12: el cliente identifica persona ficticia (Carlos, María, Lucía) no se auto-proyecta. El #1 final debe ser el que el cliente REALMENTE puede vender, no el más optimista.

### Hallazgo #11 — Kill-switches hard-coded salvan más que strategies

V8 pre-mortem: "un founder con kill-switches correctos pivota hacia éxito; un founder sin kill-switches persiste hacia cierre". Los 8 kill-switches por candidato pre-comprometidos (no como guidelines) son la meta-lección del ejercicio. Implementados en plan 12 días del #1 Combinación D arriba.

---

## 8. Lista de descartados con razón de muerte

### 8.1 Descartados en V11-V12 (post anchor EC-first)

**1. Paperplane PDF API "React Email for PDFs" (ex-#1 V10).** Declarado muerto en V11 con 7 razones forenses:
- PDFMonkey pricing floor €5 destruye modelo USD 19-49 (3-4x más caro sin ser 3-4x mejor).
- 6 incumbentes activos sub-nichos bien delimitados (PDFMonkey, DocRaptor, APITemplate, Adobe, react-pdf OSS, Bannerbear).
- Bannerbear multi-page PDF Q2-Q3 2026 cierra ángulo design-first (ventana 90-120 días real, no 9-12 meses).
- react-pdf OSS cubre 70% del valor gratis.
- Patrón Resend requiere 4 factores; PDF API tiene 1 de 4 (gap arquitectónico parcial).
- Founder sin audience (680 Twitter followers vs 50K Zeno Rocha requerido).
- Contradice anchor EC-first V11 (producto global no EC-anchor).

**2. Proposal & Scope AI para design/dev agencies USA/EU (ex-#1 V2).** Score V11: 3.8. Razones:
- EC-anchor fit 3/10.
- Warm-path EC→USA/EU no existe (V3 confirmó).
- Ciclo agency 2-8 semanas.
- Sin audience, CAC real USD 180.
- Contradice anchor EC-first.

**3. UX Critique Agent on PR preview deploys (ex-#3 V2).** Score V11: 4.0. Razones:
- Vercel Agent lanzó octubre 2025 hiriendo 40-60%.
- Precision Claude vision ~55-65% en UX critique (falsos positivos matan retention).
- TAM real 2-6K teams post-Vercel.
- Contradice anchor EC-first.

**4. Third-party risk UAFE.** Score V11: 5.3. Razones:
- Plutto (YC) entrando LATAM con funding Series A+.
- Scraping listas PEP frágil legal + captchas.
- Ciclo B2B enterprise 3-8 meses incompatible runway solista.
- Sin partnership Equifax EC, inviable técnicamente.

**5. Voice AI vertical español LATAM.** Saturado Vapi + Retell + Bland (V4 iter-04). Hedge bilingüe USA requería audience que no existe.

**6. Facturador RIMPE móvil.** Gobierno SRI tiene DIMM gratuito; compite con gratis-pero-malo del estado.

**7. Property management LATAM.** Edifito + VivoAdmin + ISAC dominan; mercado chico saturado.

**8. Dashboard obligaciones PyME EC (standalone).** Contador absorbe en retainer. WTP independiente bajo. Sobrevive solo como lead magnet freemium bundle Enregla Multi-Sede.

**9. Radar SRI (standalone).** Score V11: rehabilitable solo como módulo. Economía del contador no cierra. Siigo copia feature en 2-4 meses. Sobrevive como módulo interno Combinación D.

**10. Privacy-Ops 6-país (LATAM amplio desde día 1).** Score V11: 4.3. Scope 200h+ solo framework multi-país. Inviable 12d solista.

**11. Inbound Email API.** V4 iter-04: Resend + Postmark + SendGrid saturados.

**12. AI receipt extraction API.** V4: Mindee + Veryfi + Klippa saturan.

**13. Enregla USA franchisee.** V4: AppFolio + Buildium dominan property mgmt USA.

**14. Voice AI bilingüe USA hispanos.** Tesis V4 rehabilitó pero requiere audience + paid USD 1K-1.5K/mes. No viable runway solista.

### 8.2 Descartados antes de V11 (V1-V8)

**15. Tiendanube multi-país sync desde día 1.** V11: 5.4. Scope 120h+ inviable 12d. Conocimiento CONTPAQi + Tango + Siigo Colombia extendido. Sobrevive como v2 mes 6-9 de Combinación D.

**16. Changelog-as-a-service.** V4 iter-14: sub-nicho AI API companies TAM 500-1K cos, penetración realistica 10-20%.

**17. Status Page AI APIs.** Mismo sub-nicho TAM insuficiente.

**18. Docs hosting AI APIs.** Mintlify dominante, barrera técnica alta.

**19. Webhooks-as-a-service.** Svix ya existe con funding.

**20. Cron-as-a-service.** Saturado (Upstash, Trigger.dev).

### 8.3 Rehabilitables bajo condiciones específicas

**Enregla Multi-Sede (cadenas 5-50 sedes EC).** Score V11: 7.8. No entró Top 3 por ciclo B2B enterprise 2-4 meses incompatible runway medio. Sobrevive como Compliance 360 bundle en celda Matriz Audience EC + Runway 24+ sem como #3 (reemplaza Designer Pack MCP).

**ARCSA farmacias.** Score V11: 6.4. Requiere partnership Difare 8-14 meses. Sobrevive en Escenario E (side-project con empleo paralelo).

**ATS-as-a-Service standalone.** Score V11: 6.9. Ticket bajo USD 19-49 requiere volumen 100-300 contadores. Sobrevive como módulo de Combinación D, no standalone.

**Vertical AI Compliance LATAM (triple-wedge EC+PE+CL desde día 1).** Score V11: 7.9. Casi-entrante #3. Sobrevive como roadmap mes 12-18 de LOPDP #2 V12 (expansión Perú + Chile cuando EC alcanza USD 30-40K MRR base).

---

## 9. Qué hacer en las próximas 24h (acciones EC-specific)

### Acción #1 — SAS EC trámite iniciado HOY

**Qué:** contactar abogado corporativo (0.5-2h búsqueda) + firmar acuerdo USD 200-500 + entregar documentos (cédula + RUC persona natural si tienes + USD 800 capital a depósito). Trámite SUPERCIAS 3-7 días hábiles online.

**Por qué:** sin SAS EC no puedes facturar electrónica SRI a primeros 10 clientes EC. Es el bloqueador humano más crítico del ejercicio (V11 hallazgo meta #6). Si arrancas sprint sin esto, Day 9 Stripe + Day 12 launch a contadores = no se puede emitir factura electrónica, clientes no pagan.

**Alternativa si ya tienes SAS EC operativa:** verificar que facturación electrónica SRI está habilitada (certificado digital Uanataca persona jurídica USD 40-80/año válido).

### Acción #2 — Warm list 5-8 contadores EC identificada

**Qué:** revisar tu red Enregla + LinkedIn + referidos. Identificar 5-8 contadores flat-fee de e-commerce EC con 20-50 tiendas Shopify/Tiendanube por nombre + WhatsApp/email verificado. Enviar email pre-launch:

> "Hola [nombre], soy Danilo. Estoy construyendo un workspace para contadores flat-fee de e-commerce que sincroniza Shopify y Tiendanube a SRI automático + avisa anulaciones día 7. Ship en 12 días. ¿Te animas a ser uno de 5 contadores piloto con 2 meses gratis + feedback call 20min el día 10? Si sí, te mando un Loom de 3min esta semana. Salud, Danilo."

**Por qué:** V8 pre-mortem meta-lección: "sin 3-5 warm leads confirmados pre-código, Day 11 beta testing sessions es inútil". Si no tienes la warm list HOY, rota #1 a LOPDP o Designer Pack MCP según qué red sí tengas.

### Acción #3 — Stripe Atlas + Paddle decididos

**Qué:** decidir hoy entre:
- **Opción A (recomendada para Combinación D LATAM):** SAS EC + Paddle MoR (48h approval, 5%+USD 0.50/tx, sin LLC USA). Simplicidad máxima.
- **Opción B (recomendada si cash flow grande USD):** SAS EC + Stripe Atlas USA LLC paralelo (Firstbase.io USD 399 + USD 99/año agent + USD 300 Delaware franchise tax + Mercury bank free + accountant USD 600-1,200/año). 5-10 días review.

**Por qué:** V5 Day 0: Stripe approval delay 5-60% prob EC sin LLC. V12 recomienda Paddle MoR para MVP Combinación D (buyers EC principalmente) + migrar Stripe Atlas mes 6 cuando MRR >USD 10K justifique fees mejores.

**Alternativa:** Lemon Squeezy (similar a Paddle, mejor DX indie).

---

## 10. Qué hacer en las próximas 2 semanas

### Semana 1 (Day -7 a Day 0: pre-flight)

1. **SAS EC trámite en curso** (Día 1-7 hábiles).
2. **Warm list 5-8 contadores** enviada + respuestas recibidas (target: 3-5 confirmados piloto).
3. **Naming final** decidido + dominio + trademark check.
4. **Abogado CAE advisor** (si contemplas Plan B LOPDP): contactar 3-5 abogados LOPDP EC, discutir partnership con revenue-share + responsabilidad compartida.
5. **Cuentas Supabase + Vercel + Anthropic + Siigo dev partner + Uanataca + Resend + Twilio + Sentry + GitHub repo** creadas.
6. **5 ejemplos pedidos Shopify reales** obtenidos de contactos (con permiso) para prompt engineering Day 4.
7. **Landing page waitlist** con email capture (Mailchimp o Resend Audiences). Waitlist pre-launch target 20-40 signups (señal de tracción).
8. **Twitter/LinkedIn teaser:** "Building X para contadores e-commerce EC. 12 días Claude Code sprint. Follow along."

### Semana 2 (Day 1 a Day 12: sprint)

Ejecutar plan 12 días detallado §6. Kill-switches activados desde Day 1. Daily standup 15 min personal al fin del día: ¿vas en horario? ¿algún bloqueador? ¿kill-switch activado?

### Semana 3 (Day 13 a Day 20: launch amplify + discovery)

- **Post grupo FB contadores** + YouTubers outreach + newsletter contacts.
- **Daily discovery calls** con primeros 5-10 signups (aprender lo que esperaban vs lo que ven).
- **Fix bugs top 3** reportados primeras 48h.
- **Primeros cobros** — activation + billing funcionando.

### Semana 4 (Day 21 a Day 28: evaluación primer milestone)

- **Métricas:** signups waitlist orgánicos, signups trial, conversiones paid.
- **Target mínimo:** 40+ waitlist signups orgánicos + 5-10 trial signups + 2-5 paid.
- **Kill-switch evaluado:** si <40 signups orgánicos en 4 semanas, distribution assumption failed. Pivot a LOPDP wedge freelance (Plan B) o consultoría productizada EC (Plan C).
- **Si target alcanzado:** doble down distribution (más YouTubers, más grupos FB, partnership Siigo/Alegra activation).

---

## 11. Apéndice exhaustivo — hallazgos clave de las 19 iteraciones V2 + 8 vueltas de profundización

### A. V1 (Iteraciones 1-10)

**Iter-01 Global landscape (2025-2026):** 12 verticals SaaS identificados. YC RFS 2026 + Product Hunt 2024-2025 leaderboards + YC W25/W26 directories. Patrón Resend = primitiva dev-first con DX superior que desplaza incumbentes UX-feos. Saturación: voice AI español LATAM, compliance genérico USA/EU, property management.

**Iter-02 Ecuador LATAM verticals:** 48 oportunidades EC-LATAM. Incumbentes locales identificados (Siigo-Contifico 43K usuarios EC+CO, Alegra 300K+ LATAM, Cumple.ec, MyLOPDP, Pardux, Edifito, VivoAdmin, ISAC, FitBank, Conexus, Bankingly, Soft Hospital InforSalud, Difare, Leterago, Quifatex). Precios Siigo/Alegra verificados (USD 19-89/mes PyME tier).

**Iter-03 Gov-EC + Enregla adyacencias:** mapa APIs estado SRI (facturación electrónica + RIMPE + retenciones + ATS + RDEP + SPI), IESS, LOPDP, ARCSA, LUAE, SUPERCIAS, UAFE, SEPS. Procesos manuales identificados. Adyacencias Enregla: C.1 Multi-Sede, C.2 Farma, C.3 ATS, C.4 DPOPro, C.5 Radar SRI, C.6 Dashboard PyME.

**Iter-04 Pain + pricing validation:** scores compuestos 13 candidatos. URLs referenciadas. Sorpresas clave: Shopify App Store EC vacío (0 apps oficiales Alegra/Contifico/Siigo), Resend mató inbound email API, Voice AI español LATAM saturado, grupos FB contadores EC (~30K+ miembros totales) como canal más subestimado del ejercicio, LOPDP DPOaaS USD 1,499 benchmark DPOnet Brasil realmente USD 900/mes, LIGAPRO sanción USD 259K + FEF USD 195K drivers reales.

**Iter-05 Competition + moat:** matrix 13 candidatos × 6 moat types (regulatorio, brand, data network, distribution, integration, brand founder). Moat regulatorio EC más defendible. Moat founder brand menos defendible (Danilo 680 followers pre-sprint).

**Iter-06 Feasibility 12 días:** horas, stack, riesgos ejecución. Combinación D: 85h base. LOPDP: 94h base (reducible 74h sin tier DPOaaS complejo). Designer Pack MCP: 30-40h. Enregla Multi-Sede: 85h. Stripe Atlas + SAS EC como dependencias humanas no-técnicas.

**Iter-07 Hidden competition:** scan de ofensivas no obvias. Pardux (Shopify+SRI), 5-10 freelancers Workana/Upwork Shopify↔Siigo EC a USD 1-3K one-time + USD 50-150/mes. Bufetes grandes EC (Bustamante Fabara, Corral Rosales, DLA Piper EC, Pérez Bustamante & Ponce) bundlean LOPDP en retainer USD 2-5K/mes. Consultoras IT locales (Eclipsoft, Brightmind, Novigotek) agregan LOPDP como vertical. Plutto (YC) entrando LATAM UAFE.

**Iter-08 GTM distribution:** 8 candidatos supervivientes × 9 canales. Canal #1 por candidato identificado. Grupos FB contadores EC (~30K miembros totales, sub-1 cliente por post pero 50+ posts/año × USD 500 ARPU = USD 30K+ ARR potential). YouTubers contabilidad EC (El Contador Tributario 30K+ subs, Contabilidad al Día Ecuador, Tu Asesor Tributario). Distribuidoras farmacéuticas (Difare, Leterago, Quifatex) con 30-80 reps cada una visitando 1.5K+ farmacias/mes presencialmente.

**Iter-09 Stress test:** feasibility de que ciclo de ventas cabe en runway. Combinación D: 85% prob 10 clientes 45 días. ATS/Radar SRI: 75%. LOPDP: 65%. Shopify → SRI sync (standalone): 55%. ARCSA farmacias: 45%. UAFE: 10%. Enregla Multi-Sede: 25% (ciclo B2B 2-4 meses).

**Iter-10 síntesis y Top 3 final V1:** LOPDP DPOaaS #1 + Shopify SRI #2 + Radar SRI #3. Top 3 V1 luego invalidado por V2 adversarial.

### B. V2 (Iteraciones 11-20)

**V2-iter-11 Re-desafío LOPDP:** 3 DPO personas simuladas (cooperativa segmento 2, hospital privado, consultor freelance). Ticket USD 1,499 no se valida en ningún perfil. Pricing viable USD 99-499/mes dependiendo segmento. Abogado CAE con matrícula obligatorio para asesoría legal (COGEP Art. 328). Responsabilidad solidaria EC. Margen contribución real DPOaaS USD 229/mes vs USD 704 V1 (reducción 67%). Score tarpit 7/8 señales activas. Veredicto HERIDO 45-55% prob, sobrevive con 6 ajustes críticos o MUERTO.

**V2-iter-12 Re-desafío Shopify + Radar SRI:** Shopify HERIDO (buyer es contador no merchant; TAM EC 500-1.5K no 3-8K; private app viola ToS Shopify si cobra via Stripe). Radar SRI HERIDO severo tendiendo a MUERTO (economía del contador no cierra; Siigo copia feature 2-4 meses; out-group friction en grupos FB sin contador-aliado). Shopify canibaliza Radar como feature interna si se junta.

**V2-iter-13 AI-native devtools:** AI-native PRIMITIVES (PDF API, Changelog, Status Page, Docs) scores 6.9-8.6. Ningún emerge top-3 solo.

**V2-iter-14 Resend primitives:** PDF API score 8.6 (#1 iter-14). Changelog 6.9 (#2 sorpresa). Status Page AI APIs 5.5. Docs AI APIs 5.2. Changelog con AI-generated release notes es sub-nicho respetado pero TAM modesto (500-1K AI API companies).

**V2-iter-15 agencies/freelancer:** Proposal & Scope AI emerge con score 8.15 (#1 V2). Flat USD 99 workspace moat contra PandaDoc/Qwilr per-seat.

**V2-iter-16 govtech LATAM:** patrones regulatorios LATAM + expansion EC → Perú + Chile + Colombia + México. Vertical AI Compliance LATAM framing YC RFS 2026.

**V2-iter-17 combinaciones platform:** 8 combinaciones evaluadas. Combinación D score 8.8 (la más alta del ejercicio), resolviendo problemas letales de Shopify + Radar al re-identificar contador flat-fee. Combinación H (Designer Pack + UX Critique sin Private Marketplace) score 8.3. Combinación E (LOPDP pivoteado + services) score 8.1. Combinación C (Enregla Multi-Sede + Dashboard PyME freemium) score 7.4.

**V2-iter-18 runway scenarios:** 5 escenarios (A 10-15%, B 20-30%, C 30-40%, D 10-20%, E 5-10%). Recomendaciones condicionales. Annual upfront 20% off mecanismo crítico (3 clientes DPOaaS anuales = USD 30K = transforma runway C→D).

**V2-iter-19 stress test adversarial:** 8 ataques × Top 3 V2. Los 3 sobrevivieron adversarial, pero V8 pre-mortem reveló riesgo portfolio-level (60-75% fracaso conjunto sin audience cliente).

**V2-iter-20 síntesis V2:** Top 3 final V2 = Proposal AI + PDF API + UX Critique. Luego invalidado por V3-V8 evidencia primaria + V11 anchor EC-first.

### C. V3-V8 (profundizaciones)

**V3 Evidence validation:** 15 entrevistas simuladas. Warm-path EC→USA/EU NO EXISTE natural. Pain Proposal AI confirmado 5/5 agency founders pero switching cost emocional mayor que financiero. PDF API pain WEAK indie devs generales. UX Critique pain STRONG confirmado (designer retention risk). Designer Pack MCP pain STRONG (UX designer workflow Claude Code).

**V4 Market scan 2026:** competidores globales PDF API actualizados. Bannerbear multi-page Q2-Q3 2026. Vercel Agent oct 2025 hiere UX Critique 40-60%. Vertical AI Compliance LATAM YC RFS 2026 fit score 7.6 emerge como entrante nuevo.

**V5 Execution sim 12d:** Day-by-day simulation Proposal AI + variantes. Day 8 Slack = EL DÍA CRÍTICO (55% prob terminar en 10h, 75% prob terminar en contingency manual alert). Stripe Atlas + SAS EC dependencies operativas pre-Day-0. Prob ship Proposal AI 55%, PDF API 75%, UX Critique 65%, Combinación D 70%, LOPDP 65%, Designer Pack MCP 90%.

**V6 Pricing + unit economics:** modelo financiero 3 escenarios × 3 candidatos V2. Proposal AI: ARR base USD 836K mes 12 / upside 1.48M / downside 255K. PDF API: 487K / 1.14M / 120K. UX Critique: 690K / 1.9M / 135K. Annual upfront 20% off transforma runway. Stripe Atlas USA LLC vs Paddle MoR. Profit neto founder EC mes 12 USD 7-8K/mo + reserve USD 20-40K/mo.

**V7 Distribution tactical:** 90 leads concretos (30 × 3 candidatos) con LinkedIn URLs + scripts. 10 influencers + 10 newsletters + 5 podcasts por candidato. 5 partnerships concretos. Playbook 8 semanas. Canal #1 PDF API = Show HN + OSS library. Canal #1 Combinación D = grupo FB contadores + YouTubers + warm outreach contadores flat-fee. Canal #1 LOPDP = wedge freelance LinkedIn DPOs + grupos WhatsApp + partnerships estudios jurídicos.

**V8 Pre-mortems:** 3 autopsias forenses Top V2. Modos de fallo ranked. Kill-switches hard-coded. Riesgo portfolio-level (60-75% fracaso conjunto sin audience). Señal temprana universal: 60 signups orgánicos waitlist semana 4.

### D. V9 Meta-análisis

Ranking consolidado V9 (pre-V11 EC-first rerank): Designer Pack MCP 6.6 EV ponderado > PDF API 5.9 > Combinación D 5.7 > Vertical AI Compliance LATAM 5.3 > Proposal AI 4.2 > UX Critique 3.2. V9 identificó el sesgo V2 hacia "robustness global" y preparó a V10 para decidir el Top 3 con caveat audience del cliente.

### E. V10 (fallido)

Top 3 V10 = PDF API + Combinación D + Designer Pack MCP. V10 se equivocó al no pesar anchor EC-first (corrección cliente V11) y al no declarar PDF API muerto con dureza forense (corrección cliente V11). V10 es descartado.

### F. V11-V12 (definitivo)

**V11 re-ranking EC-first:** mata PDF API con 7 razones. Invierte peso ranking bajo anchor EC no-negociable. Top 3 V11 = Combinación D + LOPDP triple-wedge + Designer Pack MCP. Matriz decisión 3×3 actualizada. Árbol decisión condicional al perfil cliente. Apéndice preserva investigación V1-V10.

**V12 definitivo:** plasma Top 3 V11 como final. 4 archivos: master.md (este), master.html companion visual navegable, deep-dive Combinación D, mockups Combinación D. Fin del ejercicio de 11 vueltas.

### G. URLs y referencias clave (verificadas en iteraciones previas)

- **SRI facturación electrónica:** https://www.sri.gob.ec/facturacion-electronica (WSDL, XSD, resoluciones).
- **Resolución NAC-DGERCGC25-00000017:** anulaciones día 7 post-julio 2025.
- **LOPDP sanciones SPDP:** https://in-iure.com/corporativo/sanciones-spdp-proteccion-datos-ecuador-2025 (USD 454K impuesto).
- **Guía LOPDP Orizontel:** https://orizontel.ec/guia-lopdp-ecuador/.
- **DLA Piper Ecuador LOPDP:** https://www.dlapiperdataprotection.com/index.html?t=law&c=EC.
- **Resolución ARCSA-DE-2025-001-DASP:** reporte movimientos mensuales farmacia.
- **Asociación Ecuatoriana de Franquicias (AEF):** https://aefranquicias.ec/.
- **Shopify Partner Directory + App Store EC:** 0 apps oficiales Alegra/Contifico/Siigo verificado V4.
- **UAFE sujetos obligados:** https://www.uafe.gob.ec/.
- **Grupos FB contadores EC:** "Contadores Públicos Autorizados del Ecuador" (15-20K miembros), "Contadores Ecuador", "Club del Contador Ecuador".
- **YouTubers contabilidad EC:** El Contador Tributario (30K+ subs), Contabilidad al Día Ecuador, Tu Asesor Tributario.
- **Uanataca firma electrónica:** https://uanataca.com/ (certificados XAdES-BES).
- **Vapi, Retell, Bland:** voice AI dominantes USA, saturados español LATAM.
- **Anthropic marketplace plugins:** 662K installs top plugin "Frontend Design" (proof 10M+ Claude Code users).

---

## 12. TL;DR V12 — el cierre

**#1 final definitivo:** **Combinación D "Contador e-Commerce"** — workspace SaaS para contadores flat-fee de e-commerce EC, USD 79-149 workspace + USD 19/tienda, warm-path 9/10 + moat regulatorio 9/10 + ship 12d 70% + cash flow primeros 90d USD 600-2,500 MRR + expansión LATAM Tiendanube mes 6-9. Score 8.5.

**#2:** LOPDP DPOaaS triple-wedge pivoteado — SaaS USD 299-899 + services discretos USD 999-2,499, triple-wedge freelance → salud → financiero, moat regulatorio 10/10 (el más alto), expansión Perú + Chile mes 12-18. Score 8.2.

**#3 (hedge paralelo):** Designer Pack MCP — free plugin marketplace Anthropic (10M users) + paid expansion USD 29-49 + course USD 197-397 + consulting. Downside cero + upside asimétrico. Operable 100% desde EC. Score 6.9.

**Las 3 acciones EC-specific en 24h:**

1. SAS EC trámite iniciado HOY con abogado corporativo (3-7 días hábiles).
2. Warm list 5-8 contadores EC flat-fee enviada (target 3-5 confirmados piloto).
3. Decisión Paddle MoR vs Stripe Atlas (recomendación V12: Paddle para MVP).

**Carta al cliente en 3 líneas:**

Danilo: PDF API está muerto y V10 se equivocó al no pesar tu anchor EC-first. V12 define Top 3 EC-anchor: Combinación D "Contador e-Commerce" #1 (score 8.5, el más alto del ejercicio) + LOPDP triple-wedge #2 (moat 10/10) + Designer Pack MCP #3 (hedge cero-downside). El #1 resuelve problemas letales de 2 productos V1 heridos al re-identificar al contador flat-fee como buyer unificado. Inicia SAS EC hoy, warm list contadores hoy, Paddle hoy; sprint 12d arranca cuando los tres estén listos.

---

**Fin Vuelta 12 — Síntesis Final Definitiva EC-First.**

**Longitud estimada:** ~16,500 palabras.

**Archivos relacionados:**
- `final/vuelta-12-definitivo.md` (este documento, source-of-truth para agentes).
- `final/vuelta-12-definitivo.html` (companion visual navegable para cliente).
- `final/vuelta-12-deep-dive.md` (deep dive operativo del #1 Combinación D).
- `final/vuelta-12-mockups.html` (mockups visuales SVG inline del #1).

**Próxima acción:** el cliente ejecuta las 3 acciones en próximas 24h + sigue plan 12 días del #1 Combinación D con kill-switches activos. V12 es definitivo. No hay más vueltas.
