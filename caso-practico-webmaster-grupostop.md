# Caso Práctico — WebMaster Digital · GrupoStop

> **Candidato:** Antonio Luis Martínez
> **Fecha:** Marzo 2026
> **Rol:** Web Master Digital

---

## Nota previa

Antes de entrar en materia, quiero ser transparente sobre cómo he elaborado este documento, porque creo que esa transparencia es en sí misma relevante para el perfil que buscan.

He utilizado IA como herramienta de apoyo para estructurar y redactar parte del contenido. Sin embargo, el punto de partida no fue pedirle a una IA que resolviera el caso: fue investigar GrupoStop. Revisé la web actual, analicé su presencia en buscadores, exploré cómo aparecen posicionadas sus clínicas en ciudades como Madrid, Barcelona o Valencia, identifiqué puntos de mejora evidentes en la experiencia de usuario, y contrasté la propuesta técnica con lo que realmente existe en el mercado de herramientas como Shopify, HubSpot o Flowww.

A partir de ese análisis propio, usé la IA para acelerar la redacción y la estructuración de ideas, pero supervisando cada decisión: descartando lo que no encajaba con el negocio real de GrupoStop, editando lo que sonaba genérico, y añadiendo de primera mano los razonamientos que solo tienen sentido si has mirado de verdad cómo funciona una empresa de este sector.

Como ya comenté con Nacho en la primera llamada, y posteriormente con Belén y Mónica, mi forma de trabajar integra la IA como acelerador del proyecto. No como atajo, sino como multiplicador: tareas que sin IA llevarían una semana, con un uso bien dirigido se resuelven en un día, con el mismo nivel de calidad o superior. Eso libera tiempo para lo que realmente importa — estrategia, análisis, toma de decisiones y ejecución — que es donde está el valor real de este rol.

El resultado es un documento en el que la IA ha sido un copiloto, no el piloto. Creo que esa es la forma correcta de trabajar hoy: no ignorar las herramientas disponibles, sino saber exactamente cuándo confiar en ellas y cuándo no.

---

## Introducción y enfoque estratégico

GrupoStop opera en un sector de alta competencia local (depilación láser y estética), donde la captación digital es el principal motor de negocio. La web no es un escaparate pasivo, sino una **máquina de generación de leads calificados**.

El objetivo de este proyecto no es solo "trasladar" la web a Shopify, sino construir un **ecosistema digital integrado** donde:

- Shopify actúe como frontend de captación y venta de servicios
- HubSpot centralice la relación con el lead/paciente
- Flowww (ERP) gestione la operativa clínica (citas, sesiones, facturación)
- El DWH consolide la visión 360° para la toma de decisiones

---

## Parte 1 — Arquitectura y desarrollo en Shopify

### 1.1 Estrategia general: Shopify para venta de servicios

Shopify es nativamente una plataforma de e-commerce de productos físicos, pero puede adaptarse perfectamente para servicios estéticos con las siguientes decisiones de arquitectura:

- Los **tratamientos** se modelan como productos sin inventario ni envío
- Los **centros** se gestionan como páginas de localización con metafields
- Las **citas** no se finalizan en Shopify; Shopify captura la intención y redirige o integra con Flowww

### 1.2 Theme base

**Opción recomendada: Dawn (oficial de Shopify) como base**

Razones:

- Construido sobre el sistema de secciones y bloques nativo de Shopify 2.0
- Performance óptima out-of-the-box (carga <2s en móvil)
- Código limpio, mantenible y sin deuda técnica
- Permite personalización profunda via Liquid + CSS sin romper actualizaciones

Alternativa premium si se requiere mayor riqueza visual sin desarrollo a medida: **Prestige** (Maestrooo). Indicado si el diseñador tiene assets de alta calidad y no hay presupuesto para desarrollo custom extenso.

### 1.3 Uso de Liquid

Liquid es el lenguaje de plantillas de Shopify. La estrategia de uso sería:

```liquid
{% comment %} Ejemplo: renderizado dinámico de tratamientos por categoría {% endcomment %}
{% assign tratamientos_laser = collections['depilacion-laser'].products %}
{% for producto in tratamientos_laser %}
  {% render 'card-tratamiento', producto: producto %}
{% endfor %}
```

**Buenas prácticas aplicadas:**

- Uso de `{% render %}` en lugar de `{% include %}` (mejor rendimiento, variables aisladas)
- Metafields para extender el modelo de datos: zona corporal, número de sesiones, tiempo de tratamiento, contraindicaciones
- Snippets reutilizables para componentes de UI (cards, badges, CTAs)
- Filtros Liquid para formatear precios, fechas y textos dinámicos

### 1.4 Secciones y bloques reutilizables

El sistema de secciones de Shopify 2.0 permite que el equipo de marketing edite la web sin intervención técnica. Las secciones clave a desarrollar:

| Sección                     | Uso                                                           |
| ---------------------------- | ------------------------------------------------------------- |
| `hero-principal`           | Banner principal con CTA de reserva, configurable por página |
| `lista-tratamientos`       | Grid de cards de servicios filtrable por categoría           |
| `mapa-clinicas`            | Mapa interactivo con tarjetas de cada centro                  |
| `testimonio-pacientes`     | Carousel con valoraciones reales y foto                       |
| `faq-acordeon`             | Preguntas frecuentes por tratamiento (soporte schema FAQPage) |
| `cta-diagnostico-gratuito` | Bloque de conversión con formulario embebido de HubSpot      |
| `comparador-metodos`       | Tabla comparativa láser vs otros métodos (contenido SEO)    |
| `galeria-antes-despues`    | Galería con resultados reales (con lazy loading nativo)      |

### 1.5 Apps externas recomendadas

#### SEO

- **SEO Manager** (para Shopify): Gestión de meta titles, descriptions, redirects masivos y auditoría interna. Mejor opción all-in-one dentro del ecosistema Shopify.
- **Schema Plus for SEO**: Implementación de rich snippets sin código (LocalBusiness, servicio, FAQ, reseñas). Esencial para GrupoStop dado el componente local.

**Justificación:** El SEO técnico no debe depender solo del Developer; estas apps permiten que el equipo de marketing mantenga el día a día sin tocar código.

#### Formularios avanzados

- **HubSpot Shopify Integration** (app oficial): Embebe formularios HubSpot directamente y sincroniza contactos automáticamente, incluyendo actividad de navegación.
- **Typeform** (via embed): Para cuestionarios de diagnóstico de tipo "¿qué tratamiento es para mí?", con lógica condicional y mayor conversión que formularios estáticos.

**Justificación:** Los formularios son el punto de conversión crítico. Un formulario nativo sin lógica condicional tiene tasas de conversión notablemente menores en servicios estéticos donde el usuario necesita orientación.

#### Integración CRM

- **HubSpot for Shopify** (oficial): Sincronización bidireccional de contactos, pedidos/servicios contratados y actividad web.
- **Zapier / Make (Integromat)**: Para flujos complejos o integraciones no cubiertas nativamente (p.ej. Shopify → Flowww).

#### Analítica

- **Google Analytics 4** via Shopify Customer Events (nueva arquitectura server-side de GA4 en Shopify)
- **Hotjar/Clarity**: Mapas de calor, grabaciones de sesión y encuestas en página. Indispensable para CRO.
- **Lucky Orange**: Alternativa a Hotjar más ligera, con live chat integrado.

**Justificación:** GA4 solo da el "qué"; Hotjar/Lucky Orange dan el "por qué". Ambos son necesarios para un ciclo de mejora continua real.

#### A/B Testing

- **Shoplift**: La herramienta de A/B testing nativa más integrada con Shopify. Permite testar secciones completas sin afectar a GA4 ni al SEO.
- **VWO (Visual Website Optimizer)**: Opción enterprise si se quiere testing más sofisticado con segmentación por audiencias de HubSpot.

**Justificación:** Google Optimize fue discontinuado en 2023. Shoplift es la opción más pragmática y rápida de implementar para un equipo pequeño con necesidad de iterar.

---

## Parte 4 — SEO técnico y estrategia de contenidos

### 4.1 Auditoría técnica inicial (primeras 4 semanas)

Ante una migración a una nueva plataforma, el primer riesgo es **perder posicionamiento existente**. El protocolo de migración SEO incluye:

1. **Exportar y mapear todas las URLs actuales** (crawl con Screaming Frog)
2. **Crear el plan de redirecciones 301** antes del lanzamiento (sin excepción)
3. **Verificar que no hay redirect chains** (A→B→C cuesta autoridad)
4. **Configurar Google Search Console** desde el día 1 en el nuevo dominio

### 4.2 SEO técnico: checklist de implementación

**Indexación y rastreo:**

- `robots.txt` correctamente configurado (bloquear colecciones de admin, carrito, etc.)
- Sitemap XML dinámico: tratamientos, clínicas, blog, páginas de ciudad — enviado a GSC
- Paginación con `rel="next"` / `rel="prev"` o carga infinita controlada
- Evitar contenido duplicado entre colecciones y productos via canonicals

**Canonical tags:**

- Cada URL con parámetros (`?sort=precio&color=rojo`) apunta al canonical limpio
- Las páginas de tratamiento por ciudad (SEO local) tienen su propio canonical, NO apuntan a la página genérica

**Schema Markup — crítico para GrupoStop:**

```json
{
  "@type": "MedicalBusiness",
  "name": "GrupoStop — Clínica Depilación Láser Madrid",
  "geo": { "@type": "GeoCoordinates", "latitude": "40.41", "longitude": "-3.70" },
  "openingHours": ["Mo-Fr 09:00-20:00", "Sa 10:00-14:00"],
  "aggregateRating": { "@type": "AggregateRating", "ratingValue": "4.8", "reviewCount": "312" },
  "hasOfferCatalog": {
    "@type": "OfferCatalog",
    "name": "Tratamientos de Depilación Láser"
  }
}
```

Schemas prioritarios: `LocalBusiness` / `MedicalBusiness`, `Service`, `FAQPage`, `BreadcrumbList`, `Review`.

**Velocidad y Core Web Vitals:**

- **LCP (Largest Contentful Paint):** imagen hero en formato WebP, `fetchpriority="high"`, servida desde CDN de Shopify (Fastly)
- **CLS (Cumulative Layout Shift):** dimensiones explícitas en todas las imágenes y iframes; reservar espacio para fuentes con `font-display: swap`
- **INP (Interaction to Next Paint):** diferir scripts de terceros (Hotjar, chat) con `defer` o carga condicionada al primer scroll/click
- **FCP (First Contentful Paint:** CSS crítico inline; no bloquear render con stylesheets de app no visibles above the fold

### 4.3 SEO local — ventaja competitiva de GrupoStop

GrupoStop compite localmente en múltiples ciudades. La estrategia de SEO local es clave:

- **Landing pages por ciudad y clínica:** `/clinica-depilacion-laser-madrid-centro/`, `/clinica-depilacion-laser-barcelona/`
- Cada página incluye: NAP (nombre, dirección, teléfono) consistente con Google Business Profile, embed de Google Maps, reseñas locales, schema `LocalBusiness`
- **Google Business Profile:** optimizar ficha de cada centro con fotos, servicios, horarios y gestión activa de reseñas
- **Consistencia NAP** en todos los directorios relevantes (Doctolib, Top Doctors, Yelp, directorios estéticos)

### 4.4 Estrategia de contenidos SEO

- **Clúster temático principal:** "Depilación Láser" → páginas pilar + artículos satélite (precio, zonas del cuerpo, piel oscura, embarazo, etc.)
- **Blog:** al menos 2 contenidos/mes con keywords de volumen medio-bajo y alta intención
- **Linkbuilding:** notas de prensa en medios de salud/belleza, colaboraciones con influencers del sector, menciones en medios locales

---

## Parte 5 — Integración con CRM (HubSpot)

### 5.1 Arquitectura de la integración

```
[Shopify Web]
     │
     ├─ Formularios HubSpot embebidos (nativo)
     ├─ HubSpot tracking script (comportamiento web)
     └─ Shopify Customer Events → HubSpot via webhook
          │
          ▼
    [HubSpot CRM]
     │
     ├─ Contacto creado/actualizado con scoring
     ├─ Workflow de asignación automática a clínica
     ├─ Secuencias de nurturing por email/SMS
     └─ Conexión con Flowww ERP via API / Zapier
          │
          ▼
     [Flowww ERP]
     - Creación de cita
     - Historial de sesiones
     - Facturación
```

### 5.2 Formularios web

**Tipología de formularios en la web:**

| Formulario            | Trigger                | Campos mínimos                                             |
| --------------------- | ---------------------- | ----------------------------------------------------------- |
| Diagnóstico gratuito | CTA principal          | Nombre, teléfono, email, clínica, tratamiento de interés |
| Reserva de cita       | Página de tratamiento | Nombre, teléfono, email, zona horaria preferida            |
| Más información     | Páginas de contenido  | Nombre, email, consulta                                     |
| Pop-up de salida      | Exit intent            | Email + tratamiento                                         |

**Implementación técnica:**

- Formularios creados en HubSpot y embebidos via código nativo (no iframes pesados)
- Campos ocultos capturan automáticamente: `utm_source`, `utm_medium`, `utm_campaign`, `utm_content`, página de origen, dispositivo
- Captura del contexto de navegación (páginas visitadas antes de convertir) via HubSpot tracking

**RGPD / compliance:**

- Checkbox de consentimiento obligatorio vinculado a la política de privacidad
- Registro del consentimiento almacenado en HubSpot (campo `Legal Basis`)
- Doble opt-in opcional para la lista de email marketing

### 5.3 Seguimiento de leads y flujo de datos

**Pipeline en HubSpot:**

```
Lead Nuevo → Contactado → Diagnóstico Agendado → Diagnóstico Realizado → Presupuesto enviado → Cliente
```

**Automatizaciones clave:**

1. **Inmediata (0-5 min):** Email de confirmación automático al lead + notificación interna al equipo del centro más cercano
2. **Si no hay respuesta en 24h:** Tarea automática asignada al comercial + recordatorio SMS
3. **Si el lead no convierte en 7 días:** Entrada en secuencia de nurturing (3-5 emails con contenido educativo sobre el tratamiento)
4. **Lead scoring:** Puntuación automática basada en tratamiento de interés, visitas a páginas de precio, apertura de emails

**Integración Flowww ↔ HubSpot:**

- Al cerrar la cita en Flowww, se actualiza el deal en HubSpot como "Cita confirmada"
- Al finalizar la primera sesión, el contacto pasa a segmento "Cliente activo"
- Datos de facturación de Flowww se sincronizan al DWH para reporting de atribución

### 5.4 Control de calidad del dato

- **Validación en origen:** formato de teléfono (regex), email válido, campo nombre no vacío
- **Deduplicación en HubSpot:** configurar merge automático por email y/o teléfono
- **Normalización:** estandarizar nombres de clínicas, tratamientos y fuentes UTM con listas de control
- **Auditoría mensual:** revisar contactos sin actividad, duplicados, y campos incompletos en HubSpot
- **Propiedades requeridas:** configurar HubSpot para que los comerciales no puedan mover un deal de etapa sin completar campos clave (teléfono verificado, clínica asignada, tratamiento de interés)

---

## Parte 6 — Plan de mejora continua (primer año)

### Mes 1-2: Estabilización post-lanzamiento

- Monitorizar Core Web Vitals diariamente en Google Search Console
- Verificar que todas las redirecciones 301 funcionan correctamente
- Revisar indexación del nuevo sitemap en GSC
- Configurar dashboards de analítica en Looker Studio (o HubSpot Reports):
  - Tráfico orgánico vs. paid vs. directo
  - Tasa de conversión por formulario y por clínica
  - Costo por lead por canal
- Instalar Hotjar y comenzar a recopilar grabaciones de sesión

### Trimestre 1 (Mes 1-3): Bases y primeros datos

**SEO:**

- Completar optimización on-page de las 20 páginas con mayor potencial de tráfico
- Publicar primeros 6 artículos de blog (2/mes) con keywords priorizados
- Corregir errores técnicos detectados en el crawl post-lanzamiento

**CRO:**

- Análisis de heat maps en páginas de tratamiento y homepage
- Identificar los 3 puntos de fricción más comunes en el embudo

**Analytics:**

- Validar que los eventos de conversión de GA4 están bien configurados (formulario enviado, clic en teléfono, reserva iniciada)

### Trimestre 2 (Mes 4-6): Primeras iteraciones

**SEO:**

- Primer reporte de posicionamiento: keywords ganadas/perdidas, páginas que suben/bajan
- Lanzar estrategia de linkbuilding con 2-3 publicaciones externas por mes

**CRO:**

- Primer A/B test: variante del CTA principal (texto, color, posición)
- Optimizar el formulario de diagnóstico gratuito según datos de abandono
- Test de landing específica para campaña de paid media

**Analytics:**

- Implementar funnel de conversión completo en GA4 (desde sesión hasta lead en HubSpot)
- Comenzar a medir Lead Quality Score: % de leads que pasan a cita

### Trimestre 3 (Mes 7-9): Crecimiento y optimización

**SEO:**

- Expansión de contenidos a keywords de ciudad/barrio (SEO hiperlocal)
- Revisión y mejora de páginas posicionadas en top 5-10 para empujar a top 3

**CRO:**

- Implementar pop-up de exit intent en páginas de alta salida
- Personalización de CTA según fuente de tráfico (paid vs. orgánico vs. social)

**Nuevas funcionalidades:**

- Calculadora interactiva de coste de tratamiento ("¿Cuánto cuesta depilarte las piernas?")
- Sección de resultados antes/después con filtro por zona corporal

### Trimestre 4 (Mes 10-12): Consolidación y planificación año 2

- Auditoría SEO completa anual
- Reporte de ROI por canal digital
- Revisión del pipeline de HubSpot: tasas de conversión por etapa, SLA de contacto
- Planificar roadmap técnico del año siguiente: nuevas integraciones, mejoras de UX, expansión a nuevas ciudades
- Evaluación de nuevas funcionalidades según datos: chat bot de diagnóstico, programa de fidelización, referral program

---

## Parte 7 — Flujo técnico: del lead a la compra

### 7.1 Visión general del ecosistema

```
[USUARIO]
   │
   ▼
[WEB SHOPIFY] ─── Captación de intención ──────────────────────────┐
   │                                                                │
   │ Formulario / CTA reserva                                       │
   ▼                                                                │
[HUBSPOT CRM] ─── Gestión y nurturing del lead ─────────────────┐  │
   │                                                             │  │
   │ Lead calificado / cita solicitada                           │  │
   ▼                                                             │  │
[FLOWWW ERP] ─── Operativa clínica ──────────────────────────┐  │  │
   │                                                          │  │  │
   │ Datos de sesiones, pagos, fidelización                   │  │  │
   ▼                                                          ▼  ▼  ▼
[DWH] ──────────── Consolidación y reporting ─ Looker Studio / BI
```

### 7.2 Flujo detallado paso a paso

Antes de describir el flujo, es importante destacar que **ambos modelos pueden y deben convivir**. Lo más probable es que GrupoStop quiera que Shopify sea el punto de venta directo del servicio — el usuario elige el tratamiento, paga y automáticamente todo el sistema se pone en marcha. Ese es el modelo más completo y el que tiene más sentido estratégico. Pero existe también un segundo modelo, más orientado a la captación de leads para tratamientos donde el cliente necesita orientación previa. A continuación se detallan ambos.

---

#### Modelo A — Compra directa en Shopify (modelo principal recomendado)

Este es el flujo más alineado con el objetivo de convertir Shopify en un canal de venta real de servicios. El usuario compra sin necesidad de hablar con nadie, y todo el sistema reacciona automáticamente.

1. El usuario llega a la web, explora tratamientos y decide comprar (p. ej. "Bono 6 sesiones depilación láser piernas")
2. Selecciona la clínica más cercana y completa el pago en Shopify (tarjeta, Klarna, etc.)
3. Shopify genera el pedido y dispara un webhook hacia **Make/Zapier**
4. Make orquesta las siguientes acciones en paralelo:
   - **HubSpot:** crea o actualiza el contacto como "Cliente" con el tratamiento contratado y el importe
   - **Flowww:** crea el paciente y el bono de sesiones correspondiente
   - **Flowww devuelve los horarios disponibles** para la primera sesión de la clínica seleccionada
5. El usuario recibe un email de confirmación de compra (Shopify) + un segundo email con el enlace para **elegir el slot de su primera cita** (Flowww o sistema de booking integrado)
6. Una vez elegida la cita, Flowww confirma la reserva y envía recordatorios automáticos 24h y 2h antes

```
Usuario paga en Shopify
        ↓
Make/Zapier (middleware)
    ├── HubSpot → Contacto actualizado a "Cliente"
    └── Flowww → Bono creado + horarios disponibles devueltos
        ↓
Email al usuario con link de reserva de primera cita
        ↓
Cita confirmada en Flowww → Recordatorios automáticos
```

---

#### Modelo B — Captación de lead + diagnóstico gratuito (para nuevos clientes indecisos)

Este flujo es complementario al anterior. Aplica cuando el usuario no está listo para comprar y necesita orientación previa, típicamente en su primera visita o ante tratamientos más complejos.

1. El usuario llega a la web por cualquier canal (orgánico, paid, social, email)
2. Los parámetros UTM son capturados automáticamente por HubSpot tracking script
3. El usuario navega por páginas de tratamiento; HubSpot registra su comportamiento (page views, tiempo en página, scroll depth)
4. El usuario completa el formulario de "Diagnóstico gratuito" o "Quiero más información"
5. La información del formulario incluye: nombre, email, teléfono, clínica más cercana, tratamiento de interés

**Activación (HubSpot):**

6. HubSpot crea el contacto en milisegundos (o actualiza si ya existe — deduplicación por email/teléfono)
7. Se dispara workflow de bienvenida:
   - Email automático de confirmación al lead
   - Notificación push/email al comercial asignado a esa clínica
   - Tarea creada en HubSpot: "Llamar en menos de 1 hora"
8. Si el lead no es contactado en el SLA definido → escalado automático a responsable de zona
9. Lead scoring actualizado dinámicamente según:
   - Tratamiento de interés (algunos tienen mayor LTV que otros)
   - Número de visitas a la web
   - Apertura de emails
   - Respuesta a mensajes

**Cualificación y cita (Flowww):**

10. El comercial llama al lead, cualifica la necesidad y propone el diagnóstico gratuito
11. La cita se crea en **Flowww ERP**
12. Flowww envía confirmación de cita al paciente (email + SMS)
13. El estado del deal en **HubSpot** se actualiza automáticamente a "Diagnóstico Agendado" via webhook → Make → HubSpot API
14. Recordatorios automáticos 24h y 2h antes de la cita

**Cierre:**

15. El paciente acude al diagnóstico gratuito en la clínica
16. El especialista realiza la valoración y presenta el presupuesto personalizado en Flowww
17. Si el paciente acepta → tratamiento registrado en Flowww, deal cerrado en HubSpot, campaña de bienvenida activada
18. Si el paciente no acepta → entra en secuencia de nurturing (follow-up a los 3, 7 y 14 días con testimonios y oferta si aplica)

---

#### Fase final — Retención y valor de vida del cliente (DWH + HubSpot)

19. Cada sesión completada en Flowww actualiza el historial del paciente
20. Al completar el tratamiento: NPS survey automático via HubSpot
21. Lógica de recompra: si el paciente tiene alta satisfacción (NPS > 8) → campaña de upsell (zona corporal adicional) o cross-sell (otro tratamiento estético)
22. **DWH** consolida todos los datos para:
    - Calcular CAC (Coste de Adquisición de Cliente) real por canal
    - LTV real del paciente
    - Tasa de conversión por fuente de tráfico, por clínica, por tratamiento
    - ROI de campañas de paid media
    - Dashboard ejecutivo para negocio

### 7.3 Stack técnico completo

| Capa                      | Herramienta           | Rol                                             |
| ------------------------- | --------------------- | ----------------------------------------------- |
| Frontend / Captación     | Shopify (Dawn custom) | Web, formularios, SEO, experiencia de usuario   |
| Marketing automation      | HubSpot CRM           | Gestión de leads, nurturing, scoring, pipeline |
| Operativa clínica        | Flowww ERP            | Citas, sesiones, historial paciente, cobros     |
| Integración / middleware | Make (Integromat)     | Flujos complejos entre sistemas sin código     |
| Data centralization       | Google BigQuery       | DWH para análisis y reporting                  |
| Business Intelligence     | Looker Studio         | Dashboards operativos y ejecutivos              |
| Analítica web            | GA4 + Hotjar/Clarity  | Comportamiento web y optimización              |
| Paid media                | Google Ads + Meta Ads | Captación pagada conectada a GA4 y HubSpot     |

---

## Conclusión

El proyecto de renovación digital de GrupoStop tiene un altísimo potencial de impacto si se ejecuta con la arquitectura correcta. Las claves del éxito son:

1. **Shopify bien configurado** como frontend de captación, no solo como e-commerce
2. **HubSpot como cerebro del lead**, con automatizaciones que garanticen velocidad de respuesta (el 78% de los leads se convierten con el primer contacto en menos de 1 hora)
3. **Flowww integrado**, no como silo, sino como parte del flujo digital
4. **Datos centralizados en el DWH** para medir el ROI real de cada euro invertido
5. **Cultura de mejora continua** basada en datos, no en intuiciones
