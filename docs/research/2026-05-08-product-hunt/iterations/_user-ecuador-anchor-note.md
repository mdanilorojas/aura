# Nota del cliente al final de V10 (cambio dramático de criterio)

> "PDF API no es una idea virgen. Ya existen PDFMonkey, DocRaptor, API2PDF, APITemplate, Adobe PDF Services, react-pdf, etc. PDFMonkey ya ofrece generación por API con templates y JSON; sus planes van de free/€5/€15/€60/€300 según volumen. DocRaptor y API2PDF también atacan HTML-to-PDF para developers. Al final mira una cosa, el producto debe vivir en Ecuador, es algo importante, evaluar de nuevo una ronda extra más y dale con todo hasta acabar el análisis."

## Dos correcciones críticas

### 1. PDF API queda MUERTO
El cliente identifica competidores directos con pricing agresivo que V4 (market scan) no destacó con la dureza debida:
- **PDFMonkey** — free/€5/€15/€60/€300 con templates + JSON
- **DocRaptor** — HTML-to-PDF para devs
- **API2PDF** — commodity HTML-to-PDF
- **APITemplate.io** — templates + API
- **Adobe PDF Services** — enterprise
- **react-pdf** (OSS) — wrapper dev
- **Bannerbear** — anunció multi-page PDF Q2-Q3 2026 (V3 lo identificó)

El pricing floor (€5) mata el modelo propuesto USD 19/49/149/399. El "Resend for PDFs" no es un gap real — es un nicho cubierto por varios jugadores con distinto posicionamiento.

**Implicación**: Vuelta 10 falló en declarar MUERTO al PDF API. V11 debe corregir.

### 2. El producto DEBE vivir en Ecuador
Requerimiento nuevo, no-negociable. Esto cambia el marco completo del ejercicio.

**Qué implica "vivir en Ecuador"**:
- Razón social EC o equivalente operable desde EC (no requiere Stripe USA LLC obligatorio)
- Buyers pueden ser globales, pero la empresa operativa está en EC
- Cobros pueden ser USD globales (Stripe Atlas EC + Paddle MoR + Lemon Squeezy son válidos) pero el corazón del negocio es local
- Ventaja: conocimiento regulatorio EC, red local, idioma, menor costo operativo
- Desventaja: fricción cross-border, distancia de mercados globales, falta de network USA/EU

**Qué candidatos sobreviven a "vivir en EC"**:
- ✅ **Vertical AI Compliance LATAM** — naturalmente EC/LATAM-anchor
- ✅ **Combinación D (Shopify + Radar al contador EC)** — EC puro
- ✅ **LOPDP DPOaaS (pivoteado)** — EC/LATAM con triple-wedge
- ✅ **Enregla Multi-Sede** — EC puro, ya existe en la red del cliente
- ✅ **ATS-as-a-Service / Radar SRI** — EC puro
- ✅ **ARCSA farmacias** — EC puro
- ⚠️ **Proposal AI agencies** — viable EC-based pero compite en mercados USA/EU sin audience
- ⚠️ **UX critique agent** — viable EC-based pero compite sin audience + Vercel Agent ya hiere
- ⚠️ **Designer Pack MCP** — viable como hedge gratis desde EC
- ❌ **PDF API** — ya cubierto por incumbentes con pricing agresivo

## Qué debe hacer V11

1. **Matar PDF API** con honestidad — incluir en descartados con justificación
2. **Re-ranking con anchor EC-first** — el Top 3 debe preferir candidatos EC-fuertes
3. **Global USD como opción secundaria o como wedge de un producto EC** (ej: LOPDP EC primero → Perú + Chile después → eventualmente USA SMB privacy)
4. **Revalidar Combinación D, LOPDP y Vertical AI Compliance LATAM** como los candidatos más robustos bajo este lens
5. **No descartar del todo un hedge global** (Designer Pack MCP o Proposal AI) pero como #3 hedge, no como #1

## Qué debe entregar V12 (reemplaza V10)

Los 4 archivos finales pero ahora con el Top 3 EC-first. Mismos requerimientos que V10 pero bajo el nuevo anchor.
