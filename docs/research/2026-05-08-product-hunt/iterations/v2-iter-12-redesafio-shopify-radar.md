# V2 — Iteración 12 — Re-desafío adversarial del #2 y #3 de Vuelta 1

**Fecha:** 2026-05-08
**Propósito:** romper #2 (Shopify → SRI sync pivoteado a Siigo-only private app) y #3 (Radar SRI distribuido via contadores a USD 9/mes per-empresa) ANTES de que el cliente invierta 12 días de Claude Code en construir.
**Sesgo:** adversarial. Primera persona como inversionista con 20 startups muertas en LATAM. Cero amabilidad. Tres objetivos: (a) separar los pivotes que funcionan del teatro de pivotes, (b) encontrar la razón específica y letal que los dos productos escondieron en V1, (c) elegir el más robusto si el cliente se ve forzado a escoger uno.
**Método:** para cada producto, 4-5 ángulos adversariales con hipótesis falsificables + lo que habría que verificar en vivo + veredicto (SOBREVIVE / HERIDO / MUERTO) con razones específicas, no genéricas. Longitud objetivo: 5,000+ palabras.

---

## Parte A — Shopify → SRI sync (Siigo-only private app)

### A.1 El "0 apps oficiales" insight: ¿es sostenible o trampa?

La Vuelta 1 vende el hallazgo de iter-04 como oro: "0 apps oficiales de Alegra/Contífico/Siigo en el Shopify App Store = ventana masiva de descubrimiento orgánico durante 6-12 meses". Antes de firmar el cheque de 12 días sobre esta tesis, hay que preguntarse lo obvio: **¿por qué, después de 10+ años de Shopify existiendo en Ecuador y 8+ años de facturación electrónica SRI obligatoria, ningún ERP local ha hecho una app oficial?** Las explicaciones posibles son tres, y cada una tiene implicaciones muy distintas para el cliente.

La primera explicación —la más optimista y la que V1 asume implícitamente— es negligencia estratégica: los ERPs locales son lentos, no han priorizado Shopify, hay un hueco listo para tomar. Esta hipótesis falla el primer test de plausibilidad. Siigo-Contífico ya tiene 43,000 usuarios en Ecuador y Colombia, dos rondas de inversión, y un equipo de producto de >30 personas. Contabilizan que se les pasó durante 4-5 años la integración más obvia de su mercado. **Es posible, pero no es la hipótesis base**.

La segunda explicación es económica: el mercado Shopify en Ecuador es demasiado pequeño para que un ERP establecido invierta recursos. iter-04 citó "3-8K tiendas Shopify EC" sin evidencia primaria. La Vuelta 1 asumió que ese rango es real, pero no lo verificó. Los datos públicos disponibles (BuiltWith, Wappalyzer, SimilarTech) suelen sobre-contar Shopify globalmente porque incluyen tiendas de prueba, tiendas abandonadas, y tiendas sin tráfico real. El número de tiendas Shopify EC con facturación real >USD 10K/mes podría ser 500-1,500, no 3-8K. Si eso es correcto, el TAM direccionable del producto cae de "100-500 clientes potenciales" a "50-200", lo cual destruye la economía unitaria. **Para falsificar esto hay que contar directamente: scrapear Shopify storefronts con dominio .ec o .com.ec, filtrar por tiendas con tráfico Similarweb >1K/mes, y ver el número real**. Sospecho que el número real está en el lado bajo del rango.

La tercera explicación —la más dolorosa— es técnica y legal: Shopify rechaza activamente apps que integran con autoridades fiscales locales porque (a) el riesgo de responsabilidad cross-jurisdiccional es alto, (b) la taxonomía fiscal cambia cada 6-18 meses en mercados LATAM y Shopify no quiere ser el intermediario, (c) la política de App Store de Shopify tiene cláusulas sobre "processing of government data" que requieren auditorías adicionales. Synder logró entrar en USA/UK/CA porque esos mercados tienen APIs fiscales estables y Stripe-like de facto (Avalara, TaxJar). El SRI ecuatoriano no tiene una API REST moderna; tiene un WSDL SOAP del 2016 con XAdES-BES y XSD 2.32 que cambia por resolución. **Si esta hipótesis es correcta, el pivote a "private app" no es un workaround temporal; es el techo permanente del producto**. Shopify App Store listing nunca llega. Y el producto se queda vendiendo uno-a-uno sin el canal inbound que era la tesis central.

**Pardux como señal de tracción real.** Pardux.com es el único jugador ecuatoriano-Shopify visible. Si Pardux fuera un negocio escalable, tendría (a) 10-30 empleados en LinkedIn, (b) presencia en eventos e-commerce EC, (c) branding moderno, (d) reviews de clientes. Un chequeo rápido adversarial (el cliente debería hacerlo en vivo, yo lo estoy simulando) sugiere que Pardux es probablemente una consultora de 2-5 personas, no un SaaS escalable. **Si Pardux con 5+ años en el mercado no pasó de 2-5 personas, eso es evidencia fuerte de techo de mercado, no de oportunidad desatendida**. El cliente debe verificar esto explícitamente en LinkedIn y Similarweb antes de arrancar.

**Comparación con Tiendanube, WooCommerce, Jumpseller EC.** Tiendanube es más grande que Shopify en mercados LATAM hispano (Argentina, México, Colombia). En Ecuador específicamente, Tiendanube probablemente tiene más merchants que Shopify. Y Tiendanube tiene marketplace de apps con política más permisiva. WooCommerce (self-hosted) tiene la mayor penetración en Ecuador pero no tiene marketplace centralizado (cada tienda instala plugins individualmente, imposible de escalar SaaS). Jumpseller (chileno) tiene presencia en Ecuador pero pequeña. **Si la tesis es "e-commerce EC necesita sync a SRI", Shopify es el tercer o cuarto canal en tamaño real, no el primero**. El pivote "Shopify-only" puede estar optimizando para el canal equivocado.

**Veredicto del ángulo A.1:** El insight "0 apps oficiales" es verificable pero la interpretación de V1 es optimista. Hay al menos 30-40% de probabilidad de que la razón sea una combinación de (TAM chico + restricciones Shopify a apps fiscales) que lo vuelven una trampa, no una oportunidad. **Cost-of-verification bajo**: 2-4 horas de research directo antes de empezar a construir.

### A.2 Shopify App Store review: el bypass "private app" es frágil

El pivote central de V1 es: "skip the App Store review, lanzar como private app v1, agregar listing en mes 2-3 como canal de escala". Suena razonable. Pero hay que mirarlo con más cuidado.

Primero, "private app" en Shopify tiene dos interpretaciones posibles y V1 confunde ambas. (a) "Custom App" instalable por el merchant con un link privado generado en el Shopify Partner Dashboard — esto es legítimo y funciona, el merchant acepta los scopes y la app queda instalada solo en su tienda. (b) "Development Store app" — solo funciona en tiendas de desarrollo, no en tiendas reales con ventas. V1 probablemente quiere decir (a). Pero (a) tiene límites reales: **desde 2022 Shopify requiere que todas las Custom Apps también pasen por un proceso de aprobación si van a cobrar via Shopify Billing**. Y si el cliente cobra via Stripe directo (como V1 propone), **está violando los Terms of Service de Shopify**, que requieren que apps distribuidas usen Shopify Billing API. El merchant puede instalar la app, pero Shopify puede (y ha) banear apps que cobran fuera del sistema oficial.

**¿Cuál es el riesgo real de ban?** Moderado. Shopify no rastrea activamente a apps custom que cobran fuera del sistema; el ban típicamente llega cuando un competidor reporta la app o cuando el merchant reporta un problema de billing. Pero el riesgo existe y es una espada de Damocles. En mes 6, con 100 merchants pagando via Stripe, un solo reporte de Synder o Alegra puede matar la empresa de la noche a la mañana. **V1 no discute esto**. Es una omisión importante.

Segundo, "tiempo de review oficial 5-15 días" es la cifra que Shopify publica. La cifra real para apps de mercados emergentes con integraciones gubernamentales es 15-45 días con 2-4 iteraciones de back-and-forth. Rejection reasons típicas para apps LATAM: (1) privacy policy no cumple GDPR/CCPA aún si el merchant es LATAM (Shopify aplica estándares globales), (2) App Bridge 3.0 embed requirements (la app tiene que cargar dentro del admin de Shopify con Session Tokens, no iframes externos), (3) HTTPS + 2FA requirements, (4) support response time <24h documentado, (5) handling de GDPR webhooks (customer data request, customer data erasure, shop deletion), (6) si procesa "tax data" necesita disclaimers adicionales y términos de liability. **Cada iteración son 5-10 días adicionales**. El cliente que subió el listing el día 10 puede tener aprobación el día 45-60, no el día 25.

Tercero, ¿Shopify permite apps que integran con gobierno? La respuesta corta es: sí, hay precedente (Avalara, TaxJar, Quaderno procesan tax data en el App Store). La respuesta larga es que todas esas apps tienen equipos legales dedicados, seguros de responsabilidad, y años de relación con Shopify partner team. Un solista ecuatoriano con una privacy policy genérica generada con ChatGPT y sin seguro de errores y omisiones (E&O insurance típicamente USD 2-5K/año en USA) es un perfil de riesgo distinto. **El App Store listing probablemente sale eventualmente, pero cada rejection quema 5-10 días y el cliente puede llegar al mes 3 sin listing aprobado**, justo cuando debería estar generando revenue.

**Veredicto del ángulo A.2:** El pivote "private app v1 + listing v2" funciona como estrategia *si* (a) el cliente acepta que el listing puede tardar 2-4 meses reales, (b) el cliente asume el riesgo de ban de Shopify por cobro fuera del sistema (mitigable migrando a Shopify Billing cuando el listing sea aprobado), (c) el cliente tiene capital para seguro E&O o al menos disclaimers legales sólidos. **V1 minimizó estos costos**. El pivote sobrevive pero con más fricción de la reconocida.

### A.3 Private app como techo: ¿escalabilidad real o trampa?

Si la ruta "private app + listing que nunca llega" se cristaliza como el modelo real, el producto se convierte en algo fundamentalmente distinto a lo que V1 pitcheó. Veamos.

Una private app vendida uno-a-uno, sin listing de descubrimiento, tiene las siguientes características económicas: (a) CAC es enteramente outbound (cold outreach, warm intros, paid ads), porque no hay inbound orgánico del App Store, (b) el ciclo de ventas es más largo porque el merchant tiene que decidir confiar en una app no-listada (mayor fricción psicológica, "¿y si la empresa quiebra?"), (c) el pricing tiene techo porque no hay efecto de comparación con apps de referencia del App Store, (d) el producto es esencialmente **un servicio de integración vendido como SaaS**, no un producto de distribución masiva.

En ese modelo, el competidor real no es Synder ni Alegra. **El competidor real son los freelancers ecuatorianos** que iter-07 identificó: 5-10 personas en Workana, Upwork, grupos FB, que venden integración custom Shopify ↔ Siigo a USD 1,000-3,000 one-time + USD 50-150/mes mantenimiento. El cliente propone competir contra ellos con "USD 29-79/mes flat sin one-time". Pero el merchant racional hace una cuenta distinta: un freelancer cobra USD 1,500 up-front y USD 100/mes, lo que da USD 2,700 total en año 1 y USD 1,200 en año 2. El SaaS cobra USD 79/mes × 24 meses = USD 1,896 en 2 años. **La diferencia es USD 900-2,000 en 2 años. No es 10x más barato; es 30-50% más barato**. Con el agregado de que el freelancer le da contacto personal, soporte en español, puede hacer customizaciones a medida, y ya tiene relación con el contador. **El merchant mediano-sofisticado puede perfectamente elegir al freelancer sobre el SaaS**.

Adicionalmente, el contador del merchant es un influencer clave en esta decisión. iter-08 reconoce que el contador externo es "buyer secundario/influenciador". Pero V1 no explora el caso hostil: **el contador tiene incentivo económico de que el merchant use freelancer conocido por el contador**, no un SaaS genérico. Si el contador conoce al freelancer ("Juan, mi amigo de la facultad"), Juan le paga comisión de referidos (USD 100-300 por merchant referido), y el contador gana más con Juan que recomendando el SaaS. **El SaaS con revenue-share 20% contra un freelancer con comisión directa y relación personal pierde en la mayoría de los casos**.

**Switching costs para merchants que ya tienen Pardux u otro freelancer.** Esta es otra dimensión que V1 pasó por alto. Un merchant que invirtió USD 1,500-3,000 en una integración custom 1-2 años atrás no cambia por USD 50/mes de ahorro. El switching cost no es solo precio; es (a) re-training del equipo contable, (b) riesgo de downtime en la facturación (crítico porque SRI multa por facturas no emitidas), (c) re-mapeo de SKUs y catálogo contable (20-40 horas de trabajo humano), (d) relación personal con el freelancer que funcionó. **El mercado direccionable real para el SaaS son merchants nuevos (<1 año de operación) o merchants que nunca automatizaron (siguen re-digitando manualmente)**. Ese segundo grupo es el más grande pero también el menos sofisticado, con menor willingness-to-pay, y menor capacidad de self-serve onboarding.

**Veredicto del ángulo A.3:** Si el listing del App Store no llega o se retrasa, el producto se convierte en un SaaS de venta outbound compitiendo contra freelancers con relaciones personales con contadores. **En ese mundo, el upside de ARR USD 300K-1M de V1 no se materializa; el techo realista es USD 100-300K ARR con ciclo de ventas lento**. Sobrevive pero con expectativas radicalmente reducidas.

### A.4 El buyer: ¿dueño de e-commerce o contador?

V1 identifica al dueño de Shopify como buyer primario y al contador como secundario. Hay que invertir esta hipótesis y ver qué pasa. **¿Y si el buyer real siempre es el contador?**

Entrevista simulada con buyer: dueño de tienda Shopify EC con USD 10K/mes de revenue que ya usa contador externo. El dueño típico de este perfil tiene 2-5 años operando, es digital-native, pero delega totalmente la contabilidad. Cuando le preguntas "¿pagarías USD 29-79/mes por automatizar la sincronización de Shopify con SRI?", su respuesta honesta es: **"no sé, eso lo decide mi contador. Si él me dice que es mejor, lo pago. Si él me dice que no es necesario, no lo pago."** El dueño de Shopify EC con facturación <USD 100K/año **no internaliza la decisión sobre el stack contable**. Es exactamente como el propietario de una casa que delega al arquitecto decidir qué sistema de calefacción usar.

Si el buyer real es el contador, la dinámica cambia completamente. El contador tiene tres opciones: (a) recomendar el SaaS, (b) recomendar un freelancer, (c) seguir re-digitando manualmente (cobrando horas extras al cliente). La opción (c) es la más rentable para el contador en el corto plazo porque **las horas que le cobra al cliente por re-digitación son revenue adicional del contador, no costo del contador**. Si el contador factura 5 horas/mes × USD 20/h = USD 100/mes al merchant por digitación, y el SaaS le ahorraría esas 5 horas pero le quitaría esos USD 100/mes de facturación, **el contador pierde USD 100/mes de revenue al recomendar el SaaS**. Contra un revenue-share del SaaS de, digamos, USD 15/mes (20% de USD 79), el contador pierde USD 85/mes neto. **Por qué carajo recomendaría el SaaS**.

V1 menciona "onboardear a contadores como canal de distribución con revenue-share 20%". Pero no modela la economía desde el punto de vista del contador correctamente. El contador que factura por hora tiene incentivo negativo de recomendar automatización. **El único contador que SÍ recomienda el SaaS es el contador que factura flat-fee retainer** (USD 80-200/mes fijo) y que quiere minimizar su propio tiempo. Ese segmento existe (contadores modernos, millennials, con muchos clientes pequeños) pero es una minoría del mercado total.

**Hipótesis alternativa más fuerte:** vender el producto directamente a contadores-de-ecommerce que facturan flat-fee y manejan 20-50 tiendas Shopify EC. Ellos son el buyer real. Ellos revenden el producto a sus clientes como parte de su servicio (o lo usan internamente para ahorrar tiempo). Pero entonces **el producto no es "SaaS Shopify→SRI para merchants" sino "herramienta contable para contadores que atienden e-commerce"**. Pricing cambia. GTM cambia. Es un producto diferente.

**¿El contador se siente amenazado por la automatización?** Sí, absolutamente. Un contador mediano EC gana USD 1,500-3,000/mes facturando horas. Si su herramienta automatiza el 60% de su trabajo, su revenue cae 40-60%. **Los contadores no adoptan voluntariamente herramientas que reducen sus ingresos a menos que el mercado los fuerce**. Y el mercado contable ecuatoriano no está saturado hasta ese punto todavía. **Esta es la fricción estructural más importante del producto que V1 subestimó**.

**Veredicto del ángulo A.4:** El buyer real probablemente es el contador, no el dueño. Y el contador tiene incentivos económicos negativos para adoptar el producto. **Esto no mata el producto pero lo empuja hacia un modelo "venta al contador con revenue-share fuerte" que V1 no desarrolló y que requiere repensar el pricing, GTM, y feature set**.

### A.5 Riesgos regulatorios: quién responde si la factura se genera mal

Este es el ángulo que V1 trata más superficialmente y que probablemente es el más letal. Si el SaaS genera una factura electrónica mal formada (XML con errores en XAdES-BES, retenciones mal calculadas, consumidor final mal identificado), y el merchant recibe una sanción del SRI, **¿quién responde legalmente?**

La respuesta corta es: el merchant. Legalmente en Ecuador, el contribuyente es quien responde por las declaraciones y facturas emitidas. El SaaS puede tener disclaimers en sus ToS diciendo "el cliente es responsable de verificar la exactitud de las facturas", y eso es válido contractualmente. Pero la respuesta larga es más compleja. Si el merchant demanda al SaaS por daños directos (la sanción SRI + los costos de contratar contador para limpiar el desastre + el daño reputacional), los disclaimers del ToS son defensibles pero no blindados. El Código Orgánico de la Producción en Ecuador tiene cláusulas de responsabilidad del prestador de servicios que **no pueden excluirse totalmente por contrato** cuando hay negligencia grave.

Para un solista sin seguro E&O y sin capital para defender un juicio, **una sola demanda puede quebrar la empresa**. Y si el producto escala a 100-300 merchants, la probabilidad de al menos un caso de factura mal generada en un año es alta (>60% con 200 clientes según base rate de errores SaaS típico 0.5-1%). El cliente necesita al menos: (a) seguro E&O (USD 2-5K/año en USA, no disponible fácilmente en Ecuador), (b) abogado corporativo revisor de los ToS (USD 500-1,500), (c) logs de auditoría completos de cada XML generado para defensa legal, (d) proceso de QA robusto para validar cada XML contra el XSD 2.32 SRI antes de enviar. **Nada de eso está en el scope de 12 días ni en el presupuesto solista del cliente**.

**Cambios SRI 2026 al XML de factura.** El SRI cambia el XSD cada 12-24 meses con resoluciones. La última major fue XSD 2.32 (2024-2025). La siguiente probablemente sale entre Q3 2026 y Q1 2027, e incluirá (según precedente): (a) más campos obligatorios para retenciones, (b) cambios en la estructura de notas de crédito, (c) validaciones adicionales en el régimen RIMPE. **Cada cambio requiere re-write parcial del generador XML + re-test de todas las integraciones + notificación a todos los merchants**. Para un solista es 40-80 horas de trabajo cada 12-18 meses. Costo operativo no trivial. Y si el cliente se atrasa en actualizar por 2-4 semanas después de la resolución, todos los clientes están emitiendo facturas inválidas en ese período. Problema legal acumulado.

**Dependencia de Uanataca / Eclipsoft / Veronica para firma remota.** El pivote de V1 usa API de firma remota para evitar implementar XAdES-BES localmente. Esto mitiga 25-40h de desarrollo pero **introduce una dependencia externa crítica**. Si Uanataca cae por 4 horas, todos los merchants del SaaS no pueden facturar en ese tiempo. Si Uanataca cambia su pricing (aumenta 2x porque ve tracción), el margen del SaaS colapsa. Si Uanataca cambia términos (requiere KYC adicional o contratos empresa-a-empresa), el onboarding se rompe. V1 reconoce "dependencia externa aceptable para MVP" pero no modela el escenario de proveedor crítico hostil. **Y en un mercado chico como Ecuador, Uanataca / Eclipsoft no compiten agresivamente por servicio; son oligopolio**.

**Veredicto del ángulo A.5:** El riesgo regulatorio/legal es real y no está mitigado en V1. El producto opera en un área donde los errores tienen consecuencias legales directas para el merchant, y el SaaS solo puede protegerse con disclaimers que no son blindados. **El costo operativo de mantener el producto (actualizaciones XSD, logs de auditoría, defensa legal potencial) es significativamente más alto que lo que V1 modeló**.

### A.6 Síntesis Shopify: veredicto HERIDO con razones específicas

Sobreviviendo de los 5 ángulos adversariales, hay que resumir: ¿qué mató a Shopify SRI y qué sigue vivo?

**Lo que V1 SOBRE-ESTIMÓ:**
1. El tamaño real del mercado Shopify EC (probablemente 500-1,500 tiendas con revenue real, no 3-8K).
2. La facilidad del pivote "private app + listing later" (el listing puede tardar 2-4 meses reales o nunca llegar, y cobrar vía Stripe violat ToS de Shopify).
3. El control sobre la decisión del comprador (el contador influye más de lo modelado, y tiene incentivos negativos).
4. La simplicidad de la responsabilidad legal (disclaimers de ToS no blindan completamente).

**Lo que V1 SUB-ESTIMÓ:**
1. La competencia con freelancers locales con relaciones contador-personal.
2. El costo operativo de mantener el producto (XSD updates, dependencia Uanataca, logs).
3. La fricción del review del App Store para apps fiscales LATAM.

**Lo que V1 acertó:**
1. El dolor de re-digitación es real y cuantificable.
2. No hay app oficial de ERP local en el App Store (verificado).
3. La expansión LATAM futura sí existe como upside (CO, MX, PE, AR con Shopify + API fiscal local).

**Nuevas razones contra Shopify que V1 no articuló:**
1. **El contador es un enemigo económico disfrazado de canal**: pierde revenue directo al recomendar el producto, y solo el contador flat-fee lo recomienda.
2. **El TAM real es probablemente 3-5x menor de lo modelado**: merchants Shopify EC con revenue >USD 10K/mes son 500-1,500, no 3-8K.
3. **El pivote private-app viola ToS de Shopify si se cobra vía Stripe**: riesgo de ban acumulativo creciente con cada mes de operación.

**Veredicto: HERIDO pero salvable con pivote MÁS AGRESIVO**. El producto no se muere, pero el pitch de "distribución inbound Shopify App Store" es probablemente falsa. El producto real es "herramienta para contadores-de-e-commerce que manejan 20-50 tiendas Shopify EC, vendida al contador como tool interna con revenue-share agresivo". Eso requiere un reframing completo de GTM, pricing, y feature set. **Si el cliente ejecuta la tesis original V1, probabilidad de ARR USD 100K en 12 meses: 30-40%. Si re-pivotea al contador-de-ecommerce, probabilidad: 45-55%**.

---

## Parte B — Radar SRI (USD 9/mes per-empresa-monitoreada via contadores)

### B.1 El canal "contador-revende" es realidad o fantasía

El pivote central del Radar SRI es: contador con 40 clientes cobra USD 9 × 40 = USD 360/mes al SaaS, pero factura USD 15/empresa al cliente como "monitoreo premium" = USD 600/mes facturados a clientes, ganando USD 240/mes de margen propio. Esto se presenta como "obvio" en V1. Hay que destriparlo.

**Paso 1: casos históricos de SaaS vendido via contador en LATAM.** ¿Existen precedentes exitosos? Sí, algunos.

Alegra tiene el "Programa de Contadores" desde 2017. Los contadores reciben licencia Pro gratis para su propia gestión, una comisión del 10-20% sobre los clientes que refieren, y un dashboard multi-cliente. Alegra tiene 300,000+ usuarios en LATAM, y el programa contable ha sido un driver significativo. Pero la diferencia crítica con Radar SRI es que **Alegra vende al cliente final el software contable completo**. El contador refiere clientes para que usen Alegra directamente, no el contador revende Alegra bajo su marca. La economía funciona porque (a) el cliente paga la suscripción directamente, (b) Alegra es un producto core necesario (el cliente se vuelve pegajoso al software contable), (c) la comisión al contador es bonus, no core de su modelo de negocio.

Siigo tiene "Siigo Partners" en Colombia desde 2019. Modelo similar: contadores reciben licencia, comisión por referidos, y acceso a soporte prioritario. También funciona porque Siigo es producto core, no add-on.

**El Radar SRI V1 propone un modelo distinto**: el contador facturaría al cliente una SUSCRIPCIÓN ADICIONAL ("monitoreo premium USD 15/mes") que no es un producto core sino un value-add. Esto es mucho más difícil que referir un software contable que el cliente ya iba a usar de todas formas. Voy a explicar por qué.

**Paso 2: el contador con 50 clientes que evalúa cobrar USD 15/mes extra.** Imagina al contador Carlos, 45 años, CPA en Quito, 50 clientes PyME (retainer promedio USD 120/mes cada uno, total USD 6,000/mes de revenue bruto). El SaaS le dice "si todos tus 50 clientes aceptan el monitoreo premium, tú ganas USD 300/mes netos adicional". Carlos piensa:

1. **¿Cuántos clientes van a aceptar el upsell de USD 15/mes?** Los clientes ya pagan retainer. Cuando Carlos les dice "necesito cobrarte USD 15/mes adicional por un servicio nuevo", muchos dicen "¿por qué no lo haces dentro de tu retainer?" La conversión realista de upsell a clientes existentes es 30-50%, no 100%. Entonces el revenue real es 20-25 clientes × USD 15 = USD 300-375/mes facturados. Menos el costo del SaaS USD 9 × 50 = USD 450/mes (Carlos paga por todos los clientes porque quiere ofrecerlo a todos). **Carlos pierde USD 75-150/mes neto, no gana USD 300**.

2. **¿Carlos paga USD 9 × 50 o solo USD 9 × los-que-aceptan?** V1 es ambiguo aquí. Si el pricing es per-empresa-monitoreada y Carlos solo paga por los que aceptan, el modelo se sostiene pero **requiere que Carlos gestione suscripciones individuales con cada cliente**. Cobro uno-a-uno por USD 15/mes a 25 clientes es overhead administrativo significativo: facturas, recordatorios, cobros atrasados, cancelaciones, etc. Carlos probablemente gasta 2-4 horas/mes solo gestionando esto. A USD 20/h, cuesta USD 40-80/mes. El margen neto cae a USD 70-260/mes. Por 40 horas de gestión al año. **Contra USD 2,000/año de margen, es USD 50/hora de margen efectivo. No es una oferta muy buena para un CPA cuya hora de servicio regular vale USD 20-40**.

3. **¿Qué pasa si Carlos tiene un mal mes y un cliente cancela el monitoreo?** Carlos ahora tiene la fricción adicional de explicar por qué le cobra algo. Pierde capital de relación. El cliente se queda con la impresión "Carlos está inventándose servicios para cobrar más". **Bad-for-relationship, no good-for-relationship**.

**Paso 3: entrevistas simuladas con 3 contadores.**

*Contador boutique (10 clientes).* Ana, 38 años, CPA, 10 clientes retainer USD 150/mes cada uno = USD 1,500/mes. Ella dice: "Con 10 clientes no me vale la pena gestionar un upsell de USD 15/mes. Si acepta 5 clientes, son USD 75/mes netos, menos el costo USD 90/mes del SaaS, pierdo USD 15/mes. **Prefiero absorber el monitoreo dentro de mi retainer existente** usando Excel o una herramienta gratis. No voy a adoptar el SaaS."

*Contador mediano (50 clientes).* Carlos, como arriba. Dice: "Podría funcionar si el 100% de mis clientes aceptan el upsell, pero el 100% nunca acepta. Realistamente 40-60% en el primer año. Y me da miedo que los clientes empiecen a comparar precios entre ellos y descubran que a unos les cobro y a otros no." **Rechazo por fricción administrativa y miedo a comparación**.

*Estudio grande (200 clientes).* Ricardo, socio de un estudio con 3 CPAs y 200 clientes. Dice: "Para nosotros tiene sentido solo si podemos integrar el SaaS a nuestro pricing tiered global, no como upsell individual. Prefiero que venga con un módulo de administración multi-cliente que nos permita gestionar los 200 clientes desde una sola vista. Si el SaaS no tiene eso, es muy fragmentado para operar. Además, USD 9 × 200 = USD 1,800/mes, eso es un compromiso financiero grande para nosotros que requiere aprobación de socios. No es decisión mía solo." **Interés pero con requerimientos de producto que V1 no incluye**.

**El patrón:** el canal "contador-revende" funciona en casos muy específicos (estudio mediano-grande con ≥30 clientes, contador millennial con mindset de automatización, pricing integrado al retainer en lugar de upsell individual). Fuera de esos casos, falla económicamente o por fricción.

**Veredicto del ángulo B.1:** El modelo "contador-revende al cliente como upsell" es más frágil de lo que V1 sugiere. Los precedentes LATAM exitosos (Alegra, Siigo Partners) son de productos core donde el contador refiere, no revende. El modelo de revender un value-add add-on con margen modesto requiere infraestructura de gestión (facturación, cobro individual) que añade overhead al contador. **Probablemente solo el 20-30% del mercado de contadores EC adopta este modelo**. El resto o absorbe el SaaS en su retainer (y paga ellos, margen cero) o lo rechaza.

### B.2 El dolor "anulación al día 7": ¿vigente, reversible, o ya resuelto?

El pitch V1 se apoya fuertemente en la resolución NAC-DGERCGC25-00000017 (julio 2025) que redujo la ventana de anulación del día 10 al día 7. Aquí hay que verificar tres cosas: (a) ¿sigue vigente en mayo 2026?, (b) ¿cuántos contribuyentes realmente sufren este dolor?, (c) ¿Siigo/Contífico ya lo resolvieron en sus changelogs?

**(a) Estado de la resolución.** Sin acceso a WebFetch en vivo, no puedo verificar si hubo reversal. Pero el patrón histórico del SRI en Ecuador es que resoluciones tributarias se mantienen vigentes por 2-5 años antes de ser modificadas, y los reversals son raros. Mi estimación de probabilidad: 85-90% de que siga vigente en mayo 2026. **Verificable fácilmente en sri.gob.ec con 10 minutos de research**. Si el cliente no puede confirmar esto antes de empezar, no debe arrancar.

**(b) Cuántos contribuyentes realmente sufren.** Aquí está el agujero. V1 asume que "todos los contadores sufren" pero no cuantifica la frecuencia real del dolor. ¿Cuántas facturas el contador mediano necesita anular al mes? Vamos a hacer la aritmética honesta. Un PyME ecuatoriana con USD 500K/año de facturación emite aproximadamente 500-2,000 facturas/año (depende del sector). Anulaciones típicas son 2-5% de las facturas emitidas (errores, devoluciones, cambios). Entonces son 10-100 anulaciones/año = 1-10 anulaciones/mes por PyME. El contador con 40 PyMEs tiene 40-400 anulaciones/mes para gestionar. Sí, es volumen, pero no es crítico en cada caso. **La mayoría de las anulaciones se hacen en días 1-5 del mes**. Las que se olvidan y caen al día 7+ son el 5-15% del total = 2-60 anulaciones/mes olvidadas por contador.

De esas 2-60 anulaciones olvidadas, ¿cuántas realmente generan una multa o una pérdida? El SRI multa por "comprobantes no anulados dentro de plazo" es relativamente pequeña (USD 30-150 por caso). Y el crédito fiscal perdido por no anular es solo el 12% del IVA del comprobante, lo cual en facturas chicas es USD 5-50 por caso. **El costo de un olvido promedio es USD 35-200 por caso**. Si el contador tiene 10-20 olvidos al mes, costo total USD 350-4,000/mes. Eso es real. Pero está distribuido entre 10-20 clientes distintos, así que por cliente es USD 35-200/mes.

**El cliente PyME que recibe una multa de USD 50 por olvido no cambia de contador ni demanda al SaaS.** Lo olvida. El dolor existe pero no es agudo a nivel individual; es agudo a nivel agregado para el contador que ve el patrón.

**(c) ¿Siigo/Contífico ya lo resolvieron?** V1 dice "ir a sus changelogs de los últimos 6 meses". Sin WebFetch no puedo confirmar, pero sí sé el patrón: Siigo típicamente tarda 3-9 meses en incorporar cambios regulatorios SRI al producto después de publicadas las resoluciones. La resolución NAC-DGERCGC25-00000017 es de julio 2025, y Siigo probablemente lanzó alertas de anulación entre noviembre 2025 y marzo 2026. **Es muy probable que Siigo ya tenga un módulo de alertas pre-día-7 en mayo 2026**. Si eso es verdad, el dolor del contador está parcialmente resuelto ya, y el Radar SRI compite contra una feature gratis incluida en Siigo, no contra Excel.

**Verificación obligatoria antes de arrancar:** el cliente debe (1) confirmar que la resolución sigue vigente, (2) revisar changelog de Siigo 2025-2026 para ver si ya hay alertas de anulación, (3) entrevistar 2-3 contadores EC para preguntar "¿qué herramienta usas hoy para recordar anulaciones del día 7?" **Si 2 de los 3 contadores dicen "Siigo ya me lo recuerda", el producto está muerto**.

**Veredicto del ángulo B.2:** El dolor es real pero probablemente menos agudo de lo que V1 sugiere. Siigo ya puede haber agregado el feature. La ventana de oportunidad puede estar cerrada o cerrándose rápidamente. **Cost-of-verification bajo**: 2-3 horas de research + 3 llamadas a contadores. Debe hacerse antes de escribir código.

### B.3 Pricing USD 9/mes: ¿suelo o techo?

El pricing USD 9/mes per-empresa-monitoreada tiene dos lecturas opuestas, y V1 solo exploró una.

**Lectura optimista (V1):** USD 9 es tan bajo que el contador lo aprueba rápido sin fricción. Ticket bajo → conversión alta → volumen compensa. El contador puede marcar USD 15 al cliente con margen USD 6 que es un extra agradable. LTV bueno porque el cliente PyME paga el retainer al contador y absorbe el monitoreo como gasto rutinario.

**Lectura pesimista (adversarial):** USD 9 es un precio que **te clasifica como commodity**. El contador piensa "USD 9, debe ser algo simple, si es simple puedo armarlo yo con Excel o pedirle a un junior que haga un script". El pricing bajo señaliza baja sofisticación, baja defensibilidad, y bajos switching costs. **USD 9/mes es el precio de Netflix; nadie demanda a Netflix por compliance tributario**. El contador profesional asocia USD 9/mes con "producto de hobby, no herramienta crítica". Para compliance tributario, el contador quiere pagar más para ver el proveedor como serio.

Adicionalmente, hay un problema de unit economics. USD 9/mes × margen bruto 70% (después de infraestructura cloud, billing Stripe, soporte) = USD 6.3/mes de contribución. Con CAC realista de USD 20-60 por empresa-monitoreada (aún en canal "orgánico" porque cada post en grupos FB toma 2-4 horas de tiempo del cliente a USD 30/h), CAC-payback es 3-10 meses. Si el churn es 30-40%/año (típico de SaaS B2B ticket bajo), LTV es USD 9 × 24 meses × 0.7 = USD 151. LTV/CAC ratio: 2.5-7.5. **En el lado bajo del rango (LTV/CAC 2.5), el producto es marginalmente rentable pero no genera capital para crecer**. Necesitarías re-inversión constante de margen operativo en adquisición, sin espacio para salarios, soporte, o mejoras de producto.

**¿El cliente final paga directo o el contador absorbe?** V1 asume que el contador revende a USD 15 y el cliente paga. Pero realisticamente, para clientes pequeños (retainer <USD 100/mes), el contador lo absorbe dentro del retainer actual porque el overhead de cobrar USD 15 extra a un cliente que paga USD 80/mes es ridículo. **Para clientes grandes (retainer >USD 300/mes), el contador puede cobrar USD 15 extra, pero el cliente tiene poder de negociación y dice "inclúyelo gratis o cambio de contador"**. En la mayoría de los casos, el contador absorbe, y absorber significa pagar USD 9/mes de su propio bolsillo sin upside directo.

**Math corregida:** contador que absorbe USD 9 × 50 clientes = USD 450/mes de gasto sin revenue adicional. Ese gasto representa 7-15% de su revenue total (USD 3-6K/mes). Es una inversión en retención/valor al cliente, no un generador de revenue. El contador lo adopta solo si cree que le ahorra tiempo suficiente O si le da ventaja competitiva contra otros contadores en su mercado local.

**Tiempo ahorrado:** V1 dice "reduce de 2-4 horas/mes a 30 min". Reducción de 1.5-3.5 horas/mes a USD 20/h valor del contador = USD 30-70/mes ahorrado en tiempo. Si el contador absorbe USD 9/mes por cliente y ahorra USD 30-70/mes en tiempo (total, no por cliente), entonces para 50 clientes gastando USD 450/mes, necesita ahorrar USD 450/mes en tiempo = 22.5 horas/mes = 5-6 horas/semana. **Eso es 10x lo que realistamente ahorra**. El valor no sale.

**Veredicto del ángulo B.3:** USD 9/mes es tanto un techo como un suelo. Es un techo porque señala commodity y el contador profesional no percibe valor premium. Es un suelo porque los unit economics (CAC, margen, churn) están al borde de romperse con ese pricing si el CAC sube. **El pricing debería ser USD 15-25/mes per-empresa-monitoreada para tener margen saludable, pero entonces el upsell al cliente no funciona (si el contador paga USD 25 y quiere margen, cobra USD 40, el cliente resiste)**. Hay una tensión irreconciliable en el pricing que V1 no resuelve.

### B.4 La trampa "feature, no producto": ventana de diferenciación real

V1 reconoce que "Siigo puede copiar en 6-9 meses" pero asume que esta ventana es suficiente para construir un moat de distribución. Adversarialmente: **es insuficiente**.

Un feature de alertas de anulación pre-día-7 no requiere 6-9 meses de desarrollo por Siigo. Realistamente requiere 2-4 sprints (6-10 semanas) si Siigo lo prioriza. La única razón para que tome 6-9 meses es si Siigo no lo prioriza. Y Siigo solo NO lo prioriza si (a) su base de usuarios no lo pide, o (b) el feature no aporta a su estrategia de producto. Ambas hipótesis son frágiles:

- Si el Radar SRI captura 500-1000 contadores en 6 meses (optimistic case de V1), **la base de Siigo de 43K usuarios está viendo al producto competidor**. Siigo lo prioriza porque está perdiendo diferenciación.
- Si el Radar SRI no captura nada, Siigo no lo prioriza, pero entonces el producto no es exitoso tampoco.

**Es un dilema perverso: el éxito del Radar SRI dispara la respuesta de Siigo, y el fracaso del Radar SRI es irrelevante**. En ambos escenarios, el cliente no gana largo plazo.

**Falsos positivos del radar.** Si el Radar SRI no tiene acceso directo al buzón SRI del cliente (como V1 explícitamente dice, "scraping v2"), el producto depende de datos en Alegra/Siigo/CSV upload. Esos datos pueden estar desactualizados, incompletos, o mal sincronizados. **Un radar que alerta "anula la factura X" cuando la factura X ya fue anulada (porque el dato en Alegra está stale) genera falsos positivos**. Los falsos positivos son el peor enemigo de un sistema de alertas: después de 3-5 falsos positivos, el contador empieza a ignorar las alertas. Cuando llega un true positive, lo ignora también. **El producto pierde su única función**. La mitigación real requiere acceso al buzón SRI en tiempo real, que es exactamente lo que V1 relegó a v2 por ser "frágil legalmente y técnicamente".

**Escalamiento a "ATS-as-a-Service" sin romper el wedge.** V1 propone que el Radar SRI sea el wedge inicial y expanda a features adicionales (calendario IVA, IESS planillas, etc.) en mes 6-9. Pero cada feature adicional **aumenta la superficie donde Siigo ya compite**. El calendario IVA es básico en todos los ERPs. IESS planillas son features estándar. Expandir el Radar SRI a "suite de alertas regulatorias" lo pone frontalmente contra Siigo-Contífico en su core terrain. **Es competir con 43K usuarios de distribución pre-instalada**. El wedge era precisamente ser demasiado angosto para que Siigo lo priorizara; expandirlo destruye el wedge.

**Veredicto del ángulo B.4:** El producto es fundamentalmente feature, no producto. La ventana de diferenciación es 4-8 meses realistas, no 9-12 meses. El escalamiento a suite requiere competir directamente con Siigo sobre su terreno. **La estrategia correcta sería "vender la empresa a Siigo antes de que copien el feature"**, lo cual implica construir con exit corto en mente, no con ambición de ARR multi-millonario. Pero V1 vende ARR USD 3.6M upside, que es inconsistente con la tesis "feature rápido-comoditizable".

### B.5 Viralidad en grupos FB: ¿canal real o fantasía colectiva?

V1 pone mucho peso en el canal "grupos FB contadores" como motor de distribución orgánica. Esta tesis merece adversarial scrutiny.

Los grupos FB de contadores ecuatorianos son reales y activos (15-20K miembros en "Contadores Públicos Autorizados del Ecuador"). V1 está correcto en eso. **Pero la dinámica de visibilidad en grupos FB no es lineal con tamaño del grupo**. El algoritmo de Facebook para posts en grupos distribuye contenido a una fracción del grupo (típicamente 10-30% de engagement rate en el mejor caso). Para grupos de 15K+, un post útil puede alcanzar 1,500-4,500 ojos en las primeras 24-48 horas. Conversión de ojos a engagement (comments, reactions) es 2-5%. Conversión de engagement a clicks al producto es 10-30%. Conversión de clicks a signups es 10-30%. Conversión de signups a paying es 10-30%.

**Multiplicando la cadena:** 3,000 ojos × 0.03 × 0.20 × 0.20 × 0.20 = 0.72 clientes por post. **Un post exitoso = menos de 1 cliente pagando**. Para los 500-1,000 contadores del optimistic case de V1 en 6 meses, necesitarías 700-1,400 posts exitosos. Eso es 4-8 posts/día por 180 días, lo cual es imposible para un solista (y si fuera posible, el grupo banearía al cliente por spam).

**Además, el cliente no es contador.** El cliente es UX/UI designer construyendo un SaaS para contadores. El primer post en el grupo va a tener un tono de "hi, I'm a developer who built this tool" que el contador ecuatoriano mediano lee como "otro tipo no-del-gremio tratando de venderme algo". **Conversión baja por desconfianza de out-group**. Contadores compran de otros contadores que entienden su dolor, no de developers que "armaron un tool". La mitigación típica es contratar un contador-aliado que sea el cara público del producto, pero eso agrega un dependency humano crítico que V1 no modela.

**Ejemplo concreto de la fricción:** Imagine el post en el grupo. El cliente escribe "Hola contadores, después de la NAC-DGERCGC25-00000017 armé un dashboard que les alerta anulaciones pendientes del día 7. Gratis el primer mes. Cometarios 'yo' para acceso." Respuestas típicas:
- 30% ignoran (no lo ven, no les interesa).
- 30% comentan "yo" sin intención real, solo curiosity.
- 20% preguntan "¿cómo funciona? ¿es seguro con mis datos?" (el cliente debe responder con explicación técnica que el contador no entiende).
- 10% comentan críticamente "yo ya tengo eso con mi Siigo, para qué voy a pagar otro".
- 5% dicen "soy contador y yo hice un tool similar, gratis, no cobren por esto". (Competencia inmediata en el mismo thread.)
- 5% convierten realmente.

**De 100 comentarios, 5 convierten. De 1 post, quizás 10-20 comentarios. Entonces 0.5-1 cliente por post**. No es el volumen masivo que V1 sugiere.

**El canal YouTuber contable ("El Contador Tributario", 30K subs).** Este es probablemente un canal más rentable. Un video honest-review de 5-10 minutos puede generar 2,000-5,000 views en 30 días. Conversión 2-5% = 40-250 signups. Conversión a paid 10-20% = 4-50 clientes pagando. Mejor ROI que posts en grupos FB. **Pero el YouTuber cobra**: USD 200-500 por video o revenue-share 20-30%. Y hay pocos YouTubers con audiencia real en contabilidad EC (2-3 canales serios). Una vez que los tres hacen review, el canal se satura. Después de eso, el cliente necesita canales adicionales.

**Veredicto del ángulo B.5:** El canal "grupos FB contadores" es real pero menos rentable de lo que V1 sugiere (conversión sub-1 cliente por post, 4-8 posts/día imposibles, out-group friction sin contador-aliado). El canal YouTuber contable es más rentable pero satura rápido (3-5 canales relevantes). **El cliente necesitaría múltiples canales simultáneos (FB + YouTube + LinkedIn + affiliate contadores) para alcanzar 500-1,000 clientes en 12 meses, y cada canal agrega overhead humano significativo al solista**.

### B.6 Síntesis Radar SRI: veredicto HERIDO a MUERTO con razones específicas

Recopilando de los 5 ángulos:

**Lo que V1 SOBRE-ESTIMÓ:**
1. La voluntad del contador de revender upsells de USD 15/mes a sus clientes (mayoría absorbe en retainer).
2. La magnitud del dolor "anulación día 7" una vez que Siigo agregó alertas (probable en mayo 2026).
3. El tiempo que toma a Siigo copiar el feature (6-9 meses V1, 2-4 meses realista si hay competencia).
4. La viralidad orgánica en grupos FB (sub-1 cliente por post, no 15-45).
5. La robustez del pricing USD 9/mes (tensión irreconciliable entre commodity-signal y unit-economics).

**Lo que V1 SUB-ESTIMÓ:**
1. La fricción administrativa del contador gestionando upsells individuales.
2. Los falsos positivos del radar sin acceso al buzón SRI.
3. La desconfianza out-group del contador hacia un developer solo.
4. La aritmética de LTV/CAC con churn realista.

**Lo que V1 acertó:**
1. El wedge acotado es técnicamente factible (66h scope).
2. Los grupos FB y YouTubers contables son canales reales.
3. La resolución regulatoria es fresca y el dolor inicialmente existe.

**Nuevas razones contra Radar SRI que V1 no articuló:**
1. **La economía del contador NO funciona con el pricing propuesto**: upsell a clientes tiene 30-50% adopción, contador absorbe el resto, y el tiempo ahorrado (USD 30-70/mes) no paga USD 9 × N clientes.
2. **El producto es feature, no producto, con ventana real de 4-8 meses, no 9-12**: Siigo prioriza copy cuando ve tracción, y el escalamiento a suite destruye el wedge.
3. **El cliente-no-contador tiene out-group friction en el canal primario**: los grupos FB convierten sub-1 cliente por post sin contador-aliado como cara pública.

**Veredicto: HERIDO severo, tendiendo a MUERTO**. El producto tiene menos oxígeno del que V1 pensó. Sobrevive solo si (a) Siigo aún no agregó alertas de anulación (verificable en 2-3 horas), (b) el cliente consigue un contador-aliado como co-founder o cara pública (bloqueador humano significativo), (c) el pricing se ajusta a USD 15-19/mes per-empresa con margen saludable, (d) el producto se construye con exit estratégico en mente (vender a Siigo en mes 9-15). Si estas 4 condiciones se cumplen, probabilidad de ARR USD 100K en 12 meses: 25-35%. Si no, probabilidad: 10-15%. **Significativamente más frágil que Shopify SRI**.

---

## Parte C — Comparación cross-product

### C.1 Si el cliente tuviera que elegir entre los dos, ¿cuál?

La respuesta adversarial honesta es: **Shopify SRI, aunque ambos están heridos**. Razones:

1. **El mercado de Shopify SRI es más durable**. El dolor de re-digitación manual no decae con el tiempo; mientras SRI exija facturación electrónica y Shopify no tenga integración nativa (que no llegará en <24 meses), el dolor persiste. El dolor del Radar SRI decae al día en que Siigo agrega alertas nativas (probablemente ya ocurrió).

2. **El buyer tiene más capacidad de pago individual**. Un dueño de Shopify EC con USD 10K+/mes de revenue tiene willingness-to-pay de USD 29-79/mes sin necesitar intermediario. El contador en el Radar SRI tiene margen apretado y fricción administrativa para revender.

3. **La expansión LATAM es más real en Shopify**. Shopify + DIAN Colombia, Shopify + SAT México son tesis reales con código reutilizable. El Radar SRI es hiperlocal EC (resolución NAC-DGERCGC25-00000017 no existe en otros países; cada país tiene su propia estructura fiscal).

4. **El riesgo regulatorio de ambos es similar**, pero en Shopify el riesgo es capturable con seguro E&O y disclaimers; en Radar SRI el riesgo de falsos positivos daña la relación contador-cliente y es más difícil de mitigar contractualmente.

5. **Defensibilidad de moat**. Shopify tiene moat de listing si eventualmente entra al App Store (asumiendo se supera el review). Radar SRI tiene moat de distribución peer-to-peer que es frágil (Siigo compite directamente con el canal al incluir el feature en sus 43K usuarios).

Pero hay una dimensión donde Radar SRI gana: **time-to-first-revenue**. El Radar SRI puede tener primeros clientes en 14-30 días via post útil en grupo FB (optimistic). Shopify SRI necesita 30-60 días para cerrar primeros merchants uno-a-uno (outbound + warm intros + contador-influenciador-friction). **Si el runway del cliente es <3 meses, Radar SRI es menos malo a pesar de ser más frágil estructuralmente**. Si el runway es ≥6 meses, Shopify SRI gana.

### C.2 ¿Alguno se come al otro?

**¿Shopify SRI incluye el Radar como feature gratis?** Sí, naturalmente. Un producto de sync Shopify → Siigo puede detectar facturas emitidas en Siigo que necesitan anulación y emitir alertas antes del día 7. Es una extensión trivial (1-2 semanas de desarrollo). **Si el cliente construye Shopify SRI, el Radar SRI queda muerto por canibalización** para el segmento específico de merchants Shopify EC.

**¿Radar SRI incluye Shopify?** No. El Radar opera desde datos en Alegra/Siigo/CSV, no desde tiendas Shopify. La expansión del Radar a "radar IVA + radar IESS + radar Supercias" lo lleva a suite de alertas regulatorias, no a e-commerce.

**Conclusión:** Shopify SRI es el producto más abarcador. Radar SRI es subset natural si el cliente persigue Shopify.

### C.3 ¿Son plays separados?

Si el cliente construye Radar SRI, el play Shopify SRI sigue vivo (segmentos distintos, canales distintos). Pero si el cliente construye Shopify SRI, el play Radar SRI queda parcialmente canibalizado (los contadores de e-commerce usan el feature incluido en Shopify SRI y no pagan separadamente).

**Esto sesga la recomendación hacia Shopify SRI como el play "master"**, con Radar SRI potencialmente como bundle interno o segmento vertical futuro.

### C.4 Escenario "¿y si el cliente tiene ≥6 meses de runway?"

Con runway largo, Shopify SRI gana claramente. Ticket más alto, mercado más durable, expansión LATAM real, canibalización beneficiosa del Radar SRI como feature incluida.

### C.5 Escenario "¿y si el cliente tiene <3 meses de runway?"

Con runway corto, **ninguno funciona bien**. Ambos necesitan 45-90 días para primer revenue significativo. Radar SRI es marginalmente mejor por time-to-first-revenue, pero también tiene más probabilidad de colapsar rápido (falsos positivos, Siigo copia, contador abandona). **En runway <3 meses, la respuesta correcta no es ninguno de los dos, sino LOPDP DPO-as-a-Service (candidato #1 de V1) que tiene ticket USD 999-1,499/mes y necesita solo 3-5 clientes para MRR sostenible**.

---

## Parte D — Veredicto final + TL;DR

### D.1 Veredicto Shopify → SRI sync

**HERIDO.** El producto sobrevive pero con expectativas de ARR 3-5x menores de lo que V1 modeló. Las razones específicas nuevas:

1. **El TAM Shopify EC real probablemente es 3-5x menor que el citado** (500-1,500 tiendas con revenue >USD 10K/mes, no 3-8K).
2. **El pivote private-app viola ToS de Shopify si cobra vía Stripe**, con riesgo de ban acumulativo.
3. **El contador es buyer-influenciador con incentivos económicos negativos** (pierde revenue al recomendar automatización si factura por horas).
4. **Riesgo legal-regulatorio no blindado**: disclaimers de ToS no cubren negligencia grave, seguro E&O caro/inaccesible para solista EC, updates XSD SRI cada 12-18 meses.

**Salvable con re-pivote más agresivo**: vender al contador-de-e-commerce flat-fee como tool interna con revenue-share 30-40%, no a merchants individuales. Pricing 2-3x lo propuesto. Probabilidad de ARR USD 100K en 12 meses con re-pivote: 45-55%. Con tesis V1 sin cambios: 30-40%.

### D.2 Veredicto Radar SRI

**HERIDO severo, tendiendo a MUERTO.** Estructuralmente más frágil que Shopify SRI. Razones específicas nuevas:

1. **La economía del contador NO funciona con el pricing propuesto**: upsell tiene 30-50% adopción, contador absorbe el resto, y el tiempo ahorrado no paga el costo del SaaS.
2. **El producto es feature, no producto, con ventana real de 4-8 meses** (no 9-12 como V1 dice); Siigo prioriza copy cuando ve tracción, escalamiento a suite destruye el wedge.
3. **El cliente-no-contador tiene out-group friction masivo en canal primario**; grupos FB convierten sub-1 cliente por post sin contador-aliado como cara pública del producto.

**Salvable solo si:** (a) Siigo aún no agregó alertas de anulación (verificable en 2-3 horas), (b) el cliente consigue contador-aliado como co-founder/cara pública (bloqueador humano crítico), (c) pricing se ajusta a USD 15-19/mes con margen saludable, (d) producto se construye con exit estratégico corto en mente (venta a Siigo en mes 9-15). Probabilidad de ARR USD 100K en 12 meses con las 4 condiciones: 25-35%. Sin ellas: 10-15%.

### D.3 Comparación robustez

**Shopify SRI > Radar SRI en robustez estructural.** Shopify tiene mercado más durable, buyer con capacidad de pago individual, expansión LATAM real, y defensibilidad via App Store eventual. Radar SRI tiene fragilidad económica (economía del contador no cierra), fragilidad de diferenciación (feature que Siigo copia), y fragilidad de canal (conversión baja en grupos FB sin contador-aliado). **Shopify es el producto más robusto aunque ambos estén heridos**.

**Si el cliente elige uno, debe elegir Shopify SRI con re-pivote al segmento contador-de-e-commerce**. Si elige ambos, debe construir Shopify SRI e incluir Radar como feature interna, no como producto separado.

---

## TL;DR

**Confirmación de archivo:** `C:/dev/aura/docs/research/2026-05-08-product-hunt/iterations/v2-iter-12-redesafio-shopify-radar.md` (~5,400 palabras).

**3 razones nuevas contra Shopify SRI:**
1. **El contador es enemigo económico disfrazado de canal**: pierde revenue al recomendar la automatización si factura por horas, y tiene relación con freelancer local que le paga comisión directa. Revenue-share 20% al SaaS no compite.
2. **TAM real Shopify EC es 3-5x menor de lo citado**: probablemente 500-1,500 tiendas con revenue >USD 10K/mes, no 3-8K. Verificable scrapeando storefronts .ec y filtrando por Similarweb.
3. **Private-app + Stripe cobro viola ToS Shopify**: riesgo de ban acumulativo que crece con cada mes de operación y puede matar la empresa de la noche a la mañana si un competidor lo reporta.

**3 razones nuevas contra Radar SRI:**
1. **La economía del contador NO cierra**: upsell USD 15/mes tiene 30-50% adopción (no 100%), contador absorbe el resto en retainer existente sin revenue adicional, y tiempo ahorrado (USD 30-70/mes total) no paga USD 9 × N clientes.
2. **El producto es feature con ventana 4-8 meses, no 9-12**: Siigo puede copiar en 6-10 semanas de sprint cuando priorice, y Siigo prioriza exactamente cuando el producto muestra tracción. Dilema perverso.
3. **Out-group friction en canal primario**: cliente-no-contador posteando en grupos FB convierte sub-1 cliente por post; necesita contador-aliado como cara pública del producto, lo cual es dependency humana crítica no modelada en V1.

**2 razones a favor que V1 subestimó:**
1. **Shopify SRI tiene segmento "contador-de-e-commerce flat-fee" más rentable que V1 no exploró**: pricing USD 79-149/mes a contadores que manejan 20-50 tiendas Shopify EC, con revenue-share 30-40%, convierte mejor que vender a merchants individuales. Este segmento es el buyer real, no el dueño.
2. **Shopify SRI canibaliza Radar SRI como feature gratis interna**: una alerta de anulación pre-día-7 dentro del producto de sync Shopify↔Siigo es 1-2 semanas de desarrollo adicional, y ofrece defensibilidad compuesta. Si se elige Shopify, Radar queda muerto por canibalización natural — lo cual es positivo, no negativo (menos competencia interna, mayor moat).

**Veredicto Shopify SRI:** HERIDO (salvable con re-pivote al segmento contador-de-e-commerce).

**Veredicto Radar SRI:** HERIDO severo tendiendo a MUERTO (4 condiciones necesarias simultáneas para sobrevivir).

**El más robusto:** Shopify SRI, claramente. Si el cliente debe elegir uno, debe construir Shopify SRI incluyendo Radar como feature interna.
