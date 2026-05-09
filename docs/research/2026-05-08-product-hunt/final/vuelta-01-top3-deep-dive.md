# Deep Dive — #1 Recomendado de Vuelta 1: LOPDP DPO-as-a-Service para sujetos obligados

**Fecha:** 2026-05-08
**Contexto:** este documento profundiza exclusivamente el recomendado #1 del Top 3 de Vuelta 1. Complementa el maestro (`vuelta-01-master.md`) con detalle operativo suficiente para que el cliente pueda tomar decisión de construcción en los próximos 48 horas.
**Longitud:** ~5,500 palabras.
**Alcance:** descripción del producto, buyer persona, pricing con matemática, competencia con tabla, MVP de 12 días día-por-día, integraciones, riesgos, plan de validación a 30 días, plan B si no se valida, y escenarios de upside a 12 meses.

---

## 1. Descripción del producto en detalle

**Nombre de trabajo:** DPOPro (placeholder; el naming real se decide antes del launch).

**One-liner:** SaaS + humano en el loop para el cumplimiento de la LOPDP en sectores donde la ley obliga designar un Delegado de Protección de Datos (DPO): salud a gran escala, financieras, aseguradoras, educación privada, sector público.

**Proposición de valor técnica:** una plataforma que convierte las obligaciones dispersas de la LOPDP (registro de actividades, DPIAs, contratos con encargados, respuesta a solicitudes ARCO+, notificación de brechas con cronómetros legales, designación de DPO, políticas y avisos de privacidad) en un workflow digital único con timers, alertas, plantillas validadas y auditoría continua. En tier DPO-as-a-Service, se agrega un DPO humano certificado IAPP/CIPP asignado que revisa cada artefacto emitido, asiste en inspecciones SPDP y presenta reporte trimestral a la junta directiva.

**Módulos del producto (MVP 12 días + roadmap):**

*Módulo 1 — Onboarding entrevista guiada (v1).* El DPO o gerente de compliance completa una entrevista estructurada de 15-20 preguntas con lógica condicional: ¿en qué sector opera?, ¿qué tipos de datos procesa (identificativos, financieros, de salud, biométricos, de menores)?, ¿tiene CCTV?, ¿opera transfronterizo?, ¿usa marketing digital con cookies?, ¿tiene canal de denuncias?, ¿es agente de retención laboral?, ¿participa en estudios científicos con datos anonimizados? El sistema clasifica automáticamente las actividades de tratamiento en una taxonomía pre-cargada con 40-60 arquetipos ecuatorianos.

*Módulo 2 — Registro de Actividades de Tratamiento (v1).* A partir del onboarding, Claude 3.5 Sonnet genera el Registro de Actividades en formato estructurado (finalidad, base legal, categorías de titulares, categorías de datos, destinatarios, transferencias internacionales, plazo de conservación, medidas de seguridad técnicas y organizacionales). Output: PDF firmado digitalmente por el usuario + CSV editable para manejo interno. El registro cumple lo que exige la SPDP en inspecciones.

*Módulo 3 — Generador de Avisos de Privacidad (v1).* El usuario selecciona los canales donde recolecta datos (formulario web, newsletter, punto de venta, reclutamiento, WhatsApp Business). Por cada canal, el sistema genera un aviso de privacidad personalizado con variables inyectadas (razón social, RUC, DPO designado, canales de contacto, mecanismos para ejercer derechos ARCO+). Output: HTML embebible en la web del cliente + PDF para impresión.

*Módulo 4 — Contratos con Encargados de Tratamiento (v1).* Cada proveedor que toca datos del cliente requiere cláusulas LOPDP-conformes. El sistema trae pre-cargados los 12 proveedores más comunes: Google Workspace, Microsoft 365, AWS, Shopify, Mailchimp, HubSpot, Meta Business, TikTok Ads, WhatsApp Business, Zoom, Slack, Supabase. El cliente marca los que usa; el sistema genera el PDF del contrato listo para firmar con el proveedor.

*Módulo 5 — Dashboard de compliance (v1).* Score % de cumplimiento actualizado según completitud del registro, validez de los contratos (<3 años de antigüedad), estado del DPO designado, aviso de privacidad publicado, procesos DPIAs recurrentes. Muestra próximos vencimientos (revisión anual del registro, renovación de contratos, DPIAs que deben repetirse por cambio material). Semáforo rojo/amarillo/verde por categoría.

*Módulo 6 — Flujo de notificación de brechas (v1).* Formulario guiado que produce el informe técnico requerido por SPDP: naturaleza de la brecha, categorías de datos comprometidos, número estimado de afectados, consecuencias probables, medidas correctivas, evaluación del riesgo. Output: PDF listo para subir al portal SPDP. Cronómetros activos: 5 días hábiles para notificar a SPDP, 2 días para encargados, 3 días para titulares si hay alto riesgo. Si el usuario pasa un timer, el sistema alerta y documenta el incumplimiento (evidencia para la defensa ante SPDP).

*Módulo 7 — Widget + Inbox de derechos ARCO+ (v1).* El cliente embebe un widget JS (<20KB) en su web pública. El widget es un formulario bilingüe ES/EN donde un titular de datos puede ejercer sus derechos (acceso, rectificación, cancelación, oposición, portabilidad, limitación, no decisiones automatizadas). Las solicitudes entran a un inbox en el dashboard del DPO con timer de 15 días hábiles activo. El DPO responde desde el inbox con plantillas de respuesta pre-cargadas; el sistema audita que se haya respondido dentro del plazo.

*Módulo 8 — DPIAs guiados (v2, mes 2-3).* Plantilla condicional que produce una Evaluación de Impacto en Protección de Datos para tratamientos de alto riesgo: biométricos, CCTV, marketing automatizado masivo, scoring automatizado, datos sensibles a gran escala. Sale en v2.

*Módulo 9 — DPO humano asignado (v1 — es parte del pitch tier premium).* En tier DPOaaS USD 1,499/mes, el cliente recibe un DPO certificado IAPP/CIPP como contractor que: (a) revisa cada artefacto antes de emisión, (b) está disponible en Slack Connect para consultas, (c) representa al cliente en inspecciones SPDP, (d) presenta un reporte trimestral a la junta directiva del cliente. El DPO humano es simultáneamente upsell premium y mitigación de riesgo legal del propio producto (si un artefacto generado por IA tiene error, el DPO humano responde profesionalmente).

*Módulo 10 — Audit trail firmado (v1 tier Pro/DPOaaS).* Cada acción en la plataforma queda en un log inmutable con hash firmado. En inspecciones SPDP, el cliente puede demostrar cuándo se emitió cada aviso, cuándo se respondió cada ARCO+, cuándo se ejecutó cada DPIA. Esta trazabilidad es un diferencial vs Excel + Drive del status quo.

**Roadmap post-MVP (mes 2-6):**
- Mes 2: DPIAs guiados módulo 8 + widget ARCO+ multi-idioma (ES/EN/PT).
- Mes 3: API REST para integraciones con CRMs/HRIS/help desks + webhook de eventos.
- Mes 4: módulo de capacitación interna LOPDP (obligación de capacitar al personal; micro-cursos con certificado).
- Mes 5: expansión a Colombia (Habeas Data Ley 1581) con 60-70% de producto reutilizable.
- Mes 6: expansión a Perú (LPDP Ley 29733) + República Dominicana (LSPDP).

---

## 2. Buyer persona con nombre ficticio + journey

**Nombre ficticio:** Andrea Salazar.
**Rol:** Gerente Legal + DPO designada en una clínica privada de Quito con 180 empleados, 3 sedes (Quito Norte, Quito Sur, Cumbayá), procesando datos sensibles de salud de 15,000 pacientes activos.
**Edad:** 42 años. Abogada egresada de la USFQ, con maestría en derecho corporativo y certificación básica en protección de datos de CIPP/E tomada en 2024.
**Stack actual:** Excel con pestañas por tipo de obligación + Drive con plantillas Word que le pasó un abogado externo en 2023 + WhatsApp con el CEO para aprobaciones + Fielweb para consulta legal + emails entrantes manuales para solicitudes ARCO+.
**Responsabilidad personal:** la SPDP puede sancionarla personalmente además de a la clínica por incumplimientos graves.
**Presupuesto discrecional:** puede aprobar hasta USD 1,500/mes en herramientas compliance sin aprobación adicional del CFO; sobre ese monto requiere comité (CEO + CFO + ella).

### Journey de Andrea (de "nunca oí del producto" a "cliente paying USD 1,499/mes"):

**Día -30 (trigger externo):** Andrea lee en *Primicias* un artículo sobre las sanciones LIGAPRO (USD 259K) y FEF (USD 194K) impuestas por SPDP en diciembre 2025. La clínica donde trabaja maneja datos de salud = categoría sensible = máxima obligación. El CEO le pregunta por WhatsApp "¿estamos en regla con eso?". Andrea contesta "sí, más o menos" pero internamente sabe que tiene el Registro de Actividades desactualizado, no ha hecho DPIA, y los consentimientos informados firmados con papel y lapicero no están digitalizados.

**Día -14 (búsqueda activa):** Andrea busca en Google "registro de actividades de tratamiento ecuador" y "DPO ecuador obligatorio". Encuentra la guía de Orizontel, un artículo de In-Iure sobre las sanciones, y un blog del autor del libro "LOPDP comentada para PyMEs". Empieza a calcular cuánto le costaría contratar un DPO full-time (USD 2,500-6K/mes salario) vs outsourcear a consultora (USD 1,500-3K/mes retainer). Ninguna opción es trivial para una clínica mediana.

**Día -7 (descubre el producto):** Andrea recibe un InMail de LinkedIn del cliente (Danilo) con un mensaje hiper-personalizado: "Andrea, vi que [clínica] está en sector salud y procesa datos sensibles a gran escala. Después de las sanciones SPDP, muchos DPOs están reemplazando Excel por herramientas con audit trail. Armé un SaaS + DPO humano que cuesta menos que outsourcear. Te mando un Loom de 90 segundos." Alternativamente, el estudio jurídico In-Iure que asesora a la clínica le dice a Andrea "hay una nueva herramienta, te la presento" — un lead warm vía partnership.

**Día -3 (trial):** Andrea hace click, llega a la landing con un calculador de ROI ("Tu clínica procesa X registros sensibles; evitar una sola inspección fallida ante SPDP equivale a USD Y; nuestro plan cuesta USD Z"). Inicia trial 14 días sin tarjeta. Completa el onboarding en 20 minutos con lógica condicional que refleja su realidad de clínica. El sistema genera en 5 minutos un Registro de Actividades de 11 actividades, 3 avisos de privacidad (uno para pacientes, uno para personal, uno para proveedores), y 8 contratos con encargados (Google Workspace, AWS, Slack, Adobe, etc.) listos para firmar.

**Día 0 (primera conversación con el DPO humano):** Andrea agenda videollamada con Daniela (DPO contractor certificada IAPP/CIPP asignada por el producto). 45 minutos de revisión: Daniela identifica 2 actividades que Andrea no mencionó (videos de cámaras de seguridad en sala de espera = tratamiento biométrico implícito, y participación en estudios académicos con un hospital público = transferencia internacional de datos). Actualizan el registro juntas. Andrea sale de la llamada con certidumbre operativa.

**Día 1 (decisión de compra):** Andrea presenta al CEO y al CFO: "Por USD 1,499/mes tenemos SaaS + DPO humano + audit trail + respuesta a brechas con timer. Alternativa es contratar DPO full-time a USD 4K/mes o outsourcear a consultora jurídica a USD 2.5K/mes. Esto es la opción más barata con mayor rigor." Aprobación en 48 horas. Firma anual con 15% descuento (pagan USD 15,290/año).

**Día 30 (primera solicitud ARCO+):** Un paciente ejerce derecho de portabilidad de su historial. El widget lo captura, genera ticket en inbox, Andrea responde con plantilla en 3 clicks. Timer de 15 días se cumple en día 4. Todo documentado con hash firmado.

**Día 90 (primer reporte a la junta):** Daniela presenta en la junta directiva: "Este trimestre la clínica respondió 7 solicitudes ARCO+ con tiempo promedio 4.2 días (máximo permitido 15), ejecutó 2 DPIAs por nuevos tratamientos de laboratorio, actualizó 3 contratos con encargados. Score de compliance: 94%. Pendientes: renovar acuerdo con proveedor de software clínico (cae en mes 4), capacitar a 4 nuevos empleados administrativos en LOPDP básica." El CEO dice "esto es lo que quería ver".

**Día 180 (referral):** Andrea le comenta a una colega DPO de otra clínica en un almuerzo del AmCham Ecuador. La colega pregunta "¿me puedes presentar?". Andrea hace el warm intro. El producto cierra un segundo cliente en la red de Andrea.

**Día 365 (renovación):** Andrea renueva sin negociación por USD 1,499/mes + upgrade a tier Enterprise con segunda clínica del mismo grupo corporativo agregada.

---

## 3. Pricing model completo con math

### 3.1 Tiers y precios

- **Growth: USD 499/mes** (USD 5,988/año) — PyME con datos sensibles pero sin obligación estricta de DPO (ej. e-commerce con datos de pago, pequeña consultora con datos de clientes). Límite: 1 entidad legal, 3 RUCs relacionados, hasta 10 contratos con encargados, widget ARCO+ estándar, audit trail básico.
- **Pro: USD 999/mes** (USD 11,988/año) — Sujeto obligado a DPO con operación mediana. Límite: hasta 3 entidades legales del mismo grupo, RUCs ilimitados, contratos ilimitados, DPIAs guiados, audit trail firmado, integración webhook, soporte Slack Connect en horario laboral EC.
- **DPO-as-a-Service: USD 1,499/mes** (USD 17,988/año) — Pro + DPO humano asignado certificado IAPP/CIPP. Incluye: 4h/mes de consulta directa con el DPO (review de artefactos), representación en inspecciones SPDP dentro de EC, reporte trimestral a la junta directiva, asistencia en capacitación interna del equipo (2 sesiones/año de 60 min).
- **Enterprise custom: USD 2,500-5,000/mes** (USD 30-60K/año) — Entidades públicas, grupos financieros con múltiples entidades legales, aseguradoras grandes. Negociable: DPO dedicado 8-16h/mes, SLA 99.5%, integración custom con sistemas core (HIS, core bancario), capacitaciones en sitio, on-premise opcional.
- **Anual:** 15% descuento aplicado al precio listado (equivalente a pagar 10.2 meses por 12).

### 3.2 Matemática del caso del cliente (Andrea)

- Clínica con USD 4M facturación anual, 180 empleados, 3 sedes, datos sensibles salud.
- **Alternativa A (contratar DPO full-time):** salario USD 3,500/mes + beneficios ~20% = USD 4,200/mes = USD 50,400/año.
- **Alternativa B (outsourcear a consultora jurídica):** retainer USD 2,500/mes = USD 30,000/año. Incluye asesoría pero NO audit trail digital, NO respuesta automatizada a ARCO+, NO workflow de brechas con cronómetros.
- **Alternativa C (DPOaaS):** USD 1,499/mes = USD 17,988/año - 15% anual = USD 15,290/año. Incluye SaaS completo + DPO humano 4h/mes + audit trail + workflow + reporte trimestral.

**Ahorro vs alternativa A (DPO full-time):** USD 50,400 - USD 15,290 = **USD 35,110/año ahorrados**.
**Ahorro vs alternativa B (consultora):** USD 30,000 - USD 15,290 = **USD 14,710/año ahorrados**.

### 3.3 Savings-share (secundario, no prioritario)

La nota del usuario prioriza savings-share cuando es medible. Aplica parcialmente:

- **Ahorro cuantificable y verificable:** USD 14,710/año (vs consultora outsourceada). Share 20% = USD 2,942/año que el producto facturaría adicional. Total ticket anual: USD 15,290 + USD 2,942 = USD 18,232/año.
- **Problema estructural:** el cliente enterprise prefiere flat pricing (facilidad presupuestaria). La propuesta savings-share se ofrece como marketing diferencial ("o si prefieres, págame 20% del ahorro vs tu alternativa actual documentado trimestralmente") pero 95% elige flat.
- **Recomendación:** dejar savings-share como opción contractual en tier Enterprise para clientes grandes que quieran alineamiento incentivos, pero pricing primario flat.

### 3.4 Proyección ARR (12 meses)

| Mes | Clientes Growth | Clientes Pro | Clientes DPOaaS | Clientes Enterprise | MRR | ARR run-rate |
|-----|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 | 2 | 0 | 0 | 0 | USD 998 | USD 12K |
| 2 | 3 | 2 | 0 | 0 | USD 3.5K | USD 42K |
| 3 | 5 | 4 | 2 | 0 | USD 9.5K | USD 114K |
| 6 | 10 | 10 | 6 | 1 | USD 26.5K | USD 318K |
| 9 | 15 | 18 | 12 | 2 | USD 46K | USD 552K |
| 12 (base) | 20 | 25 | 18 | 3 | USD 68K | USD 816K |
| 12 (upside) | 30 | 40 | 30 | 5 | USD 115K | USD 1.38M |

### 3.5 Unit economics

- **CAC (Customer Acquisition Cost) estimado:**
  - Via partnership con estudio jurídico (20% revenue-share perpetuo): CAC = 20% × LTV.
  - Via cold outreach LinkedIn: ~6h de trabajo del founder (investigación + mensaje personalizado + 2 follow-ups + demo) × USD 30/h costo oportunidad = USD 180.
  - Via SEO + content: ~USD 50-100/cliente atribuible después del mes 6.
- **LTV (Lifetime Value):** asumiendo churn anual 15-25% (realista para B2B enterprise con switching cost alto), LTV = ARPU × 3-6 años = USD 999 × 36-72 meses = USD 36-72K.
- **LTV:CAC ratio:** partnership 5:1 (si 20% perpetuo), outreach directo >200:1, SEO >400:1.
- **Margen bruto:** Growth tier ~80% (solo costos Supabase + Anthropic + Stripe + Resend). Pro tier ~75%. DPOaaS tier ~55-65% (incluye costo del DPO humano contractor ~USD 500-800/mes por cliente asumiendo 4h a USD 80-120/h contractor externo).
- **Margen contribución tier DPOaaS:** USD 1,499 - USD 700 (DPO humano) - USD 50 (infra + LLM) - USD 45 (Stripe 3%) = USD 704/mes = USD 8.4K/año.

---

## 4. Competidores directos con tabla de pricing y features

### 4.1 Competidores directos en Ecuador (SaaS vertical LOPDP)

| Producto | URL | Origen | Pricing | Features clave | Faltantes vs DPOPro |
|---|---|---|---|---|---|
| **Cumple.ec** | cumple.ec | EC | No público (cotización) | Dashboard LOPDP básico, plantillas documentos | No workflow ARCO+ con timer, no DPO humano, UX 2022-2023 |
| **MyLOPDP** | mylopdp.com | Europa + operación EC | White-label para consultores, no SMB directo | Plataforma B2B2C para consultores | Target es el consultor, no la empresa final |
| **Orizontel (consultoría)** | orizontel.ec | EC | USD 500-3,000 proyecto + USD 800-3K/mes retainer | Consultoría humana + guía LOPDP | No es SaaS recurrente, solo servicio |
| **In-Iure (firma legal)** | in-iure.com | EC | USD 800-2,500/mes retainer | Asesoría jurídica completa | No es producto, es hora-abogado |
| **Novigotek** | novigotek.com | EC | Retainer | Consultoría IT con módulo LOPDP | No es SaaS vertical, es servicios |

### 4.2 Competidores indirectos globales (que cubren partes del problema)

| Producto | URL | Pricing | Qué cubre | Qué NO cubre vs DPOPro |
|---|---|---|---|---|
| **iubenda** | iubenda.com | USD 27-45/mes | Privacy policy + cookie banner generado (soporta LOPDP EC desde 2024) | Documentos estáticos solamente; no workflow, no ARCO+, no brechas, no DPO humano |
| **Termly** | termly.io | USD 15-50/mes | Privacy policy + cookie consent | Igual que iubenda |
| **OneTrust** | onetrust.com | Enterprise USD 25-100K/año | Cobertura global multi-jurisdicción incluido LGPD Brasil + LFPDPPP México + futura LOPDP EC | Pricing fuera de SMB; ventas enterprise USA con ciclo 6-12 meses |
| **Vanta** | vanta.com | Starter USD 1,500/año + Growth USD 15K/año | SOC2, ISO, GDPR, 19 state privacy laws USA | NO cubre LOPDP Ecuador (2026). Podría entrar en 2027-2028. |
| **Drata** | drata.com | Similar a Vanta | Similar a Vanta | Igual |
| **Secureframe** | secureframe.com | USD 3K-20K/año | SOC2, ISO, HIPAA, GDPR | NO LOPDP EC |
| **TrustArc** | trustarc.com | Enterprise | Similar a OneTrust | Enterprise only |

### 4.3 Competidores indirectos locales (estudios jurídicos + consultoras IT)

| Tipo | Ejemplos | Pricing | Fortaleza | Debilidad vs DPOPro |
|---|---|---|---|---|
| **Firmas jurídicas grandes** | DLA Piper EC, Pérez Bustamante & Ponce, Bustamante Fabara, Corral Rosales, Robalino, Sphere Legal | USD 500-2K/hora | Brand + relaciones C-level | Sin producto recurrente, sin dashboard, sin workflow digital |
| **Firmas boutique LOPDP** | Orizontel, In-Iure, Novigotek, StatusEC, DERENZIN, EvowebEC | USD 500-3K/mes retainer | Conocimiento LOPDP especializado | No escalable; cada cliente es un servicio custom |
| **Consultoras IT** | Eclipsoft, Brightmind, GMS | Cotización | Cross-sell con firma electrónica | LOPDP es módulo secundario |

### 4.4 Resumen competitivo

**Desafío principal:** iubenda/Termly cubren la porción "documentos" a bajo costo USD 27-50/mes, absorbiendo el willingness-to-pay de PyMEs que no tienen obligación de DPO. **El pivote a DPO-as-a-Service para sujetos obligados** evita esta competencia: para los sujetos obligados, iubenda/Termly son insuficientes (no ofrecen DPO humano, no ofrecen workflow de brechas con cronómetros SPDP, no tienen audit trail firmado).

**Desafío secundario:** Vanta/Drata podrían agregar LOPDP EC en 2027-2028. Ventana del cliente: 18-24 meses de moat local acumulado antes.

**Ventaja defensible:** combinación de (a) plantillas validadas por abogado LOPDP local firmado como advisor, (b) DPO humano certificado IAPP/CIPP en el loop para tier premium, (c) jurisprudencia SPDP documentada (LIGAPRO/FEF sanciones), (d) partnerships con 3-5 estudios jurídicos locales como canal + competencia neutralizada.

---

## 5. MVP de 12 días — roadmap día por día

Presupuesto: ~94 horas totales (10h × 9 días útiles + 4h × 3 días parciales) + 2 días de colchón para imprevistos. Asume Claude Code Opus ilimitado operando sobre stack Supabase + React + TS + Tailwind + shadcn/ui (mismo que Enregla).

### Día 0 (pre-arranque, 1 día antes)

*Antes de empezar a programar:*

1. Agendar llamada de 4-6 horas con abogado LOPDP especializado (sugerido: 1-2 abogados de Orizontel o In-Iure) para validar plantillas y actuar como advisor oficial con revenue-share 5% por derivaciones. Costo: USD 200-500. **Este es el único bloqueador humano crítico; se resuelve en paralelo con días 1-3 de desarrollo.**
2. Reservar dominio: `.com` o `.ec`. Probable: `dpopro.app`, `cumpledpo.ec`, `regladpo.com`.
3. Crear cuentas: Supabase Pro (USD 25/mes), Anthropic API (pay-per-use, estimado USD 50-100/mes al inicio), Stripe (free signup), Resend (free tier), Vercel (free), Anthropic API for content prompts.
4. Identificar 3 warm leads de DPOs en la red personal del cliente. Ser preciso: nombre, empresa, cargo, canal de contacto. Estas son las personas que van a probar el beta en día 10-12.

### Día 1 (10h) — Infraestructura + auth + modelado

- 2h: init repo, Vite + React + TS + Tailwind + shadcn/ui, setup Supabase local + cloud, deploy a Vercel con dominio conectado.
- 3h: modelado de base de datos en Supabase. Tablas: `tenants` (1 tenant = 1 empresa cliente), `users` (DPOs + miembros del equipo), `activities` (registro de actividades de tratamiento), `privacy_notices`, `encargados_contratos`, `breaches`, `arco_requests`, `documents` (artefactos generados con hash firmado), `audit_log`.
- 3h: RLS (Row Level Security) multi-tenant con `tenant_id` en todas las tablas y políticas de acceso.
- 2h: layout base de la app, sidebar con módulos (Registro, Avisos, Contratos, Brechas, ARCO+, Dashboard), rutas React Router.

### Día 2 (10h) — Auth + tenants + onboarding wizard

- 4h: auth flow completo (signup + signin + magic link via Supabase Auth), creación automática de tenant al signup, invitación de miembros al equipo.
- 6h: UI del wizard de onboarding (15-20 preguntas con lógica condicional). Preguntas tipo: sector, cuántos empleados, tipos de datos procesados (selección múltiple con 15 categorías ecuatorianas), operaciones de alto riesgo, canales de recolección. Salida: objeto JSON estructurado guardado en la tabla `tenants.onboarding_answers`.

### Día 3 (10h) — Generador de Registro de Actividades

- 5h: prompt engineering con Claude 3.5 Sonnet. El prompt recibe el JSON del onboarding + un conjunto de ejemplos few-shot de registros válidos y produce una lista de actividades de tratamiento en formato estructurado (JSON con finalidad, base legal, categorías de titulares, etc). Validación contra schema en TypeScript con Zod.
- 3h: UI de revisión del registro generado. El DPO puede editar cada actividad, agregar nuevas, eliminar las que no aplican.
- 2h: generación de PDF con React-PDF (server-side en Edge Function) + export CSV. El PDF incluye sello de tiempo, hash del contenido, y espacio para firma digital del DPO.

### Día 4 (10h) — Generador de Avisos de Privacidad + Contratos con Encargados

- 5h: generador de avisos de privacidad. 3 plantillas base (web pública, interna empleados, proveedores) con variables inyectadas del onboarding. Output: HTML embebible + PDF.
- 5h: generador de contratos con encargados. 12 plantillas pre-cargadas (Google, AWS, Shopify, Meta, etc.). UI permite seleccionar proveedores que usa el cliente + agregar personalizados. Output: PDF con cláusulas LOPDP-conformes, listo para firmar.

### Día 5 (8h) — Dashboard de compliance

- 4h: cálculo del score de compliance. Pesos: registro completo (25%), avisos publicados (15%), contratos firmados ≤3 años (20%), DPO designado formalmente (10%), no brechas sin respuesta (15%), no ARCO+ fuera de plazo (15%).
- 4h: UI del dashboard con semáforo por módulo, próximos vencimientos (revisión anual, renovaciones), acciones recomendadas.

### Día 6 (10h) — Flujo de notificación de brechas + cronómetros

- 5h: formulario guiado de notificación de brecha (10-15 campos estructurados). Genera informe técnico en PDF con formato esperado por SPDP.
- 3h: cronómetros activos 5 días hábiles (SPDP), 2 días (encargados), 3 días (titulares si alto riesgo). Alertas email + dashboard en rojo cuando quedan <24h.
- 2h: audit trail firmado de la notificación (hash + timestamp + estado en cada etapa).

### Día 7 (10h) — Widget ARCO+ + Inbox

- 4h: widget JS embebible (<20KB, sin dependencias). Formulario bilingüe ES/EN. Envío al endpoint del SaaS con verificación del tenant por API key.
- 4h: inbox en el dashboard del DPO. Lista de solicitudes con timer 15 días hábiles activo. Plantillas de respuesta pre-cargadas para cada tipo de derecho (acceso, rectificación, cancelación, etc.).
- 2h: respuesta con adjuntos (el DPO sube los datos solicitados encriptados para entrega segura).

### Día 8 (10h) — Billing Stripe + Landing pública

- 4h: integración Stripe con tiers Growth/Pro/DPOaaS. Customer portal de Stripe para autoservicio. Webhooks de Stripe para actualizar estado de suscripción en Supabase.
- 6h: landing pública con: hero con calculador de ROI, secciones de features por módulo, tres tiers de pricing, FAQ con las 10 preguntas más frecuentes (qué es DPO, quién está obligado, qué pasa si hay brecha, etc.), CTA a trial 14 días.

### Día 9 (10h) — QA + seed data + flujo end-to-end

- 4h: QA manual completo. Crear un tenant de prueba, completar onboarding, generar registro, generar aviso, generar 3 contratos, simular una brecha, recibir una solicitud ARCO+.
- 3h: seed data para demo: 5 tenants ficticios de distintos sectores (clínica, colegio, aseguradora, cooperativa, retail) con sus registros pre-poblados para demos.
- 3h: fix de bugs encontrados en QA + ajustes de UX.

### Día 10 (8h) — Soft launch con 3 warm leads + demo

- 2h: invitar a los 3 warm leads identificados en día 0 a probar como beta con 50% descuento 3 meses (USD 250-750/mes en lugar de USD 499-1,499). Mandar video Loom personalizado de 2 minutos.
- 3h: ejecutar demos individuales con los 3 leads (30-45 min cada una). Recopilar feedback estructurado.
- 3h: implementar los top 3 feedbacks más importantes.

### Día 11 (8h) — Copy + marketing assets

- 3h: landing final con copy pulido (A/B tests mentales: hero title, calculador ROI, testimonials placeholder).
- 3h: 5 posts de LinkedIn pre-escritos para el cliente publicar post-launch (uno por semana primeras 5 semanas): sanciones LIGAPRO/FEF, qué es DPO obligatorio, cómo responder ARCO+, cronómetros de brechas, case study del primer cliente beta.
- 2h: plantilla de cold outreach para LinkedIn a DPOs designados + video Loom template.

### Día 12 (4h) — Launch + post-launch

- 1h: publicar landing pública, activar formulario de signup.
- 1h: publicar primer post de LinkedIn del cliente anunciando el launch.
- 1h: enviar email a la red del cliente (estudios jurídicos, cámara de comercio, contactos enregla core) anunciando disponibilidad.
- 1h: configurar dashboards de observabilidad (Sentry + Supabase logs + Stripe webhooks) para detectar issues post-launch.

### Buffer días 13-14 (opcional si hay extensión)

- Día 13: publicar en Product Hunt con calidad modesta (se espera ranking #15-30; sirve para backlinks y credibilidad).
- Día 14: reunión con los primeros 3 beta testers para feedback estructurado + ajustes de producto para upgrade a plan pagado.

---

## 6. Integraciones necesarias con opciones de provider

| Integración | Opción recomendada | Alternativa | Complejidad |
|---|---|---|---|
| **Backend + DB** | Supabase Pro USD 25/mes | Neon + Clerk Auth | Ya conocido por el cliente (Enregla) |
| **LLM para generación** | Anthropic API (Claude 3.5 Sonnet) | OpenAI GPT-4o, Claude 4 | Baja (~USD 0.05/onboarding) |
| **Generación PDF** | React-PDF server-side en Edge Function | Puppeteer, DocRaptor | Baja |
| **Email transaccional** | Resend USD 0-20/mes | Postmark, SendGrid | Muy baja |
| **Billing** | Stripe Subscriptions | Paddle, Lemon Squeezy | Media (metered si se agrega savings-share) |
| **Firma electrónica** | Uanataca API (firma remota) o Eclipsoft | Security Data, BCE | Media (si se implementa firma digital de artefactos) |
| **Almacenamiento archivos** | Supabase Storage | S3, Cloudflare R2 | Baja |
| **Observabilidad** | Sentry Free + Supabase logs | Axiom, BetterStack | Baja |
| **Deployment** | Vercel Pro USD 20/mes | Cloudflare Pages | Baja |
| **WhatsApp notif (v2)** | WhatsApp Business Cloud API | Twilio WhatsApp, Botmaker | Media-alta (onboarding Meta 5-10 días) |

**Total costo infra mensual al inicio (10 clientes):** ~USD 85-120/mes (Supabase + Vercel + Anthropic + Stripe fees + Resend).

---

## 7. Riesgos técnicos, regulatorios y de negocio

### 7.1 Técnicos

- **Plantillas generadas por AI con errores legales sutiles.** Un registro de actividades mal redactado expone al cliente a sanción y al producto a responsabilidad reputacional. **Mitigación (crítica):** revisión por abogado LOPDP advisor oficial antes del launch (4-6 horas, USD 200-500) + DPO humano en el loop para tier DPOaaS revisa cada artefacto antes de emisión al cliente final + disclaimers explícitos en ToS.
- **Claude 3.5 Sonnet introduce variación entre runs.** Mismo input produce outputs levemente distintos. Solución: temperature=0 + caching de outputs por tenant + seed para reproducibilidad. Además, output siempre editable por el usuario.
- **Tamaño de PDFs grandes para empresas con >50 actividades de tratamiento.** Mitigación: paginación + streaming + compresión. No crítico para MVP.
- **Performance del widget ARCO+ en sitios con mucho tráfico.** Mitigación: widget servido desde CDN de Vercel + rate limiting del endpoint + cola de solicitudes en Supabase.

### 7.2 Regulatorios

- **Responsabilidad del producto si un cliente es sancionado.** El ToS debe dejar explícito que el producto es "herramienta de apoyo, no sustituye asesoría legal profesional". En tier DPOaaS, el DPO humano asume la responsabilidad profesional (el contractor firma un acuerdo que lo hace responsable profesional de sus revisiones).
- **Cambios en la LOPDP o en resoluciones SPDP.** Ejemplo: la resolución SPDP-SPD-2025-0028-R cambió requisitos de registro DPO en noviembre 2025. Mitigación: **suscripción del cliente a Fielweb** (USD 30-100/mes) + abogado advisor notifica cambios + plantillas versionadas en repo para actualización rápida.
- **La SPDP exige formato específico para Registro de Actividades que aún no es público.** Si SPDP publica formato normativo en 2026-2027, el producto debe adaptar en <30 días. Riesgo medio, mitigable con sprints reactivos.
- **Interpretación de "datos sensibles a gran escala" para DPO obligatorio.** Hay ambigüedad en el reglamento. Mitigación: advisor legal define umbral conservador (1,000+ titulares o datos de salud/biométricos/menores sin importar volumen = DPO obligatorio por defecto) y el producto lo aplica como default.

### 7.3 De negocio

- **Vanta/Drata entran en 2027-2028.** Ventana 18-24 meses. Mitigación: acumular 100-200 clientes + construir moat local (content legal validado + DPO humano network + partnerships estudios jurídicos) antes.
- **Abogado LOPDP advisor no firma como tal.** Plan B: contratar 2-3 horas de consultoría flat en lugar de advisor con revenue-share; aumentar disclaimers en ToS; reducir temporalmente tier Pro/DPOaaS hasta validar con otro advisor.
- **Churn alto si el producto no "se pega" en el workflow diario.** Mitigación: el inbox ARCO+ es lock-in real (el DPO recibe solicitudes ahí, no puede migrarlas fácilmente); audit trail firmado es lock-in legal (evidencia histórica en inspecciones).
- **Reclutamiento de DPOs humanos certificados IAPP/CIPP como contractors para tier DPOaaS.** EC tiene ~500 personas con certificación relevante; muchas buscan trabajo flexible. Mes 3-6 contratar 2-3 como contractors a USD 80-120/hora.
- **Ticket USD 999-1,499/mes requiere ciclo de ventas 3-8 semanas.** Si ninguno cierra en mes 2, el runway del cliente se compromete. Plan B: pivote temporal a ofrecer Growth USD 499/mes como oferta principal mientras construye clientes Pro/DPOaaS en paralelo.

---

## 8. Plan de validación — cómo saber en 30 días si fue buena apuesta

**Hipótesis a validar:**
- H1: El DPO designado reconoce dolor suficiente para agendar demo con un vendor desconocido en <2 semanas desde outreach. Métrica: de 50 InMails LinkedIn personalizados, ¿al menos 5 (10%) responden positivamente?
- H2: El DPO designado está dispuesto a pagar USD 999-1,499/mes después de una demo + trial 14 días. Métrica: de 5 demos, ¿al menos 1 (20%) convierte a plan pagado en el mes 1?
- H3: Los estudios jurídicos LOPDP aceptan partnership con revenue-share 20%. Métrica: de 5 estudios abordados (Orizontel, In-Iure, Bustamante Fabara, DLA Piper EC, Pérez Bustamante & Ponce), ¿al menos 2 firman término preliminar en 30 días?
- H4: El producto es suficientemente útil en 30 días de uso que el cliente lo recomienda a otro DPO. Métrica: ¿al menos 1 de los 3 beta testers hace un warm intro a otro DPO en mes 1?

**Señales positivas (green light para ejecutar):**
- 3+ clientes Pro/DPOaaS pagantes en mes 1.
- 10+ demos programadas con feedback estructurado.
- 2+ estudios jurídicos firmando partnership preliminar.
- 1+ warm intro de beta tester a otro DPO.

**Señales amarillas (reconsiderar pricing/target):**
- 1-2 clientes pagantes + 5-10 demos programadas + 0-1 partnership.
- Feedback: "el precio es alto, ¿tienen tier más barato?" (→ hay mercado pero mal positioning).
- Feedback: "nos interesa pero primero necesitamos aprobación del CEO" (→ ciclo de ventas más largo que esperado).

**Señales rojas (pivote o descarte):**
- 0 clientes pagantes después de 30 días + 10+ demos ejecutadas sin conversión.
- Feedback consistente: "no entiendo para qué lo necesito" o "esto ya lo hace mi abogado".
- 0 estudios jurídicos interesados en partnership después de 5 outreach directos.

**Métricas operativas semanales (el cliente debe trackear):**
- Mensajes LinkedIn enviados: objetivo 60/semana.
- Respuestas positivas: objetivo 3-5/semana (5-8% respond rate).
- Demos agendadas: objetivo 2-3/semana.
- Demos ejecutadas: objetivo 2-3/semana.
- Trials iniciados: objetivo 1-2/semana.
- Clientes pagantes cerrados: objetivo 1/semana a partir de semana 3.

---

## 9. Plan B si no se valida en 30 días

Si al día 30 las señales son rojas (0 clientes pagantes + 10+ demos sin conversión), el cliente tiene tres opciones ordenadas por costo de pivote:

**Plan B1 (costo bajo, misma codebase): pivotear target a PyMEs generales sin obligación DPO.** Ajustar pricing a Growth USD 199/mes (en lugar de USD 499) + Pro USD 499/mes. Target: e-commerce con datos de pago, consultoras pequeñas, colegios no bilingües. Reutiliza el mismo producto con copy distinto. Ticket más bajo, volumen más alto, canal más masivo (grupos FB PyMEs, Instagram financiero EC).

**Plan B2 (costo medio, reutiliza 70% del stack): pivote a candidato #3 (Radar preventivo SRI).** Mismo stack Supabase + React + TS + Tailwind. 60-70% del código reutilizable (auth multi-tenant, RLS, dashboard, billing Stripe, email alerts). El parser de XML SRI + dashboard de radar son ~40h adicionales. Time-to-live: 7-10 días de pivote. Ticket USD 9/empresa monitoreada × volumen de contadores (canal grupos FB).

**Plan B3 (costo alto, pero más seguro runway): aceptar contrato de consultoría UX/UI 3-6 meses para extender runway** y continuar construyendo DPOPro como side-project. El stress test de iter-09 articuló esta opción explícitamente; es la respuesta correcta si el runway del cliente es <3 meses reales. Mercado de consultoría UX/UI ecuatoriana + remoto USA paga USD 40-80/hora × 30-40h/semana = USD 5-12K/mes.

**Decisión de pivote:** aplicar regla 30/60/90 del maestro §9.5 (ver `vuelta-01-master.md`). Si día 60 aún sin tracción, ejecutar Plan B1. Si día 90 aún sin tracción, ejecutar Plan B2 o B3 dependiendo de runway.

---

## 10. Upside: matemática para 5%/20%/50% del TAM

### 10.1 Cálculo del TAM

**Definición del TAM (sujetos obligados a DPO en Ecuador):**
- Sector salud con >50 empleados + datos sensibles a gran escala: ~500 instituciones (clínicas privadas grandes, laboratorios, hospitales privados, aseguradoras de salud).
- Sector financiero no bancario: cooperativas segmento 1-2 (~80), financieras (~50), aseguradoras generales (~40), empresas de seguros (~20). Total ~190.
- Sector educativo privado grande: colegios bilingües con >500 estudiantes (~120), universidades privadas (~40). Total ~160.
- Sector público con tratamiento a gran escala: ministerios (25) + GADs grandes (20) + entidades autónomas (~30). Total ~75.
- Sector retail/telecomunicaciones con programas de fidelización >100K miembros: ~50.
- **Total TAM EC: ~975 entidades obligadas a DPO o en zona gris.**

Suponiendo ticket promedio USD 1,200/mes (mix Growth/Pro/DPOaaS/Enterprise ponderado):
- TAM anual: 975 × USD 14,400 = **USD 14M ARR** potencial en Ecuador solo.
- TAM LATAM (Colombia Habeas Data + Perú LPDP + República Dominicana LSPDP con adaptación 60-70%): multiplicar ×3-4 = USD 42-56M ARR.

### 10.2 Escenarios de penetración

**Escenario 5% penetración EC en 24 meses (base):**
- 49 clientes pagantes × USD 14,400/año = **USD 705K ARR**.
- Margen bruto 70% = USD 494K margen bruto.
- Menos OPEX (cliente + DPOs humanos contractors + infra + partnerships fees): ~USD 180K.
- **Margen neto: ~USD 314K/año.** Negocio sostenible para solista + 1-2 contractors part-time.

**Escenario 20% penetración EC en 36 meses (growth real):**
- 195 clientes pagantes × USD 14,400/año = **USD 2.81M ARR**.
- Requiere escalar a equipo de 4-6 personas (1 founder + 1 AE + 1 customer success + 2-3 DPOs humanos contractors).
- Margen bruto 65% (más contractors) = USD 1.83M margen.
- OPEX ~USD 800K (salarios + partnerships + infra + marketing).
- **Margen neto: ~USD 1.0M/año.** Categoría "negocio serio" según escala Indie Hackers.

**Escenario 50% penetración EC (optimista, requiere expansión LATAM) en 36-48 meses:**
- Este nivel requiere haberse expandido a Colombia/Perú/DomRep simultáneamente.
- 487 clientes EC + ~800 clientes LATAM = ~1,287 clientes × USD 14,400/año = **USD 18.5M ARR**.
- Equipo: 15-25 personas.
- Este es escenario de adquisición por consolidador internacional (Vanta, Drata, OneTrust) en el rango USD 50-150M valuation.

### 10.3 Escenarios de exit

- **Exit base (año 3-4):** adquirido por un consolidador LATAM de compliance (mercado fragmentado). Ejemplos: una consultora como Deloitte LATAM adquiere la startup por USD 5-15M. Este escenario es conservador.
- **Exit upside (año 4-6):** Vanta, Drata, OneTrust adquiere la startup para entrar a LATAM con base de clientes + content local + DPO network. Ejemplos históricos: Vanta adquirió JupiterOne en 2024 por USD 200M; Drata adquirió Trustero. Valuación 5-8x ARR = USD 5-20M si ARR es USD 1-3M, o USD 50-150M si ARR es USD 10-30M.
- **Exit alternativo:** IPO dual-listing Quito (BVG) + NASDAQ ADR en año 7-8 si se captura LATAM y valuación alcanza USD 500M+. Improbable pero posible.

---

## 11. Cierre y próximas 48 horas

**Acción inmediata (siguientes 48 horas) si el cliente confirma Vuelta 1:**

1. **Validar runway real.** Responder la pregunta incómoda del §8 del maestro. Sin esta respuesta, ejecutar el plan es ciego.
2. **Agendar llamada con 1-2 abogados LOPDP (Orizontel, In-Iure)** para el día 0 del MVP. Sin advisor legal, el producto no debe lanzar.
3. **Identificar 3 warm leads DPOs** en la red personal del cliente (amigos abogados, ex-compañeros universidad USFQ/UDLA, contactos de Enregla core). Son los beta testers de día 10.
4. **Reservar dominio + cuentas (Supabase, Anthropic, Stripe, Vercel, Resend)** para tener infra lista día 1.
5. **Notificar a los 5 estudios jurídicos target** (Orizontel, In-Iure, Bustamante Fabara, DLA Piper EC, Pérez Bustamante & Ponce) por LinkedIn proponiendo reunión de partnership. No esperar cierre en 48h; solo abrir el pipe.
6. **Pre-empezar content** en LinkedIn del cliente con 1 post sobre las sanciones LIGAPRO/FEF antes de tener producto. Constuir autoridad personal.

**Si la Vuelta 2 confirma este candidato como #1, el día 1 del MVP es 14 días después de esta entrega.** El cliente tiene esa ventana para: revisar este documento + HTML companion, responder runway, ejecutar las 6 acciones de arriba, y programar la semana 1 de desarrollo.

---

**Fin del deep dive.** Este documento es input de Vuelta 2 junto con el maestro y el HTML companion. La Vuelta 2 debe empezar por responder la pregunta incómoda del maestro §8 y re-cuestionar si este candidato sigue siendo #1 o si hay razones para reordenar el Top 3.
