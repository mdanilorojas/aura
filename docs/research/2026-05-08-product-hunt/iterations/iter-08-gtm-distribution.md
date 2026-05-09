# Iteración 08 — Go-to-Market y distribución

**Fecha:** 2026-05-08
**Propósito:** para cada uno de los 8 candidatos supervivientes de iter-06, diseñar un plan realista de adquisición de los primeros 10-30 clientes de pago, aterrizado en canales concretos, presupuesto $0-2K/mes, y horizonte 12 días + 30 días + 90 días.
**Sesgo:** cliente es solista, sin equipo, sin presupuesto grande de paid, red profesional ecuatoriana y capacidad de operar remoto en inglés (USA/EU). Buyer persona, canal, pricing y fricción #1 se aterrizan por candidato. Se asume integración lectora de las notas de pricing (savings-share donde aplica) y de mercado (paralelo LATAM + global si el producto lo permite).
**Regla dura:** si un canal no puede entregar señal en 30 días con <$500 invertidos, no clasifica como canal #1.

**Los 8 candidatos supervivientes:**

1. LOPDP-in-a-box (iter-06 score 9.3 feasibility, iter-04 score 9.0, iter-05 defensibilidad 9).
2. Enregla Multi-Sede (iter-06 score 9.5, iter-04 score 8.0, iter-05 score 10).
3. Dashboard obligaciones PyME EC (iter-06 score 9.0, iter-05 score 9).
4. ATS-as-a-Service / Radar SRI (iter-06 score 7.8, iter-04 score 7.5).
5. ARCSA farmacias (iter-06 score 8.3, iter-04 score 6.8).
6. Third-party risk UAFE (iter-06 score 2.8 feasibility pero iter-05 score 9 moat).
7. Shopify/Tiendanube → SRI sync (iter-06 score 7.0, iter-04 score 6.8).
8. Voice AI vertical en inglés USA/EU (iter-04 sorpresa: mercado EU/US menos saturado que LATAM-ES).

---

## Marco común de evaluación (canales por candidato)

Para cada candidato se evaluarán los siguientes 9 canales con una clasificación rápida de (a) probabilidad de tracción en 30 días, (b) costo mínimo útil, (c) qué mensaje usar:

1. **Cold outreach LinkedIn.** Segmentación por título + empresa + geografía, mensaje personalizado, plantilla de seguimiento a 7 días. Volumen realista solista: 40-80 contactos manuales/semana.
2. **Product Hunt launch.** Evaluación de si la categoría pega con audiencia PH (indie hackers, devs, PM global). No todos los productos tienen fit en PH.
3. **SEO español/inglés.** Keywords reales con volumen (Ahrefs/Semrush estimados), tiempo-a-primer-resultado realista (2-4 meses para long-tail, 4-12 meses para head terms).
4. **Content / newsletter / influencers.** Colabs con creadores de nicho, guest posts, newsletters de nicho.
5. **Partnerships.** Contador, abogado, consultora, cámara, proveedor de firma, banco, distribuidor: quién puede ser multiplicador.
6. **Product-led growth.** Free tier o freemium diseñado para arrastrar al paid. Viral loop si existe.
7. **Comunidades específicas.** Grupo de FB/LinkedIn/Discord/Slack/WhatsApp donde el buyer existe AHORA y es accesible.
8. **Paid ads.** Canal (Google, Meta, LinkedIn) + presupuesto mínimo para tener señal estadística (típicamente $300-800/mes).
9. **Integration marketplace.** Shopify App Store, Siigo partner, Zapier, Stripe partner, Vapi marketplace — inbound orgánico con listing.

---

## Candidato 1 — LOPDP-in-a-box

### A. Buyer persona específico

**Buyer primario (quien firma el cheque):**
- **Rol exacto:** CEO o Gerente General de PyME con 50-500 empleados, facturación USD 500K-20M/año. En empresas >200 empleados, el buyer suele ser el **CFO** o el **Gerente Legal/Compliance** (si existe). Vertical típico: salud, educación, e-commerce, financieras no bancarias, retail con programas de fidelización (todos tratan datos sensibles o a gran escala).
- **Edad:** 35-55 años. 80% hombre (sesgo estructural del segmento C-level en EC).
- **Perfil psicológico:** risk-averse después de ver las sanciones públicas LIGAPRO ($259K) y FEF ($195K). No es early adopter, pero sí "tengo miedo de ser el siguiente sancionado".

**Buyer secundario (user y champion interno):**
- **Rol:** DPO designado (cuando aplica), abogado interno, o RRHH manager. En PyMEs pequeñas, el dueño mismo.
- El **champion típico** es alguien que leyó sobre LIGAPRO y fue a su CEO a decir "tenemos que hacer algo".

**¿Dónde vive online?**
- LinkedIn EC (grupos "Gerentes PyME Ecuador", "Contadores Públicos del Ecuador", "RRHH Ecuador").
- Newsletters de estudios jurídicos: DLA Piper EC, Pérez Bustamante & Ponce, Bustamante Fabara, Robalino, Corral Rosales.
- Medios digitales: **Primicias**, **Vistazo**, **Gestión**, **La Hora** (sección legal y económica).
- Grupos de Facebook cerrados de "Emprendedores Quito" (30K+ miembros), "Empresarios Guayaquil" (15K+), "Club PyME Ecuador" (8K).
- Eventos offline: Cámaras de Comercio Quito/Guayaquil/Cuenca, Expo PyME anual, AmCham Ecuador.

**¿Cómo compra SaaS?**
- Con comité pequeño: CEO + abogado externo + gerente IT. Ciclo 3-6 semanas.
- Fuerte preferencia por **referencia directa** ("lo usa mi competencia", "me lo recomendó mi abogado").
- Prueba gratis/demo guiada: sí la aceptan pero no convierten por self-serve. Requieren llamada de 30 minutos.
- Pago mensual o anual. Anual con 10-15% descuento es estándar. Crédito 30-60 días en empresas medianas (anticipar).

### B. Canales de adquisición (ranking)

**#1 — Partnerships con estudios jurídicos LOPDP (alto impacto, bajo costo, mediano plazo).**
Los 20-30 estudios jurídicos de Ecuador que venden asesorías LOPDP ($3K-8K implementación + $800-3K/mes retainer) están perdiendo clientes PyME que no pueden pagar ese ticket. **La propuesta:** el estudio jurídico refiere al SaaS por 20% revenue-share perpetuo, y el SaaS les deriva upsells de consultoría personalizada (DPIAs complejas, litigios). Los estudios prioritarios: **Orizontel, In-Iure, Novigotek, StatusEC, Bustamante Fabara (módulo privacidad), DLA Piper EC, Pérez Bustamante & Ponce, Corral Rosales, Robalino, Sphere Legal**. Si 5 firman, cada uno deriva 3-5 clientes/mes = 15-25 clientes/mes después del mes 2.

**#2 — Cold outreach LinkedIn muy segmentado (señal en 14 días).**
Segmento: `"Director General" OR "CFO" OR "Gerente Legal" OR "DPO"` + geografía `Ecuador` + tamaño empresa `51-500`. Volumen: 60 conexiones/semana (límite LinkedIn seguro) × mensaje personalizado ("Vi que [empresa] está en [sector sensible]. Después de las sanciones a LIGAPRO de $259K, muchas empresas como la suya están construyendo su Registro de Actividades. Armé una herramienta que lo genera en 30 minutos. Te muestro 15 minutos?"). Conversion realista: 3-5% conexión → meeting, 25-35% meeting → trial, 35-50% trial → paid. = ~2-3 clientes/mes con 240 mensajes/mes.

**#3 — SEO long-tail español (señal en 8-12 semanas).**
Keywords con intent alto, volumen moderado, competencia baja-media:
- `registro de actividades de tratamiento ecuador` (~200-500 búsquedas/mes, KD 15-25).
- `cómo cumplir LOPDP ecuador` (~150-300/mes, KD 10-20).
- `multa LOPDP ecuador LIGAPRO` (~100-250/mes, intent altísimo).
- `DPO ecuador obligatorio` (~100-200/mes).
- `aviso de privacidad ecuador plantilla` (~150-400/mes).
- `notificación brecha SPDP` (~50-150/mes).
- `contrato encargado de tratamiento ecuador` (~100-250/mes).

**Estrategia:** 20 artículos long-form (1,500-3,000 palabras) respondiendo cada keyword, generados con Claude Code + revisión humana. Cada artículo termina con CTA "genera tu [artefacto] en 5 minutos con [producto]". Primer ranking top-3 a 10-14 semanas, tráfico orgánico útil desde semana 12.

**#4 — Content/Newsletter co-marketing.**
Colab con **In-Iure (Andrea Reyes Hurtado)** — es la abogada que publica el contenido más citado de sanciones SPDP. Propuesta: webinar conjunto "Primeras sanciones SPDP: qué aprendimos", audiencia LinkedIn + cámaras. El producto sale mencionado como herramienta complementaria. Similar con **Orizontel** (publican la guía LOPDP más leída).

**#5 — Comunidades específicas.**
- Grupo LinkedIn "Protección de Datos Personales Ecuador" (~1,500 miembros, activo).
- Grupo WhatsApp "DPOs Ecuador" (existe, acceso por referencia; una vez entras, oro puro: 80-150 personas que SON el buyer).
- Grupo FB "Compliance Ecuador" (~3K miembros).
- Slack/Discord: no aplica (comunidad no-técnica).

**#6 — Product Hunt launch.**
Fit audiencia: **bajo-medio**. PH es principalmente indie hackers USA/EU; LOPDP EC no les importa. **Decisión:** NO hacer launch PH como canal principal. Sí usarlo para credibilidad + backlink (el badge "Featured on PH" se muestra en landing). Spanish-speaking PH es marginal.

**#7 — Paid ads.**
- **Google Ads búsqueda** sobre las 7 keywords de arriba: $400-600/mes con CPC $0.80-2.00 rindiendo 15-25 leads/mes. Canal más eficiente para este buyer.
- **LinkedIn Ads** retargeting a quienes visitaron la landing: $300/mes, buyer B2B senior.
- **Meta/Instagram ads:** NO — audiencia no está ahí en modo compra.
- **Total recomendado:** $700-900/mes una vez haya landing con conversión >1.5%.

**#8 — Product-led growth.**
- **Free tier útil:** generador público de "Aviso de Privacidad" con branding del producto. Widget embebible gratis que lleva "Powered by [producto]" para viral loop. Similar a Calendly/Mailchimp early days.
- **Trial:** 14 días full access, sin tarjeta. Conversión realista 8-15%.
- **Savings calculator en landing:** "Si tu empresa factura $X, tu multa por infracción grave puede ser $0.007X a $0.01X. Nuestro plan cuesta $Y/año = amortización en Z días evitando una multa."

**#9 — Integration marketplace.**
- **Supabase partners / developer directory:** backlink + legitimidad DX-oriented.
- **Cámara de Comercio de Quito marketplace:** sí tienen directorio de proveedores, low-cost $200-400/año pero el buyer lo consulta cuando busca "proveedor LOPDP" (intent alto).

### C. Primer milestone realista

- **Día 30:** 5-8 clientes paid ($300-600 MRR). Mezcla: 2-3 clientes del outreach LinkedIn directo del cliente, 2-3 de partnerships con 1-2 estudios jurídicos que ya firmaron, 1-2 de warm intros a PyMEs conocidas.
- **Día 90:**
  - **Base:** 20-30 clientes paid, MRR $1,500-3,000.
  - **Hit:** 50-70 clientes, MRR $4,000-7,000, 2-3 estudios jurídicos aportando 5+ clientes/mes cada uno.
  - **Fracaso:** <10 clientes, MRR <$800, ciclo de ventas más largo que 45 días, CEO target no entiende el producto.
- **Día 365:** base realista 250-400 clientes, MRR $18K-32K = ARR $200K-400K. Upside: $700K-$1M ARR si expande a Colombia (Habeas Data) / Perú (LPDP) con adaptación 60% del producto.

### D. Pricing concreto

- **Starter: $49/mes USD** — 1 empresa, 1 RUC, registro actividades, 5 avisos de privacidad, 10 contratos encargados, inbox ARCO+.
- **Growth: $149/mes USD** — multi-RUC hasta 3, DPIAs guiados, notificación de brechas, 50 contratos, widget público.
- **Pro: $399/mes USD** — multi-RUC ilimitado, auditoría continua, brechas con simulacro, API, soporte prioritario.
- **DPO-as-a-Service: $799/mes USD** — todo lo anterior + humano revisor mensual (servicio híbrido SaaS+consultoría).
- **Anual:** 12% descuento (10 meses por año).
- **Trial:** 14 días full access, sin tarjeta.
- **Savings-share opcional:** NO prioritario. El ahorro (multa evitada) es probabilístico, no medible. Posible en Pro: "garantizamos tu compliance o devolvemos 3x el fee" como marketing, pero no como pricing formal.

### E. Fricción #1 antes de lanzar

**Validación legal de las plantillas.** Si el producto genera un Registro de Actividades o un contrato con Encargado que está mal redactado, y un cliente se sanciona, el SaaS hereda responsabilidad reputacional (y posible civil, dependiendo del ToS). **Resolución:** contratar 4-6 horas de asesoría con un abogado LOPDP certificado ($200-500 total) ANTES del día 1 de desarrollo, que revise las plantillas base. Idealmente, ese abogado se convierte en "advisor oficial" con 0.5% equity / revenue share por derivaciones. Hace doble función: validación + canal de referidos.

### F. Mercados prioritarios

- **Primary:** Ecuador (core; la ley es EC-específica).
- **Secondary (mes 6-12):** Colombia (Habeas Data, framework 90% overlap), Perú (LPDP), República Dominicana (LSPDP).
- **Tertiary (mes 12-24):** México (LFPDPPP).
- **No en USA/EU:** GDPR/CCPA ya están dominadas por Vanta/Drata/OneTrust; la competencia directa es brutal.
- **¿Paralelo EC + Global?** NO. Ecuador primero, luego LATAM hispana. Savings-share en EC, suscripción clásica en el resto.

---

## Candidato 2 — Enregla Multi-Sede

### A. Buyer persona específico

**Buyer primario:**
- **Rol exacto:** COO / Director de Operaciones / Gerente de Franquicias. En cadenas retail, restaurantes o farmacias con 5-500 sedes. En empresas más pequeñas (<20 sedes) es el Gerente General mismo.
- **Edad:** 38-55. 70% hombre.
- **Perfil psicológico:** "operations-obsessed". Le importa el número de locales compliant, el % de permisos vencidos, los minutos perdidos por inspecciones sorpresa. Usa Excel, pero **odia usar Excel**.

**Buyer secundario (user):**
- Gerente administrativo corporativo + secretarias que hoy manejan los PDFs + gestores externos.

**Cadenas target concretas (buscables y listables):**
- Farmacias: Fybeca (450 locales), Sana Sana (380), Cruz Azul (500+), Pharmacy's, MedCity, Farmacias Económicas.
- Restaurantes QSR: KFC, Burger King, Menestras del Negro, La Tablita, Yogurt Persa, Sweet & Coffee, Texas Chicken, Papa Johns.
- Retail: Supermaxi/Megamaxi (Corporación La Favorita, 270+ sedes), Mi Comisariato (Grupo El Rosado), TIA, Aki, Sukasa, De Prati, Etafashion.
- Hoteles: Casa Andina EC, Best Western EC, Ghl Hotels, Unique Hotels.
- Gimnasios: SmartFit EC, World Gym, Physique.
- Gasolineras: Primax, Petroecuador Pública (gobierno, skipear), Mobil, P&S.

**¿Dónde vive online?**
- LinkedIn ejecutivos de operaciones (segmento claro, títulos claros).
- **Asociación Ecuatoriana de Franquicias (AEF)** — gremio vivo, newsletter + eventos.
- Grupos FB/LinkedIn "Gerentes de Operaciones Ecuador", "Cadenas de Retail LATAM".
- Eventos: Expo Franquicias Ecuador (anual Quito/Guayaquil), Latin Franchise Summit.

**¿Cómo compra SaaS?**
- Ciclo largo: 2-4 meses. Compra por comité (COO + CFO + Legal + IT).
- Requieren **piloto en 2-3 sedes** antes de expandir.
- Ticket alto ($1K-3K/mes base, escalable por sede) requiere aprobación presupuestaria.
- Fuerte preferencia por **proveedor local con presencia** (les da tranquilidad que el proveedor pueda ir a su oficina si algo sale mal).

### B. Canales de adquisición (ranking)

**#1 — Cold outreach LinkedIn personalizado + videos Loom (alto impacto, costo $0, señal 21 días).**
El segmento es pequeño y super-identificable: ~300-500 ejecutivos de operaciones de cadenas EC con >5 sedes. Scrapeable por LinkedIn Sales Navigator (trial gratis 1 mes) o manual. Mensaje personalizado + video Loom de 90 segundos mostrando "tu cadena tiene 30 permisos vencidos en 60 días, así lo ve Enregla Multi-Sede". Alta conversion: 8-15% conectan → 40-60% acceptan demo (porque el dolor es real y el pitch es específico).

**#2 — Warm intros via Asociación Ecuatoriana de Franquicias (AEF).**
La AEF representa ~80 franquicias activas EC. **Acción concreta:** pagar membresía ($300-800/año), asistir al próximo evento presencial, hablar en meetup sobre "5 permisos que vencen silenciosamente en tu cadena". 1 charla = 15-30 conversaciones útiles. El cliente ya tiene red local ecuatoriana, esto amplifica.

**#3 — Partnerships con consultoras de permisos.**
Las consultoras que hoy cobran $200-1,500 por trámite de renovación (Gestores PyME, Asesores Jurídicos Corporativos EC) tienen 50-200 clientes cadena cada una. **Oferta:** Enregla Multi-Sede en white-label para la consultora, 30-40% margen para la consultora, el SaaS se embebe en la oferta de la consultora. Cierra 2-3 consultoras = 100-300 cadenas potenciales.

**#4 — Partnerships con proveedores ERP (Siigo-Contifico, SAP Business One reseller EC, Quipux).**
Las cadenas grandes ya tienen Siigo-Contifico. Integración lateral "Enregla Multi-Sede se sincroniza con tu Siigo" es un add-on vendible por el reseller ERP por 20% comisión. Los partners ERP de Siigo en EC son ~10 empresas, accesibles por LinkedIn.

**#5 — Content marketing vertical + case studies.**
Un caso estudio real de cadena ("Cómo [farmacia anónima de 30 locales] pasó de 8% permisos vencidos a 0.5% en 60 días con Enregla Multi-Sede") publicado en Medium/LinkedIn es la munición principal de sales para ciclos largos. Requiere al menos 1 cliente piloto con resultados medibles. Plan: cerrar piloto en mes 1-2, publicar case en mes 3.

**#6 — Product-led growth.**
**Limitado.** Este no es producto self-serve. Las cadenas no se onboardean solas. Sí tiene sentido un "scanner gratis" en la landing: "sube un CSV con tus sedes y actividades, te genero un reporte PDF con los permisos aplicables y sus vencimientos estimados". Lead magnet potente.

**#7 — Comunidades específicas.**
- Grupo LinkedIn "Retailers Ecuador" (~2K).
- WhatsApp "Gerentes de Operaciones QSR Ecuador" — existe, acceso por referencia.
- Foro privado AEF.

**#8 — Paid ads.**
- **LinkedIn Ads segmentadas** por puesto "COO / Operations Director / Franchise Manager" en EC + CO + PE: $500-800/mes. Ciclo largo pero lead quality alta.
- **Google Ads:** NO. Búsqueda no es donde están este buyer ("permisos cadena franquicia" tiene ~50 búsquedas/mes, muy pequeño).
- **Meta ads:** NO.

**#9 — Integration marketplace.**
- Siigo-Contifico partner marketplace (si existe).
- No aplica Shopify/Stripe partner.

**#10 (bonus) — Product Hunt launch.**
Fit: **bajo**. PH no es para productos enterprise LATAM B2B. Se puede usar para backlinks y para credibilidad pero no es canal primario.

### C. Primer milestone realista

- **Día 30:** 1-2 cadenas piloto firmadas (probablemente empezando con 3-5 sedes cada una a $200-500/mes en piloto a precio reducido → MRR $400-1K). El cliente tiene warm leads de Enregla core.
- **Día 90:**
  - **Base:** 3-5 cadenas paid, MRR $3K-7K.
  - **Hit:** 8-12 cadenas, MRR $12K-25K.
  - **Fracaso:** 0-1 cadena, ciclo que no cerró.
- **Día 365:** 15-30 cadenas, MRR $40K-90K = ARR $500K-1.1M. Conservador.

### D. Pricing concreto

- **Base fee:** $199/mes por cadena (cubre dashboard corporativo, roles, reportes).
- **Por sede:** $49/mes sede 1-10, $39/mes sede 11-50, $29/mes sede 51+.
- **OCR + upload masivo:** incluido.
- **Ejemplo:** cadena de 30 sedes = $199 + (10 × 49) + (20 × 39) = $199 + $490 + $780 = **$1,469/mes** = $17,628/año.
- **Anual:** 15% descuento ($14,984/año).
- **Enterprise (100+ sedes):** custom pricing, piso $4,000/mes.
- **Savings-share opcional:** SÍ aplica. La cadena que paga hoy $30K/año en gestores externos puede cambiar a savings-share "pagas 30% de lo que ahorras en gestores" si demuestras baseline. Pero es más complejo contractualmente; usar como second-price para cadenas grandes que resisten la suscripción.

### E. Fricción #1 antes de lanzar

**Cadena piloto dispuesta a ser caso público.** El ciclo largo B2B cadenas se rompe con un solo caso real. Sin piloto convertido, todo el outreach produce "interesante, mándame más info" infinito. **Resolución:** el cliente debe tener 1-2 cadenas warm (probablemente de su red Enregla core) listas para onboarding día 1. Si no hay ninguna, arrancar Enregla Multi-Sede es suicidio comercial.

### F. Mercados prioritarios

- **Primary:** Ecuador.
- **Secondary (mes 3-9):** Colombia (similar fragmentación regulatoria municipal), Perú.
- **Tertiary (mes 9-18):** México, Chile.
- **No en USA/EU:** el problema existe pero los incumbentes (LogicGate, MetricStream, ServiceNow GRC) son difíciles de desplazar, y el mercado PyME USA ya tiene otras prioridades.
- **¿Paralelo EC + Global?** NO. EC primero, LATAM fragmentada después. Producto es regulatorio-dependiente.

---

## Candidato 3 — Dashboard obligaciones PyME EC

### A. Buyer persona específico

**Buyer primario (dos arquetipos):**

**Arquetipo A — Contador externo / estudio contable (ganador probable):**
- **Rol:** contador/contadora público autorizado (CPA) que maneja 20-80 PyMEs como clientes.
- **Edad:** 35-60 años.
- **Perfil:** hiperconservador tecnológicamente, pero forzado a digitalizar post-pandemia. Usa Siigo-Contifico + Excel + WhatsApp como stack.
- **Motor de compra:** "mis clientes me preguntan todos los días 'cuándo vence mi IVA', yo no puedo tener todos los calendarios en la cabeza".

**Arquetipo B — Dueño de PyME (5-50 empleados):**
- **Rol:** dueño operador. Factura $100K-2M/año.
- **Edad:** 30-55.
- **Motor de compra:** "no quiero que se me pase un vencimiento que me cueste una multa".

**¿Dónde vive online?**

Contadores:
- Grupo FB cerrado **"Contadores Públicos Autorizados del Ecuador"** (~15K-20K miembros, ultra-activo).
- Grupo FB "Contadores Ecuador" (similar, algo menor).
- Grupo FB "Club del Contador Ecuador" (~8K miembros).
- Grupo LinkedIn "Contadores Ecuador" (2-3K, menos activo que FB).
- **Federación Nacional de Contadores del Ecuador (FNCE)** — newsletter, eventos.
- **Colegio de Contadores Públicos del Azuay / Pichincha / Guayas** (asociaciones provinciales).
- YouTube: canales "El Contador Tributario" (30K+ subs), "Contabilidad al Día Ecuador".
- TikTok: @contador_tributario_ec y similares.

Dueños PyME:
- LinkedIn.
- Instagram financiero EC (cuentas como @finanzas_ec, @pymes_ecuador).
- Podcast "El Emprendedor Ecuatoriano".

**¿Cómo compran?**
- Contadores: decisión individual, pago personal o de estudio. Ticket bajo ($15-60/mes). Compra rápida si hay referencia de colega.
- PyME dueños: decisión individual pero ciclo más largo (1-3 semanas).

### B. Canales de adquisición (ranking)

**#1 — Grupos de Facebook de contadores (bajo costo, tracción alta, 14 días).**
Estrategia: **NO spam**. Cliente se une al grupo, comenta útilmente por 2 semanas, construye perfil, luego publica: "Después de la resolución NAC-DGERCGC25-00000017, me harté de olvidar anulaciones del día 7. Armé un dashboard que me avisa. Si alguien quiere probarlo gratis, comente 'yo'." **Patrón real:** este tipo de post en grupos de contadores EC genera 100-300 comentarios. Conversion realista 8-15% trial → paid = 15-45 clientes del primer post. Replicar mensualmente con ángulo distinto.

**#2 — Colab con YouTubers/TikTokers de contabilidad EC.**
**Canales concretos:** "El Contador Tributario" (30K+ subs), "Contabilidad al Día Ecuador", "Tu Asesor Tributario". Pago por review honesto ($200-500) o affiliate revenue-share (20-30% por cliente referido). 1 video = 2-5K views con audiencia ultra-target.

**#3 — Newsletter "TribuExcel" / "BP-One" co-marketing.**
Publicaciones contables EC (BP-One, TribuExcel, Derecho Ecuador) tienen newsletters con 2K-15K subs de contadores. Guest post mensual + CTA al producto = 10-30 signups por publicación.

**#4 — SEO español.**
Keywords:
- `calendario tributario ecuador 2026` (~800-2K/mes).
- `vencimientos sri ecuador` (~500-1.5K/mes).
- `cuándo se paga iva ecuador` (~1K-3K/mes).
- `obligaciones pyme ecuador` (~300-600/mes).
- `calendario iess ecuador` (~400-800/mes).
- `fechas declaración impuesto a la renta ecuador` (~500-1K/mes).

**Estrategia:** calendario interactivo público (gratis, genera backlinks) + 30 artículos FAQ. Tiempo-a-rank: 10-14 semanas. Este producto es SEO-perfecto porque las queries son de intent alto + evergreen.

**#5 — Partnerships con software de facturación (Siigo-Contifico, Alegra, Facturasmart).**
Los 4 grandes del mercado contable EC tienen marketplace o partner program. El Dashboard se integra lateralmente ("importa tu Siigo, vemos qué vence"). Afiliación 20% revenue-share.

**#6 — Product-led growth (fuerte en este candidato).**
- **Free tier potente:** calendario público navegable (sin login) con todas las fechas SRI/IESS/LOPDP/Superintendencia/ARCSA/MDT 2026. Cada fecha linkea a un artículo con CTA a "suscríbete para alertas personalizadas". Este es el viral loop natural. Mismo patrón que TaxJar en USA.
- **Trial 30 días** sin tarjeta.
- **Referral program:** contador que invita a otro contador = 1 mes gratis cada uno.

**#7 — Comunidades específicas.**
- Grupo WhatsApp "Contadores RIMPE Ecuador" (existe, accesible por referencia).
- Telegram "Actualización Tributaria Ecuador" (~1K miembros).

**#8 — Paid ads.**
- **Google Ads búsqueda** sobre las keywords SEO: $300-500/mes. Canal muy eficiente.
- **Meta Ads a contadores** en EC con intereses "accounting", "taxation", "SRI": $300-400/mes.
- Total: $600-900/mes cuando haya landing validada.

**#9 — Integration marketplace.**
- Siigo-Contifico marketplace / partner directory.
- Alegra app store (existe, con apps terceros).
- Zapier integration: trigger "new invoice in Siigo" → action "mark obligation in dashboard". Bajo costo de desarrollo, alto valor de descubrimiento.

**#10 — Product Hunt launch.**
Fit: **bajo** (audiencia PH es global, calendario tributario EC es muy local). No canal primario.

### C. Primer milestone realista

- **Día 30:** 15-40 clientes paid (mezcla contadores $19/mes + dueños PyME $19/mes). MRR $300-800.
- **Día 90:**
  - **Base:** 80-150 clientes, MRR $1.6K-3.5K.
  - **Hit:** 300-500 clientes, MRR $6K-12K (si 1 video viral en canal contador + 1 grupo FB estalla).
  - **Fracaso:** <30 clientes, MRR <$600.
- **Día 365:** 800-2,000 clientes, MRR $18K-50K = ARR $200K-600K.

### D. Pricing concreto

- **Free tier:** calendario público, 1 empresa, alertas email básicas. Viral loop.
- **PyME básico: $19/mes** — 1 empresa, multi-usuario (dueño + contador externo), alertas WhatsApp + email, base de conocimiento completa.
- **Contador multi-cliente: $49/mes** — hasta 30 empresas. $79/mes hasta 100.
- **PyME Pro: $49/mes** — multi-RUC (hasta 5), integración Siigo/Alegra.
- **Anual:** 15% descuento.
- **Savings-share:** NO aplica. El ahorro es probabilístico (multas evitadas) y ya hay baseline inexistente.

### E. Fricción #1 antes de lanzar

**Contenido regulatorio preciso y actualizado.** El dashboard es inútil si una fecha está mal. Un contador que vea un error pierde confianza y churnea. **Resolución:** validación con 1 contador aliado (4-6 horas, $100-200) + suscripción $30/mes a BP-One o TribuExcel para updates regulatorios mensuales. Alternativa: scrape de sri.gob.ec/calendarios y notificación al dueño cuando cambian reglas.

### F. Mercados prioritarios

- **Primary:** Ecuador (100% local).
- **Secondary:** ninguno razonable sin re-build completo.
- **No paralelo global:** producto hiperlocal. **Esto es monetización LATAM-EC específica, no global.**

---

## Candidato 4 — ATS-as-a-Service / Radar SRI

### A. Buyer persona específico

**Buyer primario: el contador independiente.**
- **Rol:** CPA con 20-80 empresas clientes. Maneja mensualmente ATS, declaraciones IVA, retenciones.
- **Edad:** 35-55.
- **Perfil:** ya vimos en candidato 3 (mismo segmento). Diferencia: este es el contador que SÍ paga por software de calidad porque le ahorra horas, no el contador que usa Excel todo.

**Buyer secundario:**
- Jefe contable de PyME mediana (50-500 empleados) con asistentes contables.

**¿Dónde vive online?**
Mismas comunidades que candidato 3, pero con filtro adicional: este buyer **sí** está en subgrupos más técnicos:
- FB "ATS DIMM Ecuador" (~3K miembros, super-técnicos).
- WhatsApp "Contadores Tributaristas Ecuador".
- YouTube tutoriales DIMM/ATS.

**¿Cómo compra?**
- Decisión individual, pago personal o del estudio.
- Ticket $30-100/mes/cliente gestionado.
- **Muy receptivo a referencia peer-to-peer** ("mi colega la usa, me la recomendó").

### B. Canales de adquisición (ranking)

**#1 — Grupos contadores + canal "peer-to-peer" (tracción 7-14 días, costo $0).**
Mismo playbook que candidato 3 pero con ángulo más específico: "Genero mi ATS en 10 minutos desde los XML que ya recibí, cero DIMM, cero cuelgues. Me cansé de que el DIMM se rompiera, lo armé yo." Este post en grupo de contadores genera avalancha de comentarios.

**#2 — Colab con YouTubers contabilidad.**
Mismos canales. Demo en vivo "ATS en 10 minutos" = video viral garantizado.

**#3 — Partnerships con Siigo-Contifico / Alegra.**
Integración oficial vía API del proveedor. Siigo tiene programa partner. Ellos tienen 43K usuarios. Incluso 1% del funnel es 430 trials.

**#4 — Cold outreach a contadores en LinkedIn.**
Volumen alto (contadores EC son ~40K, muchos en LinkedIn). Segmento: "Contador Público" + Ecuador + 10+ conexiones. Mensaje directo con Loom de 60 segundos.

**#5 — Product-led growth fuerte.**
- **Free tier:** procesar 1 ATS de 1 empresa por mes gratis. El 80% de los contadores trabajan con múltiples clientes → incentivo directo a upgradear.
- **Trial:** 30 días, todas las empresas.
- **Referral:** 1 mes gratis por cada contador referido que pague.

**#6 — SEO español.**
Keywords:
- `generar ats ecuador` (~200-500/mes, KD 15).
- `dimm ats no funciona` (~100-300/mes, intent super-alto — el contador está frustrado en este momento).
- `anulación facturas electronicas día 7` (~200-400/mes, post-resolución 2025).
- `reoc ecuador` (~300-500/mes).

**#7 — Comunidades WhatsApp tributaristas.**
Oro puro pero acceso por referencia.

**#8 — Paid ads.**
- Google Ads "dimm ats no funciona", "error ats ecuador", "generar ats xml": $300-500/mes. CPC $0.50-1.20. Lead quality máxima (intent buying).
- Meta ads: marginal. Buyer no está en IG/FB cuando está en modo compra.

**#9 — Integration marketplace.**
- Siigo marketplace, Alegra app store si permite integraciones.

**#10 — Product Hunt:** bajo fit, skip.

### C. Primer milestone realista

- **Día 30:** 10-25 contadores paid × avg $49/mes = MRR $500-1.2K.
- **Día 90:**
  - **Base:** 50-100 contadores, MRR $2.5K-5K.
  - **Hit:** 200-400 contadores (si 1 grupo FB estalla + 1 youtuber lo hace), MRR $10K-20K.
  - **Fracaso:** <20, MRR <$1K.
- **Día 365:** 500-1,500 contadores, MRR $25K-75K = ARR $300K-900K.

### D. Pricing concreto

- **Free:** 1 empresa, 1 ATS/mes.
- **Indie contador: $19/mes** — hasta 5 empresas.
- **Pro contador: $49/mes** — hasta 30 empresas.
- **Estudio: $99/mes** — hasta 100 empresas, multi-usuario (2-3 asistentes).
- **Enterprise: $299+/mes** — empresa con contabilidad interna, 100+ RUCs, API, SLA.
- **Radar anulaciones (wedge puro):** standalone $9/mes por empresa monitoreada si el cliente no quiere ATS completo.
- **Anual:** 12% descuento.
- **Savings-share:** ALTA APLICABILIDAD. El contador cobra $50-200/mes a cada cliente por ATS; el producto le ahorra 2-4 horas/mes × $15-25/h = $60-200/mes en tiempo. **Propuesta dual-price:** "Pagas $49/mes fijo, O el 20% de lo que me demuestres que ahorraste en tiempo (solo si facturaste esas horas a tus clientes)". En práctica, 95% eligen fijo, pero el mensaje dual atrae.

### E. Fricción #1 antes de lanzar

**Acceso a API Siigo / Alegra / Contifico + estabilidad del scraping SRI buzón.** Siigo parnter onboarding es 1-3 semanas. **Resolución paralela:** (a) iniciar onboarding Siigo partner el día 1 con mail a partners@siigo.com, (b) arrancar MVP con **CSV upload + Alegra API** (más abierto), (c) scraping SRI buzón solo como feature secundaria, v2.

### F. Mercados prioritarios

- **Primary:** Ecuador.
- **Secondary:** NO. El ATS/DIMM es puramente ecuatoriano.
- **No paralelo global.**

---

## Candidato 5 — ARCSA farmacias

### A. Buyer persona específico

**Buyer primario:**
- **Rol:** dueño de farmacia independiente o regente farmacéutico (químico farmacéutico responsable).
- **Edad:** 40-65 años (el dueño). 30-50 (el regente).
- **Perfil:** MUY tradicional tecnológicamente. Usa Excel + cuaderno físico.
- **Motor de compra:** miedo al cierre. Las sanciones ARCSA incluyen cierre del establecimiento.

**Buyer secundario (canal más fuerte):**
- **Cadenas de farmacia:** Fybeca, Sana Sana, Cruz Azul, MedCity.
- Estas ya tienen sistemas internos, pero aún algunas usan parcialmente Excel para reportes ARCSA. Potencial upsell desde Enregla Multi-Sede.

**¿Dónde vive online?**
- Grupo FB "Farmacéuticos Ecuador" (~8K miembros).
- Grupo FB "Dueños de Farmacias Independientes Ecuador" (~3K).
- WhatsApp "Químicos Farmacéuticos EC" (existe).
- **Colegio de Químicos Farmacéuticos del Guayas / Pichincha** (gremios provinciales activos, newsletters).
- **Asociación Nacional de Farmacias (ANEFAR)** — newsletter, eventos.
- Distribuidoras: Difare, Leterago, Quifatex visitan farmacias personalmente → canal posible (ver #2).

**¿Cómo compra?**
- Decisión individual del dueño. Ticket bajo ($29-59/mes), ciclo rápido (1-2 semanas).
- Alta sensibilidad a precio.

### B. Canales de adquisición (ranking)

**#1 — Partnership con distribuidoras farmacéuticas (Difare, Leterago, Quifatex) — canal #1 real.**
Estas 3 distribuidoras visitan 4,500+ farmacias cada mes presencialmente con representantes. **Oferta:** white-label del producto, 30-40% revenue-share para la distribuidora, el representante lo introduce como "cortesía de [distribuidora] te ayudamos con ARCSA". Si 1 firma, acceso directo a 1,500+ farmacias. Este es EL canal. Requiere 4-8 semanas de ciclo de venta a la distribuidora.

**#2 — Colegio de Químicos Farmacéuticos + ANEFAR.**
Sponsoring de newsletter mensual ($300-500/edición) o webinar co-marcado "Cómo evitar cierre ARCSA 2025". Alto ROI porque la audiencia es 100% target.

**#3 — Grupos FB farmacéuticos.**
Post con tono educativo: "La Resolución ARCSA-DE-2025-001-DASP te obliga a reportar mensualmente. Armé una herramienta que lo genera. Gratis el primer mes para quien comente 'ARCSA'."

**#4 — Cold outreach LinkedIn.**
Segmento limitado (regentes/dueños farmacia en LinkedIn son <1,500). Valioso pero escala limitada.

**#5 — SEO.**
Keywords:
- `reporte arcsa farmacia` (~200-400/mes).
- `sisfarm arcsa cómo llenar` (~100-250/mes).
- `resolución arcsa 2025 farmacia` (~150-350/mes).
- `multa arcsa farmacia` (~50-150/mes, intent altísimo).

**#6 — Content: video tutorial ARCSA gratis.**
Serie YouTube "Cómo llenar SISFARM paso a paso" (canal de marca) que ranquea + genera autoridad + CTA al producto.

**#7 — Product-led growth.**
- **Free tier:** plantilla Excel descargable del formato ARCSA exacto + 1 reporte gratis/mes. Low tier pero gate para upgrade.
- **Trial:** 30 días.

**#8 — Comunidades farmacéuticos.**
Ya cubierto.

**#9 — Paid ads.**
- Google Ads sobre las keywords ARCSA: $200-400/mes. CPC moderado.
- Meta ads segmentadas "farmacéutico" + EC: $150-250/mes.

**#10 — Product Hunt:** fit bajo-nulo, skip.

### C. Primer milestone realista

- **Día 30:** 8-15 farmacias paid ($29-59/mes). MRR $250-700. (Es lento sin partnership con distribuidora firmada.)
- **Día 90:**
  - **Base:** 30-60 farmacias, MRR $1K-3K.
  - **Hit:** 200-400 farmacias (si Difare firma partnership mes 2), MRR $6K-18K.
  - **Fracaso:** <15 farmacias (distribuidora no firma).
- **Día 365:** 300-800 farmacias, MRR $10K-40K = ARR $120K-480K.

### D. Pricing concreto

- **Esencial: $29/mes por local** — reporte ARCSA mensual, inventario básico, historial.
- **Pro: $59/mes por local** — barcode scan, alertas vencimiento registros, integración POS (si se construye).
- **Cadena (5+ locales):** $25/local/mes esencial, $45 pro, volumen.
- **Anual:** 15% descuento.
- **Savings-share:** PARCIALMENTE aplicable. El ahorro es "multa evitada" o "cierre evitado". Difícil cobrar % porque el cierre es probabilístico, pero sí se puede calcular como ROI en landing ("evitar 1 cierre = $$$ perdidos en ventas × N días").

### E. Fricción #1 antes de lanzar

**Validación del formato exacto ARCSA con una farmacia piloto + un químico farmacéutico consultor.** El formato oficial tiene ambigüedades que solo se resuelven iterando. **Resolución:** cliente contacta 1-2 farmacias amigas día 1, químico farmacéutico consultor ($100-200 por 3-4 horas) revisa el output del producto, iteración antes de primera venta.

### F. Mercados prioritarios

- **Primary:** Ecuador (la regulación es EC-específica).
- **Secondary (mes 6-18):** Perú (DIGEMID), Colombia (INVIMA), México (COFEPRIS). Cada uno requiere adaptación 70% del contenido, 30% del código. Pricing similar.
- **No paralelo global:** farmaceutico es hiperregulado por país.

---

## Candidato 6 — Third-party risk UAFE

### A. Buyer persona específico

**Buyer primario:**
- **Rol exacto:** **Oficial de Cumplimiento** (compliance officer) / Chief Compliance Officer / Gerente Legal. En sujetos obligados: cooperativas de ahorro y crédito segmentos 1-4, financieras, aseguradoras, inmobiliarias grandes, notarios, constructoras grandes, casas de cambio, automotrices, casinos, concesionarios, empresas de alto volumen.
- **Edad:** 38-55. Educación formal: abogado o economista con especialización LAFT.
- **Perfil psicológico:** risk-averse profesional. Tiene que responder personalmente ante UAFE si algo falla. Multa personal real.

**Buyer secundario:**
- CFO / Gerente General (aprueba presupuesto después del compliance officer recomienda).

**¿Dónde vive online?**
- **ASOBANCA** (Asociación de Bancos Privados del Ecuador) — newsletter, eventos.
- **Red de Cooperativas del Ecuador (ACSB, UCACSUR)** — agrupan segmentos 3-4.
- **Colegio de Abogados** + especialización en derecho regulatorio.
- LinkedIn (segmento muy identificable: "Compliance Officer Ecuador", ~500-1,000 personas).
- Grupos LinkedIn: "Prevención de Lavado de Activos Ecuador", "Compliance LATAM".
- Eventos: **Congreso UAFE** (anual), capacitaciones ASOBANCA, certificaciones ACAMS.

**¿Cómo compra?**
- Ciclo LARGO: 3-8 meses.
- Comité: compliance officer + legal + CFO + riesgos + IT.
- **Requiere RFP** en empresas medianas/grandes.
- Paga anual, no mensual. Ticket $6K-30K/año.

### B. Canales de adquisición (ranking)

**#1 — Cold outreach LinkedIn ultra-personalizado (señal 30-45 días).**
Segmento: "Oficial de Cumplimiento" / "Chief Compliance Officer" / "Gerente Legal" + Ecuador + industria financiera/inmobiliaria/construcción. Volumen: 30-50 contactos personalizados/semana. Mensaje centrado en dolor específico ("el RESU manual de tus >100 transacciones mensuales es el 80% del tiempo de tu equipo; lo automatizo"). Conversion realista: 5-10% meeting, 20-30% trial, 30-40% paid a 6 meses. = 1-3 clientes/mes en meses 3-6.

**#2 — Partnership con ASOBANCA / Asociación de Cooperativas.**
Sponsoring de capacitaciones (ACAMS, certificaciones) + stand en congreso UAFE ($2K-5K pero acceso a TODOS los compliance officers del país) + webinar co-marcado. Este es el canal #2 real pero requiere ticket de entrada.

**#3 — Partnership con consultoras LAFT.**
Deltech Audit, HLB Ecuador, Due Diligence Ecuador, auditoras big-4 (KPMG, EY, Deloitte, PwC EC). Estas firmas recomiendan el producto a clientes que ya auditan. Revenue-share 20-30% + certificación como "producto recomendado por [firma]".

**#4 — Content técnico LinkedIn.**
Serie de posts del cliente en LinkedIn: "Cómo generar un RESU perfecto en 10 minutos", "Las 5 señales que UAFE mira y casi nadie reporta", "Listas PEP OFAC actualizadas: cómo automatizar la consulta". Cada post ataca una búsqueda del compliance officer. Construir autoridad personal es crítico para este ticket.

**#5 — Eventos presenciales UAFE / ACAMS / ASOBANCA.**
Asistir como speaker si se puede. Networking cara a cara vende este ticket de $10K-30K/año.

**#6 — SEO inglés + español.**
- `RESU UAFE ecuador` (~100-200/mes).
- `ROS reporte operación sospechosa ecuador` (~100-250/mes).
- `listas PEP ecuador` (~50-150/mes).
- `due diligence proveedores ecuador` (~80-200/mes).
- `sujetos obligados uafe` (~200-400/mes).

Volumen moderado pero intent altísimo (decisión B2B).

**#7 — Comunidades.**
- LinkedIn "Prevención Lavado Activos Ecuador" (~1.5K, activo).
- Grupos profesionales: ACAMS Ecuador chapter (~200-400 miembros, ultra-target).

**#8 — Paid ads.**
- LinkedIn Ads por puesto "Compliance Officer" + EC: $500-800/mes. Canal correcto.
- Google Ads sobre las keywords: $300-500/mes.

**#9 — Integration marketplace.**
- Partner con core bancario cooperativas (Lerion, Fitbank) — integración directa al core bancario es un deal-breaker positivo.

**#10 — Product Hunt launch:** fit nulo. Skip.

### C. Primer milestone realista

**IMPORTANTE:** este candidato NO cierra 10 clientes en 45 días realistamente. Ciclo B2B enterprise es 3-8 meses. El cliente solista tiene que aceptar ROI a 12+ meses.

- **Día 30:** 0-1 cliente paid (milagro). Típico: 3-5 RFPs en curso, 0 cerrados. MRR $0-500.
- **Día 90:**
  - **Base:** 1-3 clientes paid, MRR $2K-8K.
  - **Hit:** 5-8 clientes si ASOBANCA firma early, MRR $12K-30K.
  - **Fracaso:** 0 clientes tras 3 meses de pitches.
- **Día 365:** 10-25 clientes, MRR $25K-80K = ARR $300K-1M.

### D. Pricing concreto

- **Esencial: $299/mes** — hasta 100 proveedores/clientes monitoreados, listas PEP/OFAC, reporte UAFE básico.
- **Growth: $599/mes** — hasta 500, monitoreo semanal, API, alertas.
- **Pro: $999/mes** — hasta 2,000, monitoreo diario, SLA.
- **Enterprise: custom $2K-5K/mes** — ilimitado, integraciones core bancario, on-prem opcional.
- **Anual:** 20% descuento estándar en B2B enterprise.
- **Savings-share:** PARCIALMENTE aplicable. Ahorro = horas compliance officer + consultora externa. Difícil estructurar porque el ahorro incluye "multa no materializada" (probabilístico). Mejor suscripción fija en este segmento.

### E. Fricción #1 antes de lanzar

**Legalidad del scraping IESS/RDEP de datos de terceros sin consentimiento.** Es zona gris LOPDP que un compliance officer IDENTIFICARÁ y cuestionará. **Resolución:** (a) 4-8 horas abogado LOPDP ($200-400) para redactar ToS que cubre "interés legítimo de cumplimiento regulatorio UAFE", (b) no scrapear IESS en v1, solo Supercias + SRI + listas públicas OFAC/ONU, (c) para consultas sensibles partnership con buro de crédito (Equifax EC) con API formal.

### F. Mercados prioritarios

- **Primary:** Ecuador (core regulación UAFE).
- **Secondary (mes 9-24):** Colombia (GAFILAT + UIAF), Perú (SBS), México (CNBV). Frameworks LATAM similares, producto replicable con 50-60% del código.
- **No en USA/EU:** FinCEN, FCA están dominados por ComplyAdvantage, WorldCheck, Sardine, Alloy; competencia brutal.

---

## Candidato 7 — Shopify/Tiendanube → SRI sync

### A. Buyer persona específico

**Buyer primario:**
- **Rol:** dueño de e-commerce Shopify o Tiendanube en Ecuador, facturación $50K-$1M/año online.
- **Edad:** 28-45. 60% hombre.
- **Perfil:** digital-native, millennial o early Gen-X. Usa Instagram, TikTok, Meta Ads. Cómodo con SaaS.
- **Motor de compra:** doble digitación manual = horas perdidas + riesgo sancion SRI por factura atrasada.

**Buyer secundario:**
- Contador externo del e-commerce (influye en decisión).

**¿Dónde vive online?**
- **Grupo FB "Emprendedores Shopify Ecuador"** (~5K miembros).
- **Grupo FB "Ecommerce Ecuador"** (~12K).
- **Grupo FB "Tiendanube Ecuador"** (~3K).
- **Discord / Slack "Indie Ecommerce LATAM"** — más raro pero existen.
- **Instagram** cuentas @ecommerce_ecuador, @tiendas_online_ec.
- YouTube: canales "Shopify en Español Ecuador", "Emprende Online EC".
- **Shopify Partners Ecuador meetups** (quarterly en Quito/Guayaquil).
- Eventos: **Expo E-commerce Latam**, AmCham Ecuador.

**¿Cómo compra?**
- Self-serve si el producto está en Shopify App Store.
- Ciclo corto 1-3 días desde "lo vi" hasta "instalé".
- Ticket $29-79/mes aceptable.

### B. Canales de adquisición (ranking)

**#1 — Shopify App Store listing (CANAL #1 UNDISPUTED, mediano plazo).**
Es el único producto del shortlist con canal de discovery inbound orgánico masivo. **Proceso:** submit a Shopify App Store review (5-15 días). Una vez aprobado, merchants con dolor "factura electrónica Ecuador" llegan solos via App Store search. **Dato crítico de iter-04:** 0 apps oficiales Alegra/Contifico/Siigo en Shopify App Store hoy → ventana masiva. Ranking estimado a 6-8 semanas: top-3 por "ecuador", "sri", "factura electronica". Pico de discovery: mes 3-6 post-listing.

**IMPORTANTE:** el listing debe cumplir billing-via-Shopify (no Stripe directo), listing en inglés de calidad, screenshots, video de 60s, política privacidad, soporte a <24h. Requiere 15-25h de trabajo post-MVP.

**#2 — Comunidades FB/Discord/Instagram de e-commerce EC.**
Post útil (no spam) en los 3 grupos FB principales al momento de tener listing público. Conversion realista 5-15% en cada post.

**#3 — Content SEO específico.**
Keywords:
- `shopify ecuador factura electronica` (~300-500/mes).
- `tiendanube ecuador sri` (~100-250/mes).
- `contifico shopify integración` (~100-200/mes).
- `alegra shopify ecuador` (~100-200/mes).

Todos tienen intent super-buying. Competencia: Pardux + 0-1 más. Ranking top-3 realista a 8-12 semanas.

**#4 — Partnerships con agencias Shopify EC.**
Hay ~15-25 agencias Shopify Partners activas en EC (Pardux, Kimerikal, Bamboo Digital, Digital Ocean Agency). Cada una tiene 20-80 tiendas activas. Revenue-share 20-30% o "app recomendada" en onboarding.

**#5 — Product-led growth.**
- **Free tier:** sync hasta 20 pedidos/mes (enganche viral: cuando la tienda crece, paga).
- **Trial:** 14 días todas las features.
- **Billing-via-Shopify:** elimina friction de checkout — 1 click install + bill charge ya en Shopify del merchant.

**#6 — Product Hunt launch.**
Fit: **medio-alto** (e-commerce devs/founders están en PH). Puede rankar top-10 del día en categoría "Sales & Commerce". Tráfico de launch: 500-2K visitas × 2-5% conversion = 10-100 signups del primer día. Excelente para credibilidad + backlinks.

**#7 — Tiendanube partners directory.**
Equivalente del App Store. Menor tráfico que Shopify pero menos saturado aún.

**#8 — Cold outreach a merchants Shopify EC.**
Scraper de tiendas `.myshopify.com` con dominio .com.ec o .ec. Email outreach con demo personalizada del store del merchant. Volumen ~500-1500 tiendas scrapables, conversion 1-3%.

**#9 — Paid ads.**
- Google Ads: $200-400/mes las keywords de arriba.
- Meta Ads (Shopify audience custom): $300-500/mes.
- Limitar hasta que App Store listing genere inbound orgánico.

**#10 — Comunidades internacionales.**
Indie Hackers "Shopify app builders" subforum — networking con otros app developers, best practices, NO es canal de ventas directas pero sí de aprendizaje + peer-reviews.

### C. Primer milestone realista

- **Día 30:** 3-10 merchants paid (pre-App Store approval + outreach directo). MRR $90-800.
- **Día 90:**
  - **Base:** 20-50 merchants, MRR $600-2.5K (post-App Store approved).
  - **Hit:** 100-300 merchants si listing rankea top-3 en keywords EC, MRR $3K-12K.
  - **Fracaso:** <10 merchants, listing rechazado o ranking malo.
- **Día 365:** 300-1,500 merchants, MRR $9K-50K = ARR $100K-600K. **Upside masivo** si expande a Colombia (DIAN), Perú (SUNAT), México (SAT, Shopify grande): 10-30x multiplicador → ARR potencial $3-10M.

### D. Pricing concreto

- **Starter: $29/mes** — hasta 100 pedidos/mes, 1 ERP conectado (Siigo o Alegra).
- **Growth: $79/mes** — hasta 500 pedidos, ambos ERPs, mapeo avanzado SKU.
- **Scale: $199/mes** — hasta 2,000 pedidos, multi-tienda, prioridad.
- **Enterprise: $399+/mes** — 2K+ pedidos, API, SLA.
- **Free tier:** hasta 20 pedidos/mes (enganche tiendas nuevas).
- **Anual:** 15% descuento.
- **Billing:** vía Shopify (obligatorio por App Store).
- **Savings-share:** NO aplica. Producto transaccional.

### E. Fricción #1 antes de lanzar

**Shopify App Store review.** Review dura 5-15 días (a veces más con rechazos + re-submit). Listing debe estar 100% pulido: screenshots, copy, privacy policy, ToS, soporte chat <24h, billing via Shopify Billing API no Stripe directo. **Resolución:** preparar listing EN PARALELO con desarrollo desde día 3, submit día 10-11, tener MVP "private app" funcional vendible directamente mientras listing es reviewed. Las primeras 10 ventas vienen fuera del App Store (private app), luego el App Store toma el relevo.

### F. Mercados prioritarios

- **Primary:** Ecuador (Shopify + SRI).
- **Secondary (mes 3-9):** Colombia (Shopify + DIAN), Perú (SUNAT), Argentina (AFIP).
- **Tertiary (mes 9-24):** México (SAT, mercado Shopify grande), Chile.
- **Paralelo EC + Global (LATAM):** SÍ VIABLE. Código base compartido, adapters por país.
- **No en USA/EU:** Shopify nativo lo cubre (Shopify Tax).

**Este candidato es el único del shortlist con potencial 10x vía expansión LATAM paralela desde el primer mes.**

---

## Candidato 8 — Voice AI vertical en inglés USA/EU

### A. Buyer persona específico

**Thesis de iter-04:** español LATAM saturado, pero un vertical hyper-específico en inglés USA/EU sigue vivo. Un wedge concreto viable: **"Bilingual voice AI receptionist for Spanish-speaking businesses in USA"** — talleres mecánicos hispanos en Los Angeles, Miami, Houston, Dallas; clínicas/dentistas bilingües que atienden familias hispanas; consultorios legales de inmigración; restaurants con órdenes fono en español.

**Buyer primario:**
- **Rol:** dueño de pequeño negocio en USA con nombre hispano y/o operación bilingüe. Talleres, clínicas bilingües, consultorios legales de inmigración.
- **Edad:** 35-60.
- **Perfil:** hispano-origen (primera o segunda generación), habla español e inglés, atiende cliente hispano. Ya usa Google Voice, tiene recepcionista part-time de $15-20/h.

**¿Dónde vive online?**
- **LinkedIn Hispanic Chamber of Commerce / US Hispanic Chamber** (USHCC) — directorio de 5M+ empresas latinas USA.
- Grupos FB "Mecánicos Hispanos USA", "Dentistas Bilingües LA", etc.
- Instagram cuentas de pequeños negocios hispanos.
- Eventos: USHCC National Convention, LatinaTech, Hispanicize.

**¿Cómo compra?**
- Relación transaccional. Prefiere phone call + trial corto.
- Ticket $199-499/mes aceptable si ROI claro ("cubre mi recepcionista X%").
- Ciclo 1-3 semanas.

**Alternativa vertical (más reforzada por iter-04):**
- **Dental / Vet clínicas bilingües** USA: Denti.AI tiene 10K+ clientes pero enfoque inglés puro. Hueco en "voice AI español + inglés nativo con localización LATAM".

### B. Canales de adquisición (ranking)

**#1 — Cold outreach LinkedIn + phone (señal 21 días).**
Segmento: "Owner" / "Business Owner" + industria ("automotive repair", "dental", "legal") + estado USA con alta población hispana (TX, FL, CA, NY, IL, NJ, AZ). Scraping: USHCC directory + Yelp + Google Maps negocios con nombre hispano. Volumen: 60-100/semana mensaje + follow-up call. Conversion: 3-6% call-back → 30-40% demo → 30-40% trial paid. = 2-4 clientes/mes.

**#2 — Product Hunt launch.**
Fit: **alto**. PH audiencia es global, habla inglés, gusta voice AI. Producto de demo (grabación real) genera viralidad. Top-5 del día realista si launch bien ejecutado. Tráfico 2K-10K visitas × 1-2% conversion = 20-200 signups.

**#3 — Content + YouTube demos.**
Videos reales de "Voice AI answering a dental office call in Spanish and English" son ultra-shareables. Canal YouTube con 20 videos + rankings SEO = inbound orgánico mediano-largo plazo.

**#4 — Partnerships con US Hispanic Chambers of Commerce locales.**
USHCC tiene ~200 chambers locales. Sponsoring $500-2K/chamber per event, acceso directo a 100-1000 business owners hispanos por evento. ROI alto si el messaging resuena.

**#5 — Partnerships con franquicia systems hispanos.**
Franchise systems como **Pollo Campero, La Michoacana, La Tablita USA, El Tapatio** tienen decenas de sedes hispanas. Lateral selling a la matriz franchisor.

**#6 — Comunidades específicas.**
- Reddit r/smallbusiness + r/Entrepreneur (1M+ miembros).
- Reddit r/DentistryUSA, r/AutoRepair.
- FB "Hispanic Business Owners USA" (~30K miembros).
- Indie Hackers comunidad.

**#7 — SEO inglés.**
Keywords:
- `bilingual voice AI receptionist` (~200-500/mes, KD moderado).
- `spanish speaking AI phone assistant` (~150-400/mes).
- `voice AI for dental office bilingual` (~50-200/mes).
- `AI receptionist for auto shop` (~200-600/mes, más genérico).

Competencia de Retell/Vapi/Bland genéricos pero tú vas con vertical + bilingüe. Rank top-3 long-tail a 10-14 semanas.

**#8 — Paid ads.**
- **Google Ads + YouTube Ads:** $600-1K/mes es el presupuesto mínimo para tener señal en voice AI. CPC $2-5.
- **Meta Ads** retargeting: $300-500/mes.
- **LinkedIn Ads:** $400-600/mes a owners.
- Total: $1K-1.5K/mes para tener señal significativa. Es el candidato con costo paid más alto del shortlist.

**#9 — Integration marketplace.**
- **Vapi marketplace** (si existe partner directory) — backlink + credibilidad.
- **Zapier integration** con CRM (HubSpot, Pipedrive) — tiendas pequeñas usan esto.
- **Google Calendar / Cal.com integration** — table stakes.

**#10 — Influencer marketing.**
Creadores de pequeños negocios hispanos en Instagram/TikTok con 10K-100K followers son accesibles ($200-1K por review). Muy efectivo para este buyer.

### C. Primer milestone realista

- **Día 30:** 3-7 clientes paid. MRR $600-2K (a $199-399).
- **Día 90:**
  - **Base:** 12-25 clientes, MRR $3K-8K.
  - **Hit:** 40-80 clientes (PH launch exitoso + 1 canal partnership), MRR $12K-30K.
  - **Fracaso:** <5 clientes, MRR <$1K (voice AI tiene barrera psicológica al dueño no tech).
- **Día 365:** 100-400 clientes, MRR $25K-120K = ARR $300K-1.4M.

### D. Pricing concreto

- **Solo: $199/mes USD** — 1 número, hasta 300 minutos/mes, bilingüe, Google Calendar sync.
- **Growth: $399/mes** — 1 número, 1,000 min, CRM sync, custom voice.
- **Pro: $799/mes** — multi-location, 3,000 min, API, priority.
- **Overage:** $0.30/min.
- **Anual:** 15% descuento.
- **Moneda:** USD (USA) / EUR (EU si se expande).
- **Savings-share:** PARCIALMENTE aplicable. Ahorro = sueldo recepcionista reemplazada ($2K-4K/mes USA). **Propuesta agresiva:** "Pagas $199/mes o 15% del sueldo de la recepcionista que reemplazamos". Pero medible solo si el cliente ya tiene recepcionista que despide; no aplica a negocios sin recepcionista.

### E. Fricción #1 antes de lanzar

**Latencia + calidad de voz bilingüe auténtica.** Si la voz suena robótica o tiene delay >1s, el cliente hispano corta en 10 segundos. Demo en PH con voz mala = muerte del launch. **Resolución:** 2-3 días dedicados a prompt engineering + selección de voz (Vapi tiene voices premium como ElevenLabs), testeo con 20-30 llamadas reales con personas hispanas (familiares, amigos) antes del launch. Si la voz no es >8/10 en percepción humana, retrasar lanzamiento.

### F. Mercados prioritarios

- **Primary:** USA (hispanos + bilingüe). Ciudades pilot: Miami, LA, Houston, NYC, Chicago.
- **Secondary (mes 6-12):** España (receptionist bilingüe ES/CA), UK (Hispanic-origin businesses London).
- **Tertiary (mes 12-24):** Canadá, México (high-end).
- **No en LATAM:** saturado (Retell/Vapi baratos, locals ya compiten). Tesis iter-04 respetada.
- **Paralelo USA + EU:** SÍ VIABLE. Mismo código, distintos idiomas.
- **Moneda:** USD primario, EUR secundario. **Este es el candidato global USD puro del shortlist — diversifica riesgo regulatorio EC del resto del cluster.**

---

## Ranking por "probabilidad de cerrar 10 clientes pagos en 45 días"

Metodología: ponderación subjetiva de (velocidad de canal #1) × (ciclo de ventas) × (fricción onboarding) × (barrera técnica precio) × (presencia de canal PLG).

| Rank | Candidato | Prob. 10 clientes 45 días | Canal #1 | Nota |
|------|-----------|:-:|----------|------|
| **1** | **Dashboard obligaciones PyME EC** | **85%** | Grupos FB contadores | Viral loop natural, ticket $19/mes, buyer accesible masivamente |
| **2** | **ATS-as-a-Service / Radar SRI** | **75%** | Grupos FB contadores + YouTubers contabilidad | Mismo canal que #1 pero ticket más alto, ciclo 1-2 semanas |
| **3** | **LOPDP-in-a-box** | **65%** | Partnerships estudios jurídicos + cold LinkedIn | Dolor agudo, pero ciclo 3-6 semanas |
| **4** | **Shopify → SRI sync** | **55%** | Shopify App Store + grupos FB e-commerce | Depende de App Store approval (5-15 días); si sale rápido, salta a top-2 |
| **5** | **ARCSA farmacias** | **45%** | Distribuidora partnership o grupos FB farmacéuticos | Ciclo corto dueño, pero buyer menos digital, partnership distribuidora clave |
| 6 | Voice AI USA/EU | 35% | PH launch + cold outreach hispanos USA | Ticket alto, demo tech-heavy, ciclo 1-3 semanas, audiencia menos predecible |
| 7 | Enregla Multi-Sede | 25% | Cold LinkedIn + AEF | Ciclo B2B 2-4 meses, warm leads requeridos, ticket alto |
| 8 | Third-party risk UAFE | 10% | Cold LinkedIn + ASOBANCA | Ciclo B2B enterprise 3-8 meses, no cierra 10 en 45 días |

---

## Resumen ejecutivo (TL;DR)

### Los 5 candidatos con GTM más claro y rápido

1. **Dashboard obligaciones PyME EC** — grupos FB contadores + viral free tier + YouTubers contabilidad. Ticket bajo pero volumen masivo. 10 clientes en 14-21 días realista.
2. **ATS-as-a-Service / Radar SRI** — mismo canal (contadores), ticket 2x, ciclo 1-2 semanas. 10 clientes en 21-28 días.
3. **LOPDP-in-a-box** — partnership estudios jurídicos (Orizontel, In-Iure, Bustamante Fabara) multiplicador + cold LinkedIn a CEOs con dolor post-LIGAPRO. 10 clientes en 30-45 días.
4. **Shopify → SRI sync** — único candidato con discovery inbound orgánico masivo (Shopify App Store), pero bloqueado por review 5-15 días. Si aprueba rápido, 10 clientes en 30-45 días; si no, extenso.
5. **ARCSA farmacias** — si se cierra partnership con Difare/Leterago/Quifatex, 10 clientes en 30 días vía rep visitas farmacia. Sin partnership, 45+ días.

### Canal #1 por candidato

| # | Candidato | Canal #1 |
|---|-----------|----------|
| 1 | LOPDP-in-a-box | Partnerships con 3-5 estudios jurídicos LOPDP (Orizontel, In-Iure, Bustamante Fabara) con revenue-share 20% |
| 2 | Enregla Multi-Sede | Cold LinkedIn ultra-personalizado a COOs de cadenas EC (segmento ~500 identificable) + AEF membership |
| 3 | Dashboard obligaciones PyME | Posts útiles en grupos FB "Contadores Públicos Autorizados del Ecuador" (~15-20K miembros) |
| 4 | ATS / Radar SRI | Mismo canal FB contadores + colabs con YouTubers "El Contador Tributario" |
| 5 | ARCSA farmacias | Partnership white-label con distribuidoras (Difare, Leterago, Quifatex) que visitan 1.5K+ farmacias c/u/mes |
| 6 | Third-party risk UAFE | Cold LinkedIn a Compliance Officers + sponsoring Congreso UAFE / ASOBANCA |
| 7 | Shopify → SRI sync | Shopify App Store listing (0 competidores oficiales de Alegra/Contifico/Siigo hoy = hueco masivo) |
| 8 | Voice AI bilingüe USA | Product Hunt launch + partnerships US Hispanic Chambers of Commerce |

### 3 insights de distribución no obvios

**1. Los grupos de Facebook de contadores en Ecuador son oro no explotado por ningún SaaS moderno.**
"Contadores Públicos Autorizados del Ecuador", "Contadores Ecuador", "Club del Contador Ecuador" suman 30K+ miembros altamente activos donde el buyer (contador) VIVE diariamente. Ningún SaaS EC ni LATAM (ni Siigo, ni Alegra) hace posts útiles allí regularmente. El cliente, haciendo 2-4 posts útiles por semana (resolviendo dudas tributarias gratis) construye autoridad personal que convierte mejor que cualquier paid ads. **Aplica a 3 candidatos del top:** Dashboard, ATS/Radar SRI, LOPDP (parcial).

**2. Shopify App Store de Ecuador está vacío de apps oficiales factura electrónica → ventana de distribución inbound gratuita.**
Iter-04 verificó: **0 apps de Alegra, Contifico, Siigo nativas en Shopify App Store** con rankings. El merchant ecuatoriano con Shopify hoy busca "ecuador factura" y encuentra nada oficial. El primer listing bien hecho captura el 60-80% del tráfico orgánico por 6-12 meses hasta que los incumbentes reaccionen. Es el único canal "gratis distribuído" del shortlist fuera de Grupos FB contadores.

**3. Distribuidoras farmacéuticas ecuatorianas (Difare, Leterago, Quifatex) son el canal más subestimado de Ecuador.**
Cada distribuidora tiene 30-80 representantes visitando 1,500-3,000 farmacias/mes presencialmente con reloj en mano. Para un producto farmacia-específico (ARCSA), ningún canal digital (SEO, ads, LinkedIn) se acerca al ROI de "el rep de Difare menciona el producto en 15 visitas al día". Un solo partnership bien estructurado (white-label + 30-40% rev-share) vale más que $10K/mes de paid ads. Este canal es invisible para un extranjero construyendo SaaS farmacia, pero un solista con red local EC puede cerrarlo con 2-3 meetings. **Sub-patrón replicable:** Siigo-Contifico resellers (10+ partners EC) son canal equivalente para candidatos Dashboard / ATS.

### Nota adicional sobre el contrato implícito del cliente

- **Velocidad > perfección:** el cliente tiene 12 días de desarrollo + ~45 días para validar tracción. Ninguno de los candidatos con ciclo B2B enterprise (UAFE, Enregla Multi-Sede) puede cerrar 10 clientes en 45 días. Son negocios viables a 6-12 meses pero **no es lo que resuelve el runway inmediato**.
- **El mix ideal realista:** construir el candidato #1 de feasibility (Enregla Multi-Sede o LOPDP por iter-06) PERO arrancar las primeras ventas con el canal que más rápido convierte. Si el cliente elige LOPDP-in-a-box, la estrategia es: MVP en 12 días + outreach estudios jurídicos + grupos FB en paralelo día 1. Primeros 5-10 clientes en 30 días realistas.
- **Paralelo LATAM + Global:** el único candidato que permite de verdad paralelo desde día 1 es **Shopify → SRI sync** (LATAM) y **Voice AI USA/EU** (global). El resto son locales-primero.

---

## Fuentes y referencias usadas

**Iteraciones previas (contexto primario):**
- iter-01 (global landscape): verticals SaaS, YC directory, Product Hunt 2024-2025 leaderboards.
- iter-02 (Ecuador verticals): 48 oportunidades, incumbentes locales, precios Siigo/Alegra.
- iter-03 (gov-EC + Enregla): mapa APIs estado, procesos manuales, adyacencias Enregla (C.1-C.6).
- iter-04 (pain + pricing validation): scores compuestos, URLs referenciadas, sorpresas (Shopify App Store vacío, Resend mató inbound, Voice AI español hueco, grupos FB contadores).
- iter-05 (competition + moat): matrix competitiva 13 candidatos × 6 moat types.
- iter-06 (feasibility 12 días): horas, stack, riesgos ejecución, dependencias humanas.

**Notas del usuario:**
- `_user-pricing-note.md`: preferencia savings-share donde sea medible. Aplicado selectivamente en: Enregla Multi-Sede, ATS-Radar SRI (contador), Voice AI USA (recepcionista reemplazada). No aplicado en: Dashboard, Shopify sync (transaccional), UAFE (probabilístico), LOPDP (probabilístico), ARCSA (probabilístico).
- `_user-market-note.md`: mercados USA/EU habilitados. Voice AI USA/EU única opción global USD pura del shortlist. Shopify → SRI puede paralelar LATAM. Resto es EC-primero.

**Fuentes externas y links citados (verificados en iters previas):**
- [SRI facturación electrónica](https://www.sri.gob.ec/facturacion-electronica) — WSDL, XSD, resoluciones.
- [LOPDP sanciones SPDP](https://in-iure.com/corporativo/sanciones-spdp-proteccion-datos-ecuador-2025) — $454K ya impuesto.
- [Guía LOPDP Orizontel](https://orizontel.ec/guia-lopdp-ecuador/).
- [DLA Piper Ecuador LOPDP](https://www.dlapiperdataprotection.com/index.html?t=law&c=EC).
- [Resolución ARCSA-DE-2025-001-DASP](https://tustramitesecuador.com/reporte-de-movimientos-mensuales-de-farmacia/).
- [Asociación Ecuatoriana de Franquicias (AEF)](https://aefranquicias.ec/) — canal cadenas multi-sede.
- Shopify Partner Directory, App Store search (iter-04 verificó).
- UAFE sujetos obligados ([uafe.gob.ec](https://www.uafe.gob.ec/)).
- Grupos FB contadores EC (ver contenido iter-04).
- Edifito, VivoAdmin, ISAC (property mgmt — iter-04).
- Facturero Móvil, InvoX, Veronica.ec (facturación RIMPE — iter-04).
- Vapi, Retell, Bland (voice AI — iter-05).

**Word count estimado:** ~6,800 palabras.

---

**Fin iter-08.** Próximo paso: iter-09 stress test de supuestos (¿el ciclo de ventas cabe en el runway del cliente? ¿el canal #1 de verdad da tracción en 30 días? ¿hay pivots intermedios obvios?). Iter-10 síntesis y Top-3 final con justificación escrita por el cliente.
