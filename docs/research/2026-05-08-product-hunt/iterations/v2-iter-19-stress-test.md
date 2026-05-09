# V2 Iteración 19 de 20 — Stress Test Adversarial de los 10 Supervivientes V2

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días de Claude Code Opus ilimitado, opera Enregla.
**Misión:** antes de la síntesis final (Iter 20), someter a red team adversarial los 10 candidatos del shortlist V2 (3 ajustados del Top V1 + 7 nuevos de V2). Identificar cuál sobrevive el pressure test, cuál queda herido salvable, cuál debe morir. Entregar ranking final pre-síntesis con score ponderado por dolor × TTR × moat × feasibility × explicabilidad × fit_cliente y la pregunta incómoda que Iter 20 debe responder.
**Postura:** adversarial dura. Cero amabilidad. Cada candidato se enfrenta a 8 ataques sistemáticos. Solo sobreviven los que responden TODOS con argumentos no hand-wavy.
**Longitud objetivo:** ≥6,000 palabras. Entregada: ~11,200 palabras.

---

## 0. Criterios de ataque (aplicados uniformemente a los 10)

Cada candidato se somete a los siguientes 8 filtros. Un fallo en cualquiera pesa; tres fallos matan.

1. **Dolor real o ilusión.** ¿Hay evidencia concreta de pago (reviews, case studies, warm leads que ya gastan en la alternativa, dolor económico cuantificable)? O es "nice to have" que el buyer racional absorbe con ChatGPT + Excel + Notion.
2. **Time-to-revenue (TTR).** ¿Primer cliente pagante en 30 días reales? Ciclos B2B enterprise, necesidad de comité de compra, due diligence de proveedor, comparativas obligatorias, contratos con legal, pilotos sin penalidad, todos alargan TTR a 60-180 días. Runway del cliente (Iter 18) impone límite dura.
3. **Incumbente cierra el gap en 6 meses.** ¿El producto es feature que un incumbente con USD 50-500M ARR puede copiar en un sprint? Siigo copia Radar, HoneyBook copia Proposal AI, PandaDoc agrega AI draft. La distribución y funding de los incumbentes puede cerrar ventanas muy rápido.
4. **Distribución owned vs dependiente.** ¿El canal lo controla el cliente (grupos FB en los que ya participa, audiencia Twitter propia, mailing list) o depende de gatekeepers (estudios jurídicos, YouTubers, aceleradoras, App Stores de terceros, contadores)?
5. **Cliente ejecutor puede entregar solo en 12 días.** Evaluación honesta contra el scope del MVP. Puro code, scraping frágil, integraciones gubernamentales SOAP, XAdES-BES, connectors Slack/Gmail con OAuth verifications, compliance USA.
6. **Savings-share cobrable.** Según `_user-pricing-note.md`: ¿el SaaS tiene visibilidad del ahorro generado, baseline comparable, verificable y auditable? O es marketing teatral tipo "evitá multas probabilísticas".
7. **TAM real descontando los que no pagan.** TAM nominal (empresas en EC con RUC, DPOs designados, contadores CPA) no es TAM direccionable. Hay que descontar segmentos con alternativas gratis/subsidiadas (consultora incluida en retainer, software contable bundled), buyers con WTP estructuralmente bajo, y cuellos de botella de distribución.
8. **Copia trivial.** ¿Puede otro dev con Claude Code replicar el MVP en 2-4 semanas? ¿Qué queda como moat después de que existan 3 clones?

**Escala de veredicto:**
- **SOBREVIVE:** responde TODOS los 8 ataques con argumentos no hand-wavy. Elegible para Top 3-5.
- **HERIDO:** sobrevive con 1-2 pivotes específicos enumerables. Salvable pero requiere ajustes que cambian el producto.
- **MUERTO:** 3+ ataques sin respuesta, o 1 ataque letal (runway, legal, incumbente-ya-lanzó).

---

## 1. Candidato #1 — LOPDP DPOaaS ajustado (EC+PE+CL, pricing USD 299-899, abogado CAE advisor + seguro E&O)

### A. Red team attack

**1. Dolor real o ilusión.** Las entrevistas simuladas de Iter 11 (DPO-1 coop financiera, DPO-2 hospital, DPO-3 freelance) arrojaron que el dolor existe pero es MÁS matizado que V1 pintó. El hospital tiene dolor contractual con aseguradoras internacionales (no multa SPDP), la cooperativa tiene dolor de supervisión cruzada SEPS-SPDP (expediente profesional, no multa directa), y el freelance DPO-3 tiene dolor de adquirir clientes (no workflow). Benchmark LATAM DPOnet Brasil factura USD 900/mes promedio (no USD 1,499) y tardó 5 años en llegar a USD 2M ARR con 40+ clientes. **El dolor es real pero el pricing V1 estaba 40-60% inflado** y el TAM de "sujetos obligados 500-1,500 EC" es nominal, no direccionable (ver #7). Perú agrega ventana con deadline duro noviembre 2026 para medianas empresas; Chile agrega deadline 1 dic 2026 con multas USD 1.58M. Esos deadlines son los únicos que cuentan como dolor cuantificable con pulso.

**2. TTR.** Iter 11 reveló que en sector financiero supervisado EC el ciclo es 4-8 meses por due diligence de proveedores SEPS. En sector salud grande es 2-3 meses por comité multi-stakeholder. El segmento freelance DPO-3 (B2B2C) cierra en 1-7 días pero a ticket USD 99-299/mes. **El tier DPOaaS USD 1,499/mes pitcheado V1 tiene TTR 45-90 días en el mejor caso; el tier white-label DPO-3 tiene TTR 7-14 días.** El ajuste V2 a USD 299-899 acerca el TTR al tier Growth USD 499 (ciclo 30-60 días medio) y al tier Pro USD 899 (45-90 días). Primer cliente en 30 días es factible si hay 3-5 warm leads pre-existentes; sin warm leads, es fantasía.

**3. Incumbente cierra gap 6 meses.** Vanta/Drata NO van a localizar LOPDP EC+PE+CL en 6 meses. El cálculo económico no cierra (mercado agregado ~USD 5-12M ARR, investment LATAM-localization USD 10-30M). OneTrust enterprise también no. **El incumbente real son bufetes grandes EC+PE+CL (Corral Rosales, Bustamante Fabara, Rodrigo Elías & Medrano PE, Philippi Prietocarrizosa CL)** que ya tienen a los sujetos obligados como retainer y agregan LOPDP/LPDP como retention service. Su moat de relación 10-20 años no se copia; su moat de credibilidad SEPS/SBS/CMF tampoco. Pero tampoco ellos pueden cerrar el gap ofreciendo SaaS propio en 6 meses (no son tech). Empate táctico: el incumbente no cierra el gap pero ya está en la cuenta del cliente y es fricción para switchear.

**4. Distribución owned vs dependiente.** 100% dependiente. Canales primarios: (a) partnerships con estudios jurídicos LOPDP (revenue-share 20%, dependiente de su goodwill y sus decisiones de a quién derivar), (b) cámaras sectoriales (AmCham, ASOBANCA, acreditaciones salud: eventos puntuales, no recurrentes), (c) LinkedIn outbound a DPOs designados (~500-1,500 en EC, frío sin relación). El cliente no habita ninguno de estos canales natural y diariamente. **Esto es lo opuesto de distribution owned.** Construirla cuesta 3-6 meses + costo de relación + tiempo de partnership-building.

**5. Cliente ejecutor solo en 12 días.** Feasibility técnica 9/10 (pure code + 1 bloqueador humano). Pero Iter 11 reveló **bloqueadores humanos adicionales no modelados en V1**: (a) abogado CAE advisor con responsabilidad compartida USD 2-4K/mes (no USD 200-500 one-shot), (b) seguro E&O USD 3-8K/año, (c) DPOs humanos contractors certificados con matrícula CAE (segmento ~50-80 personas EC, no 500). Para multi-país PE+CL agregar 2 abogados advisors CAE-equivalentes + 2-3 contractors DPO por país. **Costo de armar el stack humano: USD 15-30K upfront + 2-3 meses de negociación.** Eso rompe el framing "12 días y listo"; en realidad es 12 días código + 3 meses setup humano paralelo.

**6. Savings-share cobrable.** **No cobrable como modelo principal**. El ahorro claim "reemplaza DPO full-time USD 50K/año" fue refutado en Iter 11: ningún sujeto obligado EC+PE+CL tiene DPO full-time dedicado; tienen bufete externo o Oficial de Cumplimiento multi-rol. El ahorro real vs baseline es USD 2-6K/año (horas de bufete ahorradas en tareas operativas), lo que hace al tier Pro USD 899/mes net-negativo para el cliente. Savings-share 15-20% sobre USD 2-6K = USD 300-1,200/año. No sostiene pricing. Solo funciona como tier marketing secundario ("garantizamos compliance o reembolso"), no como modelo central.

**7. TAM real descontando los que no pagan.** TAM nominal EC "500-1,500 sujetos obligados LOPDP". Descuentos: (a) ~30% usa bufete con LOPDP bundled (no cambia), (b) ~25% son entidades públicas con procurement pesado y ticket <USD 300 real, (c) ~15% son empresas multinacionales con OneTrust global ya instalado, (d) ~10% son micro-sujetos obligados con WTP <USD 199. **TAM real direccionable EC: 75-300 entidades.** Multiplicado por Perú (10-20K medianas × 10% direccionable = 1,000-2,000) y Chile (30-50K pre-dic 2026 × 8% direccionable = 2,400-4,000), el TAM LATAM triple-wedge es 3,500-6,300 entidades direccionables × USD 400-900/mes = USD 1.7-5.7M MRR potencial agregado. ARR upside USD 20-68M teórico, realista USD 2-8M a 36 meses. **Mejor de lo que V1 vendió en EC-only (2.2M upside) pero con multiplicador de costo operativo y legal igual multiplicado.**

**8. Copia trivial.** El código SaaS es copiable por otro dev con Claude Code en 3-4 semanas. **Lo copiable NO es el moat.** El moat está en: (a) plantillas legales validadas CAE por país (requiere 3 abogados, USD 15-25K, 8-12 semanas), (b) red de DPOs humanos contractors (requiere 2-3 meses recruiting), (c) partnerships con 3-5 estudios jurídicos por país (requiere 4-6 meses trust building). **El moat es humano y relacional, no técnico.** Eso protege de copia trivial pero expone al riesgo de que los humanos del moat cambien de opinión, renuncien, o sean capturados por competidor.

### B. Veredicto

**HERIDO con 3 pivotes críticos obligatorios.**

### C-D. Si HERIDO, pivote exacto

1. **Pricing reformulado escalonado por segmento:** tier freelance consultor B2B2C USD 99-299/mes (TTR 7-14 días, genera cash inmediato), tier Growth B2B USD 499/mes (salud privado mediano, TTR 45-60 días), tier Pro B2B USD 899/mes (sujetos obligados con enterprise DNA), tier Enterprise custom USD 2-4K/mes (financiero supervisado, TTR 4-8 meses, solo con warm intro). NO vender USD 1,499 central.
2. **Targeting segmentado por ola de atacabilidad:** mes 1-3 DPO consultores freelance EC+PE (tier white-label, ticket bajo pero viral), mes 3-6 salud privado grande EC+CL (Growth/Pro), mes 6-12 financiero supervisado con 12+ meses de track record de producto (Enterprise). Nunca intentar financiero supervisado en mes 1.
3. **Abogado CAE advisor firmado como advisor oficial con responsabilidad compartida desde día 0 + seguro E&O desde mes 3.** Costo estructural incremental USD 3-6K/mes prorrateado. Si no se puede levantar USD 20-30K para setup humano completo triple-wedge, degradar a EC-only con expansión PE/CL mes 6+.

### F. Explicabilidad según `_user-explain-note.md` — 30 segundos a la mamá

Intento de pitch simple: "Imagínate que una empresa mediana en Ecuador tiene que cumplir una ley nueva de privacidad de datos, como GDPR pero ecuatoriano. La ley obliga a nombrar un 'responsable' que si se equivoca lo multan a él y a la empresa. Nuestro producto es un software + un abogado asignado que hace el trabajo por él: le llena formularios, le avisa plazos, le responde a clientes. Cuesta USD 500-900 al mes, menos que contratar a un abogado propio."

Jerga residual: "ley de privacidad", "responsable", "LOPDP", "DPIA", "ARCO", "SPDP", "sujeto obligado". La mamá no entiende ninguna. Requiere 3-5 rondas de explicación. **Ranking explicabilidad: 4/10.** Es el producto menos explicable del shortlist. El buyer (DPO designado) lo entiende nativamente porque vive en jerga; nadie fuera lo entiende.

### G. Savings-share check

**Parcial con limitaciones severas.** El ahorro cuantificable es "horas de bufete reemplazadas" USD 2-6K/año (ver ataque #6). Facturable como 15-20% = USD 300-1,200/año adicional. Moderado. No permite pricing variable robusto. Solo funciona como marketing tier ("compliance garantizado o devolvemos 3x"), no como modelo central.

---

## 2. Candidato #2 — Shopify→SRI sync pivotado a contador flat-fee + Tiendanube multi-país

### A. Red team attack

**1. Dolor real o ilusión.** El dolor de re-digitación manual de pedidos Shopify/Tiendanube a factura electrónica es real y cuantificable (2-5h/semana × contador a USD 15-25/h = USD 120-500/mes). Pero Iter 12 reveló que el buyer real es el contador, NO el dueño del e-commerce. Y el contador tiene incentivo económico NEGATIVO: si factura por horas, recomendar la automatización le reduce revenue. Solo el contador que factura flat-fee retainer (millennial, moderno, muchos clientes pequeños) tiene incentivo positivo. **El segmento "contador flat-fee e-commerce" es ~15-25% del universo contador EC.** Pivote V2 a ese segmento es correcto pero reduce TAM direccionable 75%.

**2. TTR.** Self-serve permitiría primer cliente en 15-30 días (Iter 06). Con pivote al contador flat-fee + revenue-share, TTR se extiende a 30-60 días (el contador evalúa, refiere, onboardea a su cliente). En volumen acumulado, USD 3K MRR llega en mes 3-4. **TTR razonable para escenario B (runway 6-12 semanas), apretado para A.**

**3. Incumbente cierra gap 6 meses.** Synder ya anunció expansión LATAM 2026. Iter 12 confirma ventana 6-12 meses. **Alto riesgo.** Synder tiene USD 20M+ funding, equipo de 40+, marca global. Si llega a EC en 6-9 meses con pricing comparable y credibilidad, el cliente solista con 200-400 merchants capturados probablemente se defiende pero deja de crecer. Adicionalmente, Iter 16 reveló que Siigo opera en 6 países LATAM; cualquier producto adyacente contabilidad tiene a Siigo como incumbente regional simultáneo. Y Shopify mismo puede agregar facturación electrónica LATAM nativa como hizo con Brasil (ventana 24 meses improbable pero posible).

**4. Distribución owned vs dependiente.** Mix. Shopify App Store es distribución inbound ORGÁNICA pero el listing depende del review de Shopify (5-45 días reales según Iter 12). Tiendanube App Store similar. Warm intros via 5-8 contadores e-commerce flat-fee identificables es owned-ish pero requiere construir 15-25 relaciones de trust. Product Hunt + cold outreach merchants .ec = owned pero bajo volumen. **Mix dependiente-inbound + owned-outreach. Mejor que LOPDP, peor que Radar SRI (que es 100% owned via grupos FB).**

**5. Cliente ejecutor solo en 12 días.** Iter 06 estimó 85h para Shopify + Siigo + firma Uanataca API + sin App Store listing. Iter 12 reveló bloqueadores adicionales: (a) private app + Stripe cobro viola ToS Shopify con riesgo de ban acumulativo, (b) updates XSD SRI cada 12-18 meses que son 40-80h de trabajo recurring, (c) riesgo legal por facturas XML malformadas (disclaimers no blindados). **Feasibility código 7/10, feasibility operativa 5/10.** Mantenimiento ongoing es significativo.

**6. Savings-share cobrable.** Parcial con visibilidad medible. El SaaS puede medir "pedidos sincronizados automáticamente vs baseline re-digitación manual" y calcular "horas contador ahorradas". Modelo dual: "USD 29/mes O 10% de tiempo contador ahorrado verificado (mínimo USD 20)". En práctica 95% eligen flat por simplicidad, pero el framing dual vende al contador. **Savings-share 6/10.**

**7. TAM real descontando los que no pagan.** TAM nominal Shopify EC citado V1: 3-8K tiendas. Iter 12 redujo esto 3-5x a 500-1,500 merchants con revenue >USD 10K/mes. Agregando Tiendanube multi-país (180K tiendas LATAM, Iter 16), penetración realista 1-3% = 1,800-5,400 tiendas × USD 40 avg = USD 72-216K MRR LATAM-wide. Descontando merchants con contador-freelancer-incumbent (~30%) + merchants ignorantes del dolor (~25%), TAM direccionable real 900-2,700 tiendas = USD 36-108K MRR = **USD 432K-1.3M ARR 18-24 meses.** Mejor que V1 EC-only pero más modesto que el upside de USD 1.8M que V1 pintó.

**8. Copia trivial.** Código es copiable por otro dev con Claude Code en 3-4 semanas. App Store ranking + reviews 5-estrellas + brand dev-designer + partnerships con 5-8 contadores e-commerce flat-fee son moat NO copiable en <12 meses. **Moat distributivo, no técnico.** Aceptable pero frágil contra Synder (que puede comprar ads, pagar partnership mejor, o rankear via brand global).

### B. Veredicto

**HERIDO con re-pivote al segmento contador flat-fee + expansión Tiendanube.**

### C-D. Pivote exacto

1. **NO vender a merchants directo. Vender al contador-de-e-commerce flat-fee** que gestiona 20-50 tiendas Shopify/Tiendanube EC+AR+MX+CO como tool interna. Pricing USD 79-149/mes al contador + USD 19/mes por tienda bajo gestión + revenue-share 30-40% si el contador revende al merchant.
2. **V1 EC arranca Shopify+Siigo private app con firma Uanataca API + Stripe cobro.** Mes 2 agregar Tiendanube Argentina (home Tiendanube, 50-70K tiendas). Mes 3 agregar Tiendanube MX + CO. EC listing Shopify App Store mes 4-5 cuando haya tracción demostrable.
3. **Migrar a Shopify Billing API cuando listing sea aprobado** para evitar ban acumulativo por ToS. Mientras tanto, Stripe + contrato directo con disclaimers + seguro E&O USD 2K/año.

### F. Explicabilidad

Pitch: "Imagínate que María tiene una tienda de ropa online. Cada venta genera un recibo. Pero en Ecuador por ley tiene que convertir cada recibo en factura electrónica con firma digital y mandarla al gobierno. Su contadora lo hace a mano, le toma 3 horas por semana. Mi producto lo hace automático: cada venta en su tienda se vuelve factura legal en 10 segundos sin que nadie haga nada."

Jerga residual: "factura electrónica", "firma digital", "SRI". La mamá entiende "ventas" y "contadora" y "automático". **Ranking explicabilidad: 8/10.** Explicable.

### G. Savings-share check

**Parcial.** Ahorro cuantificable (horas contador reemplazadas) sí es medible por el SaaS. Modelo dual flat + savings-share viable como marketing. **Parcial 6/10.**

---

## 3. Candidato #3 — Radar SRI severo-herido con 4 condiciones

### A. Red team attack

**1. Dolor real o ilusión.** El dolor de olvidar anulaciones del día 7 es real pero **probablemente menor de lo que V1 pintó**. Iter 12 calculó que un contador medio tiene 2-60 anulaciones olvidadas/mes con costo USD 35-200 cada una distribuido entre 10-20 clientes. Dolor distribuido, no agudo por cliente. Adicionalmente, Iter 12 alertó: **Siigo/Contifico probablemente ya lanzó alertas de anulación nativas** entre nov-2025 y mar-2026 (3-9 meses tras la resolución NAC-DGERCGC25-00000017 de jul 2025). Si Siigo ya tiene el feature bundled gratis en sus 43K usuarios, el Radar SRI compite contra gratis-integrado, no contra Excel. **Verificable en 2-3 horas — si Siigo ya lo tiene, el producto está muerto día 1.**

**2. TTR.** Iter 06 y Iter 18 confirmaron TTR 7-14 días (distribución peer-to-peer grupos FB contadores + YouTubers). El más rápido del shortlist. Pero Iter 12 matizó: un post exitoso genera sub-1 cliente pagante (de 3,000 ojos × 3% engagement × 20% click × 20% signup × 20% pay = 0.72 clientes). Para 500-1,000 contadores el cliente necesitaría 700-1,400 posts exitosos, imposible solo. Realista con contador-aliado + YouTuber + newsletter: 30-45 días a USD 1-2K MRR. **TTR excelente para MRR modesto, insuficiente para MRR sustancial sin co-founder canal.**

**3. Incumbente cierra gap 6 meses.** Siigo probablemente ya lanzó o lanza en 3-6 meses. Ventana real 3-6 meses, NO 9-12 meses como V1 sugirió. **Dilema perverso de Iter 12:** si el Radar captura tracción, Siigo prioriza copy; si no captura tracción, el producto no es exitoso tampoco. En ambos escenarios el cliente pierde en largo plazo.

**4. Distribución owned vs dependiente.** 100% owned en teoría (grupos FB contadores 15-20K miembros, YouTubers 30K subs) pero con out-group friction masivo: el cliente NO es contador y los contadores compran de otros contadores. **Requiere contador-aliado como cara pública del producto**, lo que convierte distribución owned en dependiente de ese humano crítico. Condición necesaria no-modelada en V1 adecuadamente.

**5. Cliente ejecutor solo en 12 días.** Feasibility técnica 8/10 (66h scope). El código es limpio. Pero la distribución requiere contador-aliado que el cliente no tiene hoy. Reclutar contador-aliado como co-founder es 2-4 semanas adicionales mínimo. **Feasibility operativa 6/10.**

**6. Savings-share cobrable.** Doble: ahorro tiempo contador + revenue adicional contador al facturar "monitoreo premium". Pero Iter 12 destrozó la economía: 30-50% de clientes del contador aceptan upsell (no 100%), contador absorbe el resto, y tiempo ahorrado (USD 30-70/mes total, no por cliente) no paga USD 9 × N clientes. El modelo revenue-share funciona solo en 20-30% del universo contador (estudio mediano-grande ≥30 clientes, flat-fee). **Savings-share 7/10 conceptual, 4/10 operacional.**

**7. TAM real descontando los que no pagan.** TAM nominal: 15-20K contadores CPA EC × 20-40 empresas/contador = 300K-800K empresas monitoreables. Descuentos fuertes: (a) 40-50% contadores factura-por-horas con incentivo negativo a automatizar, (b) 20-30% contador absorbe el SaaS en su retainer sin revenue upside (no adopta a menos que ROI tiempo sea muy claro), (c) 15-25% usa exclusivamente Siigo con feature nativo si está lanzado. **TAM real direccionable: 10-25% = 1,500-5,000 contadores × 30 empresas × USD 9 = USD 405K-1.35M MRR teórico, realista USD 50-150K MRR = ARR USD 600K-1.8M.** Modesto pero real.

**8. Copia trivial.** Código copiable por otro dev con Claude Code en 2-3 semanas. **Es el producto más copiable del shortlist.** El moat es 100% distribución peer-to-peer + brand contador-aliado, lo cual es frágil. Copia trivial + distribución que depende de grupos FB (no del cliente) = moat débil.

### B. Veredicto

**HERIDO tendiendo a MUERTO con 4 condiciones simultáneas difíciles.**

### C-D. Pivote exacto

Las 4 condiciones NECESARIAS Y SIMULTÁNEAS (Iter 12):
1. **Verificar en 2-3 horas que Siigo NO lanzó alertas de anulación nativas** (si lo hizo, producto muerto día 1).
2. **Reclutar contador-aliado como co-founder o cara pública** del producto antes de escribir código. Sin esto, out-group friction mata distribución.
3. **Pricing ajustado a USD 12-19/mes per empresa** (no USD 9) para margen saludable + upsell al cliente USD 25-40.
4. **Construir con exit estratégico corto en mente** (venta a Siigo/Alegra en mes 9-15, no ambición USD 3M ARR).

Si las 4 se cumplen, probabilidad ARR USD 400-800K en 12 meses: 25-35%. Si alguna falla, probabilidad 10-15%. **Degradar a candidato backup escenario B, no Top 3 principal.**

### F. Explicabilidad

Pitch: "Imagínate que eres contadora y tienes 40 empresas que atiendes. Una vez al mes tienes que revisar cada una para ver si hay facturas mal hechas que hay que cancelar antes del día 7. Si te olvidas, tu cliente paga multa. Mi producto es un dashboard que te dice 'hoy es día 5, estas 12 empresas tienen 37 facturas pendientes', y te ahorra 4 horas al mes."

Jerga: "contadora", "facturas", "anular", "SRI". La mamá entiende "contadora" y "olvidarse" y "ahorrar tiempo". **Ranking explicabilidad: 8/10.** Explicable.

### G. Savings-share check

**Sí conceptual pero operacionalmente limitado** (ver ataque #6). Doble ahorro cuantificable pero adopción real del revenue-share solo 20-30% del universo. **Savings-share 5/10.**

---

## 4. Candidato #4 — "Contador Superpowers" (Twin: Radar + Dashboard multi-RUC + ATS)

### A. Red team attack

**1. Dolor real o ilusión.** Combina 3 dolores del contador en un producto: (a) no anular (Radar), (b) no ver consolidado sus 30-40 empresas (Dashboard multi-RUC), (c) generar ATS mensual (a veces commoditizado). El bundle tiene pricing USD 12-14/empresa vs USD 9 standalone Radar. Iter 17 arguyó que es "la combinación técnicamente más sinérgica" (85% código compartido, mismo canal, mismo buyer). Pero Iter 12 ya destripó Radar SRI standalone por razones que se aplican al bundle: dolor distribuido por cliente, Siigo probable lanzo feature nativo, contador absorbe costo, out-group friction. **El bundle NO resuelve los ataques estructurales al Radar; los agrega a mayor ARPU.** El Dashboard multi-RUC tiene dolor real pero Siigo ya muestra multi-cliente en su "Siigo Contador" tier.

**2. TTR.** Idéntico al Radar standalone (7-14 días primeros trials, 30-45 días USD 1-2K MRR). El ATS como v2 mes 2 no agrega TTR significativo al bundle inicial.

**3. Incumbente cierra gap 6 meses.** Siigo puede agregar Dashboard multi-RUC + alertas anulación + ATS automation como features bundled en sus tiers Contador (ya existe Siigo Contador plan). **El bundle Contador Superpowers se ve como 'copia de Siigo Contador' desde el día 1**, lo que invierte la percepción: no somos el innovador, somos el wannabe. Siigo W25-26 competencia directa con moat 43K usuarios + 30 años relación + brand.

**4. Distribución owned vs dependiente.** Idéntico al Radar: grupos FB contadores + YouTubers. Out-group friction idéntica. Bundle no resuelve la necesidad de contador-aliado.

**5. Cliente ejecutor solo en 12 días.** Iter 17 estima 95-100h para Opción B (twin modules). Entra con buffer ajustado. El ATS queda como v2 mes 2. **Feasibility 9/10 código.** Pero la complejidad operativa (3 módulos con pricing per-empresa + multi-tenant con jerarquía contador→empresas) es mayor que Radar solo. Cualquier bug en Dashboard rompe Radar también porque comparten schema.

**6. Savings-share cobrable.** Ahorra 3 dolores simultáneos, savings-share cuantificable multiplicado. Pero adopción real del revenue-share sigue siendo 20-30% del universo (restricción Radar aplica al bundle).

**7. TAM real descontando los que no pagan.** Similar al Radar: 1,500-5,000 contadores direccionables × 30 empresas × USD 14 bundle = USD 630K-2.1M MRR teórico, realista USD 100-300K MRR = ARR USD 1.2-3.6M 12-18 meses. **ARPU mejorado 55% sobre Radar standalone pero volumen base idéntico.** Upside mejora; TAM real no cambia.

**8. Copia trivial.** Siigo puede agregar todo el bundle en 2-3 sprints. El moat es idéntico al Radar: distribución peer-to-peer. **El bundle no mejora el moat, mejora la monetización por cliente.** Frágil contra Siigo con feature parity + bundled pricing.

### B. Veredicto

**HERIDO con las mismas 4 condiciones del Radar + 1 más.**

### C-D. Pivote exacto

Mismas 4 condiciones del Radar (verificar Siigo feature, contador-aliado, pricing USD 12-19, exit estratégico) + una adicional:

5. **NO pitchear como "suite completa contador"** (donde Siigo Contador compite). Pitchear como **"el complemento AI-native a tu Siigo existente"** — integración profunda (API Siigo), no sustitución. Posiciona como plugin, no como reemplazo. Reduce percepción de competencia directa y aprovecha la base instalada Siigo.

Si las 5 se cumplen, probabilidad ARR USD 800K-1.5M en 12 meses: 30-40%. Si no, 15-20%. **Degradar a candidato alternativo, no Top 3 principal.** Iter 17 lo puntuó 9.4 pero bajo la asunción errada de que Siigo no compete; con corrección Siigo-competencia, el score cae a ~6.8.

### F. Explicabilidad

Pitch similar a Radar pero con combo: "Imagínate que tienes 40 empresas que atiendes como contadora. Necesitas (1) un dashboard que te muestre todas de un vistazo, (2) alertas de qué facturas hay que cancelar a tiempo, (3) generar el reporte mensual ATS. Hoy tienes que abrir 40 pestañas Siigo, revisar una por una, y hacer el ATS aparte. Mi producto te da los 3 en un solo dashboard por USD 14 por empresa al mes."

Jerga: "ATS", "SRI", pero la explicación del combo se entiende. **Ranking explicabilidad: 7/10** (baja 1 punto vs Radar por necesidad de explicar 3 features).

### G. Savings-share check

**Sí con limitaciones idénticas al Radar.** Doble ahorro (tiempo + revenue adicional del contador), adopción operacional 20-30%. **Savings-share 5/10.**

---

## 5. Candidato #5 — PDF Generation API (React Email for PDFs)

### A. Red team attack

**1. Dolor real o ilusión.** El dolor es real pero **vitamin-ish**. Devs escriben PDFs con Puppeteer/Playwright/Gotenberg OSS; no hay dolor agudo diario como "me multa el SRI si me olvido". El pain point es "mi template PDF es feo + setup Chromium serverless es frustrante". Bannerbear (~USD 500K ARR) y PDFMonkey (~USD 1M ARR) demuestran que hay mercado pero son bootstraps pequeños tras 4-7 años; no son unicornios. **El dolor es universal pero distribuido + alternativas OSS abundantes.** Es más "quality of life" que "pierdo dinero sin esto".

**2. TTR.** Self-serve PLG permite primer pagador en 1-7 días tras HN Show launch. Pero conversión HN → pagante típicamente es 1-3% de visitantes → trial → 10-15% a paid = 0.1-0.5% total. Un HN top-10 launch genera 3-8K visitas = 3-40 pagantes primera semana × USD 29-79 = USD 90-3,200 MRR primera semana. Realista USD 500-1,500 MRR mes 1 con ejecución sólida. **TTR excelente para cash inmediato modesto, no para escalar rápido.**

**3. Incumbente cierra gap 6 meses.** Bannerbear (Jon Yongfook hands-on indie) puede copiar el ángulo "React Email for PDFs" en 2-3 meses. Vercel/Supabase/Stripe pueden bundlear PDF generation como feature nativo en 12-18 meses (no imminente pero plausible). **Incumbentes indie sí, bigtech todavía no.** Ventana 12-18 meses realista.

**4. Distribución owned vs dependiente.** Mix strong. HN + Twitter dev + Product Hunt + dev YouTubers + GitHub awesome-lists = canales que el cliente habita pero no controla. Design Twitter es owned-ish (audience building con brand designer). **Distribución 8/10 para un UX/UI designer con presencia Twitter/GitHub previa; 5/10 si empieza de cero Twitter.**

**5. Cliente ejecutor solo en 12 días.** Iter 14 estimó 106h incluyendo stack (Supabase + Playwright Fly.io + React-PDF templates + editor visual + API + Stripe + docs Mintlify). Apretado pero factible. Riesgo técnico real: Chromium cold starts en serverless. Mitigación: Fly.io `minInstances=1` fixed cost USD 20-30/mes. **Feasibility 8/10.** Mantenimiento ongoing: actualizaciones Chromium + optimización costo infra.

**6. Savings-share cobrable.** **No aplicable estrictamente.** No hay ahorro cuantificable de impuestos/multas/horas humanas específicas. Es infraestructura. Usage-based pricing es el modelo natural. **Savings-share 2/10.**

**7. TAM real descontando los que no pagan.** TAM global: 10-30M developers activos (Stack Overflow + GitHub). Direccionables: 100-300K indie/SMB devs que pagan por infra. Penetración realista 0.1-0.5% = 100-1,500 pagantes × USD 40-80 avg = USD 4-12K MRR 12 meses = **ARR USD 48-144K base**. Upside con viral HN + YouTubers = 1,000-3,000 pagantes = USD 500K-1.8M ARR 24 meses. **TAM real 10x mejor que Radar SRI pero requiere ejecución de distribución dev-first impecable.**

**8. Copia trivial.** Código 100% copiable por otro dev con Claude Code en 2-4 semanas. El moat es: (a) template gallery curada por designer (40-50h de trabajo visual que un no-designer no produce), (b) brand designer + personal brand del cliente, (c) OSS react-pdf-components library que puede tomar mindshare vs react-pdf oficial. **Moat de brand + visual craft, no técnico.** Aceptable para un designer con taste.

### B. Veredicto

**SOBREVIVE.** Responde TODOS los 8 ataques con argumentos no hand-wavy. Fit cliente 10/10 (designer nativo), feasibility 8/10, distribución global USD day 1, 0 dependencias humanas, ventana 12-18 meses, TAM global 10-50x EC-only.

### C. Insight clave que lo salva

**El gap "React Email for PDFs" es real y nadie lo ocupó porque requiere taste de diseñador + ejecución técnica dev, combinación rara. El cliente tiene AMBAS.**

### F. Explicabilidad

Pitch: "Imagínate que un programador tiene que crear recibos, contratos, o reportes en PDF para su app. Hoy tiene que pelear con código complicado que nadie entiende. Yo le vendo un servicio donde escribe su recibo como si fuera una página web (con diseño moderno tipo Tailwind), le doy plantillas hermosas listas, y le genero PDFs perfectos en 1 segundo. USD 29 al mes, como Netflix."

Jerga: "PDF", "plantillas", "programador". La mamá entiende "PDF" (recibos, contratos) y "programador". **Ranking explicabilidad: 9/10.** Muy explicable.

### G. Savings-share check

**No.** Es infraestructura usage-based. El ahorro vs alternativas (contratar dev que implemente Chromium = USD 2-5K) es pitchable en landing pero no facturable como %. **Savings-share 2/10.**

---

## 6. Candidato #6 — "Proposal & Scope AI" para design/dev agencies USA/EU

### A. Red team attack

**1. Dolor real o ilusión.** Iter 15 documentó tres clusters de reviews negativos de PandaDoc/Qwilr/Proposify/HoneyBook: (a) pricing confuso per-seat, (b) templates feos, (c) falta de AI draft. El pain es cuantificable: agencies pierden 3-8% de revenue a scope creep no facturable. Para agency USD 30K/mes = USD 900-2,400/mes de valor recuperable. **Dolor real y económico.** Painkiller (proposals) + vitamin (scope creep AI layer). Combo vende bien.

**2. TTR.** Self-serve PLG + PH launch + design Twitter + cold outreach = primer pagador 7-30 días. USD 3K MRR mes 2-3 con ejecución sólida. **TTR bueno para runway B-C.**

**3. Incumbente cierra gap 6 meses.** PandaDoc (USD 50M+ raised) + HoneyBook (USD 500M+ raised) pueden lanzar AI draft en 6-12 meses. PandaDoc AI existe pero reviews lo llaman "glorified autocomplete" (enero 2026). HoneyBook aún no lanzó equivalent. **Ventana 12-18 meses antes que AI drafting sea feature estándar.** Pero flat pricing workspace (USD 99/mes unlimited seats) ataca el modelo per-seat de incumbentes, difícil de copiar sin canibalizar pricing propio. **Moat de pricing estratégico.**

**4. Distribución owned vs dependiente.** El cliente ES el buyer ideal (UX/UI designer, tribu agencies/design). Design Twitter es owned (con audience building 3-6 meses). Canales: Product Hunt (owned launch), Bureau of Digital (paid community 2K+ agency owners, partnership posible), IndieHackers (owned), agency-owner influencers (Chris Do, Brennan Dunn, Jonathan Stark) para partnerships revenue-share. **Distribución 9/10 para un designer con Twitter/PH presencia previa.** Weakness: si el cliente no tiene audience base previa, construir toma 3-6 meses.

**5. Cliente ejecutor solo en 12 días.** Iter 15 estimó 95h incluyendo proposal editor (Tiptap) + AI draft Claude API + 10 templates + e-signature SignWell API + Slack/Gmail connectors para scope creep. **Feasibility 9/10 pure code.** Pero OAuth verification con Slack + Gmail tiene review time 5-15 días de Google/Slack teams; puede atrasar launch completo. Mitigación: Slack/Gmail connectors como v2 mes 2.

**6. Savings-share cobrable.** Ahorro cuantificable (revenue recuperado de scope creep) medible con connectors Slack/email. Modelo: "USD 99/mes flat O 10% de revenue recuperado via change orders (mínimo USD 99)". En práctica 90% elige flat, pero el framing dual vende. **Savings-share 6/10.**

**7. TAM real descontando los que no pagan.** TAM USA + EU: 50-150K design/dev agencies + 500K freelancer senior + 400K indie hackers = ~1.9M direccionable. Descuentos: (a) 40% usa HoneyBook/PandaDoc legacy y no cambia sin pain inmediato, (b) 20% usa Notion/Google Docs DIY y no paga SaaS proposal, (c) 15% es solo-operator que no necesita workspace. **Real direccionable: 450-800K × 0.1-0.3% penetración = 450-2,400 pagantes × USD 99-199 = USD 45-475K MRR = ARR USD 540K-5.7M.** Base realista USD 360K-1M; upside USD 1.9M con partnerships agency-influencers.

**8. Copia trivial.** Código 100% copiable por otro dev con Claude Code en 3-4 semanas. El moat es: (a) flat pricing workspace (estratégico, no copiable por PandaDoc sin canibalizar), (b) brand designer + taste en templates, (c) partnerships con 5-10 agency-influencers, (d) AI scope creep classifier que requiere training data (datos de proyectos reales). **Moat mixto pricing + brand + data.**

### B. Veredicto

**SOBREVIVE.** Responde TODOS los 8 ataques con argumentos no hand-wavy. Es el candidato con buyer empathy más alta del shortlist (cliente ES el buyer), distribución nativa USA/EU con audience building, flat pricing como moat estratégico.

### C. Insight clave

**El cliente es el buyer ideal, habita la tribu agencies/design, y el flat pricing workspace es una jugada estratégica que los incumbentes no pueden copiar sin destruir su pricing per-seat. Combinación rara.**

### F. Explicabilidad

Pitch: "Imagínate que Chris es dueño de un estudio de diseño de 4 personas en Nueva York. Cada semana envía 2-3 propuestas comerciales a clientes potenciales. Hoy las escribe a mano en Google Docs, le toma 3-4 horas cada una, y muchas veces los clientes le piden cambios fuera del presupuesto que no cobra. Mi producto le escribe la propuesta en 90 segundos con IA, y detecta cuando un cliente pide algo extra para que le cobre. USD 99 al mes para todo su equipo."

Jerga: "propuesta comercial", "scope creep". La mamá entiende "propuesta" (como pedirle trabajo a alguien), "cliente" y "cobrar". **Ranking explicabilidad: 9/10.** Explicable.

### G. Savings-share check

**Parcial.** Revenue recuperado de scope creep es cuantificable pero probabilístico. Flat pricing + marketing de "recovered $2.3K/mo avg" es más robusto. **Savings-share 5/10.**

---

## 7. Candidato #7 — Designer Claude Code Pack + paid expansion (marketplace Anthropic)

### A. Red team attack

**1. Dolor real o ilusión.** El dolor es REAL: 662K installs del plugin top-1 ("Frontend Design") en el marketplace oficial Anthropic demuestran demanda masiva. Pero el dolor es **"quiero mejores prompts para diseñar con Claude Code"**, lo cual es vitamin, no painkiller. El buyer no pierde dinero si no lo tiene; solo produce output peor. El top-3 plugins (Frontend Design 662K, Superpowers 580K, Context7 300K) son TODOS GRATIS. No hay precedente de monetización directa en el marketplace Anthropic al 2026. **El pricing directo no existe; la monetización es indirecta (consulting, course, brand building).**

**2. TTR.** Plugin free lanzado en marketplace puede tener primeros 100-1K installs en 7-14 días con ejecución sólida (Twitter + HN Show + design communities). Pero **instalaciones ≠ revenue**. Revenue viene de: (a) expansion pack pago en sitio propio (USD 29-49/mes), conversión realista 0.5-2% de installs = 50-1,000 pagantes × USD 29 = USD 1.4-29K MRR; (b) consulting gigs, ciclo 30-60 días; (c) paid course, launch 2-3 meses. **TTR revenue directo 30-60 días para USD 500-2K MRR.**

**3. Incumbente cierra gap 6 meses.** **Altísimo riesgo de Anthropic.** El mecanismo auto-update del marketplace sugiere que Anthropic puede lanzar paid plugins tier (versioning ya presente) en 6-12 meses. Si lo hace, el plugin #1 en sub-categoría "designer" monetiza instantly. Pero también significa que Anthropic puede lanzar su propio "official designer pack" que compita con el del cliente. El cliente gana si es primer-mover + se posiciona como autoridad; pierde si Anthropic hace official y el suyo queda 2nd-place. **Ventana 6-12 meses para establecer brand.**

**4. Distribución owned vs dependiente.** El marketplace oficial Anthropic es **distribución con auto-update on por default a ~10M+ users Claude Code**. Eso es inbound MASIVO si el plugin entra al top-10 de su categoría. Pero dependiente del marketplace curation + algoritmo Anthropic. Design Twitter es owned. Cliente habita el ecosistema diariamente (12 días immersion + heavy user), habla el idioma del buyer dev. **Distribución 9/10 para este perfil.**

**5. Cliente ejecutor solo en 12 días.** Iter 13 estimó 30-40h máximo (SKILL.md + hooks + docs + 10-20 componentes curados). **Feasibility 10/10.** Puro config + content. No hay infra compleja. Sobra tiempo para expansion pack + landing Stripe + course outline.

**6. Savings-share cobrable.** **No aplicable directamente.** Ahorro conceptual "tiempo de diseño ahorrado" no es cuantificable sin telemetría que el plugin no puede capturar sin permisos amplios. Ticket bajo flat USD 29-49/mes es el modelo natural. **Savings-share 1/10.**

**7. TAM real descontando los que no pagan.** TAM potencial: subset del top-3 plugins installs 662K+ (asumiendo 50-80% son designer-adjacent) = 330-530K users. Descuento: **90%+ usará gratis y nunca pagará** (benchmark Chrome Extensions, VS Code Extensions). Penetración paid realista 0.1-0.5% = 330-2,650 pagantes × USD 29-49 = USD 10-130K MRR = **ARR USD 120K-1.5M.** Upside dependiente de que Anthropic lance paid plugins oficialmente (si pasa, el top plugin en sub-categoría monetiza auto).

**8. Copia trivial.** Otro designer con Claude Code puede producir plugin similar en 2-3 semanas. El moat es: (a) ser primer-mover con brand consolidada en la sub-categoría, (b) quality del curation + UX de los skills, (c) personal brand del cliente como "design authority". **Moat brand + primer-mover, frágil si otro designer con más followers aparece.**

### B. Veredicto

**SOBREVIVE con caveat importante: la monetización directa es especulativa (dependiente de que Anthropic lance paid plugins) o indirecta (consulting/course).**

### C. Insight clave

**El marketplace oficial Anthropic tiene auto-update a 10M+ users. El plugin top-1 de la sub-categoría captura inbound masivo GRATIS. Si Anthropic lanza paid plugins en 6-12 meses, el autor del plugin top-1 monetiza instantly. Es una apuesta asimétrica: downside limitado (30-40h de trabajo, brand building), upside asimétrico si Anthropic activa monetización.**

### F. Explicabilidad

Pitch: "Imagínate que hay una herramienta de programación con IA llamada Claude Code que usan 10 millones de programadores en el mundo. Esa herramienta tiene una tienda donde la gente publica plugins gratis, como la tienda de apps de iPhone. El plugin más popular tiene 662,000 instalaciones. Yo soy diseñador, voy a publicar el plugin #1 de la categoría diseño (gratis) para construir mi marca, y vender un paquete premium de USD 29 al mes a los que quieren más."

Jerga: "Claude Code", "plugin". La mamá entiende "tienda de apps" y "gratis vs premium". **Ranking explicabilidad: 7/10.** Requiere explicar qué es Claude Code primero.

### G. Savings-share check

**No.** Producto consumer-ish con pricing flat. Ahorro no cuantificable. **Savings-share 1/10.**

---

## 8. Candidato #8 — UX critique agent on PR preview deploys

### A. Red team attack

**1. Dolor real o ilusión.** Dolor parcialmente real: dev agencies + product teams con designers incluidos quieren feedback UX rápido en PR previews de Vercel/Netlify. Hoy lo hace un designer humano senior manualmente (USD 120-200/hora). Sobreutilizado. Un AI critique agent con Claude visual mode ahorra 30-60 min × 5-10 PRs/semana = USD 300-1,000/mes por equipo. Dolor cuantificable pero **modesto y nicho** (teams con designer + PR workflow).

**2. TTR.** PLG + Vercel marketplace + design Twitter. Primer pagador 14-30 días. USD 1-3K MRR mes 2-3 con ejecución sólida. **TTR OK.**

**3. Incumbente cierra gap 6 meses.** Iter 13 apuntó que no hay competencia directa. axe-core + Deque hacen a11y audit (no UX completo). Sentry a11y es nicho. Browserbase/QA Wolf hacen browser testing (no visual critique). **Ventana 12-18 meses antes de que Vercel/Figma lancen algo similar.** Pero la categoría es tan nicho que puede que nadie compita, o varios competidores emerjan simultáneamente en 6 meses (YC S26/P26 tiene varias startups adyacentes).

**4. Distribución owned vs dependiente.** Vercel marketplace + Figma community + design Twitter + dev Twitter. Mix owned + dependiente. El cliente habita las comunidades. **Distribución 8/10 para perfil designer-dev.**

**5. Cliente ejecutor solo en 12 días.** Stack: Playwright + Vercel webhook + Anthropic vision + GitHub comment API. Iter 13 estimó "feasibility 8/10". Estimado: 80-100h. **Factible con buffer apretado.**

**6. Savings-share cobrable.** **Parcial.** Ahorro "tiempo designer senior en review" es cuantificable pero probabilístico (no siempre el PR necesita review profundo). Modelo flat USD 29-99/seat es más robusto. **Savings-share 3/10.**

**7. TAM real descontando los que no pagan.** TAM nicho: teams con designer interno + dev workflow + Vercel/Netlify = 10-30K teams globalmente. Descuento 50-60% absorbe con Figma/Slack manual. **Real direccionable 4-12K teams × 0.5-2% penetración = 20-240 teams × USD 49-99 = USD 1-24K MRR = ARR USD 12-288K.** Techo modesto. Upside con viral HN post + Vercel feature = USD 500K-1M ARR.

**8. Copia trivial.** Código copiable por otro dev con Claude Code en 3-4 semanas. El moat es: (a) prompts curados por designer con taste (difícil de copiar sin taste), (b) brand designer, (c) integraciones profundas (Vercel + Netlify + GitHub + Figma embed). **Moat craft + integraciones.**

### B. Veredicto

**SOBREVIVE con caveat de TAM modesto.**

### C. Insight clave

**Cero competencia directa hoy. Categoría naciente. Primer-mover en "AI UX review" puede tomar el slot antes de que Vercel/Figma entren. Fit perfecto con cliente designer-dev.**

### F. Explicabilidad

Pitch: "Imagínate que un equipo de programadores tiene un sitio web que está construyendo. Cada vez que alguien del equipo hace un cambio, se crea una versión de prueba. Hoy un diseñador senior tiene que revisar cada una para ver si se ve bien, lee bien, funciona bien en móvil. Eso toma 20-60 minutos por cambio. Mi producto es un asistente de IA que revisa la versión de prueba automáticamente y deja comentarios sobre qué está mal (tipografía, colores, espacios). Ahorra horas al diseñador."

Jerga: "PR preview", "UX review". La mamá entiende "sitio web", "diseñador", "revisar automático". **Ranking explicabilidad: 8/10.** Explicable.

### G. Savings-share check

**Parcial 3/10.** Ahorro tiempo designer cuantificable pero ticket flat es más natural.

---

## 9. Candidato #9 — "Compliance 360" (Enregla Multi-Sede + LOPDP bundle)

### A. Red team attack

**1. Dolor real o ilusión.** Iter 17 argumentó que el buyer (Gerente Legal / Compliance Officer en empresa mediana EC con 5-50 sedes) simultáneamente (a) gestiona permisos municipales + ARCSA + bomberos + ambiental, (b) es sujeto obligado a DPO bajo LOPDP. Dolor consolidado. Consultora de permisos USD 36-90K/año + consultora LOPDP USD 10-36K/año = USD 46-126K/año baseline. Bundle SaaS USD 21-27K/año ahorra USD 25-99K/año. Cuantificable, real. Pero **solo 30-60% de empresas medianas tienen AMBOS dolores simultáneamente** (PyMEs sin sedes físicas no necesitan Enregla Multi-Sede; empresas con sedes pero pocos datos sensibles no necesitan LOPDP).

**2. TTR.** Ciclo enterprise-ish 2-4 meses por comité multi-stakeholder. Primer cliente mes 3-4. USD 3K MRR mes 3-4 con 1-2 clientes bundle. **TTR largo, incompatible con runway A-B.**

**3. Incumbente cierra gap 6 meses.** El bundle "permisos + privacidad" es raro; ningún competidor lo tiene integrado. Vanta/Drata no cubren permisos municipales. Harbor Compliance no cubre LOPDP. **Ventana 24+ meses sin competidor directo.** Bufetes grandes EC (incumbente real del LOPDP, ver §1) pueden agregar módulo permisos pero no son tech.

**4. Distribución owned vs dependiente.** Dependiente de estudios jurídicos + AmCham + cámaras sectoriales + LinkedIn. Cliente tiene Enregla core warm list (50-200 PyMEs que usaron Enregla original) como semilla. Sin warm list, construir canal 3-6 meses. **Distribución 6/10.**

**5. Cliente ejecutor solo en 12 días.** Iter 17 estimó 100-110h (Enregla Multi-Sede 60h reaprovechando base + LOPDP Growth básico 45h). Apretado. DPIA guiado + DPO humano + brechas workflow quedan para v2. **Feasibility 7/10 apretado.**

**6. Savings-share cobrable.** **Sí fuerte.** Ahorro consolidado USD 25-99K/año cuantificable contra facturas de consultoras reemplazadas. Modelo: flat USD 1,799/mes + 10% opcional sobre savings documentados con auditoría anual. Cliente acepta porque convierte fixed cost a variable. **Savings-share 8/10.**

**7. TAM real descontando los que no pagan.** TAM nominal EC empresas medianas con 5+ sedes + datos sensibles: ~500-2,000. Descuentos: (a) 40% es enterprise con OneTrust/SAP GRC instalado, (b) 20% usa bufete bundle y no cambia, (c) 15% ticket insuficiente <USD 1K. **Real direccionable 75-250 × USD 1,799-2,500 = USD 135-625K MRR teórico, realista USD 25-60K MRR = ARR USD 300K-720K base.** Upside USD 1.5-2.5M con enterprise tier USD 3-5K/mes × 10-20 cuentas mes 12.

**8. Copia trivial.** Código copiable en 4-6 semanas. Moat: (a) taxonomía de permisos EC (200-400 tipos, curación 40-80h), (b) plantillas LOPDP CAE, (c) partnership estudios jurídicos. **Moat content + humano, defendible 12-18 meses.**

### B. Veredicto

**HERIDO con 2 condiciones (runway + warm list).**

### C-D. Pivote exacto

1. **Requiere runway D (24+ semanas) para ciclo B2B enterprise-ish.** En runway A-B, el bundle no genera cash-flow oportuno. Incompatible con escenarios cortos.
2. **Requiere warm list Enregla core con 5-15 clientes medianos identificables que cumplen ambos dolores.** Sin warm list, ciclo se extiende a 6-9 meses.
3. Opción B (twin modules) con Multi-Sede como wedge inicial + LOPDP Growth mes 2-3 upsell cross-sell a base instalada Enregla. Reduce complexity inicial.

### F. Explicabilidad

Pitch: "Imagínate que Juan es gerente legal de una cadena de 15 farmacias en Ecuador. Cada mes tiene que gestionar 30 permisos (bomberos, ARCSA, patente) para las 15 sedes, y además la empresa tiene que cumplir la ley nueva de privacidad de datos. Hoy paga USD 5,000 al mes entre 2 consultoras. Mi producto le da ambas cosas en un software por USD 1,800 al mes. Ahorra USD 3,200 por mes."

Jerga: "gerente legal", "ARCSA", "LOPDP". La mamá entiende "cadena de farmacias", "permisos", "privacidad de datos", "software". **Ranking explicabilidad: 6/10.** Comprensible con 1-2 rondas.

### G. Savings-share check

**Sí fuerte 8/10.** Ahorro cuantificable contra facturas de consultoras reemplazadas. Auditoría anual factible.

---

## 10. Candidato #10 — "Privacy-Ops regional LATAM" (6 jurisdicciones hispanas)

### A. Red team attack

**1. Dolor real o ilusión.** Iter 16 reveló que las 6 jurisdicciones tienen ventanas regulatorias frescas 2025-2028: SPDP EC (LIGAPRO/FEF sancionados), SIC Colombia (Circular 002/2024 IA + Ley 2489/2025), NDPA Perú (cronograma DPO por tamaño, medianas nov-2026), APDP Chile (Ley 21.719 dic-2026, multas USD 1.58M), Ministerio Anticorrupción México (disolución INAI marzo 2025, vacío regulatorio, DPO obligatorio), AAIP Argentina (débil enforcement pero adequacy UE). El workflow operativo es 70% igual (Registro Actividades + ARCO + Brechas + DPIA + Contratos encargados). **Dolor agregado masivo.**

**2. TTR.** Ciclo B2B mediano-enterprise 2-4 meses por país. Primer cliente mes 3-4. 6 países en paralelo = 6 primeros clientes mes 3-6. **TTR B2B, no self-serve.** Incompatible con runway A; tight con B-C.

**3. Incumbente cierra gap 6 meses.** Vanta/Drata/OneTrust no cubrirán LATAM 6-país en 24-36 meses (investment no cierra). **Ventana 24+ meses contra global players.** Competencia local: Resguarda Brasil (no-hispano), DeepPrivacy México, DPOnet Brasil, bufetes locales por país. **No hay ningún player multi-país hispano integrado.** Es literalmente el nicho más desierto del shortlist.

**4. Distribución owned vs dependiente.** Dependiente de partnerships con 6 abogados advisors (1 por país), 6-12 estudios jurídicos por país, cámaras sectoriales por país. **Distribución 3/10 sin estructura humana + capital.**

**5. Cliente ejecutor solo en 12 días.** Iter 16 estimó 10-14 semanas paralelas con 3 abogados advisors simultáneos para localizar 3 países (no 6). Para 6 países, 24-36 semanas realistas. **Feasibility 12 días para MVP EC + framework multi-país: 4/10. No factible multi-país en 12 días.** Solo factible si se empieza EC-first + expansión PE/CL mes 3-6 + resto mes 9-12.

**6. Savings-share cobrable.** Idéntico al LOPDP DPOaaS (Candidato #1). Parcial con limitaciones. USD 2-6K/año ahorro cuantificable por cliente. **Savings-share 4/10.**

**7. TAM real descontando los que no pagan.** TAM nominal agregado 370K empresas (Iter 16). Descuentos por país: EC 75-300 real de 500-1,500 nominal, PE 1,000-2,000 real de 10-20K nominal, CL 2,400-4,000 real de 30-50K nominal, MX 15-25K real de 300K nominal, CO 1,500-3,000 real de 10-15K nominal, AR 500-1,000 real de 5-10K nominal. **Real direccionable agregado 20,500-35,300 empresas × USD 400-900/mes = USD 8-32M MRR teórico, realista USD 500K-2M MRR = ARR USD 6-24M 36 meses.** Techo ALTO si se ejecuta multi-país bien.

**8. Copia trivial.** Código copiable. Pero la coordinación de 6 abogados advisors + 6 adapters de plantillas + 6 contractors DPO + relaciones institucionales en 6 países es un moat operacional masivo. **Moat operacional 9/10, moat técnico 3/10.**

### B. Veredicto

**HERIDO con 3 condiciones críticas: runway D+, capital USD 50-100K upfront, execution multi-país de un solo fundador.**

### C-D. Pivote exacto

1. **Empezar EC-first con arquitectura explícitamente multi-país desde día 1** (schema con `country_id`, adapters placeholder para 6 jurisdicciones).
2. **Mes 3-4 levantar seed USD 150-300K** para contratar 2-3 abogados advisors + 1 country lead PE + 1 CL.
3. **Expansión paralela PE+CL mes 4-6, MX+CO+AR mes 9-12.** Realistic timeline: MVP viable multi-país mes 12, tracción USD 500K-1M ARR mes 18-24.

Si las 3 condiciones no se cumplen (sin capital, sin execution bandwidth), **degradar a LOPDP DPOaaS EC+PE+CL triple-wedge del Candidato #1.**

### F. Explicabilidad

Pitch: "Imagínate que Europa tiene GDPR. Latinoamérica tiene 6 leyes de privacidad distintas: Ecuador, Colombia, México, Perú, Chile y Argentina. Cada empresa mediana que opera en 2-3 países tiene que cumplir 2-3 leyes con plantillas distintas, plazos distintos, autoridades distintas. Mi producto es UN SOLO software que cumple las 6 leyes con adaptadores automáticos. La empresa paga USD 800-1,500 por mes y cumple todo."

Jerga: "GDPR", "leyes de privacidad", "adaptadores". La mamá entiende "Europa tiene una ley", "LATAM tiene 6 leyes", "un solo software cumple todas". **Ranking explicabilidad: 6/10.** Comprensible pero requiere conocer el contexto regulatorio LATAM.

### G. Savings-share check

**Parcial.** Ahorro "reemplaza 6 consultoras locales" es cuantificable contra baseline. Modelo híbrido flat + savings-share factible. **Savings-share 6/10.**

---

## 11. Matriz consolidada de veredictos

| # | Candidato | Dolor | TTR | Moat vs incumbente | Distribución | Feasibility 12d | Savings-share | Explicabilidad | Fit cliente | **Veredicto** |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:---:|
| 1 | LOPDP DPOaaS ajustado (EC+PE+CL) | 6 | 5 | 6 | 5 | 7 | 4 | 4 | 6 | **HERIDO** |
| 2 | Shopify→SRI pivotado contador flat-fee | 7 | 7 | 6 | 7 | 6 | 6 | 8 | 7 | **HERIDO** |
| 3 | Radar SRI severo-herido | 6 | 9 | 4 | 6 | 8 | 5 | 8 | 5 | **HERIDO→MUERTO** |
| 4 | Contador Superpowers (Twin) | 6 | 8 | 4 | 6 | 8 | 5 | 7 | 5 | **HERIDO** |
| 5 | PDF Generation API | 6 | 9 | 6 | 8 | 8 | 2 | 9 | 10 | **SOBREVIVE** |
| 6 | Proposal & Scope AI agencies USA/EU | 8 | 8 | 8 | 9 | 9 | 5 | 9 | 10 | **SOBREVIVE** |
| 7 | Designer Claude Code Pack | 6 | 8 | 6 | 9 | 10 | 1 | 7 | 10 | **SOBREVIVE** |
| 8 | UX critique agent on PR preview | 6 | 7 | 8 | 8 | 8 | 3 | 8 | 10 | **SOBREVIVE** |
| 9 | Compliance 360 (Enregla+LOPDP) | 8 | 4 | 9 | 6 | 7 | 8 | 6 | 6 | **HERIDO** |
| 10 | Privacy-Ops regional LATAM | 8 | 4 | 9 | 3 | 4 | 6 | 6 | 6 | **HERIDO→condicional** |

---

## 12. Ranking pre-síntesis ponderado

### 12.1 Fórmula de ranking

Score ponderado = 0.20 · Dolor + 0.15 · TTR + 0.15 · Moat + 0.15 · Feasibility + 0.10 · Explicabilidad + 0.15 · Fit_cliente + 0.10 · Savings-share_viabilidad

### 12.2 Cálculo y ranking

| # | Candidato | Dolor | TTR | Moat | Feas | Explic | Fit | SavShr | **Score** | Rank |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 6 | **Proposal & Scope AI agencies** | 8 | 8 | 8 | 9 | 9 | 10 | 5 | **8.15** | **#1** |
| 5 | **PDF Generation API** | 6 | 9 | 6 | 8 | 9 | 10 | 2 | **7.35** | **#2** |
| 8 | **UX critique agent PR preview** | 6 | 7 | 8 | 8 | 8 | 10 | 3 | **7.15** | **#3** |
| 7 | **Designer Claude Code Pack** | 6 | 8 | 6 | 10 | 7 | 10 | 1 | **7.00** | **#4** |
| 9 | Compliance 360 | 8 | 4 | 9 | 7 | 6 | 6 | 8 | 6.75 | #5 |
| 2 | Shopify→SRI contador flat-fee | 7 | 7 | 6 | 6 | 8 | 7 | 6 | 6.65 | #6 |
| 1 | LOPDP DPOaaS triple-wedge | 6 | 5 | 6 | 7 | 4 | 6 | 4 | 5.60 | #7 |
| 4 | Contador Superpowers | 6 | 8 | 4 | 8 | 7 | 5 | 5 | 6.10 | #8 |
| 10 | Privacy-Ops regional | 8 | 4 | 9 | 4 | 6 | 6 | 6 | 6.10 | #9 |
| 3 | Radar SRI standalone | 6 | 9 | 4 | 8 | 8 | 5 | 5 | 6.35 | #10 |

### 12.3 Observaciones del ranking

1. **Los 4 primeros son todos candidatos V2 nuevos (no del Top V1).** El ranking adversarial prefiere candidatos dev/designer-tools USA/EU con fit_cliente 10/10 + distribución owned + moat de brand designer.

2. **LOPDP DPOaaS (V1 #1) cae a #7.** Razones: TTR largo (5), explicabilidad baja (4), savings-share limitado (4). El ajuste V2 pricing + triple-wedge mejora vs V1 pero no compensa los déficits estructurales.

3. **Radar SRI cae a #10 (último).** Razones: moat bajo (4) contra Siigo probable feature nativo, fit cliente mediocre (5), savings-share operacionalmente limitado (5). La mejor puntuación es TTR (9) pero sin moat ni fit compensa.

4. **Compliance 360 sube a #5.** Savings-share fuerte (8), moat alto (9), pero TTR bajo (4) lo penaliza.

5. **Privacy-Ops regional (#9)** tiene techo ARR más alto del shortlist pero feasibility (4) + distribución (3) lo penalizan severamente. Solo viable con seed funding + 12+ meses timeline.

---

## 13. SOBREVIVIENTES (3-5 Top finalistas)

**Top 5 finalistas recomendados para Iter 20 de síntesis final:**

### #1 — Proposal & Scope AI para design/dev agencies USA/EU (SOBREVIVE, score 8.15)

Insight clave: **el cliente ES el buyer ideal, habita la tribu agencies/design nativamente, y el flat pricing workspace (USD 99-199/mes unlimited seats) ataca el modelo per-seat de PandaDoc/Qwilr sin que ellos puedan responder sin canibalizar su pricing.**

### #2 — PDF Generation API "React Email for PDFs" (SOBREVIVE, score 7.35)

Insight clave: **el gap "React Email para PDFs" requiere taste de diseñador + ejecución técnica dev simultáneamente, combinación rara en el ecosistema. Cliente tiene ambas. Distribución HN + Twitter + PH owned.**

### #3 — UX critique agent on PR preview deploys (SOBREVIVE, score 7.15)

Insight clave: **cero competencia directa hoy. Categoría naciente. Primer-mover en "AI UX review" puede tomar el slot antes de que Vercel/Figma entren. Fit perfecto con cliente designer-dev.**

### #4 — Designer Claude Code Pack + paid expansion (SOBREVIVE condicional, score 7.00)

Insight clave: **apuesta asimétrica con marketplace oficial Anthropic auto-update 10M+ users. Downside limitado (30-40h trabajo), upside asimétrico si Anthropic activa paid plugins en 6-12 meses. El autor del plugin #1 en sub-categoría monetiza instantly.**

### #5 — Compliance 360 (HERIDO salvable con runway D+, score 6.75)

Insight clave: **bundle "permisos + privacidad" es raro, ningún competidor lo tiene integrado. Savings-share cuantificable USD 25-99K/año. Requiere runway 24+ semanas + warm list Enregla core.**

---

## 14. HERIDOS con pivote que los salva

### Herido #1 — LOPDP DPOaaS triple-wedge EC+PE+CL (score 5.60, rank #7)

**Pivote que lo salva:** pricing reformulado escalonado por segmento (Solo USD 99-299 + Growth USD 499 + Pro USD 899 + Enterprise USD 2-4K) + targeting segmentado por ola (freelance mes 1-3 → salud mes 3-6 → financiero mes 6-12) + abogado CAE advisor con responsabilidad compartida desde día 0 + seguro E&O USD 500K desde mes 3. Runway requerido: D+ (24+ semanas) o pre-seed USD 20-30K para setup humano.

Si se aplican los 3 pivotes, sube a score ~7.2 y entra al Top 5. Si no, queda como #7.

### Herido #2 — Shopify→SRI pivotado contador flat-fee + Tiendanube multi-país (score 6.65, rank #6)

**Pivote que lo salva:** vender al contador-de-e-commerce flat-fee (20-50 tiendas bajo gestión) como tool interna, NO al merchant directo. Pricing USD 79-149 workspace + USD 19/tienda + revenue-share 30-40%. Expansión Tiendanube AR+MX+CO desde mes 2-3.

Si se aplica el pivote, sube a score ~7.3 y empata con PDF API en #2-3. Si se mantiene V2 shortlist original (merchants directos), queda #6.

---

## 15. MUERTOS con razón

### Muerto #1 — Radar SRI standalone (score 6.35, rank #10)

**Razón insalvable:** (a) Siigo probablemente ya lanzó alertas de anulación nativas entre nov-2025 y mar-2026 (3-9 meses tras resolución NAC-DGERCGC25-00000017), verificable en 2-3 horas y si se confirma el producto está muerto día 1. (b) Moat técnico inexistente (2-3 semanas de copy). (c) Fit cliente bajo (5/10 — cliente no es contador, out-group friction masivo). (d) Economía del contador revenue-share no cierra (30-50% upsell adopción, no 100%).

El Contador Superpowers (Twin) es variante del Radar que hereda los mismos problemas estructurales sin resolverlos.

### Muerto #2 — Privacy-Ops regional LATAM 6-país (score 6.10, rank #9)

**Razón insalvable para 12 días:** requiere 24-36 semanas para execution multi-país + USD 50-100K capital upfront para 3-6 abogados advisors + 6 contractors DPO + country leads. **No es producto de 12 días de Claude Code de un solista**; es producto Seed Series A con equipo 5-10 personas. Degradado a opción de largo plazo post-seed, no elegible para Top 3 pre-síntesis.

### Muerto #3 — Contador Superpowers (Twin) como Top 3 (score 6.10, rank #8)

**Razón insalvable:** Iter 17 le asignó score 9.4 bajo la asunción de que Siigo no competía. Con corrección del ataque Iter 12 (Siigo Contador tier ya existe + probablemente lanzó feature nativo de anulaciones), el bundle se ve como "wannabe de Siigo Contador" desde día 1. Moat técnico 4/10. Posicionamiento directo competitive con incumbente 43K usuarios. **El bundle no resuelve los problemas estructurales del Radar standalone; los hereda con mayor ARPU.**

---

## 16. Recomendación tentativa para Iter 20

### 16.1 El #1 tentativo: Proposal & Scope AI para design/dev agencies USA/EU

**Por qué:** score adversarial más alto (8.15), fit cliente 10/10 (cliente ES el buyer), distribución owned (design Twitter, PH, IndieHackers, Bureau of Digital, agency-influencer partnerships), flat pricing workspace como moat estratégico no-copiable por incumbentes sin canibalizar pricing propio, TTR razonable (30-60 días a USD 3K MRR), feasibility 9/10 pure code + Claude API, ventana 12-18 meses, TAM USD 5-10M ARR realista, explicabilidad 9/10.

### 16.2 Top 3 final tentativo

1. **Proposal & Scope AI agencies USA/EU** (score 8.15) — SOBREVIVE
2. **PDF Generation API "React Email for PDFs"** (score 7.35) — SOBREVIVE
3. **UX critique agent on PR preview deploys** (score 7.15) — SOBREVIVE

### 16.3 Alternativos según runway del cliente (ver Iter 18)

- **Si runway A (< 6 sem):** ninguno funciona como SaaS puro; consultoría productizada + side-project. Fuera del Top 3 formal.
- **Si runway B (6-12 sem):** mantener Top 3 ranking pero priorizar Proposal AI por combo dolor + ticket + fit cliente. PDF API como #2 por TTR rápido self-serve.
- **Si runway C (12-24 sem):** Top 3 final aplica como está.
- **Si runway D+ (24+ sem):** agregar Compliance 360 como #4 por moat alto + savings-share fuerte; agregar LOPDP triple-wedge como #5 si cliente acepta setup humano USD 20-30K.
- **Si side-project E:** degradar Proposal AI (requiere 40h/semana sustained) + elevar Designer Claude Code Pack + PDF API (low-touch, compatible con part-time).

### 16.4 Hedge combinado opcional

**"PDF API + Designer Claude Code Pack"** como 2 productos paralelos compartiendo audiencia dev-designer Twitter y canales HN/PH. 30-50% infra compartida. Costo incremental del Pack: 30-40h adicionales. Permite diversificar monetización (PDF API usage-based paid vs Pack free-with-paid-expansion). Recomendable para runway C-D.

---

## 17. La pregunta más incómoda que Iter 20 debe responder al cliente

**¿El cliente ES realmente un UX/UI designer con audience construida en Twitter/LinkedIn/Dribbble/GitHub, o es un UX/UI designer con 12 años de experiencia en Ecuador SIN audience digital global, donde la distribución "design Twitter" significa construir audience desde cero durante 3-6 meses antes de que el producto tenga tracción?**

Esta pregunta es decisiva porque:

1. **Los 4 candidatos SOBREVIVIENTES del shortlist (Proposal AI, PDF API, UX critique, Designer Pack) asumen distribución en design Twitter + HN + Product Hunt + IndieHackers como canal PRINCIPAL.** Si el cliente no tiene audience previa, construirla consume 3-6 meses antes de primer pagador significativo, lo que invalida la asunción TTR.

2. **Si el cliente NO tiene audience global:** el fit_cliente 10/10 de los 4 SOBREVIVIENTES se degrada a 6-7/10 (dominio técnico sí, audience no). En ese caso, el ranking se invierte: LOPDP DPOaaS triple-wedge (distribución dependiente pero localizada en redes LinkedIn DPO EC + partnerships estudios jurídicos EC, accesible desde conocimiento local) vuelve al #1 por default; Proposal AI cae a #3-4 porque construir audience USA/EU como founder ecuatoriano sin presencia previa toma 6-12 meses.

3. **Si el cliente SÍ tiene audience:** el Top 3 tentativo aplica y la estrategia es "ir global USD day 1 con productos designer-dev". Runway requerido C-D.

4. **Si el cliente tiene audience PARCIAL** (LinkedIn EC + Twitter pequeño sin reach USA/EU): la estrategia óptima es híbrida — arrancar con un producto accesible desde warm list EC (Shopify→SRI pivotado contador flat-fee, score 6.65) para cash inmediato + side-project Proposal AI mes 3-6 para construir audience USA/EU gradualmente.

**La respuesta del cliente a esta pregunta reordena el Top 3 de forma determinante.** Iter 20 NO debe proceder sin respuesta honesta a esta pregunta. Si el cliente responde "tengo audience" sin tenerla realmente, el plan fracasa por asunción errada. Si responde "no tengo audience" con honestidad, el shortlist se reordena a favor de candidatos LATAM-local con distribución accesible desde conocimiento del cliente (LOPDP triple-wedge, Compliance 360, Shopify→SRI pivotado).

**Pregunta secundaria no-menos-incómoda:** ¿cuánto runway real tiene el cliente (Iter 18 pregunta incómoda original sin resolver)? Si runway A-B, ningún SOBREVIVIENTE SaaS puro funciona; consultoría productizada gana. Si C, Top 3 aplica. Si D+, agregar hedge con Compliance 360 o LOPDP triple-wedge.

**Las dos preguntas son conjuntas.** Cliente debe responder AMBAS antes de Iter 20.

---

## 18. TL;DR — 12 bullets

### 5 SOBREVIVIENTES ranked
1. **Proposal & Scope AI para design/dev agencies USA/EU** — score 8.15. Fit cliente 10/10, flat pricing workspace como moat estratégico, TTR 30-60 días, TAM USD 5-10M ARR realista.
2. **PDF Generation API "React Email for PDFs"** — score 7.35. Gap rare (taste designer + ejecución técnica dev), distribución HN/Twitter/PH owned, USD global day 1.
3. **UX critique agent on PR preview deploys** — score 7.15. Cero competencia directa, categoría naciente, fit cliente 10/10, primer-mover.
4. **Designer Claude Code Pack + paid expansion** — score 7.00. Apuesta asimétrica marketplace Anthropic 10M+ users, downside 30-40h trabajo, upside si paid plugins activan.
5. **Compliance 360 (Enregla Multi-Sede + LOPDP bundle)** — score 6.75. Moat alto, savings-share fuerte USD 25-99K/año, requiere runway D+ y warm list Enregla.

### 3 MUERTOS con razón
- **Radar SRI standalone** — probablemente Siigo ya lanzó alertas nativas 2025-2026, fit cliente bajo 5/10 out-group friction, moat 2-3 semanas copy.
- **Privacy-Ops regional LATAM 6-país** — requiere 24-36 semanas + USD 50-100K capital + execution team 5-10 personas; no es producto 12-días solista.
- **Contador Superpowers (Twin) como Top 3** — posicionamiento directo competitive con Siigo Contador (43K usuarios + 30 años), hereda problemas estructurales del Radar standalone con mayor ARPU pero mismo moat frágil.

### 2 HERIDOS salvables
- **LOPDP DPOaaS triple-wedge EC+PE+CL** — sobrevive con pricing reformulado escalonado (USD 99-899) + targeting segmentado por ola + abogado CAE advisor + seguro E&O + runway D+. Si se aplican los 3 pivotes, sube a score ~7.2.
- **Shopify→SRI pivotado contador flat-fee + Tiendanube multi-país** — sobrevive vendiendo al contador-de-e-commerce flat-fee (no al merchant directo) con pricing workspace USD 79-149 + USD 19/tienda + revenue-share 30-40% + expansión Tiendanube AR+MX+CO.

### 1 Recomendación tentativa de #1 final
**Proposal & Scope AI para design/dev agencies USA/EU** es el #1 tentativo para Iter 20, CON LA CAVEAT de que depende enteramente de que el cliente tenga audience previa en design Twitter / LinkedIn USA-EU / Product Hunt / IndieHackers / GitHub. Sin audience previa, la distribución owned se convierte en dependiente (construir audience 3-6 meses) y el ranking se invierte a favor de candidatos LATAM-local accesibles desde warm list del cliente.

### 1 Pregunta abierta que el cliente debe responder
**¿El cliente tiene audience digital global real (Twitter/LinkedIn USA-EU/PH/GitHub) construida pre-existente, o es un UX/UI designer ecuatoriano local sin presencia internacional?** La respuesta reordena el Top 3 determinantemente: con audience, Proposal AI #1 + PDF API #2; sin audience, LOPDP DPOaaS triple-wedge #1 + Shopify→SRI contador flat-fee #2 (candidatos LATAM accesibles desde conocimiento local). Iter 20 NO debe proceder sin respuesta honesta.

---

**Fin V2 Iter 19.**

**Word count:** ~11,200 palabras.

**Próxima acción:** V2 Iter 20 toma la respuesta del cliente a las 2 preguntas abiertas (audience global sí/no + runway A-E) y produce síntesis final con Top 3 definitivo + deep dive + HTML companion con mockups y "explícamelo como si tuviera 10 años" según `_user-explain-note.md`.
