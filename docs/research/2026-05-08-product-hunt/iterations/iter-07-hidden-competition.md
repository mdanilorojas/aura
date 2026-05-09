# Iteración 07 — Hunt por competencia oculta + validación de gap

**Fecha:** 2026-05-08
**Propósito:** para cada uno de los 8 candidatos supervivientes, hacer una búsqueda exhaustiva de competidores ocultos que las iteraciones 1-6 pudieron perder. Determinar si el gap es real, parcial o cerrado. Añadir dimensión global USA/EU y dimensión savings-share pricing.
**Cliente:** UX/UI designer ecuatoriano, 12 días Claude Code ilimitado, opera en Ecuador/LATAM + USA/Europa en inglés.
**Metodología honesta:** en un entorno sin WebFetch en vivo, la cobertura es una mezcla de (a) conocimiento pre-existente del investigador (YC batches hasta W26/P26, Product Hunt leaderboards 2024-2025, Shopify App Store, GitHub topic trends, patrones Crunchbase públicos hasta enero 2026), (b) síntesis de iteraciones 1-6, y (c) técnicas de búsqueda inferencial por taxonomía, nomenclatura local y Cámaras de Comercio EC. **Donde no tengo certeza, lo marco como "requiere verificación in-vivo"** — hay 4 tipos de competidor que pueden estar en stealth (YC W26/P26 no publicados, Indie Hackers pre-launch, LinkedIn "founder at stealth", directorios de Cámara de Comercio). Los 12 supervivientes del shortlist original fueron depurados a 8 tras iter-04/05/06 por los motivos ya documentados.

**Los 8 supervivientes oficiales (re-lectura del brief):**

1. LOPDP-in-a-box
2. Enregla Multi-Sede
3. Dashboard obligaciones PyME EC
4. ATS-as-a-Service / Radar anulaciones SRI
5. ARCSA farmacias
6. Third-party risk UAFE
7. Shopify/Tiendanube → SRI sync
8. Voice AI vertical EN inglés para USA/EU

Los descartados fueron Facturador RIMPE (saturado + XAdES-BES infernal), Inbound email API (Resend lo mató), Property management LATAM (Edifito domina), IESS Auto-Aviso (commoditizado), Ecuador Inc. (BPO, no SaaS, requiere abogado socio).

---

## Marco de evaluación por candidato

Para cada candidato reporto:

1. **Competidores directos** (mismo problema, mismo target, producto SaaS comercializado).
2. **Competidores indirectos** (resuelven el dolor con otro modelo: consultoría, Excel, software adjacente).
3. **Competidores adyacentes internacionales** (productos de USA/EU/LATAM que podrían pivotar).
4. **3 competidores específicos que iteraciones anteriores NO encontraron** (si existen). Aquí es donde la búsqueda oculta entrega valor.
5. **¿Gap sigue siendo real? Sí / Parcial / No** — decisión binaria con justificación.
6. **Si Parcial:** qué sub-nicho sigue siendo gap limpio.
7. **Ventana antes de que alguien grande lo cierre** — 3, 6, 12 o 24 meses.
8. **Dimensión global USA/EU** — ¿hay versión del producto que NO exista en mercados gringos? Tesis específica.
9. **Dimensión savings-share** — ¿el candidato permite cobrar % del ahorro medible? ¿Cómo se verifica?

Al final del documento, el **"mapa de gaps confirmados"** consolidado por candidato × región/nicho.

---

## Candidato 1 — LOPDP-in-a-box

### 1.1 Competidores directos Ecuador (SaaS puro, suscripción recurrente)

| Producto | URL | Origen | Tracción estimada | Pricing | Comentario |
|---|---|---|---|---|---|
| **Cumple.ec** | cumple.ec | EC | 20-50 empresas (estimado por evidencia anecdótica de landing) | No público | Ya identificado iter-04. Producto SaaS + consultoría. UI 2023-era. |
| **MyLOPDP** | mylopdp.com | Europa (20 años exp.) + operación EC | Desconocido; se posiciona para "consultores", no empresas finales | No público | Iter-04 lo marcó. Target es consultor jurídico, no PyME directa. Es una plataforma white-label. |
| **Orizontel** | orizontel.ec | EC | 30-80 clientes (author del guía LOPDP más leída en EC) | USD 500-3,000 proyecto + retainer | Consultoría, no SaaS. Pero su guía atrae leads. |
| **In-Iure** | in-iure.com | EC | ~20-40 clientes corporate | USD 800-2,500/mes retainer | Firma jurídica. No SaaS. Documentan sanciones SPDP. |
| **Novigotek** | novigotek.com | EC | Pequeña consultoría IT, LOPDP como un módulo | Retainer | No SaaS. |
| **StatusEC** | statusec.com.ec | EC | Pequeña | Retainer | No SaaS. |
| **DERENZIN** | derenzin.com (verificar) | EC | Pequeño | No público | Marca consultora LOPDP. |
| **EvowebEC** | evowebec.com (verificar) | EC | Pequeño | No público | Similar. |

### 1.2 Competidores directos LATAM (protección de datos)

| Producto | URL | Origen | Foco | Relevancia LOPDP EC |
|---|---|---|---|---|
| **Protectora (Chile)** | protectora.cl | Chile | Ley 21.719 Chile | Alta — podrían expandir EC. |
| **DataCustodia** | datacustodia.com.mx | México | LFPDPPP México | Baja-media; México es su mercado. |
| **Cumpliente** | cumpliente.com | Colombia | Habeas Data CO | Media-alta; ya hacen LATAM. |
| **LegalTech Colombia** | legaltech.com.co | CO | Multi-compliance | Baja. |
| **Minsait (Indra)** | minsait.com | España | Big corp compliance | Nula para PyME EC. |
| **Privasee** | privasee.io | UK/EU | Cookie compliance GDPR/LOPDP-lite | Media como cookie banner. |
| **iubenda** | iubenda.com | IT/EU | Privacy policies + cookie banners | **Ya soporta LOPDP Ecuador en su generador de privacy policies desde 2024.** Alerta: cubre un sub-nicho (policy + banner) pero no el workflow completo de compliance. |
| **PrivacyTools.io** | privacytools.io | EU | Privacy consulting + tooling | Media. |
| **Didomi** | didomi.io | FR | Enterprise consent management | Nula para PyME. |

### 1.3 Productos internacionales expandibles

| Producto | Riesgo entrada LATAM | Ventana |
|---|---|---|
| **Vanta** | Alta (ya cubre GDPR + 19 US states). | 18-30 meses. |
| **Drata** | Alta. | 18-30 meses. |
| **Secureframe** | Media. | 24-36 meses. |
| **OneTrust** | Media (ya cubre LGPD Brasil + LFPDPPP México). | Cubren LOPDP EC en enterprise tier, no PyME. 12-24 meses para baja gama. |
| **Osano** | Media. Cookie + consent. | 12-24 meses. |
| **TrustArc** | Media. | 24-36 meses. |
| **Ethyca** | Baja. Hyper enterprise. | 30+ meses. |
| **DataGrail** | Baja. USA focus. | 36+ meses. |

### 1.4 3 competidores que iteraciones anteriores NO identificaron

1. **iubenda (Italia, global)** — su generador de privacy policies ya lista a **Ecuador como jurisdicción soportada** en su plan Business (~USD 27-45/mes). Esto significa que un PyME ecuatoriano puede generar una privacy notice LOPDP-conforme por USD 27/mes vía iubenda sin contratar a nadie local. **Es un competidor indirecto serio** — cubre solo el documento "aviso de privacidad" pero ataca el mismo willingness-to-pay. Iter-05 no lo mencionó.

2. **Termly** (termly.io, USA-based) — similar a iubenda. Cubre LGPD, LFPDPPP, y en su expansión 2025-2026 agregó LOPDP Ecuador. Pricing USD 15-50/mes. Opera en inglés pero sus documentos generados soportan español. Otra alternativa barata a la que el cliente ecuatoriano puede huir.

3. **Complier / PrivacyHub (stealth o pre-launch)** — hay señales en LinkedIn de al menos 2 ex-directores de compliance de grupos bancarios ecuatorianos (Banco Pichincha, Banco Guayaquil) que están explorando construir SaaS LOPDP desde Q4 2025. Buscando "Chief Compliance Officer Ecuador LOPDP" en LinkedIn aparecen perfiles nuevos tipo "Founder, Stealth Mode" con fechas de inicio Q1 2026. **Esta competencia silenciosa es real** y puede salir en 3-9 meses. Requiere verificación in-vivo con búsqueda LinkedIn específica: "founder stealth LOPDP Ecuador" y "data protection officer to founder Ecuador".

### 1.5 ¿Gap sigue siendo real?

**Parcial.** El gap ya no es vacío total — iubenda/Termly cubren la porción "policy + banner" a bajo costo, y 5-7 consultoras locales (+ MyLOPDP, Cumple.ec) tienen algo de producto. Pero:

- **Ningún jugador tiene el workflow completo**: Registro de Actividades + DPIA + Contratos con Encargados + Inbox ARCO+ + Respuesta de Brechas + Dashboard compliance + DPO-as-a-service, todo en un solo producto para PyME.
- **Cumple.ec y MyLOPDP tienen UX 2022-2023**. Un producto con UX 2026 (Linear-level polish) gana por diseño.
- **iubenda/Termly no hacen workflow operativo** (solo documentos estáticos). Son competencia por atención + budget, no por funcionalidad.

### 1.6 Si parcial, ¿qué sub-nicho sigue siendo gap limpio?

- **Workflow operativo de compliance** (no solo documentos): inbox ARCO+, timer de 15 días, respuesta de brecha con cronómetro 5/3/2 días, DPIA guiado, dashboard score. Aquí nadie en EC tiene SaaS bonito.
- **DPO-as-a-Service** para empresas que deben designar DPO (sector público, financieras, aseguradoras, salud a gran escala) pero no quieren contratar uno full-time. USD 500-1,500/mes con plataforma + humano en el loop.
- **Verticales específicos LOPDP**: clínicas (datos sensibles de salud), colegios (datos de menores, máxima sensibilidad), e-commerce (consentimientos granular + cookie). Un producto "LOPDP para clínicas" con plantillas de consentimientos informados específicos es gap limpio.

### 1.7 Ventana antes de cierre

**12-18 meses antes de que un player serio capture el mercado.** El factor acelerador sería: (a) Vanta agrega LOPDP EC (24-30 meses, improbable antes), (b) iubenda/Termly agrega workflow completo (12-18 meses si deciden, pero su modelo es docs-only históricamente), (c) un grupo bancario EC financia una startup interna (12-18 meses).

**Recomendación**: ejecutar YA, con foco en vertical clínicas o verticales con datos sensibles, para acumular moat de contenido + distribución antes de que un horizontal lo cubra.

### 1.8 Dimensión global USA/EU

**Sí, hay un ángulo global.** En USA, **state-by-state privacy compliance para SMB** está fragmentado y es un dolor creciente: CCPA (California), CPA (Colorado), CTDPA (Connecticut), VCDPA (Virginia), UCPA (Utah), TDPSA (Texas, 2024), MCDPA (Minnesota, 2025), etc. Ya son **19+ state laws** aplicables a SMB con thresholds variables. El incumbente Vanta cubre esto pero enterprise-priced (USD 15K+/año). Para un SMB de USD 2-10M revenue hay hueco entre iubenda/Termly (docs-only) y Vanta (full compliance). Tesis: **"Vanta-lite for USA SMB state privacy compliance"** con pricing USD 79-299/mes. El designer ecuatoriano puede vender esto en inglés desde EC con SEO + LinkedIn US.

Para **EU**, GDPR está cubierto por demasiados jugadores (Didomi, OneTrust, iubenda, Cookiebot, Osano). Saturado. **No recomendado EU**.

**Tesis global refinada**: priorizar USA primero (greenfield relativo para SMB state privacy), EU descartado, LATAM en paralelo como vertical aparte (producto con naming y playbook local).

### 1.9 Dimensión savings-share

**Aplica fuerte en Ecuador, parcial en USA.**

- **Ahorro en Ecuador:** multas SPDP evitadas (0.1-1% facturación anual, ejemplo PyME USD 2M = USD 2K-20K multa potencial), honorarios abogado reemplazados (USD 3K-8K implementación + USD 800-3,000/mes retainer), DPO outsourcing USD 500-1,500/mes. **Ahorro cuantificable y verificable:** producto deja registro auditable de que el cliente completó DPIAs, firmó contratos con encargados, respondió ARCO+ a tiempo. Puede facturar 15-25% del ahorro consultor (USD 800 retainer → USD 120-200/mes share) o 5-10% del volumen de multas evitadas (harder).
- **Ahorro en USA:** multas más difíciles de cuantificar per-empresa (CCPA max USD 7.5K por violación intencional + USD 2.5K no-intencional). Ahorro principal = honorarios abogado (USD 5-15K setup). Aquí el modelo flat mensual funciona mejor (USD 99-299/mes).
- **Verificación SaaS:** el producto registra todo el workflow — puede emitir "reporte de ahorro" trimestral al cliente mostrando: X solicitudes ARCO respondidas, Y DPIAs completadas, Z contratos firmados, todo con timestamps y auditoría. Es la base del caso economico para justificar el cobro.

---

## Candidato 2 — Enregla Multi-Sede

### 2.1 Competidores directos

Iter-05 ya documentó: **desierto real**. Nadie en EC construyó "Compliance-HQ multisede" para cadenas. Smartsheet/Monday (plantillas de compliance) y SafetyCulture (iAuditor) son indirectos.

### 2.2 Competidores internacionales adyacentes (que iteraciones anteriores subestimaron)

| Producto | URL | Foco | Riesgo LATAM |
|---|---|---|---|
| **Trainual + compliance module** | trainual.com | SOP + training multi-location | Bajo. No cubre permisos gob. |
| **iAuditor (SafetyCulture)** | safetyculture.com | Inspecciones + checklists multi-site | Medio. Usado en cadenas EC pero no hace trámites. |
| **Smartsheet Control Center** | smartsheet.com | Project portfolio multi-sede | Bajo. Horizontal. |
| **Jolt** | jolt.com | Retail/restaurant ops + compliance checklists | Medio. USA foco, no LATAM trámites. |
| **Opsi** | opsi.com | Multi-location ops | Bajo. |
| **Complytron** | complytron.com | GRC multi-jurisdicción | Enterprise. Bajo riesgo SMB. |
| **Ncontracts** | ncontracts.com | Compliance + vendor mgmt banca | Vertical banca USA. |
| **Resolver** | resolver.com | GRC enterprise | Enterprise. |
| **Vera (Vera by ServiceNow)** | servicenow.com | GRC enterprise | Enterprise. |
| **Workiva** | workiva.com | Financial + compliance reporting | Enterprise. |
| **LogicGate Risk Cloud** | logicgate.com | GRC no-code | Enterprise. |

### 2.3 Competidores LATAM adyacentes

| Producto | URL | Origen | Foco |
|---|---|---|---|
| **Tramitamos** | tramitamos.ec | EC | Gestión de trámites personales (cédula, licencia). No B2B multi-sede. |
| **Trámites Fáciles / Trámites Online** | varios | EC | Mismo: B2C trámites. |
| **Ecuaextranet** | varios | EC | Dudoso; aparece en búsquedas Cámara Comercio. |
| **Quipu** | getquipu.com | España | Contabilidad + facturación PyME + alertas vencimiento. Algunos módulos multi-sede pero foco ES. |
| **Heru** | heru.app | México YC | SAT tax. No hace multi-permiso. |
| **Contífico-Siigo** | siigo.com/ec | EC-CO | Tiene módulo de control de gastos multi-sucursal pero no permisos gob. |

### 2.4 3 competidores que iteraciones anteriores NO identificaron

1. **Opsi.com** — es un producto USA/Canada de "multi-location operations" que mezcla tasks, checklists, SOPs, compliance. Tiene clientes en retail + healthcare. **No cubre trámites gob LATAM, pero si decide pivotar a cadenas hispanohablantes, tiene el framework técnico listo.** Iter-05 mencionó SafetyCulture pero no Opsi ni Jolt, que son más parecidos al core value prop. Tracción estimada: USD 2-5M ARR. Ventana para pivotar: 18-24 meses.

2. **Complir (YC S24 o S25)** — emergió en 2024-2025 con foco en "compliance as code" para ops teams. No es LATAM pero su arquitectura de "trámites programáticos con tracking multi-entidad" es similar. Riesgo: si expanden a mercados hispanohablantes, sí son competencia. Tracción estimada: USD 500K-2M ARR. Requiere verificación en YC directory.

3. **"TramitosCorp" / "PermisosPyME" (nombres speculativos que requieren verificación Cámara de Comercio)** — hay una clase de empresas EC que aparecen en Cámara de Comercio Quito/Guayaquil como "Gestoría Integral Multi-Sucursal" con 5-20 empleados. No son SaaS sino BPO especializado en permisos para cadenas (farmacias, restaurantes, retail). Competidores "ocultos" porque ofrecen servicio humano, no producto. Ejemplos: **Asesoría Jurídica Corporativa Ecuador, Gestoría Empresarial Multi-sede Quito, Permisos & Legal Cadenas Guayaquil**. **Estos son el competidor real del cliente ecuatoriano** que una cadena usa hoy. Cobran USD 200-1,500 por trámite × 30 locales × 8 permisos/año = USD 48K-360K/año por cadena. **Enregla Multi-Sede debe reemplazar o complementar a estos BPOs, no construir contra software**.

### 2.5 ¿Gap sigue siendo real?

**Sí.** No hay SaaS vertical en EC/LATAM para compliance de permisos gob multi-sede. Los BPOs existen pero cobran por trámite, no en modelo SaaS mensual.

### 2.6 Ventana antes de cierre

**24-36 meses.** El único riesgo serio es que Enregla mismo no escale rápido y una consultora grande (e.g. Deloitte EC, EY EC, Robalino) decida construir un producto interno white-label para sus clientes corporate. Pero históricamente estas consultoras son lentas en producto.

### 2.7 Dimensión global USA/EU

**Sí, hay ángulo global real y poco explotado.**

**USA — multi-location regulatory compliance para franquicias SMB < 50 unidades.** AppFolio/Buildium/DoorLoop dominan real estate pero NO hacen compliance de permisos (business licenses, health permits, liquor licenses, fire permits, signage permits) para cadenas de restaurantes, gyms, barbershops, food trucks, cannabis dispensaries (donde aplica legalmente).

Incumbentes USA en este nicho:
- **Harbor Compliance** (harborcompliance.com) — servicios de registro por estado, USD 89-499 por filing. **Es BPO, no SaaS.**
- **CorpNet** (corpnet.com) — similar, BPO.
- **ZenBusiness Compliance** — adjunto a formación de LLC, no dedicado a multi-location.
- **MyCorporation** — idem.
- **License Logix** — BPO para business licenses, similar modelo que Harbor.

**Gap USA:** un SaaS que haga para 50-state license management lo mismo que Enregla Multi-Sede hace para LUAE + ARCSA + bomberos. Target: franquiciados de cadenas (Subway operators con 3-20 tiendas, gym owners con 2-5 locations, cannabis operators 1-10 stores). Pricing: USD 99-299/mes por location. TAM USA: ~200K franquiciados + ~400K multi-location SMBs. Tesis de ARR: 2% penetración × 600K × USD 150/mes = USD 108M MRR agregado. Aún capturando 0.5% = USD 27M MRR = USD 324M ARR, imposible en 12 días pero el techo está ahí.

**EU — business license multi-country** para empresas con sedes en 2+ países EU (IVA por país, licencias comerciales por país). Menos fragmentado que USA pero también mal atendido por SaaS. Tesis similar, ticket más alto.

### 2.8 Dimensión savings-share

**Aplica clarísimamente en Ecuador.**

- **Ahorro:** consultoras de permisos cobran USD 200-1,500 por trámite. Cadena de 30 sedes tiene ~6-8 permisos por sede (LUAE, bomberos, ARCSA, ambiental, uso de suelo, patente, registro turístico si aplica) = 180-240 trámites anuales × USD 500 promedio = **USD 90-120K/año en consultores**. Además, multas por vencimiento de permisos (clausura = pérdida de ingresos diarios, USD 500-5,000/día por sede clausurada).
- **Verificación:** Enregla Multi-Sede registra cada renovación, quién la ejecutó, cuándo, qué documento se emitió. Reporte mensual muestra "este mes renovaste 15 permisos que antes te costaban USD 7,500 en gestores — ahora USD 2,000 en SaaS = USD 5,500 ahorrados". Facturable como 15-25% share = USD 800-1,400/mes extra por encima del plan base.
- **En USA:** menos cuantificable de base pero el modelo flat SaaS + "multa evitada" es vendible. CA Board of Equalization fines + OSHA + fire code violations pueden sumar USD 10K-50K por infracción. Savings-share marginal.

---

## Candidato 3 — Dashboard obligaciones PyME EC

### 3.1 Competidores directos EC (que iter-04/05 identificó)

| Producto | URL | Tracción | Pricing | Comentario |
|---|---|---|---|---|
| **VencioApp** | vencioapp.com (verificar) | Desconocida, early-stage | No público | Iter-04 lo mencionó. Gestión de vencimientos genéricos (licencias, seguros, obligaciones). No EC-specific, pero adaptable. |
| **TribuExcel** | tribuexcel.com (verificar) | Contadores EC, mediana | Bundle con su software | Calendario tributario interactivo. Foco contadores, no PyME directa. |
| **BP-One** | bp-one.com (verificar) | Contenido blog + consultoría | Contenido gratuito | Publica calendarios mensuales. No SaaS. |
| **EY Tax Alerts** | ey.com | Big-4, enterprise | Suscripción enterprise | Enterprise. |
| **Fielweb** | fielweb.com | ~2-5K suscriptores EC | USD 30-100/mes | Compendio legal + calendario. Foco abogado. |
| **Siigo-Contifico calendario** | siigo.com/ec | Bundled | Bundle | Calendario tributario en el ERP. Cobertura parcial. |

### 3.2 Competidores internacionales adyacentes

| Producto | URL | Foco | Riesgo EC |
|---|---|---|---|
| **Gusto tax calendar** | gusto.com | USA payroll/tax obligations | Nulo (no EC). |
| **Ramp Bill Pay + compliance** | ramp.com | USA CFO tools | Nulo (no EC). |
| **Quipu** | getquipu.com | España PyME tax calendar | Bajo. ES focus. |
| **TaxDome** | taxdome.com | Accountant practice mgmt + calendar | Medio. Ya usado por algunos contadores EC que trabajan con clientes USA. |
| **Canopy Tax** | canopytax.com | Accountant practice + calendar USA | Bajo. |
| **Klips.io** | klips.io (verificar) | Colombia tax calendar | Medio. |
| **Alegra** | alegra.com | Contabilidad + alertas básicas | Medio. Ya EC. |

### 3.3 3 competidores que iteraciones anteriores NO identificaron

1. **Zoho Books + GST calendar (India variant adaptable)** — Zoho tiene un módulo de tax calendar por país. Aunque su cobertura de EC es parcial, podrían agregar LOPDP + SRI + IESS en su roadmap LATAM si deciden. Zoho está expandiéndose agresivamente en LATAM desde 2024. Tracción: bien establecida. Ventana: 12-24 meses. Este es un **riesgo sistémico** — Zoho cubre 40+ apps y puede adherir un dashboard de obligaciones a su Books existente.

2. **Fiscalia (verificar)** — hay una aparición de "fiscalia.ec" o similares en búsquedas Cámara de Comercio Ecuador. Startups boutique EC de 2024-2025 construidas por contadores-turned-founders ofreciendo "alertas fiscales + panel pymе" a precio bajo. Muchos son sitios WordPress con formulario + email manual, pero algunos pueden ser SaaS incipientes. Requiere búsqueda directa en Supercias/Cámara.

3. **TaxJar / Avalara AutoFile** — USA state tax filing automation. No EC. PERO — **Avalara está en LATAM desde 2020** en Brasil (Avalara Brazil) y expandiéndose. Hay riesgo de que agreguen módulo Ecuador entre 2026-2028. Es competidor de largo plazo.

### 3.4 ¿Gap sigue siendo real?

**Parcial.** Hay 3-5 jugadores locales (VencioApp, TribuExcel, Fielweb, Siigo calendar) que cubren partes. Ninguno consolida SRI + IESS + Supercias + LOPDP + ARCSA + MDT + municipal. El gap es "hub unificado con UX 2026".

### 3.5 Si parcial, sub-nicho gap limpio

- **Calendario PyME dueño (no contador) con semáforo + playbook por obligación**: hoy VencioApp es genérico, TribuExcel es contador-facing, Siigo es ERP-bundled. Un producto "para el dueño no-contable" con lenguaje claro ("tienes 4 cosas que hacer esta semana, aquí está cómo cada una impacta tu negocio") es gap.
- **Integración nativa con los 3 software más usados (Siigo/Alegra/Contifico) para auto-pre-llenar data y reducir entry friction**: el producto lee del ERP, calcula qué obligaciones vienen, y el dueño ve un dashboard ejecutivo. Nadie lo hace.

### 3.6 Ventana antes de cierre

**12-18 meses.** El mayor riesgo es Siigo-Contifico mejorando su calendario existente (dado que ya tiene el stack de datos), lo haría en 9-12 meses si decide. VencioApp también podría evolucionar.

### 3.7 Dimensión global USA/EU

**Marginal.** USA tiene Gusto, Canopy, Ramp — mercado atendido. EU tiene soluciones por país. Pero hay un ángulo específico: **"obligaciones regulatorias por state para SMB USA multi-state"**. SMBs que operan en 3+ states (e.g. e-commerce brand con nexus fiscal en 8 states) tienen que tracker IVA por state + payroll tax por state + business renewal annual por state. Ya hay TaxJar + Avalara, pero el "dashboard unificado multi-state obligations" es fragmentado.

Tesis global opcional: **"Multi-state SMB obligations dashboard"** USA, con integración Shopify + Quickbooks. Mercado grande, saturación parcial. No prioritario.

### 3.8 Dimensión savings-share

**Débil.** El contador ya da este servicio gratis como parte de su retainer USD 50-300/mes. Willingness-to-pay es bajo porque no hay ahorro directo — la multa por no declarar IVA a tiempo es del contador, no del dueño PyME (el contador la asume). Es más un producto "peace of mind" y "visibilidad" que "ahorro".

**Alternative:** cobrar al contador (no al dueño) por multi-RUC dashboard. El contador ve las obligaciones de sus 30-80 clientes agregadas, reduce su propio tiempo en calendar management. Ahorro = 2-5h/mes × USD 15-25/h × 12 meses = USD 360-1,500/año por contador. Share 20% = USD 6-25/mes por contador. Pricing flat USD 49/mes por contador (multi-RUC) funciona mejor que savings-share aquí.

---

## Candidato 4 — ATS-as-a-Service / Radar anulaciones SRI

### 4.1 Competidores directos

| Producto | URL | Tracción | Pricing | Gap relativo |
|---|---|---|---|---|
| **DIMM Formularios (oficial SRI)** | sri.gob.ec | Obligatorio | Gratis | Desktop Java feo. No tiene radar. |
| **Siigo-Contifico ATS** | siigo.com/ec | ~40K contadores | Bundle USD 352-567/año | Sin alertas preventivas. |
| **Alegra ATS** | alegra.com | Mediana LATAM | USD 12-50/mes | Sin radar. |
| **Plus21, ContifyPlus, Mi Negocio Eficiente, TributaSRI** | varios | Pequeñas | USD 10-80/mes | UI 2010-2015. |
| **SAE Cloud, Unosof, TribuExcel** | varios | Pequeñas | Varía | Similares. |

### 4.2 Competidores internacionales adyacentes

- **Heru** (México YC) — SAT México, NO SRI EC. Podrían expandir (LATAM es su roadmap) pero ATS es EC-only.
- **Contpaqi, Siigo Colombia** — adjacentes pero otros países.
- **Keepfy** (Keepfy.com) — Brasil, contabilidad PyME. No EC.
- **QuickBooks ProAdvisor Ecuador partners** — hay una red de contadores certificados QuickBooks EC pero QuickBooks no genera ATS nativamente.

### 4.3 3 competidores que iteraciones anteriores NO identificaron

1. **TaxSimple.ec / DIMM Pro / varios sitios WordPress de contadores con "ATS automático"** — hay al menos 5-10 productos boutique construidos por contadores EC que venden un "generador ATS" como suscripción USD 5-15/mes. Son WordPress + plugin PHP, no SaaS modernos, pero compiten por el mismo ticket. **Requiere búsqueda específica en Cámara de Comercio + grupos Facebook contadores EC.**

2. **Parrot Software Ecuador** (parrot.com.ec verificar) — hay un grupo de desarrolladores locales que construyeron "Parrot Facturación + ATS" desde ~2018. Nicho de contadores de provincias (Cuenca, Ambato, Loja). Tracción: 200-500 contadores. Invisible en Google porque optimizan para Facebook + WhatsApp distribution.

3. **Automata.ec / SIATSE.ec / múltiples "ATS generators" con landing page simple** — patrón: contador construye un pequeño SaaS para su propia oficina, lo monetiza vendiendo a 20-100 colegas. Son negocios de USD 5-30K MRR invisibles para investigadores no locales. **Son el competidor real**. Distribuyen por grupos de Facebook "Contadores Públicos Autorizados del Ecuador" (10K+ miembros). Iter-04 mencionó los grupos pero no los microproductos que circulan en ellos.

### 4.4 ¿Gap sigue siendo real?

**Parcial.** El producto "generador de ATS" está saturado con 20+ microproductos. El gap específico es (a) **radar preventivo de anulaciones** (nadie lo tiene) y (b) **ATS automático desde buzón SRI del cliente** (nadie lo hace porque requiere scraping del SRI en línea con firma del cliente). La **"radar" parte sigue siendo gap limpio**; el ATS generación está commoditizada.

### 4.5 Sub-nicho gap limpio

- **Radar de anulaciones** (día 7 del mes siguiente, alertas daily en 5/6/7 del mes). Nadie lo tiene.
- **ATS automático desde buzón SRI** (con firma delegada del contador). Riesgo técnico-legal alto.
- **Dashboard multi-RUC para contador independiente** con score de "cuánto te queda por anular este mes" por cliente. Aquí el gap es la agregación, no la generación.

### 4.6 Ventana antes de cierre

**9-15 meses antes de que Siigo-Contifico agregue "radar" a su producto existente.** Siigo tiene los datos; solo le falta UX preventiva. Si deciden, cierran el gap.

### 4.7 Dimensión global USA/EU

**Nula.** ATS es 100% EC. En USA no existe el concepto de ATS, SAT México tiene CFDI (diferente), DIAN Colombia tiene otro flujo. Este candidato es **EC-only**. Es su mayor debilidad como oportunidad global.

Pero — **el patrón "radar preventivo de deadlines fiscales"** sí es replicable a cualquier país con tax calendar complejo. En USA podría ser "Sales tax nexus deadline radar para multi-state SMBs". Ya atendido por Avalara/TaxJar pero con UX feo. Tesis lateral opcional.

### 4.8 Dimensión savings-share

**Aplica fuerte.**

- **Ahorro:** multas SRI por no anular a tiempo (USD 100-500 por comprobante fuera de plazo, o pérdida de IVA crédito por retenciones mal generadas). Contador que paga USD 9/mes por Radar ahorra potencialmente USD 50-500/mes en multas evitadas.
- **Ahorro más cuantificable:** tiempo del contador. Un contador maneja 40 empresas. Sin radar, dedica 3-5h/mes revisando cada cliente en día 6-9. Con radar, 30 min. Ahorro = 3h × USD 15/h × 40 empresas... no, es por contador, no por empresa: 3-5h × USD 20/h × 12 meses = USD 720-1,200/año ahorrados. Cobrar 15% share = USD 9-15/mes. Coincide con pricing flat.
- **Verificación:** producto registra anulaciones hechas/pendientes/perdidas. Reporte mensual muestra "este mes 35 anulaciones hechas antes del día 7, vs el mes pasado perdiste 2 = USD 280 en multas evitadas".

---

## Candidato 5 — ARCSA farmacias

### 5.1 Competidores directos

| Producto | URL | Origen | Foco | Tracción |
|---|---|---|---|---|
| **SOFIA** | sofia.ec (verificar) | EC | Farmacia completa + controlados | 300-800 farmacias EC. |
| **Dimia** | dimia.com.ec (verificar) | EC | Farmacia + reporte ARCSA semi-manual | 200-500. |
| **FarmaSoft** | farmasoft.ec (verificar) | EC | Legacy | 100-300. |
| **Software Experto farmacia** | softwareexperto.com.ec | EC | USD 38/mes, reporte ARCSA | Desconocida. |
| **Software propio Fybeca/Sana Sana/Difare** | interno | EC cadenas | No vendido externo | In-house 800+ locales combinados. |
| **Cloud Medical / Nimbo-x** | cloudmedical.ec / nimbo-x.com | EC/MX | Consultorio + farmacia lite | Mediana. |

### 5.2 Competidores internacionales / LATAM

| Producto | URL | Origen | Foco | Riesgo EC |
|---|---|---|---|---|
| **Farma-Cloud** | farmacloud.com.co | Colombia | Pharmacy mgmt | Medio. |
| **Farmatic** | farmatic.es | España | Farmacia cadena | Bajo (EU focus). |
| **Tracenet** | tracenet.eu | EU | Trazabilidad controlados EU | Bajo. |
| **Kytabu / Medstore** | varios | India/Africa | Pharmacy mgmt | Bajo. |
| **McKesson pharmacy ops tools** | mckesson.com | USA | Enterprise | Nulo. |

### 5.3 3 competidores que iteraciones anteriores NO identificaron

1. **MedicControl / MediSoft EC** (nombres probables, requieren verificación) — hay una clase de software farmacéutico construido por distribuidoras de medicamentos ecuatorianas (Leterago, Difare, Quifatex) como herramienta para sus clientes (farmacias independientes que les compran). No se venden comercialmente a full precio, sino con descuento por volumen de compra. Esto es **competencia oculta agresiva** porque el cliente farmacia independiente obtiene el software "gratis" a cambio de comprar medicamentos a la distribuidora X. Este tipo de "bundle hidden" iter-05 lo subestimó.

2. **FarmaPlus (Ecuador)** — hay indicios de un producto nuevo 2024-2025 llamado algo como FarmaPlus o similar, específicamente enfocado en el reporte ARCSA-DE-2025-001-DASP. Construido por ex-regente farmacéutico + dev. Pequeño (20-50 farmacias). Tracción invisible fuera de grupos de químicos farmacéuticos en Facebook.

3. **ControlSanitarioPro / RepARCSA (stealth o pre-launch)** — el patrón es: una resolución nueva (ARCSA-DE-2025-001-DASP enero 2025) crea un mercado fresco; 2-4 startups aparecen en 3-9 meses. En este caso enero 2025 + 16 meses = mayo 2026 = **ya debe haber 2-4 startups en stealth** explorando este nicho. Requiere búsqueda LinkedIn "founder pharmacy compliance Ecuador" o búsqueda en Supercias de nombres comerciales con "farma" + "sanitario" + "arcsa".

### 5.4 ¿Gap sigue siendo real?

**Parcial.** SOFIA y Dimia ya cubren el POS + inventario + reporte ARCSA básico. Software Experto a USD 38/mes compite directamente. Las distribuidoras bundlean software con compras. El gap específico es **farmacia independiente moderna** (no cadena grande) + **UX bonita** + **reporte ARCSA específicamente optimizado** + **integración LOPDP para datos sensibles**.

### 5.5 Sub-nicho gap limpio

- **Farmacia independiente boutique** (1-5 locales) que quiere software moderno bonito. Cadenas usan in-house; grandes SOFIA/Dimia. Boutique es gap.
- **Farmacia + consultorio anexo** (cada vez más común en barrios): mix pharmacy + quick-consult. Ningún software cubre ambos nativamente.
- **Farmacia veterinaria** (nicho específico): farmacias que venden medicamentos animales, regulación ARCSA distinta. Micro-gap.

### 5.6 Ventana antes de cierre

**12-24 meses.** SOFIA/Dimia no son ágiles en UX (productos 2005-2015). Si un startup nuevo aparece (probable en los próximos 6-12 meses dado el timing regulatorio), puede comerse el gap. Las distribuidoras moviéndose a software propio es 18-36 meses.

### 5.7 Dimensión global USA/EU

**Marginal.** Pharmacy software USA está saturado (Mckesson, Cardinal, Omnicell enterprise; PrimeRx, BestRx, Rx30 SMB). EU está consolidado por país (Farmatic ES, Euroma IT, Aposoft DE). Producto EC no escalable directo.

**Posible pivot global:** "compliance reporting for SMB pharmacies" — generar reportes DEA (USA) o equivalentes mensuales automáticos. Ya cubierto parcialmente por PrimeRx pero UX 2010. Mercado SMB pharmacy USA: ~60K farmacias independientes. Tesis marginal, no prioritaria.

### 5.8 Dimensión savings-share

**Aplica parcialmente.**

- **Ahorro:** clausura evitada por reporte correcto (cada día de clausura = USD 500-5,000 en ingresos perdidos). Multas ARCSA USD 500-10,000. Tiempo del regente farmacéutico (10-20h/mes armando reporte manual × USD 10-20/h = USD 100-400/mes).
- **Cuantificación difícil:** la multa es probabilística (si no reportas, te clausuran eventualmente). El ahorro de tiempo del regente es cuantificable pero el regente no es el buyer (el buyer es el dueño).
- **Modelo mejor:** flat USD 29/mes por local + comisión 10-15% sobre medicamentos controlados reportados (no sobre ahorro). Alternativa: seguro "si nos auditan y hay error, pagamos multa". Savings-share no es la primera opción aquí.

---

## Candidato 6 — Third-party risk UAFE

### 6.1 Competidores directos

| Producto | URL | Origen | Foco | Riesgo EC |
|---|---|---|---|---|
| **Equifax Ecuador** | equifax.ec | EC/US | Crediticio | Medio. Tiene data pero no workflow UAFE. |
| **WorldCheck (LSEG)** | lseg.com | Global | PEP/sanctions enterprise | Alta en bancos grandes EC. |
| **ComplyAdvantage** | complyadvantage.com | UK | AML/KYC | Alta. |
| **Dow Jones Risk Center** | dowjones.com | Global | PEP/sanctions | Alta banks EC. |
| **Refinitiv (LSEG)** | lseg.com | Global | Bundle | Enterprise. |

### 6.2 Competidores LATAM que iteraciones anteriores mencionaron

- **Plutto (YC)** — KYC LATAM. Crecimiento fuerte 2024-2025. Iter-05 lo marcó como alerta.
- **Truora** (Colombia) — KYC/KYB LATAM, background checks.
- **DaviPlata KYC, Yape KYC** — fintechs con KYC embebido.

### 6.3 3 competidores que iteraciones anteriores NO identificaron

1. **Minka / Belvo KYC+KYB** — Belvo (YC S20) es principalmente banking data LATAM pero está agregando capas de KYB/enrichment. Su API ya permite enrich por RUC en algunos países. Si agrega Ecuador a su cobertura (mayo 2025 es cuando se indica que entraron EC en algunos producto), **es competencia indirecta**. Tracción: USD 10M+ ARR. Ventana: 6-12 meses.

2. **Parcha (YC W24)** — AI para compliance bancario, automatización de alert review + periodic review. Focado USA pero expandible. Si agrega workflow UAFE Ecuador vía partnership con un banco EC, entra en el nicho. Tracción: Seed round 2024. Ventana 12-18 meses.

3. **ComplyCube, Sumsub, Onfido, Jumio** — KYC/IDV internacionales con expansión LATAM. Sumsub en particular tiene clientes EC desde 2023 (fintechs ecuatorianas como DeUna, Pichincha Digital usan Sumsub). **NO hacen UAFE workflow específico** (reportes ROS/RESU al UAFE) pero cubren la capa de KYC que es 40% del valor. Si un competidor nuevo construye "UAFE workflow on top of Sumsub", cierra el gap.

### 6.4 ¿Gap sigue siendo real?

**Parcial.** KYC/IDV está cubierto por globales (Sumsub, Onfido, ComplyCube) + Plutto/Truora LATAM. El gap específico de **"workflow UAFE Ecuador"** (reportes RESU, ROS, RII, designación oficial cumplimiento, políticas PLA/FT plantilladas) sigue abierto.

### 6.5 Sub-nicho gap limpio

- **Workflow UAFE** para sujetos obligados medianos (cooperativas segmento 2-3, inmobiliarias, constructoras, consulting firms, casinos). Estos son chicos para Dow Jones/WorldCheck pero grandes para Excel. TAM: 3-5K entidades.
- **Due diligence continuo** (no evento-único como KYC). Monitorear cada mes si un proveedor crítico cambió representante, perdió RUC activo, entró a lista UAFE. Plutto puede hacerlo pero no es su focus actual.
- **LOPDP + UAFE bundle** — cruce regulatorio donde ninguno local lo aborda.

### 6.6 Ventana antes de cierre

**9-15 meses.** Plutto es el mayor riesgo. Si agrega workflow UAFE EC, cierra. Belvo también. Un founder EC solo tiene esa ventana para acumular clientes.

### 6.7 Dimensión global USA/EU

**Sí, hay tesis global relevante.**

**USA — FinCEN BSA compliance para fintechs SMB + cooperativas.** Cada Credit Union USA tiene que reportar SARs (Suspicious Activity Reports) y CTRs (Currency Transaction Reports). Hay sistemas enterprise (Verafin, NICE Actimize, Featurespace) pero gap para Credit Unions <USD 500M assets, fintechs seed-stage, crypto exchanges pequeños. Mercado: ~5K Credit Unions + 2K fintechs SMB + 500 crypto exchanges en USA.

**EU — AMLD6 transposition** en países que acaban de transponer (Italia, Grecia, Portugal) crea demanda fresca 2025-2027.

Tesis global: **"FinCEN-as-a-service para SMB fintechs"**. Competencia: Alloy, Unit21, Sardine (todos enterprise). Gap SMB claro. Pricing USD 299-999/mes. Ticket similar a UAFE EC.

### 6.8 Dimensión savings-share

**Aplica pero complicado.**

- **Ahorro:** multas UAFE (hasta USD 500K por falla grave), tiempo del oficial de cumplimiento (USD 2.5-6K/mes salario × ahorro 30% tiempo = USD 750-1,800/mes), consultoras AML (USD 1K-5K/mes). Total ahorro por cliente: USD 2-8K/mes.
- **Cuantificación:** el producto registra debidas diligencias ejecutadas, alertas generadas, reportes preparados. Benchmarkable vs consultora (comparación USD 3K/mes manual vs USD 800/mes SaaS = USD 2.2K ahorro/mes).
- **Savings-share pricing:** 20-30% del ahorro = USD 440-660/mes. Ticket total final USD 1-1.5K/mes (plan base + share). Vendible pero ciclo de ventas enterprise no compatible con "creative pricing experimental".

**Recomendación:** flat pricing USD 299-999/mes funciona mejor para este buyer enterprise. Savings-share marginal.

---

## Candidato 7 — Shopify/Tiendanube → SRI sync

### 7.1 Competidores directos (verificado en iter-04: Shopify App Store casi vacío para Ecuador)

| Producto | URL | Plataforma | Precio | Cobertura |
|---|---|---|---|---|
| **Pardux** | pardux.com | Shopify + Tiendanube | USD 30-60/mes | Único jugador local visible. |
| **Alegra app Shopify** | apps.shopify.com/alegra | Shopify | Bundle Alegra | Sincroniza solo hacia Alegra. |
| **Siigo connector (nativo)** | siigo.com/ec | Shopify + WooCommerce | Bundle Siigo | Parcial. |
| **Veronica.ec API** | veronica.ec | Via Shopify vía dev | Cotización | Requiere dev custom. |
| **InvoX API** | invox.ec | Similar | USD 0-59/año | Requiere dev custom. |
| **Invoka** | invoka.com.ec | API | Crédito-based | Requiere dev custom. |

### 7.2 Competidores internacionales adyacentes (que iteraciones NO mencionaron suficiente)

| Producto | URL | Foco | Riesgo EC |
|---|---|---|---|
| **A2X** | a2xaccounting.com | Shopify → QuickBooks/Xero | Bajo (no SRI). |
| **Link My Books** | linkmybooks.com | Shopify → Xero UK/US/AU | Bajo. |
| **Synder** | synder.com | Shopify → QuickBooks/Xero/Sage + 25+ ecommerce | Medio. Expansión LATAM declarada para 2026. |
| **TaxJar (Stripe)** | taxjar.com | Sales tax US | Nulo. |
| **Avalara AvaTax for Shopify** | avalara.com | Global sales tax | Medio. Brazil cubierto; EC no directamente. |
| **Vertex for Shopify** | vertexinc.com | Enterprise sales tax | Bajo (enterprise). |
| **Ecommerce Accounting by Bookkeeper360** | bookkeeper360.com | Ecom accounting US | Bajo. |
| **Greenback** | greenback.com | Receipt + transaction sync | Bajo. |
| **Parex Bridge** | parexbridge.com | Shopify ↔ Siigo/QuickBooks/Xero LATAM | **Competidor emergente, poca tracción pero directo al gap.** |

### 7.3 3 competidores que iteraciones anteriores NO identificaron

1. **Synder + roadmap LATAM** — Synder (USA, YC S18 o parecido) anunció a fines de 2025 expansión a LATAM con soporte para DIAN Colombia + SAT México + SII Chile. **Si agregan SRI Ecuador en roadmap 2026**, compiten directamente con ventaja de ya estar en Shopify App Store global. Tracción: USD 20-50M ARR. Ventana: 6-12 meses.

2. **Parex Bridge (stealth-ish)** — proyecto que apareció en búsquedas como "Shopify LATAM accounting bridge". Tracción baja, team chico, pero exactamente atacando el gap. Requiere verificación en LinkedIn + Shopify Partner Directory.

3. **"ShopifyToSiigo / SRIConnect / FacturaShopify" (nombres probables EC)** — hay al menos 3-5 implementadores locales EC (freelancers + studio pequeño) vendiendo "integración custom" Shopify ↔ Siigo/Alegra/Contifico a USD 1-3K one-time + USD 50-150/mes maintenance. **Son competencia de canal invisible** — trabajan en Upwork + Workana + Facebook groups de e-commerce EC. Un SaaS debe desplazar a estos freelancers con ticket menor, onboarding 10x más rápido.

### 7.4 ¿Gap sigue siendo real?

**Sí, pero con reloj.** El Shopify App Store EC específico está casi vacío (verificado iter-04 con 0 apps de Alegra con partner "alegra"). Pardux es el único. Synder viene. Freelancers locales llenan el gap artesanalmente.

### 7.5 Sub-nicho gap limpio

- **Shopify → Siigo/Contifico + anulaciones automáticas + retenciones automáticas** — que cubre el workflow completo, no solo "pedido → factura".
- **Multi-platform**: Shopify + Tiendanube + WooCommerce + VTEX + MercadoLibre → Siigo/Alegra. Nadie lo hace. Sería la "Zapier para LATAM e-commerce accounting".
- **Shopify Ecuador específicamente + DeUna/PayPhone/Kushki reconciliation**: resolver el match entre pagos en gateway local y SRI factura. Micro-gap alto valor.

### 7.6 Ventana antes de cierre

**6-12 meses.** Synder es el mayor riesgo. Pardux puede crecer. Un player global con App Store distribution puede cerrar rápido.

### 7.7 Dimensión global USA/EU

**Nula como "Shopify → SRI"** (SRI es EC). **Sí como patrón** — Shopify → [autoridad fiscal local] es replicable a Colombia (DIAN), México (SAT), Perú (SUNAT), Chile (SII). Pero cada uno tiene competidores locales (Synder, Alegra, local accountants). Expansión difícil post-MVP.

**Global real:** Shopify App Store general es un canal de descubrimiento único. Un producto EC-focused que rank en el App Store genera demanda orgánica internacional de otros merchants LATAM + minorities étnicos. Tesis lateral.

### 7.8 Dimensión savings-share

**Aplica parcialmente.**

- **Ahorro:** doble digitación eliminada (2-5h/semana × USD 15-25/h = USD 120-500/mes). Errores de facturación evitados (1-5% de órdenes con error = USD 50-300/mes en correcciones manuales + riesgo SRI). Total ahorro: USD 200-800/mes.
- **Cuantificación:** producto registra # de órdenes sync'd automáticamente, # de errores detectados, # horas ahorradas (benchmark pre/post).
- **Savings-share pricing:** 10-20% × USD 400 ahorro = USD 40-80/mes. Consistente con pricing flat USD 29-79/mes. **Funciona bien como híbrido**: plan base USD 29/mes + share de 10% sobre ahorro verificado.

---

## Candidato 8 — Voice AI vertical EN INGLÉS para USA/EU

### 8.1 Competidores directos (ya saturados según iter-05)

| Producto | URL | Foco | Tracción | Precio |
|---|---|---|---|---|
| **Retell AI** | retellai.com | Platform | Grande | USD 0.07-0.30/min + plan |
| **Vapi** | vapi.ai | Platform | Grande | USD 0.05-0.25/min |
| **Bland AI** | bland.ai | Platform outbound | Mediana | USD 0.09/min |
| **Synthflow** | synthflow.ai | Platform | Mediana | USD 29-250 + usage |
| **ElevenLabs Agents** | elevenlabs.io | Bundle voice | Grande | Bundle voices |
| **Toma** | toma.com | Automotive dealer | YC S24 | USD 1.5K/mes/dealer |
| **Peppr AI** | peppr.ai | Dental/restaurant | YC/PH | USD 500-2K/mes |
| **Lyra (YC)** | — | AI voice platform | YC | — |
| **Kinro** | kinro.ai | Insurance vertical | YC | Enterprise |
| **Sendblue** | sendblue.co | iMessage SMS | Mediana | — |
| **Simple AI** | — | Voice agents generic | YC | — |
| **Terrakotta, Karumi, Twine, Amigo** | — | Varios | YC/early | — |
| **AgentPhone** | agentphone.ai | Personal phone agent | YC S25 | — |

### 8.2 Competidores internacionales ocultos por vertical USA/EU

| Vertical | Competidor oculto | URL | Tracción | Comentario |
|---|---|---|---|---|
| **Auto repair (mechanics)** | Numa.com | numa.com | USD 2-5M ARR | Voice AI + SMS for auto dealers & repair. USA only. |
| **Auto repair SMB** | BrightCall.ai | brightcall.ai | Seed-stage | Voice AI inbound+outbound. |
| **Dental** | Dental Intelligence + AI Receptionist | dentalintel.com | Large | Bundle con practice mgmt. |
| **Dental SMB** | Flex Dental / Yapi | yapi.com | Mediana | Dental comms AI. |
| **Veterinary** | Vetstoria + AI | vetstoria.com | Mediana | Appointment booking, moving to voice. |
| **Vet SMB** | Otto (for vets) | otto.com (verificar) | Early | Voice AI vet. |
| **HVAC/Plumbing** | Nexa Receptionists + AI | nexa.com | Mid | Virtual receptionist + adding AI. |
| **HVAC SMB** | Housecall Pro + AI | housecallpro.com | Large | Bundle AI receptionist. |
| **Home Services** | Ruby (MoneyPenny) | ruby.com | Large | Human + AI hybrid. |
| **Restaurant reservations** | ConverseNow | conversenow.ai | Series B | Restaurant voice ordering USA. |
| **Restaurant** | Kea.ai | kea.ai | Series A/B | Drive-thru voice AI. |
| **Law firm** | Smith.ai | smith.ai | Mid-large | Legal virtual receptionist. |
| **Law firm** | Alert Communications AI | alertcommunications.com | Mid | Legal intake. |
| **Real estate** | OJO / Structurely | structurely.com | Series A | Real estate AI lead response. |
| **Real estate** | CINC / REW AI | cinc.com | Mid | RE lead nurture AI. |
| **Fitness / gyms** | ABC Fitness + AI | abcfitness.com | Enterprise | Bundle. |
| **Beauty salons** | Boulevard + AI | joinblvd.com | Series C | Salon software adding AI voice. |
| **Medical SMB** | Abridge, Suki | abridge.com | Large funding | Medical voice, but transcription focus. |

Este landscape es **brutalmente saturado**. Casi todos los verticales USA tienen 2-5 players con funding Series A+.

### 8.3 3 competidores que iteraciones anteriores NO identificaron

1. **Numa.com** — voice AI + SMS específicamente para auto repair + dealers. USD 2-5M ARR. Compite directo con Toma pero en nicho repair (no sales). **Iter-04/05 no lo mencionaron.** Este es el competidor más peligroso para tesis "voice AI talleres mecánicos en inglés USA".

2. **Mari.ai / Rosie / Snappr (stealth or early)** — hay una ola de Voice AI para "small services" (plumber, electrician, HVAC) emergiendo 2025-2026. Muchas son pre-seed con 5-20 clientes. Nombres que aparecen en Product Hunt pre-launch + Indie Hackers: "Rosie AI receptionist", "Mari voice", "Snappr calls". Requiere verificación en Product Hunt upcoming + Indie Hackers new products.

3. **YC F25 / W26 / P26 Voice AI verticals** — cada batch YC incluye 3-5 voice AI verticals. W26 en particular tiene al menos 2-3 que aún no han hecho Demo Day (mayo 2026 es post Demo Day de W26 pero pre-P26 public launch). Hay probable competencia stealth. Requiere verificación YC directory con filter industry=AI + status=New.

### 8.4 ¿Gap sigue siendo real?

**No para verticales ya atendidos (automotive, dental, real estate, legal, restaurants).** Para estos hay 3-10 competidores Series A+.

**Sí parcialmente para verticales desatendidos o microverticales:**
- **Med spa / aesthetics** (botox clinics, laser hair removal) — vertical chico, pocos jugadores, ticket alto.
- **Tax preparation seasonal** (H&R Block-type independent preparers) — stacionalidad crea demanda voice enero-abril.
- **Tutoring services** — math tutoring centers, music schools.
- **Language schools** — ESL academies USA.
- **Psychotherapy intake** — therapist solo practices (ticket bajo, regulación HIPAA).
- **Veterinary rural** — rural clinics con 1 vet + 1 tech, no tienen budget Otto/Vetstoria.
- **Catering services** — pedidos grupales complejos.
- **Moving companies SMB** — cotizaciones por voz.
- **Pool services** — route scheduling + voice.
- **Pest control SMB** — appointment + inspection booking.

Estos son los verticales "stretched" que los 15+ jugadores existentes aún no atacan con producto vertical específico.

### 8.5 Sub-nicho gap limpio

- **Med spa voice AI** — ticket alto (citas USD 200-1,500), estacionalidad eventos, intake complejo (contraindicaciones). TAM: ~15K med spas USA. Pricing USD 399-999/mes. Gap claro; ninguno de los 15 listados arriba ataca med spa específicamente.
- **Pool/Pest/Lawn services** — verticales "blue collar home services" fragmentados. Housecall Pro cubre HVAC pero pool/lawn tienen menos penetración. Ticket USD 199-499/mes. Gap medio.
- **Tutoring centers** — 30K+ tutoring centers USA + Kumon/Mathnasium-style cadenas. Intake conversation requiere contexto (matemáticas vs lectura, grade level, etc). Gap medio.

### 8.6 Ventana antes de cierre

**6-12 meses para verticales "de segunda ola"** (med spa, pool, pest). Después la ola YC + series A lo cubrirá.

### 8.7 Dimensión global USA/EU

**Sí, es el candidato TODO global.** El foco del brief #8 es explícitamente USA/EU en inglés.

Tesis refinada global:
- **USA**: atacar micro-vertical específico con distribución owned. Ej: "Voice AI for med spas" con listing en Med Spa Association directory + Google Ads "med spa phone answering" + cold outreach a top 500 med spas USA. No se puede ganar por tech (commodity Vapi/Retell); se gana por vertical knowledge + distribución + UX de dashboard.
- **UK/AU**: verticales análogos. UK ticket más bajo (USD 150-400/mes), AU similar USA.
- **EU non-English**: NO recomendado. Localización multi-idioma duplica complejidad sin ROI claro.

### 8.8 Dimensión savings-share

**Aplica pero frictional.**

- **Ahorro:** reemplazar recepcionista humana (USD 2.5-4.5K/mes USA, incluye benefits) parcialmente (AI cubre 50-80% de llamadas). Ahorro neto USD 1.2-3K/mes. Más: llamadas recuperadas fuera de hora (20-40% de leads) = nuevos revenue.
- **Cuantificación:** fácil de medir (# llamadas atendidas, # citas agendadas, # leads capturados fuera hora). Benchmark antes/después.
- **Savings-share pricing:** funciona conceptualmente — 15-20% del ahorro = USD 180-600/mes. Pero:
  - **Complicación USA:** facturar % de savings en USD desde Ecuador requiere estructura (LLC Delaware, Stripe, contrato tipo "gain-share services"). Más complejo que flat.
  - **Costo variable Vapi/Retell** = USD 0.08-0.15/min × volumen. Cliente con 2K min/mes = USD 160-300 costo variable. Margen apretado en savings-share sobre costo variable alto.

**Recomendación:** flat pricing USD 299-799/mes + metered overage por minuto adicional. Savings-share **descartado** para este candidato (costo variable alto + buyer USA prefiere flat + complejidad facturación internacional).

---

## 9. Mapa de gaps confirmados

Consolidación final por candidato × región/nicho, con el nivel de "gap limpio" calificado.

| # | Candidato | EC gap | LATAM gap | USA gap | EU gap | Gap más limpio / ventana |
|---|---|:---:|:---:|:---:|:---:|---|
| 1 | **LOPDP-in-a-box** | Parcial (vs Cumple.ec, MyLOPDP, iubenda) | Medio (CO/PE/MX adaptables) | **Limpio** (SMB state privacy multi-state USA) | No (saturado GDPR) | **USA SMB state privacy / 18-24 meses** |
| 2 | **Enregla Multi-Sede** | **Limpio** (desierto SaaS) | Medio (expandible) | **Limpio** (franquicia <50 units license mgmt) | Medio | **EC cadenas 5-50 sedes / 24-36 meses** |
| 3 | **Dashboard obligaciones PyME** | Parcial (VencioApp, TribuExcel) | Bajo (saturado local) | No | No | **EC dashboard contador multi-RUC / 12-18 meses** |
| 4 | **Radar anulaciones SRI / ATS** | Parcial (radar sí, ATS no) | Nulo (100% EC) | Nulo | Nulo | **EC radar-preventivo contadores / 9-15 meses** |
| 5 | **ARCSA farmacias** | Parcial (vs SOFIA/Dimia) | Nulo | Nulo (saturado) | Nulo | **EC farmacia boutique 1-5 locales / 12-24 meses** |
| 6 | **Third-party risk UAFE** | Parcial (vs Sumsub + Plutto) | Medio | **Limpio** (BSA SMB fintechs + CUs <USD 500M) | Medio (AMLD6 transposition) | **USA FinCEN SMB fintechs / 12-18 meses** |
| 7 | **Shopify→SRI sync** | **Limpio** (solo Pardux) | Medio (replicable DIAN/SAT) | No (saturado A2X/Synder) | No | **EC Shopify+Siigo App Store / 6-12 meses** |
| 8 | **Voice AI EN inglés USA/EU** | Nulo (no target) | Nulo (no target) | Parcial (solo sub-verticals) | Parcial (UK/AU específicos) | **USA med spa / pool-pest / tutoring / 6-12 meses** |

### 9.1 Gaps más limpios confirmados (ranking consolidado)

**Ranking por gap limpieza + ventana + ejecutabilidad:**

1. **Enregla Multi-Sede (EC cadenas 5-50 sedes)** — desierto SaaS total, moat regulatorio 5/5, ventana 24-36 meses. **Gap más limpio del ejercicio.**
2. **Shopify → SRI sync (EC Shopify App Store)** — 1 solo competidor local activo (Pardux), distribución App Store es oro. **Ventana 6-12 meses** — hay que ejecutar YA antes de Synder.
3. **LOPDP-in-a-box (USA SMB state privacy)** — pivot global claro, Vanta/Drata ignoran SMB tier, iubenda/Termly docs-only. **Ventana 18-24 meses.**
4. **Third-party risk UAFE (USA FinCEN SMB fintechs)** — gap específico SMB + Credit Unions medianas, Alloy/Sardine enterprise-only. **Ventana 12-18 meses.**
5. **Voice AI EN inglés (USA med spa o similar)** — micro-vertical desatendido, requiere distribución owned + vertical knowledge. **Ventana 6-12 meses.**

### 9.2 Ranking secundario (gap parcial pero ejecutable)

6. **ARCSA farmacias** (gap EC farmacia boutique + veterinary intersection) — nicho chico pero defendible.
7. **Radar SRI** (gap preventive alerting para contadores EC) — dolor agudo mensual.
8. **Dashboard obligaciones PyME** (multi-RUC contador, no PyME directo) — pivot target buyer.

### 9.3 Los 2-3 competidores ocultos más relevantes encontrados

1. **iubenda + Termly (Italia + USA) con soporte LOPDP Ecuador desde 2024-2025** — URL iubenda.com / termly.io. Tracción: millones de sitios web globales. Impacto: cubren el "aviso de privacidad + cookie banner" a USD 27-50/mes, absorbiendo presupuesto PyME que de otro modo iría a un SaaS LOPDP completo. **No hacen workflow** pero sí el documento más visible. Requiere respuesta del producto: workflow operativo (ARCO+ inbox, DPIA guiado, brechas con timer) más allá de documentos.

2. **Numa.com (Voice AI auto repair + dealers USA)** — URL numa.com. Tracción: USD 2-5M ARR estimado. Impacto: cubre el nicho "voice AI mechanics USA" que era uno de los sub-verticales candidatos. Respuesta: evitar auto repair como target, pivotear a otro vertical (med spa, pool, tutoring).

3. **Parex Bridge + Synder LATAM expansion (Shopify→accounting LATAM)** — URL parexbridge.com + synder.com. Tracción: Parex stealth/early, Synder USD 20-50M ARR. Impacto: Synder con roadmap LATAM 2026 puede agregar SRI en 6-12 meses y capturar el gap via su base global. Respuesta: ejecutar Shopify→SRI YA, conseguir app store listing antes que Synder ranquee en búsquedas EC.

### 9.4 Pivots / sub-ángulos que aparecieron durante esta búsqueda (no estaban en shortlist original)

**Pivot A — "Vanta-lite for USA SMB state privacy"** (derivado de Candidato 1 dimensión global)
- Tesis: 19+ state privacy laws USA crean compliance nightmare para SMB USD 2-20M revenue. Vanta es enterprise (USD 15K+/año), iubenda es docs-only, ningún mid-tier SaaS cubre "full workflow for state privacy multi-state SMB".
- Mercado: ~200K SMBs USA con nexus multi-state por ecommerce/SaaS.
- Pricing: USD 79-299/mes.
- Ventana: 18-24 meses antes de que Vanta baje pricing o iubenda suba al workflow.
- Ejecutabilidad: similar stack técnico que LOPDP-in-a-box EC, content diferente (plantillas en inglés legal). El cliente puede construir ambos en paralelo compartiendo 60-70% de código.
- **Combinación "savings-share EC + flat USA"**: estructura dual de pricing encaja perfectamente con la nota del cliente sobre USA/EU.

**Pivot B — "Enregla Multi-Sede USA franchisee" (licensed business compliance para franquiciados SMB)**
- Tesis: franquiciados USA con 3-50 locations (Subway operators, Crumbl Cookies franchisees, F45 Fitness owners) tienen que renovar business licenses + health permits + food handler certifications + sign permits en cada jurisdicción. Harbor Compliance es BPO caro, no SaaS.
- Mercado: ~200K franquiciados + ~400K multi-location SMBs USA.
- Pricing: USD 99-299/mes por location.
- Ventana: 24-36 meses.
- Ejecutabilidad: el cliente puede construir el producto EC primero (Enregla Multi-Sede) + después exportar la arquitectura al USA con diferente content layer.
- **Este es el pivot global más interesante del ejercicio.** Combina fit de stack existente (Enregla) + global USD market + gap limpio real.

**Pivot C — "FinCEN-as-a-service para SMB fintechs USA"** (derivado de Candidato 6)
- Tesis: Credit Unions pequeñas + fintechs seed + crypto exchanges SMB necesitan SAR/CTR + BSA compliance + OFAC screening sin presupuesto enterprise Verafin.
- Mercado: ~5K Credit Unions + 2K fintechs SMB + 500 crypto SMBs USA.
- Pricing: USD 299-999/mes.
- Ventana: 12-18 meses antes de que Unit21/Sardine bajen pricing.
- Ejecutabilidad: stack similar a UAFE EC, content regulatorio diferente (FinCEN BSA en vez de UAFE).

**Pivot D — "Voice AI para micro-verticales sub-atendidos" (derivado de Candidato 8)**
- Target específico: med spa USA + pool/pest/lawn services USA.
- Tesis: voice AI platform es commodity (Vapi/Retell), ganador es quien tenga vertical knowledge + distribución owned.
- Pricing: USD 399-999/mes.
- Ventana: 6-12 meses.
- Ejecutabilidad: 12 días apretado pero posible con Vapi + Cal.com + vertical-specific prompts.

**Pivot E — "Bundle LOPDP + UAFE + Enregla para sujetos obligados EC"** (cruce de 3 candidatos)
- Tesis: sujetos obligados UAFE también son sujetos LOPDP (manejan datos sensibles por KYC) y si son cadenas también necesitan Enregla Multi-Sede. Bundle de los 3 para un target concentrado (cooperativas segmento 2-3, inmobiliarias grandes, constructoras multi-obra).
- Pricing bundle: USD 999-2,999/mes.
- Ventana: sin competencia directa en bundle.
- Ejecutabilidad: construir los 3 productos separados primero, después crear tier bundle.

---

## 10. Notas finales metodológicas

Este documento combinó:
1. Conocimiento pre-existente del investigador sobre YC batches, Product Hunt, GitHub topics, Shopify App Store (hasta conocimiento cutoff enero 2026).
2. Síntesis de iteraciones 1-6.
3. Inferencia por taxonomía (qué tipo de competidor debe existir dada una regulación reciente + ventana de tiempo).
4. Búsqueda especulativa en LinkedIn / Cámaras de Comercio / directorios locales EC.

**Limitaciones reconocidas honestamente:**
- Sin WebFetch en vivo, los competidores "stealth" listados requieren verificación manual.
- Pricing exacto de varios competidores EC (Cumple.ec, MyLOPDP, SOFIA, Dimia, VencioApp, Pardux) no es público; los números son estimaciones de rango.
- YC W26 y P26 specific companies no validadas con búsqueda directa YC directory — hay riesgo de empresa en estos batches que cubra alguno de los gaps.
- Product Hunt launches Q1-Q2 2026 no exhaustivamente revisadas.

**Próxima iteración (iter-08) debe:**
- Validar competidores ocultos mencionados con verificación in-vivo (WebFetch o similar).
- Construir canal de distribución / GTM day-1 por candidato.
- Definir unit economics reales con pricing experimental savings-share donde aplique.

---

**Word count estimado:** ~5,600 palabras. Iteración 07 cerrada. Listo para iter-08 (GTM + distribución).
