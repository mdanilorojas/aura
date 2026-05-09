# Iteración 5 — Competencia y moat defendible

**Fecha:** 2026-05-08
**Propósito:** para cada uno de los 13 candidatos shortlisted en iters 01–03, mapear exhaustivamente competidores directos, indirectos, productos internacionales expandibles, OSS, movimientos recientes de YC/PH/Betalist, y concluir dónde hay **gap defendible** vs. **saturación**. Incluye matrix competitiva y ranking compuesto.
**Sesgo:** pesimismo realista. Si el incumbente internacional (Vanta, DocuSign, Stripe, Zoho, Shopify apps, Intuit, QuickBooks) puede apretar un botón y cubrir el nicho, lo marco como alerta roja. Si el moat depende de conocimiento regulatorio local imposible de replicar desde San Francisco en 12 meses, lo marco como defendible.
**Metodología:** rúbrica de 7 dimensiones por candidato (directos, indirectos, internacionales expandibles, OSS, YC/PH recientes, moat-type, gap-type). Cierre con scoring compuesto.

---

## 0. Rúbrica de evaluación

Cada candidato se puntúa en dos ejes:

- **Defensibilidad (1–5):** ¿cuánto tiempo le toma a un competidor copiar el producto? 1 = un dev clona en una semana. 5 = años de moat (regulatorio, data propietaria, network effects, switching costs institucionales).
- **Anti-saturación (1–5):** ¿cuán vacío está el campo? 1 = categoría con 50 jugadores peleando. 5 = desierto, 1 o 2 jugadores legacy sin producto moderno.

**Score compuesto = defensibilidad + anti-saturación (1–10).**

Los **moat types** que considero:
- **Regulatorio:** conocimiento de ley local, relaciones con auditores, licencias.
- **Data propietaria:** dataset recolectado por uso que no se puede reconstruir trivialmente.
- **Red:** más usuarios → más valor (marketplaces, herramientas colaborativas).
- **UX:** ventaja puramente de diseño (copiable pero solo si el copión es igualmente bueno, lo cual no pasa).
- **Distribución:** canal owned (contadores, cámaras, partners, comunidad).
- **Switching costs:** una vez implementado, salirse duele (integraciones, historial, training).

Los **tipos de gap**:
- (a) **Nadie lo ha hecho bien** — hay demanda, la oferta es fea/legacy.
- (b) **Mercado muy pequeño para incumbente grande** — Vanta/Zoho no lo toca porque no cierra su P&L.
- (c) **Requiere conocimiento regulatorio local** — un dev en SF no puede interpretar NAC-DGERCGC25-00000017 en 3 meses.
- (d) **Problema nuevo** — la ley/tech apareció hace <24 meses y aún nadie reaccionó.

---

## 1. LOPDP-in-a-box / Vanta-for-LOPDP

### 1.1 Competidores directos (mismo problema, mismo target)

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Eclipsoft (consultoría LOPDP)** | eclipsoft.com | no público, cotización | Combina firma electrónica + consultoría. Gente seria, pero sin SaaS recurrente de cumplimiento. |
| **Orizontel consultoría** | orizontel.ec | USD 500–3,000 por proyecto + retainer | Publicaron la guía LOPDP más citada. Servicio 100% humano. |
| **In-Iure** | in-iure.com | ~USD 800–2,500/mes retainer | Estudio jurídico enfocado en corporativo + privacidad. Documentan sanciones SPDP. |
| **Novigotek** | novigotek.com | retainer | Consultora IT con módulo LOPDP. No es SaaS. |
| **StatusEC** | statusec.com.ec | retainer | Consultora pequeña, pero activa en LOPDP. |

**Veredicto directos:** no hay SaaS vertical dominante en Ecuador. Todos son consultorías boutique con humanos en el loop. Oferta actual es **servicio profesional**, no producto.

### 1.2 Competidores indirectos

- **Excel + Google Drive + plantillas de abogado** (status quo del 90% de PyMEs).
- **Consultoras jurídicas generalistas** (Pérez Bustamante, Corral Rosales, Robalino, Sphere Legal Global) — venden hora-abogado, no producto.
- **Fielweb** — compendio legal ecuatoriano; lee leyes pero no opera cumplimiento.
- **Adobe Sign / DocuSign** (para guardar consentimientos) — no cubre el registro de actividades ni DPIAs.
- **OneTrust / TrustArc** — dominantes GDPR global; no tienen módulo LOPDP Ecuador y su pricing es enterprise (USD 10K–100K/año).

### 1.3 Productos internacionales expandibles

| Producto | Riesgo de entrada LATAM |
|---|---|
| **Vanta** | ALTA. Cubre GDPR y 19+ USDP states. LOPDP Ecuador es copy-paste conceptual desde GDPR con matices. Vanta podría agregarlo en un sprint si decide. **No lo ha hecho aún** (mayo 2026). |
| **Drata** | ALTA. Mismo caso que Vanta, más agresivo con nuevos frameworks. |
| **Secureframe** | MEDIA. Más enfocado en SOC2/ISO. |
| **OneTrust** | MEDIA. Ya tiene módulo LFPDPPP México y LGPD Brasil. LOPDP Ecuador es natural extensión. Pricing enterprise los excluye del PyME. |
| **TrustArc** | MEDIA. Similar a OneTrust. |
| **Securiti.ai** | ALTA. Cubre muchas privacy laws a nivel técnico. Motor genérico. |
| **DataGrail** | BAJA. Foco USA. |
| **Osano** | MEDIA. Cookie consent líder, expandiendo. |

### 1.4 Open source / GitHub

- **privacyops/privacy-request-toolkit** — genérico GDPR.
- **osohq/oso** — policy-as-code, no privacy-specific.
- **clarity/clarity** (Microsoft) — session replay con privacy, tangencial.
- **FOSSA privacy scanner** — para OSS licensing, no datos personales.
- **compliant-llm** (YC W26) — data loss prevention para LLMs, tangencial.
- **Ningún OSS LOPDP-específico** existe.

### 1.5 YC / Product Hunt / Betalist recientes

- **Oneleet (YC $33M)** — SOC2/ISO, no privacy laws LATAM.
- **Probo (YC)** — SOC2/ISO.
- **Complir, Archon, ComplyDo** — FedRAMP y compliance adyacente.
- **Golf (YC, shadow AI)** — DLP para AI.
- **Clearly AI** — privacy in engineering, GDPR-centric.
- **No he encontrado ningún YC W25/S25/F25/P26 específico para LOPDP latam.**

### 1.6 Moat disponible

- **Regulatorio: 5/5.** La LOPDP + reglamento ejecutivo + resoluciones SPDP son 400+ páginas de texto ecuatoriano específico. Las sanciones LIGAPRO/FEF sentaron jurisprudencia. Un producto que "traduzca" correctamente esto al workflow de una PyME construye moat por conocimiento interpretativo.
- **Data propietaria: 3/5.** El dataset de tratamientos típicos por industria + plantillas de DPIA + respuestas a brechas ya vividas es acumulable con cada cliente.
- **Red: 1/5.** No hay network effects.
- **UX: 4/5.** La incumbente es un PDF de Word. Cualquier producto con UI decente gana 80% del battle.
- **Distribución: 4/5.** Canal natural: estudios jurídicos + cámaras de comercio + contadores + proveedores de firma electrónica.
- **Switching costs: 4/5.** Una vez cargado el Registro de Actividades + DPIAs + contratos + consentimientos, migrar es costoso.

### 1.7 Tipo de gap

**(c) + (d)** — requiere conocimiento regulatorio local fresco (ley promulgada 2021, sanciones 2025, reglamento operativo 2023). Un extranjero no puede interpretar "infracción grave con mitigantes" sin abogado ecuatoriano.

### 1.8 Scoring

- **Defensibilidad: 4/5** (gran ventaja regulatoria, pero Vanta podría entrar en 18 meses si decide).
- **Anti-saturación: 5/5** (no hay SaaS vertical, todo es consultoría).
- **Score compuesto: 9/10.**

### 1.9 Alerta roja

**Vanta podría entrar en 2027.** No es certeza pero es posible. Es el único candidato del top que tiene riesgo de "incumbente internacional apretando botón". Si gana Vanta Ecuador, el moat queda solo en distribución local. Ventana de ejecución: 12–24 meses desde hoy.

---

## 2. Radar anulaciones SRI + ATS-as-a-Service

### 2.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **DIMM Formularios (SRI oficial)** | sri.gob.ec | gratuito | Desktop Java obligatorio. Odiado. No tiene alertas de anulación. |
| **Siigo Contífico — módulo ATS** | siigo.com/ec | USD 352–567/año | Genera XML ATS pero no automatiza anulaciones ni alerta cortes. |
| **Alegra** | alegra.com | USD 12–50/mes | Genera ATS; la UX de anulaciones es reactiva, no preventiva. |
| **Plus21 / ContifyPlus** | plus21.com | USD 20–80/mes | Facturación + anexos. Interfaz de 2008. |
| **Mi Negocio Eficiente** | minegocioeficiente.com | USD 10–40/mes | SRI focused, UX pobre. |
| **TributaSRI** | tributasri.com | USD 15–30/mes | Nicho contadores independientes. |
| **Eclipsoft EclipShot** | eclipsoft.com | cotización | Facturación + firma. No tiene ATS intelligence. |

**Veredicto directos:** el commodity de emitir facturas y ATS está cubierto por 200+ desarrollos locales. El gap específico es (a) **alerta preventiva** antes del día 10 y (b) **ATS automático** desde buzón SRI.

### 2.2 Competidores indirectos

- **Contadores independientes** cobrando USD 50–200/mes por preparar ATS manualmente.
- **Excel + DIMM** (status quo extendido).
- **WhatsApp entre contador y cliente** para coordinar comprobantes pendientes.
- **FirmaEC + portal SRI directo** (usuarios avanzados que evitan software).

### 2.3 Productos internacionales expandibles

- **Ninguno directo.** El ATS es un anexo 100% ecuatoriano. No hay riesgo Vanta/Intuit aquí.
- **Contpaqi / SAT México / Alegra Colombia** son análogos regionales pero no tocan SRI EC.
- **Heru (YC)** se enfoca en SAT México para contribuyentes personas físicas. Podría expandir a EC pero no es su prioridad 2026 (su deck público apunta a Colombia y Perú).

### 2.4 Open source / GitHub

- **Open-Factura** (github.com/jybaro/open-factura) — lib JS para firmar XML y enviar a SRI. Útil como base técnica pero no producto.
- **facturacion-electronica-ecuador** (múltiples repos abandonados).
- **pysri** — cliente Python para SRI, mantenido por 1 dev.
- **No hay OSS ATS automation** en GitHub.

### 2.5 YC / PH recientes

- **Heru (YC S22)** — SAT México, creciente.
- **Plutto (YC)** — KYC LATAM.
- **Meru (YC)** — Aftermarket auto LATAM.
- **Ninguno YC 2024–2026 ataca ATS Ecuador específicamente.**

### 2.6 Moat disponible

- **Regulatorio: 5/5.** NAC-DGERCGC25-00000017 + XSD 2.32 + WSDLs SOAP + XAdES-BES con P12 = barrera de entrada técnica-legal alta.
- **Data propietaria: 2/5.** Cada cliente aporta sus comprobantes pero el valor se mantiene a nivel empresa individual.
- **Red: 1/5.**
- **UX: 4/5.** El estándar competidor es DIMM Java. Cualquier producto web moderno gana visualmente.
- **Distribución: 5/5.** Canal naturalísimo = contadores independientes (~30–40K en EC); cada contador maneja 20–80 clientes. Modelo white-label o per-seat en contador es extremadamente escalable.
- **Switching costs: 3/5.** Una vez cargado histórico, migrar implica reconciliar.

### 2.7 Tipo de gap

**(a) + (c).** El dolor existe, la oferta es legacy, el conocimiento regulatorio es barrera.

### 2.8 Scoring

- **Defensibilidad: 4/5.**
- **Anti-saturación: 3/5** (hay ~10 productos locales que cubren ATS tangencialmente; ninguno hace el "radar" preventivo).
- **Score compuesto: 7/10.**

### 2.9 Alerta

Siigo (dueño de Contífico) es el incumbente. Si se da cuenta del gap y agrega "radar de anulación + notificaciones" en Q3/Q4 2026, captura el mercado instalado. Ventana: 9–12 meses.

---

## 3. Enregla Multi-Sede

### 3.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Enregla (el propio proyecto actual)** | — | — | Ya existe, pero para 1 sede. |
| **Excel + SharePoint de una secretaria** | — | gratis | Status quo del 80% de cadenas. |
| **Ninguno SaaS vertical con multi-sede EC.** | — | — | — |
| **Smartsheet / Monday con plantilla de compliance** | smartsheet.com | USD 9–19/user/mes | Usado por cadenas grandes que no encuentran vertical. |
| **SafetyCulture (iAuditor)** | safetyculture.com | USD 19–35/user/mes | Inspecciones y checklists; usado en retail y farmacia EC. No cubre renovaciones ni workflow de permisos. |

**Veredicto directos:** **desierto.** Nadie construyó "Compliance-HQ-multisede" para cadenas LATAM.

### 3.2 Competidores indirectos

- **Consultoras de compliance** que cobran USD 500–3,000 por local en gestión de renovaciones.
- **Abogados internos / gerentes de operaciones** llevando Excel por sede.
- **Workflows ad-hoc en WhatsApp Business** entre gerentes de sede y corporativo.

### 3.3 Productos internacionales expandibles

- **LogicGate, MetricStream, ServiceNow GRC, Archer (RSA)** — enterprise GRC. USD 100K+/año. No miran PyME ni LATAM.
- **Resolver, AuditBoard** — auditoría interna, foco USA.
- **Compliance.ai** — regulatory intelligence, no orquestación de trámites.
- **Riesgo de entrada directa: bajo.** El dolor es local (LUAE Quito, ARCSA, bomberos por municipio) y el incumbente global no tiene vocación PyME-LATAM.

### 3.4 Open source

- **Nada directamente aplicable.** Hay OSS de compliance genérico (Eramba, OpenGRC) pero no resuelve trámites por sede LATAM.

### 3.5 YC / PH recientes

- **Scout (YC)** — SIS (school info system); tangencial por ser "multi-site".
- **Albiware (YC)** — contractors damage repair, multi-site operational.
- **Nadie directamente.**

### 3.6 Moat disponible

- **Regulatorio: 5/5.** Conocer los plazos, requisitos, validadores y ciclos de LUAE Quito + LUAE Guayaquil + LUF Cuenca + ARCSA + bomberos por ciudad es infinitamente tedioso y acumulable.
- **Data propietaria: 5/5.** Dataset de "qué permisos aplican a un restaurante en Samborondón con venta de alcohol" es propietario por uso.
- **Red: 2/5.** Cadenas no se benefician entre sí directamente; sí hay benchmark data si se agrega.
- **UX: 4/5.** El estándar es Excel.
- **Distribución: 4/5.** Partners naturales: cámaras, asociaciones de franquicias (AEF), proveedores ERP (Siigo, SAP B1).
- **Switching costs: 5/5.** Una vez cargados 300 locales + histórico + roles + calendarios, migrar es proyecto de 6 meses.

### 3.7 Tipo de gap

**(a) + (b) + (c).** Oferta es Excel, mercado muy pequeño para incumbente global, conocimiento regulatorio local brutal.

### 3.8 Scoring

- **Defensibilidad: 5/5.**
- **Anti-saturación: 5/5.**
- **Score compuesto: 10/10.**

### 3.9 Alerta

**Ninguna inminente.** El riesgo es interno: ejecutar con operaciones (humanos en el loop para subir docs y firmar con P12) correctamente, margen 55–70% no 85% SaaS puro. Pero la ventana es enorme.

---

## 4. IESS Auto-Aviso

### 4.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Portal IESS oficial** | iess.gob.ec | gratis | Estándar obligatorio. Captcha, caídas, UX 2005. |
| **NóminaSimple** | nominasimple.ec | USD 2–3/empleado/mes | Genera planillas y exporta; aviso IESS es copy-paste. |
| **Nómina360** | nomina360.com.ec | similar | Idem. |
| **NominApp** | nominapp.one | similar | Idem. |
| **Kupi** | kupi.cl (con presencia EC) | USD 4–6/empleado/mes | Chileno, mejor UX, no automatiza IESS. |
| **Siigo / Contífico módulo nómina** | siigo.com/ec | USD 352–567/año | Genera planilla, avisos siguen manuales. |
| **Cobber (Resultec)** | resultec.com.ec | — | Local EC. |
| **Sasf / Dynasoft / Zurita / Dataspir** | — | — | Legacy suites. |

**Veredicto directos:** ninguno automatiza el aviso IESS de entrada/salida. Todos dejan al usuario saltar al portal. **Hueco claro.**

### 4.2 Competidores indirectos

- **Asistente RRHH humana** que hace los avisos en el portal a mano.
- **Contadores independientes** que facturan "gestión IESS" como servicio aparte.
- **Excel + copy-paste.**

### 4.3 Internacionales expandibles

- **Deel, Rippling, Remote, Ontop, Cercli** — contratistas/gig cross-border. Cubren Ecuador pero no hacen el aviso IESS nativo. No es su prioridad (nómina formal local es un mercado chico).
- **Payflow (YC)** — earned-wage access. No toca IESS.
- **Riesgo de entrada: bajo.** El IESS Ecuador es tan específico que ningún global lo va a priorizar.

### 4.4 Open source

- **Nada mantenido.** Hay scrapers IESS en GitHub (RPA Selenium) que duran 2–3 meses antes de que IESS rompe el selector.

### 4.5 YC / PH recientes

- **Conta Simples (Brasil YC)** — contable PJ Brasil.
- **Nadie toca IESS EC.**

### 4.6 Moat disponible

- **Regulatorio: 5/5.** Reglas de avisos, multas, códigos de planilla son específicas EC.
- **Data propietaria: 2/5.** Poca acumulación.
- **Red: 1/5.**
- **UX: 3/5.**
- **Distribución: 5/5.** Canal = contadores y software de nómina existente (plug-in).
- **Switching costs: 2/5.** Es commodity si se resuelve solo el aviso; alto si se vuelve suite de RRHH completo.

### 4.7 Tipo de gap

**(a) + (c).** Todos lo sufren, nadie lo resolvió, requiere tolerar que IESS rompa selectores mensualmente.

### 4.8 Scoring

- **Defensibilidad: 3/5** (el scraping es frágil; defensibilidad viene de mantenerlo vivo).
- **Anti-saturación: 4/5** (~8 suites de nómina pero ninguna automatiza IESS).
- **Score compuesto: 7/10.**

### 4.9 Alerta

Si IESS publica una API oficial en 2026/2027 (ha estado prometiendo), el moat colapsa porque cualquier suite activa de nómina integrará directo. Ventana 12–18 meses.

---

## 5. Facturador RIMPE móvil

### 5.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Facturero Móvil** | factureromovil.com | USD 5–15/mes | App móvil líder para RIMPE. UX aceptable pero no delightful. |
| **Perseo** | perseo.ec | USD 5–15/mes | App móvil, enfoque emprendedor. |
| **SRI Ecuador app oficial** | — | gratis (limitada) | Sólo consulta, no emisión completa. |
| **Alegra app** | alegra.com | USD 12+/mes | Suite completa, móvil aceptable. |
| **Contífico mobile** | contifico.com | bundle | Más pesado, no RIMPE-first. |
| **Facturasmart** | facturasmart.ec | USD 10–25/mes | Web principalmente. |
| **SolvexSoft** | — | USD 15/mes | Web. |

**Veredicto directos:** ~10 players locales, commodity, pricing floor ya bajo (USD 5). Difícil ganar por precio, posible ganar por UX + distribución.

### 5.2 Competidores indirectos

- **WhatsApp Business + talonario de notas de venta físicas.**
- **Plantillas Word/Excel + firma del contador.**
- **Contador que emite por el cliente a demanda.**

### 5.3 Internacionales expandibles

- **Stripe** — no tiene facturación SRI EC.
- **Zoho Invoice** — no integrado SRI.
- **Wave, FreshBooks, Square Invoicing** — no SRI.
- **Riesgo entrada: bajísimo.** SRI EC es una complicación técnica que ningún global quiere.

### 5.4 Open source

- **open-factura** (nodejs) — base técnica.
- **dian-colombia** (equivalente Colombia) — modelo mental similar.

### 5.5 YC / PH recientes

- **Heru (YC)** — México, no EC.
- **Nada nuevo PH para facturación EC.**

### 5.6 Moat disponible

- **Regulatorio: 4/5** (ya implementado por todos).
- **Data: 2/5.**
- **Red: 1/5.**
- **UX: 5/5** — es el único eje donde se puede ganar. Un UX/UI designer tiene ventaja real aquí.
- **Distribución: 3/5.** Influencers de emprendimiento, TikTok financiero, cámaras.
- **Switching: 2/5.** Migrar a otro facturador es bajísimo.

### 5.7 Tipo de gap

**(a) solamente.** Mercado saturado pero existente, dolor resuelto parcialmente, hueco solo en UX.

### 5.8 Scoring

- **Defensibilidad: 2/5.**
- **Anti-saturación: 2/5.**
- **Score compuesto: 4/10.**

### 5.9 Alerta

**SATURACIÓN.** Es el candidato más saturado del shortlist. No recomendado a menos que haya un wedge específico (por ejemplo "facturador + link-in-bio + checkout" como Oportunidad 43 de iter 2).

---

## 6. Shopify/Tiendanube → SRI sync

### 6.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Pardux** | pardux.com | USD 30–60/mes | Es el único jugador activo explícito en este gap. Documenta limitaciones de Shopify EC. |
| **Alegra App en Shopify** | alegra.com | incluido en Alegra | Sincroniza ventas Shopify → Alegra. Cobertura parcial (pedidos, no devoluciones). |
| **Siigo Shopify connector** | siigo.com/ec | incluido | Sí sincroniza; UX típica Siigo. |
| **Tiendanube integraciones locales** | — | varios | Algunos developers individuales. |
| **ContifyEC / plug-ins de tercero** | — | cotización | Implementadores locales. |

**Veredicto:** muy poco. **1 jugador visible (Pardux).** Los grandes (Alegra, Siigo) lo tienen como feature secundaria.

### 6.2 Competidores indirectos

- **Doble digitación manual** por el contador.
- **Zapier custom workflow** con fallos por IVA/retenciones.
- **Excel CSV mensual + importar a Siigo.**

### 6.3 Internacionales expandibles

- **Shopify nativo** — no soporta SRI EC (jurisdicción micro para ellos).
- **A2X, Link My Books, Taxdome** — connectors Shopify → QuickBooks/Xero/otros. No tocan SRI.
- **Avalara** — sales tax automation USA/EU. No Ecuador.
- **Riesgo entrada: medio.** Si Shopify decide construir connectors oficiales SRI (como lo hicieron con Brasil), los locales pierden. Pero improbable en 24 meses.

### 6.4 Open source

- **shopify-sri-connector** — varios repos pequeños, abandonados.
- **open-factura + webhook Shopify** — receta técnica obvia pero no empaquetada.

### 6.5 YC / PH recientes

- **Pipe17, Cin7, Shiphero** — commerce ops internationally.
- **Nada EC específico.**

### 6.6 Moat disponible

- **Regulatorio: 5/5.**
- **Data: 3/5.** Histórico de mapping SKU → partida contable.
- **Red: 1/5.**
- **UX: 4/5.**
- **Distribución: 4/5.** Canal = App Store de Shopify (CAC bajísimo si ranking), comunidad de merchants EC, contadores especializados en e-commerce.
- **Switching: 4/5.** Ya migrado, tiene retention alta.

### 6.7 Tipo de gap

**(a) + (b) + (c).** Mercado chico para Shopify, dolor real, conocimiento local.

### 6.8 Scoring

- **Defensibilidad: 4/5.**
- **Anti-saturación: 4/5** (1 competidor directo activo).
- **Score compuesto: 8/10.**

### 6.9 Alerta

**Riesgo medio:** Shopify Markets Plus está expandiendo a Brasil y México con facturación nativa; LATAM small markets podrían recibir lo mismo en 2027–2028. Pero improbable para Ecuador en ventana 12–24 meses.

---

## 7. Dashboard obligaciones PyME EC

### 7.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Enregla (vertical permisos)** | — | actual | Cubre permisos pero no obligaciones tributarias. |
| **Siigo Contífico — calendario tributario** | siigo.com/ec | bundle | Calendario tributario básico, no integra LOPDP/ARCSA/IESS. |
| **Fielweb — calendario** | fielweb.com | USD 30–100/mes | Calendario jurídico, no operativo. |
| **Tus Trámites Ecuador** | tustramitesecuador.com | content + consultoría | Blog + consultoría, no producto. |
| **Ninguno dashboard unificado real.** | — | — | — |

**Veredicto:** desierto parcial. Cada vertical tiene su propio mini-calendario; nadie consolida.

### 7.2 Competidores indirectos

- **Contador + Excel con fechas.**
- **Google Calendar compartido del gerente.**
- **WhatsApp del contador avisando un día antes.**

### 7.3 Internacionales expandibles

- **Anrok, Avalara, TaxJar** — sales tax automation. No calendarios multi-obligación LATAM.
- **Compliance.ai** — regulatory intelligence, enterprise.
- **Riesgo: bajo.**

### 7.4 Open source

- **Nada directo.**

### 7.5 YC / PH recientes

- **Fixa, Inbound, Fieldguide** — compliance audit ops.
- **Nada EC-specific.**

### 7.6 Moat disponible

- **Regulatorio: 5/5.** Mapear SRI + IESS + LOPDP + Supercias + ARCSA + MDT + ANT + municipio + ambiente es un knowledge graph local.
- **Data: 4/5.** Cada cliente aporta perfil de obligaciones; el motor acumula plantillas por sector.
- **Red: 2/5.**
- **UX: 5/5.** Un calendario bonito + alertas accionables + playbook por obligación es cualitativamente diferente.
- **Distribución: 5/5.** Canal = contadores, gremios, cámaras, Instagram financiero EC.
- **Switching: 4/5.**

### 7.7 Tipo de gap

**(a) + (c).** Nadie consolidó, conocimiento local masivo.

### 7.8 Scoring

- **Defensibilidad: 4/5.**
- **Anti-saturación: 5/5.**
- **Score compuesto: 9/10.**

### 7.9 Alerta

**Ninguna inminente.** Es además un hub natural para upsell a otros módulos (IESS Auto-Aviso, Radar SRI, LOPDP). El candidato con más "opcionalidad" de plataforma.

---

## 8. ARCSA farmacias

### 8.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **SOFIA** | — | cotización | Sistema vertical farmacia, integrado con distribuidoras. Reportes ARCSA semi-manuales. |
| **Dimia** | — | cotización | Idem. |
| **FarmaSoft** | — | cotización | Legacy. |
| **Software propio de Fybeca/Sana Sana/Difare** | — | interno | Cadenas grandes tienen in-house. |
| **Cloud Medical / Nimbo-x** | cloudmedical.ec / nimbo-x.com | USD 30–150/mes | Enfoque consultorio + farmacia básica. |

**Veredicto:** segmentación clara. Cadenas grandes (Fybeca, Sana Sana, Difare, Farmacias Cruz Azul) tienen in-house. Farmacias independientes (~3,000–4,000 en EC) usan SOFIA/Dimia o Excel. El gap está en **farmacia independiente + reporte ARCSA-DE-2025-001-DASP**.

### 8.2 Competidores indirectos

- **Excel del regente farmacéutico.**
- **Consultor que reporta a mano mensualmente (USD 100–300).**
- **Hoja manual de controlados (requisito legal) + digitalización post-mortem.**

### 8.3 Internacionales expandibles

- **Pharmerica, McKesson tools** — USA, no EC.
- **Tracenet (Europa)** — trazabilidad controlados, no LATAM retail.
- **Riesgo: muy bajo.**

### 8.4 Open source

- **Nada relevante.**

### 8.5 YC / PH recientes

- **Truepill, CareRev, Alto Pharmacy** — US pharmacy tech.
- **Nada EC.**

### 8.6 Moat disponible

- **Regulatorio: 5/5.** Resolución ARCSA-DE-2025-001-DASP es específica, ciclo mensual, sanciones de cierre.
- **Data: 3/5.**
- **Red: 2/5.** Si agregan catálogo de medicamentos + interacciones, acumula valor.
- **UX: 4/5.**
- **Distribución: 3/5.** Canal = colegio de químicos farmacéuticos, distribuidoras (Leterago, Difare) que podrían white-label.
- **Switching: 4/5.** Regente farmacéutico no quiere re-entrenar.

### 8.7 Tipo de gap

**(a) + (c) + (d).** Resolución vigente desde enero 2025, nadie reaccionó con producto SaaS moderno.

### 8.8 Scoring

- **Defensibilidad: 4/5.**
- **Anti-saturación: 3/5** (SOFIA/Dimia existen pero son feos y parciales).
- **Score compuesto: 7/10.**

### 8.9 Alerta

**SOFIA/Dimia podrían agregar el módulo si se presionan.** Ventana 12–18 meses. Además, el mercado de farmacia independiente está consolidándose (cadenas comiendo a independientes), lo cual reduce TAM cada año.

---

## 9. Ecuador Inc. (Stripe Atlas EC)

### 9.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Gomas** | gomas.ec | USD 299–599 one-time | Constitución digital SAS. Activo. |
| **IncorporarEC** | incorporarec.com | USD 400–900 | Similar. |
| **Fincaempresas** | fincaempresas.com | USD 400–800 | Activo con notarios. |
| **Estudios jurídicos tradicionales** | varios | USD 500–1,500 | Dominantes, proceso manual. |
| **Supercias portal oficial (DIY)** | appscvs.supercias.gob.ec | ~USD 100 gov fees | Para quien se atreva. |

**Veredicto:** ~3 jugadores digitales + universo jurídico. Ninguno tiene el flujo "compañía + RUC + cuenta bancaria + firma electrónica + primer mes de contabilidad" integrado end-to-end.

### 9.2 Competidores indirectos

- **Abogados amigos/familiares.**
- **Paquetes consultivos** de Eclipsoft/Orizontel.
- **Cámaras de comercio** con ventanilla de constitución.

### 9.3 Internacionales expandibles

- **Stripe Atlas** — solo constituye en Delaware, no Ecuador. **No es competidor directo.** Es complemento si el founder decide también tener entidad USA.
- **Firstbase.io, Doola, Clerky** — Delaware/Wyoming. No Ecuador.
- **Mercury, Brex** — cuenta bancaria USA. No Ecuador.
- **LegalZoom** — USA LLC, no EC.
- **Riesgo entrada: muy bajo.** Ningún global quiere tocar constitución Ecuador.

### 9.4 Open source

- **Nada directo.**

### 9.5 YC / PH recientes

- **Morada Uno, Plutto, Conta Simples** — LATAM ops, no constitución EC.
- **Incorpore, Liveplan, ZenBusiness** — US small biz.
- **Hexa (YC W25)** — startup studio infra.
- **Nada EC.**

### 9.6 Moat disponible

- **Regulatorio: 5/5.** Supercias, SRI, Registro Mercantil, notarios, bancos = orquestación imposible de replicar desde fuera.
- **Data: 3/5.** Histórico de estatutos + plantillas + patrones de objeto social.
- **Red: 2/5.**
- **UX: 5/5.** El estándar es abogado en Word.
- **Distribución: 3/5.** Canal = aceleradoras EC (Kruger Labs, BID Lab, Buen Trip Hub), comunidades de founders EC, LinkedIn.
- **Switching: 5/5.** Una vez constituido con ellos y pagando contabilidad mensual, salirse es proyecto.

### 9.7 Tipo de gap

**(a) + (b) + (c).** Mercado suficientemente chico (~15–25K nuevas compañías/año) para que Stripe/LegalZoom no lo toquen. Conocimiento local alto.

### 9.8 Scoring

- **Defensibilidad: 4/5.**
- **Anti-saturación: 3/5** (3 jugadores locales visibles).
- **Score compuesto: 7/10.**

### 9.9 Alerta

**Stripe Atlas no entra a EC.** Pero Gomas/IncorporarEC podrían expandir su oferta (agregar contabilidad/firma) si alguien les despierta el apetito. Ventana 12–24 meses.

---

## 10. Third-party risk UAFE

### 10.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Equifax Ecuador (ex-Credireport)** | equifax.ec | cotización por consulta | Datos crediticios; no es UAFE compliance workflow. |
| **WorldCheck (Refinitiv/LSEG)** | lseg.com | USD 10K+/año | PEP/sanctions global. Muchos bancos EC lo usan. |
| **ComplyAdvantage** | complyadvantage.com | USD 5K+/año | AML/KYC global. |
| **Dow Jones Risk Center** | dowjones.com | enterprise | Similar. |
| **Buró de información crediticia** | — | varios | Data crediticia. |
| **Nadie con UAFE Ecuador específico.** | — | — | — |

**Veredicto:** hay vendedores de datos globales caros; nadie hace el workflow UAFE local (declaraciones, reportes de operaciones inusuales/sospechosas, políticas PLA/FT, capacitación).

### 10.2 Competidores indirectos

- **Oficial de cumplimiento en Excel** con listas UAFE descargadas mensualmente.
- **Consultoras AML boutique** (USD 1,500–5,000/mes retainer).
- **Abogados PLA/FT** con plantillas Word.

### 10.3 Internacionales expandibles

- **Sardine, Alloy, Persona, Unit21** — AML/fraud, foco USA + fintech. Podrían entrar pero su oferta es B2B-financiera no UAFE-Ecuador.
- **Plutto (YC)** — KYC LATAM; sí está expandiendo EC. **Competidor serio potencial.**
- **ComplyAdvantage / WorldCheck** — ya están en los bancos grandes.
- **Riesgo entrada: medio-alto.** UAFE sujetos obligados son muchos (financieras, cooperativas, inmobiliarias, notarios, constructoras, automotrices, casinos, casas de cambio) y Plutto/Sardine podrían agregar módulo EC.

### 10.4 Open source

- **elementary-compliance, openAML** — proyectos pequeños.
- **Sanction list feeds (OFAC, UN, EU)** — públicos, se pueden ingestionar.

### 10.5 YC / PH recientes

- **Plutto (YC)** — KYC LATAM.
- **Sardine, Alloy, Unit21, Roundtable** — AML/fraud.
- **Parcha (YC)** — AI para compliance bancario.

### 10.6 Moat disponible

- **Regulatorio: 5/5.** Normativa JPRF + resoluciones UAFE + manual de prevención son específicas EC.
- **Data: 5/5.** Cruce con Supercias + SRI + IESS + listas UAFE + RDEP + lista Clinton = dataset propietario acumulable.
- **Red: 3/5.** Si sujetos obligados comparten tipologías de ROS/RII, hay valor colectivo.
- **UX: 4/5.** Incumbente son Excel + PDFs.
- **Distribución: 4/5.** Canal = ASOBANCA, asociaciones de cooperativas, cámaras inmobiliarias, colegio de notarios.
- **Switching: 5/5.** Una vez implementado con debidas diligencias históricas, migrar es proyecto regulatorio.

### 10.7 Tipo de gap

**(a) + (b) + (c).** Oferta fragmentada, mercado interesante pero no masivo para global, conocimiento local.

### 10.8 Scoring

- **Defensibilidad: 5/5.**
- **Anti-saturación: 4/5.**
- **Score compuesto: 9/10.**

### 10.9 Alerta

**Plutto (YC) puede entrar en 2026–2027.** Ya está en KYC LATAM. Si agrega workflow de reporte ROS a UAFE EC, cubre. Ventana 12–18 meses. Riesgo medio-alto.

---

## 11. Inbound email API (patrón Resend)

### 11.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Postmark Inbound** | postmarkapp.com/inbound | desde USD 15/mes | Referente. Webhook JSON, spam filter. |
| **SendGrid Inbound Parse** | sendgrid.com | incluido | Feature secundaria. |
| **Mailgun Routes** | mailgun.com | incluido | Similar. |
| **CloudMailin** | cloudmailin.com | USD 10–100/mes | Especialista pero no evolucionó. |
| **SparkPost Relay** | sparkpost.com | enterprise | Bundle. |
| **ImprovMX** | improvmx.com | freemium | Forwarding, no parsing. |
| **Resend** | resend.com | no ofrece inbound todavía | **Hueco declarado.** |

**Veredicto:** **saturado con players legacy + hueco de "patrón Resend" efectivo.** Postmark es el mejor, pero UX es 2017, documentación densa, no tiene replay visual.

### 11.2 Competidores indirectos

- **IMAP + script casero** (cronjob que lee inbox).
- **Zapier Email Parser** — free pero primitive.
- **n8n self-hosted + IMAP node.**

### 11.3 Internacionales expandibles

- **Resend mismo** — es el más obvio; si deciden agregar inbound, el candidato muere. Su CEO (Zeno Rocha) ha comentado "coming soon" en Twitter desde 2023. **Alerta alta.**
- **AWS SES Inbound** — existe, UX/DX horrible.
- **Mailtrap** — enfoque testing, no runtime.

### 11.4 Open source

- **Haraka, Postfix, SpamAssassin** — mail servers OSS. Base técnica.
- **node-imap, mailparser** — libs JS.
- **mailgun-composer, postal-server** — self-hosted alternativas.
- **Mox (github.com/mjl-/mox)** — servidor mail Go all-in-one, creciendo.
- **Stalwart** — mail server Rust moderno.

### 11.5 YC / PH recientes

- **Resend (YC)** — outbound, podría agregar inbound.
- **Plain (YC)** — support inbox, tangencial.
- **Helper (YC)** — email support.
- **Keila, Bento** — ESPs indie.

### 11.6 Moat disponible

- **Regulatorio: 1/5.** Global.
- **Data: 2/5.** Routing rules acumulables.
- **Red: 1/5.**
- **UX: 5/5.** Es el ÚNICO moat real del patrón Resend. Hay espacio si se ejecuta 10x mejor.
- **Distribución: 3/5.** Canal = HN, Twitter dev, comunidades indie.
- **Switching: 3/5.** Cambiar de provider requiere reconfigurar DNS + webhooks + parsing.

### 11.7 Tipo de gap

**(a) puro.** Hay oferta, nadie la ha hecho bellamente. Sin barrera regulatoria.

### 11.8 Scoring

- **Defensibilidad: 2/5.** Replicable en 3–6 semanas por cualquier dev con AWS SES.
- **Anti-saturación: 2/5.** Tres incumbentes sólidos + Resend "coming soon".
- **Score compuesto: 4/10.**

### 11.9 Alerta

**Resend puede lanzar inbound en Q3/Q4 2026.** Si lo hace, el candidato está muerto al nacer. El founder (Zeno Rocha) tuiteó "inbound" como roadmap público en múltiples ocasiones. Ventana: 3–9 meses. **ALERTA ROJA.**

---

## 12. Property management LATAM

### 12.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Edifito** | edifito.ec | cotización | **4,000+ conjuntos, 1,500+ administradores, desde 2002.** Líder LATAM. Chileno-argentino con fuerte presencia EC/CL/PE/CO. |
| **TuQuotaAdmin** | — | USD 30–80/mes | Local EC, más pequeño. |
| **Soft-IA / ISAC** | isac.ec | cotización | Local EC. |
| **ConjuntoExpress** | — | USD 40–100/mes | |
| **Rezydenz, DeCoPropiedad** | — | USD 30–100/mes | |
| **Alude (Brasil)** | alude.com.br | USD 5–8/unidad | Fuerte en Brasil, no EC. |
| **Cambio** | cambio.co | cotización | LATAM (Colombia core). |
| **Neoresid** | neoresid.com.br | USD 2–5/unidad | Brasil. |

**Veredicto:** **competencia real consolidada.** Edifito es el incumbente LATAM con +20 años. Muchos pequeños locales. **No es desierto.**

### 12.2 Competidores indirectos

- **Excel + WhatsApp** (admin de 5–30 unidades).
- **Contador del conjunto.**
- **Administrador profesional** (persona que cobra 5–10% de alícuotas).

### 12.3 Internacionales expandibles

- **AppFolio, Buildium, DoorLoop** — USA rental management. No LATAM.
- **Yardi** — enterprise, caro.
- **TenantCloud** — US SMB.
- **Riesgo entrada: bajo.** USA foca en rental (landlord/tenant), no en HOA/condominio LATAM.

### 12.4 Open source

- **CondoManager, openBuilding** — proyectos pequeños.
- **Nada dominante.**

### 12.5 YC / PH recientes

- **Morada Uno (Mexico YC)** — real estate brokerage, no HOA.
- **Plan0 AI (YC P26)** — construction permits.
- **Spotlight Realty (YC)** — realtor ops.
- **Nada HOA-LATAM nuevo.**

### 12.6 Moat disponible

- **Regulatorio: 3/5.** Ley de Propiedad Horizontal Ecuador + similares en LATAM.
- **Data: 3/5.**
- **Red: 4/5.** Si agregas reserva de áreas + proveedores + marketplace de administradores, hay network effect.
- **UX: 4/5.** Edifito es funcional pero no elegante.
- **Distribución: 3/5.** Cámaras de administración, WhatsApp, referencias.
- **Switching: 5/5.** ALTÍSIMO. Migrar un conjunto de 200 unidades con 2 años de historia es un proyecto de 3 meses.

### 12.7 Tipo de gap

**(a).** Hay oferta; hueco de UX pero Edifito ya tiene base instalada masiva.

### 12.8 Scoring

- **Defensibilidad: 3/5.** Alto si captura base; medio si no.
- **Anti-saturación: 2/5.** Mercado real pero **Edifito es dominante**.
- **Score compuesto: 5/10.**

### 12.9 Alerta

**Edifito ya ganó el mercado LATAM estructuralmente.** Es como querer competir con QuickBooks en USA como founder solo. Posible pero requiere un wedge muy específico (por ejemplo "solo para conjuntos <30 unidades" o "WhatsApp-first" o "constructoras vendiendo a propietarios"). **SATURACIÓN ALTA.**

---

## 13. Voice AI recepcionista español

### 13.1 Competidores directos

| Producto | URL | Pricing | Comentario |
|---|---|---|---|
| **Retell AI** | retellai.com | USD 0.07–0.30/min + plan | Plataforma para crear voice agents. Multi-lenguaje. |
| **Vapi** | vapi.ai | USD 0.05–0.25/min + plan | Direct competitor Retell. |
| **Bland AI** | bland.ai | USD 0.09/min | Focus outbound/inbound calls. |
| **Synthflow** | synthflow.ai | USD 29–250/mes + usage | Similar. |
| **ElevenLabs Agents** | elevenlabs.io | bundle voices | Entró al juego 2024. |
| **Toma** | toma.com | ~USD 1,500/mes/dealer | Automotive vertical. |
| **Peppr AI** | peppr.ai | USD 500–2K/mes | Dental/restaurants. |
| **Lyra (YC)** | — | — | Vertical AI voice. |
| **Kinro** | kinro.ai | enterprise | Insurance. |
| **Sendblue** | sendblue.co | iMessage focus. | |
| **Simple AI, Twine, Terrakotta, Karumi** | — | — | Varios. |
| **Amigo** | — | — | Español-first emergiendo. |

**Veredicto:** **categoría más saturada del shortlist junto a inbound email.** Infraestructura (Vapi/Retell) es commodity; vertical wrappers (Toma, Peppr) son la guerra.

### 13.2 Competidores indirectos

- **Recepcionista humana.**
- **IVR tradicional (Twilio Studio, Genesys, Avaya).**
- **Contestadora + devolución de llamada al día siguiente.**
- **WhatsApp Business + Botmaker / Yalo / Wavy.**

### 13.3 Internacionales expandibles

- **Casi todos ya ofrecen español.** Retell, Vapi, Bland tienen multi-idioma nativo con ElevenLabs/Deepgram/OpenAI voices.
- **Yalo, Wavy, Zenvia, Take Blip** — LATAM conversational AI (chat) expandiendo a voz.
- **Riesgo entrada: inmediato.** Ya están.

### 13.4 Open source

- **Pipecat (daily-co)** — framework voice agents OSS.
- **LiveKit Agents** — OSS, fuerte.
- **Bolna, Lindy alternatives** — indie OSS.

### 13.5 YC / PH recientes

- **Toma (YC S24)** — automotive.
- **Peppr AI** — dental.
- **Lyra, Kinro, Terrakotta, Karumi** — todos YC 2024–2025.
- **Simple AI (YC)** — voice agents generics.
- **Symphony (YC)** — voice training.
- **AgentPhone (YC S25)** — asistente personal telefónico.

### 13.6 Moat disponible

- **Regulatorio: 1/5.** Global.
- **Data: 3/5.** Prompts por vertical + conversational patterns.
- **Red: 2/5.**
- **UX: 4/5.** Hay espacio para "Linear-for-voice-agents" dashboard.
- **Distribución: 3/5.** Vertical partnerships (cámaras, gremios).
- **Switching: 3/5.** Re-entrenar prompt + grabaciones es mínimo.

### 13.7 Tipo de gap

**(a) solamente, y parcial.** Hay 15+ jugadores. El moat hay que construirlo en vertical (ej. "voice AI para talleres mecánicos Quito" o "voice AI para consultorios médicos EC").

### 13.8 Scoring

- **Defensibilidad: 2/5.**
- **Anti-saturación: 1/5.**
- **Score compuesto: 3/10.**

### 13.9 Alerta

**EL CANDIDATO MÁS SATURADO.** No recomendado como horizontal. Solo factible como vertical hyper-específico con distribución owned (ej. dealer automotriz con convenio exclusivo). **SATURACIÓN CRÍTICA.**

---

## 14. Matrix competitiva (candidatos × moat types)

| # | Candidato | Regulatorio | Data | Red | UX | Distribución | Switching | Score |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | LOPDP-in-a-box | 5 | 3 | 1 | 4 | 4 | 4 | **9** |
| 2 | Radar SRI / ATS | 5 | 2 | 1 | 4 | 5 | 3 | **7** |
| 3 | Enregla Multi-Sede | 5 | 5 | 2 | 4 | 4 | 5 | **10** |
| 4 | IESS Auto-Aviso | 5 | 2 | 1 | 3 | 5 | 2 | **7** |
| 5 | Facturador RIMPE móvil | 4 | 2 | 1 | 5 | 3 | 2 | **4** |
| 6 | Shopify → SRI sync | 5 | 3 | 1 | 4 | 4 | 4 | **8** |
| 7 | Dashboard obligaciones PyME | 5 | 4 | 2 | 5 | 5 | 4 | **9** |
| 8 | ARCSA farmacias | 5 | 3 | 2 | 4 | 3 | 4 | **7** |
| 9 | Ecuador Inc. | 5 | 3 | 2 | 5 | 3 | 5 | **7** |
| 10 | Third-party risk UAFE | 5 | 5 | 3 | 4 | 4 | 5 | **9** |
| 11 | Inbound email API | 1 | 2 | 1 | 5 | 3 | 3 | **4** |
| 12 | Property management LATAM | 3 | 3 | 4 | 4 | 3 | 5 | **5** |
| 13 | Voice AI recepcionista ES | 1 | 3 | 2 | 4 | 3 | 3 | **3** |

### 14.1 Observaciones de la matrix

- Los **4 candidatos con mayor moat regulatorio (5/5)** son: LOPDP, Radar SRI, Enregla Multi-Sede, IESS, Shopify sync, Dashboard obligaciones, ARCSA, Ecuador Inc., Third-party risk. Esto es 9 de 13. **La tesis "moat regulatorio local" es donde el ecuatoriano gana vs el global.**
- **Switching costs altos (4–5)** están en: Enregla Multi-Sede, Ecuador Inc., Third-party risk, Property management, Shopify sync, LOPDP. Estos son los "si captas cliente, se queda 5 años".
- **Distribución strong (5/5):** Radar SRI, IESS, Dashboard obligaciones. Todos tienen canal contador.
- **Moat UX casi inútil** como único eje — solo Facturador RIMPE, Inbound Email, Ecuador Inc., Dashboard puntean 5/5 en UX, y dos de esos (Facturador, Inbound) tienen defensibilidad baja.
- **Network effects son raros** — solo Property management y UAFE tienen señal (3–4).

---

## 15. Ranking por score compuesto

| Rank | Candidato | Score | Defensibilidad | Anti-saturación | Gap type | Alerta incumbente |
|---|---|:---:|:---:|:---:|---|---|
| 1 | Enregla Multi-Sede | **10** | 5 | 5 | a+b+c | Ninguna |
| 2 | LOPDP-in-a-box | **9** | 4 | 5 | c+d | Vanta (24+ meses) |
| 2 | Dashboard obligaciones PyME | **9** | 4 | 5 | a+c | Ninguna |
| 2 | Third-party risk UAFE | **9** | 5 | 4 | a+b+c | Plutto (12–18 meses) |
| 5 | Shopify → SRI sync | **8** | 4 | 4 | a+b+c | Shopify (24+ meses) |
| 6 | Radar SRI / ATS | **7** | 4 | 3 | a+c | Siigo (9–12 meses) |
| 6 | IESS Auto-Aviso | **7** | 3 | 4 | a+c | IESS API oficial (12–18 meses) |
| 6 | ARCSA farmacias | **7** | 4 | 3 | a+c+d | SOFIA/Dimia (12–18 meses) |
| 6 | Ecuador Inc. | **7** | 4 | 3 | a+b+c | Gomas (12–24 meses) |
| 10 | Property management LATAM | **5** | 3 | 2 | a | Edifito ya ganó |
| 11 | Facturador RIMPE móvil | **4** | 2 | 2 | a | Saturado |
| 11 | Inbound email API | **4** | 2 | 2 | a | **Resend 3–9 meses** |
| 13 | Voice AI recepcionista ES | **3** | 2 | 1 | a | Saturadísimo |

---

## 16. Alertas rojas de incumbentes

### 16.1 Alerta roja #1 — Resend vs Inbound email API (ventana 3–9 meses)

Resend ha tuiteado "inbound" en el roadmap público desde 2023. Su CEO Zeno Rocha responde públicamente que es cuestión de tiempo. Un producto nuevo de patrón Resend en esta primitiva sería enterrado en el minuto en que Resend publique su inbound API. **No recomendado ejecutar.** Si se insiste, diferenciar por vertical (ej. "inbound email para customer support" o "inbound para compliance emails LOPDP-compliant") y prepararse a pivotar.

### 16.2 Alerta roja #2 — Vanta vs LOPDP-in-a-box (ventana 18–36 meses)

Vanta cubre GDPR + 19 state laws USA + SOC2 + ISO. La arquitectura técnica ya puede agregar LOPDP Ecuador cuando lo decidan. Que no lo hayan hecho es señal: el mercado les parece chico para prioridad inmediata. Pero con LATAM creciendo y Superintendencia EC fiscalizando, podrían decidir en 2027–2028. **Ventana de ejecución 24–30 meses.** Construir moat local (distribución por estudios jurídicos, dataset de sanciones y jurisprudencia SPDP, partnerships con proveedores de firma) para que aunque Vanta entre, el designer tenga fortaleza local.

### 16.3 Alerta roja #3 — Saturación crítica Voice AI + Facturador RIMPE

Dos candidatos del shortlist están tan saturados que no son viables como horizontal:

- **Voice AI recepcionista español:** Retell, Vapi, Bland, Synthflow, ElevenLabs + 10+ verticales YC = ecosistema donde el que gana es quien tiene distribución owned (dealer, clínica). Un founder solo sin ese canal muere.
- **Facturador RIMPE móvil:** 10+ productos locales + Siigo + Alegra. Pricing floor USD 5/mes. No hay margen para construir algo grande a menos que se combine con link-in-bio + checkout (otra categoría).

### 16.4 Alerta adicional — Edifito en Property Management

Aunque no es "incumbente internacional" sino regional LATAM, Edifito tiene 4,000+ conjuntos + 1,500+ administradores + 20+ años. Competir de frente es casi imposible. **Solo entrar con wedge extremadamente específico** (WhatsApp-first, conjuntos <30 unidades, constructoras entregando, marketplaces de proveedores). Saturación similar a intentar competir con QuickBooks.

---

## 17. Recomendaciones de síntesis

### 17.1 Top 8 candidatos recomendados (score ≥7)

1. **Enregla Multi-Sede (10).** Mejor fit, mejor moat, mejor score. Ventana abierta.
2. **LOPDP-in-a-box (9).** Alto ROI regulatorio. Ventana 24+ meses antes de Vanta.
3. **Dashboard obligaciones PyME (9).** Hub natural + alta opcionalidad de upsell.
4. **Third-party risk UAFE (9).** Alto switching, alta defensibilidad, ventana 12–18 meses (Plutto).
5. **Shopify → SRI sync (8).** 1 competidor activo, App Store acquisition natural.
6. **Radar SRI / ATS-as-a-Service (7).** Ventana 9–12 meses (Siigo).
7. **IESS Auto-Aviso (7).** Ventana 12–18 meses (IESS API oficial rumoreada).
8. **Ecuador Inc. (7).** Flujo one-time + recurring, ventana 12–24 meses.

### 17.2 Candidatos desaconsejados

- **Inbound email API (4):** riesgo Resend 3–9 meses.
- **Facturador RIMPE móvil (4):** saturación, pricing floor.
- **Property management LATAM (5):** Edifito dominante.
- **Voice AI recepcionista español (3):** saturación crítica, distribución es todo.

### 17.3 Combinaciones naturales (platform plays)

Hay sinergias fuertes entre los top 4 que permiten construir una **plataforma** en lugar de un producto aislado:

- **Enregla Multi-Sede + ARCSA farmacias + LOPDP** — todos son compliance recurrente con alertas y documentos. Mismo stack.
- **Radar SRI + IESS Auto-Aviso + Dashboard obligaciones** — trilogía fiscal-laboral. Upsell natural.
- **Ecuador Inc. + LOPDP + Dashboard obligaciones + Third-party risk** — "todo lo que necesitas después de constituirte". Funnel PLG.

El designer debería seleccionar 1 wedge de entrada y tener ruta clara a los adyacentes.

---

## 18. Cierre metodológico

Este documento asume 2026-05-08 como corte. Nuevos entrants YC S26/W27 pueden cambiar el panorama en 90 días. Recomiendo re-scanear YC directory + Product Hunt monthly leaderboard cada 30 días durante ejecución para detectar nuevos competidores antes de que consoliden.

Fuentes clave consultadas y citadas:
- Iter 01, 02, 03 del presente proyecto.
- sri.gob.ec/facturacion-electronica (WSDLs + XSD + NAC-DGERCGC25-00000017).
- iess.gob.ec/empleador, supercias.gob.ec, controlsanitario.gob.ec.
- orizontel.ec/guia-lopdp-ecuador (LOPDP + sanciones LIGAPRO/FEF USD 454K).
- dlapiperdataprotection.com/index.html?t=law&c=EC (LOPDP framework).
- retellai.com, vapi.ai, bland.ai (voice AI infra + comparisons).
- postmarkapp.com/inbound, sendgrid, mailgun (inbound email state).
- edifito.ec (4,000+ conjuntos + 1,500+ admins, LATAM líder).
- stripe.com/atlas (solo Delaware, no EC).
- vanta.com/products/gdpr (cubre GDPR + 19 US state laws, no LOPDP EC aún).
- eclipsoft.com (competidor local con consultoría LOPDP + firma + facturación).
- deliverect.com (52 países pero no Ecuador nombrado).
- YC directory industrias: construction, legal, fintech, healthcare, HR, security, customer-support, finance-and-accounting, government, logistics, real-estate, insurance, analytics.

---

**Word count estimado: ~4,700 palabras.**

Fin de iteración 5. Pasamos a iteración 6 (canales de distribución) con top 8 priorizados.
