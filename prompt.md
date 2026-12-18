# Proyecto: Google Maps Business Data Extractor

## 1. Objetivo general

Quiero desarrollar una herramienta profesional para recopilar información pública de empresas/lugares disponibles mediante Google Maps.

La herramienta debe funcionar principalmente mediante una **extensión de navegador (Chrome/Chromium)** y un **backend**, utilizando preferentemente las APIs oficiales de Google Maps Platform / Places API (New).

El objetivo NO es simplemente hacer scraping del HTML de Google Maps.

Quiero construir una arquitectura robusta que permita:

1. Seleccionar una empresa directamente desde Google Maps.
2. Obtener su información mediante Google Places API.
3. Seleccionar una zona geográfica del mapa.
4. Buscar empresas dentro de esa zona.
5. Obtener información detallada de cada empresa.
6. Complementar determinados datos públicos mediante la página web de la empresa cuando sea legal y técnicamente apropiado.
7. Evitar duplicados.
8. Almacenar los resultados.
9. Visualizar los resultados en una interfaz.
10. Exportarlos posteriormente a CSV/Excel/JSON.

La aplicación debe estar diseñada desde el principio para poder crecer posteriormente a cientos o miles de registros.

---

# 2. IMPORTANTE: enfoque del proyecto

Antes de escribir código, analiza el proyecto y propón la arquitectura.

NO empieces directamente creando todos los archivos.

Primero debes:

- Analizar los requisitos.
- Identificar las limitaciones de Google Maps Platform.
- Identificar qué información puede obtenerse mediante Places API.
- Identificar qué información NO proporciona Places API.
- Determinar qué información podría obtenerse de la página web pública de una empresa.
- Diseñar el flujo completo.
- Proponer la estructura del proyecto.
- Explicar las decisiones técnicas.
- Identificar posibles problemas de costos, límites de API, duplicados, seguridad y escalabilidad.

Después de presentar la arquitectura, divide el desarrollo en fases.

---

# 3. Arquitectura deseada

La arquitectura inicial debe seguir aproximadamente este modelo:

Google Maps
↓
Extensión Chrome
↓
Identificación del lugar / Place ID
↓
Backend
↓
Google Places API (New)
↓
Datos del establecimiento
↓
Base de datos
↓
Panel web
↓
Exportación CSV / Excel / JSON

Para el futuro:

Google Maps
↓
Extensión
↓
Backend
├── Google Places API
│
└── Procesamiento de página web pública
↓
Datos adicionales
↓
Base de datos

No quiero que las API keys sensibles estén expuestas en la extensión.

Las credenciales de Google deben mantenerse en el backend cuando corresponda.

---

# 4. Tecnologías

Quiero priorizar tecnologías modernas, simples y gratuitas/open source para el desarrollo.

Propuesta inicial:

## Extensión

- Chrome Extension
- Manifest V3
- JavaScript o TypeScript
- HTML
- CSS
- Preferentemente TypeScript si no complica innecesariamente el proyecto

## Frontend / panel

Preferentemente:

- Vue 3
- Nuxt 3/4
- Tailwind CSS

Si consideras que otra alternativa es claramente superior para este proyecto, explica por qué antes de cambiarla.

## Backend

Preferentemente:

- Laravel
- PHP moderno
- API REST

## Base de datos

Preferentemente:

- PostgreSQL
- Puede utilizarse Supabase como infraestructura de base de datos si resulta conveniente.

## Exportación

- CSV
- Excel/XLSX
- JSON

---

# 5. Función principal: empresa individual

La primera funcionalidad que debe desarrollarse es:

## Flujo

1. El usuario entra a Google Maps.
2. Busca una empresa.
3. Selecciona una empresa.
4. La extensión detecta el contexto de la empresa.
5. La extensión obtiene el identificador necesario para consultar la información.
6. El backend consulta Google Places API.
7. El backend devuelve los datos.
8. La extensión muestra la información.

Ejemplo:

```text
Empresa seleccionada
        ↓
Identificación
        ↓
Place ID
        ↓
Backend
        ↓
Places API
        ↓
Datos

La interfaz debe mostrar claramente:

Nombre
Categoría
Dirección
Teléfono
Teléfono internacional
Sitio web
Coordenadas
Rating
Cantidad de reseñas
Horarios
Estado de apertura
Rango de precios
Tipos/categorías
Place ID
URL de Google Maps
Otros campos disponibles y útiles

IMPORTANTE:

No asumas que todos los campos estarán disponibles para todos los negocios.

La aplicación debe manejar correctamente:

campos inexistentes
campos nulos
empresas sin teléfono
empresas sin web
empresas sin horarios
empresas sin reseñas
etc.
6. Segunda funcionalidad: selección de área

Después de implementar correctamente la empresa individual, desarrollar:

Seleccionar área del mapa

El usuario debe poder seleccionar una zona geográfica.

Idealmente:

Rectángulo
Posteriormente polígono

Ejemplo conceptual:

+----------------------------------+
|                                  |
|       MAPA DE GOOGLE MAPS        |
|                                  |
|      +--------------------+      |
|      |                    |      |
|      |   ÁREA SELECCIONADA|      |
|      |                    |      |
|      +--------------------+      |
|                                  |
+----------------------------------+

          [ ESCANEAR ÁREA ]

La herramienta debe convertir la selección en coordenadas geográficas.

Por ejemplo:

north
south
east
west

Posteriormente debe buscar lugares dentro de esa zona mediante los mecanismos oficiales disponibles de Google Places API.

7. Búsqueda de empresas

El sistema debe permitir seleccionar:

Categoría

Ejemplos:

restaurantes
hoteles
clínicas
dentistas
talleres
tiendas
supermercados
inmobiliarias
gimnasios
colegios
etc.
Zona

Puede ser:

área seleccionada
radio
ubicación determinada
Texto de búsqueda

Ejemplo:

"restaurantes"
"talleres mecánicos"
"clínicas dentales"

La aplicación debe permitir posteriormente combinar:

Categoría
+
Ubicación
+
Texto de búsqueda
8. Manejo de resultados

Los resultados deben almacenarse temporalmente y posteriormente poder guardarse.

Ejemplo:

Encontradas: 87 empresas

Con teléfono: 72
Con página web: 51
Con rating: 84
Con reseñas: 84

Mostrar una tabla:

Empresa	Categoría	Teléfono	Web	Rating	Reseñas	Dirección

Debe existir:

búsqueda
filtros
ordenamiento
paginación
selección múltiple
eliminación de registros
detección de duplicados
9. Sistema anti-duplicados

Es muy importante.

La aplicación NO debe considerar como empresas diferentes:

Empresa XYZ
Empresa XYZ S.R.L.
Empresa XYZ - Santa Cruz

si realmente corresponden al mismo Place ID.

El identificador principal para evitar duplicados debe ser el identificador oficial del lugar cuando esté disponible.

La base de datos debe tener restricciones adecuadas.

10. Datos adicionales mediante página web

Google Places API no necesariamente proporciona todos los datos que quiero.

Por ejemplo, el correo electrónico puede no estar disponible directamente.

Por eso debe existir una segunda etapa opcional.

Si la empresa tiene:

https://empresa.com

el backend podría analizar públicamente determinadas páginas:

página principal
contacto
nosotros
footer
páginas públicas relevantes

Buscar posibles datos públicos como:

email
teléfono
WhatsApp
Facebook
Instagram
LinkedIn

IMPORTANTE:

Esta funcionalidad debe diseñarse respetando:

robots.txt cuando corresponda
términos de servicio
restricciones legales
rate limits
privacidad
evitar scraping agresivo
no intentar acceder a contenido privado
no evadir mecanismos de seguridad
no saltarse CAPTCHA
no evadir bloqueos

Si existe alguna duda sobre si un método es apropiado, utilizar la alternativa oficial.

11. Base de datos

Diseñar una estructura adecuada.

Como mínimo debería existir una entidad:

businesses

Con información similar a:

id
place_id
name
primary_category
categories
address
latitude
longitude
phone
international_phone
website
google_maps_url
rating
review_count
price_level
opening_hours
business_status
email
whatsapp
facebook
instagram
linkedin
source
created_at
updated_at

No copies exactamente esta estructura sin analizarla.

Diseña correctamente:

tipos de datos
índices
relaciones
campos JSON cuando corresponda
restricciones
timestamps
unique constraints

Explica las decisiones.

12. API backend

Crear una API REST clara.

Ejemplo conceptual:

POST /api/places/search
GET  /api/places/{placeId}
POST /api/places/import
GET  /api/businesses
GET  /api/businesses/{id}
DELETE /api/businesses/{id}
GET  /api/export/csv
GET  /api/export/xlsx

No es obligatorio utilizar exactamente estas rutas.

Diseña una API coherente y RESTful.

13. Seguridad

La seguridad es una prioridad.

Nunca colocar:

GOOGLE_API_KEY
DATABASE_PASSWORD
SECRET_KEY

directamente en:

JavaScript de la extensión
frontend público
repositorio GitHub
código cliente

Utilizar variables de entorno.

Ejemplo:

.env

y:

.env.example

Debe existir una estrategia para:

autenticación
autorización
rate limiting
validación
sanitización
protección de endpoints
CORS
manejo de errores
logs
14. Control de costos de Google Maps

Este punto es MUY importante.

Antes de implementar consultas masivas, analiza:

Places API (New)
Place Details
Nearby Search
Text Search
campos solicitados
Field Masks
costos
límites
cuotas
número de solicitudes

No solicitar campos innecesarios.

Utilizar Field Masks correctamente.

La aplicación debe estar diseñada para minimizar solicitudes.

Por ejemplo:

Primera consulta:
datos básicos

Segunda consulta:
solo si el usuario solicita información adicional

cuando esto sea compatible con la estructura de precios y funcionamiento de Google.

Antes de implementar búsquedas masivas, explica claramente cuánto podría costar una operación aproximada.

15. Caché

Evitar consultar repetidamente la misma empresa.

Ejemplo:

Place ID:
ChIJxxxxxxxx

Si ya tenemos información reciente de ese Place ID, reutilizarla cuando sea apropiado.

Diseñar:

cache
fecha de actualización
actualización manual
actualización automática opcional
16. Extensión de Chrome

La extensión debe tener una interfaz profesional y sencilla.

Debe incluir inicialmente:

Google Maps Data Extractor

[Empresa seleccionada]

Nombre:
...

Teléfono:
...

Web:
...

Rating:
...

Dirección:
...

[Extraer información]

[Guardar]

[Exportar]

La interfaz debe poder evolucionar posteriormente hacia:

Empresa
Área
Búsqueda
Historial
Configuración
17. Panel web

Crear posteriormente un dashboard.

Debe mostrar:

Dashboard

Empresas:
1,248

Con teléfono:
1,032

Con web:
745

Con email:
421

Y una tabla:

Empresa
Categoría
Teléfono
Email
Web
Rating
Ciudad
Fecha de captura

Filtros:

Categoría
Ciudad
Rating
Tiene teléfono
Tiene web
Tiene email
Tiene WhatsApp
18. Exportación

Permitir exportar:

CSV

Compatible con:

Excel
Google Sheets
LibreOffice
XLSX

Archivo Excel real.

JSON

Para integraciones posteriores.

El usuario debe poder seleccionar:

Exportar todos
Exportar seleccionados
Exportar filtrados
19. Arquitectura por fases

NO desarrollar todo de una sola vez.

Utilizar esta estrategia:

FASE 0 — Investigación

Analizar:

Google Places API (New)
Place Details
Text Search
Nearby Search
Field Masks
costos
restricciones
limitaciones

Entregar un documento de conclusiones antes de programar.

FASE 1 — Proof of Concept

Implementar solamente:

Google Maps
      ↓
Extensión
      ↓
Identificar empresa
      ↓
Backend
      ↓
Places API
      ↓
Mostrar información

Objetivo:

Demostrar que podemos seleccionar una empresa y recuperar correctamente sus datos.

NO implementar todavía:

búsqueda masiva
crawler
dashboard complejo
exportación avanzada
FASE 2 — Base de datos

Implementar:

PostgreSQL/Supabase
modelo Business
Place ID
almacenamiento
anti-duplicados
cache
FASE 3 — Búsqueda por área

Implementar:

selección de área
búsqueda
paginación
deduplicación
almacenamiento
FASE 4 — Dashboard

Implementar:

tabla
filtros
búsqueda
estadísticas
gestión de empresas
FASE 5 — Exportación

Implementar:

CSV
XLSX
JSON
FASE 6 — Datos adicionales

Implementar opcionalmente:

Google Maps
+
Página web pública

para obtener información adicional que Google no proporcione.

FASE 7 — Optimización

Analizar:

costos
rendimiento
caché
rate limits
concurrencia
seguridad
escalabilidad
20. UX

La aplicación debe ser:

moderna
profesional
rápida
minimalista
clara
responsive

Evitar interfaces excesivamente cargadas.

Utilizar Tailwind CSS si se mantiene Vue/Nuxt.

21. Manejo de errores

Todos los errores deben mostrarse de forma comprensible.

Ejemplo:

No se pudo identificar el lugar.

[Reintentar]

o:

Google Places API rechazó la solicitud.

Código:
REQUEST_DENIED

Ver configuración.

Nunca mostrar errores internos innecesarios al usuario.

Registrar detalles técnicos en logs.

22. Git

Utilizar Git desde el inicio.

Estructurar commits de forma lógica:

feat: create chrome extension
feat: add place identification
feat: add places api integration
feat: add business model
feat: add area search
fix: prevent duplicate places

Nunca subir:

.env
API keys
passwords
tokens

Crear:

.gitignore
.env.example
README.md
23. Documentación

Crear documentación clara.

El README debe explicar:

Qué hace el proyecto.
Arquitectura.
Requisitos.
Instalación.
Configuración de Google Cloud.
Configuración de Places API.
Variables de entorno.
Configuración del backend.
Configuración de la extensión.
Cómo ejecutar el proyecto.
Cómo realizar pruebas.
Limitaciones.
Costos potenciales.
Consideraciones legales/técnicas.
24. Principio fundamental

NO quiero una solución basada principalmente en scraping frágil de Google Maps.

La prioridad debe ser:

APIs oficiales.
Arquitectura estable.
Seguridad.
Control de costos.
Escalabilidad.
Buena experiencia de usuario.

Si para alguna funcionalidad específica la API oficial no proporciona los datos necesarios, debes explicarlo y proponer alternativas antes de implementarlas.

25. Primera tarea

NO empieces programando.

Primero quiero que actúes como:

arquitecto de software
desarrollador full-stack
especialista en extensiones Chrome
especialista en Google Maps Platform

Analiza todo el proyecto y entrega:

A. Arquitectura propuesta

Mostrar la arquitectura completa.

B. Flujo de información

Explicar cómo viajan los datos:

Google Maps
→ Extensión
→ Backend
→ Google Places API
→ Base de datos
→ Dashboard
C. Tecnologías

Explicar qué tecnología utilizarías para cada componente y por qué.

D. Datos

Crear una tabla:

Dato	Fuente	Disponible	Método
Nombre	Google	Sí	Places API
Teléfono	Google	...	...
Email	...	...	...
Web	...	...	...
E. Costos

Explicar qué operaciones podrían generar costos y cómo minimizar las solicitudes.

F. Limitaciones

Explicar claramente qué NO podremos obtener directamente.

G. Seguridad

Explicar cómo proteger las API keys.

H. Roadmap

Dividir el desarrollo en fases.

I. MVP

Definir exactamente qué funcionalidades debe tener la primera versión funcional.

J. Estructura del proyecto

Proponer la estructura de carpetas para:

/extension
/backend
/frontend

No escribas código todavía.

Primero quiero revisar y aprobar la arquitectura.


### Una recomendación importante

Yo le daría **primero ese prompt tal cual** a la IA de programación y no le permitiría empezar a generar 50 archivos de código inmediatamente. La primera respuesta que queremos de ella es un **documento de arquitectura y viabilidad**.

Después podemos tomar esa respuesta y hacer un segundo prompt mucho más específico para construir la **Fase 1 (Proof of Concept)**.

Eso nos permite comprobar primero la parte crítica:

**clic en una empresa de Google Maps → identificarla → obtener su Place ID → consultar Places API → devolver sus datos.**

Una vez que eso funcione, construir encima el escaneo por áreas es mucho más seguro.
```
