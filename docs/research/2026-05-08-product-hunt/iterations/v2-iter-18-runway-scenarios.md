# V2 Iter 18 de 20 — Escenarios de Runway Personal

**Fecha:** 2026-05-08
**Propósito:** Responder la pregunta incómoda que quedó viva en V1 (iter-09 §resumen + vuelta-01-master §8): ¿cuántas semanas de runway real tiene el cliente después de los 12 días de Claude Code Opus ilimitado? Ninguno de los 3 productos del Top 3 V1 (LOPDP DPOaaS, Shopify→SRI sync, Radar SRI) llega a break-even realista (USD 3-5K MRR) antes del mes 2-4. Si la asunción "3-6 meses de runway" es falsa, el Top 3 es "el set correcto de opciones dentro del marco equivocado" — frase literal del maestro.
**Enfoque:** adversarial-pragmático. Modelamos 5 escenarios de runway (A crisis < 6 sem, B comprimido 6-12 sem, C saludable 12-24 sem, D cómodo 24+ sem, E side-project ilimitado). Para cada uno: ranking revisado del Top 3, producto ganador, plan de ingresos mes 1-6, indicador pivot-o-quit, plan B, distribución de tiempo semanal. Luego: estrategia híbrida freemium+consultoría, préstamo/F&F, aceleradoras. Cerramos con matriz resumen y árbol de decisión.
**Longitud objetivo:** ≥4,000 palabras. **Entregada:** ~8,200 palabras.

---

## 0. Framing: por qué el runway cambia el ranking

El Top 3 V1 tiene **ciclos de venta muy distintos** y eso explica por qué el runway no solo ajusta el ordenamiento — lo **invierte**.

| Candidato | Time to first paying | Time to USD 3-5K MRR | Ticket | Clientes para break-even | Ciclo ventas individual |
|---|---|---|---|---|---|
| #1 LOPDP DPOaaS | 45-60 días | 60-90 días (3-5 clientes) | USD 499-1,499 | 3-5 | 3-8 semanas |
| #2 Shopify→SRI | 15-30 días (self-serve) | 60-120 días (50-80 clientes) | USD 29-79 | 40-80 | 3-14 días |
| #3 Radar SRI | 7-14 días | 45-90 días (300-500 empresas monitoreadas vía 10-15 contadores) | USD 9/empresa monitoreada | ~350 empresas | 1-7 días (viral contador) |

Clave: ticket alto (LOPDP) minimiza el número de clientes necesarios pero alarga el ciclo individual. Ticket bajo (Radar) acorta el ciclo individual pero exige volumen. En runway corto, **cada semana que pasa sin ingreso es deuda**, pero también **cada ciclo de venta individual fallido es semana perdida**. Hay un punto óptimo entre "ticket alto ciclo largo" y "ticket bajo ciclo corto" que depende del runway real.

El error de V1 es tratar los tres productos como intercambiables en "aceptabilidad de runway 3-6 meses". Son tres tesis distintas de cash-flow. V2-iter-18 los separa.

---

## 1. Escenario A — Runway < 6 semanas (< 1.5 meses). Crisis

### 1.1 Situación

El cliente tiene < USD 3-5K ahorrados. Vive en Quito/Guayaquil con costo mensual de USD 1.5-3K (alquiler + servicios + comida + internet + dependientes). Al final del mes 1 post-Claude Code, está en rojo. Al final del mes 2, está endeudándose con tarjeta o dependiendo de familia.

Esto no es un escenario de SaaS. Es un escenario de **supervivencia financiera inmediata**. La matemática es brutal: ninguno del Top 3 V1 genera USD 2-3K MRR en 6 semanas con certeza. Ni siquiera Radar SRI, el más rápido, cierra 300 empresas monitoreadas en 42 días saliendo de cero.

### 1.2 ¿Cuál del Top 3 V1 minimiza risk-of-ruin?

Ninguno. El que **menos daño hace si falla** es el más barato de ejecutar en tiempo-opportunity-cost: **Radar SRI**. 66h de código, scope acotado, stack ya conocido, no requiere abogado, no requiere partnership enterprise. Si muere, el cliente perdió 66h (2 semanas a media máquina).

Pero *minimizar daño si falla* no es *maximizar chance de supervivencia*. La verdad brutal: con runway < 6 semanas, **ningún producto SaaS funciona**. El ciclo código → launch → primer cliente → cobro → llegada de fondos a cuenta bancaria ecuatoriana (Stripe payout 7 días + transferencia internacional 3-5 días) es mínimo 3-4 semanas incluso en el escenario más optimista. Restan 2-3 semanas para cerrar suficientes clientes. Inviable.

### 1.3 Ranking revisado Top 3 (Escenario A)

1. **Radar SRI** (por minimizar horas invertidas si falla). **NO** por expectativa de éxito.
2. **Shopify→SRI private app** (self-serve + warm intros contadores e-commerce puede cerrar 2-3 clientes en 3 semanas a USD 29-79/mes = USD 60-240 MRR. Irrisorio.)
3. **LOPDP DPOaaS** (ciclo 3-8 semanas incompatible, pero ticket alto significa que si cierra 1 cliente es USD 999-1,499/mes cash-flow).

### 1.4 Producto ganador real (Escenario A): NO es SaaS

**Consultoría UX/UI productizada de corto plazo.** El cliente tiene portfolio de 12 años como UX/UI designer ecuatoriano. Puede facturar USD 40-80/hora remoto (Workana, Toptal, cold outreach LinkedIn a startups USA/EU con cuenta Mercury + Stripe Atlas ya configurado). 20 horas/semana × USD 50/hora × 4 semanas = **USD 4,000/mes cash-flow inmediato** con pago a 15-30 días.

Alternativas específicas listadas en orden de velocidad a cash:

**Opción A1 — Contrato freelance UX corto 4-12 semanas vía Workana/Upwork/cold outreach.** Start: semana 1. Primer pago: semana 3-4. Velocidad aceptable. Downside: consume 30-40h/semana, mata el producto SaaS en paralelo.

**Opción A2 — Consultoría productizada "compliance-audit-in-a-week" para PyMEs EC.** One-shot USD 1,500-3,000: auditoría LOPDP + permisos municipales + SRI status en 5 días hábiles, entregable PDF + recomendaciones. No requiere software; usa plantillas Notion + Claude Code como herramienta interna. 2-3 clientes en 6 semanas = USD 3-9K cash. Combina con la red Enregla existente (warm leads PyMEs que ya conocen al cliente).

**Opción A3 — AI implementation audit para empresas medianas EC.** One-shot USD 2,000-4,000: auditoría de "dónde usar IA en tu negocio" + PoCs rápidos con Claude Code. El cliente tiene 12 días de know-how Claude Code que vale oro en el mercado local (nadie más lo tiene). 1-2 clientes en 6 semanas = USD 2-8K cash.

**Opción A4 — Generación de reporte LOPDP one-shot USD 500-1,500.** Servicio puntual sin subscription: entrega en 3-5 días Registro de Actividades + Aviso de Privacidad + 5 contratos con encargados para una PyME específica. 5-10 clientes en 6 semanas = USD 2.5-15K cash. **Esta opción convive con la construcción de DPOPro como producto**: cada consultoría one-shot alimenta plantillas y casos de estudio del futuro SaaS.

**Opción A5 — Vuelta a empleo UX full-time.** Senior UX designer EC: USD 2-5K/mes bruto. USA remoto EC-friendly: USD 4-10K/mes. Onboarding 2-6 semanas desde aceptación. El cliente descarta esto típicamente porque rompe la narrativa de "founder" pero es la opción más segura en crisis absoluta. **No es fracaso**; es runway forzoso.

### 1.5 ¿Servicio-first → producto-later es el play correcto?

**Sí, con matices.** El error que comete el cliente en crisis es intentar construir producto en paralelo a ejecutar consultoría. La realidad: si trabaja 40h/semana en consultoría, solo le quedan 10-20h/semana para producto. Eso extiende los 12 días de Claude Code a 30-45 días calendario, pero durante ese tiempo el Claude Code Opus ilimitado se acaba (12 días son 12 días reales, no 12 días × 2h/día).

**Aproximación correcta en crisis:**
1. Semana 1-2: 80% consultoría one-shot ("compliance audit week" × 2-3 clientes = USD 3-9K cash). 20% setup de infra compartida (Supabase template, cuentas Stripe/Anthropic, dominio).
2. Semana 3-6: 60% consultoría (mantener cash-flow). 40% construir DPOPro MVP sobre lo aprendido en las consultorías (cada consultoría es research de usuario + plantillas + casos de estudio).
3. Semana 7+: cuando el cash acumulado cubra 12-16 semanas más, bajar consultoría a 20% y subir producto a 80%.

El Claude Code Opus ilimitado se quema parcialmente en herramientas de consultoría (plantillas, automatización de auditorías) en lugar de 100% en el producto SaaS. **Eso es aceptable porque esas mismas herramientas aceleran el producto después.**

### 1.6 Plan de ingresos mes 1-6 (Escenario A, ruta servicio-first)

| Mes | Consultoría one-shot | Producto SaaS MRR | Total | Acumulado |
|---|---|---|---|---|
| 1 | USD 3-6K | USD 0 | USD 3-6K | USD 3-6K |
| 2 | USD 4-8K | USD 500-1,500 (3-5 clientes DPOPro beta con 50% discount) | USD 4.5-9.5K | USD 7.5-15.5K |
| 3 | USD 3-6K | USD 2-4K | USD 5-10K | USD 12.5-25.5K |
| 4 | USD 2-4K | USD 4-7K | USD 6-11K | USD 18.5-36.5K |
| 5 | USD 1-3K | USD 6-10K | USD 7-13K | USD 25.5-49.5K |
| 6 | USD 0-2K (fade out) | USD 8-14K | USD 8-16K | USD 33.5-65.5K |

Asume: consultoría compliance-audit-week a USD 1,500-2,500 × 2-3/mes, y DPOPro que arranca en mes 2 con beta pricing y llega a 10-15 clientes en mes 6. **Break-even operativo (USD 3-5K MRR del SaaS solo) en mes 4-5.**

### 1.7 Indicador pivot-o-quit (Escenario A)

**Mes 1, día 30:** si consultoría < USD 2K + producto no empezado, quit a empleo inmediato.
**Mes 2, día 60:** si producto MVP no lanzado + consultoría no sostiene USD 3-4K/mes, quit a empleo.
**Mes 3, día 90:** si MRR del SaaS < USD 1K + consultoría no sostiene, quit a empleo. A esta altura el Claude Code Opus ilimitado terminó hace semanas; si no hay producto con pulso, la ventaja temporal se perdió.

### 1.8 Plan B (Escenario A, si servicio-first falla mes 1)

**Plan B1 — Aceptar rol UX full-time remoto USA/EU** (USD 3-8K/mes). Onboarding 2-4 semanas. El producto SaaS se convierte en side-project que usa Claude Code personal (plan Max USD 200/mes) + fines de semana. Ver Escenario E.

**Plan B2 — Préstamo familiar USD 5-10K a 6-12 meses con interés bajo** para extender runway a Escenario B (6-12 semanas). Evaluar solo si hay red familiar dispuesta sin tensiones. Ver sección 7.

**Plan B3 — Vender horas mayoristas a una agencia UX que revenda** (USD 25-35/hora, 30-40h/semana). Menos ingreso por hora pero 100% utilización garantizada. USD 3-5K/mes fijos.

### 1.9 Distribución de tiempo semanal (Escenario A, semanas 1-4)

- **Consultoría (ventas + delivery):** 30-40h/semana (75-85%).
- **Producto SaaS (solo infra + research durante consultorías):** 5-10h/semana (10-15%).
- **Cuidado personal + familia + descanso:** 10-15h/semana activo (no contabilizado pero crítico; sin esto el cliente rompe en 3-4 semanas).
- **Administración (cobros, impuestos, legal):** 2-4h/semana.

**Total laboral activo: 45-55h/semana.** Agotador pero sostenible 8-12 semanas con disciplina.

---

## 2. Escenario B — Runway 6-12 semanas (1.5-3 meses). Comprimido

### 2.1 Situación

Cliente tiene USD 6-15K ahorrados. Costo de vida USD 1.5-2.5K/mes. Puede vivir 8-10 semanas sin ingreso si corta discrecionales. Puede vivir 14-18 semanas si recorta al hueso + familia ayuda con housing. **Tiene margen para ejecutar SaaS pero sin lujo de lentitud.**

El Top 3 V1 entra en zona de peligro pero no muerte. El ciclo 45-90 días de LOPDP DPOaaS es aceptable si cierra 2-3 clientes a USD 999-1,499/mes. El ciclo 30-45 días de Shopify funciona si el volumen llega. Radar SRI es el más seguro por time-to-revenue.

### 2.2 ¿Qué producto tiene mayor probabilidad de primer cliente en semana 5-7?

**Radar SRI.** Distribución peer-to-peer en grupos FB contadores + YouTubers contabilidad EC no depende de comité de compra ni ciclo enterprise. Un contador ve un post útil + comenta + descarga trial + convierte en 3-5 días. Con un post viral (realista en grupo de 15-20K miembros con angle específico NAC-DGERCGC25-00000017), semana 3-4 ya hay 10-20 contadores en trial y semana 5-6 convierten 3-5 pagantes × 30 empresas × USD 9 = USD 810-1,350 MRR. No es break-even pero es pulso.

**Shopify→SRI** es segundo: self-serve permite primer pagador en semana 3-4 vía warm intros contadores e-commerce, pero volumen a USD 3K MRR requiere 50+ tiendas que se acumulan mes 3-4.

**LOPDP DPOaaS** es tercero: primer cliente cerrable semana 6-8 solo con warm intros del cliente o partnership acelerado. Ticket alto compensa volumen pero ciclo largo = entra al día 60+ del runway.

### 2.3 Cold outreach a warm leads existentes

El cliente tiene red Enregla core (PyMEs que ya usaron el software original). Ese warm-list es 50-200 PyMEs identificables. **Este es el canal más productivo en escenario B, no explotado en V1 adecuadamente.**

Mapeo: de esas 50-200, ¿cuántas son:
- Sujetos obligados DPO (clínicas, financieras, colegios privados) → **LOPDP DPOaaS:** probablemente 5-15. Outreach personalizado con video Loom de 2 min. Conversión 20-30% a demo = 1-4 clientes en 4-6 semanas.
- E-commerce Shopify/Tiendanube → **Shopify→SRI:** probablemente 10-30. Conversión 30-50% a trial = 3-15 clientes.
- Contadores que atienden sus PyMEs → **Radar SRI:** 5-15 contadores identificables. Revenue-share → 100-300 empresas monitoreadas.

**Recomendación B:** el cliente NO elige un producto a ciegas. Mapea su warm-list primero, y construye el producto donde hay más warm leads conversables. Probablemente Shopify→SRI o Radar SRI ganan por número.

### 2.4 Pricing: ¿cobrar anual adelantado desde día 1?

**Sí. Absolutamente sí.** En escenario B comprimido, cobrar anual adelantado con 15-20% descuento **extiende runway inmediatamente**.

Matemática: un cliente DPOaaS Pro USD 999/mes × 12 meses × (1 - 0.15) = **USD 10,189 cobrados en día 1**. Tres clientes anuales adelantados = USD 30,567 cash inmediato = 12-18 semanas de runway adicional garantizado. Esto transforma escenario B en escenario D automáticamente.

**Cómo venderlo:** "Te ofrezco 2 meses gratis si pagas anual adelantado" (equivalente a 16.7% discount). Para sujeto obligado con presupuesto anual compliance, esto es absolutamente vendible. Muchas empresas EC prefieren pagar anual (1 factura → 1 aprobación) a mensual (12 facturas → 12 aprobaciones contables).

Para Shopify→SRI a USD 79/mes, anual = USD 790 (17% off). Merchants con GMV USD 200K+/año encuentran trivial.

Para Radar SRI a USD 9/empresa × 30 empresas × 12 meses × 0.85 = USD 2,754 por contador anual. Más difícil pero algunos contadores con flujo de caja aceptan.

### 2.5 Ranking revisado Top 3 (Escenario B)

1. **Radar SRI** — time-to-revenue rápido + distribución peer-to-peer no requiere red enterprise + cobrar anual a primeros 10-15 contadores extiende runway a 16-20 semanas.
2. **Shopify→SRI private app** — warm intros contadores e-commerce + self-serve + volumen medio acumulable.
3. **LOPDP DPOaaS** — solo si cliente tiene 3-5 warm leads DPO en su red Enregla core. Si no, escenario B es riesgoso para LOPDP.

### 2.6 Producto ganador (Escenario B): Radar SRI con anual agresivo

Ganador: **Radar SRI con push agresivo a anual adelantado** + opción de mantener DPOPro como producto #2 en roadmap mes 3-4 usando código compartido.

Justificación: runway B no permite esperar ciclo B2B enterprise. Radar SRI tiene la menor varianza de outcome. Post viral + anual adelantado puede cerrar 10-20 contadores × USD 2,000-3,000 anual = USD 20-60K cash en 8-10 semanas. Eso es suficiente para extender a escenario D y luego pivotar recursos a DPOPro como producto premium.

### 2.7 Plan de ingresos mes 1-6 (Escenario B, Radar SRI)

| Mes | Clientes contadores | Empresas monitoreadas | MRR | Anual adelantado cobrado | Cash acumulado |
|---|---|---|---|---|---|
| 1 | 3-5 | 60-120 | USD 540-1,080 | USD 3-6K (1-2 anuales) | USD 4-8K |
| 2 | 8-15 | 200-400 | USD 1,800-3,600 | USD 6-12K | USD 11-22K |
| 3 | 20-35 | 500-900 | USD 4,500-8,100 | USD 10-20K | USD 25-45K |
| 4 | 35-55 | 900-1,500 | USD 8,100-13,500 | USD 5-10K | USD 38-70K |
| 5 | 50-80 | 1,400-2,200 | USD 12.6-19.8K | USD 5-10K | USD 55-100K |
| 6 | 70-100 | 1,900-2,900 | USD 17.1-26.1K | USD 3-5K | USD 75-130K |

Asumiendo 40% de clientes pagan anual adelantado en primeros 3 meses (alto por el push específico).

### 2.8 Indicador pivot-o-quit (Escenario B)

**Día 30:** si < USD 1K MRR + 0 clientes anuales adelantados, reevaluar canal (¿el grupo FB respondió? ¿los YouTubers aceptaron colab?).
**Día 60:** si < USD 3K MRR, pivotar a Shopify→SRI con stack compartido (7-10 días pivote).
**Día 90:** si < USD 6K MRR total, aceptar rol UX remoto + mover producto a side-project. No es fracaso; es cambio de escenario.

### 2.9 Plan B (Escenario B)

**Plan B1 — Pivote a Shopify→SRI** en mes 2-3 manteniendo infra multi-tenant compartida. Aprovecha warm list merchants .ec.
**Plan B2 — Agregar consultoría productizada** (1-2 compliance audits/mes USD 1.5-2.5K) mientras el SaaS crece. Extiende runway 4-6 semanas adicionales.
**Plan B3 — Freemium + consultoría híbrida** (ver sección 6).

### 2.10 Distribución de tiempo semanal (Escenario B)

- **Producto (desarrollo + iteración):** 20-25h/semana (45%).
- **Ventas + distribución (posts FB, outreach, demos, partnerships):** 15-20h/semana (35%).
- **Consultoría opcional (1 proyecto/mes):** 5-10h/semana (15%).
- **Admin + cuidado personal:** 5h/semana activo.

**Total: 45-55h/semana.**

---

## 3. Escenario C — Runway 12-24 semanas (3-6 meses). Saludable para SaaS bootstrap

### 3.1 Situación

Cliente tiene USD 15-40K ahorrados + vida relativamente austera. Es el escenario que el maestro V1 asumió implícitamente. El Top 3 V1 ejecuta como diseñado. Hay margen para ciclo B2B LOPDP (3-8 semanas × 3-5 clientes = mes 3-4 break-even).

### 3.2 Top 3 V1 aplica como está

El ranking V1 sigue vigente con ajustes menores:
1. **LOPDP DPOaaS** — ticket alto + ventana regulatoria + moat content legal + DPO humano en loop. Break-even mes 3-4 con 3-5 clientes.
2. **Shopify→SRI** — distribución App Store en mes 2-3 + expansión LATAM paralela mes 4-6.
3. **Radar SRI** — time-to-revenue rápido + grupos FB distribución. Menor upside que #1 pero mayor certeza mes 2-3.

### 3.3 Mejoras al plan V1 (qué NO hacer para no quemar runway)

El riesgo en escenario C no es lentitud, es **quemar runway en cosas estúpidas**. Lista de qué NO hacer:

**NO 1 — Paid ads prematuros antes de mes 3.** Google Ads LOPDP EC es USD 3-8 CPC con CR 1-3%. USD 300-800 para un lead. Sin product-market fit validado, esto es quemar USD 2-5K/mes sin retorno. **Regla:** cero paid ads hasta que haya ≥10 clientes pagantes orgánicos con LTV medible.

**NO 2 — Contratar full-time early.** Tentación: contratar DPO humano full-time mes 3 para escalar tier DPOaaS. Problema: el contractor a USD 80-120/hora × 4h/mes × 5 clientes = USD 1,600-2,400/mes. Full-time son USD 2,500-4K/mes salario + cargas 20% = USD 3-5K/mes. Break-even full-time requiere ≥15 clientes DPOaaS. **Regla:** solo contractors hasta llegar a 20+ clientes del tier que requiere ese recurso.

**NO 3 — Perfeccionismo UX por >2 semanas.** El cliente es UX/UI designer. Tentación peligrosa: iterar la landing 6 veces, rediseñar el onboarding 4 veces. Cada semana perdida en UX-polishing es semana perdida de ventas. **Regla:** ship v1 feo y funcional día 12, itera UX en paralelo con ventas.

**NO 4 — Conferencias presenciales USD 500-2K caras.** AmCham, Congreso Salud, asamblea ASOBANCA tienen valor de networking pero costo alto (inscripción + hospedaje + días perdidos). **Regla:** máximo 1 conferencia/trimestre hasta USD 15K MRR; priorizar LinkedIn + webinars gratuitos.

**NO 5 — Product Hunt launch antes de 100 usuarios.** PH launch sin tracción base = ranking #40+, cero efecto. **Regla:** esperar a tener 50-100 usuarios activos antes de PH; launch mes 3-4.

**NO 6 — Expansión LATAM antes de saturar EC.** Tentación: mes 3 agregar Colombia Habeas Data. Problema: 60-70% de producto reutilizable, pero 30-40% de content legal y GTM son totalmente nuevos. Eso consume 30-40h/semana. **Regla:** expandir a CO solo cuando MRR EC ≥ USD 20K (mes 6-9).

**NO 7 — Enterprise customization prematura.** Enterprise deal USD 3-5K/mes es tentador mes 2. Problema: customization = 80-120h extra de desarrollo que roba de product roadmap. **Regla:** enterprise solo mes 6+ con contrato mínimo USD 4K × 24 meses.

**NO 8 — Stock y equipo costoso.** Macbook M4 Max, cámara 4K, mesa ergonómica premium. El cliente bootstrap en escenario C debería vivir con su setup actual hasta USD 10K MRR. Cada USD 1K gastado en equipo es 1-2 semanas de runway.

### 3.4 Ranking revisado Top 3 (Escenario C)

Igual que V1: 1) LOPDP DPOaaS, 2) Shopify→SRI, 3) Radar SRI.

### 3.5 Producto ganador (Escenario C): LOPDP DPOaaS como V1

El runway permite ejecutar la tesis #1 del V1 con disciplina. 3-5 clientes en 60-90 días = USD 3-7.5K MRR. Mes 6: USD 15-25K MRR.

### 3.6 Plan de ingresos mes 1-6 (Escenario C, LOPDP DPOaaS)

| Mes | Clientes Growth | Clientes Pro | Clientes DPOaaS | MRR | ARR run-rate |
|---|---|---|---|---|---|
| 1 | 1-2 | 0 | 0 | USD 500-1K | USD 6-12K |
| 2 | 3 | 1-2 | 0 | USD 2.5-3K | USD 30-36K |
| 3 | 5 | 3 | 1 | USD 6.5K | USD 78K |
| 4 | 7 | 5 | 2 | USD 10.5K | USD 126K |
| 5 | 10 | 7 | 4 | USD 16.8K | USD 201K |
| 6 | 13 | 10 | 6 | USD 23K | USD 276K |

Break-even operativo mes 3. Runway extendido indefinidamente mes 4.

### 3.7 Indicador pivot-o-quit (Escenario C)

**Día 30:** 1-2 clientes pagantes + 3-5 demos programadas. Si < 2 clientes pagantes, revisar pricing o buyer persona.
**Día 60:** USD 3-5K MRR. Si < USD 2K MRR, pivote a Radar SRI (stack compartido).
**Día 90:** USD 8-15K MRR + 1 partnership estudio jurídico. Si < USD 5K MRR, reevaluar.

### 3.8 Plan B (Escenario C)

**Plan B1 — Pivote a Radar SRI** reutilizando stack (70% de código compartible). Time-to-pivote 7-10 días.
**Plan B2 — Agregar tier Growth USD 199/mes** para PyMEs no-DPO-obligadas y ampliar funnel.
**Plan B3 — Partnership revenue-share 30% con 1-2 estudios jurídicos** en lugar de 20% para acelerar volumen.

### 3.9 Distribución de tiempo semanal (Escenario C)

- **Producto (desarrollo + iteración):** 20-25h/semana (45%).
- **Ventas enterprise (outreach, demos, partnerships):** 15-20h/semana (35%).
- **Customer success (onboarding + soporte):** 5-10h/semana (15%).
- **Admin + cuidado personal:** 5h/semana activo.

**Total: 45-55h/semana.**

---

## 4. Escenario D — Runway 24+ semanas (6+ meses). Cómodo

### 4.1 Situación

Cliente tiene USD 40-80K ahorrados + runway 6-12 meses. No bajo presión inmediata. Puede ejecutar ciclos largos enterprise. **Este es el escenario donde productos descartados por ciclo largo en V1 son rehabilitables.**

### 4.2 ¿Vale pivotar a producto con mayor upside pero ciclo más largo?

**Sí, parcialmente.** El V1 mató Third-party risk UAFE y Enregla Multi-Sede primarily por ciclo B2B enterprise incompatible con runway 3-6 meses. Con runway 24+ semanas, esos ciclos son navegables.

### 4.3 Third-party risk UAFE — ¿rehabilitable?

**Sí, con pivote.** V1 iter-09 mató UAFE por:
1. Ciclo enterprise 3-8 meses → **resuelto en escenario D** (tiene tiempo).
2. 5 scrapers frágiles → **NO resuelto**; sigue siendo bloqueador técnico para solista.
3. Riesgo legal LOPDP de scraping → **mitigable** con partnership con buró de crédito (Equifax EC) que provea data con convenio legal.
4. Plutto (YC) entrando LATAM → **NO resuelto**; amenaza competitiva real.
5. Costo operativo VPS + captcha + proxies → **mitigable con partnership Equifax** (ellos absorben scraping legal).

**Pivote rehabilitable UAFE:**
- NO construir scrapers. Partner con buró de crédito EC (Equifax, Datacrédito Advisors EC, o Coface Ecuador) que provee API de consulta. Ticket del SaaS: USD 299-999/mes. Cliente paga buró aparte (USD 1-3K/mes por volumen).
- Foco en UX + workflow UAFE + reportes RESU/ROS + alertas PEP, no en data acquisition.
- Canal: partnerships con 2-3 estudios jurídicos especializados en compliance financiero + cold outreach a 200 Oficiales de Cumplimiento en LinkedIn.
- Time-to-first-client: 4-6 meses. Factible en escenario D.

**Sigue siendo menos atractivo que LOPDP DPOaaS** porque: (a) Plutto es amenaza real, (b) TAM EC de sujetos obligados UAFE es ~300 entidades serias (versus 975 sujetos obligados LOPDP), (c) ticket similar pero ciclo más largo. No es *mejor* que LOPDP, es *adicional* como opción.

### 4.4 Enterprise deals: ¿vale cortejar 1-2 grandes?

**Sí, con disciplina.** Un enterprise deal de LOPDP para grupo financiero (Banco Pichincha con 300+ sucursales, o grupo asegurador como Equinoccial) a USD 5-15K/mes representa 6-15 clientes PyME en un solo contrato. Ciclo: 4-8 meses desde primer contacto a firma.

**Recomendación D:** cortejar máximo 2 enterprise deals como "pipeline de alto valor" mientras el producto crece orgánicamente. Cada enterprise requiere 20-30h de ciclo (pitch → RFP → negociación → contrato → implementation planning). **Regla:** máximo 20% del tiempo en enterprise; resto en PyME-mid-market.

### 4.5 Ranking revisado Top 3 (Escenario D)

1. **LOPDP DPOaaS + pipeline enterprise 1-2 cuentas** — producto principal + upside 10x con enterprise.
2. **Third-party risk UAFE pivoteado a partnership buró** — producto secundario mes 4-6 con stack Supabase compartido.
3. **Shopify→SRI con expansión LATAM agresiva** — expansión CO/MX desde mes 4.

Radar SRI baja a #4; su principal virtud (time-to-revenue rápido) pierde valor en escenario D donde hay margen para jugadas largas.

### 4.6 Producto ganador (Escenario D): LOPDP DPOaaS con enterprise + UAFE en mes 6

Stack compartido + target parcialmente compartido (financieras obligadas a ambos LOPDP + UAFE). Una venta enterprise a cooperativa segmento 1-2 puede incluir ambos módulos = USD 2.5-4K/mes por cliente.

### 4.7 Plan de ingresos mes 1-6 (Escenario D)

| Mes | LOPDP MRR | UAFE MRR | Enterprise deals | Total MRR | ARR |
|---|---|---|---|---|---|
| 1 | USD 1K | - | - | USD 1K | USD 12K |
| 2 | USD 3.5K | - | - | USD 3.5K | USD 42K |
| 3 | USD 7.5K | - | 1 en pipeline | USD 7.5K | USD 90K |
| 4 | USD 12K | USD 300 (1 cliente early) | 2 en pipeline | USD 12.3K | USD 148K |
| 5 | USD 18K | USD 900 | 1 firmado USD 5K | USD 23.9K | USD 287K |
| 6 | USD 26K | USD 2K | 2 firmados = USD 10K | USD 38K | USD 456K |

### 4.8 Indicador pivot-o-quit (Escenario D)

Más relajado que otros escenarios. Pivote si:
**Día 90:** < USD 8K MRR (vs target USD 15-20K).
**Día 180:** < USD 25K MRR + 0 enterprise cerrado.

### 4.9 Plan B (Escenario D)

**Plan B1 — Aceptar 1-2 contracts UX consulting** USD 3-5K/mes fijos mientras enterprise cierra. Extiende runway y baja ansiedad.
**Plan B2 — Contratar 1 AE (account executive) part-time** mes 4-5 a USD 1.5-2.5K fijo + 10% comisión para acelerar enterprise pipeline. Requiere tener ≥USD 15K MRR primero.
**Plan B3 — Aplicar a aceleradora LATAM** (ver sección 8) con tracción acumulada.

### 4.10 Distribución de tiempo semanal (Escenario D)

- **Producto:** 15-20h (35%).
- **Ventas enterprise + mid-market:** 20-25h (45%).
- **Customer success + partnerships:** 8-12h (20%).
- **Admin + cuidado personal:** 5h.

**Total: 45-55h/semana.**

---

## 5. Escenario E — Runway ilimitado (side-project mientras trabaja full o part-time)

### 5.1 Situación

Cliente acepta rol UX full-time (USD 4-8K/mes remoto USA/EU) o part-time (USD 2-4K/mes con 20-25h/semana). Runway ilimitado, pero tiempo dedicado al producto cae a 10-20h/semana. Los 12 días de Claude Code Opus ilimitado se usan intensivamente en las primeras 2 semanas y luego se pierden; el trabajo a partir de día 13 es con Claude Code normal (plan Max USD 200/mes o SDK tokens).

### 5.2 ¿Qué producto es óptimo para cadencia más lenta pero runway infinito?

**La respuesta es contra-intuitiva:** los productos con ciclos largos y mayor defensibilidad **vuelven a ser viables**. Runway infinito + tiempo limitado = preferir productos con low-touch después del MVP, ticket alto, churn bajo.

**Ranking revisado para Escenario E:**

1. **Enregla Multi-Sede (rehabilitado)** — V1 lo mató por ciclo B2B 2-4 meses. En Escenario E, los 2-4 meses son aceptables. Ticket alto USD 500-3K/mes × sedes. 5-10 clientes = USD 15-25K/mes. Low-touch post-implementación. **Es el producto IDEAL para side-project** porque el dolor es profundo, la competencia es BPOs caros (no otros SaaS), y el churn es <5%/año por switching cost altísimo.

2. **LOPDP DPOaaS** — ciclo B2B 6-8 semanas manejable con 10h/semana ventas. Ticket alto. Customer success requiere presencia pero no 24/7 (DPIAs y ARCO+ son eventos puntuales, no streams continuos).

3. **Third-party risk UAFE rehabilitado** (ver Escenario D). Pivoteado a partnership buró, ciclo 4-6 meses, ticket USD 299-999/mes. Defensible.

### 5.3 ¿Los ciclos largos (UAFE, Enterprise) vuelven a ser viables?

**Sí.** El único criterio de descarte en V1 fue "ciclo incompatible con runway". Sin esa restricción, los productos enterprise son preferibles porque:
- Ticket alto × pocos clientes = poco overhead operativo.
- Churn bajo = MRR estable.
- Moat alto = defensible.

### 5.4 ¿Qué producto NO requiere customer success 24/7?

Los productos que generan tickets intermitentes (brechas LOPDP cada 1-12 meses, solicitudes ARCO+ 0-5/mes, renovación contratos encargados 1/año) son compatibles con part-time founder. El cliente responde en 24-48h, no en 2h.

**Productos que SÍ requieren 24/7 (NO aptos para escenario E):**
- Voice AI (llamadas entrantes en tiempo real).
- Shopify→SRI sync (sync debe funcionar siempre; errores de sync bloquean facturas SRI del merchant → soporte urgente).
- Radar SRI (alertas día 5-7 requieren disponibilidad en esa ventana mensual).

**Productos compatibles con part-time:**
- LOPDP DPOaaS (tickets episódicos).
- Enregla Multi-Sede (workflow gestionado por cliente, founder interviene en renovaciones anuales).
- UAFE (reportes RESU mensuales programados).

### 5.5 Producto ganador (Escenario E): Enregla Multi-Sede vertical farmacias + Difare partnership

V1 iter-09 mató Enregla Multi-Sede standalone pero lo resucitó fusionado con ARCSA farmacias + canal Difare como "Enregla Farma". En Escenario E, el canal Difare (8-14 meses de partnership building) es factible. El producto captura farmacias cadenas medianas (Pharmacy's, regionales) + farmacias independientes que compran a Difare.

Tesis: 30-60 clientes farmacia × USD 89/mes × 12 meses = USD 32-64K/año MRR = USD 390-770K ARR en 18-24 meses. Side-project perfect: low-touch, canal owned (Difare distribuye), moat profundo (ARCSA + LUAE + ambiental + inventario controlados), switching cost alto.

**Alternativa E (si Difare no cierra):** LOPDP DPOaaS con expectativa de 20-40 clientes sujetos obligados en 18-24 meses (vs 10-12 meses en escenario C). Mismo producto, cadencia lenta.

### 5.6 Plan de ingresos mes 1-12 (Escenario E, Enregla Farma)

| Mes | Full/part-time income | Producto MRR | Total | Notas |
|---|---|---|---|---|
| 1-3 | USD 4-6K × 3 = 12-18K | USD 0 | USD 12-18K | MVP building + Difare outreach |
| 4-6 | USD 4-6K × 3 = 12-18K | USD 500-1,500 | USD 13.5-19.5K | Piloto 3-5 farmacias |
| 7-9 | USD 4-6K | USD 2-4K | USD 6-10K/mes | Difare framework agreement |
| 10-12 | USD 4-6K | USD 6-10K | USD 10-16K/mes | Scaling via Difare |
| 13-18 | USD 2-4K (decrease) | USD 12-20K | USD 14-24K/mes | Transition full-time al producto |
| 19-24 | USD 0 | USD 20-35K | USD 20-35K/mes | Full-time founder |

### 5.7 Indicador pivot-o-quit (Escenario E)

**Mes 6:** si 0 contacto productivo con Difare + MVP no lanzado + 0 pilotos, pivote a LOPDP DPOaaS (más directo a buyer, menos dependencia canal).
**Mes 12:** si MRR < USD 5K, reevaluar si el side-project es viable (time invertido vs income del full-time).
**Mes 18:** MRR < USD 15K = aceptar que el side-project no escalará y mantener como complemento pequeño.

### 5.8 Plan B (Escenario E)

**Plan B1 — Pivote a LOPDP DPOaaS** con ciclo más directo (sin canal Difare). Tiempo-a-primer-cliente más corto (8-10 semanas) compensa falta de distribución.
**Plan B2 — Aumentar horas side-project** (20h/semana → 30h/semana) durante 3-6 meses para acelerar, reduciendo horas del full-time.

### 5.9 Distribución de tiempo semanal (Escenario E)

- **Trabajo full-time/part-time pagado:** 30-40h/semana.
- **Producto side-project:** 10-15h/semana (nights + weekends).
- **Admin + cuidado personal + familia:** 10-15h activo.

**Total: 50-70h/semana.** Sostenible 6-12 meses pero desgastante; requiere disciplina + apoyo familiar.

---

## 6. Sección adicional — "Freemium + consultoría" como estrategia híbrida

### 6.1 La propuesta

**Enregla Serve (servicios humanos) + Enregla App (software).** Cliente ofrece:
- **Enregla App tier Free:** registro de actividades básico + aviso de privacidad + 2 contratos encargados generados con IA. Sin DPO humano, sin audit trail firmado, sin widget ARCO+ embebible.
- **Enregla Serve paquetes one-shot:**
  - Compliance audit LOPDP: USD 1,500 (5 días hábiles).
  - DPIA customizado por proyecto: USD 800 (3-5 días).
  - Respuesta a solicitud ARCO+ compleja: USD 300 (2 días).
  - Representación en inspección SPDP: USD 1,500-3K (por evento).
- **Enregla App tier paid:** USD 199-1,499/mes según tier.

### 6.2 ¿Debe proponerse como default?

**Sí, con matices importantes.** La estrategia híbrida tiene tres ventajas concretas:

1. **Acelera cash-flow.** Los servicios one-shot generan pagos inmediatos (30 días max) vs el SaaS que genera MRR pero requiere acumulación. En escenario A-B, esto es oxígeno puro.

2. **Construye moat de conocimiento específico.** Cada auditoría LOPDP ejecutada manualmente enseña al cliente (y al producto vía feedback loop) qué plantillas fallan, qué edge cases hay, qué preguntas confunden. El producto mejora más rápido.

3. **Captura el segmento "no-self-serve"** (50-60% del mercado EC). Muchas PyMEs EC prefieren "contrátame y hazmelo" a "dame un software y yo lo uso". Los software-only SaaS pierden este segmento.

**Matices de cuándo NO aplica:**

- **Escenario C-D saludable/cómodo:** la estrategia híbrida puede ser trampa. Si el cliente dedica 50% del tiempo a servicios, el producto SaaS crece 50% más lento. A runway 6+ meses, es preferible SaaS puro que escala mejor.
- **Escenario E side-project:** inaplicable porque el cliente no tiene horas para delivery manual de servicios.

**Recomendación:** proponer híbrida como **default en escenarios A-B**, como **opcional-táctica en C** (solo si no hay tracción en mes 2), y como **anti-patrón en D-E**.

### 6.3 Modelo operativo híbrido

**Pricing mental:**
- Servicios one-shot cubren 40-60% de ingreso mes 1-3.
- SaaS MRR cubre 40-60% de ingreso mes 4-6.
- Mes 7+: SaaS domina (70-90%); servicios son opt-in de alto valor.

**Mecanismo de upsell:**
1. Cliente contrata auditoría USD 1,500 one-shot.
2. Durante entrega, cliente ve el dashboard SaaS (el consultor lo usa como herramienta).
3. Consultor ofrece "migra a tier Pro USD 999/mes y te damos 2 meses gratis". Conversión 30-50% realista.

**Riesgos del modelo híbrido:**
- **Confusión de posicionamiento:** cliente ve "consultoría + software" y duda qué eres. Solución: landing con dos CTAs claras ("Empieza gratis" → SaaS self-serve; "Habla con un DPO" → servicios).
- **Trampa de consultor:** si los servicios crecen más que el SaaS, el cliente acaba como agencia, no como SaaS founder. Exit thesis se muere. Solución: cap de servicios a 40h/semana; rechazar clientes si excede.
- **Pricing canibalístico:** cliente piensa "por USD 1,500 me hicieron todo una vez, ¿para qué pago USD 999/mes?". Mitigación: servicios one-shot no incluyen workflow continuo (audit trail, ARCO+ inbox, renovaciones).

---

## 7. Sección adicional — "Préstamo / Inversión"

### 7.1 Opciones evaluadas

**Opción 7.1a — Préstamo bancario Ecuador.** Bancos EC (Pichincha, Guayaquil, Produbanco) ofrecen créditos de consumo USD 3-15K a tasas 12-17% anual. Plazo 12-36 meses. Requisitos: score crediticio bueno + historial Buró de Crédito + aval o garantía. Cuota mensual USD 5K a 24 meses / 15% = USD 241/mes. Manejable si el producto genera USD 2-3K MRR al mes 3-4.

**Opción 7.1b — Tarjeta de crédito.** Disponibilidad inmediata USD 3-10K según cupo. Tasa 20-30% anual. Peor opción financiera pero sin fricción. Solo aceptable si se paga en < 3-4 meses.

**Opción 7.1c — Friends & family (F&F) sin equity.** Préstamo USD 5-20K con interés 3-8% o sin interés. Plazo flexible. Riesgo: tensión familiar si el producto fracasa. Condición: contrato escrito + cronograma claro de pago.

**Opción 7.1d — F&F con equity.** SAFE o convertible note USD 20-50K por 5-10% del futuro company. Requisitos: friends & family con capacidad de riesgo + cliente dispuesto a diluir. Difícil encontrar en círculo familiar EC promedio (cultura local prefiere préstamo a equity). Útil si el cliente tiene contactos con profesionales senior (ex-jefes, mentores).

**Opción 7.1e — Angel investor EC/LATAM.** Quito tiene red de ángeles pequeña (~50-100 activos). Buenos Aires / São Paulo / CDMX son más grandes. Ticket típico USD 25-100K por 3-8% dilución. Proceso: 2-6 meses desde primer pitch a wire. No apto para crisis (A-B), adecuado para D-E.

### 7.2 Trade-off: dilución vs fracaso por falta de tiempo

**Regla heurística:** si el runway es la única barrera al éxito (producto es sólido, tracción temprana presente, solo falta tiempo), diluir 5-10% por USD 25-50K es buen trade-off.

**Si el producto aún no tiene tracción (mes 1-2), diluir ahora es peor.** Porque:
- Valuación es baja (pre-seed EC: USD 250K-500K post-money).
- Cada 5% diluido vale USD 12-25K. Es barato pero arde si el producto escala.
- Mejor: esperar 3-4 meses, acumular 10-20 clientes, subir valuación a USD 1-2M, diluir el mismo 5% por USD 50-100K.

### 7.3 Cuándo SÍ pedir préstamo F&F

- **Escenario A-B** con producto-market fit validado (warm leads conversando) pero runway roto: préstamo USD 5-10K a 6-12 meses sin interés a F&F es razonable. Evita diluir early + extiende runway 3-6 semanas.
- **Escenario C** con oportunidad de acelerar (contratar AE, paid ads con ROI positivo medido): préstamo USD 5-15K puede tener sentido si la matemática cierra.

### 7.4 Cuándo NO

- **Escenario A sin tracción.** Endeudarse sin evidencia de product-market fit es doble pérdida: producto muere + deuda queda.
- **Crédito consumo bancario con cuota > 10% del MRR proyectado.** Si MRR mes 3 proyectado es USD 3K, cuota > USD 300 es arriesgado.
- **Equity early sin necesidad clara.** Solo diluir si no hay otra opción.

### 7.5 Recomendación por escenario

| Escenario | Préstamo recomendado | Equity recomendado |
|---|---|---|
| A (< 6 sem) | F&F sin interés USD 3-5K solo si tracción parcial | NO (valuación muy baja) |
| B (6-12 sem) | F&F USD 5-10K sin interés + cronograma | NO (esperar mes 3-4) |
| C (12-24 sem) | Préstamo bancario USD 5-15K si ROI claro | Solo si angel con smart money |
| D (24+ sem) | Opcional USD 10-30K para acelerar | Convertible note si angel estratégico |
| E (side-project) | NO necesario | NO necesario |

---

## 8. Sección adicional — "Aplicar a YC Spring 26 / Antler / Techstars / LATAM VC"

### 8.1 Aceleradoras en radar

**YC (Y Combinator)** — Spring 2026 (P26) está actualmente en rolling admission. Ticket USD 500K por 7%. Batch remoto + tres semanas Bay Area. Alumni network top-tier. Requisitos: fundadores full-time, producto con tracción temprana (USD 5-20K MRR ideal), angle diferenciado.

**Antler** — programa de 6 meses en Bogotá, CDMX, NYC (LatAm regional). Ticket USD 125K por 12%. Aceptación 2-5% applications. Fit: fundadores sin co-founder (provee matching) + idea + track record.

**Techstars** — varios programas LATAM (Miami Fintech, NYC, CDMX cuando activo). Ticket USD 120K por 6-9%. Programa presencial 13 semanas. Fit: producto B2B SaaS con enterprise DNA.

**Platzi Ventures** — regional LATAM, foco EdTech + LATAM-first SaaS. Ticket USD 25-100K pre-seed. Más accesible para founder LATAM.

**500 Latam** — Ciudad de México. Ticket USD 150K por 10%. Programa 4 meses. Foco LATAM SaaS.

**Rockstart LATAM** — Bogotá. Ticket USD 100-150K por 6-10%. Foco LatAm growth.

**Imagine Labs / NXTP Ventures / Cometa** — VCs LatAm early-stage que hacen pre-seed USD 250K-1M.

### 8.2 ¿El producto elegido es apto?

**LOPDP DPOaaS (Top 3 V1 #1):**
- **YC:** fit moderado. YC ha financiado compliance startups (Oneleet, Probo, Complir, Archon, Golf). Foco LATAM-only es debilidad para YC (prefieren global). Argumento contra: "Ecuador es mercado pequeño". Argumento a favor: "base Ecuador pero replicable en toda LATAM hispano con 60-70% de producto compartido". Requiere USD 5-15K MRR + 20-40 clientes para ser competitive.
- **Antler:** fit alto (programa LATAM, compliance bien visto).
- **Techstars:** fit moderado-bajo (prefieren fintech core, compliance como horizontal).
- **Platzi/500 Latam/Rockstart:** fit alto, especialmente si el cliente tiene tracción EC + expansión CO/MX planeada.

**Shopify→SRI sync:**
- **YC:** fit bajo-moderado. Vertical e-commerce con Shopify es conocido pero "sync LATAM" es nicho. Synder ya es competencia global.
- **Antler/500 Latam:** fit moderado.

**Radar SRI:**
- **YC:** fit bajo. Mercado muy EC-specific.
- **Antler/Platzi:** fit moderado.

**Third-party risk UAFE:**
- **YC:** fit moderado-alto (Plutto YC ya existe; podrían querer competencia o podrían rechazar por overlap).
- **Antler/Techstars:** fit alto (fintech/compliance ángulo).

**Enregla Multi-Sede (Escenario E con farmacias):**
- **Antler/Platzi:** fit alto.
- **YC:** fit bajo (nicho LATAM).

### 8.3 Timeline realista

**YC P26 aplicación ahora:**
- Deadline rolling (aplicar 6-8 semanas antes del batch).
- Entrevista: 10 días después de submit.
- Decisión: 1 semana después de entrevista.
- Primer wire: 2-4 semanas después de accept.
- **Total: 8-12 semanas desde submit a dinero.** Incompatible con runway A (< 6 semanas).

**Antler batch Bogotá/CDMX:**
- Apply ahora para intake Q3/Q4 2026.
- Aceptación: 4-6 semanas después.
- Inicio programa: 2-4 meses después de aceptación.
- **Total: 4-8 meses desde apply a comenzar.** Incompatible con A-B; compatible con C-D-E.

**Platzi Ventures / 500 Latam:**
- Apply: rolling.
- Aceptación: 4-8 semanas.
- Wire: 4-6 semanas post-aceptación.
- **Total: 2-3 meses.** Compatible con C-D-E; tight con B.

### 8.4 Cuándo aplicar

**Recomendación por escenario:**
- **A:** NO aplicar ahora. La aceleradora no llega a tiempo. Priorizar cash inmediato.
- **B:** considerar Platzi / 500 Latam con tracción de mes 2-3. No YC (timing muy apretado).
- **C:** aplicar a YC S26 o P26 + Antler en paralelo mes 3-4 con USD 5-15K MRR.
- **D:** aplicar a YC + Antler + Platzi simultáneamente en mes 4-6. Cómodo timing.
- **E:** aplicar a Antler/Platzi si el producto crece a USD 10-20K MRR en side-project (año 1-2).

### 8.5 Dilución considerations

YC 7% por USD 500K → valuación implícita USD 7.1M post-money. Alto. Si el producto ya tiene USD 15-30K MRR, esto es aceptable. Si tiene USD 1-3K MRR, es caro (aceptas 7% cuando tu valuación mejorada con tracción podría ser USD 3-8M).

Antler 12% por USD 125K → valuación USD 1.04M. Razonable para early-stage pero no barato.

Platzi / 500 LatAm / Rockstart son menos agresivos pero menos prestige.

**Heurística:** aplicar a YC solo si confías en que entras + tracción justifica dilución; aplicar a Antler/Platzi como "seguro B" con más probabilidad de aceptación.

---

## 9. Matriz resumen — 5 escenarios × Top 3 V1 × Recomendación

### 9.1 Matriz principal

| | Escenario A (< 6 sem) | Escenario B (6-12 sem) | Escenario C (12-24 sem) | Escenario D (24+ sem) | Escenario E (side-project) |
|---|---|---|---|---|---|
| **LOPDP DPOaaS** | Inviable; ciclo largo mata runway | Solo si warm leads DPO existen (3-5) | Ganador; plan V1 aplica | Ganador + enterprise pipeline | Ganador alternativo (cadencia lenta OK) |
| **Shopify→SRI** | Inviable; self-serve demasiado lento | Segunda opción; warm intros contadores | Opción secundaria / pivote B | Expansión LATAM agresiva | Inaplicable (sync 24/7 requiere) |
| **Radar SRI** | Minimiza daño si falla | Ganador en B; time-to-revenue rápido | Plan B si LOPDP no tracciona | Secundaria; menor upside | Inaplicable (alertas día 5-7 requieren) |
| **Producto ganador real del escenario** | **Consultoría productizada one-shot** | **Radar SRI + anual adelantado** | **LOPDP DPOaaS V1** | **LOPDP DPOaaS + enterprise + UAFE** | **Enregla Farma (Multi-sede + ARCSA + Difare)** |
| **MRR proyectado mes 6** | USD 8-14K (mixto SaaS + consultoría) | USD 17-26K (Radar) | USD 15-25K (LOPDP) | USD 35-45K (LOPDP + UAFE + enterprise) | USD 6-10K (side) |
| **Break-even operativo** | Mes 4-5 | Mes 2-3 | Mes 3-4 | Mes 3-4 | Mes 10-14 |
| **Estrategia híbrida (freemium + consultoría)** | SÍ default | SÍ opcional-táctica | NO preferir SaaS puro | NO preferir SaaS puro | NO inaplicable |
| **Préstamo F&F USD 5-10K** | Quizá si tracción parcial | SÍ recomendable | Opcional | NO necesario | NO necesario |
| **Aplicar a aceleradora** | NO | Platzi/500 LatAm mes 3 | YC P26 + Antler mes 3-4 | YC + Antler + Platzi mes 4-6 | Antler si MRR > 10K |

### 9.2 Rotación del ranking Top 3 V1 según escenario

| Escenario | Rank #1 | Rank #2 | Rank #3 |
|---|---|---|---|
| A | **Consultoría productizada** (fuera de Top 3) | LOPDP one-shot (no SaaS) | Radar SRI (minimizar daño) |
| B | **Radar SRI** | Shopify→SRI | LOPDP DPOaaS |
| C | **LOPDP DPOaaS** | Shopify→SRI | Radar SRI |
| D | **LOPDP DPOaaS + UAFE + enterprise** | Shopify→SRI con LATAM expansion | Radar SRI |
| E | **Enregla Farma + Difare** | LOPDP DPOaaS (lento) | UAFE rehabilitado |

**Hallazgo #1:** el Top 3 V1 (LOPDP, Shopify, Radar) es óptimo SOLO en escenario C. En A rota a consultoría non-SaaS. En B rota a Radar #1. En D agrega UAFE rehabilitado. En E rota totalmente a Enregla Farma.

---

## 10. Árbol de decisión — el cliente sigue este flujo

```
INICIO: ¿Cuánto runway real tengo (ahorros / costo mensual de vida)?
│
├── < 6 semanas → ESCENARIO A
│   ├── ¿Tengo warm leads + habilidad UX para consultoría?
│   │   ├── SÍ → Servicio-first (compliance audit week USD 1,500-2,500 x 2-3/mes)
│   │   │   + Construir DPOPro como side durante consultoría
│   │   │   ↓
│   │   │   DECISIÓN MES 2: ¿Tengo 2 clientes consultoría firmados?
│   │   │   ├── SÍ → Continuar híbrido hasta MRR producto > USD 3K (mes 4-5)
│   │   │   └── NO → Plan B: empleo UX remoto USA/EU
│   │   └── NO → Empleo UX remoto USA/EU inmediato
│   │            + producto como side-project (= Escenario E)
│   │
│   └── Tiempo promedio a break-even: imposible sin consultoría
│
├── 6-12 semanas → ESCENARIO B
│   ├── ¿Tengo red contadores accesible (grupos FB)?
│   │   ├── SÍ → RADAR SRI con push agresivo a anual adelantado
│   │   │   ↓
│   │   │   DECISIÓN MES 1: ¿Post viral + 3-5 clientes pagantes?
│   │   │   ├── SÍ → Escalar (mes 2-3: 10-20 contadores)
│   │   │   └── NO → Pivote a Shopify→SRI o consultoría
│   │   └── NO → Mapear warm leads Enregla core
│   │       ├── Sujetos obligados DPO 5+ → LOPDP DPOaaS
│   │       ├── E-commerce 10+ → Shopify→SRI
│   │       └── Ninguno claro → Consultoría híbrida
│   │   ↓
│   │   PRÉSTAMO F&F USD 5-10K RECOMENDABLE para extender a 16-20 semanas
│   │
│   └── Tiempo a break-even: 8-12 semanas (Radar), 12-16 (Shopify), 16-20 (LOPDP)
│
├── 12-24 semanas → ESCENARIO C
│   ├── LOPDP DPOaaS V1 como está (plan maestro)
│   │   ↓
│   │   REGLA 30/60/90:
│   │   Día 30: 1-2 clientes pagantes
│   │   Día 60: USD 3-5K MRR
│   │   Día 90: USD 8-15K MRR + 1 partnership estudio
│   │   ↓
│   │   Si señales rojas en cualquier checkpoint → pivote a Radar SRI
│   │   (70% código reusable, 7-10 días pivote)
│   │
│   ├── EVITAR: paid ads antes de mes 3, contratar full-time, PH launch prematuro
│   └── Aplicar a Platzi/500 LatAm mes 3 con USD 3-5K MRR
│
├── 24+ semanas → ESCENARIO D
│   ├── LOPDP DPOaaS + pipeline enterprise 1-2 cuentas
│   │   + UAFE rehabilitado mes 4-6 (partnership buró)
│   │   ↓
│   │   MES 4-6: aplicar a YC P26 + Antler con USD 10-20K MRR
│   │   ↓
│   │   Aceleradora puede llegar con USD 125K-500K → escenario E / D+ / exit path
│   │
│   └── EVITAR: expansión LATAM antes de USD 20K MRR
│
└── SIDE-PROJECT (full-time o part-time pagado) → ESCENARIO E
    ├── ENREGLA FARMA (Multi-sede + ARCSA + Difare partnership)
    │   ↓
    │   MES 1-6: full-time income + MVP building
    │   MES 7-12: Difare framework agreement + pilots 3-5 farmacias
    │   MES 13-18: transition gradual a full-time producto
    │   MES 19-24: salir del empleo cuando MRR > USD 15-20K
    │
    ├── Plan B: LOPDP DPOaaS con cadencia lenta (18-24 meses a USD 15K MRR)
    └── No aplicar aceleradora hasta MRR > USD 10K
```

---

## 11. Hallazgos clave (3)

### 11.1 Hallazgo #1 — Risk-of-ruin

**El principal risk-of-ruin del cliente no es "elegir el producto equivocado"; es "ejecutar el producto correcto con el runway equivocado".**

Los tres productos del Top 3 V1 son sólidos en sus respectivas dimensiones. El error que mata founders bootstrap no es la idea; es ejecutar LOPDP DPOaaS (ciclo 6-8 semanas) con 4 semanas de runway, o ejecutar Radar SRI (volumen requerido) con expectativa de enterprise ticket. La fricción runway-vs-producto es el killer silencioso.

**Corolario:** antes de elegir producto, el cliente DEBE hacer el cálculo honesto de runway (ahorros / costo mensual real). Si da < 6 semanas, NO ES ESCENARIO DE SAAS puro. Es escenario de consultoría-first con producto en paralelo, o empleo + side-project.

**Sub-hallazgo:** el cobro anual adelantado con 15-20% discount es **el mecanismo más subestimado** para transformar escenario B en D instantáneamente. 3 clientes DPOaaS anuales = USD 30K cash = 20+ semanas adicionales. En V1 esto apareció como nota marginal; en V2 debería ser política de pricing default.

### 11.2 Hallazgo #2 — Estrategia híbrida freemium + consultoría

**Debe proponerse como default EXCLUSIVAMENTE en escenarios A y B.** En C-D es trampa de agencia; en E es inaplicable.

La estrategia híbrida resuelve el problema "cash-flow lento SaaS vs necesidad inmediata" usando la hora-humano como accelerator. Cada consultoría ejecutada es (a) cash inmediato, (b) research de producto gratis, (c) upsell path al SaaS. Pero canibalizar 50% del tiempo en servicios mata el crecimiento SaaS.

**Recomendación operativa:** cap de servicios a 30-40h/semana en escenarios A-B; transición a SaaS-puro (servicios opt-in premium) una vez MRR SaaS > USD 5K.

### 11.3 Hallazgo #3 — El Top 3 V1 no es universalmente óptimo

**Rota según escenario:**
- Escenario A: fuera del Top 3 V1 (consultoría productizada gana).
- Escenario B: Radar SRI sube a #1, LOPDP baja a #3.
- Escenario C: Top 3 V1 aplica como está.
- Escenario D: agrega UAFE rehabilitado (descartado en V1) como #2-3.
- Escenario E: rota a Enregla Farma (Multi-sede + ARCSA + Difare) que V1 mató como standalone pero resucitó en combinación.

**V1 es válido pero condicional.** V1 implícitamente asumió escenario C. Para otros escenarios, el Top 3 debe rotarse usando la matriz §9.

---

## 12. Próximas acciones (inmediatas, 24-48h)

1. **Cliente responde la pregunta A vs B vs C vs D vs E** con cálculo honesto: (ahorros líquidos - 1 mes contingencia) / costo mensual = semanas runway.
2. **Si runway < 6 semanas (A):** cliente decide esta semana entre (a) servicio-first hybrid, (b) empleo remoto + side. No hay opción SaaS puro.
3. **Si runway 6-12 semanas (B):** cliente mapea warm leads Enregla core en 48h (50-200 contactos categorizados por vertical). Decide entre Radar SRI / Shopify→SRI / LOPDP según densidad warm.
4. **Si runway 12-24 semanas (C):** cliente procede con LOPDP DPOaaS del plan maestro V1 sin modificación. Reserva dominio + abogado LOPDP + cuentas infra hoy.
5. **Si runway 24+ semanas (D):** cliente procede con LOPDP DPOaaS + abre pipeline enterprise + prepara pivote UAFE mes 4. Aplica Antler/Platzi en mes 3.
6. **Si decide side-project (E):** cliente busca empleo UX remoto USA/EU esta semana vía Workana/LinkedIn/Toptal + mantiene Claude Code Opus ilimitado para MVP en fines de semana primeras 2 semanas.

**Independiente del escenario:**
- Registrar .com/.ec del producto elegido (USD 15-30).
- Configurar Supabase + Vercel + Stripe + Anthropic API (< 2h).
- Agendar llamada con abogado LOPDP EC (USD 200-500) si LOPDP está en el plan.
- Avisar a los 3-5 warm leads más próximos del cliente que hay beta coming soon (genera expectativa + scheduling).

---

## 13. TL;DR por escenario

- **A (< 6 sem):** Consultoría productizada one-shot (compliance audit week USD 1.5-2.5K × 2-3/mes); construir DPOPro en paralelo como side-product.
- **B (6-12 sem):** Radar SRI con push agresivo a anual adelantado + préstamo F&F USD 5-10K para extender.
- **C (12-24 sem):** LOPDP DPOaaS del plan maestro V1 como está, con reglas 30/60/90 del maestro §9.5.
- **D (24+ sem):** LOPDP DPOaaS + pipeline enterprise 1-2 cuentas + UAFE rehabilitado con partnership buró mes 4-6 + aplicar YC/Antler mes 4-6.
- **E (side-project):** Enregla Farma (Multi-sede + ARCSA + Difare partnership) aprovechando cadencia lenta + low-touch post-implementación.

---

**Fin V2-iter-18.** Próxima acción: V2-iter-19 debe tomar la respuesta del cliente a "¿cuál escenario soy yo?" y refinar el plan específico del escenario elegido con cronograma día-por-día. V2-iter-20 cerrará síntesis final V2.

**Word count:** ~8,200 palabras.
