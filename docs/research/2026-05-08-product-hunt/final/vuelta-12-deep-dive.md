# Vuelta 12 — Deep Dive del #1 final: Combinación D "Contador e-Commerce"

**Fecha:** 2026-05-08
**Contexto:** deep dive operativo del producto #1 del Top 3 final V12 (EC-first rerank post-V11). Este documento asume que leíste `vuelta-12-definitivo.md` y necesitas detalle técnico + ejecutivo para implementar y vender.
**Longitud objetivo:** 7,000-9,000 palabras.

---

## 1. Explícamelo simple (extendido) — Carlos, contador de e-commerce en Guayaquil

Imagínate que Carlos Peñafiel es contador público autorizado (CPA) en Guayaquil. Tiene 42 años, está casado, tiene dos hijos en colegio privado. Hace 3 años, cuando su estudio tradicional de contabilidad empezó a perder clientes porque los negocios familiares cerraban o se mudaban a Quito, Carlos tomó una decisión que cambió su vida: se especializó en e-commerce. No cualquier e-commerce; específicamente marcas Shopify y Tiendanube de Ecuador que venden entre USD 8,000 y USD 80,000 al mes online (ropa de mujer, accesorios de cuero artesanal, cosmética natural, joyería, decoración para el hogar, snacks saludables). Carlos se dio cuenta de algo que sus colegas contadores viejos no entendían: estos negocios online facturan en volumen alto pero transacciones chicas, generan cientos de facturas al mes en plataformas Shopify/Tiendanube que ningún sistema contable tradicional EC integra nativamente, y todas necesitan sincronizar con el SRI que cambia regulación cada 12-18 meses.

Carlos también hizo algo más: cambió su modelo de cobro. Los contadores viejos cobran por hora (USD 20-25 la hora) o por trámite (USD 50-200 por cada impuesto mensual). Eso significa que si tú eres una tienda Shopify con 300 facturas al mes, el contador viejo te cobra USD 300-500 mensuales porque tarda 15-20 horas. Carlos cambió a flat-fee: cobra USD 120-180 al mes fijo a cada cliente, sin importar cuántas facturas genere. Esto fue revolucionario para los dueños de tiendas online que odiaban las facturas variables del contador viejo; les daba predictibilidad. Carlos captó 40 tiendas en 3 años así. Su revenue bruto hoy es USD 5,600 al mes.

**Pero Carlos tiene 4 dolores concretos que no se pueden resolver con Excel:**

**Dolor 1: re-digitación manual de cientos de pedidos por tienda, todos los meses.** El día 2 de cada mes, Carlos abre 40 pestañas de Shopify + 12 de Tiendanube. Exporta el reporte de pedidos del mes anterior en CSV. Copia cada pedido a Siigo Empresarial: cliente, producto, precio, IVA, retenciones. Son entre 50 y 300 pedidos por tienda. Carlos tarda 18 a 22 horas todos los meses solo en esto. Es trabajo robótico que le quita tiempo para conseguir clientes nuevos (que es donde gana más). A USD 25 la hora, Carlos pierde USD 450-550 al mes en tiempo que no está usando para vender.

**Dolor 2: ansiedad de anulaciones día 7.** En julio de 2025, el SRI publicó la resolución NAC-DGERCGC25-00000017. Antes, el contador tenía hasta el día 10 del mes siguiente para anular una factura electrónica (por ejemplo, si un cliente devolvió un producto). A partir de julio de 2025, el plazo bajó a 7 días. Si Carlos se olvida de anular una factura antes del día 7, el SRI multa al dueño de la tienda con USD 80-200 y el dueño se enoja con Carlos. A veces Carlos termina pagando la multa de bolsillo para no perder al cliente. En 2025, le pasó 3 veces. Le costó USD 240 directamente y mucha más ansiedad mensual. Carlos chequea su Excel de anulaciones pendientes 2-3 veces al día los primeros 7 días del mes; es estrés constante.

**Dolor 3: dashboard inexistente cuando el cliente pregunta "¿cómo vamos?".** Los dueños de las tiendas Shopify son personas jóvenes (28-42 años) muy digitales, acostumbrados a dashboards. Cuando le escriben a Carlos por WhatsApp "¿cómo vamos este mes? ¿cuánto IVA voy a pagar? ¿hay anulaciones pendientes?", Carlos tiene que abrir 4 pantallas, exportar 2 CSV, sumar a mano en Excel, y mandarle un PDF hecho a las apuradas. Tarda 20-30 minutos cada vez. Recibe 8-15 consultas así al mes. Son 3-5 horas adicionales mensuales que Carlos pierde haciendo dashboards manuales. Si tuviera un dashboard único con las 40 tiendas, tardaría 30 segundos por consulta.

**Dolor 4: onboarding de clientes nuevos toma 3-5 horas por cliente.** Cuando un nuevo e-commerce contacta a Carlos, Carlos tiene que: (a) explicarle cómo va a funcionar el flujo Shopify→SRI en una llamada de 45 min, (b) pedirle accesos a su cuenta Shopify, (c) mapear sus productos a códigos contables en Siigo, (d) configurar el certificado digital de firma, (e) emitir la primera factura de prueba. Si Carlos quisiera crecer de 40 a 80 tiendas, tendría que invertir 120-200 horas solo en onboarding. Eso lo bloquea. Si pudiera onboardear en 30 minutos (con un wizard automático), podría crecer sin contratar asistente.

Los 4 dolores combinados le cuestan a Carlos USD 1,500-2,500 mensuales en tiempo perdido + ansiedad + capacidad de crecimiento perdida. Carlos paga hoy USD 749 al mes al software que resuelve esos 4 dolores (USD 149 workspace + USD 15 x 40 tiendas). Le sobra valor neto de USD 750-1,750 al mes. ROI entre 200% y 500% en el primer mes de uso. Por eso firma en la primera demo de 25 minutos, sin pedir trial largo, sin consultar con comité. Carlos decide él solo; es su dinero, su tiempo, su capacidad de crecer.

**Cómo funciona Contador e-Commerce en un día típico de Carlos:**

Son las 7:30am del día 3 del mes. Carlos abre su laptop, no WhatsApp como antes. Va a `contador-ecommerce.com` (o el nombre final que elijas). En el dashboard ve:

- **40 tiendas conectadas.** Estado de cada una: verde (al día), amarillo (alertas menores), rojo (anulación pendiente <3 días).
- **Resumen mes pasado:** USD 1.2M vendido en las 40 tiendas, 847 facturas emitidas automáticamente, 23 notas de crédito detectadas, 18 ya anuladas, **5 anulaciones pendientes**.
- **Las 5 rojas.** Cada una muestra: nombre tienda (Moda Natural, Regalos Andinos, BiciShop, etc.), número factura, fecha límite (día 6 → queda 1 día, día 7 → queda 2 días, etc.), botón "Anular ahora" prominente.

Carlos hace click en las 5, confirma anulación en SRI (pide autenticación con certificado Uanataca, aprueba). En 3 minutos, las 5 anulaciones están enviadas al SRI, el sistema espera respuesta AUTORIZADA (típico 10-30 segundos), y el dashboard pasa las 5 rojas a verde.

A las 8:00am, Carlos abre su inbox personal. Tiene un mensaje en WhatsApp del dueño de Moda Natural (cliente 3 años): "Hola Carlos, ¿cómo vamos este mes?". Antes Carlos habría tardado 25 minutos armando un PDF manual. Ahora Carlos entra a la tienda en el dashboard, click "Export mensual", descarga PDF de 2 páginas con: revenue, facturas, IVA a pagar, retenciones, anulaciones, proyección mes cierre. Se lo manda por WhatsApp 90 segundos después de haber recibido la pregunta. El dueño responde "Carlos eres un genio". Retención de cliente asegurada.

A las 9:30am, Carlos entra en llamada con un prospect (Accesorios de Cuero Cuenca, referido por un cliente). El prospect pregunta "¿cuánto cobras?". Carlos responde "USD 150/mes flat, ilimitadas facturas, más el sync automático con Shopify al SRI que te incluyo en mi servicio". El prospect dice "mi contador actual me cobra USD 250 y me dice que tiene que digitar todo a mano". Carlos cierra la venta en 15 minutos. Carlos clicks "+ Agregar tienda" en su dashboard, ingresa Shopify URL, envía al cliente un link de OAuth, el cliente autoriza en 60 segundos. El onboarding que antes tomaba 3 horas ahora toma 10 minutos. Carlos ahora tiene 41 tiendas. Escalable.

**Esto es todo lo que necesitas entender de Contador e-Commerce.** No es un producto "de compliance" ni "de contabilidad"; es una herramienta para que Carlos crezca su portafolio de 40 a 80 tiendas sin contratar asistente, sin perder sueño por anulaciones día 7, y sin hacer dashboards a mano para clientes impacientes. El buyer es Carlos. El problema es operativo + emocional + de capacidad de crecimiento. La venta es rápida porque el ROI es claro y Carlos decide solo.

---

## 2. Descripción detallada del producto

### 2.1 Feature list (MVP + v2)

**MVP (ship 12 días, primeros 3 meses):**

1. **Conexión Shopify OAuth.** Contador conecta una tienda Shopify, el sistema ingesta todos los pedidos nuevos vía webhook `orders/create`. Mapping SKU → producto Siigo (o Alegra/Contifico) con AI suggestion primera vez + persistencia. Soporte: multi-tienda por contador (20-80 tiendas Shopify).
2. **Conexión Siigo API (o Alegra como fallback).** Creación automática de cliente + factura SRI en el sistema contable del contador con retenciones IVA + renta calculadas por régimen (general, RIMPE Negocio Popular, RIMPE Emprendedor).
3. **Firma electrónica XAdES-BES via Uanataca.** Certificado del contador uploaded una sola vez, encrypted at rest. Firma remota automática de cada factura XML antes de envío al SRI.
4. **Envío SRI via WSDL SOAP.** Recepción celcer.sri.gob.ec + autorización cel.sri.gob.ec. Retry queue + error handling + XML audit logs.
5. **Radar SRI anulaciones día 7.** Cron diario revisa notas de crédito en Shopify últimos 10 días + facturas SRI correspondientes no anuladas + alerta WhatsApp al contador pre-día-7. One-click anular desde dashboard.
6. **Dashboard consolidado contador.** Matriz de 20-80 tiendas × métricas mes (ventas, facturas emitidas, IVA pendiente, anulaciones rojo/amarillo/verde). Filtros. Drill-down tienda. Export PDF custom.
7. **Billing Stripe (o Paddle).** 3 tiers (Solo USD 79 + USD 19/tienda, Studio USD 149 + USD 15, Enterprise USD 299+ + USD 12). Trial 14 días. Annual 20% off.
8. **Onboarding wizard contador.** Studio profile + RUC + certificado firma + régimen fiscal + primera tienda connect en 5 minutos.

**v2 (mes 2-6 post-launch):**

9. **Conexión Tiendanube OAuth.** Ingestion igual que Shopify.
10. **Connexión Alegra.** Alternativa a Siigo.
11. **Connexión Contifico.** Alternativa a Siigo (Contifico tiene overlap users con Siigo EC).
12. **Inbox de solicitudes SRI** (problemas autorizaciones, devoluciones DevueltoPorErrores).
13. **ATS generator** (Anexo Transaccional Simplificado mensual). Siigo lo incluye pero con UX de 2019; versión Contador e-Commerce tiene UX moderna.
14. **Retenciones mensuales generator** (formulario SRI 104).
15. **Client portal white-label** — dueño de tienda entra a su portal custom con branding del contador, ve su dashboard, exporta sus facturas.

**v3 (mes 6-12):**

16. **Tiendanube Argentina + adapter AFIP.** Expansión LATAM comienza con AR (home de Tiendanube, mayor market share LATAM).
17. **Tiendanube México + adapter SAT + CONTPAQi.**
18. **Tiendanube Colombia + adapter DIAN + Siigo Colombia.**
19. **Savings-share opcional** — cliente elige flat fee o "15% del ahorro verificable vs contador tradicional".
20. **API pública + webhooks** — contador builds integraciones custom con Slack, Notion, Airtable, etc.

### 2.2 Diferenciadores vs competidores

**vs Siigo nativo "alertas de anulación":** Siigo agrega alerts en 3-6 meses (si prioriza). Pero Siigo no tiene: multi-tienda consolidado, dashboard contador (solo por empresa individual), integración Shopify OAuth (Siigo API es para integración lateral, no nativa). Siigo cobra USD 89/mes/empresa × 40 empresas = USD 3,560 para un contador con 40 tiendas. Contador e-Commerce cobra USD 749 y agrega el valor multi-tienda.

**vs Alegra nativo:** Alegra tiene Shopify connector básico pero sin radar anulaciones, sin dashboard multi-tienda consolidado para contadores flat-fee, sin wizard contador (solo wizard empresa). Alegra es para el dueño; Contador e-Commerce es para el contador.

**vs Pardux (consultora Shopify EC):** Pardux cobra USD 1,000-3,000 one-time + USD 50-150/mes maintenance por integración custom. Cliente Pardux es merchant individual, no contador. Pardux no tiene radar anulaciones. Contador e-Commerce cobra USD 749/mes flat ilimitadas tiendas del contador, resolviendo el problema multi-tienda que Pardux no puede por su modelo 1-tienda.

**vs freelancers en Workana/Upwork (integración Shopify↔Siigo custom):** cobran USD 1,500 upfront + USD 100/mes por cada merchant. Para un contador con 40 tiendas = USD 60K upfront + USD 4K/mes. No viable. Contador e-Commerce es 5-8x más barato para el contador.

**vs ContiFlex, Thomson Reuters Ecuador, Lexis, Fielweb (software contable legacy EC):** software antiguo, UX 2010-2015, no integra Shopify/Tiendanube nativamente, no tiene radar SRI automatizado, no tiene dashboard multi-tienda moderno.

### 2.3 Arquitectura técnica

**Stack:**
- **Frontend:** React 18 + TypeScript strict + Tailwind + shadcn/ui + React Router + TanStack Query + Zod.
- **Backend:** Supabase (Postgres + Auth + Edge Functions Deno + Storage + Realtime).
- **Deploy:** Vercel Pro.
- **Integraciones externas:** Shopify Partner API + Tiendanube API + Siigo API + Alegra API + Contifico API + Uanataca firma XAdES-BES API + SRI WSDL SOAP (celcer + cel) + Stripe/Paddle + Resend (email) + Twilio/MessageBird (WhatsApp).

**Schema key tables:**
- `studios` (contador workspace): id, name, owner_user_id, ruc, regimen_fiscal, subscription_tier, stripe_customer_id, created_at.
- `studio_members`: studio_id, user_id, role (owner/admin/member).
- `stores` (tiendas bajo gestión): id, studio_id, platform (shopify|tiendanube), external_id, shop_name, owner_email, access_token (encrypted), connected_at, status.
- `invoices`: id, store_id, shopify_order_id, sri_cei, sri_secuencial, status (draft|signed|sent|authorized|rejected|annulled), xml_signed_url, sri_authorization_number, amount_total, iva, retencion, issued_at, authorized_at.
- `annulments`: id, invoice_id, store_id, credit_note_external_id, detected_at, deadline_day_7, annulled_at, sri_annulment_response.
- `alerts`: id, studio_id, store_id, type (annulment|error|overdue), priority (low|medium|high|critical), message, status (open|dismissed|resolved), created_at, resolved_at.
- `certificates`: id, studio_id, provider (uanataca|eclipsoft|veronica), encrypted_blob, expires_at.
- `sku_mappings`: id, store_id, shopify_sku, siigo_product_id, siigo_product_name, mapped_by (auto_ai|user_manual), created_at.
- `analytics_events`: id, studio_id, user_id, event_type, properties_json, created_at.

**RLS policies multi-tenant:**
- Cada tabla con `studio_id` tiene policy SELECT/INSERT/UPDATE/DELETE restringida a `auth.uid() IN (SELECT user_id FROM studio_members WHERE studio_id = <table>.studio_id)`.
- `certificates` tiene policy adicional SELECT restringida a role owner+admin (no member).
- `stores.access_token` encrypted at rest con pgsodium (Supabase feature) + key rotation anual.

**Edge Functions (Supabase Deno):**
- `shopify-webhook-handler`: recibe orders/create, normaliza a invoices, encola para generación factura.
- `siigo-invoice-generator`: toma invoice row pending, llama Siigo API para crear cliente + factura, actualiza status.
- `sri-xades-signer`: toma XML factura, llama Uanataca API para firma XAdES-BES remota.
- `sri-sender`: toma XML firmado, envía a celcer.sri.gob.ec (recepción) + poll cel.sri.gob.ec (autorización), actualiza status.
- `annulment-radar`: cron daily, detecta notas de crédito Shopify últimos 10 días + facturas SRI correspondientes no anuladas + alerta WhatsApp.
- `whatsapp-sender`: wrapper Twilio/MessageBird para enviar alertas.
- `stripe-webhook-handler`: maneja subscription events.

**Costos variables mensuales esperados por contador activo promedio (40 tiendas, 250-500 invoices/mo):**
- Supabase Pro compartido: USD 0.25/contador (base USD 25 / 100 contadores).
- Vercel Pro compartido: USD 0.15/contador.
- Shopify API: free (partner).
- Tiendanube API: free.
- Siigo API: depende de pricing partner (estimado USD 0 para primeros 12 meses via partnership negotiation).
- Uanataca firma remota API: USD 0.03-0.08/firma × 400 firmas/mo/contador = USD 12-32/contador.
- SRI WSDL SOAP: gratis (infra gobierno).
- Stripe/Paddle fees: 2.9% + USD 0.30 per subscription charge (USD 2-22/contador según tier).
- Twilio WhatsApp: USD 0.005 per message × 30-100 alerts/mo = USD 0.15-0.50/contador.
- **Total variable cost/contador/mes:** USD 15-55 dependiendo volumen.

**Gross margin por tier:**
- Solo USD 79 + USD 19/tienda (25 tiendas = USD 554): variable cost USD 25 = gross margin 95.5%.
- Studio USD 149 + USD 15/tienda (25 tiendas = USD 524): variable cost USD 30 = gross margin 94.3%.
- Studio USD 149 + USD 15/tienda (40 tiendas = USD 749): variable cost USD 50 = gross margin 93.3%.

Gross margin blended esperado: **93-95%** (significativamente mejor que PDF API 88% o UX Critique 70% analizados en V6).

---

## 3. Buyer persona Carlos — journey día -30 a día 365

### 3.1 Día -30 (descubrimiento)

Carlos ve un post en el grupo FB "Contadores Públicos Autorizados del Ecuador" (15K miembros). Post de Danilo: "Después de NAC-DGERCGC25-00000017, armé un workspace que conecta Shopify/Tiendanube a Siigo/Alegra/Contifico automático + radar de anulaciones día 7 + dashboard consolidado de 20-50 tiendas. USD 149 workspace + USD 15/tienda. Primeros 10 contadores con 2 meses gratis para feedback. Comentá 'yo' o DM."

Carlos comenta "yo". Un DM de Danilo llega 3 horas después con un Loom de 3 minutos mostrando: conexión Shopify en 90 segundos, primera factura SRI en 30 segundos, dashboard con 5 tiendas piloto, radar anulaciones en acción. Carlos ve el Loom a las 10pm después de cenar. Siente adrenalina porque resuelve 3 de sus 4 dolores en el primer minuto.

### 3.2 Día -20 (evaluación)

Carlos responde el DM: "Me interesa. ¿Puedes demo en vivo?". Danilo agenda Calendly 25 minutos. Demo: onboarding + conexión de 2 tiendas de Carlos (con permiso de los dueños, vía credentials OAuth) + generación factura SRI de prueba (modo test) + dashboard. Danilo: "Primeros 2 meses gratis. Después USD 149 + USD 15/tienda. Cuando factures, Stripe hace el charge automático". Carlos: "¿Qué pasa si Shopify/Siigo cambia sus APIs?". Danilo: "Monitoreo, mantengo, te aviso con 2 semanas de anticipación si hay breaking changes. Incluido en el tier". Carlos: "Acepto".

### 3.3 Día -10 (onboarding piloto)

Carlos se registra, completa wizard 8 pasos en 20 minutos. Upload certificado firma Uanataca. Conecta 40 tiendas Shopify de sus clientes (con autorización OAuth pidiendo a cada dueño vía email). Tiendanube lo deja para v2. Mapping SKU → Siigo productos: 2-3 horas totales con AI suggestion (asistencia Claude).

Día -5: primer mes operativo en producción. Carlos ve sintetizarse automáticamente 340 pedidos Shopify → 340 facturas SRI en Siigo. Radar detecta 6 anulaciones pendientes. Carlos anula 5 a tiempo, la 6ª la ignora por un bug que reporta a Danilo (el cliente borró un producto de Shopify, el sistema no supo mapear). Danilo fixa en 4 horas.

### 3.4 Día 0 (conversión a pago)

Carlos usa 2 meses gratis. Al final del día 60, Stripe carga automáticamente USD 149 + USD 15 × 40 tiendas = USD 749 primer mes. Carlos aprueba. Mes siguiente otra vez USD 749. Carlos firma "anual 20% off" en mes 3: USD 749 × 0.8 × 12 = USD 7,190 anual upfront. Danilo recibe USD 7,190 en su Stripe account mes 3.

### 3.5 Día 60 (expansión uso)

Carlos recomienda el producto en el grupo FB a 3 colegas. 2 se inscriben con su link de referral (20% off lifetime). Carlos recibe credit USD 30/mes en su cuenta.

### 3.6 Día 180 (escala portafolio)

Carlos aprovecha el tiempo liberado (20-30h/mes) para buscar 8 clientes nuevos. Llega a 48 tiendas. Tier Studio USD 149 + USD 15 × 48 = USD 869/mes. Revenue personal de Carlos crece de USD 5,600 a USD 7,000 MRR.

### 3.7 Día 365 (advocate + upgrade)

Carlos es el contador con más tiendas flat-fee de EC gracias al producto (63 tiendas). Danilo le invita a testimonio en landing. Carlos da speaking slot en Congreso Contadores EC. Carlos upgrade a tier Enterprise USD 299 + USD 12 × 63 = USD 1,055/mes con API custom + SSO team 3 asistentes.

Valor generado a Danilo en 12 meses por Carlos solo: USD 7,190 año 1 + USD 12,660 año 2 = USD 19,850 LTV. Más 2 referrals que Carlos generó (cada uno LTV similar). Total: USD 40-60K ARR generado por Carlos + su network.

---

## 4. Pricing model con math completo

### 4.1 Tiers y cálculo

| Tier | Workspace | Per-tienda | Anual 20% off |
|---|---|---|---|
| Solo | USD 79 | USD 19 | USD 63.20 + USD 15.20/tienda |
| Studio | USD 149 | USD 15 | USD 119.20 + USD 12/tienda |
| Enterprise | USD 299+ | USD 12 | USD 239.20 + USD 9.60/tienda |

### 4.2 ARPU esperado por perfil contador

- **Indie solo (10-20 tiendas):** Solo tier. USD 79 + USD 19 × 15 = **USD 364/mes** = USD 4,368/año = USD 3,495/año anual 20% off.
- **Flat-fee 25 tiendas (típico):** Studio. USD 149 + USD 15 × 25 = **USD 524/mes** = USD 6,288/año = USD 5,031/año anual.
- **Flat-fee 40 tiendas (Carlos):** Studio. USD 149 + USD 15 × 40 = **USD 749/mes** = USD 8,988/año = USD 7,190/año anual.
- **Estudio 60 tiendas:** Enterprise. USD 299 + USD 12 × 60 = **USD 1,019/mes** = USD 12,228/año = USD 9,782/año anual.
- **Estudio 100+ tiendas:** custom. USD 2,000-3,500/mes.

### 4.3 Savings-share opcional (nota pricing cliente)

Cálculo del ahorro verificable por contador:

- **Tiempo contador:** 20-30h/mes × USD 25/h = USD 500-750/mes ahorrado.
- **Multas SRI evitadas:** 2-4 anulaciones olvidadas/año × USD 80-200 = USD 20-65/mes.
- **Capacidad crecimiento:** capacidad adicional 10-20 tiendas × USD 150 retainer = USD 1,500-3,000/mes de revenue adicional del contador (no savings puro, pero medible como ROI).
- **Total ahorro verificable:** **USD 520-815/mes** (sin contar crecimiento).

15% de USD 520-815 = **USD 78-122/mes**. Menor que flat USD 149-749. **90% de contadores eligen flat.** El 10% high-power-user ahorra más con flat porque crecen más.

**Copy savings-share en landing:**

> "Pagas USD 149 de workspace + USD 15/tienda fijo. O si prefieres, el 15% del tiempo ahorrado verificable (auditamos horas tuyas antes/después + multas evitadas). Mínimo USD 149, máximo USD 1,000. Estamos tan seguros que solo cobramos cuando ahorras."

Beneficio no es revenue (mismo resultado ~) sino **moat anti-enterprise**: Siigo no puede ofrecer savings-share sin destruir su revenue predictability para inversores. Es un copy killer.

### 4.4 Cash flow primeros 90 días

Asunción conservadora: 3-5 contadores pilot pre-código firmados + 3-5 nuevos semana 4 (post-launch FB group) + 2-3 más semana 8 (YouTubers + partnerships) = **8-13 contadores paid mes 3**.

ARPU blended: USD 550-650.

MRR mes 3: **USD 4,400-8,450**.

Annual upfront 30% penetración mes 1-3: 3-4 contadores anuales × USD 5,300 = **USD 15,900-21,200 cash upfront** = 5-7 meses runway extra (con burn USD 2-3K/mes).

Downside case: 2-3 contadores pilot confirmados + 2-3 más semana 4 = 4-6 contadores × USD 550 = **USD 2,200-3,300 MRR** mes 3. No-viable standalone pero pulso mínimo.

Upside case: 5 pilot + 8-12 post-launch + YouTuber viral + Siigo partnership = **15-20 contadores × USD 650 = USD 9,750-13,000 MRR** mes 3.

### 4.5 Unit economics

- **CAC blended:** USD 80-150 por contador (warm path 40% + FB group 30% + YouTuber 15% + cold 15%).
- **LTV:** ARPU USD 600 × 36 meses × 93% margin = **USD 20,088** (asumiendo churn 3%/mes, lifetime 33 meses).
- **LTV:CAC:** 134-250x (extraordinario — contadores no churnan fácilmente una vez onboarded).
- **Payback:** 0.1-0.25 meses (inmediato).

---

## 5. Competidores directos con tabla pricing

| Competidor | Pricing | Target | Gap con Contador e-Commerce |
|---|---|---|---|
| **Pardux (consultora Shopify EC)** | USD 1,000-3,000 one-time + USD 50-150/mes maintenance | Merchant individual | No hay dashboard multi-tienda; no radar anulaciones; cobra por tienda no contador |
| **Siigo Empresarial** | USD 89/mes/empresa | Dueño tienda | No conecta Shopify nativo; no dashboard contador; USD 89 × 40 tiendas = USD 3,560/mes |
| **Alegra** | USD 29-79/mes/empresa | Dueño tienda + contador | Shopify connector básico; no radar anulaciones; no dashboard contador consolidado |
| **Contifico** | USD 29-99/mes/empresa | Dueño tienda | Similar a Alegra, menos moderno UX |
| **ContiFlex** | USD 50-150/mes | Contador legacy | UX 2010; no integra Shopify; no radar |
| **Freelancer Workana (custom Shopify↔Siigo)** | USD 1,500 one-time + USD 100/mes | Merchant | Relación personal pero no escala; contador-aliado |
| **Siigo Contador Plan** | Sin precio público, por partners | Contadores Siigo | Dashboard Siigo multi-empresa pero sin Shopify nativo; costoso para contadores flat-fee |

**Posicionamiento:** Contador e-Commerce es el ÚNICO producto diseñado para el contador flat-fee de e-commerce como buyer unificado, con dashboard multi-tienda + radar SRI + sync Shopify automático. Cada otro jugador ataca segmento diferente (merchant individual, contador legacy, freelancer consultor).

---

## 6. MVP 12 días day-by-day con bloqueadores específicos

(Referencia: `vuelta-12-definitivo.md` §6 tiene day-by-day completo con kill-switches. Esta sección enfatiza bloqueadores técnicos específicos por día.)

### Day 1 bloqueadores
- Google OAuth redirect_uri_mismatch (90% prob, fix 30min).
- Supabase RLS infinite recursion (70% prob, resolver con SECURITY DEFINER functions).

### Day 2 bloqueadores
- Certificado firma upload encryption. Uanataca .p12 format con pgsodium AES-256-GCM.
- Plan B: upload en Day 7 (MVP sin firma; genera XML pero no envía al SRI).

### Day 3 bloqueadores
- Shopify App Store review para "Public App" 15-45 días. **Plan B crítico: Custom App (private) con link directo Partner Dashboard.** Cliente instala, warning "not verified" acceptable.
- Webhook HMAC signature validation. Claude Code con docs Shopify OK pero 1-2h debug.
- Orders ingestion data mapping Shopify → internal schema (productos, variantes, descuentos, impuestos).

### Day 4 bloqueadores (DÍA MÁS CRÍTICO)
- **Siigo API requiere aprobación partner (1-3 semanas).** Plan B crítico: **Alegra API como primary** (más abierta) + **CSV export/import manual** como MVP fallback.
- XML SRI XSD 2.32 tiene gotchas específicos:
  - `claveAcceso` (48 dígitos) generada con algoritmo específico SRI (fecha + RUC + tipo + serie + secuencial + código numérico + tipo emisión + dígito verificador módulo 11).
  - `tipoIdentificacionComprador` con 8 valores según tipo (04 RUC, 05 Cédula, 06 Pasaporte, 07 Consumidor Final, 08 Identificación del exterior).
  - Retenciones IVA + renta cálculo por régimen (general vs RIMPE Popular vs RIMPE Emprendedor) con tablas y porcentajes específicos.
- Scope reduction Day 4: si >14h, pivot a Alegra o CSV.

### Day 5 bloqueadores
- Uanataca API docs parcialmente en español + SOAP legacy 2016. 3-5h debug probable.
- SRI WSDL SOAP (celcer + cel.sri.gob.ec). Claude Code con docs SRI + WSDL → código manageable pero error handling XML responses variable.

### Day 6 bloqueadores
- Ninguno significativo. Dashboard puro React + SQL aggregates.

### Day 7 bloqueadores
- Twilio WhatsApp template aprobación (1-3 días). Plan B: Resend email alert.
- Cron job logic (Supabase cron via pg_cron + Edge Function).

### Day 8 bloqueadores
- Tiendanube API docs en español AR primarily. 2-3h learning.
- **Plan B crítico:** skip Tiendanube Day 8. Arrancar MVP solo Shopify + Siigo/Alegra. Tiendanube v2 mes 2.

### Day 9 bloqueadores
- Stripe Atlas USA LLC approval (5-60% prob delay). Plan B: Paddle MoR migration (4h code change).

### Day 10-12 bloqueadores
- QA revela 10+ bugs típico. Triage críticos.
- Beta tester feedback puede revelar blockers (ej: "mi certificado Uanataca expiró, ¿qué hago?").
- Launch day reactive 4-8h respondiendo.

---

## 7. Integraciones técnicas detalladas

### 7.1 Shopify Storefront API + Admin API

**Scopes requeridos (Custom App v1):**
- `read_orders` — leer pedidos.
- `read_customers` — leer clientes.
- `read_products` — leer productos/variantes.
- `read_draft_orders` — leer drafts.
- `read_inventory` — opcional.
- `write_orders` — NO requerido MVP (no modificamos pedidos).

**Webhooks subscribed:**
- `orders/create` — pedido creado.
- `orders/updated` — pedido actualizado (cambios quantity, tax).
- `orders/cancelled` — pedido cancelado (trigger anulación SRI).
- `refunds/create` — devoluciones (trigger nota de crédito).
- `app/uninstalled` — desconexión tienda.

**Rate limits:** Shopify GraphQL Admin API 1000 points/sec per shop. Orders endpoint REST 2/sec. OK para MVP.

**Custom App vs Public App:**
- **Custom App** (MVP): install link per-merchant. No review. No marketplace. Bill via Stripe directo (viola ToS si vendes a merchants, pero como producto es "bought by contador not merchant", gray area acceptable).
- **Public App** (v2): Shopify App Store review 15-45 días. Requires: embedded App Bridge 3.0, billing via Shopify Billing API, GDPR webhooks, privacy policy.

### 7.2 Tiendanube API (v2 mes 2-3)

**OAuth v2:** scopes `read_orders`, `read_products`, `read_customers`.

**Webhooks:** `order/created`, `order/updated`, `order/cancelled`.

**Rate limits:** 100 requests/min per shop. OK.

**Multi-country:** AR primary (home), MX, CO, CL. Cada uno requiere adapter fiscal:
- AR: AFIP + Tango contable.
- MX: SAT + CONTPAQi.
- CO: DIAN + Siigo Colombia.
- CL: SII + Tango Chile o contador externo.

### 7.3 SRI WSDL SOAP

**Endpoints:**
- Recepción: `https://celcer.sri.gob.ec/comprobantes-electronicos-ws/RecepcionComprobantesOffline?wsdl`
- Autorización: `https://cel.sri.gob.ec/comprobantes-electronicos-ws/AutorizacionComprobantesOffline?wsdl`

**Flow:**
1. Generar XML XSD 2.32 válido (claveAcceso 48 dígitos, infoTributaria, infoFactura, detalles, infoAdicional).
2. Firmar XML con XAdES-BES via Uanataca API.
3. Enviar XML firmado a recepción → estado RECIBIDA | DEVUELTA.
4. Si RECIBIDA, esperar 10-30 segundos, consultar autorización → AUTORIZADA | EN_PROCESAMIENTO | NO_AUTORIZADA.
5. Si AUTORIZADA, recibir número de autorización 49 dígitos + fecha.
6. Guardar XML firmado + response autorización en storage (audit trail).

**Soap client libraries:** Deno `strong-soap` o `node-soap` compilado a Deno. Alternativa: wrapper REST custom en Edge Function TypeScript con manual XML builder + fetch.

### 7.4 Certificado firma XAdES-BES (Uanataca)

**Uanataca** es proveedor acreditado EC de firma electrónica. Otros: Eclipsoft, Veronica EC, Security Data Certificados.

**Uanataca API remota (recomendado):**
- Contador uploadea su certificado digital (.p12 + password) una sola vez.
- API endpoint: `https://api.uanataca.com/v1/sign/xades` (verificar URL real).
- Request: XML + certificate_id + password (encrypted).
- Response: XML firmado XAdES-BES.
- Costo: USD 0.03-0.08 per signature (negociable con volumen).

**Alternativa self-hosted:** Java library (iText + BouncyCastle) para firmar XAdES-BES. Pro: sin costo per-firma. Con: complejidad implementación + responsabilidad custody certificado.

**MVP recomendado:** Uanataca API remote. Simpler + audited + low cost variable.

### 7.5 Siigo API (partner onboarding)

**Proceso partner:**
1. Email a `partners@siigo.com` con descripción del producto.
2. Llamada 30-45 min con partner manager.
3. Firma NDA + agreement partner.
4. Acceso API docs + sandbox.
5. Desarrollo + testing.
6. Production approval.
7. Listing marketplace Siigo.

**Duration:** 2-6 semanas típico. **Bloqueador real** para Day 4 sprint MVP.

**Plan B: Alegra API.**

Alegra tiene proceso partner más abierto:
1. Crear cuenta developer en `developer.alegra.com`.
2. Request API key.
3. Acceso inmediato a sandbox.
4. Production activation 24-48h.

**Alegra API coverage:** clientes, productos, facturas, notas de crédito, retenciones. Suficiente para MVP.

**Plan C: Contifico API.** Similar a Alegra, proceso rápido.

**Plan D: CSV export/import manual.** Contador descarga CSV del dashboard Contador e-Commerce, lo importa manualmente a Siigo/Contifico/Alegra desktop. MVP fallback no ideal pero funciona.

### 7.6 Stripe / Paddle / Lemon Squeezy

**Stripe Atlas USA LLC setup:**
- Firstbase.io: USD 399 one-time + USD 99/año agent.
- Delaware franchise tax: USD 300-400/año.
- Mercury bank free.
- Accountant USA: USD 600-1,200/año (para Form 1120 o 1065).
- Stripe: 2.9% + USD 0.30 per charge (USA) o 3.4% + USD 0.30 (international).
- **Total first year: USD 1,500-2,200.**

**Paddle MoR:**
- Setup: USD 0.
- Commission: 5% + USD 0.50 per transaction.
- Tax compliance global incluido (VAT EU, GST, sales tax USA).
- Approval: 48h.
- **Total first year: 5% of revenue. Simpler.**

**Lemon Squeezy:** similar a Paddle. 5% + USD 0.50. Mejor DX indie hacker.

**Recomendación V12:** Paddle MoR para MVP 12d (simplicidad + approval 48h), migrar a Stripe Atlas mes 6 cuando MRR >USD 10K (fees mejores justifican complejidad).

---

## 8. Riesgos técnicos / regulatorios / negocio

### 8.1 Riesgos técnicos

**R1. Siigo API partnership delay 2-6 semanas.** Prob 80%. Mitigación: Plan B Alegra como primary integration.

**R2. Uanataca API downtime 4-8h/mes.** Prob 20%. Impact: facturas no firman, cola acumula. Mitigación: queue con retry + fallback a self-hosted Java lib (v2). SLA Uanataca 99.5% (4h downtime/mes max).

**R3. SRI WSDL cambios estructurales XSD.** Prob 50% en 12 meses. Impact: refactor 40-80h. Mitigación: monitoreo resoluciones SRI mensual + adapter pattern con versioning XSD.

**R4. Shopify App Store rechazo review.** Prob 30%. Mitigación: Custom App link directo (bypass review). Re-submit con fixes.

**R5. Claude Code bugs en generación XML complejo.** Prob 40% primeras 2 semanas. Mitigación: validator XSD 2.32 automatizado + 100 XML tests sintéticos pre-launch.

### 8.2 Riesgos regulatorios

**R6. SRI cambia algoritmo claveAcceso o estructura XML.** Prob 10-20% en 12 meses. Impact: todas las facturas generadas inválidas durante 2-4 semanas. Mitigación: monitoreo activo + partnership con asesor tributario EC que avise con 30-60 días de anticipación.

**R7. Responsabilidad legal por factura mal generada.** Prob 60% al menos 1 caso/año. Impact: demanda posible. Mitigación: ToS robusto + disclaimers "herramienta de apoyo, contribuyente responsable final" + logs auditables + seguro E&O USD 250-500K contratado mes 6 cuando volumen lo justifique.

**R8. NAC-DGERCGC25-00000017 revertida o modificada.** Prob 15%. Impact: Radar SRI pierde urgencia. Mitigación: Radar es solo 1 de 4 módulos core; sync Shopify + dashboard + Siigo integration sobreviven.

**R9. Siigo lanza native Shopify integration con radar.** Prob 25-35% en 12 meses. Mitigación: ventaja first-mover en contador flat-fee + dashboard consolidado que Siigo no tendrá nativamente + moat via relaciones con 50+ contadores activos mes 12.

### 8.3 Riesgos negocio

**R10. TAM EC real menor a estimado.** V2 iter-12: tiendas Shopify EC con revenue >USD 10K/mes probablemente 500-1,500, no 3-8K. Con ratio 1 contador / 25 tiendas, serían 20-60 contadores flat-fee EC realistas. Mitigación: expansión LATAM Tiendanube mes 6-9 multiplica TAM 5-8x.

**R11. Churn alto inesperado.** Mitigación: feature retention (dashboard, radar, alerts). Cohort analysis mes 2. Si churn >20%, pivot a LOPDP.

**R12. Burnout solista mes 3-4.** Mitigación: kill-switch KS-Burnout pre-comprometido + consulting agreement con 1-2 devs EC backup part-time desde mes 4 (USD 1-2K/mes).

**R13. Competencia freelancer Workana con relación contador.** Mitigación: re-pivot buyer al contador flat-fee (no merchant) elimina competencia directa.

---

## 9. Plan validación 30 días con 3 contadores pilotos warm

### 9.1 Criterios para elegir los 3 pilotos

1. **Contador flat-fee confirmado** (no por hora).
2. **20-50 tiendas Shopify en portafolio** (sweet spot).
3. **WhatsApp/email responde en <24h** (disponibilidad feedback).
4. **Diverso:** 1 indie solo (20-30 tiendas), 1 pequeño estudio (30-50 tiendas), 1 con 5+ años experiencia EC e-commerce.

### 9.2 Objetivos 30 días

1. **Día 1-7 (activación):** 3 pilotos onboardead completamente. Certificado firma uploaded. Tiendas conectadas (mínimo 20 por piloto = 60 tiendas total).
2. **Día 8-14 (operación):** primer mes operativo con producción real. 40-80 facturas generadas por piloto (total 120-240 facturas real). Radar detecta 2-5 anulaciones por piloto (total 6-15). Pilotos anulan via one-click.
3. **Día 15-21 (feedback):** 3 calls 45min + feedback form. Bugs reportados + feature requests + NPS.
4. **Día 22-30 (iteración + conversion):** fix bugs críticos (top 3) + iterate UX pain points. Pilotos confirman continuación post-60d gratis.

### 9.3 Métricas de validación

- **Activación:** 3/3 pilotos con 100% tiendas conectadas + certificado firmado.
- **Uso:** >80% facturas auto-generadas sin intervención manual por piloto.
- **Retención:** 3/3 pilotos dicen "lo pagaría después del periodo gratis".
- **NPS:** >50 (excelente para SaaS B2B early).
- **Referrals:** 2+ contadores referidos por los pilotos vía WhatsApp.

### 9.4 Kill-switches piloto 30d

- **KS1 (día 7):** si <2 pilotos activaron al 100%, pausar marketing outbound. Focus en eliminar friction onboarding.
- **KS2 (día 21):** si NPS <30, discovery calls con los 3 pilotos sobre major dissatisfier. Pivot si estructural.
- **KS3 (día 30):** si <2 pilotos confirman pagar, **señal fuerte** de product-market mismatch. Rotar a Plan B LOPDP wedge freelance.

---

## 10. Plan B si no valida (rotar a LOPDP #2)

### 10.1 Condiciones para activar Plan B

- <2 de 3 pilotos confirman pagar post-60d gratis (mes 2).
- <40 signups orgánicos waitlist semana 4 post-launch.
- Siigo API partnership cerrado + Alegra + Contifico todos rechazados en 3 semanas.
- Cohort churn mes 2 >25%.

### 10.2 Transición a LOPDP en 14 días

**Día 1-3:** comunicar a pilotos decisión. Refund pro-rata. Mantener product como maintenance mode sin nuevas features.

**Día 4-10:** pivotar stack:
- Mantener auth + multi-tenant schema + RLS.
- Drop Shopify/Tiendanube/Siigo/Uanataca/SRI modules.
- Agregar: Registro Actividades Tratamiento, inbox ARCO+, templates contratos Encargados, simulador brecha, DPIA guiado.
- Infra reuse 40-50%.

**Día 11-14:** landing LOPDP + outreach wedge #1 freelance consultor EC.

### 10.3 Target mes 1-3 Plan B

5-10 consultores freelance paying USD 299/mes = USD 1.5-3K MRR. Ticket más bajo pero ciclo 1-7 días. Base para tier Pro salud mes 4-6.

### 10.4 Plan C: consultoría productizada EC + Designer Pack MCP

Si Plan B también falla semana 12: consultoría compliance audit USD 1.5-2.5K × 2-3/mes = USD 3-7.5K/mes + Designer Pack MCP hedge paralelo (free plugin + consulting referrals). Dar runway 6-12 meses para repensar.

---

## 11. Upside 5% / 20% / 50% TAM (500 contadores EC / 10% de 5K contadores activos)

### 11.1 TAM EC (ya verificado V11)

- **Contadores activos EC (RUC):** ~5,000.
- **Especializados en e-commerce:** ~500 (10% del total, estimación V11).
- **Flat-fee con 20-50 tiendas:** ~200-500 (50-100% de los especializados).

### 11.2 Penetración 5% (25 contadores EC)

- ARPU blended USD 550.
- MRR: USD 13,750.
- ARR: **USD 165,000**.
- Viable lifestyle. Mes 12-18 realista.

### 11.3 Penetración 20% (100 contadores EC)

- ARPU: USD 600.
- MRR: USD 60,000.
- ARR: **USD 720,000**.
- Growth saludable. Mes 18-24. Agregado hire 1 engineer part-time + 1 customer success.

### 11.4 Penetración 50% (250 contadores EC)

- ARPU: USD 650.
- MRR: USD 162,500.
- ARR: **USD 1,950,000**.
- Mes 30-36 optimistic con expansión LATAM Tiendanube AR/MX/CO activa. Funding seed considerado.

### 11.5 Expansión LATAM Tiendanube

Tiendanube total: 180K marcas en LATAM. Si replicamos en AR + MX + CO con 5-8% penetración equivalente:
- Argentina: 50K marcas × 5% = 2,500 tiendas × 1 contador / 25 tiendas = **100 contadores AR × USD 600 = USD 60K MRR AR**.
- México: 40K marcas × 5% = 2,000 tiendas = **80 contadores × USD 600 = USD 48K MRR MX**.
- Colombia: 30K marcas × 5% = 1,500 tiendas = **60 contadores × USD 600 = USD 36K MRR CO**.
- Total LATAM agregado: **USD 144K MRR = USD 1.73M ARR adicional** en mes 18-30.

### 11.6 Upside 24m final

- **Base:** USD 720K ARR (100 contadores EC).
- **Upside con LATAM:** USD 2.5M ARR (100 EC + 150 AR/MX/CO).
- **Downside:** USD 120K ARR (20 contadores EC, lifestyle).

---

## 12. Por qué Combinación D venció en V11 bajo anchor EC-first

### 12.1 Los 7 factores decisivos

1. **Score V2 adversarial 8.8** — el más alto del ejercicio completo. Superior a Proposal AI 8.15, PDF API 7.35, UX Critique 7.15, LOPDP pivoteado 8.2.
2. **EC-anchor fit 10/10** — producto 100% EC por regulación SRI + NAC-DGERCGC25-00000017 + Siigo/Alegra/Contifico APIs + Uanataca firma. No puede vivir fuera.
3. **Warm-path 9/10 (el más alto del Top 3)** — cliente identifica 5-8 contadores flat-fee EC pre-código vía Enregla + grupo FB 15-20K miembros + 3 YouTubers contabilidad EC.
4. **Moat regulatorio 9/10** — SRI + NAC-DGERCGC25-00000017 + Uanataca + Siigo APIs + régimen RIMPE. Conocimiento local profundo = barrera competidor global 12-24 meses.
5. **Ship 12d 70% con Day 8 NO crítico** — contraste vs Proposal AI Day 8 Slack (55%). Scope 85-91h con integraciones conocidas (Shopify OAuth bien documentado, Siigo/Alegra APIs manageable).
6. **Cash flow inmediato 8/10** — ciclo 7-21d por contador, annual upfront push 30% penetración primer mes = USD 15-25K cash upfront. Transforma runway.
7. **Savings-share aplicable fuerte** — tiempo contador + multas SRI + re-digitación = ahorro cuantificable auditable. Opción "flat USD 19 O 15% del ahorro" es pitcheable (aunque 90% elige flat).

### 12.2 El insight más importante del ejercicio

Combinación D ganó **no porque sea el producto más elegante ni el de mayor upside teórico**, sino porque **re-identifica al contador flat-fee como buyer unificado de dos productos V1 separados** (Shopify merchant y Radar contador individual). Ningún otro candidato del shortlist tiene esta cualidad de "desfragmentación de persona". Es el patrón arquitectural más defendible en mercados LATAM hiperverticales: encontrar al humano donde dos problemas convergen en uno, no juntar features.

V2 iter-17 lo identificó: "las mejores combinaciones del ejercicio NO son 'junta dos productos buenos para crear uno mejor' (patrón A, F, G — todos bajaron o igualaron score). Son 're-identifica al humano donde dos productos heridos convergen en uno solo y el problema letal de cada uno desaparece' (patrón D)". Este es el único tipo de combinación que multiplica valor en vez de dividirlo.

V10 la puso como #2 por priorizar upside global de PDF API. V11 bajo anchor EC-first la coronó #1 porque el anchor multiplica el peso de moat regulatorio (5% → 20%) y warm-path desde EC (10% → 25%), invirtiendo el ranking.

V12 plasma Combinación D como el #1 definitivo. Fin del análisis.

---

**Fin Vuelta 12 Deep Dive — Combinación D "Contador e-Commerce".**

**Longitud estimada:** ~8,000 palabras.

**Documentos relacionados:**
- `final/vuelta-12-definitivo.md` — master.
- `final/vuelta-12-definitivo.html` — companion visual.
- `final/vuelta-12-mockups.html` — mockups SVG del producto.
