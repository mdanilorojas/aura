# Vuelta 8 de 10 — Pre-Mortems Forenses del Top 3 V2

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días Claude Code Opus ilimitado, opera Enregla.
**Propósito:** Asumir que cada uno de los 3 candidatos Top V2 ya se lanzó, pasaron 6 meses, y fracasó. Escribir la autopsia forense en primera persona del founder. Identificar modos de fallo, señales tempranas ignoradas, kill-switches que debieron implementarse, y lo que habría construido en cambio. Exponer los blind spots que el stress test V2 (Iter 19) no capturó porque medía probabilidad de éxito, no anatomía del fracaso.
**Postura:** brutal, específica, introspectiva. Cero amabilidad. Primera persona. Fechas y escenas concretas.
**Top 3 V2 bajo examen:**
1. Proposal & Scope AI para design/dev agencies USA/EU (score V2 8.15)
2. PDF Generation API "React Email for PDFs" (score V2 7.35)
3. UX critique agent on PR preview deploys (score V2 7.15)
**Longitud objetivo:** ≥7,000 palabras.

---

## Prólogo — por qué este documento importa

El stress test de Iter 19 fue adversarial pero direccional: preguntaba "¿sobrevive el candidato a 8 ataques?". Los 3 del Top V2 sobrevivieron. Pero sobrevivir un interrogatorio no es lo mismo que sobrevivir 6 meses en el mundo real. El pre-mortem invierte el ejercicio. Asume fracaso como dado. Busca las grietas que se convirtieron en hundimiento. Los patrones que se repiten a través de los 3 candidatos son más importantes que el veredicto individual: si los 3 fracasan por las mismas razones, esas razones son estructurales del perfil del cliente, no del producto elegido.

Este es el documento que quiero que el cliente lea dos veces antes de empezar Vuelta 9. No para desanimarlo. Para que construya con los kill-switches activados desde día 1.

---

## 1. PRE-MORTEM #1 — Proposal & Scope AI para design/dev agencies USA/EU

### "Es 6 meses después. El producto falló. Esto es lo que pasó."

Es 8 de noviembre de 2026. Hace exactamente 6 meses lancé Proposal AI. Hoy apagué el dominio. Cancelé Stripe. Me quedan USD 1,247 en la cuenta de ahorros y acabo de aceptar un contrato de UX freelance remoto para una startup chilena que paga USD 3,200/mes. El producto generó en su pico USD 2,180 MRR — 22 clientes pagantes entre tier Solo y Studio — y tenía 14 clientes pagantes hace dos semanas cuando decidí parar.

#### 1. El momento en que supe que no iba a funcionar

Semana 14, jueves. Eran las 11:47pm hora Ecuador. Acababa de terminar la tercera llamada de soporte del día con Sarah Kim, una freelance designer en Portland que pagaba USD 39/mes tier Solo. Sarah llevaba 5 semanas pagando. Me había escrito porque la integración de Slack había dejado de detectar scope creep correctamente: estaba marcando como "cambio de scope" cada mensaje donde el cliente decía "puedes" (false positive). El classifier de Claude funcionaba con taste, no con precisión.

Sarah me dijo algo que se me clavó: "Look, I love you, but this feels like a beta. I think I'm going to go back to Dubsado. It's ugly but it works."

Cerré la laptop. Me quedé mirando el techo. Pensé: Sarah es mi cliente #17. Si churna, soy 16. El mes anterior había conseguido 9 clientes nuevos y perdido 6. Mi crecimiento neto era de 3 clientes/mes, mi CAC era 12 horas de mi tiempo por cliente (cold outreach + demo + onboarding), y mi cliente promedio duraba 9-12 semanas antes de churnear o downgradar.

Abrí la hoja de Google Sheets que llamé "runway". Me quedaban USD 4,800 en el banco. A mi burn rate real (USD 1,800/mes alquiler + vida + infra + Claude API) tenía 2.6 meses. El MRR cubría 45% de mi burn. No iba a crecer en esos 2.6 meses lo suficiente para cambiar la ecuación.

Lo que más me dolió esa noche no fue el churn de Sarah. Fue darme cuenta de que había construido un producto que yo, como diseñador, amaba y creía necesario, pero que mis clientes usaban 3-4 semanas y se aburrían porque lo que REALMENTE querían era algo más simple: una plantilla linda que pudieran llenar en 10 minutos, no un "AI agent que entiende su negocio". El AI scope creep era la feature que vendía; la plantilla linda era la feature que retenía. Y la plantilla linda la vende Dubsado hace 8 años por USD 20/mes.

Esa noche supe que había construido un vitamin disfrazado de painkiller. El dolor real no era "scope creep" (eso lo absorbían como costo de hacer negocio). El dolor real era "escribir propuestas es aburrido". Y el aburrimiento tiene un upper bound de pago muy bajo.

#### 2. Los 5 modos de fallo ranked por probabilidad

**Modo 1 (~32% probabilidad) — Churn de 30-60 días por vitamin percibido.**

Descripción: El cliente paga tier Studio USD 99/mes entusiasmado en el mes 1 post-demo. Genera 3-5 propuestas la primera semana, ve las plantillas lindas, le encanta. Mes 2: ha mandado 2 propuestas, ya no le llama tanto la atención. Mes 3: se dio cuenta que sus clientes firman las propuestas en Google Docs igual, que el AI draft genera 80% del output bueno pero el 20% final lo tiene que editar a mano, que Slack connector genera false positives, que e-signature via SignWell es OK pero no diferenciador vs HelloSign. Cancela.

Señales tempranas: (a) NPS bajo en semana 4 (encuesta automatizada), (b) feature usage analytics muestra que solo 3 de 14 features se usan regularmente, (c) proposals generadas/semana cae de 4 a 1 entre semana 2 y 6, (d) support tickets sobre "cómo editar X manualmente" suben.

Cuándo se activa: desde mes 2 en adelante, con peak en mes 3-4.

**Modo 2 (~24% probabilidad) — PandaDoc/HoneyBook lanzan AI draft decente antes de mes 6.**

Descripción: PandaDoc AI existe desde 2024 y en enero 2026 reviews lo llamaban "glorified autocomplete". Asumo que tardan 12-18 meses en ser competitivos. Pero en mayo 2026, PandaDoc anuncia "PandaDoc Intelligence 2.0" con AI draft comparable a Claude Sonnet 4.5 y lo incluye gratis en sus tiers existentes. HoneyBook hace lo mismo en agosto. Mi diferenciador "AI draft bonito" se evapora. Lo que me queda es "flat pricing USD 99 vs per-seat" y "scope creep detector" pero ambos son insuficientes para atraer nuevos clientes frente a incumbentes con 50M+ usuarios.

Señales tempranas: (a) product roadmap public de PandaDoc/HoneyBook menciona "AI enhancements Q2-Q3 2026", (b) trial signup rate cae 40%+ después del anuncio del competidor, (c) cold outreach conversion cae de 4% a 1.5%.

Cuándo se activa: mes 4-7 del lanzamiento.

**Modo 3 (~18% probabilidad) — Sin audience global, el canal nunca levanta.**

Descripción: Lancé en Product Hunt el mes 2 con ranking #14 del día (no top-3 como proyecté). 340 visitas al landing, 22 signups waitlist, 3 conversiones a trial, 0 paid en la primera semana. Design Twitter no resonó: mi cuenta pasó de 480 a 680 followers en 3 meses, muy por debajo de los 3-8K que necesitaba. Cold outreach a 400 agencies USA/EU via Dribbble + Bureau of Digital convirtió a 2.3% (9 demos, 3 paid), muy por debajo del 5-8% típico. Los partnerships con "agency-influencers" (Chris Do, Brennan Dunn, Jonathan Stark) nunca cerraron: les escribí 7 veces, solo Brennan respondió, pidió USD 2,500 upfront + 40% revenue share, no era viable. Sin canal propio, mi CAC real fue USD 180 por cliente (tiempo convertido a dólares), y mi LTV fue USD 240 (3 meses × USD 80 avg). Negocio quebrado.

Señales tempranas: (a) followers Twitter crecen <200/mes, (b) engagement rate <2%, (c) PH ranking <top-5 día, (d) cold outreach reply rate <10%, (e) ningún agency-influencer responde en 2 semanas.

Cuándo se activa: desde semana 2 (audience-build) hasta mes 4 (PH launch, partnerships).

**Modo 4 (~14% probabilidad) — Flat pricing invita al abuso.**

Descripción: El tier Studio USD 99/mes "unlimited seats 2-10 unlimited proposals" se vuelve un proxy para empresas que no debería atender. Mes 3, una agency de 22 personas de Rumanía se inscribe, genera 180 propuestas en un mes, ocupa 15 seats. Mi costo variable Claude API + SignWell para ese cliente fue USD 340. Mi revenue USD 99. Margen -USD 241. Investigo: 4 de mis 14 clientes pagantes son "abusadores" del flat pricing. Si subo el precio pierdo a los honestos. Si implemento soft caps (unlimited con *), entro en confusión de pricing y daño el diferenciador. Si hago enforcement manual, gasto 4h/semana investigando.

Señales tempranas: (a) algunos clientes generan >3x proposals que el promedio en semana 1, (b) Claude API cost per customer dispersion alta (top-10% cost 8x mediana), (c) soporte tickets de clientes "big user" suben.

Cuándo se activa: mes 2-4.

**Modo 5 (~12% probabilidad) — Founder burnout mes 4.**

Descripción: Arranqué con energía de 12 días Opus. El mes 1 fue euforia (construcción + launch). Mes 2, Product Hunt. Mes 3, cold outreach 40h/semana. Mes 4, me di cuenta que el trabajo real era 80% ventas y soporte, 20% producto. Yo soy diseñador, no vendedor. Cada call de sales era agotadora. Cada ticket de soporte en Slack era interrupción. El silencio entre signup y churn me rompía. Mi pareja me dijo que estaba "irritable todo el tiempo". Empecé a no responder emails. Los clientes sintieron el ghost. Churn subió. Yo me quemé más. Espiral.

Señales tempranas: (a) trabajo horas irregulares >70h/semana por 3+ semanas, (b) pareja/amigos mencionan cambio de humor, (c) response time a support >48h empieza a aparecer, (d) disfruto menos el producto mismo.

Cuándo se activa: mes 3-5.

#### 3. Señales tempranas que ignoré / pude haber detectado

- **Semana 2**: landing page tuvo 180 visitas, solo 8 waitlist signups (rate 4.4%). Target mínimo era 8% para validar mensaje. Ignoré asumiendo "el canal va a cambiar post-launch". No cambió.

- **Semana 4**: entrevisté a 3 agency founders USA (warm intros de LinkedIn). 2 de 3 dijeron que ya tenían "AI somewhere in their stack" (ChatGPT + plantillas). El dolor era menor al anticipado. Lo interpreté como "mi producto los va a convencer" en vez de "el dolor no es suficiente".

- **Semana 6**: primer Product Hunt launch, ranking #14. Esperaba top-5. Me dije "vendrá un launch mejor". Nunca hice uno mejor.

- **Semana 8**: feature usage analytics mostró que solo 34% de usuarios activaban el Slack connector (la feature diferenciadora). 66% usaba solo proposals + templates (commodity). Debí haber pivoteado a "templates + AI draft" standalone a USD 29 pero me apegué al roadmap.

- **Semana 10**: primer cliente me dijo "el AI a veces sugiere cosas raras en propuestas, yo las edito a mano al 100%". Otro me dijo lo mismo 2 semanas después. Asumí que era ruido.

- **Semana 14**: análisis de cohort mostró churn mes 2 de 28%, mes 3 de 22%. Mi modelo asumía 10% mes 2. Gap masivo. Me dije que era "early users" en vez de aceptar que el retention fundamental era débil.

- **Semana 18**: Dubsado bajó su tier entry a USD 29/mes. HoneyBook hizo un anuncio "AI features coming Q3". Mi ventaja temporal se erosionó. No hice nada táctico.

- **Semana 22**: Claude API cost por cliente subió a USD 18 promedio (mis proyecciones decían USD 4). Mi margen bruto era 60%, no 85% como planifiqué. Me dije "es early, los prompts van a mejorar". No pude.

#### 4. Kill-switches que debí haber implementar

- **KS-1 (audience)**: "Si a semana 4 post-landing-page no tengo 80 waitlist signups orgánicos, pauso desarrollo, invierto 2 semanas en audience building / pivoteo a LATAM."

- **KS-2 (entrevistas)**: "Si 2 de 3 agency founders entrevistados no confirman willingness to pay USD 99 flat, pauso desarrollo, pivoteo a product que los entrevistados sí confirmen."

- **KS-3 (PH launch)**: "Si ranking PH <top-10 del día, acepto que no hay tracción viral, cambio a cold outreach intensivo. Si después de 60 días de outreach el CAC:LTV <1:1.5, pivoteo."

- **KS-4 (retention)**: "Si cohort mes 2 churn >18%, congelo cold outreach y gasto 100% del tiempo en discovery con churners. Si no encuentro fix en 3 semanas, pivoteo."

- **KS-5 (feature usage)**: "Si feature diferenciadora (Slack connector) se usa por <40% de usuarios activos, lo elimino o la convierto en producto separado."

- **KS-6 (margen)**: "Si Claude API cost por cliente excede USD 12/mes promedio en mes 2, subo tier Solo a USD 49 y hago gating agresivo."

- **KS-7 (burnout)**: "Si trabajo >60h/semana 3 semanas consecutivas, tomo 2 días off completo y reviso la estructura operativa con un mentor. Si no puedo reducir horas, acepto que el producto requiere equipo y busco co-founder o paro."

- **KS-8 (competidor)**: "Si PandaDoc/HoneyBook anuncian AI draft comparable, tengo 60 días para reposicionar en flat pricing + scope creep como diferenciadores exclusivos. Si a 60 días no logro mantener MRR, pivoteo."

#### 5. La lección más dura

La lección más dura fue darme cuenta de que "el cliente es el buyer ideal" (yo soy UX designer, el buyer es un agency founder con sensibilidad design) fue una ventaja mucho menor de lo que pensé. Yo entendía el producto. Yo entendía el pitch. Yo entendía la propuesta ideal en la cabeza del buyer. Pero el buyer no era yo. El buyer estaba resolviendo un problema de lunes a viernes en el trabajo con herramientas que ya funcionaban "suficientemente bien", y la barrera para cambiar no era "mi producto tiene UX mejor"; era "tengo que convencer a mi business manager, aprender una herramienta nueva, convencer a los clientes de firmar en un sistema que no conocen". El switching cost era emocional y operacional, no solo financiero.

El segundo aprendizaje fue que construir audience USA/EU desde Ecuador mientras lanzas un producto SaaS es literalmente dos trabajos full-time. No se puede hacer en paralelo con 12 días de Claude Code + 3 meses de ejecución. Debí haber construido audience 6 meses ANTES de tocar código. En retrospectiva, mi "audience parcial" era "audience ninguna para efectos de launch USA/EU". Me mentí a mí mismo. Mi ventaja como UX designer ecuatoriano era la warm list LATAM, no el Twitter USA.

#### 6. Qué sí rescato

- **El código**: el editor de propuestas Tiptap-based, los 10 templates, el sistema multi-tenant Supabase. Reutilizable. Podría venderlo como "headless proposal editor" open source y usarlo como lead gen para consultoría freelance.
- **El aprendizaje técnico**: Claude API prompt engineering en producción, SignWell API, Slack OAuth verification process, Stripe tiers. Stack de skills vendible directamente como servicios.
- **La audience parcial**: 680 followers Twitter que seguían mi build-in-public. Algunos serán clientes o contactos en el siguiente producto.
- **La credibilidad como founder**: 22 clientes pagantes aunque fueran pocos. Puedo decir "lancé un SaaS, aprendí X, fallé por Y" en cualquier conversación futura. Es un asset.
- **El network**: los 3 agency founders entrevistados se volvieron amigos; uno me ofreció hacer su rediseño de brand por USD 8K.
- **La reputación en Enregla core**: no toqué Enregla durante estos 6 meses. Sigue generando USD 1,100/mes. No se deterioró.

#### 7. Qué habría construido en cambio

Con todo lo aprendido, si volviera a empezar mayo 2026 con los mismos recursos, habría construido **Enregla Farma + Combinación D (Shopify+Radar al contador flat-fee)** en paralelo, ambos LATAM-anchor accesibles desde warm list de Enregla core. Ejecución:

- Mes 1: Combinación D MVP con 5 contadores flat-fee pilot identificados pre-código.
- Mes 2: Enregla Farma MVP con 3 farmacias Difare pilot.
- Mes 3-6: escalar ambos con cadencia de ventas LATAM que conozco. Target: USD 6-10K MRR agregado mes 6.
- Paralelo: 30 min/día en design Twitter audience building para un futuro producto global mes 12+.

La diferencia: habría elegido productos donde mi ventaja de conocimiento local EC + warm list existente reemplaza la ausencia de audience global. No habría peleado la batalla donde soy débil.

#### A. Scenario planning cualitativo

- **Best case (10%)**: lancé PH #3, 300 signups primera semana, 45 paid en 30 días. Chris Do retweetea. Mes 6: USD 28K MRR, 280 clientes. YC aplicación aceptada para S27. Valoración USD 3-5M post-seed.
- **Base case (50%)**: PH #14, 80 signups, 12 paid en 30 días. Mes 6: USD 4-7K MRR, 50-70 clientes con churn 25%. Sostenible pero no growth. Consultoría paralela necesaria. (Este es el escenario de mi autopsia real.)
- **Downside (30%)**: PH #30+, 25 signups, 4 paid. Mes 6: USD 1-2K MRR, 15-22 clientes con churn 35%. No sostenible. Pivote forzado mes 4-5 a consultoría + producto muere.
- **Catastrophic (10%)**: PH flop + PandaDoc anuncia AI en mes 2 + Slack OAuth verification rechazada + mi pareja pierde empleo. Runway muere mes 3. Apago el proyecto con USD 400 MRR. Vuelvo a UX freelance.

---

## 2. PRE-MORTEM #2 — PDF Generation API "React Email for PDFs"

### "Es 6 meses después. El producto falló. Esto es lo que pasó."

Es 12 de noviembre de 2026. Hace 6 meses y 4 días lancé "Paperplane" (nombre del producto, elegido en semana 3). Fue HN Show Top-8 day 1, lo cual me llenó de euforia. Hoy acepté un contrato freelance con Vercel como "Design Partner for PDF-adjacent features" (ironía) por USD 4,500/mes. El producto generó en pico USD 3,400 MRR, tiene hoy USD 1,800 MRR con 42 clientes pagantes, y decidí ponerlo en "maintenance mode" porque el costo de soporte y mantenimiento excedía el revenue marginal.

#### 1. El momento en que supe que no iba a funcionar

Semana 19, martes. 3:22pm. Recibí un email de Bannerbear (Jon Yongfook, el founder solista que respeto): "Hey, saw your launch on HN. Congrats on the traction! Btw, we just shipped 'Bannerbear for Developers' — React components for docs. Check it out". Link a un blog post. Leí.

Bannerbear había lanzado exactamente lo que yo construí: componentes React, Tailwind, template gallery. Pero con 5 años de marca, 500K ARR, integraciones ya listas con 30+ plataformas, equipo de 3, y soporte 24/7. Lo hicieron en 10 semanas después de ver mi HN post. Yo tardé 12 días iniciales + 4 meses puliendo.

Abrí mi dashboard: tenía 2 signups nuevos la última semana, mi tasa normal era 8-12. El HN post había generado su pico en semanas 1-3 (signups +180/semana), se había estabilizado en semanas 8-12 (signups +40/semana), y ahora estaba en caída libre. Miré mis top visits sources: Bannerbear.com referral era el tercero (gente que ya estaba en Bannerbear evaluando). Mal signo: Bannerbear no me estaba mandando clientes; Bannerbear estaba tomando los mercado que yo había señalado que existía.

Esa tarde llamé a mi mejor amigo dev (Bryan, Colombia). Le dije "Bannerbear me copió". Bryan me contestó "¿te copiaron o te validaron el mercado antes que tú lo capturaras?". Bryan tenía razón. Yo había validado un mercado que requería ejecución multi-año con equipo. Había demostrado que el mercado existía. Pero no había construido el moat necesario para defenderlo solo.

El producto no murió ese día. Seguí 2 meses más. Pero esa tarde supe que la trayectoria estaba muerta. Mi función ya no era "construir la categoría"; era "ser un template gallery curado con 42 clientes mientras Bannerbear capturaba a los 10,000 siguientes".

#### 2. Los 5 modos de fallo ranked por probabilidad

**Modo 1 (~28% probabilidad) — Incumbente indie copia en 3-4 meses.**

Descripción: Bannerbear (Jon Yongfook, bootstrapper solista → equipo de 3, USD 500K ARR), PDFMonkey, DocRaptor o un nuevo entrante YC W27 ven mi HN launch exitoso, identifican el gap "React Email for PDFs" que yo demostré, y lo ejecutan en 8-16 semanas con brand previo + presupuesto. Yo me quedo con 30-80 clientes tempranos que me eligieron por la novedad, pero new signups van a ellos porque tienen marca + equipo + soporte.

Señales tempranas: (a) menciones en Twitter de "Bannerbear launches X for devs" o similares, (b) signups semanales caen 30-50% en semana 12-16, (c) competencia aparece en mi referral dashboard, (d) HN posts sobre alternativas a mí mismo aparecen con upvotes.

Cuándo se activa: mes 3-5.

**Modo 2 (~22% probabilidad) — Chromium cold starts + infra cost spike matan margen.**

Descripción: Lo estimé en Iter 14 con mitigación "Fly.io minInstances=1". Lo que no modelé: clientes con bursts de 2K docs en 10 minutos saturan el único instance. Tengo que escalar a minInstances=3, luego 5. Cost fijo salta de USD 30/mes a USD 180/mes. Además, algunos clientes generan PDFs con muchas imágenes + custom fonts + long documents, lo que hace que cada render tome 4-8 segundos (timeout) y consuma 400MB RAM. Mi infra cost real por 100 docs generados pasa de USD 0.15 a USD 2.40. Con clientes pagando USD 49/mes por 5,000 docs, mi margen se vuelve 20-30%, no 85%. Cada nuevo cliente Pro (25K docs) me cuesta dinero real.

Señales tempranas: (a) Fly.io invoice sube >40% mes-a-mes, (b) p95 render time >3s, (c) timeouts 503 suben a >1% de requests, (d) algunos clientes se quejan de "slow renders".

Cuándo se activa: mes 2-4 (con crecimiento) o mes 6+ (con plateau pero usage por cliente creciente).

**Modo 3 (~18% probabilidad) — Template gallery stale por falta de tiempo del founder.**

Descripción: Lancé con 30 templates curados por mí en 12 días (40h de diseño). El diferenciador era "templates hermosos diseñados por un designer". Pero mantener 30 templates + crear 5-10 nuevos por mes + responder feedback requiere 15-25h/semana de trabajo visual. Yo gasto 40h/semana en ventas + soporte + bugs. Los templates no se actualizan. Mes 4, el gallery se ve "stuck in May 2026". Devs que entran hoy lo comparan con React Email (que tiene 100+ templates community-contributed) y lo perciben como "less active project". Signups caen.

Señales tempranas: (a) community templates PRs rejected porque no tengo tiempo de revisar, (b) último template commit >6 semanas atrás, (c) feedback en Discord "when are new templates coming?", (d) template usage concentrada en 3-4 templates (el resto no se usan).

Cuándo se activa: mes 3-5.

**Modo 4 (~16% probabilidad) — Retention baja porque PDF generation es one-time integration, no recurring engagement.**

Descripción: Un dev integra Paperplane en su app para generar recibos. Lo hace una vez. Después, el cliente-de-ese-dev genera 500-5,000 PDFs por mes automáticamente. El dev no vuelve nunca al dashboard. Mi engagement es cero post-integración. Cuando Vercel/AWS/Stripe tienen downtime, el dev me blamea. Cuando mi API sube de USD 49 a USD 79, el dev re-evalúa. El 40% de los clientes que evalúan alternativa (Bannerbear, PDFMonkey, DIY Puppeteer) migran en 2-4 semanas. LTV real: 6-10 meses, no 18-24 como modelé.

Señales tempranas: (a) logins al dashboard post-integración son <1 por mes, (b) support tickets sobre "can I move my templates to X service?" aparecen, (c) Stripe subscription cancellations suben en meses con pricing changes.

Cuándo se activa: mes 4-8.

**Modo 5 (~16% probabilidad) — HN launch flop + design Twitter no compensa.**

Descripción: Proyecté HN top-5 day 1. Realidad: top-23 con 38 upvotes, 12 comentarios, 450 visitas. Se hundió en la homepage a las 4 horas. Design Twitter: tweet de launch con 2,200 likes, bueno pero no viral. Total signups primera semana: 180. Conversión a paid: 2.8%. Mes 1 MRR: USD 340. Proyección: USD 800. Gap 60%. Sin otro launch grande, la tracción fue lineal-decreciente, no exponencial.

Señales tempranas: (a) HN post timing mal (weekend mala hora), (b) title del post no resonó, (c) demo video no hizo click en semana 1.

Cuándo se activa: semana 1-2 decide el producto entero.

#### 3. Señales tempranas que ignoré

- **Semana 2**: mi HN post de "I'm building React Email for PDFs with Claude Code" (pre-launch) tuvo 14 upvotes, 3 comentarios. Proyecté 80-150 upvotes. Gap masivo. Ignoré: "espera al launch real".

- **Semana 4**: 3 devs en Twitter DM me preguntaron "¿cuánto cuesta licenciar solo los templates SVG/PSD?". Esa era la señal: los devs querían templates, no API. Ignoré: "mi producto es API + templates".

- **Semana 6**: HN launch. Ranking #23, no top-5. Decidí que "los comentarios son good signal" (había 12 comentarios positivos). Obvié el ranking.

- **Semana 8**: mi primera factura Fly.io fue USD 89, no USD 30 que modelé. Me dije "es setup cost". No era setup; era baseline.

- **Semana 10**: Claude API cost por cliente: USD 0.80/mes (bajo), pero render cost USD 6.50/mes (alto). Asimetría de cost structure. No ajusté pricing ni features.

- **Semana 14**: 4 clientes pagantes en un día me preguntaron "¿puedo hostear esto self-hosted?". Era señal de que el valor estaba en el código, no en el service. Ignoré: "my moat is the managed service".

- **Semana 18**: Bannerbear empezó a postear en Twitter sobre "new developer features coming". Debí haber empezado defense playbook. No lo hice.

- **Semana 22**: churn cohort mes 3 fue 22%, mes 4 fue 18%. Significaba LTV ~10 meses, no 18. Modelo de pricing necesitaba ajuste. No ajusté.

#### 4. Kill-switches que debí haber implementar

- **KS-1 (HN)**: "Si HN launch <top-10 day 1, pauso marketing en semana 2, gasto 2 semanas en discovery calls con early signups para reposicionar."

- **KS-2 (infra cost)**: "Si Fly.io invoice >USD 80/mes en mes 2, audit usage patterns, ajustar pricing con caps agresivos en tiers Hobby/Starter."

- **KS-3 (feature usage)**: "Si <40% de clientes usan >5 templates, elimino templates no usados y invierto tiempo en los top-10."

- **KS-4 (competencia indie)**: "Si Bannerbear/PDFMonkey anuncian 'for developers'/'React components', tengo 30 días para lanzar OSS strategy agresiva (react-pdf-components library, CLI) para quedarme con mindshare dev-first."

- **KS-5 (retention)**: "Si cohort mes 3 churn >15%, entrevisto 10 churners en 2 semanas. Si no encuentro fix estructural, pivoteo."

- **KS-6 (PLG velocity)**: "Si signups/semana cae 3 semanas consecutivas, reviso pricing + landing + docs. Si no revierte en 60 días, pivoteo o aceptar plateau."

- **KS-7 (template gallery)**: "Si no tengo tiempo para nuevos templates 6 semanas consecutivas, abro al community con bounties (USD 50-200/template) para mantener freshness."

- **KS-8 (self-hosted demand)**: "Si >10% de clientes piden self-hosted, considero licensing model adicional al SaaS como hedge."

#### 5. La lección más dura

La lección más dura fue entender que "el moat es brand + UX + template gallery curada" es un moat DE UN DISEÑADOR, no de un producto. Yo podía producir templates hermosos, pero no podía mantener 30 templates + crear 5 nuevos/mes + ejecutar soporte + ventas + marketing + iteración de producto en paralelo. El moat requería un equipo. Y yo estaba solo.

El segundo aprendizaje fue darme cuenta de que HN top-20 con 180 signups no es "un inicio slow"; es un signal de que el título/posicionamiento no resonó al MÁXIMO (HN es donde los devs-early-adopters viven). Si no pego ahí, difícilmente voy a pegar con cold outreach o Twitter. Debí haber ajustado posicionamiento en semana 2 en vez de doblar la apuesta.

El tercer aprendizaje fue más cínico: infraestructura is-a-service para devs es un mercado donde Vercel, AWS, Stripe, Cloudflare definen los precios-techo. Un solo founder puede construir una primitiva en 12 días pero no puede mantener cost structure competitiva sin economies of scale. El TAM ARR USD 1.7M agresivo que proyecté asumía que yo captaba el mercado indie. En realidad, Bannerbear y similares tenían 5 años de head start en cost optimization + infra + soporte. Mi ventaja era 4 meses (diciembre 2026 a abril 2027), no 12-18 meses.

#### 6. Qué sí rescato

- **El stack técnico OSS**: `paperplane-react-pdf` library en GitHub (licencia MIT) con 1,240 stars. Es mi mejor asset. Un dev posibles empleadores lo mira y dice "este tipo entiende infra dev-tools".
- **Los 30 templates**: listos para venderlos como pack a USD 99 en Gumroad o similar. Low-effort income stream.
- **La audience Twitter**: crecí de 480 a 2,100 followers. Engagement dev-designer real. Asset vendible.
- **El HN launch (aunque flopeó)**: me dio credibilidad para aplicar a Vercel job. Puedo usar en cualquier portfolio futuro.
- **La relación con Jon Yongfook**: me contactó después de que cerré. Amigos ahora. Puede ser asesor o partner en el futuro.
- **El expertise técnico**: Chromium serverless, Playwright, React-PDF, billing Stripe metered. Sellable como consultor.

#### 7. Qué habría construido en cambio

Con lo aprendido, habría construido **Designer Claude Code Pack** (score V2 7.00, SOBREVIVE condicional) como apuesta asimétrica de 30-40h con monetización indirecta (paid expansion USD 29-49/mes + consulting gigs + course launch mes 6). La trayectoria habría sido:

- Mes 1: plugin free top-1 categoría designer en marketplace Anthropic (proyectaba 5-15K installs semana 1 por auto-update a 10M+ users).
- Mes 2: paid expansion pack USD 29-49/mes para top users (conversión 0.5-2% de installs = USD 1-5K MRR).
- Mes 3-4: course "Designing with Claude Code" USD 197-397 lanzamiento (target: 80-200 ventas = USD 16-80K).
- Mes 5-6: consulting gigs USD 8-15K/mes por referrals del plugin top-1.

Upside total mes 6: USD 25-60K revenue agregado con esfuerzo 15-25h/semana. Downside: USD 3-8K revenue con 15-20h/semana. En ambos casos, foundation para algo más grande y preserva mi time para audience building real.

La diferencia: habría elegido producto con distribución integrada (marketplace Anthropic auto-update) y monetización indirecta (consulting + course + asymmetric bet), no producto con PLG dev-first que requiere distribución + retención + moat competitivo simultaneously.

#### A. Scenario planning cualitativo

- **Best case (10%)**: HN top-3 day 1, 800 signups primera semana, 50 paid en 30 días. Viral en dev Twitter. Mes 6: USD 22K MRR, Vercel/Stripe hacen mention en su dev newsletter. Acquisition offer USD 400K cash + 2-year retention. Tomo la oferta.
- **Base case (50%)**: HN top-20, 200 signups, 14 paid en 30 días. Mes 6: USD 3-5K MRR con churn 20%. Sostenible side-project. Mantiene junto con consulting. (Cerca de mi realidad pero con Bannerbear la cortó.)
- **Downside (30%)**: HN top-40, 60 signups, 3 paid en 30 días. Mes 6: USD 800 MRR. Maintenance mode. No vale tiempo. Cerrar y vender templates como one-time. (Mi realidad autopsiada.)
- **Catastrophic (10%)**: HN flop + Chromium infra bug que pierde 15% de docs + Bannerbear lanza "developer pack" en mes 2. Mes 3: cerrar con USD 400 MRR y refund 6 clientes. Pérdida neta USD 1,200.

---

## 3. PRE-MORTEM #3 — UX critique agent on PR preview deploys

### "Es 6 meses después. El producto falló. Esto es lo que pasó."

Es 14 de noviembre de 2026. Hace 6 meses lancé "Pixelcop" (nombre elegido en semana 2 después de brainstorm con 4 amigos devs). Hoy apagué el Vercel webhook endpoint y mandé emails a los 11 clientes pagantes restantes ofreciendo refund del mes actual + código fuente self-hostable. El producto tocó pico USD 1,340 MRR con 17 clientes mes 4. Hoy tiene USD 780 MRR. Tomé empleo como Senior Product Designer remoto en una startup Series A española (Factorial) por USD 5,800/mes.

#### 1. El momento en que supe que no iba a funcionar

Semana 12, miércoles. 2:05am. Acababa de debuggear durante 4 horas un falso positivo del UX critique agent. Un cliente me había escrito furioso en Slack: el agente le había dejado 8 comentarios en un PR que el diseñador interno del cliente había aprobado en Figma previamente. Los 8 comentarios eran "inconsistencias" que el diseñador había hecho a propósito (era un rediseño intencional de brand). El cliente (Orbit, SaaS Series B) me pidió "turn off this thing for our repo, please. My designer spent 3 hours explaining to engineering why the agent is wrong."

Turn-off-this-thing era literalmente una frase que mi usuario más feliz me había dicho en mes 2.

A las 2:20am abrí mi Typeform de feedback. Tenía 14 respuestas de clientes del último mes. Conteo:
- "Too many false positives": 9 menciones
- "Would pay more for less/better comments": 7 menciones
- "We turned it off for some repos": 6 menciones
- "Figma integration would be killer": 4 menciones
- "I love it" (sin caveat): 2 menciones

Mi producto tenía dos problemas simultáneos: (1) los comentarios tenían precision demasiado baja, lo cual generaba ruido que los teams eliminaban (el peor failure mode para una tool automatizada); (2) los teams grandes querían Figma integration que yo no tenía. Los teams pequeños (<5 devs) no tenían budget/pain para USD 29/seat.

Esa noche proyecté: si mantengo 17 clientes actuales, tengo USD 1,340 MRR. Para crecer a USD 5K necesito 60+ clientes. Cold outreach a design heads converts 1-2%. Necesito 3,000-6,000 outreach touches para 60 clientes. A 30 touches/día, eso es 100-200 días de outreach SOLO. Y mientras estoy haciendo outreach, no estoy mejorando el product. Y mientras no mejoro el product, los churn rate sube.

El momento exacto fue a las 2:47am cuando leí en Hacker News un post: "Figma launches Dev Mode 2.0 with AI review". No era competencia directa (Figma no hace screenshots de PR previews). Pero la dirección era clara: Figma iba a tomar el territorio de "design review integrado en workflow". Yo tenía 6-12 meses antes de que Figma o Vercel lanzaran algo nativo.

6-12 meses. Con 17 clientes. Con soporte 20h/semana. Sin tiempo para construir el moat que necesitaba. Cerré la laptop.

#### 2. Los 5 modos de fallo ranked por probabilidad

**Modo 1 (~30% probabilidad) — False positives matan retention.**

Descripción: Claude vision es bueno pero no perfecto. Cuando comenta sobre "inconsistencia tipográfica" en un PR donde el diseñador INTENCIONALMENTE rompió el pattern (redesign, experiment, A/B test), genera ruido. Los devs aprenden a ignorar los comentarios. El designer pierde credibilidad ("why are you wasting my time with bot comments?"). El team manager turns off the bot para ciertos repos. Para todos los repos en 3 meses. Churn.

Señales tempranas: (a) feedback qualitative incluye "too many comments", (b) repo-level disables suben, (c) comment-resolve rate (devs acknowledging) cae por debajo de 40%, (d) cancellations mencionan "noise" como razón.

Cuándo se activa: mes 2-4.

**Modo 2 (~22% probabilidad) — Vercel o Figma lanzan feature nativo.**

Descripción: Vercel tiene integraciones AI en su roadmap 2026. Figma Dev Mode + design system es su territorio natural. Si cualquiera de los dos lanza "AI design review on PR" en 6-12 meses (probabilidad que estimé 25% en Iter 13 pero era más alta en realidad, ~45%), mi producto se vuelve "tool de terceros que compite con feature integrado gratis". Los nuevos clientes van al nativo. Los existentes evalúan en 3-6 meses y migran. LTV cae de 12 meses proyectados a 5-7 meses real.

Señales tempranas: (a) job postings de Vercel/Figma mencionan "AI design review" o similar, (b) changelog de Figma menciona "dev mode AI features", (c) Twitter rumors de ex-empleados, (d) Y Combinator demo day con startups similares backed.

Cuándo se activa: mes 4-10.

**Modo 3 (~18% probabilidad) — TAM nicho agota en 4-6 meses.**

Descripción: TAM direccionable era 4-12K teams globalmente (Iter 19). Conservador asumí penetración 1% = 40-120 clientes. En la realidad, solo 15-30 teams pagaron en 6 meses porque (a) muchos teams usan GitLab/Bitbucket que no integré, (b) teams que hacen SSR Next.js 15+ tienen preview URLs protegidas que mi Playwright no puede acceder sin setup complejo, (c) teams sin designer interno simplemente no ven el valor. Mi TAM real funcional era ~3-5K teams, no 4-12K. Penetración realizable 0.3-0.5%, no 1-2%.

Señales tempranas: (a) signups/semana estables en 3-5 no crecen, (b) cold outreach reply rate <5%, (c) free trials sin conversion cerca a cero, (d) demo calls revelan "we don't have a dedicated designer".

Cuándo se activa: mes 3-5.

**Modo 4 (~16% probabilidad) — Claude vision cost per critique excede pricing.**

Descripción: Claude 3.5 Sonnet vision cost USD 0.003/image + USD 0.015/1K tokens. Proyecté USD 0.05-0.15 por critique (3 screenshots + analysis + comment generation). Realidad: clientes con 35+ PRs/semana × 3 viewports × 2-3 screenshot iterations = 210-315 images/semana. Tokens de análisis con style guide 4-8K. Total cost per active seat: USD 15-28/mes. Con pricing USD 29-79/seat, margen bruto 40-60%, no 85%. En el tier Solo USD 29/seat, algunos clientes son net-negative.

Señales tempranas: (a) Anthropic invoice mes-a-mes sube 60%+ con cada nuevo cliente, (b) cost per active seat >USD 12/mes (threshold), (c) clientes con muchos PRs son los más costosos y los que más se quejan.

Cuándo se activa: mes 2-4.

**Modo 5 (~14% probabilidad) — Sin audience, Vercel marketplace no levanta.**

Descripción: Conté con Vercel marketplace como distribución primary. Listing aprobado mes 2, pero discovery en el marketplace es algoritmo-dependent. Mi app quedó en posición #14 de categoría "design". Click-through-rate desde marketplace: 0.3% (120 visits/mes = 4 signups/mes). Sin viralidad HN o design Twitter, el marketplace es ruido. Cold outreach LinkedIn tampoco: converti 2% de 600 outreaches = 12 demos, 3 paid. CAC real USD 220, LTV proyectado USD 480 = ratio 2.2 apretado con churn 25%.

Señales tempranas: (a) marketplace analytics muestra <500 impressions/mes, (b) cold outreach reply rate <8%, (c) Product Hunt launch <top-15.

Cuándo se activa: desde semana 4 hasta mes 3.

#### 3. Señales tempranas que ignoré

- **Semana 1**: demo calls con 3 design heads (LinkedIn outreach). 2 de 3 dijeron "interesante pero would need Figma integration primero". Me apegué al plan "Figma v2".

- **Semana 3**: primer test con 5 beta testers. Solo 2 de 5 continuaron semana 2. Debí haber iterado ahí. No lo hice.

- **Semana 5**: Anthropic cost dashboard: USD 78 ese mes para 4 clientes = USD 19.50/cliente. Muy por encima de la proyección USD 5. Debí subir pricing en ese momento. Lo dejé para "mes 3 cuando tenga más data".

- **Semana 7**: Vercel marketplace listing approved. First week impressions: 180. Expected: 2,000. 10x gap.

- **Semana 9**: Product Hunt launch, ranking #11 day. Categoría "Developer Tools" competitive. No top-3 como proyecté.

- **Semana 12**: feedback Typeform con los comentarios sobre false positives. El momento de la crisis.

- **Semana 15**: churn mes-2 cohort fue 30%. Modelo asumía 12%. LTV real ~5 meses vs 12 proyectados.

- **Semana 20**: Figma announced Dev Mode 2.0. Debí haber mejorado el pitch contra esto (nicho sub-categoría, vertical differentiation). No lo hice.

#### 4. Kill-switches que debí haber implementar

- **KS-1 (precision)**: "Si comment-resolve rate <50% en mes 2, pauso marketing, invierto 2 semanas en mejorar precision del classifier con feedback loop."

- **KS-2 (Vercel marketplace)**: "Si impressions <1,000/mes en mes 3, asumo que marketplace no es canal principal y pivoteo a cold outreach + content."

- **KS-3 (cost per seat)**: "Si Anthropic cost per active seat >USD 12/mes en mes 2, subo tier Solo a USD 49 o agrego caps."

- **KS-4 (churn)**: "Si cohort mes-2 churn >18%, freeze cold outreach, 100% del tiempo en discovery con churners y fix."

- **KS-5 (false positive)**: "Si 3+ clientes distintos mencionan 'too many false positives' en 2 semanas, pauso producción y fix classifier antes de cualquier otra cosa."

- **KS-6 (Figma/Vercel announce)**: "Si Figma o Vercel anuncian feature comparable, tengo 60 días para reposicionar en vertical nicho (accessibility-first, brand-consistency-first, etc). Si no logro mantener MRR a 60 días, pivoteo."

- **KS-7 (TAM)**: "Si mes 4 new signups organicos <15/mes, re-evalúo TAM y considero pivote a adyacente (e.g., Figma plugin para design review en vez de PR preview)."

- **KS-8 (competencia nueva)**: "Si aparece competidor directo con funding o community momentum, tengo 30 días para diferenciación clara. Si no, pivoteo."

#### 5. La lección más dura

La lección más dura fue aceptar que "cero competencia directa hoy" (el argumento de Iter 19 que justificaba score 8/10 en moat) era realmente "cero competencia directa HOY porque el mercado no estaba listo HOY". La razón por la que Vercel/Figma no tenían feature nativo no era que no hubieran pensado en ello; era que no valía la pena para ellos integrarlo todavía. Y esa razón se evapora cuando yo demuestro con mi producto que sí hay demanda. En el momento que tengo 15 clientes pagantes, Vercel product team ve la señal y lo agrega al roadmap.

"Cero competencia directa" es típicamente o (a) un mercado que no existe, o (b) un mercado que los incumbentes no han priorizado todavía. En mi caso fue (b). Y mi misión fue demostrar el mercado para ellos, a costo mío.

El segundo aprendizaje fue que AI-powered tools con precision <80% tienen un retention problem inherente. Los usuarios aprenden a ignorar los falsos positivos, y luego aprenden a ignorar todos los positivos (porque el costo cognitivo de discriminar es mayor que el valor del true positive promedio). Claude vision en 2026 no era ~80% en UX critique tareas; era ~55-65%. Esa brecha de 15-25 puntos se sintió gigante en producción.

El tercer aprendizaje fue más personal: estaba construyendo una herramienta para un problema que yo vivía (como designer-dev) pero mi buyer (staff designer en SF con 50-500 devs) no era exactamente yo. Tenía más seniority, más budget constraints, más politics internas, más necesidad de Figma integration (porque su workflow ya vivía ahí). Vendí a mi proxy, no al real buyer.

#### 6. Qué sí rescato

- **El stack técnico**: Playwright + Claude vision + webhook processing + comment automation. Reutilizable. Lo abrí como OSS en GitHub.
- **El paper/lección**: escribí un blog post "What I learned building an AI design critique tool" que generó 1,200 views y 80 signups a mi newsletter. Me dio credibilidad.
- **El network**: 17 clientes = 17 design-engineering teams que ahora conocen mi nombre. Uno me refirió al empleo que acepté.
- **El code review prompts**: los prompts que iteré para Claude vision sobre UX/a11y/typography son valiosos. Los voy a vender como "awesome prompts" pack.
- **La reputación técnica**: "este tipo construyó una AI tool funcional para UX review" queda en mi LinkedIn.
- **La base de conocimiento sobre precision tuning**: me hace mejor AI product designer en futuros roles.

#### 7. Qué habría construido en cambio

Con lo aprendido, habría construido la **Combinación D (Shopify + Radar al contador flat-fee LATAM)** en lugar del UX critique agent. Razones específicas:

- Score adversarial V2 8.8 (superior a UX Critique 7.15).
- No requiere precision 80%+ (es un producto de data pipeline, no judgment call).
- Mi warm list Enregla core tiene 5-8 contadores flat-fee direccionables pre-código.
- TTR 14-30 días (vs 45-60 días de UX Critique).
- Pricing más robusto (workspace + per-tienda + revenue-share).
- Competencia Siigo no es tan rápida como Figma/Vercel.

Ejecución alternativa mes 1-6:

- Mes 1: MVP Shopify→Siigo + Tiendanube→Siigo sync con 5 contadores pilot.
- Mes 2: Radar SRI integrado como segundo módulo del mismo dashboard.
- Mes 3: expansión a 15-25 contadores via grupos FB y partnerships.
- Mes 4-6: Tiendanube Argentina y MX como wedges LATAM adicionales.

Target mes 6: USD 6-12K MRR agregado con 20-40 contadores pagantes × 15-30 tiendas bajo gestión × USD 19/tienda + USD 79-149 workspace. Viable para runway del cliente sin depender de audience global.

#### A. Scenario planning cualitativo

- **Best case (10%)**: PH top-3 + Vercel featured en su newsletter + Figma partnership en mes 3. Mes 6: USD 18K MRR, 45 teams. Acquisition interest de Vercel USD 600-900K.
- **Base case (50%)**: PH top-15, signups lineales, precision 70% tolerable. Mes 6: USD 2-4K MRR, 20-30 teams con churn 18%. Sostenible-modesto. Considera pivote a Figma plugin mes 6. (Cerca de mi autopsia real.)
- **Downside (30%)**: PH top-40 + precision issues matan cohort 2-3. Mes 6: USD 800 MRR, 10-12 teams. Maintenance mode. Time-to-employment decision. (Mi realidad autopsiada.)
- **Catastrophic (10%)**: Figma lanza Dev Mode AI review en mes 2 + mi Claude vision cost spike a USD 28/seat + 40% churn mes 3. Mes 4: cerrar con USD 400 MRR. Refund 3 clientes. Pérdida neta USD 1,800.

---

## 4. Comparación cruzada y síntesis

### A. El candidato más resiliente al fracaso catastrófico

Entre los 3, el **#2 PDF Generation API (Paperplane)** es el MENOS PROBABLE de fracasar catastróficamente. Razones:

- **Downside floor más alto**: incluso en catastrophic scenario, genera USD 400+ MRR por 3+ meses (vs los otros que pueden quedar en USD 0 en 2-3 meses). Templates son asset vendible ex-post.
- **Stack técnico monetizable independientemente**: Chromium render + React-PDF componentes son skills premium en el mercado. Empleabilidad post-cierre es alta.
- **OSS library como soft landing**: `paperplane-react-pdf` OSS puede vivir post-cierre con community.
- **No depende de precision de AI judgment**: el producto funciona deterministically; falla por infra cost o competencia indie, no por ruido del modelo.
- **Failure modes son más predecibles y detectables tempranamente**: cost spike, competencia announce, HN flop son señales observables en semana 1-8.

El UX Critique Agent (#3) es el más frágil contra catastrophic:

- Depende de precision AI que es incontrolable fundamentally.
- Sensible a move de Figma/Vercel (probabilidad 40-50% en 12 meses).
- Failure mode "false positive" es súbito y devastador para reputation.

Proposal AI (#1) está en el medio:

- Downside alto por dependencia de audience global (que el cliente no tiene).
- Pero flat pricing como moat estratégico da 6-12 meses de defensa antes de que el AI sea commodity.
- Failure mode es gradual (churn, no catástrofe súbita).

**Ranking de resiliencia (más resiliente → menos resiliente):**
1. PDF API (Paperplane) — mejor downside floor, skills transferables, OSS hedge.
2. Proposal AI — gradual failure, MRR sostenible, warm connections vendibles.
3. UX Critique Agent — fragilidad por precision + competencia institucional.

### B. El riesgo específico que los 3 comparten

Los 3 candidatos sufren **el mismo riesgo estructural sistémico**: **dependencia de distribución dev/design Twitter + HN + Product Hunt + marketplaces (Anthropic, Vercel) como canal principal, en un cliente (Danilo) que no tiene audience global construida pre-existente.**

Esto no es una coincidencia. El shortlist V2 privilegió "global USD day 1" con distribución owned, y los 3 sobrevivientes comparten el mismo canal. Si el canal falla para uno, falla para los tres. El riesgo no está diversificado.

Evidencia concreta del patrón:

- Los 3 proyectan Product Hunt top-3-5 del día. Realidad estadística: 85% de launches caen top-15+ (histórico). Probabilidad conjunta de que los 3 lograran top-3: ~3-5%.
- Los 3 asumen HN/Twitter dev-design viral. Probabilidad de viral en cualquier launch: 10-15%. Para 3 launches: ~30-40% al menos uno viral, ~1% los 3 virales.
- Los 3 asumen cold outreach con 2-5% conversion. Founder sin red USA: realidad 0.5-1.5%.

**El riesgo agregado del portfolio Top 3 V2 es 60-75% de fracaso en los 3 simultáneamente** por colapso de canal compartido. Esto no aparece en scores individuales (cada uno 7.15-8.15) pero es devastador cuando se mira portfolio-level.

Segundo riesgo compartido: **los 3 son vitamins disfrazados de painkillers**. Proposal AI (scope creep es costo absorbido, no dolor agudo). PDF API (pain distribuido y con workarounds OSS). UX Critique (nice-to-have para teams con designer). Ninguno tiene el dolor "me multan si no lo uso" que caracteriza a Radar SRI (aunque ese tenga otros problemas).

Tercer riesgo compartido: **los 3 son copiables por indie competitors con más brand/audience en 8-16 semanas**. Bannerbear copia PDF API. PandaDoc copia Proposal AI. Vercel copia UX Critique. Los 3 tienen ventana temporal 6-12 meses, no 18-24.

### C. Mitigaciones concretas para los 3 failure modes más probables del #1 (Proposal AI)

**Mitigación para Modo 1 (Churn 30-60 días por vitamin):**

1. **Discovery calls semana 2-4**: 5 agency founders USA + 5 LATAM. No entrevistas hipotéticas; pago USD 50-100 por call para asegurar honestidad. Target: identificar el feature que 4 de 5 dicen "I'd pay for this alone".
2. **Launch con UN feature killer, no bundle**: si discovery muestra que "templates hermosos + AI draft" es el killer (y scope creep es secundario), lanzar con eso. Scope creep como v2 mes 3.
3. **Retention-instrumented desde día 1**: analytics de feature usage + email trigger cuando un cliente no genera proposal por 10 días + discovery call automatizada con cada churner. Churn <12% mes-2 como hard target.

**Mitigación para Modo 2 (PandaDoc/HoneyBook lanzan AI draft):**

1. **Flat pricing workspace como moat hard**: registrar como marca "Unlimited Seats for Agencies" desde día 1. Pricing transparent público. Nunca competir en per-seat.
2. **Brand "designer-built" con content**: 20 Twitter threads "designing a proposal" con ejemplos concretos. 3 YouTube videos "behind the scenes". Posicionar como marca, no feature set.
3. **Partnership con 3-5 agency-influencers LATAM-first**: Chris Do es caro; Luis Leyva (Centro de Diseño CDMX, 40K followers) es accesible. Jonathan Saravia (Guatemala). Carolina Reyes (Colombia). Revenue share 30%. Activate mes 2.
4. **Comunidad propia pre-launch**: Discord con 200 agency founders invitados. Community-driven roadmap. Switching cost emocional contra PandaDoc.

**Mitigación para Modo 3 (Sin audience el canal no levanta):**

1. **Audience build en paralelo Enregla**: 90 días pre-launch el cliente tweets en inglés 3x/semana sobre "designing software LATAM → USA". Target: 2,500 followers antes de código.
2. **LATAM-first launch como hedge**: lanzar en agencies LATAM (México, Argentina, Colombia) en paralelo con USA. Revenue USD pero warm intros accesibles. Target: 50% de primeros 20 clientes son LATAM.
3. **LinkedIn intensivo + video**: 1 video LinkedIn/día por 60 días pre-launch mostrando "building in public". LinkedIn USA para agency founders es mejor canal que Twitter para este segmento.
4. **Bureau of Digital partnership directo**: partnership mes 0 antes de construir. Pago USD 500 por listing en su newsletter + 1 speaking slot.

### D. El riesgo específico que los 3 comparten reformulado como "Señal Única de Fracaso"

**La señal temprana de fracaso que debería estar en cualquier plan V9:**

> **"Si en semanas 1-4 post-landing page, waitlist signups orgánicos no alcanzan 60+ personas (para Proposal AI, PDF API) o 40+ personas (para UX Critique, por TAM más nicho), la asunción de distribución owned es incorrecta y el producto va a fracasar por canal. Pivoteo inmediato a producto LATAM-anchor accesible desde warm list de Enregla core."**

Esta señal combina:
- Medible en tiempo real (signups/día).
- Threshold concreto (60/40).
- Decisión binaria (pivotear sí/no).
- Consecuencia clara (rotar a Combinación D o similar).

Es LA señal porque:
- Los 3 fracasan primariamente por distribución, no por producto.
- La señal aparece en semanas 1-4 (antes de que se gaste el 12 días Opus o runway significativo).
- Es accionable: pivotar a Combinación D toma 1-2 semanas; no mata runway.
- Es objetiva: no depende de interpretación del founder.

### E. Operator check específico para Danilo (UX/UI designer ecuatoriano solista)

#### E.1. Fortalezas que mitigan cuáles riesgos

- **Taste visual/design 10/10**: mitiga parcialmente Modo 3 de PDF API (template gallery stale) y Modo 1 de Proposal AI (templates feos). Puede producir templates que otros devs no pueden.
- **Experiencia Enregla core**: mitiga fuertemente el riesgo de canal en productos LATAM. Warm list de 50-200 PyMEs EC accesible.
- **12 días Claude Code Opus ilimitado**: mitiga feasibility técnica para los 3. Factor diferenciador vs competidores indie.
- **Perfil UX empath**: mitiga parcialmente Modo 1 (churn por vitamin) porque puede iterar UX rápidamente basado en feedback.
- **Ecosistema LATAM**: mitiga Modo 3 (sin audience global) si pivotea a LATAM-anchor.

#### E.2. Debilidades potenciales que amplifican cuáles riesgos

- **Sin audience global construida pre-existente**: amplifica severamente Modo 3 de los 3 candidatos. Factor #1 de riesgo portfolio-level.
- **No vendedor nativo**: amplifica Modo 5 de Proposal AI (burnout por sales-heavy workload). Designer-founder con 40h/semana de sales calls se quema rápido.
- **Inglés no nativo**: amplifica Modo 3 en cold outreach USA/EU (cultural fit, copy quality, call fluency). Mitigación: Loom videos pre-grabados en vez de live calls en inglés para early stage.
- **Solista sin co-founder/red técnica backup**: amplifica Modo 5 de burnout en los 3. Sin partner para soporte 24h + bugs críticos.
- **Contexto emocional LATAM**: alquiler USD 450-700, vida USD 800-1,200, burn rate real USD 1,500-2,000/mes. Runway 6 meses = USD 9-12K. Mitiga algunos riesgos vs founder SF con burn USD 8K (mejor resiliencia por bajo costo) pero amplifica otros (menos error margin en MRR threshold).
- **Perfil introvertido probable** (asunción de UX designer solista 12 años): amplifica Modo 5. Ejecutar un launch de 60 días de cold outreach + demos + Slack support es agotador para introvertido.
- **Tolerancia a riesgo pro-modesta**: amplifica Modo 1 y 2 (tendencia a no ajustar pricing agresivamente, no matar features underused, no pivotear rápido).
- **Familia/dependientes desconocidos**: si tiene hijos, runway emocional <3-4 meses para tolerar 0 MRR. Amplifica todos los modos.

#### E.3. Recomendaciones ejecutivas basadas en operator check

1. **Antes de elegir cualquier candidato, Danilo debe responder explícitamente**: ¿cuántos followers Twitter USA-engaged tengo HOY? Si <1,500, audience global es asunción falsa.
2. **Si audience <1,500**: elegir producto LATAM-anchor (Combinación D, Compliance 360, Enregla Farma) y construir audience global como side-project 6-12 meses en paralelo.
3. **Si introvertido**: elegir producto con low-touch sales + high-quality docs en vez de high-touch sales + SDR calls. PDF API > Proposal AI por este criterio.
4. **Si runway <4 meses reales**: NINGÚN candidato SaaS puro funciona. Consultoría productizada primero.
5. **Kill-switch personal crítico**: semana 4, auto-revisión honesta: ¿estoy durmiendo bien? ¿estoy hablando bien con mi pareja? ¿disfruto el trabajo? Si cualquiera es "no", pausar 3 días y revisar estructura.

---

## 5. Las 3 recomendaciones transversales

### 5.1. El candidato más resiliente al fracaso (no el más optimista)

**PDF Generation API (Paperplane)** es el más resiliente al fracaso catastrófico, no porque tenga el mejor upside sino porque:

1. **Downside floor más alto**: el producto funciona deterministically. En el peor caso, sigue generando PDFs funcionales y mantiene MRR modesto.
2. **Skills técnicos 100% transferables**: Chromium serverless, React-PDF, billing Stripe metered = empleabilidad inmediata post-cierre.
3. **OSS library como legacy asset**: `paperplane-react-pdf` OSS puede vivir post-cierre con community mantenimiento.
4. **Templates como revenue stream independiente**: venderlos como one-time pack Gumroad genera USD 2-8K residual.
5. **Failure modes son predecibles en semana 1-8** (HN flop, cost spike, competencia indie announce). Decisión de cerrar es temprana y clara.

**El caveat**: PDF API NO es el candidato con mejor upside. Proposal AI tiene upside mayor (USD 1.25M ARR agresivo vs USD 720K). Pero upside expected value × probabilidad de éxito es comparable, y downside floor de PDF API es significativamente mejor.

### 5.2. Los 3 kill-switches más importantes para cualquier candidato

**KS-Distribución (aplica a los 3):**

> "Si waitlist signups orgánicos en semanas 1-4 post-landing < 60 (o <40 para TAM nicho UX Critique), audience asumption falló; pivoteo inmediato a Combinación D o Compliance 360 antes de gastar >3 días de código serio."

**KS-Retención (aplica a los 3):**

> "Si cohort mes-2 churn > 18% (medido con Stripe cancellations + Usage Drop > 70% of usage), freeze cold outreach, 100% del tiempo en discovery calls con churners por 2 semanas. Si no encuentro fix estructural en 21 días, acepto que el producto tiene problema fundamental y pivoteo o cierro."

**KS-Runway personal (aplica a los 3):**

> "Si al final del mes 3 el MRR no cubre >50% de mi burn rate real (USD 1,500-2,000), acepto que el negocio no se hace solista y (a) busco co-founder, (b) acepto consultoría paralela 50% del tiempo, o (c) cierro y vuelvo a empleo remoto. Decisión binaria, no procrastinable."

### 5.3. La señal temprana de fracaso que debería estar en cualquier plan V9

**"Semana 4: 60 signups orgánicos mínimos en waitlist. Si menos, distribution assumption failed, pivote inmediato a LATAM-anchor."**

Esta es LA señal porque:
- Captura el riesgo portfolio-level compartido (distribución).
- Es medible en tiempo real.
- Es binaria (pivotar sí/no).
- Aparece antes de gastar runway significativo.
- Es independiente del candidato específico (aplica a los 3).
- Mantiene opciones abiertas (Combinación D, Compliance 360, Enregla Farma disponibles como pivote).

Segunda señal importante (cost-side):

**"Semana 8: cost estructura por cliente > 25% del pricing del tier entry. Si sí, infra cost assumption failed, ajuste de pricing o feature gating en 14 días."**

Tercera señal (retention-side):

**"Mes 2: feature usage analytics muestra que <50% de clientes activos usan la feature diferenciadora. Si sí, product-market mismatch; discovery immediate + ajuste o pivote en 21 días."**

---

## 6. Conclusión del pre-mortem

Los 3 candidatos Top V2 son productos técnicamente ejecutables por Danilo en 12 días de Claude Code, con market demand validado adversarialmente en Iter 19. Pero los 3 comparten el mismo riesgo estructural — dependencia de distribución owned en canales donde Danilo no tiene audience pre-existente — que NO aparece en scores individuales y es portfolio-devastating.

El pre-mortem sugiere una lección que V2 no capturó: **el Top 3 V2 tiene alto sesgo al "producto que un Claude Code researcher adversarial valora" y bajo sesgo al "producto que un UX designer ecuatoriano solista SIN audience puede ejecutar exitosamente"**. La pregunta de audience (que Iter 19 marcó como "crítica") es decisiva hasta el punto de invalidar el ranking si la respuesta es "no tengo audience".

**Recomendación final para Vuelta 9:**

1. Pre-requisito obligatorio: Danilo responde honestamente "¿tengo 1,500+ Twitter followers engaged USA/EU?". Si no, el Top 3 V2 no aplica.
2. Si no tiene audience: ranking se reordena a Combinación D (LATAM-anchor) como #1, Compliance 360 como #2, PDF API como #3 (porque es el único del Top V2 con downside floor aceptable sin audience global).
3. Si tiene audience: proceder con Top 3 V2 pero implementar los 3 kill-switches como hard-coded decisions, no como "guidelines".
4. Independiente de audience: construir TODOS los candidatos con la señal "60 signups en 4 semanas o pivote" hard-wired.

Los kill-switches y señales tempranas son más importantes que el candidato específico. Un founder con kill-switches correctos pivota hacia éxito; un founder sin kill-switches persiste hacia cierre. Esta es la lección meta del pre-mortem.

---

**Fin V8 Pre-Mortems.**

**Word count estimado: ~7,900 palabras.**

**Próxima acción:** V9 debe tomar la respuesta del cliente a las dos preguntas críticas (audience global sí/no + runway real) Y los kill-switches definidos aquí, y producir plan ejecutable con decisiones pre-comprometidas.
