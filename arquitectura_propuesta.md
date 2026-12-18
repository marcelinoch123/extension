# Proyecto: Google Maps Business Data Extractor
## Documento de Arquitectura, Viabilidad y Diseño Técnico (Fase 0)

---

## A. Arquitectura Propuesta

```
┌─────────────────────────────────────────────────────────────┐
│                       NAVEGADOR CHROME                      │
│                                                             │
│  [ Google Maps Web (DOM) ]                                  │
│              │                                              │
│              ▼ (Extracción de Place ID / Contexto URL)      │
│  [ Chrome Extension (Manifest V3) ]                         │
│    ├── Content Script (detector pasivo en maps.google.com)  │
│    ├── Service Worker / Background                          │
│    └── Popup / Side Panel UI                                │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTPS / REST (JSON)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                      BACKEND (LARAVEL)                      │
│                                                             │
│  [ API Router & Middleware (Auth, CORS, RateLimit) ]        │
│              │                                              │
│  [ PlaceService / Proxy Controller ]                        │
│    ├── 1. Cache Check (Redis / DB Cache)                    │
│    └── 2. Google Places API Client (New)                    │
│              │                                              │
│  [ Business Repository & Anti-duplicate Engine ]            │
│              │                                              │
│  [ Web Enrichment Service (Fase posterior: HTTP Client) ]   │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
               ▼                              ▼
┌──────────────────────────────┐ ┌─────────────────────────────┐
│  GOOGLE PLACES API (NEW)     │ │   BASE DE DATOS POSTGRESQL  │
│  - Place Details (New)       │ │   (Supabase / Local)        │
│  - Text / Nearby Search      │ │   - businesses              │
│  - Strict Field Masks        │ │   - searches / areas        │
│                              │ │   - extraction_logs         │
└──────────────────────────────┘ └──────────────┬──────────────┘
                                                │ REST API
                                                ▼
                                 ┌─────────────────────────────┐
                                 │      PANEL WEB / DASHBOARD  │
                                 │      (Vue 3 / Nuxt 3)       │
                                 │      - Tablas / Filtros     │
                                 │      - Exportación CSV/XLSX │
                                 └─────────────────────────────┘
```

---

## B. Flujo de Información Detallado

1. **Detección en Google Maps:**
   - El usuario navega e interactúa en `maps.google.com`.
   - El *Content Script* de la extensión escucha cambios de URL (rutas pushState de Google Maps tipo `/maps/place/.../data=...!1s<place_id_hex_or_id>`) o intercepta el identificador canónico (`data-place-id`, `data-result-id` o Place ID) de forma no invasiva.
2. **Consulta al Backend:**
   - La extensión envía `POST /api/v1/places/lookup` con payload `{ "place_id": "ChIJ..." }` o coordenadas al backend en Laravel.
   - **Cero API Keys en el cliente:** La extensión nunca almacena credenciales de Google; solo se comunica con el backend autenticado.
3. **Procesamiento y Caché en Backend:**
   - El backend verifica si el `place_id` ya existe en la base de datos PostgreSQL con fecha de actualización reciente (< 30 días, configurable).
   - Si existe y es válido, retorna el registro existente (costo $0 Google API).
   - Si no existe o expiró la caché, invoca la **Google Places API (New)** vía HTTP REST con un header `X-Goog-FieldMask` estricto.
4. **Respuesta y Presentación:**
   - El backend normaliza la respuesta a un DTO estándar, lo persiste/actualiza en PostgreSQL y responde JSON a la extensión.
   - La UI del Popup / SidePanel renderiza los datos (Nombre, Teléfono, Web, Horarios, Rating, Dirección, Estado).
5. **Dashboard & Exportación:**
   - El panel web consume `/api/v1/businesses` para listado paginado, búsqueda multicriterio, filtros y exportación a CSV / XLSX / JSON.

---

## C. Justificación de Tecnologías

| Componente | Tecnología Seleccionada | Justificación Técnica |
| :--- | :--- | :--- |
| **Extensión** | **Chrome Manifest V3 + TypeScript + Tailwind (Vite build)** | TypeScript garantiza tipado estricto para los esquemas de Google API; Vite genera bundles livianos y compatibles con Service Workers de MV3. |
| **Backend** | **Laravel 11+ (PHP 8.3+)** | Ecosistema maduro para API REST, migraciones robustas, validación estricta (`FormRequests`), manejo nativo de colas, rate limiting y cliente HTTP integrado (`Http::withHeaders()`). |
| **Hosting Backend** | **Render (Web Service / Docker)** | PaaS moderno con despliegue continuo desde Git, certificados SSL/TLS automáticos, soporte de variables de entorno seguras y escalado horizontal. Ideal para servir la API a múltiples usuarios de la extensión. |
| **Base de Datos** | **PostgreSQL (Supabase o Render Managed DB)** | Soporte nativo para `JSONB` (horarios estructurados, metadatos variables), índices `GIN` y extensiones espaciales (`PostGIS`) óptimas para búsquedas geográficas por rectángulos/polígonos. |
| **Dashboard** | **Nuxt 3 / Vue 3 + Tailwind CSS** | Reactividad fluida, renderizado rápido de tablas masivas, componentes modulares y bajo consumo de recursos (alojable como Static Site en Render/Cloudflare/Vercel). |
| **Exportación** | **Laravel Excel / OpenSpout** | Generación de XLSX y CSV por streaming (memory-efficient) evitando desbordamiento de RAM al exportar miles de registros. |

### Consideraciones de Producción en Render:
* **Despliegue vía Docker:** Empaquetar Laravel con PHP 8.3 + Nginx (o FrankenPHP) garantiza paridad exacta local/producción sin depender de versiones fijas del runtime del host.
* **Manejo de Cold Starts (Tier Free):** Si se utiliza el plan gratuito de Render, el servicio se suspende tras 15 minutos de inactividad (~50s de reactivación en la primera llamada de la extensión). Para producción multiusuario se recomienda plan Individual ($7/mes) o un worker/ping periódico durante horarios operativos.
* **Almacenamiento Efímero:** El filesystem de Render es efímero; sesiones, caché y jobs se configuran mediante base de datos o Redis, nunca en disco local.

---

## D. Matriz de Disponibilidad de Datos

| Dato | Fuente Principal | Disponible en API | Método / Endpoint | Fuente Secundaria (Si aplica) |
| :--- | :--- | :---: | :--- | :--- |
| **Nombre comercial** | Google Places | **Sí** | `places.displayName` | — |
| **Categoría principal / Tipos** | Google Places | **Sí** | `places.primaryType`, `places.types` | — |
| **Dirección formateada** | Google Places | **Sí** | `places.formattedAddress` | — |
| **Coordenadas (Lat / Lng)** | Google Places | **Sí** | `places.location` | — |
| **Teléfono nacional / int.** | Google Places | **Sí** | `places.nationalPhoneNumber`, `places.internationalPhoneNumber` | Sitio web de la empresa |
| **Sitio web oficial** | Google Places | **Sí** | `places.websiteUri` | — |
| **Rating y conteo de reseñas** | Google Places | **Sí** | `places.rating`, `places.userRatingCount` | — |
| **Horarios y apertura actual** | Google Places | **Sí** | `places.regularOpeningHours`, `places.currentOpeningHours` | — |
| **Rango de precios** | Google Places | **Sí** | `places.priceLevel` | — |
| **URL de Google Maps** | Google Places | **Sí** | `places.googleMapsUri` | — |
| **Place ID oficial** | Google Places | **Sí** | `places.id` | — |
| **Email de contacto** | Web de la empresa | **NO** (Google no lo provee) | *N/A en Places API* | Crawler pasivo (mailto:, regex en `/contacto`, footer) |
| **Redes sociales / WhatsApp** | Web de la empresa | **NO** (Google no lo provee) | *N/A en Places API* | Extracción de links `wa.me`, Facebook, Instagram, LinkedIn |

---

## E. Análisis y Control de Costos (Google Places API New)

### Estructura de SKUs (Places API New)
Google factura según los campos solicitados en el header `X-Goog-FieldMask`:
1. **Essentials / Basic ($0 o bajo costo):** `id`, `displayName`, `formattedAddress`, `location`, `types`.
2. **Contact / Pro (~ $3.00 USD por 1,000 requests):** `nationalPhoneNumber`, `internationalPhoneNumber`, `websiteUri`, `regularOpeningHours`.
3. **Atmosphere / Enterprise (~ $5.00 USD por 1,000 requests):** `rating`, `userRatingCount`, `priceLevel`, `reviews`.

### Estrategias de Reducción de Costos
* **Field Masking Estricto:** Prohibido usar `*` o `places.*`. Solicitar explícitamente solo los campos necesarios:
  `X-Goog-FieldMask: id,displayName,formattedAddress,location,types,nationalPhoneNumber,websiteUri,rating,userRatingCount,regularOpeningHours.weekdayDescriptions`
* **Deduplicación Pre-Query:** Comprobar si el `place_id` existe en base de datos antes de disparar la consulta HTTP a Google.
* **Caché en Backend:** Almacenar la respuesta completa; no re-consultar el mismo lugar durante el ciclo de vida de la búsqueda.
* **Búsqueda por Área Gradual:** En escaneos de área (Nearby / Text Search), solicitar solo datos básicos (`id`, `displayName`, `location`) para listar y permitir al usuario elegir cuáles inspeccionar o importar en detalle.

---

## F. Limitaciones Técnicas y Operativas

1. **Ausencia de Emails en Google Places:** Google Maps Platform nunca retorna correos electrónicos. La única vía ética es la inspección pública del sitio web del negocio.
2. **Límites de Resultados por Área (Places Text/Nearby Search):** Google limita las respuestas a un máximo de 20 resultados por página (hasta un tope de 60 por búsqueda con tokens de paginación). Para cubrir áreas extensas se requiere subdividir el área geográfica en rejillas (grid bounding boxes).
3. **Variabilidad de Datos:** Negocios sin sitio web, sin teléfono o dados de baja (`business_status = CLOSED_PERMANENTLY`). El backend y la UI deben admitir campos `null` de forma nativa sin fallar.
4. **Manifest V3 Service Workers:** Los background scripts se suspenden por inactividad. El almacenamiento de estado debe residir en `chrome.storage.local` o en la API, no en variables globales de memoria del service worker.

---

## G. Estrategia de Seguridad

* **Centralización de Secretos:** La `GOOGLE_MAPS_API_KEY` reside exclusivamente en el archivo `.env` del backend Laravel (`config/services.php`).
* **Protección del Backend:**
  - Token de API / Sanctum para comunicación entre Extensión y Backend.
  - Rate limiting por IP y por API Token en Laravel (`throttle:60,1`).
  - Validación de origen (`CORS`) restringiendo llamadas a la ID de la extensión (`chrome-extension://<id>`).
  - Validación estricta de payloads con `FormRequest`.

---

## H. Roadmap por Fases

| Fase | Alcance | Entregables |
| :---: | :--- | :--- |
| **Fase 0** | **Investigación y Arquitectura (Actual)** | Documento técnico, especificación de API y esquema de base de datos. |
| **Fase 1** | **PoC: Extracción Individual** | Extensión funcional en Maps → Detecta Place ID → Backend llama Places API → Renderiza datos en UI. |
| **Fase 2** | **Persistencia y Anti-duplicados** | Migraciones PostgreSQL, Modelos Eloquent, Deduplicación por `place_id`, Sistema de caché. |
| **Fase 3** | **Búsqueda Geográfica / Por Área** | Bounding box / Radio, Text & Nearby Search, paginación y normalización masiva. |
| **Fase 4** | **Dashboard Web** | Panel Nuxt 3 con tablas interactivas, filtros por categoría/ciudad/rating y estadísticas. |
| **Fase 5** | **Exportación de Datos** | Exportador streaming CSV, Excel (XLSX) y JSON. |
| **Fase 6** | **Enriquecimiento Web Opcional** | Servicio de crawler ético para emails y redes sociales desde el sitio web del negocio. |
| **Fase 7** | **Optimización y Hardening** | Monitoreo de cuotas, pruebas de carga, logs estructurados y auditoría de seguridad. |

---

## I. Alcance del MVP (Fase 1 - Proof of Concept)

El MVP se enfoca exclusivamente en resolver el flujo nuclear con cero complejidad superflua:
1. El usuario navega a Google Maps y hace clic en cualquier establecimiento.
2. El *Content Script* captura el Place ID o identificador del lugar.
3. El popup de la extensión muestra el botón *"Extraer Datos"*.
4. La extensión invoca al endpoint `POST /api/v1/places/lookup` del backend.
5. El backend consulta Google Places API (New) con Field Mask optimizado y retorna los datos estructurados.
6. La extensión visualiza: Nombre, Categoría, Dirección, Teléfono, Web, Rating, Total Reseñas y Estado.

---

## J. Estructura de Directorios del Proyecto

```text
automatizacion_googlemaps/
├── extension/                 # Chrome Extension (Manifest V3)
│   ├── manifest.json
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── src/
│       ├── background/        # Service Worker
│       │   └── index.ts
│       ├── content/           # Content Script para Google Maps
│       │   └── maps-detector.ts
│       ├── popup/             # UI Popup / SidePanel
│       │   ├── index.html
│       │   ├── App.vue / App.tsx
│       │   └── popup.css
│       └── utils/             # API client, types, storage helpers
│           ├── api.ts
│           └── types.ts
│
├── backend/                   # Laravel 11 API
│   ├── app/
│   │   ├── Http/
│   │   │   ├── Controllers/Api/V1/
│   │   │   │   ├── PlaceController.php
│   │   │   │   └── BusinessController.php
│   │   │   └── Requests/
│   │   ├── Models/
│   │   │   └── Business.php
│   │   └── Services/
│   │       └── GooglePlacesService.php
│   ├── config/
│   │   └── services.php
│   ├── database/
│   │   └── migrations/
│   ├── routes/
│   │   └── api.php
│   ├── .env.example
│   └── composer.json
│
├── frontend/                  # Dashboard (Nuxt 3 / Vue 3)
│   ├── pages/
│   │   ├── index.vue          # Dashboard & Estadísticas
│   │   └── businesses/        # Tabla y filtros
│   ├── components/
│   ├── composables/
│   ├── package.json
│   └── nuxt.config.ts
│
├── prompt.md
├── skills.md
├── arquitectura_propuesta.md
└── README.md
```
