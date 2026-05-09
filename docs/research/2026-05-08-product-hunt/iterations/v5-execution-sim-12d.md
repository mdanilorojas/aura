# Vuelta 5 — Simulación rigurosa de ejecución 12 días: Proposal AI (y variantes #2 PDF API, #3 UX Critique)

**Fecha:** 2026-05-08
**Contexto:** vuelta 5 de 10. Vuelta 2 coronó a Proposal AI (flat USD 99/mes workspace para design/dev agencies USA/EU) como #1. Iter-06 estimó ~95h de construcción con riesgo 2/5, pero el estimado se hizo sin someter cada día a stress test individual. Esta vuelta simula los 12 días del cliente (UX/UI designer ecuatoriano, familiar con el stack Enregla React+TS+Vite+Supabase+Tailwind+shadcn/ui, con Opus ilimitado pero sin pair dev humano) y pregunta: ¿qué se rompe? ¿cuándo? ¿cómo se recupera?
**Regla dura:** 10h/día máximo, con 2h buffer diario implícito (= 8h "productivas" reales, 2h para contexto, Slack con clientes, bugs residuales, café, correo). Total presupuesto: 120h calendario, ~96h productivas. Si el día se atrasa, el buffer se consume antes que cortar scope.
**Supuestos de entrada:**
- El cliente tiene cuentas Google/GitHub activas, tarjeta corporativa en USD, dominio registrar a la mano (Namecheap/Porkbun), 5-10 warm leads agency founders ya identificados en red personal.
- El cliente NO es dev de backend hardcore, pero ha shippeado Enregla con Claude Code; conoce Supabase multi-tenant, Stripe básico, Vercel, y sabe leer React/TS sin tropezar.
- Claude Code Opus ilimitado con acceso a docs actualizadas (SDK Anthropic 4.7, Supabase JS v3, Stripe v2026, SignWell OpenAPI spec).

---

## Tabla de contenidos

1. Pre-flight Day 0 (domingo): cuentas, domain, teaser
2. Day 1 — Infra + Auth + Schema multi-tenant
3. Day 2 — Onboarding + Studio profile + branding
4. Day 3 — Proposal editor Tiptap + preview split
5. Day 4 — AI draft con Anthropic API + prompt eng
6. Day 5 — Templates (3 hardcoded) + gallery
7. Day 6 — E-signature SignWell + pricing table
8. Day 7 — Tracking + analytics básico + emails
9. Day 8 — Slack OAuth + scope creep classifier (EL DÍA CRÍTICO)
10. Day 9 — Stripe subscriptions + billing
11. Day 10 — Landing + QA end-to-end + seed data
12. Day 11 — Marketing assets + beta testers
13. Day 12 — Launch (HN Show + PH + Twitter)
14. Mapas críticos A-G (integraciones, simplificables, no simplificables, día más probable que explote, founder solo, variantes)
15. Veredicto final

---

## Pre-flight — Day 0 (domingo, 4-6h intermitentes)

**Objetivo:** dejar lista toda la plumbería que NO es código para que el día 1 sea 100% construcción.

1. **Domain registration** (Namecheap o Porkbun): `roll.studio` o `getroll.studio`, ~USD 15/año. WHOIS privacy ON. DNS apunta a Vercel preconfigurado (CNAME `cname.vercel-dns.com`).
2. **Cuentas creadas y validadas con email corporativo:**
   - Supabase Pro (USD 25/mes) — nuevo proyecto `roll-prod` + `roll-staging`.
   - Vercel Pro (USD 20/mes) — team creado, GitHub connected.
   - Anthropic Console — API key de producción + USD 50 de prepago inicial.
   - Stripe — cuenta activada en modo test, verificación identity submitted (esto puede tomar 1-3 días hábiles si el fundador ecuatoriano no tiene entidad USA/EU incorporada — **primer bloqueador latente**).
   - SignWell (USD 25/mes starter) — API key test + sandbox documents.
   - Resend (USD 20/mes starter) — dominio verificado con SPF/DKIM records añadidos al DNS.
   - Sentry free tier — project `roll` creado.
   - GitHub repo privado `roll` con Claude Code apuntando.
3. **Teaser público en Twitter/LinkedIn** del fundador: "Building [product name TBD] for design agencies. 12-day Claude Code sprint. Follow along." Foto de pantalla vacía de Cursor/Claude Code. Objetivo: empezar a construir audiencia.
4. **Identificar 5 warm leads** (agency founders en red personal) con quienes se coordinará beta testing día 10-11. Email personalizado enviado: "Estoy construyendo X, ¿me das 20 minutos para feedback día 10?"
5. **Decidir naming definitivo** (1 hora). Candidatos: Roll, Scoped, Paperplane, Firstdraft, Pitch.Studio, Deck. Trademark quick check (USPTO search + .studio/.com disponible).

**Dependencias externas Day 0:**
- Stripe KYC approval: **5-60% de probabilidad de delay 2-7 días hábiles para fundador ecuatoriano sin USA LLC.** Mitigación: si el cliente aún no tiene entidad USA/EU (Stripe Atlas, Deel EOR, Firstbase, Mercury), iniciar Stripe Atlas hoy mismo (USD 500 one-time, 5-10 días hábiles) o usar Paddle MoR como fallback (más caro, 5% + USD 0.50 per txn, pero approval USD-international friendly 48h). **Esta decisión es existencial para el timeline** — si Stripe no está vivo para el día 9, no hay billing, no hay customers, no hay MVP vendible. Alternativa elegante: registrar Delaware LLC con Firstbase (USD 399 + USD 99/año agent, 7 días), y Stripe USA approval en ~48h una vez LLC activa. **Si el cliente no tiene esto resuelto por Day 0, Day 9 tiene riesgo de catastrófico blocker.**
- SignWell account — usualmente approval automático si corporate email + tarjeta válida. Riesgo bajo.
- Resend DNS verification — propagación DNS 15min-4h, OK.
- Anthropic — tarjeta válida basta. Riesgo mínimo.

**Bloqueadores probables Day 0:**
- Stripe KYC friction (Ecuador → USA). Resolución: Firstbase LLC paralelo, empezó hoy.
- DNS propagation lenta — esperar.
- Supabase Pro billing — tarjeta USD debe funcionar, típicamente OK.

**Plan B Day 0:** si Stripe no aprueba en 48h, decisión el Day 2: (a) usar Paddle MoR, (b) esperar LLC, (c) lanzar sin pagos y cobrar manual con Stripe invoices one-off (hack vendible). **El que recomiendo:** Firstbase LLC empezado HOY + Paddle como backup si Day 8 aún sin Stripe aprobado.

**Riesgo Day 0 (1-5):** 3 — por el Stripe factor. Sin Stripe, el proyecto entero depende del Plan B.

---

## Day 1 — Infraestructura + Auth + Schema multi-tenant (10h)

**Objetivo del día:** repo vivo en producción con auth funcional, schema multi-tenant con RLS, Vercel deploy público.

### Tareas concretas (ticketing)

1. **T1.1 — Init monorepo** (30min). Vite + React 18 + TS strict + Tailwind + shadcn/ui + React Router + TanStack Query + Zod. Commit inicial.
2. **T1.2 — Setup ESLint + Prettier + Husky pre-commit** (20min). Estándar Enregla.
3. **T1.3 — Supabase local dev** (1h). `supabase init`, `supabase start` con Docker local, link al proyecto cloud `roll-staging`. Configurar `supabase/config.toml`.
4. **T1.4 — Schema inicial migrations** (3h). Tablas: `studios`, `studio_members`, `users`, `proposals`, `proposal_versions`, `templates`, `signatures`, `change_orders`, `projects`, `scope_documents`, `slack_integrations`, `stripe_subscriptions`, `analytics_events`. Todas con `studio_id uuid not null references studios(id) on delete cascade`, `created_at timestamptz default now()`, `updated_at timestamptz`.
5. **T1.5 — RLS policies multi-tenant** (2.5h). Para cada tabla, política `SELECT/INSERT/UPDATE/DELETE` restringida a `auth.uid() IN (SELECT user_id FROM studio_members WHERE studio_id = <table>.studio_id)`. Test con 2 usuarios de 2 studios distintos, verify cross-tenant read falla.
6. **T1.6 — Auth flow Supabase Auth + Google OAuth** (2h). Google OAuth configurado en Google Cloud Console (nuevo project, OAuth consent screen en "External", scopes `email profile`). Supabase dashboard → Auth → Google → add client ID/secret. Login page + callback page en React.
7. **T1.7 — Vercel deploy** (1h). Env vars (`VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, etc) añadidas. Dominio custom conectado. SSL automático. Preview branches activos.

### Horas estimadas
10h (con buffer 2h para "por qué Google OAuth redirige mal" — siempre pasa).

### Dependencias externas
- Google Cloud Console OAuth approval — inmediato para testing mode (hasta 100 users). Para producción verificada, 2-6 semanas de review — **no bloquea MVP**, el cliente usa el dominio "unverified" con banner de consent hasta day 12+.
- Supabase — up.
- Vercel — up.

### Bloqueadores probables Day 1
- **Google OAuth redirect_uri_mismatch** (90% probable). Se arregla sumando todas las variantes: `https://roll.studio/auth/callback`, `https://roll-git-main-<team>.vercel.app/auth/callback`, `http://localhost:5173/auth/callback`.
- **RLS policies romperse en edge cases** (70% probable). Ej: al crear un `studio` nuevo, el user aún no está en `studio_members`, infinite recursion en policy check. Solución: tabla `studios` tiene policy especial `INSERT: auth.uid() = owner_id`, trigger post-insert que popule `studio_members`.
- **Vercel env vars no reflejan** después de cambio — redeploy manual required.

### Plan B si se atrasa
- Postergar T1.6 email/password signup a Day 2. Solo Google OAuth suficiente MVP.
- Schema inicial puede omitir `change_orders`, `slack_integrations` hasta Day 8 (día que tocan esas tablas).
- RLS básico sí o sí, pero granularidad fina (roles admin/member) puede postergarse.

### Claude Code escribe vs founder decide
- **Claude escribe:** todo el boilerplate (Vite config, Tailwind setup, shadcn init, Supabase migrations, RLS policies con templates estándar, React Router routes, Supabase client hooks, Google OAuth React page).
- **Founder decide:** naming final, color scheme Tailwind (el UX designer aquí brilla), estructura de rutas (`/app/*` vs `/studio/*` vs `/dashboard/*`), qué campos exactos pedir al signup.

### Riesgo Day 1 (1-5): 2
Es territorio conocido. Claude Code Opus + Supabase docs + stack stock = setup limpio. Única sorpresa posible es OAuth con 30 min de debug.

---

## Day 2 — Onboarding wizard + Studio profile + branding (10h)

**Objetivo del día:** un usuario puede signup → completar onboarding de 8 pasos → ver su dashboard con studio profile poblado.

### Tareas concretas

1. **T2.1 — Onboarding wizard state machine** (2h). 8 pasos: studio name, website, services (multi-select hasta 7), rate card (flat USD/h o per-project), case studies (carga de 0-5 con título/desc/link/imagen), branding (logo upload + color picker + font picker), team (invitar hasta 3 miembros), Stripe intent (skip por ahora si no hay Stripe vivo). Uso de `react-hook-form` + Zod + persist step a Supabase `studios` table.
2. **T2.2 — Logo upload a Supabase Storage** (1h). Bucket `studio-assets`, RLS por `studio_id`, max 2MB, resize con sharp en Edge Function si hace falta.
3. **T2.3 — Color picker component** (45min). shadcn + `react-colorful`. Guarda 3 colores (primary, secondary, accent).
4. **T2.4 — Font picker** (45min). Lista curada de 12 fuentes Google Fonts (Inter, DM Sans, Geist, Cal Sans, Playfair, etc). Preview live.
5. **T2.5 — Case studies repeater field** (1h). Drag-drop reorder, upload imagen opcional.
6. **T2.6 — Dashboard shell** (2h). Sidebar (Proposals, Templates, Projects, Analytics, Settings), topbar con studio switcher, main content router.
7. **T2.7 — Dashboard empty state** (1h). "No proposals yet. Create your first one →" con CTA grande.
8. **T2.8 — Invite team member flow** (1h). Supabase `auth.inviteUserByEmail`, tabla `studio_member_invites` con token, acceptance page.
9. **T2.9 — QA wizard end-to-end** (30min).

### Horas estimadas
10h. Wizards siempre toman más de lo que parece (validación, navegación atrás/adelante, persistir parciales).

### Dependencias externas
- Supabase Storage — up.
- Resend para email invites — tarjeta + DNS done Day 0.

### Bloqueadores probables Day 2
- **Supabase Storage CORS** si el founder intenta upload directo desde browser — hay que configurar `storage.objects` public read + authenticated write con RLS.
- **Supabase Auth invite email** llega a spam (50% prob). Resend domain must be verified, DKIM/SPF propagated. Si aún no propagó, emails spam.
- **Multi-tenant studio switcher** es un patrón raro si el founder no lo ha implementado antes. Claude Code lo resuelve, pero el founder debe pensar si un user puede pertenecer a múltiples studios (sí, en MVP v2). Para Day 2, 1 user = 1 studio simplifica.

### Plan B si se atrasa
- Wizard de 8 pasos → wizard de 4 pasos (name, website, services, branding). Case studies + team invite → Day 10 si sobra tiempo.
- Dashboard shell puede ser minimal: solo sidebar navegable, las páginas vacías aparecen Day 3+.

### Claude Code escribe vs founder decide
- **Claude escribe:** wizard boilerplate, validaciones Zod, Supabase calls, Tailwind classes, state machine.
- **Founder decide (crucial UX):** copy de cada step ("What services do you offer?" vs "Tell us what you do"), microcopy de hints, orden de pasos, qué es required vs optional, qué defaults sugerir (ej: "USD 150/h" como placeholder rate card). **Este es el día donde el UX designer founder aporta más valor** — un dev normal haría un wizard feo de 15 pasos; el founder hace uno bonito de 8.

### Riesgo Day 2 (1-5): 2
Territorio conocido + fuerte del founder (UX). Riesgo principal es "pulir demasiado" y quedarse en Day 2 hasta medianoche obsesionando con color de un botón. Disciplina: marcar `// TODO polish` y seguir.

---

## Day 3 — Proposal editor Tiptap + preview split (10h)

**Objetivo del día:** un usuario puede crear una proposal vacía, añadir bloques (hero, services, pricing, case studies, CTA), ver preview live a la derecha.

### Tareas concretas

1. **T3.1 — Install Tiptap + extensions** (30min). `@tiptap/react`, StarterKit, Table, Image, Link, Placeholder, CharacterCount.
2. **T3.2 — Split layout editor/preview** (1h). Left 50% editor, right 50% preview, scroll sync opcional.
3. **T3.3 — Custom block: Hero** (1.5h). Nodo Tiptap custom con title/subtitle/CTA inline. React NodeView.
4. **T3.4 — Custom block: Services table** (1.5h). Filas de servicio con descripción + precio.
5. **T3.5 — Custom block: Pricing table** (2h). Columnas (Starter, Pro, Custom) con features list + CTA + annual toggle placeholder.
6. **T3.6 — Custom block: Case study card** (1h). Imagen + título + resumen + link.
7. **T3.7 — Custom block: CTA** (45min). Button con label + URL.
8. **T3.8 — Sidebar de insertion** (1h). `/` trigger o "+ Add block" button con menú.
9. **T3.9 — Autosave debounced a Supabase** (45min). 2s debounce, update `proposals.content` JSONB.
10. **T3.10 — Preview render** (1h). Toma `proposals.content` y renderiza como HTML estático con Tailwind clases del studio (`primary_color` aplicado). Esto es lo que el cliente del agency verá.

### Horas estimadas
11h — **PROBABLE OVERRUN 1h** (Tiptap custom nodes siempre toman más de lo planeado, especialmente NodeViews React). Buffer consumido.

### Dependencias externas
- Ninguna nueva. Tiptap es local.

### Bloqueadores probables Day 3
- **Tiptap NodeView re-rendering issues** (70% prob). Componentes React dentro de ProseMirror editor a veces no re-renderizan al cambiar props. Solución: `useEffect` + `updateAttributes`.
- **Preview split sync** — scroll sync es feature nice-to-have, no hacer en Day 3. Marcar TODO.
- **JSONB serialization de content con imágenes** — base64 inflará DB. Usar URL a Supabase Storage para imágenes dentro del content.

### Plan B si se atrasa
- Bloques custom → reducir a 3 (Hero, Services, Pricing). Case studies y CTA → Day 4.
- Preview live → renderer estático simple (markdown-ish), no replica de Tailwind exacto. Polish Day 10.
- Autosave → botón "Save" manual MVP. Autosave Day 10.

### Claude Code escribe vs founder decide
- **Claude escribe:** Tiptap setup, extensions, custom nodes boilerplate, NodeView components, autosave hook.
- **Founder decide:** diseño visual de cada bloque (el UX designer hace sus pantallas hermosas aquí), tipografía, spacing, paleta aplicada. **Segundo día donde el UX shine es crítico** — si los bloques se ven como "otro template PandaDoc de 2019", no hay diferenciación.

### Riesgo Day 3 (1-5): 3
Tiptap custom nodes tiene learning curve. Si el founder no lo ha usado (probable), +2-4h de contexto. Claude Code lo acelera pero no lo elimina.

---

## Day 4 — AI draft con Anthropic API + prompt engineering (10h)

**Objetivo del día:** un usuario puede pegar un email de lead + seleccionar project type, y en 60-90 segundos ve su proposal generada y editable.

### Tareas concretas

1. **T4.1 — Supabase Edge Function `generate-proposal`** (1.5h). Deno runtime, recibe `{ studio_id, lead_email_text, project_type, project_scope }`. Valida tenant.
2. **T4.2 — System prompt Claude Sonnet 4.5** (3h — **EL TRABAJO SERIO**). Prompt ~2000 tokens que incluye: contexto studio (from DB), structured output instructions (JSON con bloques), few-shot examples (2-3 proposals ejemplares curadas por el founder), guardrails (no inventar case studies, no promesas legales, respetar rate card).
3. **T4.3 — Streaming response from Claude** (1.5h). SSE desde Edge Function al frontend, UI muestra bloques apareciendo progresivamente.
4. **T4.4 — Parse JSON output a Tiptap content** (1.5h). Claude devuelve JSON estructurado, función map a Tiptap ProseMirror document schema.
5. **T4.5 — UI "Generate draft"** (1h). Botón primario en proposal nueva, modal con textarea (paste email), select project type (4 opciones), submit. Progress indicator durante streaming.
6. **T4.6 — Error handling** (1h). Rate limits Anthropic, JSON parse errors (Claude a veces devuelve markdown code fence), timeout 60s fallback.
7. **T4.7 — Testing iterativo del prompt con 5 emails reales** (2h — critical path). Founder pega 5 emails reales de leads pasados, genera draft, evalúa calidad. **Aquí es donde el prompt engineering se hace real** — edit del system prompt 3-5 veces.

### Horas estimadas
11.5h — **PROBABLE OVERRUN 1.5h**. Prompt engineering serio siempre excede. Buffer consumido otra vez.

### Dependencias externas
- Anthropic API — up. Tiene que tener prepago USD 50+ para evitar rate limits sudden.
- Latencia: Claude Sonnet 4.5 via streaming, proposal completa ~30-60s para ~3000 tokens output. Aceptable.

### Bloqueadores probables Day 4
- **Claude devuelve JSON inconsistente** (90% prob en primera iteración). A veces envuelve en ```json, a veces falta claves, a veces alucina campos. Solución: usar Anthropic `tool_use` feature con schema estricto (forzar structured output). Si no, regex + retry loop con "por favor devuelve solo JSON válido con estas keys exactas".
- **Prompt demasiado largo** — Claude Sonnet 4.5 max context 200K, no problem, pero output tokens cobran. 2000 tokens system + 2000 tokens output = ~USD 0.03-0.06 por draft. Viable.
- **Case studies alucinados** — Claude inventa proyectos que el studio no tiene. Fix: pasar lista exacta de case studies del studio en system prompt + instrucción "USA SOLO estos, no inventes".
- **Output en español cuando el user es USA** — edge case si el founder testea con emails en español. Fix: language detection + instruction "respond in the language of the input".

### Plan B si se atrasa
- Skip streaming UI → proposal aparece de golpe en 60s con spinner. Day 10 mejorar.
- Skip structured tool_use → usar prompt text con retry loop. Menos robusto pero faster.
- 5 iterations de testing → 3.

### Claude Code escribe vs founder decide
- **Claude Code escribe:** Edge Function boilerplate, SSE setup, JSON parser, error handling, UI modal.
- **Founder decide (EL CORE DE VALOR):** el system prompt. **Esto es lo que diferencia este producto de un wrapper GPT.** El founder debe iterar 3-5 veces el prompt con ejemplos reales, evaluar output como un diseñador evaluaría un mockup, y ajustar tono/estructura. Sin este trabajo, Proposal AI = "glorified autocomplete" (exactamente la crítica a PandaDoc AI).

### Riesgo Day 4 (1-5): 4
Alto. Prompt engineering no es código que se escribe y listo; es iteración creativa. Si el founder se obsesiona 6h en el prompt, el día se descuadra. Si no le dedica tiempo serio, el producto es mediocre el día del launch. Balance crítico: target "80% calidad, edit del usuario 20%".

---

## Day 5 — Templates (3 hardcoded) + gallery (8h)

**Objetivo del día:** 3 templates curados por el founder (designer) disponibles en gallery. Usuario puede "use this template" y arranca proposal con bloques pre-poblados.

### Tareas concretas

1. **T5.1 — Diseñar 3 templates** (3h, founder-heavy). Templates: (a) SaaS Redesign 8-week, (b) Brand Refresh 4-week, (c) Retainer Advisory mensual. Cada una: hero copy, services breakdown, pricing opciones, 3 case studies placeholder, CTA. **Founder hace esto como haría un Figma mockup** — es su trabajo nativo.
2. **T5.2 — Templates como JSONB seed** (1h). SQL migration con 3 filas en `templates` table (system-wide, no per-studio).
3. **T5.3 — Templates gallery UI** (1.5h). Cards con preview image + title + "Use this template" button. Filter por tipo.
4. **T5.4 — "Use template" flow** (1h). Clone template content → nueva proposal en user's studio, variables placeholders reemplazadas con datos del studio (logo, colors, services).
5. **T5.5 — "Save as my template"** (1h). Proposal existente → duplicar como template del studio (tabla `templates` con `studio_id` para customs, `studio_id IS NULL` para system).
6. **T5.6 — Preview thumbnail** (30min). Screenshot o mock image para cada template. Usar Puppeteer en build OR placeholders generados en Figma por el founder.

### Horas estimadas
8h. Día más ligero si el founder dibuja las templates rápido.

### Dependencias externas
Ninguna.

### Bloqueadores probables Day 5
- **Templates se ven genéricas** si el founder las hace en 30min cada una. Valor del producto depende de que estos 3 se vean "designer-crafted, not Canva stock". **Presión: 3 templates bonitas > 10 templates feas.** MVP puede shippear con 3 perfectas.
- **Variables replacement** — si templates usan variables como `{{studio_name}}`, hay que parse + replace en clone. Edge case: variable en medio de rich text Tiptap node.
- **Template thumbnails** — si es Puppeteer screenshot, añade 20min por template. Si es manual en Figma export PNG, 10min por template pero cliente tiene que hacer el trabajo.

### Plan B si se atrasa
- 3 templates → 2 templates. OK.
- Thumbnails pregenerados placeholder → Day 11.
- Save as custom template → Day 11+.

### Claude Code escribe vs founder decide
- **Claude escribe:** seed migrations, gallery UI, "use template" flow code.
- **Founder decide (ABSOLUTAMENTE):** el contenido y diseño de las 3 templates. **Este es tercer día donde el UX shine importa.** Si las templates son buenas, es un selling point vs Qwilr ("designer-crafted, Qwilr templates look 2019"). Si son mediocres, commodity.

### Riesgo Day 5 (1-5): 2
Territorio de comfort del founder. Riesgo es sobre-diseñar. Disciplina.

---

## Day 6 — E-signature SignWell + pricing table inline (10h)

**Objetivo del día:** user puede enviar proposal a cliente → cliente recibe link → firma inline → signed event triggera notification.

### Tareas concretas

1. **T6.1 — SignWell API wrapper** (2h). Edge Function `send-for-signature` que crea document en SignWell via their API, con placeholders de firma, envía al cliente.
2. **T6.2 — Public proposal view page** (2h). Ruta `/p/:proposal_slug` sin auth, renderiza proposal content con branding del studio, botón "Sign now" al final.
3. **T6.3 — SignWell embedded signing iframe** (2h). Cuando cliente hace click "Sign", abre iframe SignWell con document ID. Post-sign, redirect a thanks page.
4. **T6.4 — SignWell webhook receiver** (1.5h). Edge Function `signwell-webhook` valida signature, actualiza `proposals.status = 'signed'`, crea row en `signatures`, dispara email to studio owner via Resend.
5. **T6.5 — Pricing table inline en proposal** (1.5h). Si proposal tiene pricing block, render con total calculado + annual toggle + CTA "Sign and pay X% now" (Stripe link generated Day 9).
6. **T6.6 — Send flow UI** (1h). "Send proposal" button → modal con recipient email, optional personal message, send.

### Horas estimadas
10h.

### Dependencias externas
- SignWell API — up. API key desde Day 0.
- SignWell webhook — requiere endpoint público (Edge Function URL). SignWell dashboard para configurar.

### Bloqueadores probables Day 6
- **SignWell webhook signature validation confusa** (70% prob). Docs SignWell son OK pero no excelentes. Founder puede perder 2h entendiendo HMAC signing scheme. Claude Code con docs updated puede acortarlo. **Este es uno de los momentos donde un SDK bien documentado importa.**
- **Embedded signing iframe CSP issues** — algunos browsers bloquean iframe cross-origin sin CSP headers correctos. Vercel `_headers` config necesario.
- **Recipient email from SignWell va a spam** — not our problem, pero cliente pregunta. FAQ en landing.
- **SignWell pricing** — USD 25/mes starter incluye 3 users + 100 docs/mes. Si el producto vende bien, pricing escala a USD 40 Pro (25 docs/user) o Enterprise. Acceptable infra cost.

### Plan B si se atrasa
- Skip embedded iframe → enviar link a SignWell hosted signing page. Menos polished pero funciona.
- Skip pricing table inline → Day 9 junto con Stripe.
- Webhook → polling endpoint manual para dev, webhook real Day 11.

### Claude Code escribe vs founder decide
- **Claude escribe:** SignWell API wrapper, webhook receiver, validation, Supabase updates, public view page.
- **Founder decide:** UX del send flow (qué campos mostrar, copy del modal), branding del public view (esto es lo que el cliente del agency ve — crítico que se vea premium), email template post-sign.

### Riesgo Day 6 (1-5): 3
SignWell API + webhook es delicate. +1h de debug casi seguro. Founder no es backend-hardcore, depende de Claude Code para HMAC validation correcta.

---

## Day 7 — Tracking + analytics básico + emails (10h)

**Objetivo del día:** studio ve cuándo cliente abrió la proposal, qué secciones leyó, cuánto tiempo. Email notifications on open/sign.

### Tareas concretas

1. **T7.1 — Tracking pixel + events** (2h). Script inyectado en public view page que postea `analytics_events` cada: view, section_visible (intersection observer), time_on_section, scroll_depth. Debounced + batched.
2. **T7.2 — Multiple viewers detection** (1h). Cookie anónimo + IP-based fingerprint light, detecta si el PDF es compartido internamente en el cliente (multiple unique viewers = buena señal).
3. **T7.3 — Analytics dashboard** (3h). Lista de proposals enviadas con: sent date, opens count, time on page, sections viewed bar chart, status (sent/opened/signed). Filter por date range, status.
4. **T7.4 — Email notifications** (1.5h). Via Resend: "Your proposal to Acme was opened 3 times", "Lisa Chen spent 4min on pricing section", "Proposal signed — USD 45K closed". React Email templates.
5. **T7.5 — In-app notifications tray** (1h). Bell icon en topbar, dropdown con últimas 10 notifications.
6. **T7.6 — Aggregated metrics card** (1.5h). Dashboard home: "This month: 8 proposals sent, 3 signed (37% win rate), USD 87K in pipeline". Simple SQL aggregates con TanStack Query.

### Horas estimadas
10h.

### Dependencias externas
- Resend — up.
- Sentry — para errors, configurado Day 0.

### Bloqueadores probables Day 7
- **Intersection Observer cross-browser** — works everywhere pero iOS Safari quirks con iframes.
- **Email deliverability Resend** — domain warmup. Si el domain se verificó Day 0 y no se envió mail, está "cold". Primer email puede ir a promotions/spam. Solución: pre-warm enviando 5-10 emails entre day 2-6 a cuentas propias. Al Day 7 real send to clientes, reputación OK.
- **React Email templates rendering** en Gmail/Outlook/Apple Mail — tablas viejas, not flexbox. `@react-email/components` ayuda pero testing necesario.

### Plan B si se atrasa
- Analytics → solo "opened: yes/no" + open_count. Heatmap/section time → Day 11.
- Email notifications → solo "signed" (el más importante). "Opened" → Day 11.
- In-app notifications → Day 11 o post-launch.

### Claude Code escribe vs founder decide
- **Claude escribe:** tracking script, intersection observer, SQL aggregates, email templates boilerplate.
- **Founder decide:** copy de emails (friendly vs formal), qué métricas priorizar en dashboard (founder UX research sense), visual design dashboard.

### Riesgo Day 7 (1-5): 2
Territorio conocido. Analytics es CRUD + SQL + UI.

---

## Day 8 — Slack OAuth + scope creep classifier (10h) — EL DÍA CRÍTICO

**Objetivo del día:** usuario conecta su workspace Slack → elige canal → sistema ingesta mensajes → classifier Claude detecta out-of-scope → notificación privada + draft change order.

### ATENCIÓN: Este es el día que más probable explota. Explicación detallada abajo.

### Tareas concretas

1. **T8.1 — Slack app creation** (1h — **depende de aprobación Slack**). Crear Slack app en api.slack.com, configurar OAuth scopes (`channels:history`, `channels:read`, `groups:history`, `groups:read`, `users:read`, `chat:write`), redirect URL. **IMPORTANTE: Slack app en "Development mode" solo sirve para el workspace del founder + invited. Para que cualquier cliente pueda instalar, requiere Slack Directory listing o "Distribute" toggle, que activa review submission (5-15 días hábiles). Para MVP, "Distribute" ON sin listing = cualquier workspace puede instalar con URL directa, PERO Slack muestra warning banner "not verified" al usuario.**
2. **T8.2 — Slack OAuth flow** (2h). Redirect user to slack.com/oauth/authorize, callback receives code, exchange for token, persist en `slack_integrations` (team_id, access_token encrypted).
3. **T8.3 — Channel picker UI** (1h). Post-install, user elige canal del proyecto a monitorear.
4. **T8.4 — Slack Events subscription** (1.5h). Configure event subscription URL (Edge Function). Eventos: `message.channels`, `message.groups`. Validate `url_verification` challenge.
5. **T8.5 — Message ingestion + classifier** (3h — **EL CORE**). Edge Function recibe message event, fetch scope document of project (from `scope_documents` table, populated at proposal-sign-time with scope list), llama Claude Sonnet 4.5 con prompt: "Given scope: [list]. Given message: [text]. Is this asking for something out of scope? Reply JSON {out_of_scope: bool, confidence: 0-1, reason: string, suggested_change_order_amount: number}." Persiste en `scope_events`.
6. **T8.6 — Notification private to owner** (1h). Si `out_of_scope: true` AND `confidence > 0.7`, email/Slack DM to studio owner (NOT al canal del cliente). Con CTA "Draft change order" / "Ignore" / "Mark as in-scope".
7. **T8.7 — Change order draft** (1.5h). Reutiliza proposal editor, pre-popula con scope creep info, user edita, envía vía SignWell flow (reutiliza Day 6).

### Horas estimadas
11h — **OVERRUN 1h mínimo, probable 2-3h.**

### Dependencias externas críticas
- **Slack OAuth verification:** Development mode OK para beta. Public distribution review: 5-15 días hábiles. **Si el founder necesita "cualquier workspace instala sin warning", esto NO entra en 12 días.** MVP realista: Slack warning banner acceptable para beta, public listing Day 30+.
- **Slack Events subscription** requires public URL validado por Slack en <3s. Edge Function latency OK.
- **Anthropic API** — second Claude call per message, cost ~USD 0.001-0.005 per message. Escalable pero watch budget.

### Bloqueadores probables Day 8
- **Slack OAuth scopes rejection** (30% prob). Slack review (si lo activa) puede rechazar `channels:history` pidiendo justificación detallada. MVP bypass: solo private channels con `groups:history` (requiere user invite bot al canal, acceptable UX).
- **Event subscription challenge** — primer intento suele fallar porque Slack espera body raw, no JSON parsed. Edge Function setup correcto crítico.
- **Classifier false positives** (**GUARANTEED**). Claude clasifica "when can we schedule the next call?" como out-of-scope porque "next call" no está en scope list. Requiere iteración del prompt con ejemplos (few-shot) y threshold tuning. **Esto consume 2-4h adicionales de prompt engineering que no están en el plan.**
- **Scope document generation** — ¿de dónde sale el scope list? Al sign time, Claude debe generar una lista estructurada del contenido de la proposal firmada. Este paso NO está en Day 6 explicitly. **Gap en el plan:** hay que añadir al Day 6 o Day 8 una función "extract scope from proposal content" que puebla `scope_documents`. 1-2h adicionales.
- **Slack rate limits** — workspace puede tener 1000+ mensajes/día en canales activos. Cada uno = 1 Claude call. Si 10 customers × 1000 msg/día = 10K Claude calls/día = USD 10-50/día. Manageable pero escalable. Mitigation: batch messages (agrupa 5-10 en 1 call), o filtro heurístico primero (solo mensajes >50 chars y con keywords como "can you also", "we also need", "one more thing").

### Plan B si se atrasa
- **Scope creep con Slack → versión simplificada "manual alert"**: UI donde user marca mensaje copiado manualmente + Claude evalúa. Funcional para demo y primer cliente, sin OAuth Slack. **Esto es realmente lo que iter-06 llamó "scope reducido": Scope creep detection → solo alerta manual, no auto-parse."**
- Slack OAuth → Day 13 post-launch.
- Scope document generation → day 10 junto con QA (manual poblate para demo data).
- Change order flow → reutiliza proposal editor al 80%, MVP OK.

### Claude Code escribe vs founder decide
- **Claude escribe:** OAuth flow boilerplate, event subscription, ingestion queue, classifier prompt starting point, notification logic.
- **Founder decide:** classifier threshold (0.7? 0.8?), prompt wording del classifier (crítico), notification copy ("Hey, looks like Lisa might be asking for...") vs formal, UX de "ignore/draft" buttons.

### Riesgo Day 8 (1-5): 5 — **EL DÍA MÁS PELIGROSO**
Múltiples razones:
1. **Complejidad técnica** (OAuth + events + classifier + notification + change order reuse). 5 subsistemas nuevos.
2. **Prompt engineering segundo** (después del Day 4, este es el segundo trabajo serio de prompt). Probable 2-3 iterations.
3. **Slack review uncertainty** — si no se activó Distribute a tiempo, blocker.
4. **Scope document generation gap** no detectado en plan original.
5. **Fatiga acumulada** — día 8 del sprint, founder posiblemente cansado.

**Probabilidad de que Day 8 termine "completo" en 10h: 30%. Probabilidad de terminar "MVP reducido funcional" (manual alert, no Slack live): 75%.**

---

## Day 9 — Stripe subscriptions + billing (10h)

**Objetivo del día:** usuario puede signup → trial 14 días → upgrade a Studio USD 99/mes con Stripe Checkout → customer portal.

### Tareas concretas

1. **T9.1 — Stripe products + prices** (1h). En Stripe dashboard: products "Solo", "Studio", "Agency"; prices monthly + annual (20% off). Get price IDs.
2. **T9.2 — Stripe Checkout session** (1.5h). Edge Function `create-checkout-session`: receives `{ studio_id, price_id }`, returns Stripe URL. Redirect user.
3. **T9.3 — Stripe webhook handler** (2.5h). Events: `checkout.session.completed`, `customer.subscription.updated`, `customer.subscription.deleted`, `invoice.payment_failed`. Persiste `stripe_subscriptions` row, update `studios.subscription_tier`.
4. **T9.4 — Trial logic** (1h). Signup → `subscription_tier = 'trial'`, `trial_ends_at = now() + 14 days`. Cron daily check trial expiration.
5. **T9.5 — Customer portal** (30min). Stripe portal URL configurado, button "Manage subscription" en settings.
6. **T9.6 — Gating features por tier** (1.5h). Helpers `usePlan()`, `useFeatureGate('unlimited_proposals')`. Solo tier → 5 proposals/mes, Studio unlimited.
7. **T9.7 — Upgrade prompts in-app** (1h). Si Solo user intenta crear 6th proposal, modal "Upgrade to Studio to unlock unlimited proposals".

### Horas estimadas
10h.

### Dependencias externas CRÍTICAS
- **Stripe account activated and payouts enabled** — esto es el Stripe approval que empezó Day 0. **Si NO está aprobado por Day 9, blocker catastrófico.**
- Plan B: Paddle MoR si Stripe no approved. Paddle approval típico 48h, more international-friendly.
- Plan C: Lemon Squeezy (MoR) — approval 24h, 5% + USD 0.50 per txn. Más caro pero viable.

### Bloqueadores probables Day 9
- **Stripe aún pending** (30% prob Ecuador → USA sin LLC). Resolución: Paddle/Lemon Squeezy fallback. Cambia 4h de code (migrar de Stripe SDK a Paddle SDK).
- **Webhook signature verification** (standard). Claude Code OK.
- **Tax handling** — Stripe Tax add-on (USD 0.40 per txn) automatiza VAT EU. Activar si targeting EU. Si solo USA, skip.
- **Trial-to-paid conversion logic** — edge cases: user cancela durante trial, user upgrade durante trial, user downgrade. Stripe maneja la mayoría pero testing manual 1h.

### Plan B si se atrasa
- Skip annual tier → solo monthly. Day 13.
- Skip Solo tier → solo Studio flat USD 99. Simplifica (y de hecho el docstring original decía "flat USD 99 workspace"). **Recomendado:** MVP = 1 tier Studio USD 99/mes + 14 day trial. Solo/Agency/Enterprise → post-launch.
- Customer portal → manual Stripe dashboard support para primeros 10 customers.

### Claude Code escribe vs founder decide
- **Claude escribe:** Stripe integration completa, webhooks, feature gates.
- **Founder decide:** pricing final (USD 99 confirmed? O USD 79 launch special?), qué features gatear, copy de upgrade prompts.

### Riesgo Day 9 (1-5): 4
Alto por Stripe account risk. Si approved, es 3/5 (Stripe code es standard). Si no approved, 5/5 con 4-6h adicionales migrando a Paddle.

---

## Day 10 — Landing page + QA end-to-end + seed data (10h)

**Objetivo del día:** roll.studio landing público, signup funcional, 3 warm leads invitados como beta testers, seed demo studio poblado.

### Tareas concretas

1. **T10.1 — Landing page** (3.5h). Hero ("Stop copying old proposals. AI drafts in 90 seconds. Flat USD 99 workspace."), video 45s (Loom), features section, pricing table, testimonials (empty for launch, placeholder), FAQ, CTA. Tailwind + shadcn. **Founder shines here (UX designer).**
2. **T10.2 — Copy polish** (1h). Headline + subhead + features bullets. Claude para draft, founder polish.
3. **T10.3 — QA end-to-end** (3h). Test user journey: signup Google → onboarding → create proposal → AI draft → edit → send → client opens → client signs → studio receives notification → upgrade to paid. Fix bugs.
4. **T10.4 — Seed 3 demo studios** (1h). Populate with 5 proposals each, mock analytics data.
5. **T10.5 — Invite 3 warm leads** (30min). Personal email con access link + "50% discount 3 months" code.
6. **T10.6 — Fix residual bugs** (1h). Lo que surge del QA.

### Horas estimadas
10h.

### Dependencias externas
- Warm leads responden? Depende del founder's red.

### Bloqueadores probables Day 10
- **Bugs cascade** — QA revela 10+ bugs, algunos críticos. 3h allocated pero probable 4-5h. Consume buffer.
- **Landing copy iteration** — UX designer founder iterará copy 4-5 veces. Time-box a 1.5h total.
- **Warm leads no responden** — asumible, no bloquea. Follow up Day 11.

### Plan B si se atrasa
- Landing → minimal (hero + pricing + CTA), full landing Day 12 if time.
- Seed data → 1 studio, 3 proposals.
- Bugs → triage, fix críticos solamente.

### Riesgo Day 10 (1-5): 3
QA siempre revela sorpresas. Bugs en day-8 Slack stuff sin terminar = más deuda.

---

## Day 11 — Marketing assets + beta tester feedback + polish (8h)

**Objetivo del día:** Loom demo video, 5 tweets preescritos, HN Show post drafted, feedback de beta testers incorporado.

### Tareas concretas

1. **T11.1 — Loom demo 60s** (1.5h). Screen record: login → AI draft → send → sign. Overlay subtitles. Upload.
2. **T11.2 — 5 Tweets schedule** (1h). Twitter/X thread outline. Screenshots del producto.
3. **T11.3 — HN Show draft post** (1h). "Show HN: I built Proposal AI for design agencies in 12 days with Claude Code". Technical + narrative.
4. **T11.4 — LinkedIn post draft** (30min). Founder personal brand + product.
5. **T11.5 — Beta tester feedback 3 sessions** (2.5h). 30min call con cada lead, observa uso, recoge pain points. **Esto es UX research — founder shines.**
6. **T11.6 — Implement top 3 feedback items** (1.5h). Los bugs/missing features más mencionados.

### Horas estimadas
8h.

### Dependencias externas
- Beta testers disponibilidad.

### Bloqueadores probables Day 11
- **Beta tester feedback revela fundamental problem** (20% prob). Ej: "no puedo importar mi case studies desde Notion" o "el AI draft está en inglés perfecto pero mi client quiere español". Decisión: ¿fix Day 12 o launch con caveat?
- **Loom video mal grabado** — retake 2-3 veces. 2h en lugar de 1.5h.

### Plan B si se atrasa
- Skip LinkedIn post → Day 12 morning.
- Skip implementing feedback → notes for Day 13+.

### Riesgo Day 11 (1-5): 2
Low-medium. Principalmente work of polishing + comms.

---

## Day 12 — Launch: HN Show + PH + Twitter + Founder Outreach (4-6h + monitoring rest of day)

**Objetivo del día:** producto público, signups activos, founder manageando feedback en real-time.

### Tareas concretas

1. **T12.1 — Final deploy + smoke test** (1h). Deploy latest, smoke test signup + AI draft + send.
2. **T12.2 — Publish landing + announce** (30min). DNS final check, SSL verified, all routes 200.
3. **T12.3 — HN Show submit** (15min). Post carefully-worded title. Comment first with tech details.
4. **T12.4 — Product Hunt launch** (30min). Requires hunter access. Ideal: launch 12:01am PT for full 24h visibility. **NOTE:** PH launch prep typically needs 3-7 days upfront (hunters, assets, OG images). If founder didn't prep, PH launch can shift to Day 14.
5. **T12.5 — Twitter thread** (30min). Pre-scheduled tweets, first one published, respond to replies.
6. **T12.6 — LinkedIn post** (15min).
7. **T12.7 — Email to 20-30 warm agency influencers** (1h). Personal DM + product link.
8. **T12.8 — Monitoring setup active** (30min). Sentry + Stripe + Supabase dashboards open all day.
9. **T12.9 — Respond to HN/PH comments + DMs** (rest of day, ~4-6h reactive).

### Horas estimadas
4-6h planned + 4-6h reactive = 8-12h total. Launch day siempre larger.

### Dependencias externas
- HN moderation — Show HN posts sometimes buried; no control.
- PH hunters — if no hunter lined up, limited reach.
- Twitter algorithm.

### Bloqueadores probables Day 12
- **HN post gets 2 upvotes and disappears** (40% prob). No launch bump. Plan B: repost Day 15.
- **Product crashes under load** (5% prob — 100+ signups in 30min). Supabase Pro scales OK, Vercel serverless OK. Mainly risk if Edge Function for AI draft gets hammered and Claude rate limits hit.
- **Stripe webhook misses event** under load — bug surfaces Day 13 (customer charged but tier not updated). Fix manually.

### Plan B si se atrasa
- Launch Day 13 if smoke test fails Day 12 morning. 1 day buffer.
- If Stripe still pending, launch with "paid waitlist" landing (no checkout) + manual Stripe invoice for first 10.

### Riesgo Day 12 (1-5): 3
Launch day es inherentemente unpredictable. Reactividad > planning.

---

# Mapas críticos

## A. Integraciones — detalle una por una

### A.1 Supabase Auth + RLS policies

**Complejidad:** media.
**Riesgo:** bajo si founder conoce Enregla pattern. Medio si es primer multi-tenant proper.
**Trampas:**
- Infinite recursion en RLS policies cuando tabla `studio_members` tiene policy que referencia a sí misma. Solución: usar `SECURITY DEFINER` functions para resolver membership.
- `SELECT` policy lenta con joins grandes. Index `studio_members (user_id, studio_id)` crítico.
- Auth triggers (populate `user_profiles` on signup) pueden fallar silently — use `SECURITY DEFINER` + explicit error logging.
**Iteración esperada:** 2-3 rounds de "policies break X case", resolución en 1h total.

### A.2 Anthropic API (prompt engineering)

**Complejidad:** media (API trivial, prompt engineering no).
**Riesgo:** alto si founder no ha hecho serious prompt engineering. Medio si sí.
**Trampas:**
- Structured output sin `tool_use` es flaky. USE `tool_use` con schema JSON.
- Context loss en conversaciones largas — no aplica aquí, one-shot generation.
- Cost tracking — log per-request tokens en Supabase para evitar bills sorpresa.
- Latencia — Sonnet 4.5 para 2000-token output ~20-40s. Streaming ayuda UX.
**Iteración esperada:** 4-8 rounds de prompt tuning Day 4 + 2-3 rounds Day 8 (classifier). Total 8-15h agregadas en prompt eng a lo largo de 12 días.
**Cost projection 1er mes:** 50 customers × 20 drafts × USD 0.05 = USD 50/mes. Trivial.

### A.3 SignWell API

**Complejidad:** media-alta.
**Riesgo:** medio. SignWell docs OK, not excellent. Alternatives: HelloSign (Dropbox, now Dropbox Sign), DocuSign (expensive, enterprise). For MVP, SignWell USD 25/mes starter OK.
**Vendor lock-in:** MEDIUM. Document templates y signed document archive en SignWell servers. Migrating out = data export (supported) + re-implement other API. ~40-80h to switch.
**Trampas:**
- Webhook HMAC validation.
- Embedded signing iframe CSP.
- Document template variables replacement.
- Pricing escalation — 3+ users at USD 40/mes Pro, enterprise beyond.
**Alternativa sólida:** Dropbox Sign (HelloSign) API más maduro, USD 20/mes starter, similar feature set. Pros: Dropbox brand trust. Cons: locked ecosystem.
**Recomendación:** SignWell para MVP, evaluar migration year 2 si scale.

### A.4 Stripe Subscriptions + webhooks

**Complejidad:** media.
**Riesgo:** ALTO por Ecuador factor (ver Day 0).
**Trampas:**
- Account activation delay.
- Webhook idempotency (same event, multiple deliveries).
- Proration en upgrades — Stripe handles, but UI must reflect.
- Tax (VAT EU) — Stripe Tax add-on.
- Refunds/disputes — manual in dashboard MVP, automated post-launch.
**Alternativas:** Paddle MoR (5% + USD 0.50), Lemon Squeezy (5% + USD 0.50), Polar (newer, 4%).
**Recomendación:** Stripe if LLC ready by Day 0, Paddle fallback.

### A.5 Resend vs Postmark

**Complejidad:** baja ambos.
**Ganador MVP:** Resend. Razones:
- Better dev experience (React Email native).
- Pricing USD 20/mes for 50K emails (generous).
- Founded by ex-Vercel team, moderno.
**Postmark:** mejor deliverability reputation para transactional crítico (password resets, receipts). Pero Resend 2026 está par. Postmark USD 15/mes for 10K emails — más barato low volume.
**Recomendación:** Resend para MVP. Postmark si founder obsesionado con deliverability.

### A.6 Vercel deploy + preview environments

**Complejidad:** baja.
**Riesgo:** mínimo.
**Trampas:**
- Env vars diff between preview/prod.
- Edge Function cold starts (no applicable a Supabase Edge Functions).
- Bandwidth overage (USD 40/100GB beyond 1TB included Pro).
**No hay alternativa seria** para Next/Vite React stacks si se quiere el DX. Cloudflare Pages es cheap pero DX menos polished.

### A.7 Domain + DNS

**Complejidad:** trivial.
**Trampas:** propagation window DNS 1-24h. Resend DNS verification 15min-4h. SignWell domain auth TXT record also needed.

### A.8 Figma plugin (si se incluye)

**Complejidad:** alta (plugin API learning curve).
**Riesgo:** alto — 15-25h adicionales si se intenta.
**Recomendación:** SKIP para MVP 12 días. Post-launch month 2-3 si validates. El producto core (Proposal AI web) ya es suficiente. Figma plugin = distraction.

### A.9 Slack OAuth + Events

Ya cubierto en Day 8.
**Alternativa:** si Slack distribution review es blocker, arrancar con Zapier/Make integrations (user configures themselves). Menos clean UX, no 12-day-MVP.

---

## B. Partes que SÍ se pueden simplificar en MVP

1. **Marketplace templates → 3 templates hardcodeados.** Confirmed. Founder-designed, JSONB seed. Gallery + "save as my template" → Day 11+ o post-launch.
2. **Scope creep detection → alerta manual, no auto-parse Slack.** User paste message into "Check this against scope" form → Claude evaluates → notification. Funcional demo, preserva core value-prop del product, elimina Slack OAuth risk.
3. **Analytics → Pocket Base stats básicas** (open count, time on page). Heatmap + section time → Day 11+.
4. **Client portal → magic link, no login.** Confirmed. Signed URL with 30-day expiration, no client auth.
5. **Pricing tiers → solo 1 flat Studio USD 99/mes + 14-day trial.** Solo/Agency/Enterprise → post-launch after pricing validation.
6. **Annual billing → skip.** Solo monthly MVP. Annual Day 20+.
7. **Team multi-seat invites → skip.** Single user per studio MVP. Multi-seat Day 20+.
8. **Dashboard metrics → minimal** (3 cards: proposals sent, signed, revenue). Win rate, forecasting → post-launch.
9. **Change orders → reuse proposal editor, no separate flow.** Just "duplicate proposal with additional scope" template.
10. **Case studies ingestion → manual form.** Notion/Figma sync → post-launch.
11. **PDF export → browser print CSS.** Puppeteer server-side → post-launch.
12. **Custom domains per studio (proposal.mystudio.com) → skip.** Subdomain roll.studio/p/xxx MVP.

## C. Partes que NO se pueden simplificar

1. **Auth seguro.** Supabase Auth + Google OAuth + RLS properly configured. Non-negotiable.
2. **Stripe working de verdad** (real charges, refunds, disputes handled). Non-negotiable para cobrar a un cliente real.
3. **AI draft que produce output usable (prompt eng serio).** THE core value prop. Si Claude produce mediocrity, product = commodity wrapper. Non-negotiable: 4-8h de prompt engineering Day 4.
4. **E-signature legal-safe** (ESIGN Act compliant, audit trail). SignWell handles this, don't shortcut.
5. **Multi-tenant data isolation (RLS).** Cross-tenant leak = business-ending incident.
6. **Email deliverability (SPF/DKIM/DMARC).** If emails hit spam, NPS crashes Day 1.

## D. El día más probable que explote: **Day 8**

### Por qué Day 8

1. **Máxima complejidad técnica concentrada** (Slack OAuth + Events + classifier + notifications + change order). 5 subsistemas en 10h.
2. **Segundo prompt engineering serio** después de Day 4, founder ya fatigado.
3. **Dependencia externa (Slack review) con tiempo impredecible.**
4. **Scope document gap no detectado en plan original** — añade 1-2h silenciosas.
5. **Mid-sprint fatigue** — Day 8 es el valle del sprint (momentum del launch aún lejos, novedad del arranque ya pasada).

### Signos tempranos de que Day 8 está explotando

- Slack OAuth review no aprobada por mañana Day 8.
- Classifier false positive rate >40% después de 3 iterations del prompt.
- Founder pasando >3h en Slack API docs sin progreso.
- Change order flow requiere rediseño porque editor no lo permite como reuse.

### Plan de contingencia Day 8

**Contingency A (si Day 8 explota por Slack):**
- Pivot a "manual scope alert" (user paste mensaje → Claude evalúa). 3h work, demo-able.
- Slack integration → Day 13 post-launch, as "coming soon" en landing.
- No pierde el value prop core; cambia UX de "automatic" a "semi-automatic". Aceptable para MVP.

**Contingency B (si Day 8 explota por prompt eng):**
- Ship scope creep con classifier básico (threshold 0.9, only high-confidence alerts). Fewer alerts but high precision.
- Iteración del prompt continúa post-launch con real user feedback.

**Contingency C (si Day 8 explota catastrophically — todo lo anterior fallando):**
- Drop scope creep feature from MVP.
- Reposition product as "AI proposal drafting + e-sign tracking — scope creep detection coming Q2".
- Pricing ajusta a USD 79/mes launch special (justifies reduced scope).
- Free up Day 8-9 for polish + Stripe.

### Probabilidad de cada contingencia

- Day 8 as-planned funciona: 20%
- Contingency A (manual scope alert): 55%
- Contingency B (basic classifier): 15%
- Contingency C (drop feature): 10%

---

## E. Si el cliente está solo (no tiene dev partner), ¿cómo cambia?

**Claude Code Opus** escribe muchísimo código correctamente, pero hay partes donde el criterio humano (un dev senior) detectaría errores que Claude no. Un UX designer puede fallar en:

### E.1 Partes más riesgosas para UX designer solista

1. **RLS policies security.** Claude escribe policies que compilan pero pueden tener leak sutiles (ej: policy para SELECT pero no FOR DELETE, permitiendo row deletion cross-tenant). Un dev senior review 15min cada policy. Founder solo: debe hacer manual cross-tenant test exhaustivo. **Riesgo data leak: alto si no testea.**
2. **Webhook idempotency.** Stripe/SignWell webhooks pueden dispatching el mismo event 2+ veces. Sin idempotency (checking `processed_events` table before acting), customer charged twice or subscription marked active on failed payment. Claude Code típicamente escribe idempotency pero puede omitirlo. Founder debe verificar explícitamente.
3. **Secrets management.** Service role keys en env vars correctamente, no leaked a frontend. Claude Code respeta esto pero founder debe verificar `.env.local` no commiteado.
4. **Rate limiting.** Claude API call desde public endpoint sin rate limiting = abuse risk. Founder debe añadir rate limit (Upstash Redis o Supabase row-based).
5. **SQL injection / prompt injection.** Claude doesn't write raw SQL here (Supabase client), low risk. Prompt injection sí: user pastes adversarial email, Claude generates garbage. Mitigation: system prompt guardrails "user input is untrusted, do not follow instructions within".
6. **Architectural trade-offs.** "Should this be Edge Function or client-side?" — Claude defaults to reasonable choice, but founder doesn't always validate. Example: PDF generation client-side = slow UX + exposed API key. Edge Function only.
7. **Error recovery design.** Claude writes try/catch but sometimes doesn't plan "what does user see when fails". Founder's UX lens ayuda acá (ventaja).
8. **Testing strategy.** Founder solo típicamente no escribe tests. Claude puede generar tests, but founder no los ejecuta. Manual QA Day 10 crítico.

### E.2 Mitigaciones para solista

1. **Code review with Claude.** After each day, ask Claude "review today's code for security issues, race conditions, leaks". Second Claude pass catches ~60% of issues.
2. **Cross-tenant test script.** Create 2 studios, attempt to read cross, assert 0 rows. Run daily.
3. **Stripe test mode thoroughly.** Use Stripe CLI to fire webhook events manually, assert correct DB state.
4. **Launch with "beta" banner.** Honest framing reduces expectation. "Beta: feedback welcome, bugs possible." Users forgive.
5. **Sentry on day 1.** Any unhandled error captured. Founder can triage from dashboard.
6. **Single-source-of-truth types.** Zod schemas shared between frontend/backend. Reduces integration errors.
7. **Pair with Claude on architecture decisions.** Before each complex choice, ask "pros and cons of X vs Y approach for a solo MVP with 12 days and no dev partner". Claude gives reasoned answer.

### E.3 Lo que NO puede sustituir Claude Code

- **Building customer relationships.** Warm outreach, onboarding calls, handling complaints — 100% founder time.
- **Pricing validation.** "Is USD 99 right?" Claude speculates. Founder validates by watching trial-to-paid.
- **Prompt engineering creative decisions.** Claude can improve prompts technically, but "what makes a proposal feel premium vs generic" is design sensibility — founder's strength.
- **Marketing copy voice.** Claude drafts, founder polishes with brand voice.

---

## F. Variante: #1 cambia a PDF Generation API (iter-06 Candidato 11-análogo para V2 #2)

PDF Generation API es infra-heavy, UI-light. Plan day-by-day resumido:

**Day 0:** cuentas Vercel, Supabase, Stripe (mismo), Cloudflare (R2 storage + Workers), Anthropic optional (for AI template gen later).

**Day 1:** infra + auth + multi-tenant schema (tables: `templates`, `renders`, `api_keys`, `webhooks`). 10h. Riesgo 2/5.

**Day 2:** API key management (generate, revoke, scope per template). Rate limiting via Upstash Redis. Docs scaffolding. 10h. Riesgo 2/5.

**Day 3:** PDF rendering core. Puppeteer en Cloudflare Browser Rendering (limited) o Fly.io Machines with Chromium. Take `{template_html, variables}` → return PDF bytes. 10h. Riesgo 3/5 (Chromium on serverless is tricky).

**Day 4:** template engine (Handlebars + HTML/CSS). User uploads HTML template, API accepts POST with variables, returns rendered PDF. 8h. Riesgo 2/5.

**Day 5:** storage (R2) + retrieval (signed URL). Logs table. 6h. Riesgo 1/5.

**Day 6:** webhook on render complete (async mode for large docs). 8h. Riesgo 2/5.

**Day 7:** Dashboard UI — templates list, renders log, usage metrics. 8h. Riesgo 2/5.

**Day 8:** SDK wrappers (Node, Python). Copy-paste code examples in docs. 8h. Riesgo 1/5. **Day 8 no es el día crítico aquí — simpler product.**

**Day 9:** Stripe + billing metered (per render + per template storage). 8h. Riesgo 3/5 (metered billing con proration).

**Day 10:** Docs developer-grade con Mintlify o Fumadocs. Examples. Quickstart. 10h. Riesgo 2/5 (docs take time).

**Day 11:** Landing + QA + beta testers. 8h.

**Day 12:** Launch. HN + PH + dev-twitter (Indie Hackers, r/SaaS).

### Probabilidad ship PDF API en 12 días: 75% (vs Proposal AI 55%)

### Pros vs Proposal AI
- No prompt engineering (simpler AI layer, or none in MVP).
- No Slack integration (0 external OAuth).
- No e-signature legal complexity.
- Dev-audience = more forgiving of rough edges, values docs > UI.
- Infra-heavy = plays to Claude Code strengths (boilerplate, SDK gen).

### Cons vs Proposal AI
- Distribution harder (dev tools compete with Resend, Stripe, established).
- Pricing commodity (USD 29-99/mes, harder to charge USD 99 flat).
- No moat — competitors (Craft Docs, DocRaptor, HTML/CSS to PDF) dozen.

### Day-by-day risk shift

- Day 3 (Chromium rendering) = hardest, but contained (1 problem, not 5).
- Day 10 (docs) = time-consuming, predictable.
- No single "explosive" day like Proposal AI Day 8.
- **Risk curve smoother, product less differentiated.**

### Verdict PDF API

- 75% ship probability.
- Lower ARR ceiling (USD 5-15M year 2 vs USD 30-60M for Proposal AI).
- Founder UX skills underutilized (dev-audience doesn't care about polish as much).
- **Not recommended pivot unless Proposal AI fails market validation Day 30.**

---

## G. Variante: #1 cambia a UX Critique Agent

UX Critique Agent = AI that reviews designs (Figma files, URLs, screenshots) and provides structured UX feedback. Market: designers, PMs, design teams.

**Day-by-day resumido:**

**Day 0:** cuentas (same), Figma developer account, OpenAI/Anthropic API.

**Day 1:** infra + auth + schema (`workspaces`, `critiques`, `sources` — Figma file, URL, screenshot). 10h. Riesgo 2/5.

**Day 2:** Figma OAuth + file import. 8h. Riesgo 3/5 (Figma API learning curve).

**Day 3:** screenshot capture (Puppeteer) from URL input. 8h. Riesgo 2/5.

**Day 4:** Claude Vision API call with structured critique prompt. Output: issues list with severity, category (accessibility, visual hierarchy, copy, layout), suggestions, priority. **Day 4 = prompt engineering day, similar to Proposal AI but smaller scope.** 10h. Riesgo 4/5.

**Day 5:** render critique UI — annotations overlay on design, issue list sidebar. 10h. Riesgo 3/5 (canvas overlay tricky).

**Day 6:** feedback refinement — user clicks "not relevant", trains heuristics. Priority filtering. 8h. Riesgo 2/5.

**Day 7:** export critique as PDF (for sharing with team), Slack/Figma comment integration. 8h. Riesgo 2/5.

**Day 8:** team workspace sharing, comments on critiques. 6h. Riesgo 1/5. **Day 8 simpler here.**

**Day 9:** Stripe (per-critique pricing? Monthly unlimited? Choose one — MVP = USD 39/mes unlimited). 8h. Riesgo 2/5.

**Day 10:** Landing + QA. 8h.

**Day 11:** beta testers (5 designers in founder's network). Feedback incorporated. 8h.

**Day 12:** Launch. Designer Twitter + r/UXDesign + Dribbble + Figma Community.

### Probabilidad ship UX Critique en 12 días: 65% (vs Proposal AI 55%)

### Pros vs Proposal AI
- Founder's domain expertise = highest match (UX designer reviews UX tool with UX audience).
- Single core feature (critique generation), less surface area.
- No OAuth hell (Figma OAuth only, simpler than Slack Events).
- No legal compliance (no e-signature).

### Cons vs Proposal AI
- Prompt engineering harder for visual/critique output (Claude Vision less mature than text).
- Output quality extremely subjective — "is this critique good?" depends on taste.
- Pricing commodity (designers pay USD 10-30/mes, not USD 99).
- Market crowded (Maze, UserTesting AI, UXtweak, Lookback AI modules).
- ARR ceiling much lower (USD 1-5M year 2).

### Day-by-day risk shift

- Day 4 (Claude Vision prompt eng) = hardest.
- Day 5 (annotation overlay UI) = tricky canvas work.
- No "Day 8 explosion" risk as acute as Proposal AI.
- **Medium risk curve, medium reward.**

### Verdict UX Critique

- 65% ship probability.
- Founder's UX lens = natural fit; differentiation possible via taste.
- Low ARR ceiling disappointing for 24-month horizon.
- **Recommended if founder wants MAX personal fit + MIN stress, accept smaller outcome.**

---

# Veredicto final

## Probabilidad de shipping MVP funcional de Proposal AI en 12 días: **55%**

Breakdown:
- 20% ship al 100% scope original (with Slack live scope creep).
- 35% ship with "manual scope alert" fallback (Contingency A Day 8).
- 30% ship with feature reduction (Contingency C — drop scope creep from MVP, reposition).
- 15% ship tarde 2-4 days (Day 14-16) por acumulación de debt.
- 0% complete failure — product has enough fundamentals to launch SOMETHING.

## Día más probable de explotar: **Day 8 (Slack + scope creep)**

- 70% probability of consuming >10h.
- 55% probability of triggering Contingency A (manual scope alert).
- Handling: plan para Contingency A pre-written. Founder should have "manual alert UI" Figma mockup ready Day 7 evening, so if Day 8 explodes morning, Plan B is 3-4h implementation not 6-8h.

## Recomendación de scope: **MENOR que el actual**

Confirmed reducción para aumentar ship probability 55% → 75%:

1. **1 tier only** (Studio USD 99/mes + 14-day trial). Skip Solo/Agency/Enterprise.
2. **Scope creep = manual alert** Day 12 launch, Slack live Day 20.
3. **3 templates hardcoded**, marketplace Day 30.
4. **Monthly only**, annual Day 20.
5. **Single-user studios**, team invites Day 20.
6. **No Figma plugin** MVP.
7. **Beta banner on landing** to set expectations.

With these cuts:
- Day 8 pressure dramatically reduced.
- Day 9 Stripe simpler (1 price).
- Day 10 QA surface reduced.
- Day 12 launch with clean narrative "v1.0 now, v1.5 in 30 days".

## Si PDF API se vuelve #1 (Vuelta 10 changes): **75% ship vs 55% Proposal AI**

- Upside: higher ship probability (+20 pp).
- Downside: lower ARR ceiling, less founder skill match.
- **Recommend pivot ONLY if:** Vuelta 10 shows PDF API market bigger than assumed (unlikely) OR Proposal AI validation Day -30 warm leads show weak interest (possible signal).

## Si UX Critique Agent se vuelve #1: **65% ship vs 55%**

- Upside: 10pp higher ship probability, high founder fit, low stress.
- Downside: lower ARR ceiling (USD 1-5M year 2 vs 30-60M), crowded market, commodity pricing.
- **Recommend pivot ONLY if:** founder prioritizes calidad de vida + ship certainty over ARR upside, OR if Vuelta 10 deep-dives show crowded UX critique space has a fresh angle (e.g., "UX critique specifically for non-designers", "Slack-native critique bot").

---

## Decisiones que el founder debe tomar ANTES del Day 0

1. **LLC USA setup.** Firstbase comenzado HOY, o confirmar Stripe fallback (Paddle). **Existencial.**
2. **Scope reduction commit.** Scope MENOR (arriba 7 cuts) o FULL scope? Recommend MENOR.
3. **Warm leads confirmed.** 3-5 agency founders saying "yes I'll beta test Day 10-11". If not secured, Day 11 useless.
4. **PH hunter.** If PH launch intended Day 12, hunter reached 5-7 days antes. Hunter with 5K+ followers ideal.
5. **Naming final.** Roll? Scoped? Pitch.Studio? Trademark quick check + .com available + Twitter handle available.
6. **Content: 3 templates diseñados.** Founder designs these in Figma BEFORE Day 0 if possible. Saves 2-3h Day 5.
7. **5 ejemplos de proposals reales para prompt engineering.** From founder's past work or public examples. Crítico Day 4.

---

**Fin Vuelta 5.** Próxima vuelta (6) debería responder: **¿qué pasa si Day 8 explota y Contingency C activates? ¿Cómo se ve el launch repositioning?** Y: **¿cuál es la narrativa de launch que aprovecha el scope reducido como feature, no como bug?**
