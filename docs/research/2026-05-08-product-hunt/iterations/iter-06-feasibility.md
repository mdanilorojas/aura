# Iteración 06 — Feasibility técnica en 12 días de Claude Code

**Fecha:** 2026-05-08
**Autor:** Arquitectura / product lead
**Propósito:** someter los 13 candidatos del shortlist a un stress test técnico honesto. Presupuesto real: **~90 horas de trabajo efectivo** (10h/día × 9 días útiles de un total de 12 calendario, restando onboarding, deployment, debugging emergente, marketing inicial, domain+DNS+email+Stripe setup, sueño y bloques humanos como contadores/abogados). Claude Code Opus ilimitado acelera implementación típica 2-3x, pero **no acelera integración con sistemas ajenos que requieren credenciales, certificados, convenios o APIs opacas**.

**Regla dura del ejercicio**: "MVP vendible" = el producto puede cobrar $1 al primer cliente honestamente. No es demo. No es landing. No es checkout sin backend. Es el flujo end-to-end mínimo que un cliente real podría recorrer para resolver su dolor y quedar satisfecho por un mes.

**Stack base asumido** (igual al de Enregla, ya dominado por el cliente):
- Frontend: React 18 + TypeScript + Vite + Tailwind + shadcn/ui + React Router + TanStack Query.
- Backend: Supabase (Postgres + Auth + Storage + RLS + Edge Functions en Deno).
- Pagos: Stripe (cobro USD internacional) o PayPhone/DeUna para cobro local EC.
- Email transaccional: Resend.
- Observability: Axiom o Sentry.
- Deployment: Vercel para el frontend, Supabase para todo backend.

**Servicios externos que entran o no según el candidato** (con cost/complexity flag):
- SRI WSDL SOAP (facturación/autorización) — gratis pero XML + firma XAdES-BES con P12 = alta complejidad.
- IESS portal — sin API, scraping + captcha + sesión con firma digital. Alta fragilidad.
- Supercias consulta — scraping HTML sin API. Media-alta fragilidad.
- Shopify API — REST + GraphQL + webhooks, bien documentada. Media complejidad.
- Tiendanube API — REST documentada, menos madura que Shopify. Media.
- OpenAI / Anthropic API — trivial, ~$0.01-0.10/request según modelo.
- Twilio Voice — complejo para voice bots, simple para SMS. $0.013/min llamada USA, ~$0.05+ EC.
- Vapi/Retell (voice AI wrappers) — $0.05-0.15/min todo incluido (LLM + TTS + STT).
- WhatsApp Business Cloud API (Meta) — onboarding 5-10 días hábiles, requiere verificación Meta, cuenta Facebook Business. Media-alta fricción regulatoria.
- Firma electrónica EC (Uanataca, Security Data, ANF, BCE) — Uanataca y ANF tienen API remota. Security Data y BCE requieren token P12 del cliente. Alta complejidad para flows multi-firmante.
- ARCSA, SERCOP, SUIA, SUT, ECUAPASS, ANT — no tienen API pública, scraping o nada.

Este documento evalúa los 13 candidatos bajo 8 ejes exactos definidos por el cliente, y termina con un ranking de feasibility.

---

## Marco de puntuación

### Riesgo de ejecución (escala 1-5)
- **1**: flujo fluido, todas las integraciones son APIs maduras y documentadas (Stripe, Resend, OpenAI). Si Claude Code escribe el código, funciona.
- **2**: todas las piezas son bien conocidas pero el volumen de superficie es grande (UX amplio, muchos CRUD, múltiples paneles). Riesgo de correr fuera de tiempo.
- **3**: hay **una integración delicada** (un WSDL, un scraping, una firma digital, un webhook flow complejo) que puede tomar 2x lo estimado. Mitigable con alcance reducido.
- **4**: hay **dos o más integraciones delicadas** o un bloqueador humano (contador, abogado, convenio) que puede no cerrarse en 12 días. Probable shipping tardío o con scope roto.
- **5**: hay una integración que **realmente no se puede hacer en 12 días solo** (licencia, convenio oficial, hardware, certificación regulatoria), o un riesgo regulatorio que puede hacer que el producto sea ilegal antes de lanzar.

### Entrada en 12 días
- **Sí**: MVP vendible cerrado con buffer de ~15% para imprevistos. El producto puede salir en 10 días y los 2 restantes son colchón.
- **Parcial**: el MVP entra pero con alcance ajustado (menos features, menos verticales, solo un canal de pago, solo un banco, solo un municipio). Vendible pero con caveats.
- **No**: la suma de integraciones + bloqueadores humanos + regulación no cierra en 90h. Se puede hacer una landing + waitlist, pero no un producto cobrable.

### Horas estimadas
Todas las estimaciones asumen **el cliente con Claude Code Opus ilimitado**, familiaridad con el stack y **sin pair humano**. Breakdown típico que uso:
- Setup proyecto + Auth + RLS + layout inicial: 4-8h.
- Modelado datos + migraciones Supabase: 3-6h.
- Integración externa principal (la más compleja): 8-40h según naturaleza.
- Integraciones externas secundarias (email, pagos, WhatsApp): 3-8h cada una.
- UX (dashboards, forms, listados, detalle): 0.5-1.5h por pantalla principal.
- Onboarding flow: 4-8h.
- Billing + Stripe + customer portal: 4-6h.
- Landing + pricing + auth marketing: 4-8h.
- QA + deploy + DNS + email + monitoring: 4-8h.
- Buffer imprevistos: 10-15% del total.

---

## Candidato 1 — LOPDP-in-a-box

### 1.1 Scope mínimo vendible
Un PyME paga $49-99/mes por tener, dentro de 30 minutos:

1. **Onboarding por entrevista guiada**: 8-12 preguntas estructuradas (¿qué datos recolectas? ¿tienes empleados? ¿haces marketing? ¿procesas pagos? ¿usas CCTV? ¿tienes salud ocupacional? ¿eres financiera/aseguradora? ¿tienes datos de menores?). Salida: clasificación automática de actividades de tratamiento.
2. **Registro de Actividades de Tratamiento** generado automáticamente a partir de las respuestas, en formato exportable (PDF + CSV editable), compatible con lo que exige SPDP.
3. **Avisos de privacidad** personalizados: texto legal en español EC, con variables inyectadas (razón social, RUC, DPO designado, canales de contacto), exportable como página HTML para embeber en la web del cliente.
4. **Contratos con Encargados de Tratamiento**: generador de PDF con los 12 proveedores más comunes pre-cargados (Google Workspace, AWS, Microsoft 365, Shopify, Mailchimp, HubSpot, Meta, TikTok Ads, WhatsApp Business, Zoom, Slack, Supabase). El cliente marca los que usa y descarga los contratos listos para firmar.
5. **Dashboard de compliance**: score % de cumplimiento, próximos vencimientos (DPIA recurrentes, revisión anual del registro), estado del DPO (si aplica).
6. **Flujo de notificación de brecha** (simple): formulario guiado con cronómetro de 5 días hábiles, genera el informe técnico en PDF listo para subir a SPDP.
7. **Inbox de derechos ARCO+**: formulario embebible (widget JS) que la empresa pone en su web; recibe solicitudes, enruta a un owner interno, cronometra 15 días hábiles, genera plantillas de respuesta.

### 1.2 Integraciones obligatorias
- **OpenAI/Anthropic API** para redactar textos legales personalizados a partir de la entrevista (modelo: Claude 3.5 Sonnet o GPT-4.1 mini). Complejidad: baja. Costo: ~$0.05 por onboarding.
- **Resend** para notificaciones (vencimientos, nuevas solicitudes ARCO+). Baja.
- **Stripe** para cobro mensual USD. Baja.
- **PDF generator**: React-PDF o Puppeteer en Edge Function. Media.
- **NO requiere integración con SPDP, SRI, IESS ni ninguna entidad del Estado** — el producto genera documentos que el cliente gestiona con SPDP directamente. Este es su gran fortaleza técnica.

### 1.3 Bloqueadores técnicos no obvios
- **Legal accuracy**: los textos generados deben estar revisados por un abogado LOPDP antes de vender. Esto es un bloqueador humano, pero no técnico. El cliente debe contratar 2-4 horas de asesoría legal ($150-300) para validar plantillas antes del lanzamiento.
- **Responsabilidad**: si un cliente es multado porque nuestro generador produjo texto incorrecto, ¿quién responde? Necesita ToS claros con disclaimers ("herramienta de apoyo, no sustituye asesoría legal"). No es bloqueador para MVP pero sí para escala.
- **DPO designation**: algunos clientes requieren un DPO nombrado. Esto es un upsell futuro (DPO-as-a-service); para MVP, solo checklist de si aplica.
- **No hay hells técnicos**: es generación de contenido + CRUD + PDFs + dashboard. Stack puro Supabase + React.

### 1.4 Estimación en horas
- Setup + auth + RLS multi-tenant: 6h.
- Modelado datos (activities, privacy_notices, contracts, breaches, arco_requests, clients): 4h.
- Onboarding wizard con entrevista (15-20 pasos, lógica condicional): 10h.
- Generador de Registro de Actividades (prompt engineering + PDF output): 8h.
- Generador de Avisos de Privacidad: 6h.
- Generador de Contratos con Encargados (12 plantillas + variables): 6h.
- Dashboard de compliance con score + vencimientos: 6h.
- Flujo de notificación de brecha (5 pantallas): 6h.
- Widget ARCO+ embebible (JS minificado + backend): 8h.
- Inbox ARCO+ con timer + templates respuesta: 6h.
- Billing + Stripe: 5h.
- Landing + pricing + copy: 6h.
- QA + deploy + monitoring: 5h.
- Buffer 15%: ~12h.
- **Total: ~94h.**

### 1.5 ¿Entra en 12 días?
**Sí, con buffer ajustado.** Es el candidato más técnicamente limpio del shortlist. Toda la complejidad está en el contenido (plantillas legales, taxonomía de tratamientos) no en la infra.

### 1.6 Riesgo de ejecución
**2/5.** Stack conocido, sin integraciones frágiles, sin certificados. El único riesgo es que el alcance del contenido legal se infle (cada PyME quiere "su caso particular"). Mitigable acotando a 3-5 arquetipos (retail, servicios, salud, educación, financiero).

### 1.7 Sugerencia de arquitectura
React + Vite + Tailwind + shadcn/ui al frente. Supabase (Postgres + Auth + Storage + RLS con `tenant_id` en cada tabla) al backend. Edge Functions de Deno para (a) llamar a Anthropic API con prompts estructurados, (b) renderizar PDFs con React-PDF server-side, (c) webhooks de Stripe. Widget ARCO+ como JS estático servido desde Vercel (< 20KB). Cobro USD via Stripe con customer portal. Trade-off: todo el contenido legal vive en plantillas versionadas en el repo (migraciones SQL de seed), lo que facilita auditoría pero obliga a deploy para actualizar una ley — aceptable para MVP, migrar a CMS cuando escale.

### 1.8 Dependencias humanas
- **Abogado LOPDP**: 4-6 horas de revisión de plantillas y disclaimers, pago $200-500. **Este es el único bloqueador humano, y es resoluble antes del día 1 si el cliente lo agenda ya.** No bloquea el lanzamiento si se programa la consulta en paralelo con el desarrollo.
- No requiere convenios con SPDP, abogados aliados ni auditores.

---

## Candidato 2 — Radar anulaciones SRI + ATS-as-a-Service

### 2.1 Scope mínimo vendible
Dos productos en uno, pero el primero es la porción vendible en 12 días:

**Radar de anulaciones** ($15-29/mes por empresa, o $99-199/mes por contador con hasta 20 empresas):
1. Cliente conecta su proveedor de facturación electrónica (Siigo/Contifico, Alegra, Facturero Móvil, Perseo) vía API o CSV upload.
2. Sistema extrae comprobantes emitidos del mes en curso.
3. Dashboard muestra: "Tienes 37 facturas que pueden tener notas de crédito, y hoy es 8 de junio. Te quedan 2 días antes del corte del día 10."
4. Lista detallada con filtros (por cliente, monto, estado) y botón "marcar como anulada" (no ejecuta, solo registra intención).
5. Alertas WhatsApp/email en días 5, 7, 9 del mes con resumen.

**ATS-as-a-Service** (requiere más allá del MVP de 12 días, se deja para v2).

### 2.2 Integraciones obligatorias
- **API de Siigo-Contifico**: existe, documentada parcialmente, requiere cuenta de partner. Complejidad media-alta (obtener acceso puede tomar 1-2 semanas).
- **API de Alegra**: documentada, abierta, relativamente simple. Media.
- **Facturero Móvil / Perseo**: APIs más limitadas o inexistentes. Fallback: CSV upload mensual.
- **SRI WSDL** para validación cruzada (opcional v1, necesario v2): alta complejidad.
- **WhatsApp Business Cloud API**: onboarding Meta 5-10 días hábiles. Plan B: solo email via Resend para MVP.
- **Stripe/PayPhone** para cobro.

### 2.3 Bloqueadores técnicos no obvios
- **Acceso a APIs de Siigo y Alegra**: ambos requieren onboarding partner, que puede tardar 1-3 semanas. **Esto puede bloquear el lanzamiento.** Mitigación: empezar con CSV upload manual (el contador sube el XML/CSV del mes), vender ese MVP, después pedir accesos API en paralelo.
- **Modelo de datos SRI**: cada proveedor exporta en formato ligeramente distinto. Hay que normalizar.
- **ATS real requiere acceso al buzón SRI** del cliente, que implica credenciales SRI en Línea o firma digital delegada. Alto riesgo técnico y legal (el cliente confía su acceso SRI). Se deja fuera del MVP.

### 2.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- Parser de CSV/XML multi-formato (Siigo, Alegra, Facturero, SRI oficial): 10h.
- Conector API Alegra (más simple que Siigo): 6h.
- Dashboard con filtros + listado: 6h.
- Lógica de cálculo de ventana día 10 + score de riesgo: 4h.
- Alertas email (Resend): 3h.
- Alertas WhatsApp (si Meta aprueba en tiempo): 6h (si no, skip).
- Billing + Stripe: 4h.
- Landing + pricing: 5h.
- Onboarding flow: 4h.
- QA + deploy: 4h.
- Buffer 15%: ~8h.
- **Total: ~66h si se usa solo Alegra + CSV upload. ~85h si se añade Siigo API.**

### 2.5 ¿Entra en 12 días?
**Sí, con scope recortado.** Versión "solo Alegra + CSV upload + email" entra fácil en 70h. Versión "Siigo + Alegra + WhatsApp" entra justito en 90h, pero requiere empezar el onboarding con Siigo y Meta el día 1.

### 2.6 Riesgo de ejecución
**3/5.** El riesgo es el onboarding con Siigo (puede tardar más de 12 días) y Meta WhatsApp (5-10 días hábiles). Si se baja a "solo Alegra + CSV + email", baja a 2/5.

### 2.7 Sugerencia de arquitectura
Mismo stack base. Parser de comprobantes en Edge Function (Deno con `xml2js`). Cron job con Supabase Scheduled Triggers que corre cada día a las 9 AM EC y dispara alertas. Customer portal via Stripe. Fallback WhatsApp → email via Resend si Meta no aprueba a tiempo. Trade-off: empezar con CSV upload simplifica brutalmente pero pierde el "auto-sync" que es parte del pitch. Aceptable para MVP si se posiciona como "radar manual de tu Alegra/Siigo" hasta que las APIs estén listas.

### 2.8 Dependencias humanas
- **Siigo partner onboarding**: 1-3 semanas. No bloquea si se arranca con Alegra + CSV.
- **Meta WhatsApp Business**: 5-10 días hábiles. No bloquea si se usa email.
- Contador aliado para validar que el dashboard refleja lo que realmente necesitan: 1-2 horas, fácil de conseguir.

---

## Candidato 3 — Enregla Multi-Sede

### 3.1 Scope mínimo vendible
El cliente **ya tiene Enregla core**. Multi-Sede es extender Enregla para que una cadena de farmacias/restaurantes/retail con 5-500 sedes pueda:

1. **Organigrama de sedes**: matriz de empresa → sedes → permisos, con estado por permiso por sede (vigente, próximo a vencer, vencido, en trámite).
2. **Vista consolidada**: dashboard de la empresa con KPIs (% de sedes compliant, cuántos permisos vencen en los próximos 30 días, cuáles sedes están en rojo).
3. **Vista por sede**: lista de permisos requeridos según actividad + ubicación geográfica (restaurantes en Quito vs en Guayaquil tienen permisos distintos; farmacias tienen ARCSA adicional).
4. **Alertas por sede**: notificaciones por email/WhatsApp a responsables locales y al nivel corporativo.
5. **Carga masiva de documentos**: subir 50 PDFs a la vez, con OCR opcional para extraer fecha de expiración.
6. **Reportes**: exportar a Excel el estado de compliance de toda la cadena para auditoría interna.

Pricing: $49-99/mes por sede + base fee $199/mes. Una cadena de 30 sedes pagaría ~$1,700-3,100/mes.

### 3.2 Integraciones obligatorias
- **Enregla core existente**: reutiliza schema, auth, UI. Complejidad: baja (el cliente conoce su propio código).
- **OCR para fechas de expiración**: OpenAI Vision o Mindee API. Media.
- **Resend + WhatsApp (opcional)** para alertas.
- **Stripe** con metered billing (por sede). Media.
- **NO requiere integraciones con entidades del Estado** — el cliente sube manualmente los PDFs de permisos (como en Enregla core). La automatización de renovaciones queda para una iteración futura.

### 3.3 Bloqueadores técnicos no obvios
- **Refactor de Enregla core**: el schema actual debe soportar "entidad (empresa) → sedes (N) → permisos (M)". Si Enregla actualmente modela solo "empresa → permisos", hay migración de datos pendiente. Complejidad: media.
- **RLS multi-sede**: una persona puede tener acceso a solo algunas sedes. Policies RLS con joins hay que pensar bien.
- **Metered billing por sede**: Stripe soporta metered/tiered pricing, pero el flujo de "añadir sede cobra proratoreado" necesita webhook handlers correctos.
- **Taxonomía de permisos por ciudad + actividad**: hay que cargar una matriz mínima (ej: restaurante + Quito = LUAE + bomberos + ARCSA permiso funcionamiento + patente + uso suelo + turismo si aplica). Esto es trabajo de contenido, no código.

### 3.4 Estimación en horas
- Migración schema Enregla → multi-sede: 8h.
- RLS + políticas + roles por sede: 6h.
- UI matriz de sedes/permisos: 10h.
- Dashboard consolidado: 6h.
- Vista por sede con checklist: 6h.
- Alertas multinivel (local + corporativo): 5h.
- Carga masiva de documentos + OCR: 8h.
- Reportes Excel export: 4h.
- Metered billing Stripe: 6h.
- Taxonomía mínima (5 ciudades × 5 actividades): 6h de contenido curado.
- Landing + pricing cadenas: 5h.
- QA + deploy: 4h.
- Buffer 15%: ~11h.
- **Total: ~85h.**

### 3.5 ¿Entra en 12 días?
**Sí, cómodo.** Es una extensión sobre código existente. El cliente tiene ventaja absoluta: conoce Enregla, no parte de cero. Esta es la opción de mínimo riesgo.

### 3.6 Riesgo de ejecución
**2/5.** El único riesgo real es el ciclo de ventas B2B con cadenas (puede tardar más en conseguir el primer cliente que en construir el producto). Pero eso es riesgo comercial, no técnico.

### 3.7 Sugerencia de arquitectura
Extensión del repo de Enregla existente. Nuevas tablas: `locations`, `location_permits`, `location_permit_documents`, con FK a `companies`. RLS en `locations` y cascada a `location_permits`. UI con nested React Router: `/companies/:id/locations/:locId/permits`. OCR vía OpenAI Vision (modelo gpt-4.1-mini con visión) en Edge Function al momento de upload. Stripe metered billing con `subscription_items` por sede, webhook `customer.subscription.updated` que refleja cambios. Trade-off: el OCR tiene ~85% accuracy en fechas de PDFs ecuatorianos (papel escaneado, sellos, etc); hay que dejar campo editable manual como fallback.

### 3.8 Dependencias humanas
- **1-2 cadenas piloto** para validar taxonomía de permisos antes de cerrar el producto. Ya hay warm leads potenciales si el cliente ya vende Enregla core.
- No requiere abogados, gobierno ni convenios.

---

## Candidato 4 — IESS Auto-Aviso

### 4.1 Scope mínimo vendible
Contadores y RRHH pagan $15-29/mes (o $99-199/mes por cuenta multi-empresa) para:

1. Ingresar al sistema los datos del empleado nuevo (o existente que sale).
2. El sistema genera el aviso de entrada/salida con toda la data estructurada (cédula, RUC empleador, sectorial, sueldo, fecha).
3. **Un bot headless (Playwright/Puppeteer en servidor) ejecuta el aviso en el portal del IESS** usando el certificado digital del usuario (el cliente sube su P12 encriptado).
4. Entrega PDF comprobante firmado + hash + guardado en historial.
5. Dashboard de avisos pendientes, hechos, fallidos.
6. Alertas cuando se acerca el vencimiento del aviso (antes del primer día laboral, bajo riesgo de multa).

### 4.2 Integraciones obligatorias
- **Portal IESS (iess.gob.ec)**: sin API. Requiere Playwright/Puppeteer + login con certificado digital + navegación con captcha + extracción de confirmación. **Esto es RPA puro y frágil**.
- **Firma digital P12**: el cliente debe subir su certificado, cifrado at-rest. El bot lo usa para autenticarse en IESS.
- **Sanitización y cifrado del P12**: AES-256 con clave derivada del password del cliente. Los P12 NO se pueden almacenar en claro jamás.
- **Stripe** para cobro.
- **Monitoreo anti-cambios del portal IESS**: el IESS cambia layouts cada 2-4 meses; el scraper se rompe.

### 4.3 Bloqueadores técnicos no obvios
- **Captcha del IESS**: actualmente el portal empleador tiene captcha reCAPTCHA v2 en algunos flujos. Resolver con 2Captcha o similar ($0.001-0.003 por captcha) o pedir al usuario que lo resuelva manualmente en tiempo real (UX pésimo).
- **Sesión del IESS**: requiere certificado digital en formato P12 de uno de los 9 CAs autorizados. Si el cliente no tiene uno, no puede usar el producto → bloqueador de onboarding.
- **Legalidad del acceso automatizado**: el reglamento del IESS no prohíbe explícitamente RPA, pero tampoco lo autoriza. Riesgo bajo-medio de que el IESS revoque accesos si detecta patrones de bot. No hay caso público de acción legal por este tipo de uso, pero es zona gris.
- **Responsabilidad ante error**: si el bot falla y el empleado no queda registrado en IESS, el empleador paga multa (1 SBU ~$460). ¿Quién responde? ToS debe ser explícito.
- **Rotación de CAPTCHA + MFA**: el IESS puede introducir MFA vía SMS; si lo hace, el producto se rompe hasta que el cliente meta el código manualmente.
- **Hosting geográfico**: el portal IESS puede geo-bloquear IPs no ecuatorianas. Hay que correr el bot desde VPS EC o usar proxy residencial EC. Costo: $20-50/mes.

### 4.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- Modelo datos (employees, notices, certificates): 4h.
- Upload P12 cifrado + flujo de unlock: 6h.
- Formulario aviso entrada + aviso salida: 6h.
- Playwright automation script (login + nav + submit + download confirmation): 20h.
- Manejo de errores + retry + logging: 8h.
- Dashboard y historial: 5h.
- Alertas (email + WhatsApp opcional): 4h.
- Monitoreo de cambios portal IESS (screenshot diff + alertas internas): 4h.
- Billing Stripe: 4h.
- Hosting bot en VPS EC + proxy: 4h.
- Landing + copy: 4h.
- QA exhaustivo (cada error puede costar al cliente): 8h.
- Buffer 20% (riesgo alto): ~14h.
- **Total: ~97h.**

### 4.5 ¿Entra en 12 días?
**Parcial.** El MVP funciona pero es frágil. Las 97h están al borde del presupuesto. Cualquier cambio en el portal IESS durante el desarrollo puede sumar 8-16h de debugging. Alto riesgo de correr fuera de tiempo.

### 4.6 Riesgo de ejecución
**4/5.** Por la fragilidad del scraping + certificados + captcha + legalidad zona gris. Si el portal IESS cambia el layout durante desarrollo, puede romper el MVP el día 11. Riesgo operativo post-lanzamiento también alto.

### 4.7 Sugerencia de arquitectura
Frontend igual stack base. Backend dividido: (a) Supabase Edge Functions para API y cifrado de P12; (b) **VPS separado en EC** (Digital Ocean Quito o AWS SA-East-1 con proxy residencial) corriendo worker de Playwright que toma jobs de una queue (Supabase realtime channel o Upstash Redis). El worker descifra el P12 en memoria, lo usa para login IESS, ejecuta la tarea, devuelve resultado, zero persist. Captcha via 2Captcha API. Trade-off: arquitectura split complica deployment y observability, pero es necesaria por IP geográfica + aislamiento de secretos.

### 4.8 Dependencias humanas
- **Contador aliado** para validar flujo y hacer los primeros avisos de prueba. Fácil.
- **No requiere convenios con IESS** (porque es RPA con credenciales del cliente).
- **Abogado para ToS sobre responsabilidad**: 2-3h, $150-300.

---

## Candidato 5 — Facturador RIMPE móvil

### 5.1 Scope mínimo vendible
Vendedor de Facebook/Instagram/TikTok/mercado paga $5-10/mes para:

1. **Login con Google o cédula + OTP**.
2. **Crear factura en 3 pasos desde el celular**: seleccionar producto/servicio (catálogo propio previo), llenar datos del cliente (buscar RUC/cédula con autocompletado), confirmar monto.
3. **Emisión automática vía WSDL SRI** (recepción + autorización) con firma XAdES-BES.
4. **Envío al cliente por WhatsApp/email** con PDF adjunto.
5. **Dashboard simple** de facturas emitidas del mes + monto total + estado (autorizada/rechazada).
6. **Catálogo simple** de 10-50 productos/servicios.

Este producto **compite directamente con Facturero Móvil, Perseo, Contifico Pocket**.

### 5.2 Integraciones obligatorias
- **SRI WSDL Recepción** y **SRI WSDL Autorización**: SOAP XML, con envío en base64 del XML firmado. Alta complejidad.
- **Firma XAdES-BES con certificado P12**: cada cliente sube su firma electrónica (o se hace flow para obtenerla). Alta complejidad.
- **Consulta RUC** (para autocompletar datos del cliente): scraping SRI en línea o dataset Catastro RUC (público, CSV mensual). Media.
- **WhatsApp Business Cloud API** (Meta) o link directo wa.me para enviar PDF.
- **Stripe/PayPhone** para cobro de suscripción.

### 5.3 Bloqueadores técnicos no obvios
- **La firma XAdES-BES es infierno**: no hay librería JS/TS mantenida que firme XAdES-BES correctamente contra el XSD del SRI (XSD 2.32 nov 2025). Hay que o (a) portar librería Java (`MiFirma`) a Deno/Node o (b) usar un microservicio Java/Python corriendo paralelo. Esto solo puede tomar 15-30 horas de desarrollo.
- **Certificado digital del cliente**: requiere que el cliente tenga P12 activo ($20-65/año). Muchos microempresarios RIMPE no tienen. Bloqueador de onboarding.
- **Regulación SRI NAC-DGERCGC25-00000017**: cambió reglas de anulación, notas de crédito. El producto debe cumplir el XSD 2.32 exacto.
- **Consulta RUC**: scraping SRI en línea tiene rate limits agresivos. Dataset Catastro RUC es mensual — no tiene RUCs creados en las últimas 4 semanas. Mitigación: dataset + fallback scraping con cache.
- **Facturero Móvil ya existe y cobra $5/mes**: competencia directa. El moat tiene que ser UX superior + onboarding en <5 min + WhatsApp-first. Todo eso se construye pero no es defensible.
- **SRI puede tardar hasta 72h en autorizar ambiente de producción**: pero ambiente de pruebas es inmediato. MVP usando ambiente pruebas + autorización producción post-lanzamiento.

### 5.4 Estimación en horas
- Setup + auth (cédula + OTP via Twilio o Supabase SMS): 8h.
- Upload P12 + unlock + almacenamiento cifrado: 6h.
- Catálogo de productos (CRUD simple): 4h.
- Consulta RUC (dataset import + API wrapper): 6h.
- Generación XML factura según XSD 2.32: 10h.
- Firma XAdES-BES (la bestia): 25h. Probablemente con microservicio Python.
- Envío WSDL Recepción + polling Autorización: 8h.
- Manejo de errores SRI (códigos de rechazo, reintentos): 6h.
- UI móvil wizard 3 pasos: 8h.
- Dashboard + historial: 5h.
- Envío PDF por WhatsApp link o email: 4h.
- Billing Stripe/PayPhone: 5h.
- Landing: 5h.
- QA exhaustivo con facturas reales ambiente pruebas: 10h.
- Buffer 20%: ~22h.
- **Total: ~132h.**

### 5.5 ¿Entra en 12 días?
**No.** La firma XAdES-BES sola puede consumir 25-40h, y es un punto único de falla. Más la competencia directa de Facturero Móvil haciéndolo barato, el ROI no justifica el esfuerzo.

### 5.6 Riesgo de ejecución
**4/5.** El riesgo de fracasar en la firma XAdES-BES o en la autorización SRI es alto. Y aunque se logre, el producto compite en commodity.

### 5.7 Sugerencia de arquitectura
Si se fuerza: React PWA con Capacitor para empaquetar como APK/IPA. Backend Supabase + microservicio Python en Railway (con `signxml` o `xmlsec`) para la firma. Queue Supabase realtime para enviar a SRI. Mejor: **no construir esto como standalone, sino como upsell de alguien que ya emita factura electrónica** (ej: integración con Facturero Móvil vía partnership en vez de reemplazarlo).

### 5.8 Dependencias humanas
- **CA aliada** para conseguir P12 barato/embebido en onboarding. Posible con Uanataca o Security Data (API remota disponible).
- **Contador aliado** para validar XML generado vs esquema SRI.

---

## Candidato 6 — Shopify/Tiendanube → SRI sync

### 6.1 Scope mínimo vendible
Dueño de tienda Shopify o Tiendanube en EC paga $29-79/mes por:

1. **Instalación desde Shopify App Store** (o Tiendanube Apps) en 1 clic.
2. **Configuración inicial**: conectar su cuenta de Siigo-Contifico o Alegra (API key), mapear productos → códigos contables, setear defaults (vendedor, sucursal, forma de pago).
3. **Sync automático**: cada venta nueva en Shopify se convierte en una factura o nota de venta en Siigo/Alegra vía API, con el cliente correcto (buscado por RUC/cédula o consumidor final).
4. **Dashboard**: ventas sincronizadas, errores, mapeos pendientes.
5. **Re-sync manual** de órdenes individuales.
6. **Alertas** cuando falla sync (cliente sin RUC válido, producto sin código contable, etc).

### 6.2 Integraciones obligatorias
- **Shopify API** (OAuth + webhooks de `orders/create` y `orders/updated`): documentada, madura. Media complejidad (OAuth flow Shopify app).
- **Tiendanube API**: documentada, madura (LATAM-first). Media.
- **Siigo-Contifico API** o **Alegra API**: documentadas. Media.
- **Stripe** para cobro.

### 6.3 Bloqueadores técnicos no obvios
- **Submission a Shopify App Store**: review proceso 5-15 días, requiere listing bonito, screenshots, políticas de privacidad, billing API integrado con Shopify (NO Stripe directo). **Esto es un bloqueador de tiempo**. Para MVP se puede vender como "custom integration" fuera del App Store (el cliente instala con un link privado).
- **Tiendanube también tiene app store con review**: 7-14 días.
- **Variedades de producto**: Shopify permite variantes (talla, color) con SKUs individuales; Siigo-Contifico requiere mapear cada variante a un código contable. Hay que construir UI de mapeo.
- **Clientes sin RUC**: 90% de órdenes Shopify en EC son consumidor final. La factura tiene que ir con RUC 9999999999001 (consumidor final) — Siigo lo soporta pero hay que configurarlo.
- **Impuestos**: Shopify cobra IVA con reglas propias; Siigo calcula IVA según matriz SRI. Reconciliación puede tener diferencias de centavos.
- **Reembolsos**: Shopify emite refund, hay que generar nota de crédito en Siigo con link al comprobante original.
- **API rate limits**: Shopify tiene 2 requests/sec por tienda; Siigo tiene límites. Hay que implementar retries con backoff.

### 6.4 Estimación en horas
- Setup + auth multi-tenant: 6h.
- Shopify OAuth app + webhook receiver: 8h.
- Tiendanube OAuth app + webhook: 6h.
- Siigo API wrapper (clientes, productos, facturas): 10h.
- Alegra API wrapper: 6h.
- UI mapeo de productos (Shopify SKU → Siigo código): 8h.
- UI mapeo de clientes (consumidor final, etc): 5h.
- Lógica sync order → factura (con retries, errores): 12h.
- Dashboard de ventas sincronizadas + errores: 6h.
- Re-sync manual + replay: 4h.
- Alertas email: 3h.
- Billing Stripe: 5h.
- Landing: 5h.
- QA con 3-5 tiendas de prueba: 8h.
- Buffer 15%: ~13h.
- **Total: ~105h.**

### 6.5 ¿Entra en 12 días?
**Parcial.** La versión "solo Shopify + solo Siigo + venta privada sin App Store" entra en 75-85h. La versión completa (Shopify + Tiendanube + Siigo + Alegra + App Store listing) NO entra, requiere 110-130h + bloqueos de review de 1-2 semanas.

### 6.6 Riesgo de ejecución
**3/5.** Las integraciones son maduras pero la superficie es amplia. El riesgo es querer cubrir todos los flujos (reembolsos, variantes, impuestos) y quedarse corto.

### 6.7 Sugerencia de arquitectura
Supabase + Edge Functions para receptores de webhooks Shopify/Tiendanube (con verificación de firma HMAC). Queue Supabase realtime para retry de órdenes fallidas. UI React para config inicial + dashboard. Trade-off: para MVP vender "fuera del App Store" (instalación con link privado y API key Shopify) mientras el App Store listing se tramita en paralelo. Esto permite facturar desde día 1.

### 6.8 Dependencias humanas
- **Acceso Shopify Partners**: gratis y automático, <1 día.
- **Acceso Tiendanube Partner**: gratis, 1-3 días.
- **Cuenta Siigo Partner**: 1-2 semanas (bloqueador). Mitigación: usar API genérica con API key del cliente sin ser partner formal, acotando features.

---

## Candidato 7 — Dashboard obligaciones PyME EC

### 7.1 Scope mínimo vendible
Dueño de PyME paga $15-29/mes (o contador $99-199/mes multi-cliente) por un panel único que muestra:

1. **Calendario fiscal-laboral**: vencimientos IVA mensual/semestral, IR anual, ATS, REOC, IESS aportes, IESS planillas, XIII/XIV/utilidades, Supercias (balance anual), LOPDP (aniversario registro), ARCSA si aplica, patente municipal, permisos.
2. **Semáforo**: verde/amarillo/rojo por obligación.
3. **Inputs manuales** del usuario: RUC, régimen (RIMPE Popular/Emprendedor/General), sector, número empleados, ubicación, si es agente de retención. El sistema calcula qué obligaciones aplican.
4. **Alertas** email/WhatsApp 7 días antes de cada vencimiento.
5. **Base de conocimiento**: cada obligación linkea a un artículo corto explicando qué es, cómo se cumple, qué pasa si no se cumple.

### 7.2 Integraciones obligatorias
- **Resend** para email. Baja.
- **WhatsApp Business Cloud API** opcional.
- **Stripe** para cobro.
- **OpenAI** opcional para generar artículos de KB (contenido, no runtime).
- **NO requiere integraciones con el Estado**: el producto es un calendario inteligente + CMS.

### 7.3 Bloqueadores técnicos no obvios
- **Ninguno técnico significativo**. Todo es CRUD + cron + contenido.
- **Contenido**: hay que armar la taxonomía de 40-60 obligaciones con reglas (aplicabilidad por régimen/sector/tamaño/ciudad). Es trabajo de investigación (ver iter-02, 03) y curación, no código. Puede consumir 15-25h si se hace exhaustivo.
- **Actualización regulatoria**: las reglas cambian (ej: NAC-DGERCGC25-00000017 modificó fechas). El contenido debe ser mantenible. Plan: tabla en Supabase con versionado, UI admin para editar.

### 7.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- Modelo datos (obligations, rules, user_companies, due_dates): 5h.
- Onboarding wizard (RUC, régimen, sector, etc): 6h.
- Calendario UI con filtros + semáforo: 8h.
- Motor de reglas (qué obligación aplica a qué empresa según perfil): 8h.
- Base de conocimiento (30-40 artículos, prompt-asistidos + revisión manual): 15h.
- Alertas email (cron daily): 4h.
- Alertas WhatsApp (opcional): 4h.
- Billing Stripe: 4h.
- Landing + copy: 5h.
- QA: 4h.
- Buffer 15%: ~10h.
- **Total: ~79h.**

### 7.5 ¿Entra en 12 días?
**Sí, con margen.** Es pure code + contenido. Sin bloqueos externos.

### 7.6 Riesgo de ejecución
**2/5.** El único riesgo es que el contenido regulatorio se infle (cada sector quiere su caso particular). Mitigable acotando a 3 regímenes × 3 sectores al inicio.

### 7.7 Sugerencia de arquitectura
Supabase + React stock. Contenido en tabla `obligations` con campos `title`, `description_md`, `applicability_rules` (JSONB con reglas sobre régimen/sector/etc). Motor de reglas en Edge Function que corre al onboarding + daily. Alertas via cron Supabase Scheduled Function. KB renderizada con MDX o markdown-it. Trade-off: las reglas en JSONB funcionan para 50-100 obligaciones pero se vuelve difícil de auditar a los 500; migrar a engine DSL cuando escale.

### 7.8 Dependencias humanas
- **Contador aliado** para revisar que la taxonomía sea correcta: 3-5 horas, $100-200.
- No requiere Estado ni convenios.

---

## Candidato 8 — ARCSA farmacias

### 8.1 Scope mínimo vendible
Farmacia paga $29-59/mes por local para:

1. **Ingreso diario de movimientos** de estupefacientes/psicotrópicos (compras, ventas, ajustes) con scan de código de barras.
2. **Cálculo automático del reporte mensual** formato ARCSA (Resolución ARCSA-DE-2025-001-DASP).
3. **Exportación en PDF/Excel** con el formato exacto que ARCSA exige, listo para subir al portal.
4. **Alertas de vencimiento de registro sanitario** de productos (5 años de vigencia).
5. **Dashboard de inventario y alertas de stock mínimo**.
6. **Historial auditable** de todos los movimientos.

### 8.2 Integraciones obligatorias
- **Stripe** para cobro.
- **Resend** email.
- **Nada técnicamente complejo**: no hay API ARCSA para subir el reporte (se sube manualmente al portal). El producto solo genera el archivo en el formato correcto.

### 8.3 Bloqueadores técnicos no obvios
- **Formato exacto ARCSA**: el formato del reporte mensual está definido en un manual oficial pero tiene ambigüedades. Hay que validar con una farmacia piloto o con un químico farmacéutico consultor.
- **Taxonomía de productos controlados**: lista oficial de ~500-1000 sustancias. Hay que cargarla en la base.
- **Integración con POS existente de la farmacia**: ideal pero no requerido para MVP. V1 el farmacéutico digita movimientos (o importa CSV).
- **LOPDP intersección**: datos de pacientes que compran con receta. Hay que tratar como dato sensible. Cuidar RLS y retención.

### 8.4 Estimación en horas
- Setup + auth + multi-local: 6h.
- Modelo datos (products, movements, prescriptions, reports): 6h.
- Carga taxonomía productos controlados (semilla): 4h.
- UI ingreso movimientos (form + barcode scan opcional vía cámara web): 10h.
- Generador de reporte mensual PDF + Excel: 10h.
- Dashboard inventario + alertas stock + vencimientos registro: 8h.
- Historial auditable: 4h.
- Billing Stripe: 4h.
- Landing + copy vertical farmacia: 5h.
- QA con farmacia piloto: 8h.
- Buffer 15%: ~11h.
- **Total: ~76h.**

### 8.5 ¿Entra en 12 días?
**Sí.** Pure code + contenido + validación con un químico farmacéutico.

### 8.6 Riesgo de ejecución
**2-3/5.** Riesgo técnico bajo. Riesgo de contenido: el formato exacto del reporte ARCSA requiere validación con una farmacia piloto, puede tomar 2-3 iteraciones. Mitigable arrancando la validación el día 1.

### 8.7 Sugerencia de arquitectura
Stack base. Supabase tabla `controlled_substances` (semilla con lista oficial). `movements` con FK a producto + tipo (entrada/salida/ajuste) + cantidad + fecha + receta asociada. Edge Function que genera el reporte al cierre del mes. PDF con React-PDF, Excel con `exceljs`. Barcode scan opcional con `@zxing/browser`. Trade-off: sin POS integration, el onboarding requiere migración histórica del inventario (CSV upload) — no es friccionless, pero farmacias están acostumbradas.

### 8.8 Dependencias humanas
- **Farmacia piloto** para validar formato reporte + flujo ingreso. Crítico, conseguir día 1.
- **Químico farmacéutico consultor** (2-4h): validar taxonomía + reporte.
- No requiere ARCSA directamente.

---

## Candidato 9 — Ecuador Inc. (Stripe Atlas EC)

### 9.1 Scope mínimo vendible
Emprendedor paga $399-699 one-time + $49-99/mes para:

1. **Wizard de constitución** (socios, capital, objeto social, nombre reservado, dirección, representante legal).
2. **Generación automática de estatutos** SAS (plantilla estándar adaptable).
3. **Reserva de nombre en Supercias** (portal oficial) — asistida o manual.
4. **Firma electrónica de los socios** (integración con Uanataca o ANF para firmas remotas).
5. **Presentación en Supercias**: el cliente sube la documentación firmada al portal oficial (el SaaS no ejecuta — asiste).
6. **Obtención de RUC post-constitución**: guía paso a paso.
7. **Cuenta bancaria**: acuerdo con Banco Pichincha/Guayaquil/Produbanco para referidos (comisión por cliente nuevo).
8. **Firma electrónica personal post-constitución**: upsell con Uanataca.
9. **Onboarding a Enregla/Facturación/LOPDP**: upsell.

### 9.2 Integraciones obligatorias
- **Supercias portal**: sin API, scraping opcional o flujo asistido manual. Alta fricción.
- **Uanataca/ANF AC API**: firma remota. Media-alta.
- **Stripe** para cobro one-time + suscripción.
- **Banco Pichincha referral**: convenio comercial (sin API).
- **Notarías**: necesario para cierto tipo de actas. Sin API.

### 9.3 Bloqueadores técnicos no obvios
- **Supercias portal no tiene API**: el SaaS puede asistir pero no automatizar la radicación. Esto hace que el flujo tenga gaps humanos (socios firman, socio principal sube al portal, Supercias revisa en 5-15 días, el cliente responde observaciones).
- **Plazo real de constitución**: 5-15 días hábiles. El producto no puede prometer "72 horas" realmente; prometerlo es fraude.
- **Convenio bancario**: sin convenio con bancos, el cliente tiene que ir presencial a abrir cuenta. Los bancos EC no permiten apertura 100% digital. Esto rompe la promesa "Stripe Atlas".
- **Responsabilidad legal**: un estatuto mal redactado puede causar nulidad. Requiere abogado que revise plantillas.
- **Consulta RUC disponibilidad nombre**: via Supercias (scraping).
- **Notarización de firmas**: para ciertos pasos (aumento capital, reformas futuras) se requiere notaría presencial. No digitalizable.

### 9.4 Estimación en horas
- Setup + auth + wizard state machine: 8h.
- Wizard constitución (15+ pantallas): 15h.
- Generador estatutos plantilla SAS + variables: 10h.
- Integración firma Uanataca/ANF: 15h.
- Scraping Supercias para reserva nombre + consulta: 10h.
- Tracker estado de trámite (manual updates por operador humano): 6h.
- Billing Stripe one-time + suscripción: 6h.
- Landing larga + copy + FAQ: 8h.
- QA con 1-2 constituciones reales: 12h (incluye horas de espera Supercias).
- Buffer 20%: ~18h.
- **Total: ~108h.**

### 9.5 ¿Entra en 12 días?
**Parcial.** La parte software entra (~70-80h), pero el producto requiere operaciones humanas (gestor que atiende cada constitución). Sin convenio bancario, el MVP vende una "asistencia a constitución" más que un "Stripe Atlas". Vendible pero no glamoroso.

### 9.6 Riesgo de ejecución
**4/5.** Múltiples bloqueadores humanos (abogado para estatutos, banco para convenio, notaría para firmas). Alto riesgo operativo (si una constitución falla, el cliente pagó $399 y culpa al SaaS). Zona gris legal: ¿es consultoría jurídica sin licencia? Puede requerir un abogado socio oficial.

### 9.7 Sugerencia de arquitectura
Supabase + React wizard. Integración firma con Uanataca API. Estados manejados con máquina de estados (XState) porque hay flujos largos con estados humanos. Trade-off: **este producto es SaaS + BPO** (como C.1 de iter-03). Margen más bajo que SaaS puro. El primer cliente requiere atención manual intensa.

### 9.8 Dependencias humanas
- **Abogado socio**: valida estatutos, firma el servicio jurídico. **Bloqueador de lanzamiento**. Sin esto, el producto puede ser ilegal (ejercicio de la abogacía sin licencia).
- **Banco aliado**: opcional pero debilita el pitch sin él.
- **Notaría aliada**: para notarización de actas. Opcional v1.
- **Operador humano**: alguien que tracke cada trámite Supercias, responda observaciones. El cliente mismo puede hacerlo al principio, pero no escala.

---

## Candidato 10 — Third-party risk UAFE

### 10.1 Scope mínimo vendible
Empresa mediana/grande (sujeto obligado UAFE: financieras, cooperativas, inmobiliarias, notarios, constructoras) paga $299-999/mes para:

1. **Cargar lista de proveedores/clientes** (CSV con RUC).
2. **Verificación inicial**: para cada RUC, el sistema consulta Supercias (estado activo, representante legal), SRI (contribuyente activo/pasivo), IESS (sí/no debe aportes, scraping), Registro Deudores Alimentos (RDEP), Listas PEP/OFAC, Superintendencia Bancos (sanciones).
3. **Monitoreo continuo**: re-consulta mensual o semanal, alerta ante cambios.
4. **Risk score** por proveedor/cliente + razones.
5. **Dashboard** con heatmap, alertas, exportable para auditoría.
6. **Reporte de cumplimiento UAFE** exportable.

### 10.2 Integraciones obligatorias
- **Supercias**: scraping HTML. Media-alta fragilidad.
- **SRI**: scraping consulta RUC o dataset Catastro (mensual). Media.
- **IESS**: scraping (sin API, requiere firma del cliente o acceso genérico). Alta.
- **RDEP**: portal Función Judicial, consulta por cédula. Scraping.
- **Listas PEP/OFAC**: datasets públicos descargables, actualizar mensual. Baja.
- **Superintendencia Bancos**: consultas públicas, scraping.
- **Stripe** para cobro.

### 10.3 Bloqueadores técnicos no obvios
- **Múltiples scrapers frágiles**: Supercias, IESS, RDEP, Superbancos, todos sin API. Cada uno puede cambiar layout. Mantener 5+ scrapers es operacionalmente costoso.
- **Rate limits no documentados**: cada portal puede bloquear IPs. Requiere pool de proxies.
- **Legalidad del scraping IESS sin consentimiento del titular**: consulta de información de un tercero sin su consentimiento puede violar LOPDP. **Esto es un blocker legal real.** Los buros de crédito EC (Equifax) tienen convenio/licencia; un SaaS sin licencia opera en zona gris.
- **Dataset OFAC/ONU**: disponibles gratis, actualizables.
- **Nombre del producto**: llamar "UAFE" puede generar confusión regulatoria (UAFE es la autoridad, no los sujetos obligados). Asesoría de marketing.

### 10.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- CSV upload + parser RUC: 4h.
- Scraper Supercias (consulta compañía): 10h.
- Scraper SRI (estado RUC): 8h.
- Scraper IESS: 14h (complejo).
- Scraper RDEP: 8h.
- Import listas PEP/OFAC: 6h.
- Scoring engine (reglas): 6h.
- Dashboard + heatmap: 8h.
- Alertas cambios: 4h.
- Reporte cumplimiento exportable: 5h.
- Cron diario/semanal: 4h.
- Billing Stripe: 4h.
- Landing + copy enterprise: 6h.
- QA: 8h.
- Buffer 20%: ~20h.
- **Total: ~121h.**

### 10.5 ¿Entra en 12 días?
**No.** La suma de 5 scrapers + legalidad zona gris + ciclo de ventas B2B enterprise no cierra en 12 días. Versión "solo Supercias + SRI + OFAC" podría entrar en 70-80h, pero pierde la mitad del valor.

### 10.6 Riesgo de ejecución
**4-5/5.** Múltiples scrapers frágiles + riesgo LOPDP (consulta sin consentimiento de terceros) + ciclo de ventas largo. Alta probabilidad de que al día 12 el producto no esté vendible.

### 10.7 Sugerencia de arquitectura
Si se ejecuta: Supabase + cluster de workers Playwright en VPS con proxies residenciales. Queue de consultas priorizada (alertas primero, monitoreo recurrente después). Alertas por webhook/email. Trade-off: arquitectura compleja para un producto que necesita iteración con clientes enterprise reales.

### 10.8 Dependencias humanas
- **Abogado LOPDP + penalista**: validar legalidad del scraping de datos de terceros sin consentimiento. **Blocker de lanzamiento.**
- **Primer cliente UAFE obligado**: requiere venta consultiva, 3-8 semanas típicamente.
- **Convenio con buro de crédito**: opcional pero recomendado para mitigar riesgo legal.

---

## Candidato 11 — Inbound email API (patrón Resend)

### 11.1 Scope mínimo vendible
Developer paga $29-299/mes por:

1. **Crear dirección de email inbound** (`user+tag@mail.tuproducto.dev`).
2. **Configuración DNS** (MX, SPF, DKIM): onboarding guiado.
3. **Recibir email → parsear → entregar vía webhook** al endpoint del cliente.
4. **Estructuración automática**: from, to, cc, subject, body HTML/text, attachments (almacenados en S3/Supabase Storage y linkeados).
5. **Anti-spam**: integración SpamAssassin o similar.
6. **Logs y replay**: ver todos los emails recibidos, replay del webhook si falla, filtros por dirección.
7. **Rutas**: reglas "si email llega a soporte@, POST a /api/support; si llega a sales@, POST a /api/sales".
8. **SDKs**: TypeScript, Python, Ruby.

### 11.2 Integraciones obligatorias
- **MTA** (Mail Transfer Agent): Postfix, Haraka, o servicio como Cloudflare Email Workers, AWS SES inbound, Mailgun Routes.
- **Storage**: Supabase Storage o S3.
- **Stripe** para cobro.
- **Webhooks outbound** con retry/backoff.

### 11.3 Bloqueadores técnicos no obvios
- **Montar MTA propio**: Postfix + dovecot + anti-spam es 2-5 días de DevOps. Alternativa: AWS SES inbound o Mailgun Routes ($0.10-0.85 por mil emails) con forward a webhook propio. Mucho más rápido.
- **Reputación de IP de envío**: no aplica tanto aquí porque es inbound. Pero el dominio de envío sí.
- **DNS onboarding**: cada cliente tiene que agregar MX records al dominio. UX delicada.
- **Dirección de email dedicada por cliente vs subdomain delegation**: decisión de arquitectura.
- **Competencia**: Postmark Inbound, Mailgun Routes, Resend no tiene inbound aún (oportunidad), CloudMailin, SendGrid Inbound Parse. Espacio no saturado pero tampoco vacío.
- **Idempotency de webhooks**: crítica, el cliente no quiere procesar el mismo email 2 veces.
- **Attachments**: tamaño, encoding (base64), MIME types.

### 11.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- DNS onboarding wizard + verificación MX: 6h.
- AWS SES inbound config (o Cloudflare Email Workers): 8h.
- Parser email → JSON estructurado: 8h.
- Almacenamiento attachments: 4h.
- Webhook dispatcher con retry exponencial + DLQ: 10h.
- Motor de rutas (reglas if-then): 6h.
- UI logs + replay + filtros: 10h.
- SDKs TS/Python/Ruby (wrappers simples): 6h.
- Docs developer-first (Mintlify o en-repo): 8h.
- Billing Stripe: 4h.
- Landing developer-grade: 8h.
- QA: 6h.
- Buffer 15%: ~12h.
- **Total: ~102h.**

### 11.5 ¿Entra en 12 días?
**Parcial.** El producto entra pero los docs developer-grade (crítico para el patrón Resend) pueden consumir más tiempo del presupuestado. Versión minimalista (solo docs generados, no curados) entra en 90h.

### 11.6 Riesgo de ejecución
**3/5.** Técnicamente factible, pero la **distribución es el real blocker**. Competir con Resend (si lanzan inbound) o Postmark requiere mucho más que 12 días de marketing. El producto puede existir pero no vender.

### 11.7 Sugerencia de arquitectura
Cloudflare Email Workers para ingesta (muy simple, maneja DNS MX por ti, lambda-like). Parser en el Worker que llama a Supabase para persistir + Resend/webhook dispatcher. Supabase para tenants + rutas + logs. UI React. Docs en Fumadocs o MDX en el mismo repo. Trade-off: Cloudflare Email Workers limita control fino pero ahorra días vs montar MTA propio. Para MVP es la mejor relación costo/velocidad.

### 11.8 Dependencias humanas
- Ninguna. Es pure code + distribución.
- El único lift es conseguir 5-10 design partners tipo YC/indie hackers que validen la API antes del lanzamiento público.

---

## Candidato 12 — Property management LATAM

### 12.1 Scope mínimo vendible
Administrador de conjunto residencial en EC/Colombia/México paga $49-149/mes por conjunto (mínimo 20 unidades) para:

1. **Onboarding**: crear conjunto, cargar lista de unidades (apto, propietario, cédula, email/WhatsApp).
2. **Cobro de alícuotas**: calendarizado, recordatorios automáticos WhatsApp/email con link de pago (PayPhone, DeUna, PSE Colombia, SPEI México).
3. **Dashboard de morosidad**: quién debe, cuánto, desde cuándo.
4. **Facturación electrónica por alícuota** (vs SRI EC, DIAN Colombia, SAT México — solo uno al inicio).
5. **Reserva de áreas comunes**: calendario para BBQ, salón.
6. **Visitas**: registro simple (sin hardware).
7. **Informe mensual** al consejo/junta: PDF automático con ingresos, morosidad, reserva y gasto.
8. **Canal WhatsApp bot** para propietarios (ver mi estado, pagar, reservar) — opcional v1.

### 12.2 Integraciones obligatorias
- **PayPhone/DeUna (EC)** o equivalente por país. Media.
- **Facturación electrónica del país**: si se hace EC = SRI WSDL (ver candidato 5, complejidad alta). Colombia DIAN API. México SAT CFDI. **Elegir solo un país para MVP**.
- **WhatsApp Business Cloud API**: 5-10 días onboarding. Media-alta.
- **Stripe** o Kushki para cobro del SaaS.

### 12.3 Bloqueadores técnicos no obvios
- **Multi-país desde día 1 es suicidio**. Cada país tiene su factura electrónica. Elegir solo EC o solo Colombia para MVP.
- **Facturación electrónica propia** (ver candidato 5): 20-40h para SRI con XAdES-BES.
- **WhatsApp onboarding Meta**: 5-10 días hábiles.
- **Competidores locales en EC**: Edifito, TuQuotaAdmin, ISAC, ConjuntoExpress — ya tienen 5-10 años en el mercado. El moat tiene que ser UX + WhatsApp-native + integración pagos modernos.
- **Modelo de cobro**: administradores toman décimas del SaaS (USD 2-4/unidad/mes). Pricing EC es más bajo que México.

### 12.4 Estimación en horas (solo Ecuador, sin factura electrónica nativa inicial)
- Setup + auth + multi-tenant: 6h.
- Modelo datos (conjuntos, unidades, propietarios, alícuotas, pagos, reservas): 8h.
- CRUD conjuntos/unidades + import CSV: 8h.
- Cálculo alícuotas + cronograma: 6h.
- Integración PayPhone + webhook: 8h.
- Recordatorios WhatsApp (via Cloud API) o email: 8h.
- Dashboard morosidad + exportables: 6h.
- Calendario reservas áreas comunes: 6h.
- Informe mensual PDF: 6h.
- Canal bot propietario (ver saldo, pagar) — si tiempo: 10h.
- Billing Stripe/PayPhone: 4h.
- Landing + copy: 6h.
- QA con 1-2 conjuntos piloto: 8h.
- Buffer 15%: ~14h.
- **Total: ~104h** (sin factura electrónica propia; con ella ~150h, fuera de alcance).

### 12.5 ¿Entra en 12 días?
**Parcial.** Sin factura electrónica propia (pidiendo al administrador que use su sistema actual y suba PDFs), entra en ~85-90h. Con factura electrónica nativa, no entra.

### 12.6 Riesgo de ejecución
**3/5.** Técnicamente factible pero amplio en superficie. Competencia con incumbentes de 10 años. Ciclo de ventas medio (1-4 semanas por administrador).

### 12.7 Sugerencia de arquitectura
Stack base. WhatsApp Cloud API con webhook receiver en Edge Function. PayPhone/DeUna vía API (ambos tienen API REST). Factura electrónica: en MVP delegar al software actual del administrador (importar CSV de Siigo/Contifico → generar payment link). Trade-off: sin facturación nativa, el pitch es "gestión + cobros + comunicación, tu facturación sigue en Siigo" — menos glamouroso pero ejecutable.

### 12.8 Dependencias humanas
- **Administrador piloto**: 1-2 conjuntos para validar. Accesible.
- **Convenios PayPhone/DeUna**: rápido (días).
- **Meta WhatsApp**: 5-10 días hábiles.

---

## Candidato 13 — Voice AI recepcionista español

### 13.1 Scope mínimo vendible
Clínica/taller/consultorio paga $199-499/mes por:

1. **Número telefónico dedicado** (Twilio EC o equivalente).
2. **Voice AI** contesta llamadas 24/7 en español neutro LATAM (voz femenina/masculina), agenda citas, responde FAQs, toma mensajes.
3. **Integración calendario**: Google Calendar, Cal.com, o calendario nativo.
4. **Dashboard de llamadas**: transcripción, intent detectado, resultado (cita agendada, mensaje dejado, escalado a humano).
5. **Callback humano**: si el AI no puede resolver, envía SMS/WhatsApp al dueño con resumen y link para llamar de vuelta.
6. **Configuración del agente**: nombre del negocio, horarios, servicios, precios, FAQs.

### 13.2 Integraciones obligatorias
- **Vapi o Retell**: wrappers voice-AI que manejan PSTN + STT + LLM + TTS. ~$0.08-0.15/min todo incluido. Media complejidad.
- **Twilio** si se arma stack custom (más complejo, ~$0.013-0.05/min PSTN solo). Alta.
- **OpenAI Realtime API o Whisper + GPT + TTS** si stack custom. Alta.
- **Google Calendar API o Cal.com**: media.
- **Stripe** para cobro.
- **Resend/Twilio SMS** para callback.

### 13.3 Bloqueadores técnicos no obvios
- **Latencia**: voice-AI requiere <800ms round-trip (STT + LLM + TTS) para sentirse natural. En EC con Twilio routing a USA puede llegar a 1200-1800ms. Experiencia degradada. Mitigación: usar Vapi con edge nodes o ajustar a español neutro con modelos optimizados.
- **Calidad de STT en español LATAM**: Whisper maneja español bien, pero acentos ecuatorianos regionales (costa, sierra, amazonía) tienen tasas de error más altas. Validación con llamadas reales necesaria.
- **Costo recurrente alto**: $0.08-0.15/min × 30 llamadas/día × 30 días = $72-135/mes de costo variable por cliente. Margen bruto limitado a menos que se cobre alto o se acote minutos.
- **Número telefónico local EC**: Twilio vende números EC pero con limitaciones (a veces número rotatorio, no local). Alternativa: SIP trunk con proveedor local (Otecel/CNT) vía convenios.
- **Integración con sistema de reservas existente**: si la clínica ya usa otro software, hay que integrarlo (API) o duplicar datos.
- **Expectativa vs realidad**: el cliente espera "un humano que no se distingue"; la realidad es "un bot bueno que se nota". Hay que alinear expectativas en el pitch.

### 13.4 Estimación en horas
- Setup + auth + multi-tenant: 6h.
- Vapi integration (crear assistant programmatically, attach number, configure prompts): 10h.
- Editor de agente (nombre negocio, horarios, servicios, FAQs): 10h.
- Calendar integration (Google Cal o Cal.com): 8h.
- Dashboard llamadas + transcripciones: 8h.
- Callback flow (SMS/WhatsApp al dueño): 6h.
- Onboarding (port number o comprar nuevo): 6h.
- Billing Stripe + metered (minutos adicionales): 6h.
- Landing + copy vertical (clínica, taller, spa): 6h.
- QA con 20-50 llamadas de prueba: 12h.
- Buffer 20%: ~16h.
- **Total: ~94h.**

### 13.5 ¿Entra en 12 días?
**Parcial.** Usando Vapi (no construyendo stack voice desde cero), entra en ~90h. Pero el QA necesita 2-3 días de llamadas reales para pulir prompts y latencia. El margen es ajustado.

### 13.6 Riesgo de ejecución
**3-4/5.** Latencia + calidad voz español + costo variable alto + expectativa cliente. Vendible si se posiciona bien pero hay riesgo de churn rápido si la voz AI "suena mal".

### 13.7 Sugerencia de arquitectura
Vapi como plataforma base (maneja PSTN, STT, LLM, TTS, turn detection). Supabase para config + tenants + historial llamadas. Vapi webhooks → Edge Function que persiste transcripción + detecta intent. Calendar integration via Cal.com (tiene buena API + UI) o Google Cal directo. Trade-off: Vapi vendor lock-in, pero ahorra 100+ horas de stack voice custom. Aceptable para MVP, migrar a stack propio si hay volumen.

### 13.8 Dependencias humanas
- **1-3 clientes piloto** dispuestos a que su línea sea contestada por AI: difícil pero crítico. Sin pilotos reales, no se puede validar.
- No requiere abogados ni convenios.
- **Costo mínimo operativo**: $80-150/mes de Vapi + Twilio por el primer cliente. Hay que aguantar quemado hasta cobrar.

---

## Salidas específicas solicitadas

### Candidato pure code (menos dependencias externas)
**Ganador: LOPDP-in-a-box (Candidato 1).**
No requiere integración con Estado, ni scraping frágil, ni firma XAdES, ni hardware, ni convenios. Solo Supabase + OpenAI + Stripe + Resend. El único bloqueador es validación legal (1 abogado, 4-6 horas). Es el producto más "solista-friendly" del shortlist.

**Runner-ups pure code**: Dashboard obligaciones PyME (Candidato 7), Enregla Multi-Sede (Candidato 3), ARCSA farmacias (Candidato 8), Inbound email API (Candidato 11).

### Candidato con riesgo regulatorio directo
**Top riesgo: Ecuador Inc. (Candidato 9)** — genera actos jurídicos (estatutos, constituciones) sin abogado socio, lo que puede ser ejercicio ilegal de la abogacía. Sin abogado socio no debería lanzar.

**Segundo riesgo: Third-party risk UAFE (Candidato 10)** — consulta de datos personales de terceros sin consentimiento puede violar LOPDP. Scraping IESS de empleados de empresas no auditadas es zona gris peligrosa.

**Riesgo menor**: LOPDP-in-a-box, si se promete "estás compliant" sin revisión legal individual, puede crear expectativa engañosa (disclaimers obligatorios).

**Facturador RIMPE (Candidato 5)** tiene riesgo operativo (si no cumple XSD exacto, SRI rechaza masivamente, cliente pierde dinero y confianza) pero es menos regulatorio per-se.

### Candidato con RPA/scraping frágil
**Top fragilidad**: IESS Auto-Aviso (Candidato 4) — scraping IESS + captcha + sesión con certificado + geo-IP + cambios layout. Altísima fragilidad operacional.

**Segundo**: Third-party risk UAFE (10) — 5 scrapers en paralelo (Supercias, SRI, IESS, RDEP, Superbancos) = 5 puntos de falla continuos.

**Menor pero presente**: Radar anulaciones SRI (2) si usa scraping SRI en línea en lugar de APIs oficiales de Siigo/Alegra.

**Property management (12)** si se incluye factura electrónica propia.

**Facturador RIMPE (5)** no es scraping sino SOAP oficial, pero el XAdES-BES es frágil en su propia forma.

### Candidato con costo recurrente alto
**Top**: Voice AI recepcionista (13) — $0.08-0.15/min × volumen mensual = costo variable significativo. Una clínica con 30 llamadas/día genera $72-135/mes solo en costo voice. Pricing tiene que compensar.

**Segundo**: Third-party risk UAFE (10) — VPS + proxies residenciales + 2Captcha + workers = $100-300/mes de infra fija por cuenta activa.

**IESS Auto-Aviso (4)** — VPS EC + proxy residencial + 2Captcha = $30-80/mes fijo por cliente (o amortizado entre todos).

**Voice AI y UAFE son los únicos con costo variable significativo**; los demás son mayoritariamente SaaS de margen 85%+.

---

## Tabla final de ranking por feasibility

Ordenados por **(menor riesgo ejecución) × (mayor probabilidad de ship vendible en 12 días) × (menor dependencia humana)**.

| Rank | Candidato | Horas est. | Entra 12d | Riesgo (1-5) | Pure code | Costo op | Dep. humanas | Score |
|------|-----------|------------|-----------|--------------|-----------|----------|--------------|-------|
| **1** | **Enregla Multi-Sede** (3) | 85h | Sí | 2 | Sí | Bajo | 1-2 cadenas piloto | **9.5** |
| **2** | **LOPDP-in-a-box** (1) | 94h | Sí | 2 | Sí | Bajo | 1 abogado LOPDP | **9.3** |
| **3** | **Dashboard obligaciones PyME** (7) | 79h | Sí | 2 | Sí | Bajo | 1 contador revisor | **9.0** |
| **4** | **ARCSA farmacias** (8) | 76h | Sí | 2-3 | Sí | Bajo | Farmacia piloto + químico | **8.3** |
| **5** | **Radar anulaciones SRI** (2, sin Siigo API, sin WhatsApp) | 66h | Sí (scope reducido) | 3 | Parcial | Bajo | Siigo partnership (paralelo) | **7.8** |
| 6 | **Shopify→SRI sync** (6, solo Shopify+Siigo, sin App Store) | 85h | Parcial | 3 | Parcial | Bajo | Siigo API access | **7.0** |
| 7 | **Inbound email API** (11) | 102h | Parcial | 3 | Sí | Bajo-medio | 5-10 design partners | **6.8** |
| 8 | **Property mgmt EC** (12, sin fact. electrónica nativa) | 104h | Parcial | 3 | Parcial | Bajo | Meta WhatsApp + administrador piloto | **6.2** |
| 9 | **Voice AI recepcionista** (13) | 94h | Parcial | 3-4 | No | **Alto** | Clientes piloto con tolerancia a AI | **5.5** |
| 10 | **IESS Auto-Aviso** (4) | 97h | Parcial | **4** | No (scraping) | Medio | Contador piloto + VPS EC | **4.8** |
| 11 | **Ecuador Inc.** (9) | 108h | Parcial | **4** | No (BPO) | Medio | **Abogado socio (blocker)** + banco aliado | **4.2** |
| 12 | **Facturador RIMPE móvil** (5) | 132h | **No** | 4 | Parcial | Bajo | CA aliada para onboarding P12 | **3.5** |
| 13 | **Third-party risk UAFE** (10) | 121h | **No** | **4-5** | No (5 scrapers) | **Medio-alto** | Abogado LOPDP + ventas enterprise | **2.8** |

**Score** es una ponderación subjetiva: `10 – riesgo_ponderado(horas, riesgo_ejecución, pure_code, costo_op, bloqueadores_humanos)`.

---

## Resumen ejecutivo para el cliente

### Top 5 más factibles en 12 días (orden de recomendación)

1. **Enregla Multi-Sede (3)** — menor riesgo de todos. Es extensión del código existente. El cliente YA domina Enregla. Escalable a $500K-1.5M ARR con cadenas. Ejecución limpia.
2. **LOPDP-in-a-box (1)** — pure code, sin dependencias frágiles, dolor fresco y cuantificado ($454K en multas públicas ya). Requiere 1 abogado para validar plantillas. Viento regulatorio a favor.
3. **Dashboard obligaciones PyME (7)** — el más liviano técnicamente (79h). Riesgo mínimo. Pricing bajo pero volumen alto. Distribución vía contadores.
4. **ARCSA farmacias (8)** — nicho defendible, regulación fresca (Resolución ARCSA-DE-2025-001-DASP enero 2025), competencia débil. 76h estimadas. Riesgo medio si se consigue farmacia piloto el día 1.
5. **Radar anulaciones SRI (2, versión scope reducido)** — 66h con solo Alegra + CSV + email. Dolor muy fresco (NAC-DGERCGC25-00000017 ago 2025). Ventana regulatoria abierta.

### 2-3 candidatos atractivos en papel pero NO realistas en 12 días

1. **Facturador RIMPE móvil (5)** — la firma XAdES-BES contra el XSD 2.32 del SRI es un monstruo técnico (25-40h solo en firma) con librerías inmaduras, competencia commodity (Facturero Móvil a $5/mes), y requiere P12 del cliente como requisito de onboarding. Total 132h estimadas. Alto riesgo de llegar al día 12 con un XML que el SRI rechaza. No apto para solista en 12 días sin un sprint previo específicamente en la firma.

2. **Third-party risk UAFE (10)** — la combinación de 5 scrapers frágiles (Supercias, SRI, IESS, RDEP, Superbancos), riesgo LOPDP por consulta de datos de terceros sin consentimiento, y ciclo de ventas B2B enterprise de 3-8 semanas hacen que el MVP no sea vendible en 12 días. Más 121h estimadas. Hermoso ARR potencial pero no es el producto de un solista en 12 días.

3. **Ecuador Inc. / Stripe Atlas EC (9)** — no es 12 días porque requiere abogado socio oficial (sin él, puede ser ilegal), convenio bancario, operador humano para cada trámite, y el plazo real de constitución Supercias (5-15 días hábiles) rompe la promesa "72 horas". El producto es viable pero como empresa SaaS+BPO con 2-3 personas mínimo, no como MVP solista.

### Nota final de arquitectura

Para los top 5, el stack recomendado es idéntico al que el cliente ya usa en Enregla (React + Vite + TS + Tailwind + shadcn/ui + Supabase + Resend + Stripe), con adiciones mínimas:
- **LOPDP-in-a-box**: + Anthropic API + React-PDF.
- **Enregla Multi-Sede**: + OpenAI Vision para OCR opcional.
- **Dashboard obligaciones**: + cron Supabase.
- **ARCSA farmacias**: + barcode scan + exceljs.
- **Radar anulaciones SRI**: + parser XML/CSV.

Ninguno requiere VPS separado, workers externos, ni stack dividido (a diferencia de los candidatos 4, 10, 12, 13). Esto maximiza la velocidad con Claude Code en un solo repo.

---

**Fin iter-06. Próximo paso:** iter-07 debe validar distribución/GTM de los top 3-5 (canal día 1, primera venta, onboarding de 5 primeros clientes). La viabilidad técnica está confirmada; ahora falta confirmar que alguien pague en los primeros 10-15 días post-lanzamiento.
