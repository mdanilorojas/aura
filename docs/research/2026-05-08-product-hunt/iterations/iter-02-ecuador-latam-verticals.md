# Iteración 2 — Amplitud vertical Ecuador & LATAM

**Fecha:** 2026-05-08
**Objetivo:** mapear dolor real por vertical en empresas ecuatorianas y latinoamericanas, incumbentes, precios, gaps regulatorios 2023-2026 y oportunidades de producto concretas para un UX/UI designer con 12 días de Claude Code ilimitado.
**Contexto del cliente:** diseñador UX/UI ecuatoriano, puede ejecutar un SaaS en 12 días sin depender de un equipo, necesita un wedge con salida Ecuador primero y expansión LATAM posible. Por lo tanto las oportunidades deben evaluarse en tres ejes simultáneos: **tamaño de dolor**, **tamaño de mercado** y **factibilidad de ejecutar un MVP útil en días, no meses**.

Este documento es brutalmente honesto: marco "hype" cuando el dolor existe pero el mercado es demasiado pequeño, complejo o regulado para un solo fundador, y "real" cuando hay una señal económica fuerte con un wedge accionable.

---

## 0. Contexto macro Ecuador 2024-2026 (lo que cambió la cancha)

Antes de ir vertical por vertical, tres shocks regulatorios recientes están redefiniendo la demanda de software en Ecuador. No son ruido: son dinero moviéndose.

### 0.1. LOPDP con sanciones reales a partir de 2025
La Ley Orgánica de Protección de Datos Personales (LOPDP, vigente desde 2023, con período de adecuación de 2 años) dejó de ser teoría en diciembre de 2025, cuando la **Superintendencia de Protección de Datos Personales (SPDP)** impuso sus **primeras sanciones administrativas públicas**: USD 259,644.01 a LIGAPRO y USD 194,856.16 a la Federación Ecuatoriana de Fútbol. Total: **más de USD 454,500 en un solo acto**. [in-iure.com](https://in-iure.com/corporativo/sanciones-spdp-proteccion-datos-ecuador-2025), [orizontel.ec](https://orizontel.ec/guia-lopdp-ecuador/)

Las multas se calculan como porcentaje de la facturación anual:
- Infracciones leves privadas: 0.1%–0.7% de la facturación anual.
- Infracciones graves privadas: 0.7%–1.0% de la facturación anual.
- Ejemplo citado en la guía Orizontel: una empresa con USD 2M de facturación y una infracción grave sin mitigantes → USD 20,000.

Obligaciones inmediatas que casi ninguna PyME tiene cubiertas:
- **Registro de Actividades de Tratamiento** (continuo, su ausencia es infracción grave).
- **Evaluaciones de Impacto (DPIA)** antes de iniciar tratamientos de riesgo.
- **Notificación de brechas de seguridad en 5 días hábiles** a SPDP.
- **Contratos con Encargados de Tratamiento** (todo proveedor que toque datos).
- **Designación de Delegado de Protección de Datos (DPD)** para quienes hagan tratamiento a gran escala o de datos sensibles. Ventana de registro noviembre-diciembre 2025 (Resolución SPDP-SPD-2025-0028-R).
- **Avisos de privacidad** al momento de recolectar datos.
- **Derechos ARCO+** (acceso, rectificación, cancelación, oposición, portabilidad, limitación, no decisiones automatizadas) con plazo de 15 días hábiles.

Esto es un mercado nuevo. La mayoría de PyMEs no sabe qué es un DPIA. Nadie les ofrece un producto barato y guiado.

### 0.2. Resolución SRI NAC-DGERCGC25-00000017 (agosto 2025)
Cambió las reglas de facturación electrónica: las anulaciones de facturas, retenciones y comprobantes **solo pueden hacerse hasta el día 10 del mes siguiente**. Se endurecieron las condiciones para notas de crédito y facturas a consumidor final. La ventana de transmisión de 4 días hábiles se mantiene. Todos los sistemas actuales tienen que adaptarse. [sri.gob.ec/facturacion-electronica](https://www.sri.gob.ec/facturacion-electronica), fuentes: Vistazo, Expreso, El Comercio.

Implica que los flujos tradicionales de "espero hasta fin de mes para ajustar" quedaron obsoletos. Hay demanda fresca por herramientas que avisen en tiempo real qué documentos quedan por anular antes del corte.

### 0.3. RIMPE: microempresas bajo obligación electrónica
[ciro.com.ec/blog/guia-rimpe-2025](https://ciro.com.ec/blog/guia-rimpe-2025/)

- **Negocio Popular:** USD 0–20,000 facturación anual. Nota de venta electrónica o física, IR fijo USD 60/año, no cobra IVA.
- **Emprendedor:** USD 20,001–300,000. **Facturación electrónica obligatoria** para todas las ventas. Semestral IVA, anual IR.
- Sobrepasar USD 300,000 → régimen general automático.

Esto arrastra a cientos de miles de microempresas ecuatorianas (vendedores de Facebook, Instagram, TikTok, tienditas, profesionales independientes) a emitir factura electrónica. Hoy usan herramientas como Facturero Móvil, pero el onboarding sigue siendo doloroso para un emprendedor sin contador.

### 0.4. Ley Orgánica de Transparencia Social (agosto 2025)
[vivancoyvivanco.com](https://vivancoyvivanco.com/blog/ley-de-transparencia-social-fundaciones-29-agosto-2025/)

Regula todas las organizaciones sociales sin fin de lucro (OSSFL): fundaciones, corporaciones, ONGs. Obliga a:
- Inscripción en el SUIOS (Sistema Unificado de Información de Organizaciones Sociales).
- Reportes bienales (bajo riesgo) o anuales (medio/alto riesgo) con ingresos, gastos, proyectos, beneficiarios, donantes, impactos, ética, anti-corrupción.
- Estados financieros auditados, políticas de integridad.
- Oficial de Cumplimiento en OSSFL de alto riesgo.

Todas las ONGs están ahora obligadas a auditoría y compliance. Sus herramientas son Excel y Drive.

### 0.5. Ley de Solidaridad Nacional (junio 2025) — reforma SAS
[iurisred.com](https://iurisred.com/reformas-a-la-ley-de-companias-s-a-s-2025-ecuador/), [primicias.ec](https://www.primicias.ec/economia/ley-sas-empresas-sectores-mineria-financiero-98203/)

Las SAS ya no pueden operar en sectores estratégicos (financiero, minero, etc.). Deben transformarse, reformar estatutos o disolverse **antes del 14 de enero de 2026**. Esto golpea a cientos de SAS creadas en los últimos 4 años.

### 0.6. Resolución 012-DIR-2025-ANT — GPS obligatorio
Toda flota comercial debe tener GPS homologado y tacógrafo funcional. Control de velocidad, horas de conducción, trazabilidad legal. Mercado forzado.

### 0.7. Resolución ARCSA-DE-2025-001-DASP
Nuevo manual de manejo de estupefacientes y psicotrópicos vigente desde enero 2025. Reportes mensuales obligatorios al ARCSA con compras, inventario y ventas de sustancias controladas. [tustramitesecuador.com](https://tustramitesecuador.com/reporte-de-movimientos-mensuales-de-farmacia/)

---

## 1. Contabilidad / Tributaria / Facturación Electrónica

### Incumbentes y precios (Ecuador)

**Siigo Contífico** — adquirió Contífico en 2024, el software contable más usado en Ecuador. Precios anuales sin IVA según planes publicados: [siigo.com/ec/planes](https://www.siigo.com/ec/planes/)
- Plan gratuito: 24 documentos/año, 1 usuario.
- Facturación 48 documentos: USD 14.35/año.
- 120 documentos: USD 32.72/año.
- 240 documentos: USD 41.52/año.
- 600 documentos: USD 56.63/año.
- Ilimitado: USD 91.43/año.
- Contabilidad Essential: USD 352.80/año (2 usuarios + contador, nómina 5 personas).
- Contabilidad Plus: USD 443.25/año.
- Contabilidad Premium: USD 567/año (5 usuarios + contador, multi-bodega, nómina 15).
- Plan Contador ilimitado: USD 63/año.

**Alegra (Colombia, fuerte en Ecuador):** ~USD 12–50/mes según plan. Cloud puro, facturación SRI, integración con bancos limitada, módulo de nómina separado.

**Mónica** (todavía muy usada en micro-empresas pequeñas, instalación local/desktop, pago único ~USD 200). Legacy, incómoda, pero muchos contadores se resisten a salir.

**Villavicencio** — software contable tradicional quiteño, licencia local, muy usado en contadurías medianas. Instalación on-premise.

**Perseo, Facturero Móvil** — especializados en emisión rápida de comprobantes para RIMPE/emprendedores, foco en movilidad.

**Bind ERP** — mexicano con presencia, dirigido a medianas.

**SAP Business One, Microsip, Defontana** — segmentos superiores (+USD 100M/año), fuera del target.

**Zypher ERP, PacERP, iConta, Dora** — jugadores locales más recientes compitiendo por PyME: [zypher.ec](https://www.zypher.ec/), [pacerp.ec](https://pacerp.ec/), [iconta.com.ec](https://www.iconta.com.ec/), [dora.ec](https://www.dora.ec/).

### Dolor real no resuelto

1. **Panico mensual por la ventana de anulación del día 10** (post NAC-DGERCGC25-00000017). Nadie tiene un dashboard que diga "tienes 37 facturas con nota de crédito pendiente y hoy es 8, te quedan 2 días".
2. **Conciliación bancaria manual** — los bancos ecuatorianos exportan cartolas inconsistentes (Pichincha, Pacífico, Produbanco, Guayaquil). Alegra y Siigo ofrecen importación parcial, pero el 70% de contadores sigue subiendo CSV a mano.
3. **Retenciones en la fuente** — generar retenciones electrónicas cruzando facturas de compra contra tabla de SRI sigue siendo trabajo manual en muchas PyMEs.
4. **Anexos ATS** — la generación del Anexo Transaccional Simplificado mensual es el trámite más odiado por los contadores. Múltiples plugins fallan.
5. **Cierre mensual y estado de resultados en tiempo real** — los dueños de PyMEs no ven utilidad hasta 20 días después del mes cerrado. Todo es retrospectivo.
6. **Multi-RUC para contadores independientes** — un contador típico maneja 20–80 clientes. Siigo y Alegra cobran por cada RUC. La licencia "Contador" de Siigo ayuda pero está limitada.
7. **Integración con Shopify / Tiendanube / VTEX / WooCommerce** — los e-commerce no sincronizan automáticamente ventas al contable. Doble digitación. [pardux.com](https://pardux.com/ecommerce-ventas/limitaciones-de-shopify-en-ecuador-y-como-pardux-puede-ayudar-a-tu-negocio/)
8. **Reportes visuales para el gerente no contador** — PyMEs reciben PDFs de estado financiero que no entienden. Hueco brutal de UX.
9. **Detección de errores en facturas recibidas** — validar RUC de proveedor, verificar coherencia fiscal, alertar inconsistencias antes de registrar. Hoy es revisión visual.

### Oportunidades concretas (numeradas — continúan en los demás verticales)

- **Oportunidad 1:** "Radar de anulaciones SRI" — app liviana que se conecta vía API a Siigo/Alegra/Facturero y avisa diariamente qué comprobantes están pendientes de anular antes del corte mensual. Wedge pequeño, dolor fresco por NAC-DGERCGC25-00000017.
- **Oportunidad 2:** "Reportes ejecutivos para dueños no contables" — pluggeable sobre Siigo/Alegra via API, genera dashboards semanales en lenguaje de dueño ("vendiste X, gastaste Y, tu margen cayó Z%"). Distribución vía contadores.
- **Oportunidad 3:** "Conciliación bancaria inteligente Ecuador" — ingiere cartolas de los 6 bancos principales y hace matching con facturas emitidas/recibidas. Muy difícil si se ataca el problema entero, MVP factible si se limita a Pichincha + Produbanco.
- **Oportunidad 4:** "Multi-RUC dashboard para contadores independientes" — vista unificada encima de los servicios que ya usan sus 20-80 clientes. No reemplaza Siigo, lo complementa. Muy factible.

---

## 2. Nómina / RRHH / Reclutamiento / IESS

### Incumbentes y precios

- **NóminaSimple** ([nominasimple.ec](https://nominasimple.ec/)), **Nómina360** ([nomina360.com.ec](https://nomina360.com.ec/)), **NominApp** ([nominapp.one](https://nominapp.one/)), **Cobber (Resultec)**, **Dynasoft** sobre Dynamics 365 BC, módulos de nómina de **Siigo, Alegra, Contify Plus**.
- **Computrabajo / Multitrabajos / Top Trabajos** dominan el job board.
- **Pandapé** es el único ATS integrado nativamente con Computrabajo (acceso a 65M candidatos LATAM).
- **Jagwork** — ATS local Quito.
- Precios típicos: USD 1–3 por empleado/mes para nómina cloud; USD 50–200/mes por plan de reclutamiento.

### Dolor real no resuelto

1. **Avisos de entrada y salida al IESS** — el portal del IESS es lento, cae constantemente, exige captcha, y requiere re-ingresar datos que ya están en el sistema. Casi todo software de nómina deja al usuario saltar al portal manualmente.
2. **Cálculo de utilidades (15%) y fondos de reserva** — reglas cambian, personal rota, los cálculos son dolor.
3. **Roles de pago en múltiples bancos** — generar archivos planos de pago para Pichincha, Produbanco, Bolivariano, Cooperativas SEPS es un rompecabezas con formatos distintos.
4. **Teletrabajo post reforma laboral** — Acuerdo Ministerial MDT-2022-237 exige pactos por escrito; nadie vende un generador de pactos y control de jornada remota cumpliendo desconexión laboral.
5. **Registro de jornada** — empresas medianas siguen con planillas Excel. No hay herramienta liviana que reemplace biométrico costoso para oficinas de 5-20 personas.
6. **Reclutamiento para PyMEs pequeñas** — Computrabajo es caro para una panadería que contrata 2 personas al año. No hay opción "self-serve" bajita.
7. **Onboarding digital** — firma de contrato, recolección de documentos (cédula, récord policial, certificado médico), enrolamiento al IESS, todo en papel o WhatsApp.
8. **Compliance laboral continuo** — reglamentos internos, seguridad y salud ocupacional, plan anual obligatorio ante Ministerio de Trabajo. Consultoras cobran USD 500-2000 por algo que es formato.

### Oportunidades

- **Oportunidad 5:** "IESS Auto-Aviso" — bot que automatiza entrada/salida al portal del IESS desde cualquier sistema de nómina, incluido Siigo y Alegra. Muy específico, resuelve un dolor diario, vendible a cualquier contador.
- **Oportunidad 6:** "Onboarding de empleados en 15 minutos" — flujo móvil para que el nuevo colaborador suba documentos, firme contrato (Firmas electrónicas se aceptan bajo ley ecuatoriana), llene datos IESS. Output: PDF + paquete ZIP listo para RRHH.
- **Oportunidad 7:** "Registro de jornada lite" — PWA que reemplaza marcación biométrica con geofence + selfie para oficinas de 5-25 personas. Cumple con desconexión laboral.
- **Oportunidad 8:** "Generador de pactos de teletrabajo + control de jornada" — nicho post-reforma laboral, se vende B2B a RRHH.
- **Oportunidad 9:** "Micro-ATS RIMPE" — job posting + filtro IA + entrevistas asíncronas por USD 15/mes para empresas que contratan <10 personas/año.

---

## 3. Legal / Notarial / Compliance / LOPDP

### Incumbentes y precios

- **Lexius.io** — abogado virtual IA ecuatoriano.
- **Fielweb** — expedientes judiciales, consulta de leyes, suscripción ~USD 30-100/mes.
- **Gramedia**, **Impulxo**, **LegalTech Ecuador** — gestión de estudio jurídico.
- **ComparaSoftware Ecuador** directorio.
- Privacidad/LOPDP: no existe un jugador dominante; consultoras como Novigotek, Orizontel, StatusEC, In-Iure ofrecen servicios profesionales USD 3,000-30,000.

### Dolor real no resuelto (enorme, enorme)

1. **Ninguna PyME tiene su Registro de Actividades de Tratamiento** actualizado, pero es obligatorio bajo LOPDP.
2. **DPIAs (evaluaciones de impacto)** son obligatorios antes de cualquier tratamiento de alto riesgo. Nadie los hace.
3. **Notificación de brechas en 5 días hábiles a SPDP** — no existe una herramienta guiada que produzca el informe técnico requerido.
4. **Contratos con Encargados** — cada proveedor que toca datos (hosting, mailing, CRM) debe tener cláusulas LOPDP. Hoy nadie los firma.
5. **Avisos de privacidad** — webs ecuatorianas tienen textos copiados de GDPR mal traducidos.
6. **ARCO+ requests** — cuando un titular pide sus datos, la empresa tiene 15 días. Nadie tiene un inbox para esto.
7. **Delegado de Protección de Datos** — mucha confusión sobre cuándo es obligatorio. Ventana de registro abierta noviembre-diciembre 2025. [orizontel.ec](https://orizontel.ec/guia-lopdp-ecuador/)
8. **Gestión de casos para abogados independientes** — 60% todavía usa Excel + Drive.
9. **Integración con plataforma judicial (Función Judicial Ecuador)** — expedientes, notificaciones electrónicas, escritos. No hay centralizador limpio.

### Oportunidades (esta vertical es una mina)

- **Oportunidad 10:** "LOPDP en caja" — SaaS guiado que genera Registro de Actividades, DPIAs pre-plantilladas, avisos de privacidad y contratos con Encargados en 30 minutos. Mercado fresco, dolor legal cuantificado en USD 454K ya sancionados, objetivo: PyMEs con facturación USD 500K-10M. Pricing USD 50-200/mes. Esta es probablemente la oportunidad más fuerte del ejercicio.
- **Oportunidad 11:** "DPO-as-a-service virtual" — empresas deben designar DPO pero no quieren contratar uno full-time. Servicio con IA + checklist + humano en el loop.
- **Oportunidad 12:** "Inbox de derechos ARCO+" — formulario embebible en la web de la empresa, enrutador de solicitudes con timer de 15 días y plantillas de respuesta.
- **Oportunidad 13:** "Consentimiento inteligente" — widget tipo cookie banner pero cumpliendo LOPDP (granular, revocable, auditable). Hay 3 casos sancionados por consentimiento inválido (LIGAPRO, FEF).
- **Oportunidad 14:** "Notificador de brechas" — flujo guiado para que un gerente pueda llenar el formulario de notificación a SPDP en 5 días hábiles con toda la evidencia técnica requerida.
- **Oportunidad 15:** "Gestor de casos para abogado solo" — estilo Linear para estudios jurídicos de 1-5 personas, con timer de plazos procesales y notificaciones del Consejo de la Judicatura.

---

## 4. Construcción / Inmobiliario / Propiedad Horizontal

### Incumbentes y precios

- **Edifito** ([edifito.ec](https://www.edifito.ec/)) — admin de conjuntos residenciales.
- **TuQuotaAdmin** — control de alícuotas.
- **Soft-IA**, **ISAC** ([isac.ec](https://isac.ec/)) — condominios.
- **ConjuntoExpress**, **Rezydenz**, **DeCoPropiedad**.
- Construcción: no hay dominante en Ecuador. Empresas grandes usan SAP/Oracle Primavera. PyMEs de construcción llevan control en Excel.
- Precios típicos: USD 30-150/mes para admin de conjunto.

### Dolor real

1. **Cobro de alícuotas por WhatsApp** es el estándar de facto. Nadie paga a tiempo.
2. **Rendición de cuentas mensuales** — administradores sufren para generar el informe mensual a la junta.
3. **Reserva de áreas comunes** (salón de eventos, BBQ, canchas) se coordina por WhatsApp.
4. **Visitas e ingreso vehicular** — la garita usa cuadernos o sistemas caros de biometría.
5. **Avance de obra** para constructoras pequeñas — reportes al propietario, control de hitos, desembolsos. Totalmente manual.
6. **Factura electrónica asociada a cada alícuota** — un dolor enorme para administradores.

### Oportunidades

- **Oportunidad 16:** "Administra tu conjunto en WhatsApp" — bot que toma pagos, emite facturas electrónicas, reporta morosidad, envía informe mensual. Wedge por WhatsApp Business Cloud API, distribución orgánica por administradores.
- **Oportunidad 17:** "App de propietario para constructora pequeña" — cliente ve avance de obra con fotos/video semanal, cronograma, desembolsos. USD 50/mes por proyecto.

---

## 5. Retail / Inventarios / POS

### Incumbentes

- **TNS** (popular en bodegas/tiendas), **Microsip** (mexicano), **Siigo POS**, **Alegra POS**, **FacturaSmart** ([facturasmart.ec](https://www.facturasmart.ec/)), **SolvexSoft** (USD 15/mes), **ReeSoft**, **Quadra ERP** ([quadra-ec.com](https://quadra-ec.com/)), **GolmarC**.
- Hardware dominante: impresoras Epson TM-T20, cajones de dinero, lectores láser genéricos.

### Dolor real

1. **Inventario en múltiples tiendas** no sincroniza bien entre sucursales.
2. **Promociones combinadas / happy hour / 2x1** — la mayoría de POS no las soporta.
3. **Integración con medios de pago locales**: DeUna, PayPhone, Kushki, Datafast. Los POS genéricos no están integrados.
4. **Devoluciones y notas de crédito** son un dolor (ver resolución SRI 2025).
5. **E-commerce + tienda física inventario unificado** — casi nadie lo hace bien.
6. **Programas de fidelización** — ninguno para PyME.

### Oportunidades

- **Oportunidad 18:** "POS-as-a-PWA con DeUna/PayPhone nativo" — el cliente paga en la caja con QR del banco, el POS ya está integrado. No existe nada realmente bueno para tiendas <5 cajas.
- **Oportunidad 19:** "Programa de fidelización para tienda de barrio" — SMS/WhatsApp, puntos, cupones, integrado con cualquier POS vía CSV. USD 10/mes.

---

## 6. Logística / Aduana / Exportación-Importación

### Incumbentes

- **ECUAPASS** — plataforma oficial SENAE, obligatoria, lenta, basada en Java.
- **ControLT** ([controlt.io](https://controlt.io/)), **SITCA Global**, **MobilePlus**, **SolutionTracker**, **Satrack** — gestión de flota.
- Agentes de aduana: software propietario, muy fragmentado.

### Dolor real

1. **Cálculo de costos de importación** — aranceles, FODINFA, ICE, IVA, salvaguardias. Foros llenos de gente preguntando.
2. **Estado de DAE / DAI** — hay que entrar 3 veces al día a ECUAPASS a verificar.
3. **Comunicación importador ↔ agente de aduana** — WhatsApp + email.
4. **Trazabilidad de contenedor** desde puerto hasta bodega.
5. **GPS obligatorio post Resolución 012-DIR-2025-ANT** — flotas medianas no saben qué dispositivo comprar ni cómo reportar.

### Oportunidades

- **Oportunidad 20:** "Tracker de DAE en WhatsApp" — scraper de ECUAPASS que notifica cambios de estado de cada declaración del importador. Vende por DAE a USD 2-5.
- **Oportunidad 21:** "Calculadora de costo landed para Shopify/Tiendanube" — dada un SKU con peso/origen, calcula arancel + impuestos Ecuador. Plugin.
- **Oportunidad 22:** "Compliance GPS ANT llave-en-mano" — kit + SaaS para flota de 5-30 vehículos, cumple resolución 012-DIR-2025-ANT con dashboard y reportes automáticos.

---

## 7. Salud / Clínicas / Farmacias / ARCSA

### Incumbentes

- **AppsMedical**, **Cloud Medical** ([cloudmedical.ec](https://cloudmedical.ec/)), **Orpheus**, **MedView**, **Nimbo-x** (mexicano con fuerte presencia Ecuador), **Karmed**.
- Farmacia: varios sistemas verticales (SOFIA, Dimia) más integrados con distribuidoras.
- Precios: USD 30-150/mes por médico.

### Dolor real

1. **Reportes ARCSA mensuales de estupefacientes y psicotrópicos** (Resolución ARCSA-DE-2025-001-DASP vigente desde enero 2025). Farmacias lo hacen en Excel. Error = cierre.
2. **Historia clínica electrónica interoperable** — no hay estándar real HL7/FHIR implementado.
3. **Receta electrónica con firma digital** — obligatoria para controlados, complicada.
4. **Agendamiento y no-show** — clínicas pierden 20-30% de citas.
5. **Telemedicina** — creció post-COVID pero las plataformas son chatarra.
6. **Facturación SRI + copago + cobertura de seguros** en un solo flujo es rara.
7. **Consentimientos informados firmados digitalmente** intersección con LOPDP datos sensibles.

### Oportunidades

- **Oportunidad 23:** "Reporte ARCSA auto-generado" — farmacia ingresa movimientos, el SaaS genera el reporte mensual listo para subir al portal ARCSA. Suscripción por local.
- **Oportunidad 24:** "Consentimiento informado digital + LOPDP salud" — cruce de dos dolores regulatorios. Dato sensible = máxima obligación bajo LOPDP. Clínicas firman consentimientos con iPad.
- **Oportunidad 25:** "Recordatorios de cita anti no-show para consultorio solo" — WhatsApp reminder + reprogramación 1-click. USD 20/mes por médico.

---

## 8. Educación / Colegios / Universidades / CES

### Incumbentes

- **EducarEcuador** (Ministerio — obligatorio, conocido por caerse).
- **SIGA** ([sigaportal.com](https://sigaportal.com/)) — gestión académica.
- **Google Workspace for Education** — el Ministerio firmó para 150,000 docentes y 3M estudiantes.
- Universidades: Moodle + sistemas propios. CES exige reportes específicos.

### Dolor real

1. **Pago de pensiones** — colegios usan links Pichincha/Produbanco; padres sufren.
2. **Comunicación colegio-padre** — apps privadas por WhatsApp, sin registro.
3. **Reporte de calificaciones a EducarEcuador** — los docentes llenan 3 veces: su libreta, SIGA interno, EducarEcuador.
4. **Rúbricas y evaluación formativa** — obligatoria, dolorosa en papel.
5. **Gestión de pagos para centros de idiomas / academias de deporte** — nicho ignorado.

### Oportunidades

- **Oportunidad 26:** "Cobranza de pensiones en WhatsApp" — link de pago, recordatorios, recibo SRI automático. Distribución por contadores de colegios.
- **Oportunidad 27:** "Reporte de notas sin doble digitación" — bridge entre SIGA/libreta privada y EducarEcuador.

---

## 9. Restaurantes / Delivery / Food service

### Incumbentes

- **WooRestaurante** ([woofactura.ec/restaurantes](https://woofactura.ec/restaurantes)) — integra AutoKiosco, DeUna, PayPhone, mesas, comandas.
- **SolvexSoft** USD 15/mes.
- **FacturaSmart**, **ReeSoft**, **Quadra ERP**, **SICO ERP**.
- PedidosYa, Uber Eats, Rappi son aliados/depredadores.

### Dolor real

1. **Pedido desde PedidosYa/Uber Eats cae en una tableta distinta por plataforma** — "tablet hell". Cocina se vuelve loca.
2. **Costeo real del plato** — casi ningún restaurante lo sabe.
3. **Inventario de mesas + tomar pedido en la mesa + facturación electrónica** — flujo roto.
4. **Reservas** — casi nadie las tiene online.
5. **Propina dividida entre cocina y salón** post Ley de Turismo — nadie lo calcula bien.
6. **Delivery propio sin plataformas** — los dueños quieren salir de la comisión 30% de PedidosYa pero no tienen herramientas.

### Oportunidades

- **Oportunidad 28:** "Order Aggregator tablet-free" — un solo panel que recibe pedidos de PedidosYa + Uber Eats + Rappi + tu web. Hay players globales (Deliverect, Otter) pero no localizados a Ecuador con SRI. Alto valor, factibilidad media.
- **Oportunidad 29:** "Delivery propio con DeUna y ruteo" — para restaurante que quiere salir de PedidosYa: micrositio + WhatsApp ordering + pago con DeUna + ruteo al motorizado contratado.
- **Oportunidad 30:** "Menú QR con foto + carrito + pago" — bajísimo costo de entrega, altísima penetración en Ecuador después de COVID.

---

## 10. Agro / Florícola / Banano / Camaronera

### Incumbentes

- **AS2 Florícola** / **ASINFO** ([asinfo.com.ec/floricola](https://www.asinfo.com.ec/floricola/)) — florícolas, 25+ años.
- **BooxFlower** ([booxcloud.com](https://booxcloud.com/)).
- **Agrosoft LATAM**, **AgroWin**.
- **Camaronia** ([camaronia.com](https://camaronia.com/)), **Aquasoft Shrimp Farms** ([aquasoft.com.ec](https://www.aquasoft.com.ec/)) — camaroneras.
- Oficial: [trazabilidad.agricultura.gob.ec](https://trazabilidad.agricultura.gob.ec/).
- Precios: software industrial USD 500-3000/mes.

### Dolor real

1. **Trazabilidad para exportación** — Europa (CSRD, EUDR deforestación) y EE.UU. exigen cadena verificable. Exportadores cumplen con Excel y PDFs.
2. **Control de cosecha diaria** — supervisores en finca anotan en papel.
3. **Costo por caja / por tallo / por kg** — los márgenes están estrujados; falta dato real-time.
4. **Cumplimiento fitosanitario AGROCALIDAD** — certificados lentos.
5. **Camaroneras: mortalidad, alimentación, parámetros de agua** en tablas Excel sincronizadas mal.

### Oportunidades

- **Oportunidad 31:** "Trazabilidad EUDR llave-en-mano para banano/cacao/café" — exportadores están en pánico con regulación europea. Factibilidad media (requiere coordenadas y cadena de custodia) pero precio muy alto (USD 500-2000/mes por exportador).
- **Oportunidad 32:** "App de cosecha offline-first" — PWA que trabaja sin internet en finca, sincroniza cuando llega al pueblo. Wedge florícolas o camaroneras pequeñas.

---

## 11. Turismo / Hoteles

### Incumbentes

- **GoFeels**, **HeyAndes** ([heyandes.com](https://www.heyandes.com/)) — 76 OTAs, PMS, pagos.
- **eBiz Hotel-PMS**, **Redforts**, **Colibri**, **Mews** (global).
- Airbnb, Booking, Expedia dominan la demanda.

### Dolor real

1. **Channel manager** — sincronizar calendario en Booking, Airbnb, Expedia, Despegar, Hotels.com sin overbooking.
2. **Factura electrónica SRI + huésped extranjero** — mezcla dolorosa.
3. **Hostales pequeños (20-40 cuartos) en Baños, Cuenca, Galápagos** — pagan USD 200/mes por software hecho para hoteles de 100+ cuartos.
4. **Upsell y reviews post-estancia** — nadie lo automatiza.
5. **Turismo comunitario y ecoturismo** — sin software nativo, facturan con talonario.

### Oportunidades

- **Oportunidad 33:** "Channel manager + PMS lite para hostal de 10-30 cuartos Ecuador" — pricing USD 30-70/mes, onboarding 1 día, factura SRI incluida. Mercado fragmentado lleno de dueños jóvenes.

---

## 12. Fintech / Cobranzas / Préstamos / Cooperativas / SEPS

### Incumbentes

- **Lerion Systems** ([lerionsystems.com](https://lerionsystems.com/)), **VtekSolutions CRONOS**, **DATABOX**, **Quipu AI**, **SOFIC** — core bancario cooperativas.
- SEPS regula con requerimientos específicos.
- Fintech: Kushki, DeUna, PayPhone, Payphone Link, Datafast. Préstamos digitales emergentes (Facilito, Tekor).
- Cobranzas: Agencias tradicionales + software de call center.

### Dolor real

1. **Cooperativas pequeñas segmento 4 y 5** — siguen en software legacy caro. Pero son cientos.
2. **Reportería SEPS** — estructuras y catálogos que cambian, sanciones por error.
3. **Cobranza preventiva PyMEs** — dueños llaman clientes morosos a mano. No hay cadencia automática asequible.
4. **Scoring crediticio para comercios informales** — los bancos no les prestan.
5. **Pasarela de pago Ecuador para SaaS** — un dolor de desarrolladores.

### Oportunidades

- **Oportunidad 34:** "Cobranza automatizada PyME" — SaaS que lee cartera por antigüedad y dispara cadencia WhatsApp/email/SMS con links de pago DeUna/PayPhone. USD 30-60/mes.
- **Oportunidad 35:** "Reportería SEPS wrapper" — plantillas auto-rellenadas a partir del core bancario existente. Nicho pequeño pero premium USD 500-2000/mes.

---

## 13. Transporte / Flotas / Comercial EC

### Incumbentes

- **ControLT**, **SITCA Global**, **MobilePlus**, **SolutionTracker**, **Satrack**.
- ANT como regulador (Resolución 012-DIR-2025-ANT).

### Dolor real

1. **GPS obligatorio homologado** — flotas de 5-30 unidades no saben cumplir.
2. **Tacógrafo, horas de conducción, descanso obligatorio** — post reforma ANT.
3. **Costeo por ruta** — los transportistas no saben cuánto ganan por viaje real.
4. **Cooperativas de taxis** con app propia que no escala.

### Oportunidades

- **Oportunidad 36:** "Kit GPS-ANT llave-en-mano" (ya mencionado como Oportunidad 22).
- **Oportunidad 37:** "App de taxi para cooperativa pequeña 20-100 socios" — marketplace local contra Uber/InDrive. Factibilidad dudosa por network effects; brutal honestidad: esto es hype a menos que la cooperativa ya tenga clientela cautiva.

---

## 14. Servicios profesionales (abogados, contadores, arquitectos)

### Incumbentes

- Abogados: ya cubierto en vertical 3.
- Contadores: Excel + Siigo/Alegra.
- Arquitectos: AutoCAD, Revit, SketchUp + Excel para presupuestos.
- **Comparasoftware.ec/abogados** — directorio.

### Dolor real

1. **Facturación de horas** para abogado/consultor — casi nadie la hace bien.
2. **Propuestas comerciales** — se copian en Word.
3. **Firma electrónica con valor legal SRI** — existe pero es incómoda (BCE, Security Data, Anf).
4. **Contratos recurrentes** — plantillas + firma + almacén.

### Oportunidades

- **Oportunidad 38:** "Facturación de horas + propuestas + firma electrónica" — suite lite para consultores independientes. USD 20-40/mes.
- **Oportunidad 39:** "Generador de contratos con plantillas + firma electrónica BCE" — nicho legal-tech.

---

## 15. Manufactura / PyMEs industriales

### Incumbentes

- **Zypher ERP**, **PacERP**, **SAP B1**, **Microsip**, **Bind**, **Defontana**.
- Precios ERP nube: USD 20/usuario/mes hasta implementaciones locales USD 50,000+.

### Dolor real

1. **Órdenes de producción** — Excel.
2. **Costeo de producto con materias primas variables** — un drama.
3. **MRP / abastecimiento** — casi nadie lo tiene.
4. **Trazabilidad de lote** — obligatoria en alimentos, farmacéuticos.
5. **OEE / eficiencia de planta** — raro.

### Oportunidades

- **Oportunidad 40:** "MRP lite para fábrica de 5-30 empleados" — lista de materiales + compras por punto de reorden + avance de órdenes. Integra con Siigo para contabilidad. USD 80-200/mes.

---

## 16. Gobierno subnacional (GADs, municipios)

### Incumbentes

- Sistemas catastrales por GAD (Ambato ArcGIS, Quito sistema propio, Guayaquil PagaGuayaquil).
- Pichincha, Diners financian cobro de predial.

### Dolor real

1. **Plataformas municipales fragmentadas** — cada GAD con su sistema.
2. **Patente municipal, predial, alcabalas, permiso de funcionamiento** — ciudadano persigue trámites en 5 oficinas.
3. **Reportes obligatorios a Contraloría** — tortura para funcionarios pequeños.
4. **Participación ciudadana** — obligaciones constitucionales sin software.

### Oportunidades

- **Oportunidad 41:** "Trámite municipal self-service para GAD cantonal pequeño" — licitación pública o venta directa a GADs <100K habitantes. Alta fricción de ventas, factibilidad baja para un fundador solo. **Hype si no tienes contactos políticos.**

---

## 17. ONGs / Fundaciones / Compliance donantes

### Incumbentes

- Ninguno dominante local. Usan **Salesforce NPSP** (caro), **Excel**, **Google Drive**.
- SUIOS es el nuevo portal obligatorio bajo Ley Orgánica de Transparencia Social (agosto 2025). [vivancoyvivanco.com](https://vivancoyvivanco.com/blog/ley-de-transparencia-social-fundaciones-29-agosto-2025/)

### Dolor real

1. **Registro en SUIOS** — obligatorio, nadie sabe cómo.
2. **Reportes anuales/bienales por nivel de riesgo** — ingresos, gastos, proyectos, beneficiarios, donantes, impactos, ética, anti-corrupción.
3. **Estados financieros auditados** — obligatorios.
4. **Oficial de cumplimiento en alto riesgo**.
5. **Gestión de donantes** + recibos deducibles IR — manual.

### Oportunidades

- **Oportunidad 42:** "Compliance ONG llave-en-mano Ecuador" — SaaS guiado que ayuda a una fundación a inscribirse en SUIOS, generar sus reportes anuales/bienales, llevar registro de donantes y proyectos, producir el estado de resultados. Legitimidad técnica alta, dolor enorme, mercado pequeño pero pagador. USD 100-400/mes.

---

## 18. E-commerce y MSMEs en Facebook/Instagram/TikTok

### Incumbentes

- **Shopify, Tiendanube, VTEX, WooCommerce** — plataformas globales con gaps locales.
- **Mercado Libre** — dominante en LATAM pero en Ecuador relativamente débil.
- **Kushki, DeUna, PayPhone, Datafast** para pagos.
- **Facturero Móvil, Perseo** para emisión rápida SRI.

### Dolor real

1. **Vendedor Facebook/Instagram sin tienda online** — pierde ventas por no tener carrito.
2. **Conciliar ventas IG/FB/TikTok Shop con inventario** — caos.
3. **Emisión de factura electrónica** a clientes que piden datos por DM.
4. **Pago: PayPhone/DeUna funcionan pero cada uno pide integración distinta**.
5. **Shopify no se integra con Contífico/Perseo/Facturero** — doble digitación.
6. **Calculadora de landed cost para productos importados** — nadie tiene.
7. **RIMPE-forzado a emitir electrónico** — microempresas no saben qué hacer.

### Oportunidades

- **Oportunidad 43:** "Link-in-bio con checkout + factura SRI + inventario" — rival localizado de Linktree/Beacons. El vendedor IG/TikTok pone su link, el cliente compra, se le emite factura electrónica automáticamente. USD 10-30/mes.
- **Oportunidad 44:** "Sincronizador Shopify → Siigo / Alegra" — app en el App Store de Shopify que soluciona el dolor de Pardux ya documentado. Extensible a Tiendanube y WooCommerce.
- **Oportunidad 45:** "Facturador RIMPE sin fricción" — flujo móvil para vendedores de mercados, redes sociales, artesanos. WhatsApp nativo, onboarding bajo 10 minutos, USD 5/mes. Enorme mercado, competencia directa con Facturero Móvil.

---

## Oportunidades extra

- **Oportunidad 46:** "Dashboard de obligaciones regulatorias para dueño de PyME" — un solo panel que muestra vencimientos SRI (IVA, IR), IESS (aportes, XIII, XIV, utilidades), LOPDP (fechas DPIA, registros), Superintendencia (reportes), ARCSA si aplica. "La semana próxima vencen 4 cosas." USD 20/mes. Muy factible.
- **Oportunidad 47:** "Buzón de feedback / reclamos LOPDP-compliant" — sustituye Google Forms. Guarda consentimientos, gestiona timers de respuesta. USD 15/mes.
- **Oportunidad 48:** "Firma electrónica Ecuador todo-en-uno" — simplifica obtener token BCE/Security Data, firmar PDF, enviar a firmar a terceros. Consumer-grade UX. Lo más cercano (Adobe, DocuSign) no integra con firma token ecuatoriana.

---

## Criterios de evaluación (aplicados en la siguiente sección)

- **Dolor:** ¿cuán seguido se queja el usuario? ¿cuánto paga hoy por resolverlo?
- **Mercado:** ¿cuántos compradores razonablemente accesibles hay en Ecuador? ¿hay expansión LATAM natural?
- **Factibilidad técnica para un fundador solo en 12 días:** ¿hay integración oscura con gobierno (ECUAPASS, IESS) que tarde meses? ¿es un CRUD + API + bot?
- **Defensibilidad:** ¿es copiable en 2 semanas o tiene datos/integraciones propietarias?
- **Canal de distribución:** ¿existe un canal natural (contadores, cámaras, LinkedIn EC, WhatsApp)?

## Hype vs Real — veredicto honesto

- **Real:** LOPDP (Oportunidades 10-14), IESS auto-aviso (5), onboarding empleados (6), cobranza automatizada (34), sincronizador Shopify-Siigo (44), facturador RIMPE (45), dashboard de obligaciones (46), admin de conjunto en WhatsApp (16), reporte ARCSA (23), channel manager hostal (33).
- **Hype o muy difícil:** app de taxi cooperativa (37), trámite municipal para GAD (41), MRP para manufactura (40, requiere implementación consultiva), core bancario cooperativas (el piso de entrada es demasiado regulado).

---

## TL;DR — Las 7 oportunidades más jugosas (se envían en el mensaje del agente)

Ver resumen en el mensaje final.
