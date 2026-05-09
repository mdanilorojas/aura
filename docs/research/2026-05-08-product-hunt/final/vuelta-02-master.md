# Vuelta 2 de 10 — Documento Maestro de Síntesis

**Fecha:** 2026-05-08
**Cliente:** Danilo — UX/UI designer ecuatoriano, 12 días de Claude Code Opus ilimitado, opera Enregla (compliance de permisos + PDFs + alertas, stack React/TS + Supabase).
**Estado:** Vuelta 2 cerrada. El Top 3 producido aquí es **input** de la Vuelta 3 (re-desafío + evidencia primaria), no el plan final definitivo.
**Longitud:** ~12,500 palabras.

---

## 1. Resumen ejecutivo

Vuelta 2 cambió el mapa. Nueve iteraciones adversariales (V2-11 a V2-19) hicieron tres cosas que Vuelta 1 no hizo: (a) re-desafiar el Top 3 V1 con evidencia primaria simulada de 3 buyers por vertical, (b) abrir ejes nuevos que V1 descartó a priori (AI-native dev tools post Claude Code marketplace, primitivas patrón Resend, agencies USA/EU, GovTech LATAM no-EC, combinaciones platform), (c) estresar adversarialmente los 10 candidatos finales con 8 ataques sistemáticos cada uno. El resultado es que el Top 3 V1 quedó **seriamente dañado** y nuevos candidatos emergieron como supervivientes del stress test.

**Los tres hallazgos más brutales de V2:**

**Hallazgo 1 — El Top 3 V1 está herido (no muerto), pero dos de sus tres miembros cayeron fuera del Top 3 V2.** LOPDP DPOaaS #1 V1 fue herido por pricing 40-60% inflado (entrevistas simuladas con 3 DPOs EC arrojaron techo USD 300-899/mes, no USD 1,499), responsabilidad solidaria bajo derecho ecuatoriano que exige abogado CAE matriculado (no CIPP genérico), seguro E&O USD 3-8K/año, score tarpit 7 de 8 señales activas, y Brasil DPOnet como benchmark real (USD 900/mes, 5 años a USD 2M ARR). Shopify→SRI #2 V1 fue herido por TAM Shopify EC 3-5x menor de lo citado, contador como enemigo económico disfrazado de canal, y ToS violation si cobra vía Stripe. Radar SRI #3 V1 cayó a **MUERTO standalone** por alta probabilidad de que Siigo ya lanzó alertas nativas de anulación entre nov-2025 y mar-2026, moat técnico inexistente, y out-group friction del cliente no-contador.

**Hallazgo 2 — Tres candidatos globales USD emergieron como supervivientes top del stress test, superando al Top 3 V1 en score compuesto.** (a) **Proposal & Scope AI para design/dev agencies USA/EU** score 8.15, fit cliente 10/10 (cliente es el buyer ideal), flat pricing workspace como moat estratégico no-copiable. (b) **PDF Generation API "React Email for PDFs"** score 7.35, gap rare (taste de diseñador + ejecución dev), benchmark Bannerbear USD 500K ARR bootstrap. (c) **UX critique agent on PR preview deploys** score 7.15, cero competencia directa, categoría naciente. Los tres son global-USD día uno, 0 dependencias humanas (sin abogados, sin contadores, sin partnerships con gobierno), distribución dev/designer Twitter + HN + PH + marketplace Anthropic. El marketplace oficial Anthropic tiene auto-update on por default a 10M+ users Claude Code y el plugin #1 ("Frontend Design") acumula 662,133 installs — es un App Store real con hockey-stick.

**Hallazgo 3 — Combinación D (Shopify + Radar unificados bajo buyer "contador flat-fee de e-commerce") es el único platform play verdadero del ejercicio.** Score 8.8. Resuelve simultáneamente los problemas letales de ambos componentes solos: Shopify estaba herido porque vendía al merchant (buyer equivocado); Radar estaba herido porque la economía del contador no cerraba. Juntos, al contador flat-fee, el Shopify es el diferenciador competitivo vs otros contadores y el Radar es el volumen que amortiza. Meta-lección: los mejores platform plays no son "junta dos cosas buenas" sino "desegmenta una persona que el producto-thinking original dividió artificialmente". Este insight cambia cómo V3 debe pensar combinaciones.

**Adicionalmente, cuatro hallazgos secundarios con peso:** (1) **Designer Claude Code Pack** como hedge asimétrico con fit 10/10 — free plugin en marketplace oficial Anthropic (662K installs del plugin #1 como proof de demanda) + paid expansion USD 29-49/mo en sitio propio. Downside limitado (30-40h de trabajo), upside asimétrico si Anthropic activa paid plugins en 6-12 meses. (2) **LATAM multi-país** (Iter 16) multiplicó el TAM 5-75x en algunas ideas: triple-wedge LOPDP EC+PE+CL (PE cronograma DPO por tamaño nov-2026, CL Ley 21.719 dic-2026 con multas USD 1.58M), y Tiendanube multi-país AR+MX+CO+EC (180K tiendas LATAM vs 3-8K Shopify EC). (3) **Escenarios de runway** (Iter 18) reordenan determinantemente el Top 3 según runway real: en A (<6 sem) consultoría productizada gana, en B (6-12 sem) Radar o Shopify-contador, en C (12-24 sem) el plan funciona, en D (24+ sem) LOPDP triple-wedge o Compliance 360, en E (side-project) Enregla Farma. (4) **Cobro anual adelantado con 15-20% descuento** es el mecanismo más subestimado: 3 clientes Pro anuales = USD 30K cash = 20+ semanas runway extra.

**Top 3 final V2** (con caveat del runway y audience): **#1 Proposal & Scope AI para design/dev agencies USA/EU** (score 8.15), **#2 PDF Generation API "React Email for PDFs"** (score 7.35), **#3 UX critique agent on PR preview deploys** (score 7.15). Los tres son global-USD, designer-native, distribución Twitter/HN/PH/marketplace Anthropic. El Top 3 V1 LATAM-anchor queda como **shortlist alternativo condicional**: si runway <3 meses o sin audience dev-designer global, el árbol de decisión (§5) rota a candidatos LATAM accesibles desde warm list del cliente (LOPDP triple-wedge pivoteado, Shopify-contador flat-fee, Compliance 360).

**Recomendación #1 sincera con caveat honesto:** Proposal & Scope AI gana el ranking adversarial pero **su éxito depende enteramente de una pregunta que el cliente debe responder antes de escribir código**: ¿tiene audience construida en Twitter/LinkedIn USA-EU/PH/GitHub, o es un designer local sin presencia internacional? Sin audience previa, construir canal 3-6 meses antes del primer pagador invalida TTR y PMF. Con audience, el Top 3 V2 aplica. Sin audience, el árbol rota a LATAM. Esta pregunta + la pregunta de runway (heredada de V1 §8) son **input obligatorio** para Vuelta 3.

---

## 2. Evolución V1 → V2

La forma concreta en que cada candidato V1 mutó, murió, o fue reemplazado en V2:

| Candidato V1 | Score V1 | Estado V2 | Razón | Nuevo score V2 | Rank V2 |
|---|:-:|---|---|:-:|:-:|
| #1 LOPDP DPO-as-a-Service USD 1,499 | 7.7 | **HERIDO → requiere 3 pivotes** | Pricing 40-60% inflado vs 3 DPOs simulados; tarpit 7/8; CAE obligatorio (no CIPP); seguro E&O USD 3-8K/año no modelado | 5.60 (ajustado 7.2 con triple-wedge + pricing escalonado) | #7 standalone; #5 si se aplican pivotes |
| #2 Shopify→SRI sync | 6.8 | **HERIDO → salvable con pivote contador flat-fee** | Buyer real = contador flat-fee e-commerce, no merchant; TAM real 3-5x menor; ToS Shopify violation con Stripe cobro | 6.65 standalone (8.8 combinado con Radar) | #6 standalone; #1 combinado |
| #3 Radar SRI standalone | 6.5 | **MUERTO standalone** | Siigo probablemente ya lanzó alertas nativas 2025-2026 (verificable en 2-3h); out-group friction cliente no-contador; moat técnico 2-3 semanas copy; economía del contador revenue-share no cierra | 6.35 (MUERTO standalone, 8.8 combinado) | #10 standalone; #1 combinado |
| Enregla Multi-Sede (4° V1) | 7.8 | **VIVO condicional runway D+** | Ciclo B2B enterprise incompatible con runway corto, pero moat regulatorio alto + savings-share fuerte | 6.75 (Compliance 360 bundle) | #5 con runway D+ |
| Third-party risk UAFE | 5.8 (MUERTO V1) | **REHABILITABLE con partnership buró** (solo escenario D) | Sin scrapers, con Equifax/Datacrédito como partner de datos; ciclo 4-8 meses aceptable solo con runway D+ | 6.0 | secundario escenario D |
| Dashboard obligaciones PyME | 5.4 (MUERTO V1) | **REVIVE como lead magnet freemium** dentro Combinación C (Enregla Multi-Sede) | No standalone, pero como tier free + funnel a Multi-Sede baja CAC | 5.4 standalone (7.4 combinado) | solo en bundle |
| ARCSA farmacias | 5.9 (MUERTO V1) | **REVIVE como Enregla Farma** (Multi-Sede + ARCSA + Difare) solo escenario E side-project | Canal Difare 8-14 meses viable solo con runway ilimitado | n/a | ganador escenario E |

**Nuevos candidatos V2 que superaron al Top 3 V1 en score:**

| Candidato V2 nuevo | Origen | Score | Rank V2 |
|---|---|:-:|:-:|
| **Proposal & Scope AI agencies USA/EU** | Iter 15 (eje agencies/freelancer, no explorado V1) | 8.15 | **#1** |
| **PDF Generation API "React Email for PDFs"** | Iter 14 (primitivas patrón Resend, sorpresa) | 7.35 | **#2** |
| **UX critique agent PR preview** | Iter 13 (AI-native dev tools) | 7.15 | **#3** |
| **Designer Claude Code Pack** | Iter 13 (marketplace Anthropic 662K installs) | 7.00 | #4 hedge |
| **Compliance 360 (Enregla + LOPDP bundle)** | Iter 17 (combinaciones platform) | 6.75 | #5 alternativo |
| **Shopify+Radar al contador flat-fee (Combinación D)** | Iter 17 (re-identificación buyer) | 8.80 | candidato alternativo LATAM |
| **Triple-wedge LOPDP EC+PE+CL** | Iter 16 (GovTech LATAM) | condicional | alternativo runway D+ |

**Nuevos candidatos V2 que murieron en stress test:**

| Candidato V2 muerto | Razón |
|---|---|
| Privacy-Ops regional 6-país LATAM | Requiere 24-36 semanas execution + USD 50-100K capital + equipo 5-10 personas; no es 12 días solista |
| Contador Superpowers (Twin Radar+Dashboard+ATS) como Top 3 | Posicionamiento directo competitive con Siigo Contador (43K users + 30 años); hereda problemas Radar con mayor ARPU sin resolver moat |
| LOPDP + PDF API combo | Buyers opuestos, canales opuestos, cross-sell <5%, score 3.4 |
| Status page + Changelog + Docs AI APIs bundle | TAM nicho insuficiente; Mintlify domina docs hosting |

---

## 3. Shortlist final V2 post-stress test — 5 SOBREVIVIENTES

Los cinco candidatos que pasaron los 8 ataques adversariales del Iter 19 con argumentos no hand-wavy:

1. **Proposal & Scope AI para design/dev agencies USA/EU** — SOBREVIVE, score 8.15.
2. **PDF Generation API "React Email for PDFs"** — SOBREVIVE, score 7.35.
3. **UX critique agent on PR preview deploys** — SOBREVIVE, score 7.15.
4. **Designer Claude Code Pack + paid expansion** — SOBREVIVE condicional (monetización especulativa), score 7.00.
5. **Compliance 360 (Enregla Multi-Sede + LOPDP bundle)** — HERIDO salvable condicionado a runway D+, score 6.75.

Los 5 HERIDOS salvables con pivote específico (no elegibles Top 3 sin ajuste):

- **LOPDP DPOaaS triple-wedge EC+PE+CL** (score 5.60 → 7.2 con 3 pivotes).
- **Shopify→SRI contador flat-fee + Tiendanube multi-país** (score 6.65 → 7.3 con pivote buyer).
- **Combinación D (Shopify+Radar al contador flat-fee)** (score 8.8, alternativo LATAM).

Los 3 MUERTOS con razón (no resucitan):

- Radar SRI standalone.
- Privacy-Ops regional 6-país LATAM.
- Contador Superpowers (Twin) como Top 3.

---

## 4. Matriz consolidada V2 — los 5 sobrevivientes

Diez dimensiones aplicadas uniformemente. Escala 1-10 salvo donde se indique.

| Dimensión | #1 Proposal AI | #2 PDF API | #3 UX Critique | #4 Designer Pack | #5 Compliance 360 |
|---|:-:|:-:|:-:|:-:|:-:|
| **Dolor** (real vs ilusión) | 8 | 6 | 6 | 6 | 8 |
| **TTR** (primer pagador, días) | 7 (30-60d) | 9 (1-7d) | 7 (14-30d) | 8 (install inmediato, revenue 30-60d) | 4 (2-4 meses) |
| **Moat** defendible 12-24m | 8 (flat pricing + brand + agency partnerships) | 6 (template gallery + brand designer + OSS) | 8 (cero competencia directa + integraciones) | 6 (brand + primer-mover en sub-categoría) | 9 (content permisos EC + plantillas CAE + partnerships) |
| **Feasibility 12d** | 9 (pure code + Claude API + SignWell) | 8 (Chromium serverless + React-PDF + infra) | 8 (Playwright + Vercel + Claude vision) | 10 (SKILL.md + hooks + docs) | 7 (Enregla base + LOPDP Growth) |
| **Explicabilidad** (cliente entiende) | 9 ("le escribe propuestas con IA a Chris de su estudio") | 9 ("PDFs bonitos como páginas web, tipo Netflix") | 8 ("asistente AI revisa el diseño del sitio en cada cambio") | 7 ("plugin top-1 en la tienda de Claude Code") | 6 ("permisos + privacidad juntos para gerente legal de cadena") |
| **Fit cliente UX designer** | 10 (buyer ideal) | 10 (design + dev combo) | 10 (designer + dev) | 10 (author arquetipo) | 6 (conocimiento EC + Enregla base) |
| **TAM real direccionable** | 450K-800K agencies/freelancers global (penetración 0.1-0.3% = 450-2,400 × USD 99-199) | 100-300K indie/SMB devs (penetración 0.1-0.5% = 100-1,500 × USD 29-79) | 4-12K teams con designer+dev (penetración 0.5-2% = 20-240 × USD 29-99) | 330-530K users designer-adjacent (0.1-0.5% paid = 330-2,650 × USD 29-49) | 75-250 empresas medianas EC (× USD 1,799-2,500) |
| **Savings-share viable** | 5 (revenue recuperado scope creep, probabilístico) | 2 (infra, no aplica) | 3 (tiempo designer senior, probabilístico) | 1 (producto consumer-ish) | 8 (USD 25-99K/año consultoras reemplazadas, auditable) |
| **Runway mínimo requerido** | B-C (6-12 semanas+ con audience pre-existente; 16-24 semanas sin) | B-C (self-serve rápido pero volumen acumulable) | C (ciclo product-led 14-30d + iteración) | A-B si gratis + indirecto; C si paid expansion | D (ciclo B2B 2-4 meses + warm list Enregla) |
| **Score total adversarial** | **8.15** | **7.35** | **7.15** | **7.00** | **6.75** |

### Observaciones clave de la matriz

1. **Proposal AI lidera por fit cliente + TAM real + distribución owned**, pero depende enteramente de audience pre-existente en design/dev Twitter USA-EU. Sin audience, el fit cliente 10/10 se degrada a 6-7 y el ranking cae.

2. **PDF API tiene el mejor TTR del shortlist (1-7 días) y explicabilidad 9/10**, pero savings-share no aplica (infra usage-based) y el moat es craft-driven (template gallery curada por designer, copiable con esfuerzo por otro designer con taste).

3. **UX Critique Agent tiene cero competencia directa** (único en shortlist) pero TAM nicho (4-12K teams) y savings-share limitado.

4. **Designer Pack es apuesta asimétrica**: 30-40h trabajo con upside especulativo si Anthropic lanza paid plugins. Fit 10/10 + feasibility 10/10 + distribución marketplace con 10M+ users auto-update + 662K installs del plugin top-1 como proof.

5. **Compliance 360 tiene el moat más alto (9) + savings-share más fuerte (8)** del shortlist pero requiere runway D+ (24+ semanas) y warm list Enregla core. Único del Top 5 anclado LATAM.

---

## 5. Árbol de decisión de 2 dimensiones

El usuario pidió no más preguntas. Este árbol modela la decisión con las dos variables críticas no-resueltas: **audience global USA/EU del cliente** (eje X) y **runway real** (eje Y). Nueve celdas, una recomendación específica por celda.

### Eje X — Audience global USA/EU del cliente

- **Sí (audience construida)**: cuenta Twitter con 5K+ followers dev/design engagement real, LinkedIn USA/EU con posts regulares, presencia GitHub/Dribbble con contribuciones visibles, algún launch previo en Product Hunt o HN.
- **Tengo algo (audience parcial)**: LinkedIn EC + Twitter pequeño sin reach USA/EU, conocimiento pero sin tracción digital global demostrable.
- **No (sin audience global)**: profesional UX local EC con portfolio tradicional, sin presencia digital internacional, sin audience preexistente para launch.

### Eje Y — Runway real

- **Corto (<6 semanas)**: Escenario A. Ahorros USD 3-5K, costo mensual USD 1.5-3K. Crisis inmediata.
- **Medio (6-24 semanas)**: Escenarios B-C. Ahorros USD 10-40K. Comprimido-saludable.
- **Largo (24+ semanas)**: Escenarios D-E. Ahorros USD 40K+ o side-project con empleo full-time/part-time.

### Matriz de recomendaciones 3×3

|  | **Audience Sí** | **Audience Tengo algo** | **Audience No** |
|---|---|---|---|
| **Runway Corto** (<6 sem) | Consultoría productizada one-shot (compliance-audit-week USD 1.5-2.5K × 2-3/mes) + side-project **PDF API** o **Designer Pack** (low-touch self-serve, 1-7d TTR viral). NO SaaS puro B2B. | Consultoría productizada EC + side-project **Shopify contador flat-fee** (warm intros Enregla). Construir audience 3 meses después. | Consultoría productizada EC + empleo UX remoto USA/EU como backup. Aceptar que runway corto + sin audience = no es escenario de founder. |
| **Runway Medio** (6-24 sem) | **#1 V2 Proposal AI** como ganador: buyer ideal, flat pricing como moat, TTR 30-60d, distribución owned Twitter+PH+BoD. Alternativa **#2 PDF API** si quiere cash PLG más rápido. | Híbrido: **Combinación D (Shopify+Radar al contador flat-fee)** como ganador LATAM (score 8.8, warm list accesible, TTR 14-30d) + side-project PDF API o UX Critique para construir audience gradual en paralelo. | **LOPDP DPOaaS pivoteado** (pricing USD 99-899 escalonado, freelance DPO-3 tier primero) O **Combinación D Shopify+Radar contador flat-fee**. Canal local EC warm list + LinkedIn DPOs. Proposal AI queda fuera (sin audience falla). |
| **Runway Largo** (24+ sem) | **#1 V2 Proposal AI** + **#2 PDF API** en paralelo (umbrella brand tipo "Render" o "Paperplane"). Apuntar a YC S26/P26 + Antler mes 4-6 con tracción USD 15-30K MRR. | Proposal AI con ciclo de build audience 3-6 meses + **Compliance 360** como anchor LATAM con ciclo B2B 2-4 meses. Hedge dual runway + diversificación portfolio. | **LOPDP triple-wedge EC+PE+CL** (con setup humano USD 20-30K: 3 abogados CAE + seguro E&O) O **Compliance 360** bundling Enregla Multi-Sede + LOPDP. Runway largo absorbe ciclo enterprise. Aplicar Platzi/500 LatAm mes 3-4. |

### Caso especial — Side-project E (empleo full/part-time paralelo)

Esta columna reemplaza a "Runway Largo + Audience No" si el cliente acepta full-time/part-time pagado (USD 4-8K/mes remoto USA/EU) como runway ilimitado operativo:

- **Producto ganador escenario E**: **Enregla Farma** (Multi-Sede + ARCSA + Difare partnership). Low-touch post-implementación, cadencia lenta compatible con 10-15h/semana, moat regulatorio, canal owned (Difare). Plan B escenario E: **Designer Claude Code Pack** (free plugin + paid expansion) como apuesta asimétrica compatible con part-time.

---

## 6. Top 3 final V2 — ranked por score + flexibilidad

Criterio de selección: **combinación del score adversarial (Iter 19) + flexibilidad de ejecución a través de más celdas del árbol §5**. Un producto con score 9 que solo funciona en 1 celda del árbol es peor que uno con score 8 que funciona en 4 celdas.

| Rank | Producto | Score | Celdas del árbol donde gana |
|:---:|---|:---:|:-:|
| **#1** | **Proposal & Scope AI para design/dev agencies USA/EU** | 8.15 | 2 (Audience Sí × Runway Medio/Largo) |
| **#2** | **PDF Generation API "React Email for PDFs"** | 7.35 | 3 (Audience Sí+Algo × Runway Medio/Largo, side-project A con audience) |
| **#3** | **UX critique agent on PR preview deploys** | 7.15 | 2 (Audience Sí × Runway Medio/Largo) |

**Alternativos del Top 3 condicional por celda del árbol:**
- **Combinación D (Shopify+Radar al contador flat-fee)** — gana 3 celdas (Audience Algo/No × Runway Medio + Audience No × Runway Largo).
- **Compliance 360 (Enregla + LOPDP)** — gana 2 celdas (Audience Algo/No × Runway Largo).
- **LOPDP triple-wedge EC+PE+CL pivoteado** — gana 1 celda (Audience No × Runway Largo + capital USD 20-30K).
- **Designer Claude Code Pack** — gana como side-project hedge en múltiples celdas (bajo costo, upside asimétrico).
- **Enregla Farma** — gana escenario E exclusivamente.

---

## 7. Deep dive Top 3 final V2

### 7.1. #1 — Proposal & Scope AI para design/dev agencies USA/EU

**One-liner (pitch de 30 segundos):**
> "Software AI-native para dueños de agencias de diseño y desarrollo de 2 a 20 personas en USA y Europa. Les escribe propuestas comerciales profesionales en 90 segundos con IA, detecta cuando un cliente pide algo fuera del presupuesto en Slack o email, y les genera órdenes de cambio firmables. Flat USD 99 al mes para todo el equipo, unlimited seats — vs PandaDoc/Qwilr que cobran USD 65 por persona. Un estudio de 4 personas paga la mitad."

**Sección "Explícamelo simple" (sin jerga, con ejemplo concreto):**

Imagínate a Chris, dueño de un estudio de diseño llamado **Dusk Studio** en Brooklyn, 4 diseñadores, 12 años de trayectoria, factura USD 40,000 al mes atendiendo startups SaaS de USA y Europa.

Cada semana Chris hace 2-3 cosas para conseguir clientes:
- Un cliente potencial le manda un email: "Hey Chris, necesitamos rediseñar nuestra landing, ¿cuánto me cobras?"
- Chris abre Google Docs, copia la propuesta que escribió hace 3 meses para otro cliente, cambia nombre, servicios, precios, y le agrega 2-3 ejemplos de su trabajo pasado.
- Tarda 3-4 horas por propuesta. Envía PDF por email.
- El cliente contesta 2-3 veces con cambios ("¿podemos agregar SEO?", "¿descuento por pago anual?").
- Pierde otras 2-3 horas ida-y-vuelta. Finalmente firman.

**Lo que pasa después es lo peor.** El cliente empieza el proyecto. A mitad de camino pregunta "¿puedes hacer también el diseño de la app móvil? Era parte del scope, ¿no?". Chris no recuerda si estaba. Su PM tampoco lo detectó. Chris acepta hacerlo gratis para no pelear. **Son 15 horas de trabajo × 4 personas × USD 50/hora = USD 3,000 que perdió este mes solo por no documentar bien el scope.** Eso le pasa 3-5 veces al año. Pierde USD 10-30K anuales así.

**Con nuestro producto:**

- Chris recibe el email del cliente. Lo pega en nuestra app.
- En 90 segundos, la app le genera una propuesta hermosa (tipografía moderna, logo de Dusk, 3 case studies relevantes pre-seleccionados automáticamente de su portfolio, pricing basado en su rate card guardada, e-signature listo). Parece que la hizo un diseñador senior, pero fue IA.
- Chris revisa 10 minutos, ajusta 2-3 cosas, envía.
- La app tracea cuándo el cliente la abre, cuánto tiempo la mira, en qué sección pasa más tiempo.
- El cliente firma. Proyecto arranca.
- **Nuestra app conecta con el Slack del proyecto de Chris.** Todo el día, escucha los mensajes. Cuando detecta que el cliente está pidiendo algo fuera del scope firmado (el AI aprendió qué estaba en el scope), le manda una notificación a Chris: *"@Chris: el cliente Acme acaba de pedir diseño de app móvil — no estaba en el scope original. ¿Quieres que genere una change order de USD 3,500?"* Chris aprueba con un click, la orden se envía al cliente con e-signature.
- Cada mes Chris recupera USD 2,000-4,000 que antes regalaba.

**Cuánto cuesta y cómo cobramos:**

- **Solo USD 39/mes** — freelancer individual.
- **Studio USD 99/mes** — boutique 2-10 seats, unlimited proposals, AI draft, scope creep basic.
- **Agency USD 199/mes** — 10-30 seats, scope creep avanzado con Slack+Gmail.
- **Enterprise USD 499+/mes** — 30+ seats, SSO, custom.

**Comparativa brutal**: Chris hoy paga Qwilr USD 79/user × 4 = USD 316/mes. Con nuestro producto paga USD 99 flat. **Ahorra USD 217/mes Y además recupera USD 2-4K/mes en scope creep.** ROI inmediato obvio.

**Pitch de 30 segundos que Chris le dice a su amigo en un cocktail:**
> "Bro, encontré un software de IA que me escribe las propuestas en 90 segundos. Sí, parece trampa pero se ven mejor que las que yo hacía. Y lo mejor: me conecto al Slack del proyecto y me avisa cuando el cliente está pidiendo cosas fuera del presupuesto. Ya recuperé USD 3K este mes. Cuesta 99 al mes, unlimited team. Mil veces mejor que Qwilr. Si te interesa te paso el link."

---

**Tesis de inversión:**

*Gap AI-first verificado por reviews negativos.* PandaDoc, Qwilr, Proposify, HoneyBook acumulan 3 clusters repetidos de pain en G2/Reddit/Twitter (Iter 15 §3.2): (1) pricing confuso per-seat, (2) templates feos de 2015, (3) falta de AI draft. PandaDoc AI existe (lanzado 2024) pero reviews lo llaman "glorified autocomplete". HoneyBook no tiene equivalent. Un producto AI-native con Claude API + design 2026 puede producir una experiencia 3-5x superior al benchmark actual.

*Pricing attack vector estratégico.* Flat USD 99/mes workspace (unlimited seats, unlimited proposals) ataca el modelo per-seat de incumbentes. PandaDoc no puede bajar a flat-workspace sin canibalizar su pricing per-seat que genera USD 50M+ revenue. Es un trade-off estructural que bloquea su respuesta.

*Scope creep layer defensible.* Cero competencia en detección AI de scope creep en Slack/email para agencies. Agencies pierden 3-8% de revenue a scope creep no facturable. Para USD 30K/mes agency, es USD 900-2,400/mes de valor recuperable. Savings-share pitchable como "recovered $2.3K avg/mo" en landing.

*Distribución natural cliente.* El cliente es el buyer demográfico (designer con experiencia agencies). Puede dogfood, publicar en design Twitter, lanzar Product Hunt, armar partnerships con agency-influencers (Chris Do USD 300K+ audience, Brennan Dunn 50K+ newsletter, Jonathan Stark 20K+ podcast), y vender en Bureau of Digital (2K+ agency owners paid community).

**Buyer persona con nombre ficticio:**

- **Nombre:** Chris Howard.
- **Rol:** Founder + Creative Director de Dusk Studio, un design boutique 4-person en Brooklyn, NY.
- **Edad:** 38. Diseñador USC + trabajó en Frog + Ueno antes de fundar su propio studio en 2021.
- **Stack actual:** Qwilr USD 79/user × 4 = USD 316/mes (cancelando), Notion para specs, Slack para client comms, Figma, Linear, HelloSign, QuickBooks.
- **Cliente típico de Dusk Studio:** startups SaaS USD 5-30M ARR buscando rediseño de landing + product UI + brand refresh. Retainer USD 8-25K/mes o one-shot USD 15-60K.
- **Dolor exacto:** "I spend 3-4 hours every week copying old proposals, re-editing, and sending. I lose USD 2-3K/month to scope creep my PM doesn't catch. Qwilr templates look dated. Paid search ads don't move us; we need better conversion on the proposals we send (currently 35%)."

**Pricing detallado con math:**

- **Solo USD 39/mes** — 5 proposals/mes, 3 templates, basic AI.
- **Studio USD 99/mes** — unlimited seats 2-10, unlimited proposals, all templates, AI draft unlimited, basic scope creep (Slack connector).
- **Agency USD 199/mes** — unlimited seats 11-30, advanced scope creep (Slack + Gmail + Notion), analytics, API.
- **Enterprise USD 499+/mes** — 30+, SSO, custom.
- **Anual:** 20% descuento = USD 79/studio anual (paga 9.6 meses por 12).

**Savings-share marketing (opt-in):** "Pagas USD 99/mes flat O 10% del revenue recuperado via change orders documentados (mínimo USD 99)". En práctica 90-95% elige flat, pero el framing dual resuena con buyer consciente del scope creep.

**Proyección ARR 24 meses:**
- Base: 300 clientes × USD 99 avg = USD 30K MRR = USD 360K ARR 12m; 500 clientes × USD 120 avg = USD 60K MRR = USD 720K ARR 24m.
- Upside realista con agency-influencer partnerships (Chris Do share, Brennan Dunn course feature): 800 clientes × USD 130 avg = USD 104K MRR = USD 1.25M ARR 24m.
- Upside agresivo si viral PH + HN + design Twitter: 1,500 clientes × USD 140 avg = USD 210K MRR = USD 2.5M ARR 30m.

**GTM primario:**

1. **Product Hunt launch** mes 2 — fit 10/10 con audiencia agency+founder. Ranking realista top 3 categoría "Sales & CRM". Backlinks + credibilidad.
2. **Design Twitter organic** — cliente build-in-public 60-90 días pre-launch. Tweets de demos, mockups, updates. Followers objetivo: 3-8K en 3 meses.
3. **Partnerships 5-10 agency-influencers** con revenue-share 30%: Chris Do (The Futur, 2M+ audience), Brennan Dunn (Double Your Freelancing), Jonathan Stark (Value-Based Pricing podcast), Paul Jarvis (retired Indie), Wes Kao (Maven course instructor), Phil Amour (Bytes newsletter 100K+), Tobias van Schneider.
4. **Bureau of Digital** (2K+ paid agency owners community) — partnership o sponsor.
5. **Cold outreach a 300-500 design+dev studios** scraped de Dribbble Pro + Working Not Working + Read.cv + Awwwards. Video Loom personalizado mostrando "how your agency's proposal would look in [product]".
6. **SEO inglés** long-tail: "pandadoc alternative design agency", "qwilr alternative", "ai proposal software for creative agencies".

**Scope 12 días (~95h):**
- Setup + auth + multi-tenant: 6h.
- Proposal editor (Tiptap-based Notion-like): 14h.
- AI draft from brief (Claude API + prompt engineering): 8h.
- 10 templates hermosos curados por cliente (design-led): 10h.
- E-signature via SignWell API: 6h.
- Tracking analytics (open, view, sign): 6h.
- Slack connector (OAuth + message classifier for scope creep): 8h.
- Gmail connector (opcional v1, enviar a v2 mes 2): 6h skipped.
- Scope creep classifier (Claude prompt + training examples): 6h.
- Billing Stripe con tiers: 5h.
- Landing + pricing + copy hero con calculadora ROI: 8h.
- QA + deploy + monitoring: 6h.
- Buffer 15%: ~12h.
- **Total: ~89h. Entra con buffer, sin Gmail connector en v1.**

**Riesgos y mitigaciones:**

| Riesgo | Probabilidad | Mitigación |
|---|:-:|---|
| PandaDoc/HoneyBook lanza AI draft comparable en 6-12 meses | Alta | Capturar 300-500 agencies + reviews 5-star + brand "designer-built" para defender |
| Cliente no tiene audience previa USA/EU | Alta según pregunta abierta | Construcción de audience 3-6 meses pre-launch vs pivote a Combinación D si runway no permite |
| Claude API costos variables con uso alto | Media | Cap AI drafts en Studio tier (50/mes); unlimited en Agency; Haiku para borradores + Sonnet para finales |
| E-signature compliance ESIGN Act + eIDAS | Media | Partnership SignWell (ya compliant), no self-signed |
| Scope creep false positives molestan al usuario | Alta | Threshold configurable, tier Agency requerido para feature completo, feedback loop que afina classifier |
| Slack OAuth verification tarda 5-15 días | Media | Iniciar OAuth submission día 1 del MVP, paralelo al desarrollo |

**Upside 12m:**
- Base: 300 clientes × USD 99 avg = MRR USD 30K, ARR USD 360K. Break-even 50 clientes (USD 5K MRR).
- Upside con partnerships: 800 clientes × USD 120 avg = MRR USD 96K, ARR USD 1.15M.
- Agresivo: 1,500+ clientes con viral PH + design Twitter: MRR USD 160K+, ARR USD 1.9M+.

**Insumos para Vuelta 3:**
- Entrevista con 3 agency founders USA/EU (Brennan Dunn network, Dribbble Pro owners, Bureau of Digital members) sobre willingness to pay USD 99 flat workspace. Pregunta central: "¿Pagarías USD 99/mes flat para reemplazar PandaDoc + AI draft + scope creep detector?"
- Investigar PandaDoc + HoneyBook roadmap 2026 (blog, changelog, Twitter de founders).
- Validar conversión real de flat-pricing workspace vs per-seat en reviews G2 2024-2026.
- Mapear 20-50 agency-influencers con audience real (retweets, engagement, no solo followers).
- Stress test adversarial específico (Iter 21 de V3) sobre: (a) ¿PandaDoc lanza AI en 6 meses y nos entierra?, (b) ¿audience del cliente es real?, (c) ¿scope creep classifier requiere más training data que 12 días permiten?

---

### 7.2. #2 — PDF Generation API "React Email for PDFs"

**One-liner (pitch de 30 segundos):**
> "Stripe de PDFs para developers. Escribes tus facturas, contratos, o recibos como componentes React con Tailwind, tienes preview live mientras editas, y los renderizamos a PDFs perfectos en milisegundos. Plantillas premium curadas por un diseñador. USD 19-149/mes usage-based. Piénsalo como React Email pero para PDFs."

**Sección "Explícamelo simple":**

Imagínate a María, desarrolladora fullstack de 29 años, trabajando en una SaaS pequeña en Berlín llamada **Flow** (CRM para coaches). Tienen 200 clientes pagantes. Cada cliente genera 10-30 facturas/mes para sus propios clientes. María necesita que la app de Flow genere PDFs de facturas.

Hoy María hace esto:
- Busca "Node.js generate PDF" en Google.
- Encuentra Puppeteer (Chrome headless). Se tarda un fin de semana configurándolo.
- El PDF sale feo. Font mal cargada, márgenes raros, las páginas se cortan a medias.
- Prueba `@react-pdf/renderer` (library open-source). Mejor, pero los styles son limitados y no es Tailwind.
- Se queja en Twitter: "Why is making a decent PDF in 2026 still so painful?"
- Eventualmente paga Bannerbear USD 49/mes. OK pero los templates se ven "stock 2018".

**Con nuestro producto:**

- María abre nuestro dashboard. Ve una galería de 30 templates hermosos (factura premium, recibo estilo Apple, contrato consultor, reporte analítico, ticket de evento, etc.).
- Elige "factura premium". El editor es como Figma: ve el PDF a la derecha, el código React/Tailwind a la izquierda.
- Cambia `<Text className="text-3xl">{{ customer_name }}</Text>` a su branding. Preview live.
- Click "Deploy". Tiene un endpoint API: `POST /render/invoice-template`.
- En su backend: `await pdf.render({ template: 'invoice-premium', data: { customer_name: 'Acme Inc', amount: 1499, ... } })`. Devuelve un PDF URL en 800ms.
- Primer mes: genera 500 facturas. Paga USD 49.
- Mes 6: genera 15,000. Paga USD 149.
- Más importante: **sus clientes dicen "tus facturas son las más lindas que hemos recibido"**. Le da brand value a Flow.

**Cuánto cuesta:**
- **Hobby USD 19/mes** — 500 docs/mes, 3 templates, API básico.
- **Starter USD 49/mes** — 5,000 docs/mes, todos los templates, team 2-3 seats.
- **Pro USD 149/mes** — 25,000 docs/mes, editor custom, webhooks, API keys.
- **Scale USD 399/mes** — 100,000 docs/mes, SLA, priority support.

**Pitch 30 segundos de María a su amigo dev en un café:**
> "Tío, encontré un servicio que hace PDFs como si fueran componentes React con Tailwind. Tiene preview live mientras editas, plantillas hermosas que hizo un diseñador de verdad. Dejé de pelear con Puppeteer. 49 dólares al mes y mis facturas se ven 10x mejor que antes. Se llama [X], checalo."

---

**Tesis de inversión:**

*Infra 100% commoditizada.* El render engine es Chromium headless (Puppeteer/Playwright), Gotenberg OSS, o `@react-pdf/renderer`. Todo open-source. El moat es 100% brand + UX + template gallery + DX, no técnico.

*Gap UX/DX brutal.* DocRaptor (USD 5-10M ARR estimado) tiene console Rails-admin de 2014. PDFMonkey (USD 1M ARR) tiene mejor editor pero templates look 2018. Bannerbear (USD 500K ARR) tiene el mejor UX del segmento pero posicionamiento "image generation" no React-dev-first. **Nadie ofrece React Email-level DX pero para PDFs.**

*Distribución dev-first probada.* El playbook Resend (React Email como OSS + Cloud API paid) es conocido. HN Show "I built React Email, but for PDFs" puede rankear top 5-20. Twitter dev (@t3dotgg, @leeerob, @rauchg, @yongfook) retweetea demos visuales de calidad. Product Hunt categoría "Developer Tools" top-3 realista.

**Buyer persona:**

- **Nombre:** María Fernández Klein.
- **Rol:** Senior fullstack dev en Flow (SaaS CRM coaches), Berlín.
- **Stack:** Next.js + Supabase + Stripe + React Email + Tailwind. Decide solo sobre herramientas <USD 300/mes.
- **Dolor:** "Puppeteer serverless cold starts son dolor. React-PDF CSS limitations me frustran. Bannerbear templates son feos. No hay Resend-equivalent para PDFs."

**Pricing + math:**
- Hobby USD 19/mes: 500 docs, Stripe fee 2.9% = cost 55¢, infra cost 15¢/doc = margen 89%.
- Starter USD 49/mes: 5,000 docs, infra cost USD 7.5, margen 84%.
- Pro USD 149/mes: 25K docs, infra USD 22, margen 85%.
- Scale USD 399/mes: 100K docs, infra USD 65, margen 83%.
- Anual: 20% descuento.

**GTM:**
1. **HN Show post** día 1 con título "I built React Email, but for PDFs (with Claude Code in 12 days)". Demo video 60s componente React → PDF hermoso.
2. **Twitter thread** "How I built [product] in 12 days with Claude Code" tagging @leeerob, @t3dotgg, @rauchg. Showcase 10 templates visuales.
3. **Product Hunt launch** mes 2.
4. **Dev YouTubers** (Theo Browne, Jack Herrington, Lee Robinson, Josh tried coding): 3-5 paid reviews USD 200-500 cada uno.
5. **GitHub OSS**: publicar react-pdf-components library + CLI como OSS bajo umbrella brand ("Render", "Paperplane", "Paper", "Letterpress"). Estrategia Resend/Supabase.
6. **SEO**: "generate PDF from HTML Node", "React PDF tutorial", "puppeteer alternative".
7. **Mintlify docs** hermosos (docs como producto).

**Scope 12 días (~106h):**
- Supabase auth + multi-tenant: 6h.
- Playwright/Puppeteer render engine en Fly.io (minInstances=1 para evitar cold starts): 12h.
- React-PDF templates (5 iniciales: invoice, receipt, ticket, contract, report): 16h.
- Template editor visual con variables {{name}} + preview live: 20h.
- API REST `POST /render` + SDK TS/JS: 10h.
- Billing Stripe metered usage por doc: 8h.
- Landing + docs Mintlify: 10h.
- Dashboard: usage logs, templates, API keys, team: 8h.
- QA + deploy: 6h.
- Buffer 10%: ~10h.
- **Total: ~106h. Apretado. Riesgo real: Chromium cold starts serverless. Mitigación: Fly.io `minInstances=1` USD 20-30/mes fixed.**

**Riesgos:**
- Bannerbear (Jon Yongfook hands-on) copia ángulo React-components en 2-3 meses. Mitigación: velocidad ejecución + brand designer + template gallery premium que requiere taste.
- Vercel/Supabase bundlea PDF generation nativo (12-18m). Mitigación: ventaja temporal + multi-stack (no solo Next devs).
- Chromium cost spike con uso alto. Mitigación: usage-based cap + upsell.
- Template quality: el diseño de 30+ templates es el killer moat. Alto on-owner.

**Upside 12m:**
- Base: 200 clientes × USD 49 avg = MRR USD 9.8K, ARR USD 117K.
- Upside con HN + YouTubers: 500-1,000 × USD 60 avg = MRR USD 30-60K, ARR USD 360K-720K.
- Agresivo con viral HN top-3 + PH top-3: 2,000+ × USD 70 avg = MRR USD 140K, ARR USD 1.7M.

**Insumos V3:**
- Verificar Chromium cold starts en serverless con Fly.io en día 1-2 (pre-code).
- Entrevista 3 devs indie SaaS (Indie Hackers forum, Twitter) sobre willingness to pay USD 49 para "React Email for PDFs" vs Puppeteer DIY.
- Confirmar Bannerbear roadmap en Twitter de Jon Yongfook.
- Validar assumption "template gallery curada por designer es moat" con survey 20-30 devs.

---

### 7.3. #3 — UX critique agent on PR preview deploys

**One-liner (pitch de 30 segundos):**
> "Agente de IA que revisa el diseño de tus PRs automáticamente. Cada vez que despliegan una preview en Vercel/Netlify, toma screenshots multi-viewport, lee el código de UX/accessibility/contraste/copywriting, y deja un comentario en el PR con feedback tipo 'este botón tiene contraste 3.8:1 que no pasa WCAG AA, este heading es inconsistente con el resto del sitio'. USD 29-99/seat/mo. Cero competencia directa."

**Sección "Explícamelo simple":**

Imagínate al equipo de **Orbit** (startup SaaS en San Francisco). 8 programadores, 1 solo diseñador senior llamado Raj. Hacen 30-40 Pull Requests a la semana. Raj es el cuello de botella: cada PR que cambia UI necesita que lo revise. Toma 15-40 minutos por PR. Él tiene 12 horas a la semana gastadas solo en eso.

Hoy:
- Programador crea PR "add new onboarding screen".
- Vercel genera preview URL: `orbit-git-onboarding-v2.vercel.app`.
- Raj abre la URL, se fija en móvil + tablet + desktop, critica en un comentario: "the H1 is too heavy, the CTA button is low contrast, copy says 'Get Started' but we said 'Start Free Trial' brand-wide".
- Programador arregla, Raj re-revisa. 2-3 iteraciones × 20 min = 60 min.
- 35 PRs/semana × 30 min = 17h/semana. **Raj no hace diseño real, solo crítica.**

**Con nuestro producto:**

- Programador crea PR. Vercel genera preview.
- Nuestro agente recibe webhook de Vercel. Corre Playwright, toma screenshots en 3 viewports (375px, 768px, 1440px).
- Claude (visual mode) lee los screenshots + el diff de código + el style guide de Orbit (cargado una vez, guardado en nuestra plataforma).
- Claude genera crítica estructurada:
  - **Contraste**: "The CTA button has contrast ratio 3.8:1 (fails WCAG AA). Suggested: darken background to #2B4F8B (ratio 4.6:1)."
  - **Tipografía**: "H1 font-weight 800 is heavier than the rest of the site (pattern uses 600). Consider matching."
  - **Microcopy**: "Button says 'Get Started' but your brand uses 'Start Free Trial' consistently. Check style guide section 3.2."
  - **Layout**: "Card padding is 16px on mobile but 24px on desktop, feels cramped. Consider 20px minimum."
- Deja este comentario en el PR automáticamente.
- Raj revisa solo PRs con alta complejidad visual. Ahorra 10-12h/semana.

**Cuánto cuesta:**
- **Solo USD 29/seat/mes** — 1 repo, 100 critiques/mes.
- **Team USD 79/seat/mes** — repos unlimited, 1,000 critiques/mes, style guide custom, Figma embed.
- **Enterprise USD 249+/seat** — SLA, custom prompts per team, on-prem option.

**Pitch 30 segundos Raj a otro designer:**
> "Hermano, instalé un agente IA que revisa los PRs antes que yo. Hace el WCAG check, detecta inconsistencias tipográficas, y marca copywriting fuera del style guide. Me libera 10 horas a la semana. Mi equipo mejora sin que yo tenga que hacer de policía. USD 29 al mes por seat. Es el primero que lo hace, nadie más tiene algo parecido."

---

**Tesis de inversión:**

*Cero competencia directa hoy.* Iter 13 confirmó: axe-core + Deque hacen a11y audit (no UX completo). Sentry a11y es nicho. Browserbase/QA Wolf hacen browser testing (no visual critique). Sourcebot hace code understanding. Ninguno combina: preview URL + screenshots multi-viewport + Claude visual + comment automation en PR + style guide per-team. Categoría naciente; primer-mover toma el slot antes que Vercel/Figma entren.

*Fit cliente perfecto.* Cliente es designer-dev combo. Buyer: eng manager con designer en team. Pricing modesto USD 29-99/seat compatible con adopción bottom-up.

*TAM modesto pero capturable.* Teams con designer interno + dev workflow + Vercel/Netlify = 10-30K globalmente. Descontando 50-60% que absorbe con manual Figma/Slack, real direccionable 4-12K × 0.5-2% penetración = 20-240 teams × USD 49-99 avg = USD 1-24K MRR = ARR USD 12-288K base, USD 500K-1M upside.

**Buyer persona:**

- **Nombre:** Raj Patel.
- **Rol:** Staff Product Designer en Orbit (SaaS Series B, 40 empleados). SF.
- **Dolor:** "I spend 12h/week on PR design review. I want to be doing actual design work, not being the CSS police. Nobody ships PR without design signoff, so I'm the bottleneck."

**Pricing:**
- Solo USD 29/seat/mes.
- Team USD 79/seat/mes.
- Enterprise USD 249+/seat.
- Anual 20% descuento.

**GTM:**
1. **Vercel marketplace** app listing (primer canal natural).
2. **HN Show** mes 2: "I built an AI designer that comments on your PRs".
3. **Design Twitter**: cliente build-in-public demos.
4. **Figma Community**: plugin companion que envía design feedback a repos de PRs.
5. **Product Hunt** launch mes 2-3.
6. **Cold outreach** a 200-500 eng-design teams (design heads + eng leads en LinkedIn con filtros "staff designer" + "20-500 devs").

**Scope 12 días (~80-100h):**
- Stack: Next.js + Playwright (screenshots) + Vercel webhook + GitHub comment API + Supabase + Claude vision API.
- Webhook receiver Vercel + Netlify: 10h.
- Playwright Docker con 3 viewports: 15h.
- Claude vision integration + structured output schema: 12h.
- Style guide config per team: 10h.
- GitHub PR comment bot: 8h.
- Dashboard (historial critiques, stats): 10h.
- Figma embed companion: 8h.
- Landing + Stripe + docs: 12h.
- QA: 8h.
- Buffer: 8h.
- **Total: ~101h. Apretado. Riesgo: Playwright en serverless + cost Claude vision per critique.**

**Riesgos:**
- Vercel lanza "AI PR review" nativo 12-18m (no anunciado pero plausible). Mitigación: ser marca establecida antes.
- Claude vision cost per critique (USD 0.03-0.15/request). Mitigación: tier pricing con caps.
- False positives molestan al team. Mitigación: config per-team, feedback loop.
- GitHub Actions puede deprecar webhook patterns. Mitigación: soporte multi-CI.

**Upside 12m:**
- Base: 50 teams × 5 seats × USD 79 avg = MRR USD 20K, ARR USD 240K.
- Upside: 150-300 teams × 6 seats × USD 89 avg = MRR USD 80-160K, ARR USD 960K-1.9M.
- Agresivo con Vercel partnership: 500+ teams, MRR USD 250K+.

**Insumos V3:**
- Entrevista 3 staff designers con dev teams (LinkedIn outreach SF/NY/Berlín) sobre willingness to pay USD 29-99/seat.
- Validar cost Claude vision per critique con 50 test cases.
- Confirmar Vercel App Marketplace review timeline y requirements.
- Stress test: ¿Figma lanza PR Preview nativo en 12m? Buscar rumores.

---

## 8. Recomendación #1 con honestidad — 400 palabras

**Mi recomendación #1 V2 es Proposal & Scope AI para design/dev agencies USA/EU.** Score adversarial más alto (8.15), fit cliente 10/10 (el cliente es el buyer ideal), flat pricing workspace como moat estratégico que PandaDoc/Qwilr no pueden copiar sin canibalizar su pricing per-seat de USD 50M ARR, TTR 30-60 días a USD 3K MRR con ejecución sólida, feasibility 9/10 pure code + Claude API + SignWell, ventana competitiva 12-18 meses, TAM real direccionable 450K-800K agencies/freelancers USA/EU × 0.1-0.3% penetración = 450-2,400 pagantes × USD 99-199 = USD 540K-5.7M ARR, explicabilidad 9/10 con ejemplo concreto (Chris de Dusk Studio).

**Pero tengo tres honestidades incómodas que compartir:**

**Honestidad 1 — Todo depende de una pregunta que el cliente debe responder antes de escribir código: ¿tiene audience digital global construida en Twitter/LinkedIn USA-EU/PH/GitHub, o es un UX/UI designer ecuatoriano local sin presencia internacional?** Si la respuesta es "sí" (5K+ followers engagement real), el plan GTM funciona en semanas 1-4. Si la respuesta es "tengo algo" (LinkedIn EC + Twitter pequeño), construir audience USA-EU toma 3-6 meses antes del primer pagador significativo, y en ese tiempo el Claude Code Opus ilimitado ya se acabó. Si la respuesta es "no", el Top 3 V2 rota a candidatos LATAM accesibles desde warm list del cliente (LOPDP triple-wedge pivoteado, Combinación D Shopify+Radar contador flat-fee, Compliance 360). **Proposal AI gana solo en 2 celdas del árbol de decisión §5; en 7 celdas pierde contra alternativos.**

**Honestidad 2 — PandaDoc (USD 50M+ raised) y HoneyBook (USD 500M+ raised) pueden lanzar AI draft comparable en 6-12 meses.** El flat pricing es defensible pero el AI layer no. La ventana es real pero más corta que los 18-24 meses que daría otra categoría menos saturada. El cliente debe ejecutar rápido y construir brand "designer-built" como moat secundario antes de que el AI sea commodity.

**Honestidad 3 — Los 4 SOBREVIVIENTES del Top 5 V2 (Proposal AI, PDF API, UX Critique, Designer Pack) todos asumen distribución dev/design Twitter + HN + PH + Anthropic marketplace como canal principal.** Si el cliente nunca construyó audience ahí, los 4 pierden simultáneamente. Esto NO es un problema aislado de Proposal AI; es sistémico. La pregunta audience es **la carta más importante del juego**.

**Mi recomendación condicional final:** si el cliente responde "Audience Sí + Runway Medio/Largo", proceder con Proposal AI como #1. Si responde "Audience Algo/No + cualquier runway", rotar a Combinación D (Shopify+Radar al contador flat-fee) como #1 con warm list Enregla core como canal. Si responde "Runway Corto + cualquier audience", consultoría productizada one-shot primero, producto después. Las tres rutas son honestas, no defensivas.

---

## 9. Lista de descartados de V2 con razones

**Del shortlist adversarial Iter 19 (10 candidatos evaluados), los 5 descartados:**

**Descartado #1 — Radar SRI standalone (score 6.35, rank #10, MUERTO).**
Razón: probabilidad alta de que Siigo ya lanzó alertas de anulación nativas entre nov-2025 y mar-2026 (3-9 meses tras resolución NAC-DGERCGC25-00000017 de jul-2025). Verificable en 2-3 horas de research. Si se confirma, el producto compite contra "gratis-integrado en Siigo" no contra "Excel". Moat técnico 2-3 semanas de copy. Cliente no-contador tiene out-group friction masivo en grupos FB. Economía del contador revenue-share no cierra (30-50% adopción upsell real, no 100%). **Se puede resucitar solo en Combinación D (Shopify+Radar al contador flat-fee) donde es módulo, no producto standalone.**

**Descartado #2 — Privacy-Ops regional LATAM 6-país (score 6.10, rank #9, HERIDO condicional).**
Razón: requiere 24-36 semanas execution multi-país + USD 50-100K capital upfront para 3-6 abogados advisors + 6 contractors DPO + country leads PE/CL/MX/CO/AR + coordinación institucional. No es producto de 12 días Claude Code de un solista; es producto Seed Series A con equipo 5-10 personas. TAM agregado LATAM es atractivo (USD 6-24M ARR 36m) pero la fricción operacional lo hace incompatible con perfil del cliente V2. **Se puede resucitar solo con seed USD 150-300K + expansión gradual EC→PE→CL en 18-24 meses.**

**Descartado #3 — Contador Superpowers (Twin Radar+Dashboard+ATS) como Top 3 (score 6.10, rank #8, MUERTO como Top 3).**
Razón: Iter 17 le asignó score 9.4 bajo la asunción errada de que Siigo no competía. Con corrección del ataque Iter 12 (Siigo Contador tier ya existe con 43K usuarios + 30 años relación + probablemente feature nativo de anulaciones lanzado 2025-2026), el bundle se posiciona como "wannabe de Siigo Contador" desde día 1. Posicionamiento frontal competitive con incumbente. El bundle NO resuelve los problemas estructurales del Radar standalone; los hereda con mayor ARPU pero mismo moat frágil (2-3 semanas copy).

**Descartado #4 — Combinación A (PDF API + LOPDP generator), score 3.4, INFERIOR al unitario.**
Razón: buyers opuestos (dev indie USA/EU vs DPO EC), canales opuestos (HN/Twitter dev vs LinkedIn DPOs EC), cross-sell <5%, scope 12d imposible para ambos (200h vs 90h disponibles), mensaje schizofrénico en launch. El LOPDP como "primer vertical del PDF API" no agrega credibilidad al PDF API (dev de HN no mira casos ecuatorianos) y distrae al LOPDP de su GTM real.

**Descartado #5 — Combinación G (Status + Changelog + Docs AI APIs), score 6.9, IGUAL al unitario.**
Razón: sub-nicho AI API companies muy estrecho (500-1K globales), Mintlify domina Docs hosting con 10/10 UX y Series A (imposible pelear en 12 días), TAM agregado insuficiente (USD 60K-1.2M ARR 24m). Mejor ejecutar Changelog standalone como hedge + olvidar Docs sub-nicho.

**Candidatos V1 descartados en V2 (mantienen descarte):**
- Dashboard obligaciones PyME EC standalone (resucita en Combinación C como lead magnet, no standalone).
- Voice AI vertical español LATAM (saturación 30+ competidores + costo variable Vapi/Retell mata margen).
- Facturador RIMPE móvil (saturación + XAdES-BES monstruo + pricing floor USD 1-5).
- IESS Auto-Aviso (scraping frágil + captcha + IP blocking).
- Ecuador Inc. (requiere abogado + convenio bancario + op humanas, SaaS+BPO 40-60% margen).
- Inbound Email API (Resend ya lanzó Q3-Q4 2025).
- Property management LATAM (Edifito + 15 jugadores EC).
- USA state privacy Vanta-lite + USA franchisee licensing (requerimientos operativos USA incompatibles con 12 días).

---

## 10. Insumos para Vuelta 3 — qué debe re-cuestionar V3

### 10.1 ¿Son realmente los Top 3 V2 o perdimos algo por sesgo hacia global USD?

V2 rotó a global USD day-1 por los candidatos nuevos (Proposal AI, PDF API, UX Critique, Designer Pack). El sesgo podría ser real: los 4 sobrevivientes asumen distribución dev/design Twitter + HN + PH como canal primario, que es exactamente el mundo en el que un Claude Code researcher (yo) habita y valoriza. **V3 debe re-cuestionar si hay un anchor LATAM superior que V2 minimizó.**

Específicamente:
- ¿El Combinación D (Shopify+Radar contador flat-fee), score 8.8, merece ser #1 V2 si el cliente no tiene audience global? Score supera a Proposal AI (8.15) pero fit cliente 7/10 vs 10/10.
- ¿Compliance 360 (Enregla Multi-Sede + LOPDP), score 6.75, merece más que #5 si runway del cliente es D+ (24+ sem) y cliente prioriza anchor EC?
- ¿LOPDP DPOaaS triple-wedge EC+PE+CL pivoteado (pricing escalonado USD 99-899 + abogado CAE + seguro E&O + timeline 14-16 semanas) puede saltar a #1 si: (a) runway es D+, (b) cliente levanta USD 20-30K para setup humano, (c) cliente acepta estructura híbrida SaaS+servicios al modelo DPOnet Brasil?

### 10.2 Evidencia primaria faltante (V2 usó solo simulada)

V2 hizo 3 entrevistas simuladas de DPOs EC (Iter 11) + análisis de reviews públicos agencies (Iter 15) pero no tiene evidencia primaria real. V3 debe completar:

**Para Proposal AI:**
- Hablar con 3 agency founders USA/EU (Bureau of Digital members + Dribbble Pro owners + Brennan Dunn network). Preguntas: "(1) pagas actualmente por PandaDoc/Qwilr/HoneyBook, ¿cuánto?; (2) ¿pagarías flat USD 99 workspace unlimited seats?; (3) ¿usarías AI draft si la calidad es buena?; (4) ¿conectarías el Slack de tu proyecto a una herramienta que detecte scope creep?; (5) ¿cuánto pierdes por scope creep/año estimado?". Target conversión 10-20% a "yes" para validar PMF hypothesis.

**Para PDF API:**
- Hablar con 3 indie devs USA/EU usando Stack Overflow / Twitter. Preguntas: "(1) ¿qué usas hoy para generar PDFs? (Puppeteer/Bannerbear/PDFMonkey/react-pdf/other); (2) ¿pagarías USD 49/mes por un Resend-equivalent para PDFs con template gallery designer-curated?; (3) ¿qué templates son must-have?".

**Para UX Critique Agent:**
- Hablar con 3 staff designers con dev teams (SF/NY/Berlín via LinkedIn outreach). Preguntas: "(1) ¿cuántas horas/semana en PR design review?; (2) ¿qué herramienta usarías si un AI hiciera la primera pasada?; (3) ¿cuánto pagarías?; (4) ¿aprobarías config per-team con style guide?".

**Para alternativos LATAM:**
- Hablar con 3 DPOs designados EC (sectores salud privado, educativo bilingüe, financiero no-bancario) para validar pricing USD 99-899/mes escalonado (no USD 1,499) y willingness to pay por tier DPO-as-a-Service.
- Hablar con 3 contadores flat-fee EC con 20-50 tiendas Shopify/Tiendanube en cartera. Preguntas: "(1) ¿pagarías USD 79-149/mes workspace + USD 19/tienda para automatizar sync Shopify→Siigo?; (2) ¿revenue-share 30-40% del upsell a merchant es atractivo?".

### 10.3 Scope del MVP día 1-3 que el cliente debe validar antes de commit 12d

V3 debe definir **hitos de validación día 1-3** antes de que el cliente escriba código serio. Sin estos hitos, el cliente quema 12 días completos en un producto sin signal.

**Día 1:**
- Landing page mínima con pricing + "join waitlist" button. 4-6 horas.
- Publicar en Twitter/LinkedIn anunciando launch mes 1. Target: 20-50 signups waitlist en 48h.
- Si <20 signups → señal roja, pivote a alternativo antes de día 3.

**Día 2:**
- Llamadas 3 buyers reales (Proposal AI: agency founders; PDF API: indie devs; UX Critique: staff designers). Target: 2 de 3 confirman pain + WTP.
- Si <2 de 3 confirman → señal amarilla, iterar pitch/pricing.

**Día 3:**
- Demo video 60s del producto como aparece. Publicar Twitter/LinkedIn. Target: 100+ views + 10+ comments engagement real.
- Si baja viralidad → señal de que el tema no resuena; reconsiderar.

Si los 3 hitos dan verde, proceder con MVP días 4-12. Si dan amarillo/rojo, pivote en 48h.

### 10.4 ¿Mockups del ganador despiertan dudas que bajen la confianza?

V3 debe ver mockups reales (archivo `vuelta-02-mockups.html` entregado en este paquete) y responder: ¿el producto se ve demasiado simple (commodity sensation)? ¿demasiado complejo (no self-serve)? ¿el pricing tiene sentido visualmente? ¿el onboarding es confuso? Si los mockups del #1 (Proposal AI) despiertan dudas de ejecutabilidad o UX, V3 debe forzar re-diseño antes de escribir código.

### 10.5 Pregunta meta para V3: ¿Quién es REALMENTE el cliente?

V2 asumió "UX/UI designer ecuatoriano con Claude Code Opus ilimitado". V3 debe validar en detalle:
- ¿Cuántos años de experiencia real tiene el cliente?
- ¿Qué stack técnico domina (React, TypeScript, Supabase, Next.js)?
- ¿Tiene experiencia SaaS previa o es primer intento?
- ¿Tiene red local EC (Enregla users, compañeros universidad, cámaras de comercio)?
- ¿Tiene red global (Twitter, LinkedIn, GitHub, conferencias)?
- ¿Runway real expresado en semanas?
- ¿Familia/dependientes que limitan flexibilidad?
- ¿Preferencia de dominio: solo compliance, solo dev tools, mixto?
- ¿Tolerancia al riesgo: conservador (ejecutar algo probable), agresivo (apuntar al upside)?

Sin estas respuestas, V2 es teóricamente correcto pero operacionalmente incierto.

---

## 11. Apéndice exhaustivo — preservar investigación

### 11.1 Hallazgos por iteración V2

**Iter 11 — Re-desafío LOPDP DPOaaS:**
- 3 buyers simulados (DPO-1 coop financiera, DPO-2 hospital 200 camas, DPO-3 consultor freelance). Ningún ticket USD 1,499/mes valida.
- DPO-2 hospital requiere póliza E&O USD 500K + cobertura EC (USD 3-8K/año) + abogado CAE matriculado. Contradicción estructural con contractor IAPP-only.
- DPO-3 consultor freelance es estructuralmente adversario; producto lo canibaliza a menos que sea white-label B2B2C USD 99-149/mes.
- Supervisión cruzada SEPS-SPDP (publicada 14-feb-2026) afecta expediente profesional del Oficial de Cumplimiento, pain más agudo que multa SPDP directa.
- Responsabilidad solidaria bajo Art. 2229 Código Civil EC + Ley Defensa Consumidor + LOPDP Art. 71-72. ToS disclaimers NO blindan.
- Benchmarks España/Portugal GDPR: Audidat EUR 49-590/mes con 6,000+ clientes, ticket promedio EUR 99-149 NO EUR 500-1,500. DPO Garantito España cerró 2021 por churn 35%/año. Brasil DPOnet USD 900/mes (no USD 1,499) con 40+ clientes 5 años.
- Score tarpit 7 de 8 señales activas.
- SPDP-SPD-2025-0028-R creó Registro Nacional de DPO (scraper-target posible para prospecting).
- Veredicto: HERIDO 45-55% probabilidad; pivote pricing USD 99-899 + targeting segmentado por ola + abogado CAE advisor con responsabilidad compartida.

**Iter 12 — Re-desafío Shopify→SRI + Radar SRI:**
- Shopify EC TAM real 500-1,500 tiendas (no 3-8K citado).
- Private app + Stripe cobro viola ToS Shopify; ban acumulativo.
- Buyer real = contador flat-fee e-commerce (no merchant); contadores por hora tienen incentivo negativo.
- Siigo probablemente ya lanzó alertas anulación nativas 2025-2026 (verificable en 2-3h).
- Radar SRI: grupos FB convierten <1 cliente por post; out-group friction contador.
- Veredicto Shopify: HERIDO salvable con pivote contador flat-fee.
- Veredicto Radar: HERIDO severo tendiendo a MUERTO standalone.

**Iter 13 — AI-native dev tools post-Claude Code marketplace:**
- Marketplace Anthropic oficial: 150+ plugins, auto-update on, 10M+ users Claude Code, plugin #1 Frontend Design 662,133 installs, submission form público.
- Gap en designer-native plugins (el cliente es el author arquetipo).
- Gap en "AIOps para AI coders" (dashboard eng manager viendo Claude Code/Cursor/Copilot cost + productivity + quality).
- Gap en "Private Claude Code marketplace as-a-service" (RBAC + audit + signed skills).
- **UX critique agent on PR preview** como hallazgo clave sin competencia directa.
- Designer Pack top #1 categoría designer (si Anthropic activa paid plugins 6-12m, monetiza instantly).

**Iter 14 — Primitivas patrón Resend 2026:**
- 20 primitivas evaluadas.
- **PDF Generation API "React Email for PDFs"** score 8.6 (#1), gap gigante, feasibility alta, TAM USD 1.2-1.8M ARR 24m.
- Changelog-as-a-service score 6.9 (#2, sorpresa), gap UX real sin winner canonical.
- Status pages score 6.0, Instatus domina genérico, sub-nicho "AI API companies" abierto.
- Dub.co ganó URL shortener decisivamente (ventana cerrada).
- Clerk ganó OTP/passwordless (saturado).
- Bannerbear USD 500K ARR, PDFMonkey USD 1M ARR como benchmarks boot-strap pequeños.

**Iter 15 — Agencies & Freelancer USA/EU:**
- **Proposal & Scope AI** score 8.8 → 8.15 post-stress.
- Reviews negativos PandaDoc/Qwilr/Proposify/HoneyBook: (1) pricing confuso per-seat, (2) templates feos, (3) sin AI draft.
- Flat pricing workspace ataca modelo per-seat de incumbentes de forma no-replicable sin canibalizar pricing propio.
- Retainer management + profitability dashboard (score 7.7) como #2 Iter 15.
- Case study writer + portfolio hosting AI score 7.2.
- Figma client approval plugin score 7.0.
- Cross-border invoicing freelancers: Wise+Deel+Remote cerrando ventana (ticket invable).

**Iter 16 — GovTech LATAM no-EC:**
- 6 jurisdicciones analizadas (CO, MX, PE, CL, AR + EC).
- **Perú** cronograma DPO explícito por tamaño (medianas nov-2026, pequeñas nov-2027) con multas USD 8-163K y plazo brechas 48h más estricto LATAM.
- **Chile** Ley 21.719 vigor 1 dic-2026 con multas hasta USD 1.58M (las más altas LATAM).
- **México** disolución INAI marzo-2025 + DPO obligatorio para TODO responsable + multas USD 650-2.08M.
- Tiendanube 180K tiendas LATAM (AR home, 5 países) vs 3-8K Shopify EC.
- Siigo opera 6 países (CO, EC, MX, PE, UY, CL) como incumbente regional.
- Argentina cobrar USD complicado por inflación + cepo.
- Privacy-Ops regional 6-país score alto pero feasibility 4/10 (requiere team 5-10).
- LATAM-first triple-wedge LOPDP EC+PE+CL: ARR 12-30M potencial 36m.
- Tiendanube multi-país AR+MX+CO+EC: ARR 10-30M potencial.

**Iter 17 — Combinaciones platform plays:**
- 8 combinaciones evaluadas.
- **Combinación D (Shopify+Radar al contador flat-fee)** score 8.8, resuelve problemas letales de ambos componentes solos al re-identificar buyer unificado (contador flat-fee).
- Combinación H (Designer Pack + UX Critique) score 8.3, scope 12d cómodo, canal marketplace.
- Combinación E (LOPDP pivoteado + Consultoría paid) score 8.1, modelo DPOnet Brasil validado.
- Combinación B (Pack + UX Critique + Private Marketplace) score 8.0 pero scope 150-180h no entra.
- Insight meta: mejores platform plays no son "junta cosas" sino "desegmenta personas que el producto-thinking original dividió artificialmente" (solo Combinación D lo hace).

**Iter 18 — Escenarios de runway personal:**
- 5 escenarios modelados (A <6 sem, B 6-12 sem, C 12-24 sem, D 24+ sem, E side-project).
- Top 3 V1 rota determinantemente según escenario.
- Cobro anual adelantado con 15-20% descuento = mecanismo más subestimado para extender runway.
- Estrategia híbrida freemium + consultoría apropiada SOLO en A-B; trampa de agencia en C-D.
- YC S26/P26 + Antler + Platzi + 500 LatAm + Rockstart timing: compatible C-D, no A-B.
- Préstamo F&F USD 5-10K sin interés: recomendable B, opcional C, innecesario D-E.

**Iter 19 — Stress test adversarial 10 candidatos:**
- 5 SOBREVIVIENTES: Proposal AI (8.15), PDF API (7.35), UX Critique (7.15), Designer Pack (7.00), Compliance 360 (6.75).
- 5 HERIDOS: LOPDP triple-wedge (5.60), Shopify contador flat-fee (6.65), Combinación D (8.80 con condición LATAM), Compliance 360 (6.75 con runway D+), Privacy-Ops (6.10 con seed).
- 3 MUERTOS: Radar standalone, Privacy-Ops regional, Contador Superpowers Top 3.
- Pregunta abierta crítica: ¿cliente tiene audience digital global construida sí/no? Rota el Top 3 determinantemente.

### 11.2 URLs relevantes nuevas V2

**Marketplace Anthropic:**
- claude.com/plugins (150+ plugins, 662K installs top-1)
- claude.ai/settings/plugins/submit
- code.claude.com/docs
- platform.claude.com/plugins/submit

**Competidores Proposal AI:**
- pandadoc.com, qwilr.com, proposify.com, betterproposals.io, hellobonsai.com, honeybook.com

**Competidores PDF API:**
- docraptor.com, pdfshift.io, pdfmonkey.io, gotenberg.dev, bannerbear.com, htmlcsstoimage.com, react-pdf.org

**Competidores UX Critique:**
- greptile.com, coderabbit.ai, ellipsis.dev, qodo.ai, sourcegraph.com

**Eval/observability AI:**
- braintrust.dev, langfuse.com, helicone.ai, promptlayer.com

**Agency communities:**
- bureauofdigital.com, superpath.co, indiehackers.com, dribbble.com, workingnotworking.com

**Agency-influencers USA:**
- thefutur.com (Chris Do), brennandunn.com, jonathanstark.com, pjrvs.com, weskao.com, jayclouse.com, philamour.com, vanschneider.com, jordansinger.com, femke.design, designcode.io (Meng To)

**LATAM benchmarks:**
- DPOnet Brasil (USD 900/mes DPOaaS, 40+ clientes, USD 2M ARR 5 años)
- Audidat España (EUR 49-590/mes, 6,000+ clientes, EUR 8-12M ARR)
- Tiendanube (180K tiendas LATAM, 5 países AR+BR+MX+CO+CL)
- Siigo multi-país (CO+EC+MX+PE+UY+CL)
- Alegra multi-país (10+ países)

**LATAM regulatorio:**
- Supreme Decree 016-2024-JUS (Perú, DPO cronograma nov-2026 medianas)
- Ley 21.719 (Chile, vigor 1 dic-2026, multas USD 1.58M)
- Ley federal Protección Datos (México marzo-2025, disolución INAI)
- Circular Externa 002/2024 (Colombia SIC, IA)
- Decreto Legislativo 1700 (Perú enero-2026, delitos informáticos BD)

### 11.3 Preservar candidatos históricos evaluados

Incluyendo los 13 de V1 + 10 nuevos de V2 = **23 candidatos únicos evaluados a lo largo de 19 iteraciones**:

V1 (13): LOPDP-in-a-box, Enregla Multi-Sede, Dashboard obligaciones PyME, ATS+Radar SRI, ARCSA farmacias, Third-party risk UAFE, Shopify→SRI, Voice AI LATAM, Facturador RIMPE, IESS Auto-Aviso, Ecuador Inc., Inbound Email API, Property management LATAM.

V2 nuevos (10): Proposal & Scope AI agencies, PDF Generation API, UX critique agent, Designer Claude Code Pack, AIOps for AI coders, Private Claude Code marketplace, Linear/Jira MCP ship-a-spec, Notion MCP writer, Changelog-as-a-service, AI receipt extraction API.

V2 combinaciones (8): Combinación A-H (Shopify+Radar al contador = D, el ganador).

V2 multi-país: Triple-wedge LOPDP EC+PE+CL, Tiendanube multi-país AR+MX+CO+EC, Privacy-Ops regional 6-país.

### 11.4 Meta-reflexión metodológica

V2 hizo 3 cosas que V1 no:
1. Adversarial simulación de 3 buyers por vertical (no validación real).
2. Exploración de ejes que V1 descartó a priori (dev tools, agencies, primitivas, LATAM multi-país, combinaciones).
3. Stress test uniforme de 8 ataques a 10 candidatos.

V3 debe hacer 2 cosas que V2 no:
1. **Evidencia primaria real** (3 llamadas × vertical).
2. **Validación de asunciones clave** (runway del cliente + audience global del cliente).

El patrón meta: **cada vuelta debe mover el research de la zona de especulación a la zona de evidencia.** V1 fue desk research. V2 fue adversarial + simulación + expansión de ejes. V3 debe ser primario + validación. V4-V10 son iteraciones operativas de construcción + venta + ajuste.

---

**Fin del documento maestro de Vuelta 2.**

**Próxima acción inmediata:** revisión del cliente del HTML companion (`vuelta-02-master.html`), del deep dive del #1 (`vuelta-02-top3-deep-dive.md`), y de los mockups (`vuelta-02-mockups.html`). La Vuelta 3 empieza con las respuestas del cliente a las 2 preguntas abiertas críticas (§8, §10.5): **audience global + runway real**.
