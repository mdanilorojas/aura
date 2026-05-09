# Iteración 09 — Stress Test / Red Team

**Fecha:** 2026-05-08
**Propósito:** Matar ideas antes de que fracasen en el mundo real. Para cada uno de los 11 candidatos (8 supervivientes + 3 pivots globales de iter-07), escribir el mejor argumento de por qué VA A FRACASAR. Si sobrevive, top 3 final. Si no, descarte.
**Sesgo:** adversarial. Primera persona como inversionista escéptico con 50 startups muertas en el portafolio. Cero consenso, cero amabilidad.
**Framework por candidato:**
- A. El pitch de refutación (500-800 palabras).
- B. Veredicto (SOBREVIVE / HERIDO / MUERTO).
- C/D/E. Insight salvador / pivote de rescate / razón de muerte.
- F. Dimensión ejecución UX/UI designer solista.

---

## Candidato 1 — LOPDP-in-a-box

### A. El pitch de refutación

Déjame contarte por qué esta idea me huele a cementerio.

Primero, el dolor. Sí, la SPDP sancionó a LIGAPRO y FEF en diciembre de 2025. USD 454K, gran titular, muy citable. Pero pregunta: ¿cuántas sanciones van en mayo 2026? Dos. DOS. En 5 meses. Si la SPDP sanciona 2 empresas por año, tu "urgencia regulatoria" es más parecida a "lotería en la que todos teóricamente podrían ganar" que a "miedo real en el estómago del CEO". El CFO de una PyME ecuatoriana con facturación USD 2M mira LIGAPRO (federación pública, caso político, target obvio) y piensa "a mí no me va a pasar, yo soy un negocio de construcción en Ambato". Y estadísticamente tiene razón. La probabilidad de una sanción en un año cualquiera para una PyME random es <0.01%. Estás vendiendo un seguro contra un riesgo que el cliente no percibe.

Segundo, el buyer. Hablas de CEO + CFO + Gerente Legal con ciclo de 3-6 semanas. Pero el buyer real es **el abogado externo de la empresa**, y ese abogado **es tu competencia directa**, no tu canal. Cada abogado que firme con tu startup está firmando su propio desempleo: si el SaaS hace el Registro de Actividades + DPIAs + contratos, ¿para qué necesita la empresa al abogado? Y tú le ofreces 20% revenue share para que se pegue un tiro en el pie. No va a pasar. Lo que va a pasar es: el abogado le dice al CEO "ese software es una porquería, te puede costar la multa; yo te lo hago por $2,000 al año, certificado por mí personalmente". Fin del ciclo de ventas.

Tercero, el incumbente. iubenda y Termly ya cubren LOPDP Ecuador desde 2024-2025 por USD 27-50/mes. Sí, solo hacen documentos, no workflow. Pero aquí está el problema de framing: el cliente PyME **no quiere workflow**, quiere un documento que enseñe al auditor SPDP cuando venga. iubenda le da ese documento por USD 27. Tú quieres cobrar USD 49-149 por "workflow completo". El cliente no sabe qué es un workflow de compliance. Lo aprenderá cuando tenga su primera sanción. Y entonces contratará al abogado, no a ti.

Cuarto, el competidor local. Cumple.ec, MyLOPDP, EvowebEC, DERENZIN ya existen. Dices "ninguno tiene UX 2026". Eso es lo que dicen los diseñadores antes de descubrir que el cliente PyME ecuatoriano NO COMPRA POR UX. Compra por referencia del contador, el abogado o el vecino empresario. Tu UX superior es invisible para el funnel.

Quinto, savings-share. El ahorro LOPDP es probabilístico: "multa evitada". Ningún CFO firma un contrato donde paga % de una multa que no sabe si le habría llegado. Tu propia nota dice "difícil de cuantificar". Correcto, y eso significa que tu diferenciador de pricing está muerto antes de nacer. Te quedan con flat USD 49-149/mes compitiendo contra iubenda USD 27.

Sexto, tiempo al primer cliente. Partnerships con 5 estudios jurídicos, ciclo 3-6 semanas, comité de compra. En 12 días construyes el producto; en 45-90 días cierras 5-8 clientes si eres muy bueno. Pero tu cliente (el UX/UI designer) tiene runway de 3-6 meses. Al mes 3 tienes $300-600 MRR. Al mes 6, quizás $2K MRR. ¿Paga eso el alquiler? No. Antes de que la ventana regulatoria se abra de verdad (2027-2028 cuando SPDP fiscalice masivamente), tu runway se acabó.

Séptimo, riesgo legal del propio producto. Si un cliente se sanciona porque tu plantilla estaba mal, ¿quién responde? ToS con disclaimers es un pedazo de papel que no detiene una demanda ecuatoriana. Un abogado LOPDP que revise 4-6 horas ($200-500) no certifica 400 páginas de plantillas + lógica condicional. Estás jugando a ser abogado sin licencia.

Octavo, copia trivial. Vanta puede agregar LOPDP en un sprint de 2 semanas cuando decida. Su mercado latinoamericano está creciendo. Su equipo ya tiene el framework GDPR + 19 state privacy laws USA. LOPDP EC es copy-paste conceptual. Tu ventana es de 12-24 meses pero Vanta puede entrar en 6 si un cliente Fortune 500 con subsidiaria EC se queja.

### B. Veredicto

**HERIDO.** El dolor es real pero fragmentado; los contraargumentos son serios pero no letales. Sobrevive si pivota.

### C. ~~Insight salvador~~

N/A, está herido.

### D. Pivote que lo salva

**Targetear sujetos obligados a DPO (sector público, financieras, aseguradoras, salud a gran escala, educación privada).** La LOPDP obliga DPO para estos verticales sin ambigüedad. El miedo es inmediato y personal (el DPO responde personalmente). Ticket sube a USD 799-1,500/mes (DPO-as-a-service híbrido SaaS + humano). Mercado se reduce a 500-1,500 entidades pero cada una paga 10x. Canal: directamente al Oficial de Cumplimiento / Gerente Legal, no al CEO. **Segundo pivote**: bundlear con UAFE (candidato 11) para sujetos obligados dobles (financieras, cooperativas).

### E. ~~Por qué muere~~

N/A.

### F. Dimensión ejecución UX/UI designer

Técnicamente es el producto más limpio del shortlist: Supabase + Anthropic API + PDFs. **No se atasca**. El 80% del esfuerzo es contenido legal (plantillas, taxonomía), donde el designer NO tiene ventaja y puede atascarse 3-5 días iterando con el abogado. Riesgo real: día 8-10 descubre que las plantillas generadas tienen errores legales sutiles y el abogado revisor dice "esto no lo puedo firmar". Mitigación: validar plantillas con abogado en paralelo desde día 1, no día 10.

---

## Candidato 2 — Enregla Multi-Sede

### A. El pitch de refutación

Esta es la idea que todos aman porque suena "obvia" y tiene score 10/10 en toda iteración previa. Déjame decirte por qué es probablemente la peor opción para tu runway.

Primero, ciclo de ventas. 2-4 meses. Tú tienes 3-6 meses de runway. Al mes 4 estás pitcheando a 15 cadenas, tienes 3 RFPs abiertos, cero cerrados. Al mes 5 cierras 1 piloto a precio reducido de USD 400/mes "por 3 meses solo con 3 sedes de las 30". Es USD 400 MRR. En el mes 6 ya no tienes runway. El hecho de que el producto vale USD 1.5-3.6M ARR en 24 meses **no te salva en el mes 5 cuando no puedes pagar el arriendo**.

Segundo, el cliente ejecutor no tiene red B2B enterprise. El UX/UI designer ecuatoriano solista no es un ex-COO de Fybeca ni un consultor de EY con 10 años vendiendo a cadenas retail. Su red es warm leads de Enregla core (PyMEs individuales), no directorios de franquicias. Cold LinkedIn a 500 COOs de cadenas EC convierte a 2-5% conectan, 20-30% responden, 10% aceptan demo, 15% consideran piloto, 30% cierran después de RFP. Multiplicando: 500 × 0.05 × 0.30 × 0.10 × 0.15 × 0.30 = 0.03%. 0.15 clientes después de agotar todo el TAM direccionable. En 60 días.

Tercero, el piloto mismo es un problema. Una cadena de farmacias te dice "ok, arrancamos con 3 sedes piloto por 3 meses a USD 300 con éxito pagamos full". Pero "con éxito" requiere que TÚ cargues la matriz regulatoria de esas 3 sedes (LUAE por municipio, ARCSA farmacia por tipo, bomberos por fecha, patente por año fiscal). Esa matriz no existe pre-cargada; tú la armas en 20-40 horas por cliente. Es **servicio profesional, no SaaS**. Margen real: 30-50%, no 85%.

Cuarto, el incumbente invisible. iter-07 lo mencionó: hay BPOs ecuatorianos ("Asesoría Jurídica Corporativa Ecuador", "Gestoría Empresarial Multi-sede Quito") cobrando USD 200-1,500 por trámite × 30 locales × 8 permisos/año. Para la cadena de farmacias que paga USD 90K/año en BPOs, tu producto de USD 17K/año parece una ganga. Pero el dueño del BPO tiene 15 años de relación con el CFO de la cadena. Tú llegaste hace 2 meses por LinkedIn. ¿Adivina a quién cree el CFO cuando el BPO dice "ese software no cubre mi caso, mira este edge case, mejor sigue conmigo"? Exacto.

Quinto, Siigo puede matar esto. Siigo-Contifico ya tiene 43K clientes, incluyendo cadenas grandes. Tienen el pipe al CFO, el data de inventario, el billing existente. Si deciden lanzar "Siigo Compliance" con un módulo multi-sede, cierran tu gap en 6-9 meses con una ventaja de distribución imposible de replicar. Y Siigo es reactiva pero no estúpida. Si ve tu traction, pivota.

Sexto, savings-share es teatro. La cadena ya paga USD 90K/año a BPOs. Tú dices "te cobro 30% del ahorro". ¿Ahorro contra qué baseline? La cadena va a decir "yo pagaba USD 90K, pero eso incluye gestiones que tú no haces, así que el baseline real es USD 40K, y tu SaaS cuesta USD 17K, así que el ahorro es USD 23K, y yo te pago 30% = USD 7K/año". De USD 17K SaaS pasaste a USD 7K + todo el overhead de documentar el ahorro trimestralmente con abogados de ambos lados. Desincentivo total para firmar savings-share.

Séptimo, copia trivial NO, pero... el producto SÍ es copiable por un ex-ejecutivo de operaciones de cadena que decide "yo viví esto 10 años, monto mi SaaS". Ese competidor tiene distribución el día 1 (su red), credibilidad (él vivió el dolor) y producto puede ser clon en 3 meses con cualquier dev contratado. Tu moat regulatorio es real pero su moat de distribución es más rápido que tu producto.

Octavo, TAM. 800-1,500 cadenas candidatas. Suena grande hasta que quitas las que usan ERP SAP/Oracle interno (200-300), las que son Pyme-chain de <5 sedes que no pagan el ticket (300-500), las estatales (50-100), y las que ya tienen BPO con contrato multi-año (200-400). TAM real direccionable solista: 300-500. Penetración realista 5% = 15-25 clientes. Que es buen negocio pero **no en 12 días ni en 90 días**.

### B. Veredicto

**HERIDO.** Gran producto a 18-24 meses, terrible producto para runway de 3-6 meses.

### C. ~~Insight salvador~~

N/A, está herido.

### D. Pivote que lo salva

**Vender Enregla Multi-Sede a UN solo vertical (farmacias) con canal pre-existente (Difare/Leterago/Quifatex partnership del candidato 5).** Las distribuidoras farmacéuticas visitan 1,500+ farmacias al mes. Fusionar Enregla Multi-Sede con ARCSA farmacias en un solo producto vertical, distribuido por Difare al 30-40% revenue-share, captura mercado en 30-60 días. Esto convierte "Enregla Multi-Sede" + "ARCSA farmacias" en UN producto con UN canal, resolviendo la paradoja del ciclo de ventas largo.

### E. ~~Por qué muere~~

N/A.

### F. Dimensión ejecución UX/UI designer

Es la mejor feasibility técnica (85h, extensión de código existente, conoce Enregla). **No se atasca técnicamente**. Se atasca comercialmente. El día 13 tiene producto listo y 0 clientes cerrados. El día 30 tiene 0-1. El día 60 tiene 1-2 pilotos a precio reducido. Sin warm leads pre-existentes de Enregla core que acepten pilotear en semana 1, el runway se evapora.

---

## Candidato 3 — Dashboard obligaciones PyME EC

### A. El pitch de refutación

Score 9/10 en iteraciones anteriores, 85% probabilidad de cerrar 10 clientes en 45 días. Suena bonito. Déjame explicarte por qué es una trampa.

Primero, willingness-to-pay. Tu propia iter-04 lo marca: "**el contador ya da este servicio gratis** como parte de su retainer USD 50-300/mes". El dueño de la PyME ya tiene quien le recuerde. No va a pagar USD 19/mes por algo que ya recibe gratis. Va a mirar el feature y decir "interesante" y no comprar. Score de dolor fue 6/10. **Eso es zona muerta**: problema reconocido pero insuficiente para abrir la billetera.

Segundo, el real buyer. Dices "contador externo multi-cliente" es el arquetipo ganador a USD 49-79/mes. Pero el contador tiene MÁRGENES APRETADOS. Cobra USD 50-100/mes a cada cliente. Si maneja 30 clientes, factura USD 1,500-3K/mes. De eso saca sueldo + asistentes + software + licencias + impuestos. Su gasto discrecional en SaaS nuevo es USD 30-100/mes TOTAL. Ya paga Siigo (USD 63/año Contador Ilimitado), DIMM (gratis), WhatsApp Business. Si agregas USD 49/mes, le estás comiendo 2-5% de su ingreso bruto. Lo va a considerar si el ahorro de tiempo es sustancial, pero un dashboard que repite fechas que él ya conoce no es sustancial; es marginal.

Tercero, incumbentes ya saturaron. VencioApp existe. TribuExcel existe. Fielweb publica calendarios. BP-One publica calendarios gratis. Siigo tiene calendario tributario en su ERP. TaxDome lo ofrece gratis. El "calendario de obligaciones" es un feature gratuito genérico que 5+ productos dan sin cobrar. Tu "UX 2026" no es diferenciador suficiente para sacar a un contador del gratis a USD 49/mes.

Cuarto, Siigo puede matar esto en 60 días. Siigo ya tiene el dato (las declaraciones SRI de cada cliente), el canal (43K usuarios), el billing. Si decide upgradear su calendario tributario existente con "semáforo + alertas inteligentes", cierra tu gap sin sudar. Iter-05 dice "Siigo 9-12 meses" pero el equipo de producto de Siigo ve tu traction en 3 meses. Ventana real: 4-6 meses.

Quinto, savings-share no aplica (tú mismo lo reconoces). Producto peace-of-mind, no dinero medible. Sin ese diferenciador de pricing, queda la UX como único moat, y UX es siempre copiable.

Sexto, la distribución. Grupos FB "Contadores Públicos Autorizados del Ecuador". Suena a oro porque es 20K miembros activos. Pero el algoritmo de FB para grupos hace que tu post aparezca a 300-800 personas orgánicamente. De esos, 3-10% ve el post, 0.5-2% comenta, 10-30% de los que comentan pruebaрán, 5-15% convierten. Cálculo: 500 × 0.05 × 0.01 × 0.20 × 0.10 = 0.05 clientes por post. Para 15 clientes necesitas 300 posts exitosos en un grupo donde ya hay 50 contadores más haciendo el mismo juego. **El canal #1 es más ruido que señal**.

Séptimo, retention. Una vez que el contador aprende el calendario (3 meses), se lo sabe. Churnea. Tu LTV es 4-6 meses en el mejor caso. Con CAC real (tiempo + paid ads), ROI se rompe.

Octavo, el ticket es el problema. USD 19-49/mes × LTV 6 meses = USD 114-294 revenue total por cliente. Para ARR USD 300K necesitas 1,000-2,500 clientes activos al año. **Con churn 40%/año** (realista para SaaS de ticket bajo sin lock-in profundo), necesitas captar 400-1,000 nuevos por año solo para mantenerte. Un solista sin equipo de ventas no sostiene ese ritmo orgánicamente.

### B. Veredicto

**MUERTO.** El dolor es real pero insuficiente (contador da el servicio gratis, incumbentes saturan, Siigo copia en 6 meses, ticket no sostiene CAC, retention baja). Mejor como feature dentro de otro producto que como producto standalone.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote de rescate~~

N/A.

### E. Por qué es insalvable

Tres razones convergentes: (1) el buyer ya recibe el valor gratis (de su contador o de incumbentes gratuitos); (2) el ticket USD 19-49/mes no sostiene la economía unitaria con churn realista; (3) Siigo-Contifico puede agregar el feature en 60 días con ventaja de distribución imposible de replicar. Si querrías defenderlo, tendrías que convertirlo en "Radar SRI + Dashboard + LOPDP calendar" bundle (pero eso es el candidato 4 + 1 combinado).

### F. Dimensión ejecución UX/UI designer

Técnicamente el más fácil (79h, pure code, sin integraciones frágiles). No hay atasco técnico. El atasco es económico: día 45 tienes 20-30 clientes pagando USD 19/mes = USD 400-600 MRR. En el mes 6, si no creces brutalmente, estás en break-even operativo. No hay upside.

---

## Candidato 4 — ATS-as-a-Service / Radar SRI

### A. El pitch de refutación

Este huele bien porque la resolución NAC-DGERCGC25-00000017 es fresca (agosto 2025) y los contadores efectivamente se quejan. Pero mira de cerca.

Primero, el buyer. El contador independiente con 40 empresas cliente gana USD 1-4K/mes después de gastos. Su stack actual: Siigo Contador (USD 63/año), DIMM (gratis), Excel (gratis), WhatsApp (gratis). Su discretionary SaaS budget es USD 30-60/mes total, que ya dedica a Siigo + adicionales. Tu pitch: "USD 49/mes y te ahorro 2-4 horas al mes". ¿A quién le estás quitando las 2-4 horas? Si tiene asistente contable, al asistente (que no puede despedir por 2 horas). Si es solo, a él mismo. Su hora marginal vale USD 10-25 en mercado EC. Ahorro: USD 20-100/mes. Tu costo USD 49/mes. Margen neto para el contador: USD -29 a USD 51/mes. La mitad del tiempo, **pagaría más que lo que ahorraría**.

Segundo, el dolor decae rápido. La resolución NAC-DGERCGC25-00000017 es fresca, el contador está frustrado HOY. Pero en 6 meses el contador habrá internalizado el nuevo flujo, su Siigo se habrá actualizado, DIMM tendrá parche. El dolor se disuelve con el tiempo. Tu producto se queda sin ola regulatoria. Ventana real: 9-12 meses como dice iter-05.

Tercero, dependencia de scraping + API Siigo. iter-06 marca 3/5 de riesgo. Siigo partner onboarding es 1-3 semanas. Si no cierras Siigo partner, eres "solo Alegra + CSV upload". Eso corta el TAM a la mitad. Y CSV upload es "fricción UX de 2018" que un contador no aguanta más de 1-2 meses antes de cancelar.

Cuarto, el incumbente silencioso. iter-07 te lo dijo: hay **5-10 microproductos WordPress + PHP** construidos por contadores EC vendiendo "ATS generator" a USD 5-15/mes. Distribuyen por grupos Facebook + WhatsApp. No los ves en Google porque son invisibles para investigadores no-locales. Pero el contador que busca solución los encuentra antes que a ti porque el otro contador de su grupo WhatsApp se los recomendó. Tú llegas con USD 49/mes a un mercado donde existen 10 alternativas a USD 5-15. ¿Cuál es tu diferenciador? "UX bonita". El contador ecuatoriano no compra UX bonita; compra referencias de colegas.

Quinto, Siigo va a copiar. Iter-05 dice 9-12 meses. Siigo tiene los datos, el canal (43K usuarios), el billing, el know-how. "Radar de anulación" es una notificación cron + dashboard. 2-3 sprints de su equipo. Si tu producto despega, Siigo tiene todo el incentivo para agregarlo como feature gratis de sus planes Contador Ilimitado.

Sexto, la copia trivial es extrema. Cualquier contador con un dev amigo puede replicar "parser XML + dashboard + email cron" en 2-4 semanas. Tu única defensa es distribución, y en EC la distribución B2B contador pasa por grupos FB + referencias peer. No hay moat de marca.

Séptimo, savings-share es teatro. El ahorro "multas SRI evitadas" es probabilístico (no todas las omisiones son sancionadas). El ahorro "horas del contador" requiere que el contador facture las horas ahorradas a clientes para que haya ahorro real. La mayoría NO las factura (son internas). Sin baseline medible, savings-share colapsa a flat pricing, y ahí compites contra los microproductos de USD 5-15.

Octavo, el TAM real. iter-04 dice 500 contadores × USD 150/mes MRR = USD 900K ARR. Pero ese "500 contadores × USD 150" asume que cada contador paga el tier Pro ilimitado. Realidad: distribución bimodal. 300 contadores pagan el tier Indie USD 19 (USD 5.7K MRR), 150 pagan Pro USD 49 (USD 7.4K MRR), 50 pagan Estudio USD 99 (USD 4.9K MRR). Total USD 18K MRR = USD 216K ARR. No USD 900K. Y eso asumiendo penetración optimista 1.25% del TAM.

### B. Veredicto

**HERIDO.** El dolor es real, el canal existe (grupos FB contadores), pero la economía unitaria y la amenaza Siigo lo empujan al borde.

### C. ~~Insight salvador~~

N/A, herido.

### D. Pivote que lo salva

**Abandonar "ATS generator" (saturado) y enfocar SOLO en "Radar preventivo de anulaciones del día 7"** con pricing standalone USD 9/mes por empresa monitoreada (no por contador). El contador paga USD 9 × 40 empresas = USD 360/mes pero factura eso a sus clientes como cargo adicional de "monitoreo tributario premium" a USD 15/cliente/mes. El contador gana USD 240/mes de margen; tú ganas USD 360/mes por contador. Ticket por lado empresa-monitoreada es bajo (commodity-resistant), el contador tiene incentivo claro (revenue propio), y el producto es tan acotado que Siigo no lo prioriza (no justifica un sprint para un feature de USD 9/mes). Este es el wedge real.

### E. ~~Por qué muere~~

N/A.

### F. Dimensión ejecución UX/UI designer

66h si se limita a Alegra + CSV + email. 85-97h si incluye Siigo API + WhatsApp. El designer sin experiencia parseando XML del SRI puede atascarse 1-2 días en el formato XSD 2.32 y los edge cases de retenciones/notas de crédito. El riesgo técnico es moderado pero no letal. Mayor riesgo: Siigo partner onboarding que no cierra en 12 días, dejándolo con "solo Alegra" que es 30-40% del mercado.

---

## Candidato 5 — ARCSA farmacias

### A. El pitch de refutación

Nicho regulado, resolución 2025 fresca, competencia débil. Suena defendible. Te explico por qué probablemente no.

Primero, TAM real. iter-04 te dio USD 78K-200K ARR techo. **Eso es todo.** Aún con penetración 5% × 4,500 farmacias × USD 29/mes = USD 6.5K MRR = USD 78K ARR. Para llegar a USD 500K ARR necesitas 40% penetración del mercado total, lo cual es más que cualquier SaaS vertical ecuatoriano jamás logró. El TAM realista para un solista es USD 100-200K ARR. **No es negocio escalable**.

Segundo, el mercado está consolidándose. Fybeca (450 locales), Sana Sana (380), Cruz Azul (500+), Pharmacy's, MedCity. Las cadenas absorben farmacias independientes cada año. En 5 años, el mercado "farmacia independiente" en EC será 30-40% menor que hoy. Estás entrando a un segmento decreciente. Las cadenas grandes tienen software in-house (no te compran). Las cadenas medianas contratan SOFIA/Dimia (que tienen 15+ años vendiendo, relación profunda).

Tercero, el buyer es el más difícil del shortlist. Dueño de farmacia independiente: 40-65 años, tradicional, usa Excel y cuaderno físico, sensible al precio, NO digital-native. Tu landing moderna, tu onboarding 5 minutos, tu dashboard con gráficos — nada de eso resuena. El buyer compra por visita presencial del representante de Difare que le dice "tengo esto". Si no tienes partnership con Difare, no tienes canal.

Cuarto, el partnership Difare es el canal #1 pero ES UN CUELLO DE BOTELLA ABSOLUTO. Si Difare no firma, no tienes canal. Y Difare es conservadora. Vende medicamentos hace 50 años; no va a firmar un white-label con un UX/UI designer solista sin referencias en farma ni track record. Para cerrar Difare necesitas probablemente: piloto con 10 farmacias independientes (3-6 meses), referencias de químicos farmacéuticos reconocidos (Colegio de Químicos Farmacéuticos), propuesta revenue-share redactada por abogado (USD 500-1K), pitch al área comercial de Difare (1-2 meses de agenda), contrato legal + due diligence de ellos (2-3 meses). Total: **8-14 meses** para un partnership que MAYBE cierra.

Quinto, el incumbente oculto de iter-07. Las distribuidoras (Difare, Leterago, Quifatex) ya bundlean software farmacia "gratis" con compras por volumen. La farmacia independiente que recibe medicamentos de Difare también recibe "MediControl" (o lo que sea el software que Difare financia). Está bundleado con descuento por volumen de compra. Tú entras con USD 29/mes a competir contra "gratis (pagado indirectamente en medicamentos)". Es un knife fight perdido.

Sexto, SOFIA y Dimia no duermen. iter-07 dice "ventana 12-24 meses". Pero si SOFIA o Dimia leen el mismo boletín ARCSA que tú, agregan el módulo "reporte ARCSA DE-2025-001-DASP" en 2-3 meses con ventaja de distribución existente (300-800 farmacias cada uno).

Séptimo, responsabilidad regulatoria. Si tu producto genera un reporte ARCSA con error y la farmacia es clausurada, ¿quién responde? El regente farmacéutico tiene responsabilidad personal. Va a culpar al software. Vas a necesitar seguro de responsabilidad civil profesional (USD 1-3K/año) + ToS con disclaimers extensos (que no detienen una demanda en EC) + abogado de farma (USD 200-500 por revisión inicial).

Octavo, savings-share parcial. El ahorro "clausura evitada" es probabilístico. El ahorro "tiempo del regente" es real pero el regente no es el buyer (el buyer es el dueño). Sin ahorro medible cuantificable, flat pricing. Y flat USD 29/mes no deja margen para costo de adquisición (visitas presenciales, partnerships, etc).

### B. Veredicto

**MUERTO** como producto standalone. **HERIDO → RESCATABLE** como módulo de Enregla Multi-Sede fusionado con canal Difare.

### C. ~~Insight salvador~~

N/A.

### D. Pivote que lo salva

**Fusión con Enregla Multi-Sede** (como ya mencioné en candidato 2). Un solo producto: "Enregla Farma" = permisos gob (LUAE, ARCSA permiso funcionamiento, bomberos, ambiental) + reporte ARCSA-DE-2025-001-DASP + inventario controlados. Ticket USD 49-79/mes por local. Canal: Difare partnership. Este bundle captura ambas tesis (cadena farmacia + farmacia independiente) con un solo producto y un solo canal.

### E. Por qué muere como standalone

TAM demasiado pequeño (USD 100-200K ARR techo), buyer tradicional resistente a self-serve digital, canal único (Difare) que es un cuello de botella de 8-14 meses para cerrar partnership, incumbentes con distribución establecida (SOFIA/Dimia + software bundled por distribuidoras), segmento target en decline (farmacia independiente consolidándose hacia cadenas).

### F. Dimensión ejecución UX/UI designer

76h estimadas. Técnicamente factible. Pero el onboarding día 1 requiere conseguir 1 farmacia piloto + 1 químico farmacéutico consultor. Sin red farma pre-existente, esto es 1-2 semanas de búsqueda en paralelo al desarrollo. Realista si el designer conoce personalmente a 1 farmacéutico; catástrofe si no.

---

## Candidato 6 — Third-party risk UAFE

### A. El pitch de refutación

Score 9/10 moat, pero 2.8/10 feasibility. La contradicción no es accidental. Te explico.

Primero, ciclo de ventas enterprise. 3-8 meses. Compra por comité (compliance officer + legal + CFO + riesgos + IT). Requiere RFP. Ticket USD 6K-30K/año. Para un solista sin brand establecido, red enterprise, ni un primer cliente referencia, **cerrar 1 cliente en 90 días es un milagro**. Cerrar 5 en 180 días es realidad. Cerrar 10 en 12 meses es optimismo agresivo. Tu runway se acabó en el mes 3-6.

Segundo, el producto es 5 scrapers frágiles. iter-06 dice 4-5/5 riesgo ejecución. Supercias + SRI + IESS + RDEP + Superbancos, todos sin API oficial, todos con layouts que cambian. Mantener 5 scrapers vivos es un full-time job de 1 dev experimentado. El UX/UI designer solista no tiene ni el tiempo ni la profundidad técnica. Día 10 el scraper de IESS se rompe, día 14 el de Supercias cambia, día 20 el producto devuelve data incorrecta al compliance officer en demo. Fin de la demo.

Tercero, legalidad LOPDP. Consultar datos de terceros sin su consentimiento puede violar la LOPDP que tú mismo quieres vender como compliance (candidato 1). La ironía es brutal. Para operar legal necesitas (a) abogado especialista LOPDP que firme "interés legítimo compliance UAFE" (zona gris), (b) no hacer scraping IESS (pero ese es el 40% del valor), (c) partnership con buro de crédito (Equifax EC) que te revende data con convenio legal. Convenio con Equifax es 3-6 meses y ticket mínimo USD 10K/año. Sin ese convenio, **estás cometiendo el mismo delito que dices prevenir**.

Cuarto, el incumbente. ComplyAdvantage, WorldCheck (LSEG/Refinitiv), Dow Jones Risk Center ya venden a los bancos grandes EC. Los bancos chicos y cooperativas segmento 3-4 usan Excel + listas UAFE manuales. El gap que atacas está poblado por Plutto (YC), que está expandiéndose agresivamente LATAM desde 2024-2025. iter-07 te dijo ventana 9-15 meses. Plutto tiene funding seed-Series A, equipo de 10+ personas, enfoque LATAM compliance. Tú tienes Claude Code y 12 días.

Quinto, el real buyer es esquizofrénico. El Oficial de Cumplimiento quiere el producto (te hace el trabajo). El CFO no quiere pagarlo (ve como costo, no revenue). El CEO lo aprueba solo si hay sanción previa o auditoría mala. Sin evento disparador, el ciclo se estanca.

Sexto, savings-share no funciona. El ahorro "multa UAFE evitada" es completamente probabilístico. El ahorro "tiempo del compliance officer" es real pero el compliance officer NO quiere documentar el ahorro (quiere justificar su propia posición). Ningún CFO firma un savings-share contract con startup sin track record.

Séptimo, costo operativo alto. iter-06 estima USD 100-300/mes en VPS + proxies residenciales + captcha resolution por cada cliente activo. Con ticket USD 299/mes en tier Esencial, tu margen bruto es 50-67%. Sumando CAC (ventas enterprise son caras), tu margen neto es negativo en los primeros 12 meses.

Octavo, el pivote global (FinCEN SMB fintechs USA, pivot C de iter-07) es TAMBIÉN enterprise sales. FinCEN BSA compliance tiene ciclo de ventas similar (3-6 meses), ticket similar (USD 299-999/mes), y competidores más establecidos (Alloy, Unit21, Sardine). No es escape.

### B. Veredicto

**MUERTO** para runway corto del cliente. Gran negocio a 24-36 meses con equipo de 3-5 personas y USD 500K de funding. Catastrófico para un solista con 3-6 meses de runway.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote de rescate~~

El único pivote viable es reducirlo a UN solo data source (listas PEP/OFAC públicas descargables) + workflow UAFE simple. Eso se vuelve un producto de USD 49-99/mes estilo "OFAC screening para cooperativas pequeñas", pero ese producto ya lo hacen ComplyAdvantage y Sumsub. No sobrevive a la competencia.

### E. Por qué es insalvable

Convergencia de: (1) ciclo de ventas enterprise incompatible con runway 3-6 meses, (2) 5 scrapers frágiles que un solista no mantiene, (3) riesgo legal LOPDP del scraping que invalida el producto como "compliance", (4) competencia Plutto con funding y equipo, (5) economía unitaria apretada por costo operativo, (6) savings-share no aplicable.

### F. Dimensión ejecución UX/UI designer

121h estimadas, no entra en 12 días. Los scrapers requieren experiencia en Playwright + anti-bot + manejo de certificados digitales. Un UX/UI designer sin background en scraping agresivo de sitios gubernamentales **se atasca mínimo 3-5 días en el primer scraper** (IESS con captcha + sesión con P12) y potencialmente no lo saca funcionando. Día 12 tiene 2-3 scrapers frágiles y ningún cliente enterprise listo para demo.

---

## Candidato 7 — Shopify/Tiendanube → SRI sync

### A. El pitch de refutación

App Store vacío de apps oficiales. Suena a oro. Pero mira dos capas más abajo.

Primero, el Shopify App Store review es un cuello de botella brutal. 5-15 días oficial, en la práctica 10-30 días con back-and-forth. Requiere: privacy policy redactada por abogado (USD 200-500), ToS formal, soporte live chat <24h (el solista necesita estar disponible 12-16h/día los primeros meses), billing integrado con Shopify Billing API (NO Stripe directo = re-arquitectura del billing), listing en inglés pulido con screenshots + video, plan de incident response. Todo eso es 25-40h de trabajo ADICIONAL al producto. No entra en 12 días; entra en 15-18 días con extensiones.

Segundo, "0 apps oficiales" es misleading. No hay apps OFICIALES de Alegra/Siigo/Contifico, pero hay **5-10 freelancers EC vendiendo integración custom en Workana, Upwork y grupos FB** (iter-07 lo menciona). Cobran USD 1-3K one-time + USD 50-150/mes maintenance. Capturan el 60-70% del mercado direccionable que busca una solución hoy. Tu SaaS App Store llega tarde a un mercado donde las tiendas serias ya pagaron su integración custom hace 1-2 años.

Tercero, el buyer mediano Shopify EC está en reducción. Shopify Ecuador específicamente tiene 3-8K tiendas activas (iter-04). De esas, la mitad son micro-tiendas (<USD 50K/año GMV) que no tienen contador formal y no les preocupa SRI sync. La otra mitad ya pagó integración custom. El TAM direccionable real para tu SaaS: 500-1,500 tiendas. × 5% penetración = 25-75 clientes × USD 29-79/mes = USD 725-USD 5,925 MRR. Es un negocio, pero no el USD 3-8M ARR que promete iter-04.

Cuarto, Synder viene. iter-07 lo marca explícitamente: Synder USA (USD 20-50M ARR) anunció expansión LATAM 2026. DIAN + SAT + SII (y probablemente SRI). Synder tiene App Store listing global, 25+ ecommerce platforms conectadas, brand reconocido, equipo de 40+. Cuando agregue SRI (6-12 meses), tu listing se queda atrás en ranking. Tu ventaja "primer listing EC" tiene ventana de 6-12 meses y después compites contra Synder globalmente.

Quinto, la firma XAdES-BES. iter-06 marca 25-40h solo en la firma del XML SRI. Un solista UX/UI designer sin experiencia en firma digital se atasca 3-5 días mínimo en esto. No hay librería JS/TS madura que firme XAdES-BES contra XSD 2.32 del SRI 2025. Opciones: (a) portar `signxml` de Python a un microservicio separado (arquitectura split, +2-3 días), (b) usar librería Java con JVM deno-compat (frágil, +3-5 días), (c) partner con proveedor firma remota (Uanataca API, +2-3 días pero dependencia externa). En todos los escenarios, **sumas días al presupuesto de 12**.

Sexto, el margen es apretado. USD 29-79/mes × 500 clientes = USD 174K-474K ARR. Pero Shopify Billing API cobra una comisión (15-20% del billing). Neto: USD 139K-379K ARR. Después de infra (Supabase Pro + Edge Functions + almacenamiento XML firmados) y soporte (el solista debe atender chats), margen operativo para el solista: USD 80-300K/año. Bueno si es tu único producto; mediocre si considera que el producto requiere 40-60h/semana de soporte + roadmap + ventas.

Séptimo, competidor invisible (freelancers). Los freelancers EC ya tienen relación con los contadores de los merchants. Cuando el merchant pregunta al contador "¿qué app uso para Shopify → SRI?", el contador dice "no uses app, contrata a [freelancer X], yo lo usé con 3 clientes". Tu App Store listing no importa si el canal es el contador.

Octavo, app store discovery es más duro de lo que parece. Shopify tiene 13,000+ apps. Ranking top-3 en "ecuador factura electronica" requiere (a) reviews positivas (necesitas 30-50 clientes que dejen review, los primeros 3-6 meses), (b) growth rate (Shopify premia apps con tracción reciente), (c) content marketing + backlinks, (d) no rechazo por review team. El momentum toma 6-9 meses, no 2-3.

### B. Veredicto

**HERIDO.** App Store ofrece distribución única pero con costos de entrada (review, re-arquitectura billing, competencia con freelancers locales, XAdES-BES) que comen el presupuesto de 12 días.

### C. ~~Insight salvador~~

N/A, herido.

### D. Pivote que lo salva

**Empezar como "private app" (instalable con link directo del cliente, bypassing App Store review), cobrar via Stripe directo, vender solo a merchants con los que tienes warm intro del contador**. Esto corta la dependencia del App Store y del XAdES-BES (usar partner de firma remota Uanataca en v1). Margen menor pero time-to-market 12 días real. App Store listing se trabaja en mes 2-3 como canal de escala. **Segunda opción de pivote**: limitar scope a "solo Shopify + solo Siigo" (50% del TAM pero 30% del código), cerrar Siigo partner agreement en paralelo (2-3 semanas), facturar desde día 1 a warm leads.

### E. ~~Por qué muere~~

N/A.

### F. Dimensión ejecución UX/UI designer

Riesgo técnico real en: (a) Shopify OAuth flow (media complejidad, 8-12h, manejable), (b) firma XAdES-BES (alta complejidad, 25-40h, punto de atasco real), (c) Shopify Billing API integration (media, 6-8h). Para un designer sin experiencia en firma digital EC, el punto (b) es donde se atasca 2-4 días. Mitigación posible: usar API de Uanataca o Eclipsoft (firma remota como servicio) en vez de firmar localmente. Corta 20-25h pero agrega dependencia externa. **Riesgo real de llegar al día 12 con producto 80% funcional pero el 20% faltante es justo la parte que valida ante SRI**.

---

## Candidato 8 — Voice AI vertical en inglés USA/EU

### A. El pitch de refutación

"El mercado EU/US menos saturado que LATAM-ES". Discutible. Veamos.

Primero, saturación real. iter-07 listó 30+ competidores voice AI USA por vertical: Numa (auto repair), Rosie/Mari (home services), Peppr (dental/restaurants), Toma (automotive), Yapi (dental), Smith.ai (legal), Structurely (real estate), ConverseNow/Kea (restaurant), Boulevard (salons), Housecall Pro (HVAC), Abridge/Suki (medical), plus 15+ YC voice AI companies activas (Lyra, Kinro, AgentPhone, Simple AI, Twine, Terrakotta, Karumi, Amigo, etc). El "gap de verticales desatendidos" (med spa, pool/pest, tutoring) existe pero es medido en meses, no años. YC W26 y P26 probablemente tienen 2-3 compañías ya en estos sub-verticales.

Segundo, costo variable alto. Vapi/Retell cobran USD 0.08-0.15/min. Cliente con 1,500 min/mes = USD 120-225 costo variable. Con ticket USD 199/mes (tier entry), tu margen bruto es USD -26 a USD 79. **En el tier entry, puedes estar perdiendo dinero**. Para que sea rentable necesitas el tier Growth USD 399/mes, donde la conversión es 30-50% de los interesados, no 100%.

Tercero, la demo debe ser impecable o el cliente corta en 10 segundos. Voice AI tiene un "uncanny valley" brutal. Si la voz suena robótica, el business owner hispano dice "esto asusta a mis clientes hispanos, me quedas mal". Latencia >1s destruye la UX. El solista UX/UI designer que nunca hizo voice AI antes va a necesitar 3-5 días de prompt engineering + voice selection + latency tuning + testing con 30-50 llamadas reales antes de que la demo pase el test. Eso come del presupuesto de 12 días brutalmente.

Cuarto, el cliente target (small business hispano USA) es menos sofisticado técnicamente de lo que el pitch sugiere. Taller mecánico hispano en Miami usa Facebook Marketplace + WhatsApp + Google Voice + recepcionista part-time. Nunca ha configurado un voice assistant. El onboarding requiere: (a) port/buy number (confusing para él), (b) DNS-like setup de forwarding (confusing), (c) prompt configuration con FAQ (requiere que él articule su negocio), (d) calendar integration (¿qué calendario usa? Google? Ninguno?). Churn en primer mes: 30-50% porque "no funcionó como esperaba" (= no supo configurarlo). CAC-payback imposible.

Quinto, venta internacional desde EC. Para facturar USD con compliance USA necesitas (a) Delaware LLC (USD 500 + abogado), (b) Stripe USA (cuenta USA, EIN, ITIN si no tienes SSN), (c) US bank (Mercury sí acepta founder LATAM pero con fricción), (d) sales tax nexus si facturas >100 tiendas/año (Avalara sí pero complicado). Compliance USA es un rabbit hole de 2-4 semanas + USD 1-3K inicial antes de la primera venta. Todo eso en paralelo a construir el producto.

Sexto, cold outreach LinkedIn + phone a business owners USA. Tu cliente (UX/UI designer) no tiene ni inglés nativo ni acento neutro USA. Cold calls a talleres mecánicos hispanos en Miami no es imposible (hablan español), pero LinkedIn outreach en inglés a owner de dental clinic en Houston requiere copy pulido, profesional, culturalmente apropiado. Es aprendible pero es una curva de 2-4 semanas mínimo.

Séptimo, Product Hunt launch. Iter-08 dice "fit alto, top-5 realista". Discrepo. Voice AI fatiga en PH es real: 5-10 voice AI products lanzan cada mes. Ranking top-5 requiere (a) distribución pre-launch (500-1K suscriptores waitlist), (b) influencer backing (1-2 voces establecidas retweeting), (c) demo video viral (2-5 min de producción). Un solista sin red en USA tech Twitter no suma los tres. Ranking realista: #15-30 del día, 500-1K visitas, 5-15 signups, 1-3 paid conversions.

Octavo, savings-share parcial. El cliente con recepcionista humana (USD 2.5-4.5K/mes) puede ver savings. El cliente sin recepcionista (no reemplaza nada) solo ve "costo adicional". 40-60% de small businesses no tienen recepcionista full-time. Para esos, tu pricing flat es costo nuevo, no savings. Medio mercado cortado.

### B. Veredicto

**MUERTO** para runway corto. La combinación de competencia brutal (30+ players), costo variable alto (margen comprimido), dificultad de configuración para SMB no técnico, compliance USA para founder EC, y dificultad de sales en inglés para solista no nativo, convergen a un producto que puede existir pero **no produce revenue en 45-90 días con solista UX/UI designer sin red USA**.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote~~

El único pivote salvable es ir a español LATAM (USA hispano bilingüe, España, México top-tier), pero iter-05 declaró LATAM Voice AI SATURADÍSIMO (Retell, Vapi, Bland + 10 verticales YC ya + Yalo/Wavy LATAM). Saturación crítica en ambos lados, no hay escape real.

### E. Por qué es insalvable

(1) 30+ competidores voice AI USA con funding, (2) costo variable Vapi/Retell comprime margen en tier entry, (3) SMB hispano USA no se self-serve configura, (4) compliance USA es 2-4 semanas + USD 1-3K antes de primera venta, (5) founder EC sin red US tech no tracciona en PH launch, (6) sales en inglés requiere curva de aprendizaje 2-4 semanas.

### F. Dimensión ejecución UX/UI designer

94h estimadas (usando Vapi, no stack custom). Entra en 12 días técnicamente pero QA necesita 2-3 días de llamadas reales para pulir prompts y latencia. El designer puede quedarse atascado 3-5 días en (a) selección de voz que no suene robótica, (b) prompts bilingüe sin code-switching awkward, (c) latency tuning en Vapi edge nodes. Además, en paralelo, tiene que armar compliance USA (LLC, Stripe US, bank). **Suma todo, y el producto probablemente sale día 14-18, no día 12**. Con 0 clientes el día 20.

---

## Candidato 9 (Pivot A) — Vanta-lite para USA SMB state privacy

### A. El pitch de refutación

Deriva del candidato 1. "19+ state privacy laws USA, gap entre iubenda y Vanta". Te explico por qué es trampa.

Primero, competencia. Vanta **ya baja pricing para SMB** (plan Starter USD 1,500/mes desde 2024). Drata también. Iubenda/Termly ya cubren state privacy laws con templates. El gap USD 79-299/mes está poblado por (a) Secureframe Starter USD 3K/año, (b) Strike Graph USD 2K/año, (c) ControlMap USD 200/mes, (d) Complir USD 200/mes, (e) 10-20 startups seed-Series A con el mismo pitch "Vanta for SMB". Greenfield NO es.

Segundo, el state privacy compliance USA es más complicado de lo que parece desde afuera. CCPA tiene thresholds, CPA tiene thresholds distintos, VCDPA otros. Algunos state laws aplican por revenue thresholds ($25M+), otros por data processing volume, otros por % of revenue from data. Automatizar "qué state laws aplican a este SMB" requiere un motor de reglas legal sofisticado + content legal revisado + updates trimestrales cuando state legislatures pasan nuevas enmiendas. Un solista UX/UI designer ecuatoriano sin background legal USA **no construye esto en 12 días ni lo mantiene solo**.

Tercero, el buyer USA compra compliance diferente que el EC. SMB USA con revenue USD 2-10M tiene (a) fractional CFO o CFO externo, (b) legal counsel on retainer, (c) compliance consultant o Head of Operations. La compra de SaaS compliance USA pasa por comité (legal + ops + finance). Ciclo 2-4 meses. Ticket USD 79-299/mes es demasiado bajo para justificar ese proceso y demasiado alto para self-serve SMB (que prefiere Termly USD 15/mes + handwave).

Cuarto, el solista EC no tiene brand USA. Vanta, Drata, Secureframe tienen Trust Center con logos de clientes Fortune 500. Un founder ecuatoriano solista que llega con LinkedIn cold outreach a un Legal Counsel de SMB USA parece "random foreigner pitching compliance product". Fricción cultural + credibilidad baja. Conversion tasa 0.3-1%, no 3-5%.

Quinto, legal content USA. Las plantillas legales USA son MÁS reguladas que las ecuatorianas (más bar associations, más acciones de clase, más riesgo responsabilidad). Necesitas un lawyer USA que revise (USD 400-600/hora) × 30-50 horas = USD 12-30K solo en validación legal inicial. Tu "abogado LOPDP EC $200-500" de iter-06 se multiplica 30-50x en USA.

Sexto, compliance USA operativa. Para vender SaaS a clientes USA desde Ecuador: Delaware LLC + EIN + Stripe + bank + sales tax nexus analysis + legal entity en cada state con threshold. Es 2-4 meses + USD 2-5K inicial. Paralelo al producto, no secuencial.

Séptimo, Vanta y Drata tienen guerra de precios. Desde 2024 ambos bajaron tiers entry a USD 1-2K/año para capturar SMB. Competir en USD 299/mes (USD 3.6K/año) contra Vanta USD 1.5K/mes es "yo soy más barato". Competir contra Vanta Starter USD 125/mes (hipotético, probable 2026-2027) es imposible.

Octavo, el producto es commoditizing. Compliance automation tiene 50+ players seed-Series C. Cada 6 meses aparecen 5 nuevos. El gap "SMB tier" ya fue identificado por 20+ founders en 2024-2025. Un solista ecuatoriano llega tarde a una fiesta que empezó hace 18 meses.

### B. Veredicto

**MUERTO.** Mercado saturado con 20+ SMB-targeted compliance startups, costo de entrada en content legal USA prohibitivo para solista, compliance USA operativa de 2-4 meses antes de primera venta, competencia de precios con Vanta/Drata bajando tiers.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote~~

Ninguno viable. Cualquier refinamiento (vertical específico SMB USA) lleva a los verticales que YA están atacados (ecommerce compliance por Trustly, healthcare por MedStack, etc).

### E. Por qué es insalvable

(1) Competencia Vanta/Drata/Secureframe + 20 SMB compliance startups, (2) content legal USA requiere USD 12-30K de validación vs USD 200-500 en EC, (3) compliance USA operativa 2-4 meses antes de primer dollar, (4) founder EC sin brand USA bajo 1% conversion, (5) pricing floor Vanta Starter hace competencia de precio imposible.

### F. Dimensión ejecución UX/UI designer

Técnicamente similar a candidato 1 (Supabase + LLM + PDFs). Pero el stack legal content USA + compliance USA + sales cycle hace que sea 3-6 meses antes de primer dollar. **Totalmente incompatible con runway 3-6 meses**. El designer se atasca no en código sino en legal review + entity setup + cold outreach en inglés a legal counsels USA.

---

## Candidato 10 (Pivot B) — Enregla Multi-Sede USA franchisee licensing

### A. El pitch de refutación

Pivot global "más interesante" de iter-07. Déjame matarlo.

Primero, Harbor Compliance y CorpNet llevan 15-20 años vendiendo business license management por estado USA. Tienen data granular de 50 states × 3,500 counties × business license types. Es un dataset imposible de replicar en 12 días ni en 12 meses. Tu producto "Enregla Multi-Sede USA franchisee" pretende automatizar lo que ellos hacen semi-manualmente con BPO. Pero sin su dataset, tu producto es un CRUD de Excel.

Segundo, el buyer USA franchisee. Subway operator con 5 tiendas, Dunkin franchisee con 10 tiendas, F45 Fitness owner. Edad 40-60, conservador, ya tiene contador + lawyer + business manager. Compra SaaS con ciclo 2-3 meses via business manager. La business manager ya usa BizLicense Manager (software propio de la franquicia matriz) o Harbor Compliance como servicio. Tu SaaS compite contra "ya tengo una solución que funciona mediocre pero funciona".

Tercero, franquicia matriz (franchisor) controla el compliance de sus franchisees. Subway HQ tiene acuerdos enterprise con Harbor Compliance o equivalente. Los franchisees no pueden traer su propio software compliance — tiene que estar aprobado por el franchisor. Para penetrar Subway franchisees necesitas: pitch a Subway HQ (enterprise sales, 6-12 meses), aprobación como vendor preferido, integración con systems de Subway (otro 3-6 meses), roll-out a franchisees. Ciclo realista: 18-24 meses.

Cuarto, para franquicia independiente (no bajo franchisor estricto) como gym boutique, barbershop chain, small cannabis operator: estos son segments atendidos por **Jolt** (operations + compliance checklist) USD 99-299/mes, **ZenBusiness Compliance** (bundle con LLC formation), **Bizbee** (YC), **Middesk** (KYB + compliance). Competencia real.

Quinto, regulatory compliance USA es MÁS fragmentado que EC. Cada state tiene: (a) business license renewal anual, (b) sales tax permit por state, (c) food handler permits por county, (d) fire permits, (e) signage permits, (f) health permits, (g) liquor licenses con renovaciones cada 1-3 años, (h) workers comp insurance filings, (i) wage claim filings, etc. La matriz es 50 × 10-20 per state = 500-1,000 permit types. Cargar la taxonomía es un proyecto de 200-400h para un solista, no 20-40h.

Sexto, savings-share complicado. USA franchisees ya pagan Harbor Compliance USD 89-499 por filing × 20-50 filings/año = USD 5-20K/año. Tu SaaS USD 99-299/mes por location × 10 locations = USD 12-36K/año. El ahorro no es obvio (a veces es más caro tu SaaS que pagar BPO on-demand). Savings-share que demuestre ahorro NET requiere auditoría legal del baseline Harbor Compliance, que el cliente no va a firmar.

Séptimo, el founder no tiene expertise USA legal franchise. Cargar taxonomía de 500-1,000 permit types requiere lawyer franchise USA (USD 400-700/hour) × 50-100h = USD 20-70K en legal research inicial. Sin esto, el producto devuelve data incorrecta, el franchisee recibe multa, te demanda. Ciclo: producto → cliente → multa → demanda → bancarrota personal founder EC en USA court.

Octavo, distribución. USHCC chambers son hispanos. Franchisees USA mayoritariamente son Anglo o South Asian. Tu red potencial es minúscula vs el mercado total. Cold LinkedIn a "Subway franchisee" no existe como segmento LinkedIn (no están identificados); tienes que scrapear Subway store locator + Google Maps + manual research. CAC explota.

### B. Veredicto

**MUERTO.** Mercado maduro (Harbor Compliance 15+ años), competencia con vendedores aprobados por franchisors, content taxonomy USA permits de 500-1,000 tipos requiere USD 20-70K de legal research inicial, founder EC sin expertise franchise USA, ciclo de ventas 6-24 meses.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote~~

Ninguno viable como solista con 12 días + USD 0-2K/mes ads.

### E. Por qué es insalvable

(1) Harbor Compliance y CorpNet tienen dataset de 15-20 años irreplicable, (2) franchisors controlan procurement de sus franchisees con ciclo enterprise, (3) taxonomy permit USA es 500-1,000 tipos vs 40-60 EC, (4) legal research cost USD 20-70K prohibitivo para solista, (5) distribución a franchisees USA requiere red que el founder EC no tiene.

### F. Dimensión ejecución UX/UI designer

Técnicamente el producto es copy-paste de Enregla Multi-Sede EC (60-70% del código compartible). PERO el content (500-1,000 permit types × 50 states) y el compliance USA operativa son bloqueadores imposibles de resolver en 12 días. El designer se atasca no en código sino en "cargar 10 permits de California" para poder demoar, y descubre que necesita lawyer USA que no tiene.

---

## Candidato 11 (Pivot E) — Bundle LOPDP + UAFE + Enregla para sujetos obligados EC

### A. El pitch de refutación

"Plataforma cruzada para sujetos obligados". Suena ambicioso. Aquí están las ocho razones por las que probablemente no funciona.

Primero, construir 3 productos en 12 días es imposible. LOPDP solo son 94h, UAFE son 121h, Enregla Multi-Sede son 85h. Total: 300h. Presupuesto real: 90h. **Físicamente imposible** para un solista.

Segundo, el bundling no es el producto — es la venta. Un bundle "plataforma integrada" requiere: (a) UX coherente entre 3 flujos muy distintos (compliance datos vs compliance AML vs compliance permisos), (b) base de datos compartida con entidades comunes (clientes, proveedores, transacciones), (c) pricing packaging definido, (d) sales deck que explique los 3 productos + por qué juntos > separados. Construir el producto es un tema; empaquetarlo y venderlo es otro. Ambos son 6-12 meses de trabajo cada uno.

Tercero, el target (sujetos obligados UAFE EC = cooperativas segmentos 2-3, inmobiliarias grandes, constructoras multi-obra) es enterprise B2B. Ciclo 3-8 meses. Comité de compra: Oficial de Cumplimiento + CFO + Legal + IT. Ticket USD 999-2,999/mes. Para un solista sin brand, primer cliente cerrado es mes 4-6 optimista. Runway se acabó.

Cuarto, si el cliente solo necesita UNO de los 3, no compra el bundle. Una cooperativa segmento 3 que tiene UAFE resuelto con Excel + buro de crédito, solo quiere LOPDP (recién estableció SPDP 2024). Tu bundle "paga USD 1,500/mes por los 3" le parece caro vs tu competencia "Cumple.ec USD 79/mes solo LOPDP" o "WorldCheck data USD 5K/año solo UAFE". El bundle se descompone en sus piezas y cada pieza compite con un incumbente específico.

Quinto, el mercado de "sujeto obligado UAFE + responsable LOPDP + cadena multi-sede" es MUY pequeño. Saca a las cooperativas (que tienen core bancario que cubre UAFE), saca a los notarios (que no tienen multi-sede), saca a los casinos (pocos en EC), saca a las casas de cambio (pocos). Te quedan: constructoras grandes multi-obra (50-150 empresas EC), aseguradoras con múltiples sucursales (10-20 empresas), inmobiliarias corporativas (50-100 empresas). Total TAM: 110-270 empresas. Con penetración 10% = 11-27 clientes. × USD 1,500/mes = USD 16K-40K MRR = USD 200-490K ARR. Pero esto tomaría 18-24 meses de enterprise sales.

Sexto, riesgo de producto deficiente. Si tu bundle tiene los 3 productos a medio construir (porque 300h en 90h = cada producto al 30% de completitud), el compliance officer va a ver la demo, identificar 5-10 feature gaps en cada módulo, y cancelar. Mejor 1 producto al 100% que 3 al 30%.

Séptimo, servicio post-venta. Cada módulo (LOPDP, UAFE, Enregla Multi-Sede) requiere soporte dedicado. Un compliance officer que usa los 3 tiene 3 flujos de preguntas distintos. El solista que atiende soporte puede ser bueno en 1 módulo, mediocre en 2, malo en 3. Churn sube.

Octavo, savings-share no aplica al bundle. Cada módulo tiene su propia ecuación de savings; sumarlos es complicado contractualmente. Flat pricing USD 1,500-3K/mes requiere que el cliente entienda el valor de los 3 simultáneamente, lo cual requiere demos largas y explicación prolongada = ciclo de ventas incluso más largo.

### B. Veredicto

**MUERTO.** 300h de construcción en presupuesto de 90h = imposible. Aún si se extiende a 24 días, construir 3 productos mediocres es peor que 1 bueno. El bundle es estrategia de producto maduro (año 2-3), no wedge de lanzamiento.

### C. ~~Insight salvador~~

N/A.

### D. ~~Pivote~~

Ninguno. Es concepto de roadmap año 2-3.

### E. Por qué es insalvable

Aritmética básica: 300h requeridas >> 90h presupuestadas. Más ciclo enterprise + TAM pequeño + savings-share no aplicable + riesgo de producto deficiente. Es el candidato más claramente no-viable del stress test.

### F. Dimensión ejecución UX/UI designer

Físicamente imposible para un solista en 12 días. Requiere equipo de 3-5 personas × 3-6 meses.

---

## Resumen ejecutivo

### SOBREVIVIENTES (top candidatos al top 3 de iter-10)

Honestamente, después del stress test, **ninguno sobrevive sin pivote**. Los 3 que quedan más cerca de sobrevivir (HERIDOS con pivote claro):

1. **LOPDP-in-a-box pivoteado a DPO-as-a-service para sujetos obligados** (salud, financieras, educación privada). Ticket USD 799-1,500/mes, mercado concentrado 500-1,500 entidades, dolor real y personal (DPO responde con su firma).

2. **Shopify → SRI sync en modo "private app" + pivot Siigo-only inicialmente**. Bypass Shopify App Store review en v1, cobra via Stripe directo, warm intros via contadores con clientes Shopify. App Store llega en mes 2-3 como canal de escala.

3. **Radar SRI (solo el wedge preventivo, no ATS completo) vendido per-empresa-monitoreada a USD 9/mes, distribuido vía contadores independientes que lo revenden a sus clientes**. Ticket bajo, canal claro (grupos FB contadores), ventana antes de que Siigo copie (9-12 meses).

Estos 3 son los candidatos al top 3 final en iter-10, pero **todos requieren pivote explícito respecto al framing original**.

### MUERTOS (descartados definitivamente)

1. **Dashboard obligaciones PyME EC** — contador da el servicio gratis, ticket no sostiene CAC, Siigo copia en 6 meses.
2. **Third-party risk UAFE** — ciclo enterprise incompatible con runway, 5 scrapers frágiles, riesgo legal LOPDP del scraping mismo, Plutto viene.
3. **Voice AI inglés USA/EU** — 30+ competidores, compliance USA 2-4 meses antes de primer dollar, founder EC sin red USA tech.
4. **ARCSA farmacias standalone** — TAM USD 100-200K techo, canal Difare 8-14 meses, SOFIA/Dimia reactivan. (Sobrevive solo fusionado con Enregla Multi-Sede).
5. **Enregla Multi-Sede standalone** — ciclo B2B 2-4 meses incompatible con runway; sobrevive solo fusionado con un canal pre-existente (Difare para farmacias).
6. **Vanta-lite USA SMB state privacy** — 20+ competidores seed-Series A, content legal USA USD 12-30K, compliance USA operativa 2-4 meses.
7. **Enregla Multi-Sede USA franchisee** — Harbor Compliance 15-20 años, content 500-1,000 permit types requiere USD 20-70K legal research, franchisors controlan procurement.
8. **Bundle LOPDP+UAFE+Enregla EC** — 300h de construcción en 90h disponibles, imposible física.

### La pregunta más incómoda que debería responderse antes de arrancar

**¿Cuántas semanas de runway real tiene el cliente después de los 12 días de Claude Code?** Todas las iteraciones previas asumen "3-6 meses de runway" sin validarlo. Si el cliente tiene 6+ meses reales y vive barato, los candidatos SOBREVIVIENTES son ejecutables. Si tiene 2-3 meses reales, **ningún candidato de este ejercicio funciona** — todos requieren al menos 60-90 días post-launch para cerrar los primeros 5-10 clientes pagos, y ninguno genera USD 3-5K MRR (break-even realista de un solista ecuatoriano) antes del mes 4-6.

Toda la estrategia de "construir producto + vender solista" asume que el cliente aguanta 4-6 meses sin ingreso del producto. Si esa asunción es falsa, la respuesta correcta no es elegir un candidato, sino: **aceptar un contrato de consultoría UX/UI por 3-6 meses para extender runway** y construir el producto en paralelo como side-project. Esta es la pregunta que iter-10 no debería evitar.

---

**Word count estimado:** ~7,800 palabras.

**Fin iter-09.** Próximo paso: iter-10 síntesis final con top 3 definitivo basado en supervivientes (pivoteados) + escenarios de runway del cliente.
