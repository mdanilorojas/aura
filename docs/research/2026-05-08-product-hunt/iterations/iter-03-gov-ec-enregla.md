# Iteración 03 — Gov EC + Enregla Adjacencies

**Fecha:** 2026-05-08
**Scope:** mapa exhaustivo de APIs/servicios del Estado EC, procesos manuales con oportunidad de wrapper, y adyacencias naturales a Enregla.
**Cliente:** UX/UI designer con 12 días de Claude Code, operando Enregla (compliance de permisos, PDFs, alertas de vencimiento, Supabase + React/TS).

> Cómo leer este documento:
> - **Parte A** es un inventario por institución, con estado real de integrabilidad (API oficial / scraping / hueco de mercado).
> - **Parte B** es una lista de procesos manuales que la mayoría de MSMEs sufre y por los que pagan sobreprecio.
> - **Parte C** responde la pregunta del cliente: "si ya tengo Enregla, ¿a dónde extiendo?"
> - **Cierre** consolida el top 8 oportunidades priorizadas por ARR × competencia × fit-con-Enregla.

---

## Parte A — Mapa exhaustivo de APIs/servicios del Estado EC

Ecuador **no tiene una estrategia API-first madura** en el sentido moderno (rate-limited REST público con portal de dev, á la Brasil/México). Lo que hay es una mezcla de:

1. **WSDLs SOAP históricos** (principalmente SRI e IESS).
2. **Consultas web HTML** detrás de JS o CAPTCHA que se scrapean rutinariamente.
3. **Datos abiertos CSV/Excel** en datosabiertos.gob.ec y sri.gob.ec/datos-abiertos (catastro RUC incluido, licencia CC BY 4.0).
4. **Ventanillas únicas** (Ecuapass, VUE, SUIA, SUT) que se usan directo por navegador + firma electrónica P12.

A continuación, por institución:

### A.1 SRI — Servicio de Rentas Internas
- **Facturación electrónica (el activo más valioso)**: dos WSDLs SOAP oficiales publicados y estables.
  - Recepción: `https://celcer.sri.gob.ec/comprobantes-electronicos-ws/RecepcionComprobantesOffline?wsdl` (ambiente pruebas) y equivalente en `cel.sri.gob.ec` en producción. Operación única: `validarComprobante(base64 XML)`.
  - Autorización: `https://celcer.sri.gob.ec/comprobantes-electronicos-ws/AutorizacionComprobantesOffline?wsdl`. Devuelve XML firmado con sello de autorización.
  - XSD 2.32 (nov 2025), esquema offline. Documentos soportados: factura, nota crédito, nota débito, comprobante retención, guía de remisión, liquidación de compra, factura comercial negociable.
  - Firma requerida: XAdES-BES con certificado P12 de uno de los 9 proveedores autorizados (BCE, Security Data, Uanataca, ANF AC, Eclipsoft, Datilmedia, ANFAC, Firma Segura EC, Consejo de la Judicatura, ARGOSDATA).
  - Fuente: https://www.sri.gob.ec/facturacion-electronica
- **Consulta RUC**: no existe API oficial pública. Hay una consulta web en `srienlinea.sri.gob.ec` protegida por validación de navegador. Todo wrapper comercial la scrapea (hay al menos 40+ libs en GitHub, la mayoría muertas o frágiles).
- **ATS, REOC, IVA, Renta, Dividendos**: se presentan desde **DIMM Formularios** (desktop Java) o desde SRI en Línea. No hay API oficial. Proveedores de nómina/contabilidad generan los XML internamente y hacen que el usuario suba.
- **Datos abiertos**: el dataset **Catastro RUC** está disponible en CSV/DBF vía https://www.sri.gob.ec/datos-abiertos. Se actualiza mensualmente. Licencia CC BY 4.0. También publican: recaudación, ventas-compras anualizado, IAENP, presión fiscal, vehículos, comprobantes físicos/electrónicos. **Este es el dato más reutilizable gratis que ofrece el Estado EC.**
- **Huecos de mercado**: consulta RUC en tiempo real vía API comercial (no depender del scraping del HTML del portal oficial), ATS automatizado a partir de comprobantes recibidos, buzón SRI (extracto de notificaciones) centralizado.

### A.2 IESS — Instituto Ecuatoriano de Seguridad Social
- Portal empleador en `iess.gob.ec` con login por cédula + certificado digital. **No hay API pública.**
- Servicios online para empleador: aviso de entrada, aviso de salida, generación de planilla mensual (códigos 103/109), historial laboral, certificados, préstamos quirografarios/hipotecarios, cesantía, fondo de reserva, décimos.
- Aviso de entrada debe hacerse **antes del primer día laboral** (multa por retraso: 1 SBU por aviso fuera de plazo); aviso de salida dentro de 3 días.
- Todo software de nómina EC (Sasf, Zurita, Dataspir, Kupi, Siigo-Contifico) **scrapea el portal del IESS** o exige copy-paste manual. No hay integración oficial para empleadores. Ese es el hueco.
- Validación de historial laboral (para RRHH/onboarding) se hace manual descargando PDF. Ningún proveedor ofrece consulta API.
- Fuente: https://www.iess.gob.ec/empleador

### A.3 Supercias — Superintendencia de Compañías, Valores y Seguros
- **Portal de constitución electrónica** (SAS y Cía. Ltda. con simplificaciones) vía `appscvs.supercias.gob.ec`. Requiere firma electrónica de socios. Oficialmente es 24-48h en SAS; en práctica 5-15 días si hay observaciones.
- Consulta pública de compañías (por RUC, nombre, representante) en `appscvs.supercias.gob.ec/consultaCompanias/`. **HTML sin API**; hay que scrapear.
- Estados financieros: todas las compañías obligadas presentan anualmente en el portal. La publicación histórica es parcial y con retraso. Hay descargas masivas en reportes.supercias.gob.ec.
- **Datos abiertos**: Supercias publica algunos datasets (ranking de compañías, listados activas/inactivas) pero no CON la profundidad de estados financieros granulares.
- Huecos: KYC B2B en tiempo real (verificar si una compañía está activa + representante legal vigente), monitoreo de cambios de representante/capital, alertas de nuevas constituciones por sector.
- Fuente: https://www.supercias.gob.ec/portalscvs/

### A.4 SERCOP — Servicio Nacional de Contratación Pública
- Portal SOCE (`compraspublicas.gob.ec/ProcesoContratacion/compras/`) es la ventanilla única de procesos de compra del Estado.
- **Datos abiertos**: existe sección `datosabiertos.compraspublicas.gob.ec`, pero la calidad y estandarización son bajas. **No publican en OCDS** (Open Contracting Data Standard) — hueco importante.
- Dashboards Power BI en `portal.compraspublicas.gob.ec/sercop/contratacion-publica-en-cifras-2/`.
- Registro Único de Proveedores (RUP): obligatorio para vender al Estado. Consulta pública HTML.
- Huecos: (1) alertas tempranas de licitaciones filtradas por sector/región (muy demandado por estudios jurídicos y consultoras), (2) matchmaking RUP ↔ oportunidades, (3) análisis histórico de adjudicaciones por proveedor (quién gana cuánto, red de vinculados), (4) inteligencia anti-fraude / conflicto de intereses (cruce con Supercias/SRI).

### A.5 SENAE — Servicio Nacional de Aduanas
- **Ecuapass** (`ecuapass.aduana.gob.ec`): sistema de declaraciones aduaneras. Portal login con firma electrónica. Integraciones EDI y web services existen para agentes de aduana certificados, pero la documentación es privada y cerrada.
- **VUE (Ventanilla Única Ecuatoriana)** en `portal.aduana.gob.ec`: orquesta permisos de ARCSA, Agrocalidad, MSP, etc. para importar/exportar.
- Datos abiertos de comercio exterior: importaciones, exportaciones, recaudaciones aduaneras — disponibles en `datosabiertos.gob.ec`.
- Huecos: tracking de despacho en tiempo real para importadores PYME (hoy depende del agente de aduana + llamadas), alertas de cambio de arancel/partida, cálculo automático de ad-valorem + IVA para MSMEs que importan por courier.

### A.6 MDT — Ministerio del Trabajo
- **SUT** (`sut.trabajo.gob.ec`): registro de contratos, actas de finiquito, décimos, utilidades, jubilación patronal, teletrabajo. Login con cédula + clave. **No API pública.**
- **SAITE**: Sistema Administrativo de Integridad en Trabajo (antecedentes laborales, impedimentos).
- **SIITH**: sistema de talento humano para sector público.
- Calculadoras públicas: décimos, vacaciones, utilidades, indemnizaciones, salario digno. Todas son formularios web, no endpoints.
- Huecos: **automatización de reporte de utilidades** (marzo-abril todos los años — trámite que hoy cuesta $150-500 en contadores porque requiere matching planillas IESS ↔ estados financieros Supercias ↔ SUT), alertas de contratos por vencer, gestión masiva de contratos para empresas con >50 empleados.

### A.7 ARCSA — Agencia Nacional de Regulación Sanitaria
- Portal aplicaciones.controlsanitario.gob.ec con catálogo de >40 trámites: notificación sanitaria de alimentos procesados, cosméticos, productos de higiene; permiso de funcionamiento de establecimientos; BPM; autorizaciones de importación de muestras; registros sanitarios de medicamentos y dispositivos médicos.
- Notificación sanitaria de alimentos procesados: costo oficial ~$300-600, plazo oficial 15 días, en la práctica 30-90 días. Consultores cobran $500-2,500 por trámite.
- Sí hay portal online para presentar documentos, pero el proceso de revisión es manual y opaco. **No hay API para verificar estado.**
- Huecos: CRM de trámites ARCSA + alertas de vencimiento de registros sanitarios (vigencia 5 años), generación de etiquetas conforme al RTE INEN 022/055 semi-automatizada, base de datos buscable de productos notificados (hoy hay un directorio HTML feo).
- Fuente: https://www.controlsanitario.gob.ec/

### A.8 MDI / Policía — Ministerio del Interior
- **Antecedentes penales**: se obtienen online vía portal MDI (gratis, con cédula). PDF con código QR verificable.
- Permisos privados de armas, autorizaciones de seguridad privada, autorización de espectáculos públicos.
- Consulta de extranjeros: base de datos de migración.
- Huecos: onboarding masivo de empleados con verificación automática de antecedentes (hoy RRHH imprime cada uno a mano).

### A.9 Registro Civil
- **Validación de cédula**: el Estado NO expone API pública para validar cédulas. El algoritmo de check digit del número de cédula (módulo 10 coeficientes 2-1) es reproducible offline — todo validador se hace localmente.
- **Consulta de identidad vía foto biométrica**: es un servicio que el Registro Civil vende a bancos y financieras con convenio y cuesta $0.15-0.80 por consulta, según el tipo. No es público para startups.
- **Datos matrimoniales, defunción, filiación**: no hay API. Los certificados se sacan en línea (con cédula + pago) o presencial.
- Buros de crédito en EC (Equifax Ecuador, antes Credireport) sí tienen convenio y revenden validaciones. Datafast es un payment processor, no un bureau (corrección importante al briefing).

### A.10 Registro Mercantil (Función Judicial) y Notariado
- Registro Mercantil (dependiente de municipios / Función Judicial): inscripción de compañías, reformas, actas. **No digitalizado uniformemente.** Quito y Guayaquil tienen portales; provincias chicas siguen en papel.
- Notariado: cada notaría gestiona sus actas. No hay repositorio centralizado consultable. Las escrituras electrónicas son excepcionales.
- Huge oportunidad: **archivo notarial centralizado con búsqueda + firma electrónica** — hoy cuando buscas una escritura de hace 20 años llamas a la notaría, pagas copia certificada ($20-80), esperas días.

### A.11 ARCOTEL — Telecomunicaciones
- Homologación de equipos ("Tu Celular Legal"), títulos habilitantes, denuncias.
- **Datos abiertos de IMEI homologados**: hay dataset público — útil para e-commerce móvil que quiere validar antes de vender.

### A.12 ANT — Agencia Nacional de Tránsito
- Licencias, matrícula, citaciones, antecedentes de tránsito. Portal web con login. **No API.**
- Pagos de matrícula y SPPAT se hacen vía bancos adheridos.
- Huecos: consulta masiva de citaciones para empresas con flota (>20 vehículos), recordatorios de revisión técnica vehicular, integraciones con flotas logísticas.

### A.13 Municipios (Quito, Guayaquil, Cuenca)
- **Quito** (`pam.quito.gob.ec`): LUAE, patente, predial, uso de suelo, impuesto 1.5 por mil, permiso bomberos integrado. Portal unificado razonablemente funcional. **Sin API pública** — integraciones existen solo vía convenios bancarios.
- **Guayaquil** (`guayaquil.gob.ec`): tasa de habilitación, patente, predial, vía pública. Menos unificado que Quito.
- **Cuenca**: portal propio, con trámites dispersos.
- Huecos: **multi-sede** — una empresa con locales en 3 ciudades hoy gestiona permisos en 3 sistemas distintos. Esto es Enregla puro. (Ver Parte C.)

### A.14 Ministerio de Ambiente / SUIA
- Regularización ambiental (categorías I/II/III/IV dependiendo de impacto). Portal `suia.ambiente.gob.ec`. Firma electrónica obligatoria.
- Plazos reales: I (bajo impacto, registro ambiental) → 1-3 meses. IV (estudio de impacto ambiental) → 6-18 meses.
- Huecos: tracking centralizado de licencias ambientales vigentes + auditorías anuales, biblioteca de términos de referencia (TDR) reusables.

### A.15 Superintendencia de Bancos y SEPS
- Superintendencia de Bancos: consultas públicas de información financiera mensual de bancos/cooperativas grandes. No API.
- SEPS (`seps.gob.ec`): cooperativas de ahorro/crédito segmento 1-5. Datos públicos por trimestre en formato Excel. Hueco: dashboard comparativo en tiempo real de indicadores de solvencia/liquidez de cooperativas (hoy se hace en Excel).

### A.16 SENADI — Propiedad Intelectual
- Registro de marca, patente, derecho de autor. Portal `propiedadintelectual.gob.ec` con trámites en línea.
- Costo marca: ~$208 solicitud + ~$54 título = $262 por clase + 1 clase = ~$400-600 con abogado.
- Plazo oficial marca: 4-6 meses; en la práctica 8-14 meses.
- Huecos: monitoreo de marca (alertas cuando alguien publica una solicitud similar en la Gaceta — hoy los estudios lo revisan manualmente con interns), gestión de portafolios de marca multi-clase / multi-país Andino.

### A.17 Superintendencia de Protección de Datos Personales (LOPDP)
- **Esto es crítico para 2026.**
- La **LOPDP** entró en vigor el 26 de mayo de 2021. El reglamento ejecutivo se publicó el 13 de noviembre de 2023.
- La **Superintendencia se estableció el 23 de abril de 2024**; Superintendente: Fabrizio Peralta Díaz.
- Requisitos clave:
  - **Registro Nacional de Protección de Datos Personales**: responsables del tratamiento deben registrar sus actividades.
  - **Delegado de Protección de Datos (DPO)** obligatorio para: sector público, entidades que procesen datos sensibles a gran escala (financieras, aseguradoras obligatorio).
  - Consentimiento: libre, específico, informado, inequívoco.
  - **Notificación de brechas**: 5 días a la autoridad, 2 días a encargados, 3 días a titulares si hay riesgo.
  - **Multas: 0.1%–1% del volumen de negocio del año previo**. Para una empresa con facturación $1M, eso es $1K–$10K por infracción; para $50M, $50K–$500K.
- Ecosistema de proveedores EC de compliance LOPDP está muy fragmentado: estudios jurídicos boutique ($800-3,000/mes consultoría), consultoras IT (Eclipsoft también ofrece LOPDP consulting), pero **no hay un SaaS vertical dominante**.
- Fuente: https://www.dlapiperdataprotection.com/index.html?t=law&c=EC

### A.18 Firma electrónica — proveedores oficiales EC
- 9 autoridades de certificación autorizadas. Ranking comercial aproximado:
  - **Security Data** (`securitydata.net.ec`) — más usado en PYMEs. Firma $35-65/año.
  - **Uanataca Ecuador** (`uanataca.ec`) — parte de Namirial group. Firma desde $30/año, **API de firma remota**.
  - **ANF AC** (`anf.ec`) — internacional, eIDAS compliant, API integrable.
  - **Eclipsoft** — combinan firma + facturación electrónica, enfoque SME con producto "Eclipshot".
  - BCE (Banco Central del Ecuador) — el más barato (~$20-30) pero con UX pobre.
- Firma en token físico (P12 tradicional) sigue siendo dominante. Firma en la nube (remota) es la tendencia 2025-2026 — Uanataca y ANF AC lideran con API.

---

## Parte B — Procesos estatales manuales con oportunidad de wrapper

Ordenados por dolor_mensual × volumen_usuarios (top abajo).

### B.1 Facturación electrónica para MSMEs
- **Estado competitivo**: saturado pero fragmentado.
  - Siigo-Contifico (43K usuarios, $14-352/año por plan), Alegra, Nubox, TributaSRI, Defontana, SIAP, Plus21, Mi Negocio Eficiente, y 200+ desarrolladores locales vendiendo "facturador" a contadores.
  - Eclipsoft combina firma + facturación.
- **Oportunidad real**: el commodity de emitir facturas está cubierto. Lo que no está: (a) **facturación para creadores de contenido / freelancers** (tienen RIMPE Emprendedor y sus flujos son distintos — un Stripe-for-Ecuador para LATAM freelancers es tesis viable), (b) **anexos automáticos** (ver B.2), (c) **reconciliación SRI ↔ banco ↔ ERP**.

### B.2 Anexos tributarios (ATS, REOC, IVA 31, RENTA)
- ATS (Anexo Transaccional Simplificado) es mensual, obligatorio para agentes de retención. Contadores cobran $50-200/mes por preparar, usan DIMM desktop.
- **Punto de dolor extremo**: cargar un ATS con 1,500 comprobantes en DIMM puede tomar 2-4 horas (bugs, cuelgues, XML roto). Todos los contadores de Ecuador lo sufren.
- **Oportunidad**: **ATS-as-a-Service** automático a partir de comprobantes electrónicos recibidos en el buzón SRI. La parte novedosa es que hoy nadie centraliza el buzón SRI de un cliente automáticamente; obligan al contador a que el cliente le reenvíe los XML. Un SaaS que se conecte con el ambiente del SRI (ver A.1) y jale comprobantes recibidos en tiempo real → genera ATS automáticamente → presenta → gana 200K contadores en EC.

### B.3 Declaraciones de impuestos automáticas (IVA, Renta RIMPE)
- Declaración IVA mensual: 200K+ contribuyentes RIMPE Negocio Popular, millones de regímenes normales.
- Hoy se hace con Excel → DIMM → portal. Error-prone.
- Oportunidad: declaración **1-clic** derivada de la data que ya está en SRI (ventas autorizadas + compras recibidas). El SRI ya tiene los datos; solo falta una capa UX encima.

### B.4 Firma electrónica ciudadana
- Certificado digital: hoy cuesta $30-80/año, requiere trámite, token físico o archivo P12.
- Estado entrega **FirmaEC** (firma electrónica gratuita para ciudadanos desde 2021 vía Mintel) pero la UX es terrible y no acepta todas las integraciones.
- Oportunidad: **broker de firma** que orqueste FirmaEC + proveedores privados (Uanataca, ANF AC) en una API única. Ya existe parcialmente (Eclipsoft Eclipshot) pero con UX limitada y para casos específicos. Enregla podría integrarlo nativamente (ver C.3).

### B.5 Permisos municipales (LUAE, uso de suelo, patente)
- LUAE Quito: online razonable pero requiere 4-8 documentos (RUC, patente, bomberos, uso suelo, ambiental si aplica) — cada uno de otra institución. Costo oficial $80-600. Consultoras cobran $200-1,500.
- Oportunidad: **onboarding multi-municipio para empresas con >3 locales**. Enregla fit perfecto (ver C.1).

### B.6 Constitución de compañías (SAS)
- Constitución electrónica SAS vía Supercias desde 2020. Plazo 24-48h oficial, 5-15 días real.
- Competidores: estudios jurídicos tradicionales ($500-1,500), Gomas, IncorporarEC, Fincaempresas. Ninguno dominante.
- Oportunidad: **Ecuador Inc.** — Stripe Atlas para Ecuador. Compañía + RUC + cuenta bancaria + firma electrónica + primer mes de contabilidad en un flujo de 72h. Todo el unit economics funciona si se cobra $399-699 one-time.

### B.7 Actas de junta, reformas estatutarias, aumentos de capital
- Papel, notaría, Registro Mercantil. Costo $300-2,000 por acta dependiendo complejidad.
- Oportunidad: plataforma de **gobierno corporativo digital** (tipo Carta / Pulley para EC): cap table, actas firmadas electrónicamente, votaciones remotas. Mercado limitado a empresas medianas/grandes (~5K candidatas) pero ARR $1-5K/año.

### B.8 Inscripción y reporte ante Supercias
- Estados financieros anuales obligatorios (abril-mayo). Multas por no presentar. Hoy las compañías pagan a sus contadores $150-500 por armar y subir.
- Oportunidad: automatizar a partir del sistema contable (conector Contifico/Alegra/Nubox → Supercias XML).

### B.9 Propiedad intelectual SENADI
- Registro de marca: costo total $400-700 con abogado, plazo real 8-14 meses, 15-25% de rechazos.
- Oportunidad: **trademark-filing-as-a-service** con búsqueda de disponibilidad (Gaceta SENADI scrapeada) antes de presentar, armado automático de la clase Niza, flujo de oposiciones. Mercado: 10-15K marcas/año en Ecuador. ARR potencial $199-499 por marca registrada.

### B.10 Notificación sanitaria ARCSA
- Trámite recurrente para: productores de alimentos procesados, cosméticos, productos naturales, higiénicos.
- Hoy: consultores boutique cobran $500-2,500 por notificación, plazo 30-90 días.
- Oportunidad: SaaS para productores/importadores que gestione portafolio de productos + vencimientos de registro (5 años) + actualización de etiquetas RTE INEN + presentación online. Ver C.5 — natural fit Enregla.

### B.11 Compliance LOPDP
- Superintendencia operativa desde abril 2024, fiscalizando 2025-2026.
- Hoy: consultoras boutique ($800-3K/mes) + abogados LOPDP ($500-1,500 por proyecto).
- Oportunidad: **Vanta-for-LOPDP** — dashboard de cumplimiento, generador de contratos de tratamiento, mapa de tratamientos obligatorio, registro de brechas con plazos automáticos, DPO-as-a-Service a $149-499/mes para PYME. Ver C.4.

### B.12 Concurso preventivo / liquidación
- Proceso largo, caro, casi 100% manual. Baja recurrencia pero alto ticket. No es mercado de SaaS masivo.

### B.13 Teletrabajo y contratos MDT
- Registro en SUT, acuerdos, evidencia de modalidad. Hoy hojas de Excel.
- Oportunidad: compliance laboral continuo (ver C.6).

### B.14 Antecedentes penales y onboarding RRHH
- Para onboarding masivo de nuevos empleados: MDI antecedentes, IESS historial, ANT citaciones, referencias laborales.
- Oportunidad: **background-check-as-a-service** que orqueste los 4-6 data sources EC en una sola API. Mercado: RRHH de empresas >50 empleados, empresas de seguridad privada, plataformas gig (rappi, pedidosya, uber).

---

## Parte C — Enregla adyacencias: ¿hacia dónde extender?

Enregla hoy: compliance de permisos + PDFs + alertas de vencimiento para empresas. Stack React/TS + Supabase. 12 días de desarrollo, lo que implica foundation sólida pero pocos flujos verticalizados todavía.

Las 6 adyacencias candidatas, evaluadas:

### C.1 Gestión integral de permisos gubernamentales (LUAE, ARCSA, bomberos, MDI, ambiente)
- **Qué es**: de "Enregla te avisa cuando vence tu LUAE" a "Enregla te renueva tu LUAE". Agregar motor de trámites (RPA + colas + humanos-en-el-loop para subir documentos y firmar).
- **ARR**: $99-499/mes por empresa según # de permisos y # de sedes. Con 300 clientes = $300K-1.5M ARR.
- **Competencia**: consultoras que cobran $200-1,500 por trámite pero sin SaaS recurrente. **Nadie está construyendo el Mercury/Brex de permisos EC.** Unglamorous pero defensible.
- **Sinergia Enregla**: 10/10. Es la extensión natural de lo que ya hace.
- **Fricción**: operaciones humanas en el loop (gestores que firman con P12). No es puro SaaS; es SaaS + BPO. Margen 55-70% vs 85% SaaS puro.

### C.2 Compliance contractual con proveedores (Supercias + SRI + IESS status real-time)
- **Qué es**: cuando Enregla está integrada en una empresa grande, extender a *"verifica automáticamente a cada uno de tus proveedores, cada mes, que siga activo en SRI, al día con IESS, sin multas Supercias, sin conflictos judiciales."* Plataforma de **third-party risk management** tipo SupplyWisdom/Prevalent pero adaptada a EC.
- **ARR**: $199-999/mes por empresa según # de proveedores monitoreados. Target: >500 proveedores en una empresa mediana = $4-15K/año.
- **Competencia**: buros de crédito (Equifax Ecuador, Credireport) tienen data pero venden consultas transaccionales, no monitoreo continuo en SaaS. Hueco claro.
- **Sinergia Enregla**: 7/10. Es B2B compliance pero menos "permisos". El dato (Supercias, SRI, IESS) hay que conseguirlo/scrapearlo y mantenerlo.
- **Diferencial**: cruce con **Registro Deudores Alimentos (RDEP)** y **Listas PEP/OFAC**. Necesario para cumplimiento LAFT (sujetos obligados UAFE).

### C.3 Firma electrónica + archivo notarial
- **Qué es**: cada vez que Enregla genera un PDF, que se firme (1 o varias partes) y se archive con sellado de tiempo. Compete con Docusign LATAM, Signaturit, y el incumbent local Security Data/DatAgree.
- **ARR**: $29-99/mes por usuario. No es diferencial suficiente por sí solo.
- **Competencia**: saturada.
- **Sinergia Enregla**: 6/10 — feature, no producto independiente.
- **Veredicto**: integrar como feature (vía API de Uanataca o Eclipsoft) pero no es la adyacencia ganadora.

### C.4 Compliance LOPDP (protección de datos personales)
- **Qué es**: Vanta/Drata para LOPDP EC. Dashboards de cumplimiento, mapa de tratamientos, registros obligatorios, generador de contratos de tratamiento/cesión, gestor de consentimientos, workflow de derechos ARCO, automatización de respuestas a brechas con plazos (5/3/2 días), plantillas de políticas.
- **ARR**: $149-999/mes según tamaño de empresa y si incluye DPO virtual. 10K empresas EC >50 empleados con datos sensibles (salud, financieras, educación). Si captas 3% = 300 clientes × $299 = $1M ARR.
- **Competencia**: fragmentada. Consultoras jurídicas boutique sin producto recurrente, Eclipsoft con consulting básico, nadie tipo Vanta. **Ventana temporal óptima**: 2026-2028 mientras la Superintendencia entra en ritmo fiscalizador real.
- **Sinergia Enregla**: 8/10. Es compliance + alertas + PDFs (contratos, políticas, registros). Stack idéntico.
- **Upside**: plataforma horizontal que sirve también a Colombia (Habeas Data), Perú (LPDP), México — exportar cuando madure EC.

### C.5 Compliance sanitario multi-sede (ARCSA, bomberos, MDI por sede)
- **Qué es**: para cadenas (farmacias, restaurantes, retail, hoteles) con >5 sedes, gestionar permisos de funcionamiento de cada sede con sus ciclos propios. Renovaciones, inspecciones, checklist de requisitos, documentos por sede.
- **ARR**: $49-199/mes por sede. Cadena de 30 restaurantes = $900-6K/mes.
- **Competencia**: Excel + secretarias corporativas. Sin SaaS dominante.
- **Sinergia Enregla**: 10/10 — es Enregla x N sedes, agregando dimensión geográfica. Mínima refactorización del core.
- **Mercado**: cadenas retail/restaurant/farmacia en EC suman ~800-1,500 cuentas candidatas. ARR potencial $2-6M.

### C.6 Inspectoría laboral / MDT compliance
- **Qué es**: compliance laboral continuo — contratos vigentes, décimos al día, utilidades calculadas, auditoría MDT-ready, alertas de vencimiento de contratos a plazo fijo, gestión de vacaciones, reportes de siniestralidad laboral.
- **ARR**: $5-15/empleado/mes en tier alto (con compliance), $2-5 en tier bajo (solo alertas). Empresa de 100 empleados = $200-1,500/mes.
- **Competencia**: Kupi, Sasf, Sasser, Evolution, Siigo (nómina). Todos orientados a nómina/procesamiento, no a compliance laboral continuo. Hay ventana.
- **Sinergia Enregla**: 8/10. Es compliance + alertas + documentos. Lo nuevo: integrar con IESS (scraping), MDT SUT, y calculadoras laborales.
- **Riesgo**: RRHH es un vertical competitivo y con long sales cycles.

---

## Top 8 oportunidades — priorizadas (gov EC × Enregla)

Criterio: ARR potencial × hueco competitivo × fit con stack/DNA de Enregla × time-to-market.

### #1 — Enregla Multi-Sede: compliance de permisos por local para cadenas
- **Tesis**: extender Enregla core a cadenas con 5-500 sedes. Cada sede tiene su LUAE, ARCSA, bomberos, ambiental, predial, patente, uso de suelo con ciclos propios.
- **Por qué gana**: mínimo esfuerzo (es Enregla x N), ARR escala 10-30x por cuenta vs PYME de una sede, margen alto (SaaS puro), competencia = Excel, defensibilidad alta (datos + integraciones).
- **ARR 24 meses**: $500K-1.5M ARR factible.
- **Acción**: pilotar con 3-5 cadenas de restaurantes/farmacias.

### #2 — Vanta-for-LOPDP (compliance de protección de datos personales)
- **Tesis**: producto vertical de cumplimiento LOPDP con dashboards, registros, contratos, gestión de consentimientos, respuesta a brechas. Opcional: DPO-as-a-Service.
- **Por qué gana**: ventana regulatoria 2026-2028 (Superintendencia entrando en fase fiscalizadora), sin incumbente SaaS claro, multas 0.1%-1% del volumen = dolor real, mercado expandible a Colombia/Perú/México.
- **ARR 24 meses**: $700K-2M ARR factible.
- **Fuente regulatoria**: https://www.dlapiperdataprotection.com/index.html?t=law&c=EC

### #3 — ATS-as-a-Service + declaración automática
- **Tesis**: conectar buzón SRI (scraping autorizado con P12 del contador) → jalar comprobantes recibidos → generar ATS mensual + declaración IVA → presentar en 1 clic. Cobrar por empresa supervisada, $15-49/mes.
- **Por qué gana**: los 30-40K contadores en EC sufren DIMM mensualmente. Facturación electrónica está saturada, ATS no.
- **ARR 24 meses**: $400K-1M ARR.
- **Riesgo**: dependes de scraping de SRI (frágil).

### #4 — Ecuador Inc. (constitución + RUC + cuenta bancaria + firma + contabilidad)
- **Tesis**: Stripe Atlas para Ecuador. Flujo de 72h, precio fijo $399-699, luego $49-149/mes de mantenimiento (contabilidad básica + alertas).
- **Por qué gana**: alto intent del cliente, ticket decente, sin incumbente SaaS (estudios jurídicos caros y lentos). Fee one-time + upsell a Enregla core.
- **ARR 24 meses**: $300K-800K (mix one-time + recurring).

### #5 — Third-party risk monitoring (Supercias + SRI + IESS + RDEP + Listas)
- **Tesis**: para empresas grandes con muchos proveedores/clientes, monitoreo continuo de salud legal/tributaria. Cobrar por # proveedores monitoreados.
- **Por qué gana**: sujetos obligados UAFE (financieras, cooperativas, inmobiliarias, notarios, constructoras) tienen obligación legal de due diligence y hoy lo hacen en Excel. Alto ticket, bajo churn.
- **ARR 24 meses**: $500K-1.5M.

### #6 — Trademark & IP monitor (SENADI)
- **Tesis**: presentación asistida de marcas + monitoreo continuo (Gaceta SENADI scrapeada) + oposiciones. Precio $199-499 por marca + $29/mes monitoring.
- **Por qué gana**: 10-15K marcas/año en EC, 1000+ estudios jurídicos pequeños que lo hacen a mano. Nicho pero alto margen.
- **ARR 24 meses**: $200K-500K.

### #7 — Background check API (MDI + ANT + IESS + RDEP)
- **Tesis**: API única para verificar candidatos/contratistas. Cobrar por consulta ($0.50-3) o suscripción ($99-499/mes).
- **Por qué gana**: RRHH, seguridad privada, plataformas gig. Hueco claro; hoy se hace manual. Construcción liviana: orquestación + UX.
- **ARR 24 meses**: $250K-700K.

### #8 — Alertas tempranas SERCOP + inteligencia de licitaciones
- **Tesis**: dashboard de licitaciones filtradas por sector, región, monto; matching con el catálogo del proveedor; análisis histórico de adjudicaciones y red de ganadores.
- **Por qué gana**: proveedores del Estado (30K+ RUP activos) pagan para no perder licitaciones relevantes. Hay ecosistema pero fragmentado (LicitacionesEC, varios consultores).
- **ARR 24 meses**: $200K-600K.
- **Menor fit con Enregla DNA** — va al 8 por eso.

---

## Notas metodológicas y de fuentes
- APIs oficiales verificadas: WSDLs SOAP del SRI (recepción y autorización de comprobantes electrónicos) son los únicos endpoints de grado producción consumibles directamente.
- Todo lo demás en Parte A asume scraping + firma electrónica P12 delegada del cliente (patrón estándar en Ecuador para cualquier SaaS que "se integre" con el Estado).
- El dataset Catastro RUC del SRI (datos abiertos, CC BY 4.0) es el recurso gratis más valioso para cualquier producto B2B EC.
- Fuente principal LOPDP: DLA Piper Data Protection Report — Ecuador (https://www.dlapiperdataprotection.com/index.html?t=law&c=EC).
- Fuente SRI facturación: https://www.sri.gob.ec/facturacion-electronica
- Fuente SENAE/Ecuapass: https://ecuapass.aduana.gob.ec
- Fuente MDT/SUT: https://sut.trabajo.gob.ec
- Fuente ARCSA: https://www.controlsanitario.gob.ec/
- Fuente Supercias: https://www.supercias.gob.ec/portalscvs/
- Fuente proveedores firma: Security Data, Uanataca (`uanataca.ec`), ANF AC (`anf.ec`), Eclipsoft (`eclipsoft.com`).
