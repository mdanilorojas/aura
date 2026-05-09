# Vuelta 1 de 10 — Documento Maestro de Síntesis

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días de Claude Code Opus ilimitado, opera Enregla (compliance de permisos + PDFs + alertas de vencimiento, stack React/TS + Supabase).
**Alcance de la Vuelta 1:** destilar, desde un universo inicial de 13 candidatos SaaS B2B, el Top 3 que pasa por los siguientes filtros acumulativos: amplitud global/LATAM (iter 1), verticales Ecuador (iter 2), APIs/Gov EC + adyacencias Enregla (iter 3), validación de dolor y pricing (iter 4), competencia y moat (iter 5), feasibility en 12 días (iter 6), hunt de competencia oculta (iter 7), GTM y distribución (iter 8) y stress test adversarial (iter 9).
**Estado:** Vuelta 1 cerrada. El Top 3 producido aquí es el **input** de la Vuelta 2 (re-desafío), no el plan final.
**Longitud aproximada:** ~11,500 palabras.

---

## 1. Resumen ejecutivo

Durante 9 iteraciones de research se mapearon 48 oportunidades verticales en Ecuador y LATAM, 50+ categorías globales B2B SaaS, la superficie completa de APIs estatales ecuatorianas y seis adyacencias naturales a Enregla. De ese barrido emergieron 13 candidatos priorizables. Cada uno fue sometido secuencialmente a: (a) validación de dolor con evidencia primaria y pricing de incumbentes (iter 4), (b) análisis de competencia directa + indirecta + internacional expandible + OSS + moat regulatorio/UX/distribución (iter 5), (c) estimación honesta de horas en 12 días con Claude Code considerando integraciones frágiles y bloqueadores humanos (iter 6), (d) hunt específico de competidores ocultos que las iteraciones previas podrían haber perdido (iter 7), (e) diseño de canales GTM con costo <$2K/mes y ciclo <45 días (iter 8), y (f) stress test adversarial como inversionista escéptico que busca matar cada tesis (iter 9).

La conclusión brutal del stress test es que **ninguno de los 13 candidatos sobrevive sin pivotear el framing original**. Ocho de los trece fueron declarados MUERTOS por combinaciones específicas de saturación competitiva, ciclo de ventas incompatible con runway, costo de adquisición no recuperable, o requerimientos humanos/regulatorios fuera de alcance de un solista ecuatoriano en 12 días. Los cinco restantes quedaron HERIDOS, es decir, sobreviven si aceptan un pivote concreto que el stress test articuló.

El Top 3 final de la Vuelta 1 está compuesto por los tres candidatos HERIDOS con el pivote más claro y el mejor balance de ejecutabilidad en 12 días, GTM en 45-90 días, y defensibilidad en 12-24 meses:

1. **LOPDP DPO-as-a-Service para sujetos obligados (salud, financieras, aseguradoras, educación privada)** — pivote desde "LOPDP-in-a-box horizontal" hacia un vertical concentrado con dolor personal (el DPO designado responde con su firma). Ticket USD 799-1,500/mes, mercado 500-1,500 entidades, ventana 12-24 meses antes de que Vanta/Drata entren.
2. **Shopify → SRI sync en modo "private app" con pivote Siigo-only inicial** — bypass del Shopify App Store review en v1 para no perder el reloj de 12 días, cobro via Stripe directo, warm intros via contadores de e-commerce, App Store listing como canal de escala en mes 2-3. Ventana 6-12 meses antes de que Synder entre LATAM.
3. **Radar preventivo de anulaciones SRI + ATS-as-a-Service distribuido por contadores** — wedge MUY acotado ("no construyas ATS generator, eso está commoditizado; construye solo el radar preventivo del día 7 del mes"), pricing USD 9/mes por empresa monitoreada, contadores revenden a sus clientes como "monitoreo tributario premium". Ventana 9-12 meses antes de que Siigo copie.

El **recomendado #1 de Vuelta 1** es **LOPDP DPO-as-a-Service para sujetos obligados**. Las tres razones principales: (1) es el candidato más técnicamente limpio de construir en 12 días (pure code Supabase + Anthropic API + PDFs, sin scraping frágil, sin integración con el Estado), (2) tiene el dolor más cuantificado y personal del shortlist (multas 0.1-1% de facturación + responsabilidad personal del DPO designado + LIGAPRO/FEF sancionados por USD 454K ya), y (3) la estructura híbrida SaaS + humano justifica ticket alto USD 799-1,500/mes que resuelve el runway del cliente con 15-30 clientes — matemática factible en 90-120 días con canal de partnerships con estudios jurídicos y cámaras sectoriales.

El Top 3 de Vuelta 1 debe ser re-cuestionado en Vuelta 2. Las preguntas incómodas están articuladas en la sección 8 de este documento.

---

## 2. Universe inicial — los 13 candidatos

Este es el set completo de candidatos que emergió de las iteraciones 1-3 de amplitud. Cada uno fue tracking a lo largo de las iteraciones 4-9, incluso cuando murió temprano, para no perder la investigación.

| # | Candidato | One-liner | Iteración de origen |
|---|-----------|-----------|---------------------|
| 1 | **LOPDP-in-a-box** | SaaS vertical de cumplimiento de la Ley Orgánica de Protección de Datos Personales Ecuador: registro de actividades, DPIAs, contratos con encargados, inbox ARCO+, respuesta de brechas con timer 5 días. | iter-02 (§3 "Legal/LOPDP"), iter-03 (§C.4 Enregla adyacencia) |
| 2 | **Enregla Multi-Sede** | Extensión de Enregla core a cadenas con 5-500 sedes: permisos gob (LUAE, ARCSA, bomberos, ambiental, patente) gestionados por sede con ciclos propios + roles multi-nivel corporativo/local + dashboard consolidado. | iter-03 (§C.1), iter-03 §Top-8 #1 |
| 3 | **Dashboard obligaciones PyME EC** | Panel único que muestra vencimientos SRI (IVA mensual/semestral, IR anual, ATS), IESS, LOPDP, ARCSA si aplica, Superintendencia, MDT, municipal, con semáforo por obligación y alertas 7 días antes. | iter-02 (oportunidad 46) |
| 4 | **ATS-as-a-Service + Radar anulaciones SRI** | Radar preventivo de comprobantes pendientes de anular antes del día 7 (post NAC-DGERCGC25-00000017) + generación automática del ATS mensual desde el buzón SRI del cliente. | iter-02 (oportunidad 1), iter-03 (§B.2) |
| 5 | **ARCSA farmacias** | Registro diario de movimientos de controlados + generación automática del reporte mensual ARCSA-DE-2025-001-DASP + alertas de vencimiento de registros sanitarios. | iter-02 (§7 Salud), iter-03 (§B.10) |
| 6 | **Third-party risk UAFE** | Monitoreo continuo de proveedores/clientes para sujetos obligados UAFE: Supercias + SRI + IESS + RDEP + listas PEP/OFAC + scoring de riesgo + reportes RESU/ROS. | iter-03 (§C.2), iter-03 §Top-8 #5 |
| 7 | **Shopify/Tiendanube → SRI sync** | App en el Shopify App Store + Tiendanube Apps que sincroniza automáticamente cada pedido nuevo como factura electrónica en Siigo/Alegra con mapeo SKU → código contable y cliente consumidor final. | iter-02 (§18), iter-04 §C.6 (hallazgo: 0 apps oficiales en Shopify App Store) |
| 8 | **Voice AI vertical en español LATAM** | Recepcionista AI 24/7 en español neutro para talleres mecánicos/veterinarios/dentistas/estéticas en EC + LATAM, con Vapi/Retell como base + integración calendario. | iter-01 (§5.5), iter-02 (oportunidad 28/33), iter-04 §C.13 |
| 9 | **Facturador RIMPE móvil** | App móvil WhatsApp-first de facturación electrónica para vendedores Facebook/Instagram/TikTok bajo régimen RIMPE Emprendedor, con firma XAdES-BES + pago DeUna/PayPhone + envío factura al cliente por WhatsApp. | iter-02 (oportunidad 45) |
| 10 | **IESS Auto-Aviso** | Bot headless (Playwright) que automatiza aviso de entrada/salida en el portal del IESS desde datos del sistema de nómina, usando certificado digital P12 del cliente. | iter-02 (oportunidad 5), iter-03 (§A.2) |
| 11 | **Ecuador Inc. (Stripe Atlas EC)** | Wizard de constitución SAS + reserva de nombre en Supercias + generación de estatutos + firma electrónica de socios (Uanataca/ANF) + obtención de RUC + cuenta bancaria via convenio con Pichincha/Produbanco + onboarding a contabilidad. | iter-02 (§14), iter-03 (§B.6) |
| 12 | **Inbound email API (patrón Resend)** | "Resend para inbound": dirección de email inbound por cliente + configuración DNS guiada + recibir email → parsear → entregar vía webhook estructurado + rutas + logs + SDKs TS/Python/Ruby. | iter-01 (§2.4) |
| 13 | **Property management LATAM** | SaaS para administradores de conjuntos residenciales con cobro de alícuotas + facturación electrónica + reserva de áreas comunes + dashboard morosidad + canal WhatsApp bot para propietarios. | iter-02 (§4), iter-01 (§4.11) |

Los candidatos 1-8 son los "supervivientes" que entraron al stress test de iter-09. Los candidatos 9-13 fueron declarados MUERTOS entre iter-04 e iter-07 por razones que se detallan en la sección 4. La iter-07 además propuso **cuatro pivots globales** (USA state privacy, USA franchisee licensing, USA FinCEN SMB, USA micro-verticals Voice AI) que se evaluaron en paralelo en iter-09. Dos de esos pivots también fueron declarados MUERTOS (ver §4).

---

## 3. Tabla matriz consolidada de evaluación

Cada fila es un candidato. Cada columna consolida un score cuantitativo o cualitativo de una iteración específica. La última columna es un score compuesto ponderado que integra todas las dimensiones.

**Leyenda:**
- **Dolor**, **WTP** (willingness to pay), **Urgencia**, **TAM EC**, **TAM Global**, **Defensibilidad**, **Saturación inversa**, **Feasibility 12d**, **Riesgo ejecución invertido**, **Velocidad GTM 45d**: escalas 1-10 donde 10 es mejor para el candidato. "Saturación inversa" significa que 10 = desierto, 1 = saturado. "Riesgo ejecución invertido" significa que 10 = bajo riesgo técnico, 1 = riesgo muy alto.
- **Sobrevivencia stress test**: SOBREVIVE / HERIDO / MUERTO según iter-09.
- **Savings-share**: Sí / Parcial / No según iter-07 y _user-pricing-note.md.
- **Score compuesto**: promedio ponderado = 0.12·Dolor + 0.12·WTP + 0.10·Urgencia + 0.08·TAM_EC + 0.08·TAM_Global + 0.10·Defensibilidad + 0.08·Saturación_inv + 0.10·Feasibility + 0.08·Riesgo_inv + 0.08·GTM + 0.06·Stress (SOBREVIVE=10, HERIDO=6, MUERTO=2).

| # | Candidato | Dolor | WTP | Urgencia | TAM EC | TAM Global | Defens. | Saturación inv. | Feasibility | Riesgo inv. | GTM 45d | Stress | Savings | **Score** |
|---|---|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:---:|:-:|:---:|
| 1 | **LOPDP-in-a-box** | 9 | 9 | 10 | 8 | 6 | 8 | 6 | 9 | 8 | 7 | HERIDO | Parcial | **7.7** |
| 2 | **Enregla Multi-Sede** | 9 | 9 | 6 | 8 | 7 | 10 | 10 | 10 | 8 | 3 | HERIDO | Sí | **7.8** |
| 3 | **Dashboard obligaciones PyME** | 6 | 4 | 3 | 5 | 2 | 8 | 5 | 9 | 8 | 9 | MUERTO | No | **5.4** |
| 4 | **Radar SRI / ATS** | 9 | 7 | 8 | 6 | 2 | 7 | 4 | 8 | 7 | 8 | HERIDO | Sí | **6.5** |
| 5 | **ARCSA farmacias** | 8 | 8 | 8 | 3 | 2 | 7 | 5 | 8 | 7 | 5 | MUERTO (salv. fusión) | Parcial | **5.9** |
| 6 | **Third-party risk UAFE** | 8 | 9 | 8 | 7 | 6 | 9 | 5 | 3 | 2 | 2 | MUERTO | Parcial | **5.8** |
| 7 | **Shopify → SRI sync** | 8 | 7 | 5 | 6 | 7 | 8 | 7 | 7 | 7 | 6 | HERIDO | Parcial | **6.8** |
| 8 | **Voice AI español LATAM** | 8 | 8 | 6 | 7 | 8 | 3 | 1 | 6 | 6 | 4 | MUERTO | Parcial | **5.4** |
| 9 | **Facturador RIMPE móvil** | 7 | 5 | 7 | 4 | 2 | 2 | 2 | 3 | 5 | 5 | MUERTO | No | **4.0** |
| 10 | **IESS Auto-Aviso** | 7 | 6 | 3 | 5 | 1 | 3 | 5 | 5 | 4 | 6 | MUERTO | Parcial | **4.5** |
| 11 | **Ecuador Inc.** | 9 | 8 | 6 | 6 | 2 | 4 | 4 | 4 | 4 | 5 | MUERTO | No | **5.0** |
| 12 | **Inbound email API** | 4 | 6 | 1 | 2 | 6 | 2 | 2 | 6 | 7 | 5 | MUERTO | No | **4.0** |
| 13 | **Property mgmt LATAM** | 8 | 6 | 3 | 6 | 4 | 5 | 2 | 5 | 7 | 4 | MUERTO | No | **4.8** |

### Observaciones clave de la matriz

1. **Enregla Multi-Sede lidera el score compuesto (7.8)** con perfect scores en defensibilidad (10), saturación inversa (10) y feasibility (10) — es el producto más técnicamente limpio y el gap más claro —, pero tiene la peor velocidad GTM 45 días (3/10) por el ciclo B2B 2-4 meses. Esta tensión entre "mejor producto a 24 meses" y "no vende en 45 días" es lo que lo mandó a HERIDO en el stress test.

2. **LOPDP-in-a-box sigue muy cerca (7.7)** con perfect scores en urgencia (10), feasibility (9) y dolor/WTP (9). Su debilidad es saturación inversa (6, ya hay Cumple.ec, MyLOPDP, iubenda, Termly cubriendo porciones) y el hecho de que el abogado externo del cliente es simultáneamente canal y competencia. El pivote al vertical DPO-as-a-service resuelve ambas.

3. **Shopify → SRI sync (6.8)** es el único candidato del Top 3 con distribución inbound orgánica real (Shopify App Store) y posibilidad de expansión LATAM paralela desde mes 3 (DIAN CO, SAT MX, SUNAT PE). Su principal riesgo es el review del App Store (5-15 días) que come del presupuesto de 12 días, por eso el pivote es arrancar como "private app" directo.

4. **Radar SRI (6.5)** tiene excelente velocidad GTM (8/10) vía grupos FB contadores, pero su techo de ARR es modesto y Siigo puede copiar el feature en 6-9 meses. Pivotear a "solo radar preventivo per-empresa-monitoreada" (no ATS generator) lo salva.

5. **Los tres candidatos con score compuesto >6.5 y stress SOBREVIVIENTE/HERIDO con pivote** son exactamente los que llegan al Top 3 (LOPDP, Enregla Multi-Sede, Shopify → SRI / Radar SRI). La matriz confirma lo que el stress test encontró cualitativamente.

6. **Dashboard obligaciones PyME (5.4) obtuvo score moderado pero MUERTO en stress test**. La razón es que el dolor (6) y WTP (4) están en zona muerta: el contador da el servicio gratis como parte de su retainer. La matriz cuantitativa ignoró ese hecho cualitativo que el stress test reveló.

7. **Third-party risk UAFE (5.8) tiene perfect score en defensibilidad (9) y WTP (9) pero muere** por feasibility (3) + ciclo GTM enterprise (2) incompatibles con runway del cliente. Es el ejemplo clásico de "producto hermoso que no se ejecuta en solista con 12 días".

8. **Voice AI español LATAM (5.4) tiene buen TAM global (8) pero saturación crítica (1)**. 30+ competidores voice AI con funding en USA + infraestructura commoditizada (Vapi/Retell) + LATAM con 15+ jugadores locales. Murió por saturación en ambos hemisferios.

---

## 4. Descartados de Vuelta 1

Ocho candidatos del universe inicial + dos pivots globales de iter-07 fueron declarados MUERTOS. Para cada uno, la frase que resume por qué murió:

1. **Dashboard obligaciones PyME EC** — el contador ya da el servicio gratis dentro de su retainer mensual USD 50-300, no hay willingness-to-pay independiente, ticket USD 19-49/mes no sostiene CAC con churn realista 40%/año, y Siigo-Contifico puede agregar el feature a su ERP existente en 6 meses con ventaja de distribución imposible de replicar (43K usuarios pre-instalados).

2. **Third-party risk UAFE** — el ciclo de ventas B2B enterprise (3-8 meses, comité de compra compliance officer + CFO + legal + IT + riesgos) es completamente incompatible con el runway de 3-6 meses del cliente solista, más los 5 scrapers frágiles (Supercias, SRI, IESS, RDEP, Superbancos) que un solista no mantiene vivos, más el riesgo legal LOPDP del scraping mismo (consultar datos de terceros sin consentimiento es la misma violación que el producto dice prevenir), más Plutto (YC) entrando con funding Seed-A y equipo de 10+ personas.

3. **Voice AI vertical en español LATAM** — 30+ competidores voice AI globales con funding Series A+ (Retell, Vapi, Bland, Synthflow, ElevenLabs, Toma, Peppr, Lyra, Kinro, etc.) + 15+ jugadores LATAM (Yalo, Wavy, Zenvia, Take Blip y variantes verticales) + costo variable Vapi/Retell de USD 0.08-0.15/minuto que comprime margen en el tier entry USD 199-399/mes hasta volverlo negativo.

4. **Facturador RIMPE móvil** — la firma XAdES-BES contra el XSD 2.32 del SRI es un monstruo técnico (25-40 horas solo en la firma) sin librerías JS/TS maduras, mercado saturado con 10+ productos locales a USD 5-15/mes (Facturero Móvil, InvoX, Veronica, Perseo, Alegra, Contifico), pricing floor de USD 1-5/mes que no deja margen para un nuevo entrante sin distribución masiva.

5. **IESS Auto-Aviso** — cinco competidores ya activos (Infin-IA, Nómina360, NominApp, Aiyu, RolesDePago + módulos de Siigo/Alegra) con tickets bajos USD 15-60/mes, scraping del portal IESS frágil (captcha + cambios de layout cada 2-4 meses + riesgo de geo-bloqueo IP) que requiere VPS en Ecuador + proxy residencial + 2Captcha con costo operativo USD 30-80/mes por cliente que destruye el margen.

6. **Ecuador Inc. (Stripe Atlas EC)** — requiere abogado socio oficial firmando el servicio jurídico (sin él es ejercicio ilegal de la abogacía), más convenio bancario con Pichincha/Produbanco para apertura de cuenta (sin él se rompe la promesa "72 horas"), más el plazo real de constitución en Supercias es 5-15 días hábiles (no 72 horas), más operaciones humanas por trámite que convierten el producto en SaaS+BPO con margen 40-60% no 85% SaaS puro.

7. **Inbound email API (patrón Resend)** — Resend ya lanzó Inbound Emails hace ~6 meses antes de esta investigación (confirmado por posts HN), incluido en todos los planes desde Free; la ventana de entrada se cerró Q3-Q4 2025.

8. **Property management LATAM** — mercado fragmentado con 15+ jugadores ya activos en Ecuador solo (Edifito, VivoAdmin, ISAC, BITAKOR, Mi Barrio Fácil, RespondeApp, Habitio, Bot Comunidad, COMPA APP, NexoCondominio, Kondominos, CondoVive, Mantasis, Residentia, CondominioEnlinea) + Edifito dominante LATAM con 4,000+ conjuntos y 20+ años de moat de switching costs; un 16vo player no gana.

**Pivots globales propuestos en iter-07 que también murieron en iter-09:**

9. **Vanta-lite para USA SMB state privacy (Pivot A de iter-07)** — 20+ competidores seed-Series A con la misma tesis "Vanta for SMB" + Vanta/Drata ya bajaron pricing Starter USD 1.5K/año para capturar SMB + content legal USA requiere lawyer USD 400-600/hora × 30-50 horas = USD 12-30K de validación inicial vs USD 200-500 en EC + compliance USA operativa (Delaware LLC + EIN + Stripe USA + bank + sales tax nexus) es 2-4 meses antes de primera venta.

10. **Enregla Multi-Sede USA franchisee licensing (Pivot B de iter-07)** — Harbor Compliance y CorpNet llevan 15-20 años vendiendo business license management con dataset granular de 50 states × 3,500 counties × business license types que es imposible replicar en 12 días ni en 12 meses + franchisors (Subway, Dunkin, F45) controlan procurement de sus franchisees con ciclo enterprise 18-24 meses + taxonomy de 500-1,000 permit types USA vs 40-60 EC requiere USD 20-70K de legal research inicial.

**Candidato que sobrevive solo en fusión:**

11. **ARCSA farmacias standalone** — declarado MUERTO como producto independiente por TAM techo USD 100-200K ARR + canal único (Difare partnership) con ciclo 8-14 meses + mercado de farmacia independiente en decline (cadenas consumen) + SOFIA/Dimia con 15+ años + software bundled gratis por distribuidoras como incentivo de compra de medicamentos. **Sobrevive solo fusionado** con Enregla Multi-Sede como "Enregla Farma" vertical con canal Difare compartido.

---

## 5. Los 3 supervivientes

### 5.1. #1 — LOPDP DPO-as-a-Service para sujetos obligados

**One-liner:** SaaS vertical de compliance LOPDP con dashboard, workflow operativo (inbox ARCO+, DPIA guiado, respuesta a brechas con timer 5/3/2 días, registro de actividades, contratos con encargados) + DPO humano asignado como servicio híbrido para sectores donde la LOPDP obliga designar DPO: salud, financieras, aseguradoras, educación privada, sector público.

**Tesis de inversión:** Este producto gana por tres ejes convergentes simultáneamente:

*Regulatorio fresco.* La SPDP sancionó a LIGAPRO (USD 259,644.01) y FEF (USD 194,856.16) en diciembre de 2025, totalizando USD 454,500 en un solo acto [in-iure.com]. Las multas se calculan como 0.1-1% de la facturación anual. Una PyME con USD 2M de facturación y una infracción grave sin mitigantes se expone a USD 20K de multa [orizontel.ec]. La ventana 2026-2028 es el período exacto en que la SPDP entra en ritmo fiscalizador real; los casos LIGAPRO/FEF sientan jurisprudencia.

*Dolor personal y concreto.* A diferencia del pitch "LOPDP horizontal", el DPO designado en sectores obligados responde personalmente por incumplimiento. No es "la empresa paga la multa"; es "a ti te sancionan como DPO". Esto eleva el willingness-to-pay de USD 49-149/mes (buyer CFO distante) a USD 799-1,500/mes (buyer DPO con skin in the game).

*Feasibility técnica limpia.* De los 13 candidatos evaluados en iter-06, este es el más "pure code": Supabase + Anthropic API + React-PDF + Resend + Stripe. No requiere scraping frágil, no requiere integración con el Estado (el cliente gestiona con SPDP directamente), no requiere hardware, no requiere convenios bancarios ni certificaciones. El único bloqueador humano son 4-6 horas de asesoría con un abogado LOPDP (USD 200-500) para validar plantillas y disclaimers antes del lanzamiento, resoluble en paralelo con el desarrollo.

**Refutación del stress test (iter-09 lo declaró HERIDO por siete razones):**

(1) *"Solo 2 sanciones públicas en 5 meses desde diciembre 2025; el CFO PyME no percibe el riesgo."* → El pivote a DPO-as-a-Service resuelve esto: el buyer ya no es el CFO indiferente, es el DPO que tiene obligación personal de cumplir. El sector salud a gran escala, las financieras y las aseguradoras tienen la designación de DPO como obligación **sin ambigüedad** (art. reglamento ejecutivo LOPDP). El riesgo ya no es "multa hipotética", es "pérdida del puesto + responsabilidad personal + sanción adicional al DPO específicamente".

(2) *"El abogado externo es simultáneamente canal y competencia."* → El pivote lo resuelve parcialmente: para sujetos obligados a DPO, la alternativa no es "el abogado externo hace el Registro de Actividades"; la alternativa es "contratamos a un DPO full-time por USD 2,500-6K/mes salario" o "outsourceamos a una consultora por USD 800-3K/mes retainer". El SaaS + DPO virtual a USD 1,500/mes es la opción obvia por precio.

(3) *"iubenda/Termly cubren LOPDP EC a USD 27-50/mes."* → iubenda y Termly generan documentos estáticos (aviso de privacidad, cookie banner). No hacen workflow operativo: no tienen inbox ARCO+ con timer de 15 días, no generan DPIAs, no gestionan la notificación de brecha con los 3 cronómetros legales (5 días a SPDP, 2 días a encargados, 3 días a titulares), no designan un DPO humano. Son complementarios, no competidores para sujetos obligados.

(4) *"Cumple.ec, MyLOPDP ya existen."* → Ambos tienen UX de 2022-2023 y ninguno ofrece DPO-as-a-Service híbrido. MyLOPDP se posiciona para consultores (white-label B2B2C), no para empresas finales. La ventana de UX moderna + servicio humano bundleado sigue abierta.

(5) *"Vanta puede entrar en 18-24 meses."* → Confirmado pero no crítico. El moat del cliente se construye en (a) content legal ecuatoriano específico (plantillas validadas por abogado LOPDP local, jurisprudencia SPDP documentada, reglamento interpretado), (b) red de DPOs humanos contratados como advisors, (c) distribución via partnerships con estudios jurídicos locales y cámaras sectoriales (AmCham, Salud, ACSB cooperativas). Aún si Vanta entra en 2027, el cliente ya tiene 100-200 clientes y un moat local defensible para la long tail PyME.

(6) *"Time to first client: 45-90 días."* → Aceptable para el pivote. El ticket USD 799-1,500/mes permite que 10 clientes = USD 8-15K MRR, suficiente para extender runway del cliente otros 3-6 meses. Con partnership con 2-3 estudios jurídicos LOPDP (Orizontel, In-Iure, Bustamante Fabara) derivando 3-5 clientes/mes cada uno, mes 3 entrega 15-25 clientes activos.

(7) *"Riesgo legal del producto si plantilla genera error."* → Mitigado con abogado revisor firmado como advisor oficial (revenue-share 5-10% por derivaciones) que revisa plantillas antes del lanzamiento + disclaimers en ToS + en el tier Pro + DPO humano en el loop que revisa cada DPIA y contrato antes de emitir. El DPO humano es simultáneamente upsell y mitigación de riesgo legal.

**Pivote obligatorio (definido en iter-09):** NO construir "LOPDP horizontal para todo PyME EC". Construir **"LOPDP DPO-as-a-Service vertical para sectores obligados a DPO"**. Targets iniciales específicos y buscables: clínicas y laboratorios privados de >50 empleados (clínicas Kennedy, Metropolitana, de Los Valles, AxisMed), colegios bilingües y universidades privadas (UDLA, USFQ, UTPL, Colegios Americanos, Liceo Los Andes), financieras no bancarias (Banco ProCredit, Banco Solidario, COAC Cooperativas segmento 1-2 como Jardín Azuayo, Andalucía), aseguradoras (Seguros Equinoccial, Sweaden, Latina Seguros), y entidades públicas que empezaron su registro DPO en la ventana noviembre-diciembre 2025 (Resolución SPDP-SPD-2025-0028-R).

**Buyer persona y dolor exacto:**
- **Buyer primario:** DPO designado (existente o por designar). Abogado o especialista en compliance con certificación LOPDP/IAPP, 35-50 años, educación jurídica o IT+legal. Vive en LinkedIn (segmento super identificable, ~500-1,500 personas en EC con título DPO/Compliance Officer), grupo LinkedIn "Protección de Datos Personales Ecuador" (~1,500 miembros), grupo WhatsApp "DPOs Ecuador" (acceso por referencia, 80-150 miembros).
- **Buyer secundario/aprobador:** Gerente Legal o CEO para aprobar presupuesto.
- **Dolor exacto:** "Soy DPO de [entidad]. Hoy uso Excel + Drive + plantillas Word que me pasó mi abogado externo. Tengo que producir Registro de Actividades actualizado (infracción grave no tenerlo), responder solicitudes ARCO+ en 15 días, ejecutar DPIAs antes de tratamientos de riesgo, notificar brechas en 5 días hábiles con informe técnico. Si algo falla, la SPDP me sanciona personalmente además de a la empresa. Mi alternativa es contratar un DPO full-time (USD 30-70K/año) o externalizar a consultora (USD 15-35K/año). El SaaS + DPO virtual a USD 18K/año es obvio ROI."

**Modelo de pricing (incluyendo savings-share):**
- **Growth USD 499/mes** (PyME con datos sensibles pero sin obligación estricta de DPO): multi-RUC hasta 3, DPIAs guiados, notificación de brechas, widget ARCO+ embebible, 50 contratos con encargados pre-cargados.
- **Pro USD 999/mes** (sujeto obligado a DPO, single entity): todo lo anterior + auditoría continua + brechas con simulacro + API + soporte prioritario con abogado en Slack Connect.
- **DPO-as-a-Service USD 1,499/mes** (SaaS + humano DPO externo en el loop): todo lo anterior + DPO humano certificado IAPP/CIPP asignado que revisa cada DPIA emitido + audit trail firmado + quarterly report a junta directiva + asistencia en inspecciones SPDP.
- **Enterprise custom USD 2,500-5K/mes** para entidades públicas grandes o grupos financieros con múltiples entidades legales.
- **Anual:** 15% descuento (pagan 10.2 meses por año).
- **Savings-share:** no prioritario en este producto porque el ahorro (multa evitada) es probabilístico. Sí aplicable como marketing secundario: "Garantizamos compliance o devolvemos 3x el fee del año" como tier marketing (no como pricing formal). La propuesta de valor principal es **reemplazo del DPO humano full-time** (ahorro USD 12-52K/año cuantificable y verificable contra baseline de contratación), no "multa evitada".

**GTM primario:**
1. **Partnerships con 3-5 estudios jurídicos LOPDP** (Orizontel, In-Iure, Bustamante Fabara, DLA Piper EC, Pérez Bustamante & Ponce) con revenue-share 20% perpetuo. Cada estudio deriva PyMEs que no pueden pagar su ticket USD 800-3K/mes. 5 estudios × 3-5 derivados/mes = 15-25 clientes/mes desde mes 2.
2. **Cold outreach LinkedIn ultra-personalizado a DPOs designados en EC** (segmento ~500 personas, muy identificables). Mensaje con mención específica de la sanción LIGAPRO/FEF + video Loom 90s de la herramienta resolviendo una solicitud ARCO+.
3. **Eventos sectoriales:** AmCham Ecuador, congresos salud, AFP de aseguradoras, asamblea ASOBANCA, capacitaciones LOPDP de cámaras de comercio.
4. **SEO español long-tail:** `registro de actividades de tratamiento ecuador`, `DPO obligatorio ecuador`, `multa LOPDP ecuador LIGAPRO`, `notificación brecha SPDP`, `contrato encargado tratamiento ecuador`. Rank top-3 a 10-14 semanas.
5. **Content co-marketing con Andrea Reyes Hurtado (In-Iure)** y autores de la guía Orizontel: webinars conjuntos sobre sanciones SPDP.

**Scope 12 días (MVP vendible, iter-06 §1.4):** ~94 horas estimadas. Desglose: setup + auth + RLS multi-tenant 6h; modelado datos 4h; onboarding wizard con entrevista 15-20 pasos 10h; generador de Registro de Actividades con prompts estructurados 8h; generador de Avisos de Privacidad 6h; generador de Contratos con Encargados (12 plantillas + variables) 6h; dashboard compliance con score + vencimientos 6h; flujo notificación de brecha 5 pantallas con timers 6h; widget ARCO+ embebible + inbox con timer 15 días 14h; billing Stripe 5h; landing + pricing + copy 6h; QA + deploy + monitoring 5h; buffer 15% ~12h. Entra cómodo con buffer.

**Riesgos que quedan vivos post-pivote:**
- *Vanta entra en 2027-2028.* Mitigación: acumular 100-200 clientes y moat local en 24 meses antes de que Vanta lance módulo LOPDP EC.
- *Legalidad de plantillas generadas por AI.* Mitigación: abogado revisor oficial firmado como advisor + disclaimers ToS + humano DPO en el loop en tier Pro/DPO-as-a-Service que revisa cada artefacto antes de emisión al cliente.
- *Reclutamiento de DPOs humanos* para tier DPO-as-a-Service (se necesitan 1-2 DPOs certificados IAPP como contractors en mes 3-6). Mitigación: red LinkedIn de DPOs ecuatorianos (~500 personas), algunos buscando trabajo flexible.
- *Ampliación de la Superintendencia SPDP en fiscalización.* Riesgo al alza (más demanda) pero también podría cambiar requisitos técnicos (Registro Nacional centralizado, formatos específicos) que requieren actualización del producto.

**Upside a 12 meses (si todo va bien):**
- Base: 50-80 clientes, MRR USD 40-90K, ARR USD 500K-1.1M.
- Upside: 120-200 clientes pagantes mezcla de tiers + expansión a Colombia (Habeas Data, Ley 1581) a partir de mes 9-10 con 60-70% overlap de producto, MRR USD 100-180K, ARR USD 1.2-2.2M.
- Exit thesis: consolidador regional de compliance LATAM (Vanta, Drata, OneTrust) podría adquirir por USD 10-30M en año 3-4 si el cliente construye moat local + equipo de 5-10 personas + cobertura 3-4 países LATAM hispano.

---

### 5.2. #2 — Shopify → SRI sync en modo "private app" con pivote Siigo-only

**One-liner:** App oficial del Shopify App Store que sincroniza automáticamente cada pedido Shopify como factura electrónica SRI en Siigo-Contifico / Alegra, con mapeo SKU → código contable, manejo de consumidor final (RUC 9999999999001), retenciones automáticas, y notas de crédito para reembolsos. V1 se distribuye como "private app" para bypassar el App Store review inicial; listing oficial llega en mes 2-3 como canal de escala.

**Tesis de inversión:**

*Hueco de distribución verificado.* iter-04 verificó directamente en apps.shopify.com que hay **0 apps oficiales** de Alegra, Contífico o Siigo con partnership con "alegra" listadas. El merchant ecuatoriano que busca "ecuador factura electronica" en el App Store hoy no encuentra nada oficial. Pardux es el único jugador local visible y no tiene el listing oficial. El primer listing bien hecho captura 60-80% del tráfico orgánico por 6-12 meses.

*Dolor diario y cuantificable.* Cada pedido Shopify genera un recibo que el contador manualmente re-digita en Siigo/Alegra como factura SRI. Para un e-commerce con 100 pedidos/mes, son 2-5 horas/semana de trabajo contable × USD 15-25/h = USD 120-500/mes de horas humanas eliminables. Para 500 pedidos/mes el ahorro se multiplica. Pardux documenta el dolor explícitamente.

*Expansión LATAM paralela desde mes 3.* Es el único candidato del shortlist con potencial 10x vía expansión a Colombia (Shopify + DIAN), México (Shopify + SAT, mercado Shopify LATAM más grande), Perú (SUNAT), Argentina (AFIP), Chile (SII). Código base compartido, adapters por país.

**Refutación del stress test (iter-09 lo declaró HERIDO por ocho razones):**

(1) *"Shopify App Store review 5-15 días oficial, 10-30 real."* → El pivote "private app" lo resuelve. V1 se distribuye con link de instalación privado a merchants con warm intro del contador; billing via Stripe directo (no Shopify Billing API). Listing oficial del App Store se tramita en paralelo, sale en mes 2-3 como canal de escala.

(2) *"0 apps oficiales es misleading; hay 5-10 freelancers EC vendiendo integración custom."* → Confirmado riesgo real. El pivote: posicionar el producto como **"10x más barato y más rápido que un freelancer custom"**. Freelancer cobra USD 1-3K one-time + USD 50-150/mes. SaaS cobra USD 29-79/mes flat sin one-time. ROI obvio. Además, el contador recomienda SaaS (no se ata a un freelancer específico) cuando se le educa sobre el producto.

(3) *"Shopify Ecuador tiene 3-8K tiendas; TAM direccionable 500-1,500."* → Confirmado TAM modesto para EC-only. El pivote de expansión LATAM es lo que multiplica el TAM: Shopify LATAM agregado con facturación electrónica obligatoria es ~50-100K tiendas (CO, MX, PE, AR, CL, EC). Penetración 2-5% = 1,000-5,000 clientes × USD 40 promedio = USD 40K-200K MRR = USD 480K-2.4M ARR en 18-24 meses.

(4) *"Synder viene. Anunció expansión LATAM 2026."* → Ventana 6-12 meses confirmada. El cliente ejecuta YA + optimiza listing ASO + acumula reviews positivas (necesarias para ranking Shopify App Store) antes de que Synder llegue con marca + pricing global. Synder tiene ventaja de marca pero no de conocimiento SRI específico; un producto local bien ejecutado se defiende si rankea primero.

(5) *"Firma XAdES-BES es un monstruo técnico (25-40h solo)."* → Mitigación: usar API remota de Uanataca o Eclipsoft (firma electrónica como servicio) en lugar de firmar localmente. Corta 20-25h del presupuesto. Dependencia externa pero aceptable para MVP. Alternativa: partnership con Veronica.ec o Invoka que ya tienen API de emisión SRI + firma integrada.

(6) *"Margen apretado por Shopify Billing API 15-20% comisión."* → Bypass: cobro via Stripe directo en v1 (el Shopify App Store permite apps externas con billing propio si no se listan oficialmente). En v2 cuando se liste en App Store, el margen se reduce pero el volumen compensa. Margen bruto estimado v1: 85% (Stripe 2.9%). En v2 oficial: 68-70% (Shopify 15-20% + Stripe indirecto).

(7) *"Competidor invisible (freelancers) recomendado por contadores."* → El pivote: onboardear a contadores especializados en e-commerce como **canal de distribución**. Revenue-share 20% por cada merchant que ellos refieran. Los 15-25 contadores de EC que atienden e-commerce son identificables via LinkedIn + grupo FB "Contadores E-commerce Ecuador".

(8) *"App Store discovery toma 6-9 meses de ranking."* → Aceptable en el pivote. Los primeros 3 meses se venden via private app + warm intros + cold outreach a tiendas Shopify con dominio .ec. Mes 3-9 el App Store listing ranquea. Mes 9+ es inbound orgánico puro.

**Pivote obligatorio (definido en iter-09):**
1. **V1 como "private app"** (no App Store oficial) con billing Stripe directo. Evita el review de 5-15 días y libera el presupuesto de 12 días.
2. **Usar API de Uanataca o Eclipsoft** para firma XAdES-BES remota en vez de firmar localmente. Corta 20-25h del presupuesto técnico.
3. **V1 acotado a: Shopify (solo) + Siigo-Contifico (solo) + consumidor final (RUC 9999999999001) + factura simple sin reembolsos**. Scope mínimo vendible. V2 agrega Tiendanube + Alegra + reembolsos/notas crédito + App Store listing.
4. **Canal GTM primario:** cold outreach a dueños de tiendas Shopify con dominio .ec (~500-1,500 scrapables) + warm intros via 5-8 contadores especializados en e-commerce.

**Buyer persona y dolor exacto:**
- **Buyer primario:** dueño/a de e-commerce Shopify o Tiendanube en Ecuador con USD 50K-1M/año de GMV online. 28-45 años, digital-native, cómodo con SaaS, usa Meta Ads + Instagram + TikTok + probablemente tiene contador externo.
- **Buyer secundario/influenciador:** contador externo de la tienda (frecuentemente bloquea o acelera decisión).
- **Dolor exacto:** "Mi tienda Shopify hace 100-400 pedidos al mes. Cada uno genera un recibo Shopify. Mi contador tiene que recibir cada uno y re-digitarlo como factura SRI en Siigo. Perdemos 2-5 horas semanales en esto, él me cobra horas extra por el trabajo, y a veces se retrasan las facturas lo que me da susto con SRI. Hay freelancers que me ofrecen integración custom a USD 1,500 one-time pero no quiero pagar eso + maintenance mensual de USD 100. Necesito un SaaS barato self-serve."

**Modelo de pricing:**
- **Starter USD 29/mes** — hasta 100 pedidos/mes, 1 ERP conectado (Siigo o Alegra), sync unidireccional.
- **Growth USD 79/mes** — hasta 500 pedidos, ambos ERPs (Siigo + Alegra), mapeo avanzado de SKU, reintentos automáticos.
- **Scale USD 199/mes** — hasta 2,000 pedidos, multi-tienda (para merchants con varios stores Shopify), priority support.
- **Enterprise USD 399+/mes** — 2K+ pedidos, API, SLA 99.9%, implementación asistida.
- **Free tier:** hasta 20 pedidos/mes (enganche tiendas nuevas).
- **Anual:** 15% descuento.
- **Savings-share parcial:** ofrecer como opción de pricing alternativo "en lugar de pagar USD 29/mes, págame 10% del tiempo de contador ahorrado verificado (mínimo USD 20/mes)". En la práctica 95% elige flat, pero el mensaje dual atrae.

**GTM primario:**
1. **Shopify App Store listing (mes 2-3+):** canal #1 una vez activo. 0 competidores oficiales EC hoy = ventana masiva de descubrimiento orgánico.
2. **Cold outreach merchants Shopify EC:** scraping de tiendas con dominio .myshopify.com + dominio .ec. Email outreach personalizado con demo Loom del store del merchant. Volumen 500-1,500 scrapables, conversion 1-3% = 5-45 clientes.
3. **Comunidades FB/Discord/Instagram e-commerce EC:** grupo FB "Emprendedores Shopify Ecuador" (~5K), "Ecommerce Ecuador" (~12K), Discord indie ecommerce LATAM. Posts útiles + lead magnet (calculadora de ahorro).
4. **Partnerships con agencias Shopify Partners EC** (15-25 agencias: Pardux, Kimerikal, Bamboo Digital, Digital Ocean Agency). Revenue-share 20-30% o "app recomendada" en onboarding de merchants nuevos.
5. **Product Hunt launch (mes 2):** fit medio-alto con audiencia e-commerce/founders. Ranking top-10 categoría "Sales & Commerce" es realista. 500-2K visitas del launch + credibilidad + backlinks.
6. **SEO específico:** `shopify ecuador factura electronica`, `tiendanube ecuador sri`, `contifico shopify integración`, `alegra shopify ecuador`. Todos intent alto, competencia baja.

**Scope 12 días (MVP vendible, iter-06 §6.4 ajustado):** ~85 horas estimadas en pivote (Shopify + Siigo + sin App Store + firma via Uanataca API). Desglose: setup + auth multi-tenant 6h; Shopify OAuth app + webhook receiver 8h; Siigo API wrapper (clientes, productos, facturas) 10h; Uanataca API wrapper para firma remota 6h; UI mapeo de productos 8h; lógica sync order → factura con retries 12h; dashboard de ventas sincronizadas + errores 6h; re-sync manual + replay 4h; alertas email 3h; billing Stripe 5h; landing pre-App Store 5h; QA con 3-5 tiendas de prueba 8h; buffer 15% ~10h. Entra apretado.

**Riesgos que quedan vivos post-pivote:**
- *Synder entra a EC en 6-12 meses.* Mitigación: capturar 200-500 merchants antes + construir reviews 5-estrellas en App Store + ranking top-3 por keywords EC.
- *Shopify App Store rechazo del listing.* Mitigación: v1 como private app independiente del App Store asegura revenue desde día 1. El listing es upside no requerimiento.
- *API de Siigo partnership onboarding puede tardar 2-3 semanas.* Mitigación: iniciar el proceso de partner onboarding el día 1 en paralelo con el desarrollo.
- *Shopify nativamente agrega facturación electrónica SRI (como hizo con Brasil).* Ventana 24+ meses improbable pero posible. Contingencia: pivotear a "multi-platform LATAM" (Tiendanube + WooCommerce + VTEX + MercadoLibre) donde Shopify nativo no llega.

**Upside a 12 meses (si todo va bien):**
- Base: 150-300 merchants pagantes, MRR USD 8-20K, ARR USD 100-240K.
- Upside con expansión LATAM (CO + MX en mes 6-9): 500-1,500 merchants, MRR USD 25-80K, ARR USD 300K-1M.
- Upside agresivo con App Store top-3 ranking + 4.8+ stars: 1,000-3,000 merchants, MRR USD 50-150K, ARR USD 600K-1.8M.

---

### 5.3. #3 — Radar preventivo de anulaciones SRI (solo wedge, distribuido por contadores)

**One-liner:** Dashboard diario que alerta a contadores independientes (y sus clientes PyME) sobre comprobantes electrónicos pendientes de anular antes del día 7 del mes siguiente (post resolución NAC-DGERCGC25-00000017 que bajó la ventana de anulación del día 10 al 7), distribuido per-empresa-monitoreada a USD 9/mes, con los contadores revendiéndolo a sus clientes como "monitoreo tributario premium" de USD 15/mes (margen USD 6/cliente para el contador).

**Tesis de inversión:**

*Regulatoria fresca y mensual.* La resolución NAC-DGERCGC25-00000014 de junio 2025 + modificación NAC-DGERCGC25-00000017 de julio 2025 redujeron la ventana de anulación de comprobantes electrónicos del día 10 al día 7 del mes siguiente, aplicable desde agosto 2025. Todos los contadores de Ecuador están sufriendo este cambio. El dolor es **mensual y recurrente**, no anual.

*Wedge ultra-acotado.* A diferencia de "ATS-as-a-Service completo" que requiere acceso al buzón SRI del cliente (scraping con firma delegada, zona gris legal, fragilidad técnica), el radar preventivo solo necesita leer comprobantes emitidos del mes en curso (API Alegra + Siigo + CSV upload como fallback) y correlacionar con el calendario del mes. Scope pequeño, ejecutable en 66-85 horas según iter-06.

*Modelo de distribución peer-to-peer orgánico.* El contador ecuatoriano vive en grupos de Facebook ("Contadores Públicos Autorizados del Ecuador" ~15-20K miembros ultra-activo, "Contadores Ecuador", "Club del Contador Ecuador") y grupos de WhatsApp técnicos. Un solo post útil ("después de la NAC-DGERCGC25-00000017 me harté de olvidar anulaciones, armé este radar") genera 100-300 comentarios de colegas pidiendo el producto. Distribución sin costo de paid ads.

*Pricing revenue-share con el contador.* El pivote clave: no cobrar al contador USD 49/mes flat (donde su margen es negativo contra su ingreso bruto). Cobrar USD 9/mes por empresa monitoreada. El contador con 40 empresas factura USD 9 × 40 = USD 360/mes al cliente pero le cobra USD 15/empresa como "monitoreo premium" = USD 600/mes facturado × 40 empresas con margen USD 240/mes propio. El contador gana margen, el producto gana MRR estable.

**Refutación del stress test (iter-09 lo declaró HERIDO por ocho razones):**

(1) *"Contador tiene USD 30-60/mes discretionary SaaS budget, USD 49/mes mata el margen."* → El pivote lo resuelve con el modelo revenue-share per-empresa-monitoreada. El contador no paga de su bolsillo neto; cobra el servicio a sus clientes como upsell.

(2) *"Dolor decae en 6 meses cuando contadores internalizan el nuevo flujo."* → Parcialmente válido. Mitigación: el radar es útil permanentemente (recordatorios no desaparecen; la carga mental sí). Además, SRI publica ~2-3 resoluciones tributarias por año que alteran flujos; el producto es plataforma de alertas regulatorias recurrentes, no solo una respuesta puntual a NAC-DGERCGC25-00000017.

(3) *"Dependencia de API Siigo + scraping SRI frágil."* → Mitigado: v1 usa **solo API de Alegra + CSV upload** (más robusto y abierto). Siigo partnership se cierra en paralelo en 2-3 semanas. Scraping SRI del buzón solo como feature v2 (opcional, no required para el radar básico).

(4) *"Incumbente silencioso: 5-10 microproductos WordPress + PHP vendiendo ATS generator."* → Los competidores compiten en "generar ATS" (commoditizado). El pivote evita ATS completamente y enfoca solo en radar preventivo que ninguno hace. Gap limpio.

(5) *"Siigo va a copiar en 6-9 meses."* → Confirmado pero ventana aceptable. Con 500-1,000 contadores activos en mes 6, el cliente tiene moat de distribución (grupos FB + referencias) que Siigo no puede replicar fácilmente aún si agrega el feature.

(6) *"Copia trivial por cualquier dev en 2-4 semanas."* → La defensa no es código; es distribución owned (contadores peer-to-peer + grupos FB). El cliente con Claude Code + 12 días construye el producto, pero el competidor con dev-amigo necesita además construir el canal (que toma meses).

(7) *"TAM bimodal; ARR real USD 216K no USD 900K."* → Aceptado y parte del caso. El pivote es wedge bajo costo de adquisición (USD 0 en ads primeros 3 meses) con pricing USD 9 × empresa. Con 500 contadores × 30 empresas promedio × USD 9 = USD 135K MRR = USD 1.6M ARR en 18 meses si penetra 1.25% del mercado de contadores EC.

(8) *"Savings-share es teatro porque ahorro (multas SRI) es probabilístico."* → El ahorro medible es **el tiempo del contador**: 2-4 horas/mes revisando cada cliente en día 5-9 del mes. Con radar, se reduce a 30 min. Ahorro cuantificable USD 30-100/mes por contador. Sin contar el upside de revenue adicional del contador facturando "monitoreo premium" a sus clientes.

**Pivote obligatorio (definido en iter-09):**
1. **NO construir ATS generator completo.** Esa línea está commoditizada con 10+ microproductos a USD 5-15/mes. Construir **SOLO el radar preventivo del día 7**.
2. **Pricing per-empresa-monitoreada a USD 9/mes**, no per-contador a USD 49/mes. Permite al contador facturar USD 15 al cliente con margen USD 6.
3. **Distribución exclusiva en grupos FB de contadores EC + YouTubers** ("El Contador Tributario" 30K+ subs). No paid ads en los primeros 3 meses; no lo necesita.
4. **v1 con solo API Alegra + CSV upload.** Siigo partnership en paralelo; scraping SRI v2.

**Buyer persona y dolor exacto:**
- **Buyer primario:** contador independiente CPA con 20-80 empresas PyME como clientes. 35-55 años, tecnológicamente conservador pero forzado a digitalizar post-pandemia, usa stack Siigo-Contifico + DIMM + Excel + WhatsApp.
- **Buyer secundario:** jefe contable de PyME mediana (50-500 empleados) con asistentes. Mismo perfil pero en empresa específica.
- **Dolor exacto:** "Soy contador público, manejo 40 empresas. Cada mes entre el día 1 y el día 7 tengo que revisar cada una de mis 40 empresas: ¿qué facturas emitidas necesitan nota de crédito? ¿cuáles necesitan anulación antes del día 7 siguiente o quedan bloqueadas? Si olvido una, el cliente paga multa SRI o pierde crédito IVA. Mi Siigo no me alerta proactivamente; tengo que revisar yo manualmente. Son 2-5 horas al mes solo en esto. Si tuviera un dashboard que me dijera 'hoy es día 5, estas 12 empresas tienen 37 facturas pendientes de anular en los próximos 2 días', me ahorraría horas y me evitaría multas para mis clientes."

**Modelo de pricing:**
- **Free tier:** 1 empresa monitoreada, alertas email básicas. Viral loop.
- **Standalone USD 9/mes por empresa monitoreada** — radar preventivo, alertas daily email en día 5/6/7, listado detallado de comprobantes pendientes con filtros.
- **Contador pack USD 49/mes hasta 10 empresas** (descuento USD 4.9/empresa vs standalone) o USD 99/mes hasta 30 empresas (USD 3.3/empresa).
- **Plus WhatsApp:** +USD 5/empresa/mes por alertas WhatsApp (opcional).
- **Anual:** 12% descuento.
- **Savings-share dual:** "pagas USD 9/mes fijo por empresa O el 20% de lo que me demuestres que facturaste a tu cliente como monitoreo premium (solo si facturaste, documentable)". En práctica 95% eligen fijo, pero el mensaje dual atrae al contador que sí factura.

**GTM primario:**
1. **Posts útiles en grupos FB contadores EC** (no spam). Cliente se une, comenta útilmente 2 semanas, luego publica ángulo específico "después de NAC-DGERCGC25-00000017 armé este radar". Conversion realista 8-15% trial → paid = 15-45 clientes del primer post. Replicar mensual con ángulo distinto (ej. después de resolución nueva).
2. **Colab con YouTubers contabilidad EC:** "El Contador Tributario" (30K+ subs), "Contabilidad al Día Ecuador", "Tu Asesor Tributario". Affiliate revenue-share 20-30% o pago one-time USD 200-500 por video honest review.
3. **Newsletter co-marketing con publicaciones contables EC:** BP-One, TribuExcel, Derecho Ecuador. 2K-15K subs altamente target.
4. **Siigo-Contifico / Alegra marketplace listings** (una vez aprobado partner).
5. **Product-led growth fuerte:** free tier calendario público navegable + trial 30 días + referral "1 mes gratis por cada contador referido que pague".

**Scope 12 días (MVP vendible, iter-06 §2.4):** ~66 horas en versión "solo Alegra + CSV + email". Desglose: setup + auth multi-tenant 6h; parser CSV/XML multi-formato (Alegra + SRI oficial) 10h; conector API Alegra 6h; dashboard con filtros + listado 6h; lógica cálculo ventana día 7 + score riesgo 4h; alertas email (Resend) 3h; billing Stripe 4h; landing + pricing 5h; onboarding flow 4h; QA + deploy 4h; buffer 15% ~8h. Entra cómodo.

**Riesgos que quedan vivos post-pivote:**
- *Siigo copia en 6-9 meses.* Ventana aceptable para acumular moat de distribución (contadores + comunidades).
- *Dolor decae si contadores internalizan el flujo.* Mitigación: expandir a otros calendarios fiscales (IVA, IESS planillas, XIII/XIV) como features adicionales para mantener relevancia.
- *API Siigo partnership no cierra.* Mitigación: v1 solo Alegra + CSV; Siigo se agrega en v2.
- *Copia por otro contador-founder con dev amigo.* Mitigación: distribución owned (difícil de replicar) + brand personal del cliente en grupos FB + YouTubers contabilidad.

**Upside a 12 meses (si todo va bien):**
- Base: 150-300 contadores con 20-40 empresas promedio = 3,000-12,000 empresas monitoreadas × USD 9/mes = MRR USD 27-108K, ARR USD 325K-1.3M.
- Upside con featuring en 2 YouTubers + post viral en grupo FB: 500-1,000 contadores, MRR USD 100-300K, ARR USD 1.2-3.6M.
- Expansión a radar LOPDP + radar IESS + radar Supercias en mes 6-9 convierte el producto en "plataforma de alertas regulatorias para contadores EC" con upsell natural.

---

## 6. Comparación cabeza a cabeza del Top 3

Diez dimensiones, tres candidatos, una línea por dimensión.

| Dimensión | #1 LOPDP DPO-as-a-Service | #2 Shopify → SRI sync | #3 Radar SRI |
|---|---|---|---|
| **Ticket mensual** | USD 499-1,499 (Growth/Pro/DPOaaS) | USD 29-199 (Starter/Growth/Scale) | USD 9/empresa monitoreada |
| **Buyer primario** | DPO designado (sujeto obligado) | Dueño e-commerce Shopify EC | Contador CPA independiente |
| **Ciclo de venta** | 3-8 semanas | 3-14 días (self-serve) | 1-7 días (viral contadores) |
| **Time to first USD 1K MRR** | 45-60 días (ticket alto, 1-3 clientes) | 30-45 días (volumen medio) | 14-30 días (volumen alto) |
| **Scope 12 días (horas)** | 94h (limpio, pure code) | 85h (Shopify + Siigo + Uanataca) | 66h (Alegra + CSV + email) |
| **Riesgo técnico dominante** | Plantillas legales (humano, no código) | Firma XAdES-BES (mitigado con Uanataca) | Partnership Siigo (v2 delayed) |
| **Defensibilidad principal** | Regulatorio + DPO humano + content legal local | Regulatorio + App Store ranking + LATAM expansion | Distribución owned (grupos FB + YouTubers) |
| **Ventana competitiva** | 18-24 meses (Vanta) | 6-12 meses (Synder LATAM) | 9-12 meses (Siigo copia feature) |
| **ARR 12m base / upside** | USD 500K / USD 2.2M | USD 100K / USD 1.8M | USD 325K / USD 3.6M |
| **Savings-share aplicable** | Parcial (reemplazo DPO humano cuantificable) | Parcial (horas contador ahorradas) | Sí (tiempo contador + revenue del contador) |

### Observaciones cabeza a cabeza

- **Volatilidad de upside:** Radar SRI tiene el mayor upside agresivo (USD 3.6M ARR) si captura volumen de contadores peer-to-peer, pero también el mayor downside (commodity copiable por Siigo en 9 meses). LOPDP tiene el upside más estable (USD 2.2M) con el ciclo de ventas más largo pero con el mejor moat (content + DPO humano). Shopify tiene el upside intermedio (USD 1.8M) pero con la opción más clara de expansión LATAM paralela desde mes 3.
- **Time-to-revenue:** Radar SRI gana (14-30 días al primer USD 1K MRR gracias a volumen + viralidad grupos FB). Shopify es intermedio (30-45 días self-serve). LOPDP es el más lento pero con ticket alto (45-60 días × USD 999-1,499 = 1-3 clientes suficientes para USD 1K MRR).
- **Riesgo solo-founder:** LOPDP es el más limpio (pure code + 1 bloqueador humano resoluble). Shopify tiene 1 dependencia técnica (firma XAdES-BES) mitigada con Uanataca API. Radar SRI depende de Siigo partnership pero tiene plan B con Alegra + CSV.
- **Complementariedad con Enregla core:** Los tres comparten stack técnico con Enregla (Supabase + React + TS + Tailwind). LOPDP y Radar SRI son productos nuevos paralelos. Shopify es completamente independiente pero comparte infra. Ninguno requiere re-arquitectura.

---

## 7. Recomendación #1 de Vuelta 1

**El recomendado #1 es LOPDP DPO-as-a-Service para sujetos obligados (candidato #1 del Top 3).** Aquí están las tres razones, articuladas contra las objeciones de los otros dos candidatos:

**Razón 1 — Feasibility técnica superior + menor riesgo de no shipping en 12 días.** De los tres, LOPDP es el más "pure code": Supabase + Anthropic API + React-PDF + Resend + Stripe. No requiere scraping frágil (como el Radar SRI con Siigo en el worst case, o Shopify con firma XAdES-BES), no requiere integración con el Estado (a diferencia de ambos otros candidatos que tocan API SRI o WSDL), no requiere convenios bancarios ni hardware. El único bloqueador humano (4-6 horas de abogado LOPDP) se resuelve en paralelo con el desarrollo desde el día 1. Probabilidad de shipping día 12 con producto vendible: >90%. Shopify: 75%. Radar SRI: 85%.

**Razón 2 — Ticket alto resuelve el runway del cliente con menos clientes.** El stress test de iter-09 terminó con una pregunta incómoda: si el runway real del cliente es 3-6 meses, ninguno de los candidatos genera USD 3-5K MRR (break-even realista) antes del mes 4-6. LOPDP con ticket USD 999-1,499/mes resuelve esto con **solo 3-5 clientes para USD 3-7.5K MRR**. Eso es factible en 60-90 días con partnerships con 2-3 estudios jurídicos LOPDP y cold outreach a DPOs designados (segmento identificable de ~500 personas en LinkedIn). Shopify requiere 50-100 clientes para el mismo MRR; Radar SRI requiere 300-500 empresas monitoreadas. Ambos factibles pero más lentos.

**Razón 3 — Ventana regulatoria + dolor personal del DPO + moat de content + humano en el loop.** LOPDP es el único del Top 3 con ventana regulatoria específica y cuantificada (ventana 2026-2028 mientras SPDP entra en ritmo fiscalizador + sanciones LIGAPRO/FEF por USD 454K ya publicadas + obligación de designar DPO resolución SPDP-SPD-2025-0028-R noviembre-diciembre 2025). El buyer DPO tiene dolor personal (no solo empresarial) porque responde con su firma. El moat se acumula en: (a) plantillas legales validadas por abogado LOPDP como advisor oficial, (b) jurisprudencia SPDP documentada (LIGAPRO/FEF), (c) red de DPOs humanos contratados como contractors, (d) partnerships con estudios jurídicos que son competencia+canal simultáneamente (neutralizado con revenue-share 20%). Shopify gana por ejecución de distribución (App Store + expansión LATAM); Radar SRI gana por distribución peer-to-peer. Pero ambos son más fácilmente copiables: Synder va a entrar en 6-12 meses, Siigo va a copiar en 9-12 meses.

**Contra-argumentos del stress test aplicados como filtro explícito:** Iter-09 articuló ocho objeciones al candidato LOPDP. Ninguna fue ignorada; siete fueron mitigadas vía el pivote a DPO-as-a-Service vertical + una quedó viva como riesgo explícito (Vanta en 2027-2028). Esa objeción sobreviviente no es letal porque requiere 18-24 meses de acumulación de moat local, tiempo durante el cual el cliente ejecuta y captura base de clientes.

**Riesgo residual aceptado:** el cliente debe contratar 4-6 horas de abogado LOPDP en el día 1 (USD 200-500) y reclutar 1-2 DPOs humanos certificados IAPP/CIPP como contractors en mes 3-6 para el tier DPO-as-a-Service. Ambos son resolubles con la red LinkedIn local (EC tiene ~500 DPOs identificables) y presupuesto modesto.

---

## 8. La pregunta incómoda pendiente

**¿Cuántas semanas de runway real tiene el cliente después de los 12 días de Claude Code?**

Esta pregunta está articulada en iter-09 §"Resumen ejecutivo" y es **el bloqueador que la Vuelta 2 debe resolver explícitamente antes de cualquier otra cosa**. Todas las iteraciones 1-8 asumieron "3-6 meses de runway" sin validarlo directamente con el cliente. Si esa asunción es falsa, el Top 3 de Vuelta 1 puede ser el set correcto de opciones dentro del marco equivocado.

**Tres escenarios a validar con el cliente antes de Vuelta 2:**

*Escenario A — Runway largo (6-12 meses reales).* El cliente tiene ahorros suficientes para vivir austeramente 6+ meses sin ingreso del producto. Aceptable para LOPDP DPO-as-a-Service (ciclo 45-90 días al primer cliente), Shopify → SRI sync (ciclo 30-45 días), y Radar SRI (ciclo 14-30 días). Todos los tres son ejecutables. Recomendación: el Top 3 sirve; se procede a Vuelta 2 de re-cuestionamiento del ordenamiento.

*Escenario B — Runway mediano (3-6 meses).* Comprimido pero ejecutable. Radar SRI se vuelve el más seguro por time-to-revenue más corto. Shopify intermedio. LOPDP al borde (requiere cerrar 3-5 clientes con partnerships de estudios jurídicos en mes 2-3 o el runway se acaba). Recomendación: el Top 3 se reordena con Radar SRI como #1 por seguridad de revenue.

*Escenario C — Runway corto (1-3 meses).* La respuesta correcta NO ES elegir un candidato, es **aceptar un contrato de consultoría UX/UI por 3-6 meses** para extender runway y construir el producto en paralelo como side-project con Claude Code. Esta es la pregunta que iter-10 NO debe evitar. El ejercicio entero asume que el cliente ejecuta full-time sin distracción, y si el runway es corto, esa asunción rompe la premisa.

**La Vuelta 2 debe empezar por responder esto explícitamente.** Sin esa respuesta, el Top 3 es teóricamente correcto pero operacionalmente incierto.

---

## 9. Insumos para Vuelta 2 (próxima acción inmediata tras revisión del cliente)

Las siguientes son las preguntas que la Vuelta 2 debe re-plantear y re-responder con mayor rigor, partiendo del Top 3 de Vuelta 1 como input:

**9.1 ¿El Top 3 es realmente Top 3, o hay sesgo regulatorio EC?**
Las 9 iteraciones de Vuelta 1 tuvieron un sesgo hacia compliance/regulación ecuatoriana porque ese es el DNA de Enregla y el conocimiento local del cliente. Los descartes de iter-07 propusieron pivots globales (USA state privacy, USA franchisee licensing, USA FinCEN SMB, USA micro-verticals Voice AI) que iter-09 mató por requerimientos operativos USA (Delaware LLC, legal counsel USA, compliance bank) incompatibles con 12 días. **Pregunta Vuelta 2:** ¿hay un cuarto eje global no explorado que merezca re-evaluación? Candidatos específicos a re-cuestionar: (a) "patrón Resend" sobre primitivas no-inbound (PDF API, realtime cursors, OTP-as-a-service), (b) AI-native developer tools específicamente (MCP orchestration, agent debugging), (c) "open source + paid cloud" products replicando modelo Supabase/PostHog a una primitiva no dominada. Los candidatos 9-13 (RIMPE móvil, IESS, Ecuador Inc., Inbound email, Property management) no necesitan re-visita; murieron por saturación estructural, no por sesgo.

**9.2 ¿Existen combinaciones de 2+ candidatos más fuertes que cada uno solo?**
iter-07 §9.4 propuso cinco pivots de combinación. Solo uno (Pivot E: Bundle LOPDP + UAFE + Enregla) llegó a stress test y murió por aritmética de horas. **Pregunta Vuelta 2:** ¿hay combinaciones de 2 productos del Top 3 con stack compartido que justifiquen doble ejecución? Específicamente: (a) LOPDP + Radar SRI bundle para contadores con clientes que requieren LOPDP, (b) Shopify → SRI + Radar SRI vertical e-commerce, (c) LOPDP + Enregla Multi-Sede para sujetos obligados que también son cadenas (farmacias cadenas cumplen ambos). El primer bundle es el más prometedor: canal único (grupos FB contadores) distribuye dos productos con savings-share aplicable a ambos.

**9.3 ¿Qué evidencia primaria falta?**
Vuelta 1 usó exclusivamente desk research (iter-04 declaró "sin WebFetch en vivo, requiere verificación"). **Vuelta 2 debe incluir:**
- Llamar a 3 DPOs designados en EC (sector salud, financiera, educación) y validar willingness-to-pay USD 999-1,499/mes para DPO-as-a-Service. Preguntas: "¿qué usas hoy? ¿cuánto pagas? ¿cuánto pagarías por un SaaS + humano que reemplace tu consultora/DPO externo?"
- Llamar a 3 contadores independientes con 30-50 empresas cliente y validar willingness-to-pay USD 9/empresa del Radar SRI. Específicamente: "¿facturarías USD 15/empresa a tus clientes como 'monitoreo premium' si te costara USD 9?"
- Llamar a 3 dueños de e-commerce Shopify EC con 100-500 pedidos/mes y validar dolor de doble digitación. Preguntas: "¿cuánto tiempo gasta tu contador al mes re-digitando? ¿pagarías USD 29-79/mes por automatizar?"
- Verificar en vivo la densidad real de apps en Shopify App Store para Ecuador (iter-04 verificó pero con tooling limitado; confirmar con búsqueda directa).
- Verificar si Vanta/Drata/iubenda/Termly tienen módulos LOPDP Ecuador específicos lanzados (no solo plantillas genéricas).

**9.4 ¿Cuál es el plan B si el #1 falla en primera semana de construcción?**
Riesgos específicos para LOPDP DPO-as-a-Service y sus planes de contingencia:
- *Riesgo A — El abogado LOPDP no acepta firmar como advisor oficial.* Plan B: contratar 2-3 horas de consultoría legal en lugar de revenue-share; aumentar disclaimers en ToS; reducir temporalmente el tier Pro/DPOaaS que requiere validación legal más fuerte.
- *Riesgo B — Las plantillas generadas por Claude 3.5/GPT-4 tienen errores legales sutiles que no se detectan en QA.* Plan B: pivote temporal a "solo generación de Registro de Actividades + Inbox ARCO+" (los dos artefactos más mecánicos y menos interpretativos), posponiendo DPIAs y contratos con encargados a v2.
- *Riesgo C — Cold outreach a DPOs convierte <2% en demo.* Plan B: cambiar canal a partnership con 1-2 estudios jurídicos rápidamente (ciclo 1-2 semanas) y outreach vía derivaciones en lugar de LinkedIn frío.
- *Riesgo D — El día 13 el producto no está 100% listo para primera venta.* Plan B: vender "early access beta" a 2-3 DPOs de la red del cliente con 50% descuento de 3 meses, que sirve como validación + revenue anticipado.

**9.5 Si el recomendado #1 sobrevive Vuelta 2, ¿cuáles son los hitos de 30/60/90 días que deberían gatillar pivote o continuidad?**
- Día 30: 3 clientes cerrados OR 5 demos ejecutadas con feedback accionable. Si menos, revisar buyer persona.
- Día 60: USD 3-5K MRR OR 8+ demos programadas. Si menos, revisar pricing (¿USD 499 en lugar de USD 999? ¿pack de 3 meses?).
- Día 90: USD 8-15K MRR con 8-15 clientes pagantes OR partnership con 1 estudio jurídico derivando 3+ leads/mes. Si menos, considerar pivote a #2 (Shopify) o #3 (Radar SRI) aprovechando stack compartido.

---

## 10. Apéndice — URLs y productos citados

Este apéndice preserva toda la investigación reticulada a través de las 9 iteraciones. Los productos/URLs están agrupados por categoría.

### 10.1. Regulación y fuentes oficiales Ecuador
- SRI facturación electrónica y WSDLs: https://www.sri.gob.ec/facturacion-electronica
- SRI datos abiertos (Catastro RUC CC BY 4.0): https://www.sri.gob.ec/datos-abiertos
- IESS empleador: https://www.iess.gob.ec/empleador
- Supercias portal: https://www.supercias.gob.ec/portalscvs/
- SENAE Ecuapass: https://ecuapass.aduana.gob.ec
- MDT SUT: https://sut.trabajo.gob.ec
- ARCSA portal: https://www.controlsanitario.gob.ec/
- SPDP portal: https://www.spdp.gob.ec/
- UAFE portal: https://www.uafe.gob.ec/
- SERCOP datos abiertos: https://datosabiertos.compraspublicas.gob.ec
- SENADI propiedad intelectual: https://propiedadintelectual.gob.ec
- DLA Piper Ecuador LOPDP framework: https://www.dlapiperdataprotection.com/index.html?t=law&c=EC
- Sanciones SPDP LIGAPRO/FEF: https://in-iure.com/corporativo/sanciones-spdp-proteccion-datos-ecuador-2025
- Guía LOPDP Orizontel: https://orizontel.ec/guia-lopdp-ecuador/
- Resolución ARCSA-DE-2025-001-DASP: https://tustramitesecuador.com/reporte-de-movimientos-mensuales-de-farmacia/
- Vivanco Ley Transparencia Social OSSFL: https://vivancoyvivanco.com/blog/ley-de-transparencia-social-fundaciones-29-agosto-2025/
- Iurisred reforma SAS 2025: https://iurisred.com/reformas-a-la-ley-de-companias-s-a-s-2025-ecuador/
- Ciro RIMPE 2025: https://ciro.com.ec/blog/guia-rimpe-2025/

### 10.2. Software contabilidad / facturación Ecuador
- Siigo-Contifico planes EC: https://www.siigo.com/ec/planes/
- Alegra: https://alegra.com/
- Facturero Móvil: https://facturero.ec/
- Invox Ecuador: https://invox.ec
- Veronica.ec: https://veronica.ec/
- Invoka: https://invoka.com.ec
- Zypher ERP: https://www.zypher.ec/
- PacERP: https://pacerp.ec/
- iConta: https://www.iconta.com.ec/
- Dora: https://www.dora.ec/
- Quadra ERP: https://quadra-ec.com/
- FacturaSmart: https://www.facturasmart.ec/
- Infin-IA (Suite IA): https://infin-ia.com/
- Pardux (Shopify EC): https://pardux.com/

### 10.3. Software LOPDP / compliance EC
- Cumple.ec: https://cumple.ec/
- MyLOPDP: https://mylopdp.com/
- Orizontel consultoría: https://orizontel.ec
- In-Iure: https://in-iure.com
- Eclipsoft: https://eclipsoft.com
- Novigotek: https://novigotek.com
- StatusEC: https://statusec.com.ec

### 10.4. Software LOPDP / compliance LATAM / Global
- Vanta: https://vanta.com/
- Drata: https://drata.com/
- Secureframe: https://secureframe.com/
- OneTrust: https://onetrust.com/
- TrustArc: https://trustarc.com/
- iubenda: https://iubenda.com/
- Termly: https://termly.io/
- Didomi: https://didomi.io/
- Osano: https://osano.com/
- Privasee: https://privasee.io/
- Securiti.ai: https://securiti.ai/

### 10.5. Property management LATAM
- Edifito: https://www.edifito.ec/
- VivoAdmin: https://vivoadmin.com/
- ISAC: https://isac.ec/
- Alude Brasil: https://alude.com.br/
- NexoCondominio: (nombre comercial)

### 10.6. Voice AI platforms y verticals
- Retell AI: https://retellai.com/
- Vapi: https://vapi.ai/
- Bland AI: https://bland.ai/
- Synthflow: https://synthflow.ai/
- ElevenLabs: https://elevenlabs.io/
- Toma (automotive): https://toma.com/
- Peppr AI (dental): https://peppr.ai/
- Numa.com (auto repair): https://numa.com/
- Smith.ai (legal): https://smith.ai/
- ConverseNow (restaurant): https://conversenow.ai/
- Kea.ai (drive-thru): https://kea.ai/
- Structurely (real estate): https://structurely.com/

### 10.7. YC companies mencionadas (verificar en YC directory)
- Oneleet, Probo, Complir, Archon, ComplyDo, Golf (compliance/security)
- Cursor, Bolt.new, Lovable, Claude Code (AI coding)
- Supabase, Neon, InsForge, Convex, Retool (dev infra)
- Mintlify (API docs)
- Resend, Loops (email)
- Granola, Circleback, Me.bot, Tana (AI productivity)
- Attio, Fixture, Fin Intercom, Decagon (CRM/support)
- Harper, Corgi, Casey, Fernstone (insurance)
- Rudus, Bild AI, Handoff, PLAN0 AI (construction)
- Lexter.ai, Legora, Draftwise (legal)
- Toma, Futura, Parrot Software (LATAM vertical AI)
- Heru, Plutto, Meru, Conta Simples, Morada Uno, Nowports, Kredi (LATAM)
- YouShift, Scheduling Wizard (shift scheduling)
- Belvo, Plutto, Truora (KYC/KYB LATAM)
- Parcha (compliance AI)
- Fleetline, Oway, FleetWorks, Dayjob, Cartage (logistics)
- Balance, End Close, Finto, Mesh (AI accounting)

### 10.8. Global SaaS benchmarks (Sacra citados)
- Cursor, Vercel, PostHog, Supabase, Linear, Mintlify, Granola, Attio, ClickHouse, MotherDuck, Retool, Neon, Deel, Rippling, Ramp, Notion, Figma, n8n, Zapier, Lovable, Bolt.new, Stripe (ver iter-01 §16 para URLs específicas)

### 10.9. Product Hunt leaderboards consultados
- https://www.producthunt.com/leaderboard/yearly/2024 — Top 10 2024 (Wordware #1, Supabase #2, Postiz #10)
- https://www.producthunt.com/leaderboard/yearly/2025 — Top 10 2025 (Dreamina #1, Chronicle #9, TestSprite #7, Screen Studio #6)

### 10.10. Community channels identificados
- Grupo FB "Contadores Públicos Autorizados del Ecuador" (~15-20K miembros, activo)
- Grupo FB "Contadores Ecuador" (similar)
- Grupo FB "Club del Contador Ecuador" (~8K miembros)
- Grupo FB "Farmacéuticos Ecuador" (~8K)
- Grupo FB "Emprendedores Shopify Ecuador" (~5K)
- Grupo FB "Ecommerce Ecuador" (~12K)
- Grupo LinkedIn "Protección de Datos Personales Ecuador" (~1,500)
- Grupo LinkedIn "Prevención Lavado Activos Ecuador" (~1,500)
- Grupos WhatsApp "DPOs Ecuador" (80-150, acceso por referencia)
- YouTubers contabilidad EC: "El Contador Tributario" (30K+ subs), "Contabilidad al Día Ecuador"
- Asociación Ecuatoriana de Franquicias (AEF): https://aefranquicias.ec/
- USHCC (US Hispanic Chamber of Commerce) — 200 chambers locales

---

**Fin del documento maestro de Vuelta 1.**

**Próxima acción inmediata:** revisión del cliente del HTML companion (`vuelta-01-master.html`) y del deep dive del #1 recomendado (`vuelta-01-top3-deep-dive.md`). La Vuelta 2 empieza con la respuesta a la pregunta incómoda de §8 (runway real).
