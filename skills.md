# Configuración de Skills de Desarrollo — Google Maps Business Data Extractor

A partir de este momento, para desarrollar este proyecto debes utilizar y priorizar las siguientes skills de desarrollo cuando estén disponibles en el entorno.

## 1. Skills obligatorias

### Google Maps Platform / Places API

Utilizar esta skill para todo lo relacionado con:

- Google Maps Platform.
- Places API (New).
- Place Details.
- Text Search.
- Nearby Search.
- Place ID.
- Field Masks.
- Paginación.
- Cuotas.
- Límites de API.
- Costos.
- Manejo de errores de Google Maps.
- Optimización de solicitudes.

### Chrome Extensions / Manifest V3

Utilizar esta skill para todo lo relacionado con:

- Extensión Chrome.
- Manifest V3.
- Content Scripts.
- Service Workers.
- Background scripts.
- Permissions.
- Host permissions.
- Communication entre componentes.
- Chrome Storage.
- Integración de la extensión con Google Maps.
- Interfaz de la extensión.

### Laravel Backend

Utilizar esta skill para:

- API REST.
- Controllers.
- Services.
- Requests.
- Validation.
- Models.
- Migrations.
- Jobs.
- Queues.
- Cache.
- Rate limiting.
- Manejo de errores.
- Arquitectura del backend.
- Integración con Google Places API.

### PostgreSQL / Supabase

Utilizar esta skill para:

- Diseño de base de datos.
- Relaciones.
- Índices.
- Constraints.
- Unique constraints.
- JSON/JSONB cuando corresponda.
- Optimización de consultas.
- Deduplicación mediante Place ID.
- Diseño para escalabilidad.

### Web/API Security

Utilizar esta skill para:

- Protección de API keys.
- Variables de entorno.
- Autenticación.
- Autorización.
- CORS.
- Rate limiting.
- Validación de entradas.
- Sanitización.
- Protección de endpoints.
- Seguridad de la extensión.
- Protección del backend.
- Manejo seguro de secretos.

### Testing / QA

Utilizar esta skill durante TODO el desarrollo.

Debe utilizarse para:

- Tests unitarios.
- Tests de integración.
- Tests del backend.
- Tests de API.
- Tests de la extensión cuando sea posible.
- Validación de funcionalidades.
- Regresiones.
- Verificación después de cada cambio importante.

### Git / GitHub

Utilizar esta skill para:

- Control de versiones.
- Commits.
- Branches cuando sean necesarios.
- Historial de cambios.
- `.gitignore`.
- Protección de secretos.
- Buenas prácticas de repositorio.

---

# 2. Skills recomendadas para fases posteriores

No utilizar estas skills innecesariamente durante el MVP.

Activarlas cuando el proyecto llegue a las fases correspondientes.

## Vue / Nuxt / Tailwind

Utilizar para:

- Dashboard.
- Panel administrativo.
- Tablas.
- Filtros.
- Estadísticas.
- Interfaz de usuario.
- Diseño responsive.

## Web Crawling / Web Scraping ético

Utilizar únicamente para la funcionalidad complementaria de obtener información pública desde las páginas web de las empresas.

Por ejemplo:

- Email público.
- WhatsApp público.
- Facebook.
- Instagram.
- LinkedIn.
- Página de contacto.

NO utilizar esta skill para reemplazar Google Places API.

NO utilizarla para evadir:

- CAPTCHA.
- autenticación.
- bloqueos.
- sistemas anti-bot.
- controles de acceso.

Respetar siempre las restricciones aplicables, robots.txt cuando corresponda, rate limits y términos de servicio.

## Geospatial / GIS

Utilizar cuando se implemente:

- Selección de áreas.
- Rectángulos.
- Polígonos.
- Coordenadas.
- Búsqueda geográfica.
- División de áreas.
- Cálculo de distancias.
- Deduplicación geográfica.

## API Optimization / Caching

Utilizar para:

- Reducir solicitudes a Google.
- Cachear Place Details.
- Evitar consultas repetidas.
- Controlar costos.
- Rate limiting.
- Optimización de búsquedas masivas.

## CSV / XLSX Export

Utilizar para:

- Exportación CSV.
- Exportación Excel/XLSX.
- Exportación JSON.
- Exportación de resultados filtrados.
- Exportación de resultados seleccionados.

---

# 3. Regla para elegir skills

No utilices todas las skills al mismo tiempo.

Selecciona la skill correspondiente según la tarea.

Ejemplo:

```text
Google Places API
        ↓
Google Maps Platform skill

Extensión
        ↓
Chrome Extension / Manifest V3 skill

Backend
        ↓
Laravel skill

Base de datos
        ↓
PostgreSQL / Supabase skill

Seguridad
        ↓
Security skill

Pruebas
        ↓
Testing / QA skill
```

Si una tarea involucra varias áreas, utiliza las skills correspondientes de forma coordinada.

---

# 4. Regla fundamental: no improvisar arquitectura

No cambies la arquitectura principal del proyecto sin justificarlo.

La arquitectura objetivo es:

```text
                    GOOGLE MAPS
                         │
                         ▼
                CHROME EXTENSION
                         │
                         ▼
                  IDENTIFICACIÓN
                         │
                         ▼
                      PLACE ID
                         │
                         ▼
                     BACKEND
                         │
                         ▼
               GOOGLE PLACES API
                         │
                         ▼
                    BASE DE DATOS
                         │
                         ▼
                    DASHBOARD
                         │
              ┌──────────┼──────────┐
              ▼          ▼          ▼
             CSV       XLSX       JSON
```

Posteriormente:

```text
Google Places API
        +
Página web pública
        ↓
Datos complementarios
```

---

# 5. Regla de desarrollo incremental

NO desarrollar todo el proyecto de una sola vez.

Trabajar por fases.

## Fase 0

Investigación y arquitectura.

## Fase 1

Proof of Concept:

```text
Google Maps
↓
Extensión
↓
Empresa seleccionada
↓
Place ID
↓
Backend
↓
Places API
↓
Datos
```

## Fase 2

Base de datos.

## Fase 3

Búsqueda por área.

## Fase 4

Dashboard.

## Fase 5

Exportación.

## Fase 6

Datos complementarios desde páginas web públicas.

## Fase 7

Optimización y escalabilidad.

---

# 6. Regla de verificación

Después de implementar cada funcionalidad importante debes:

1. Revisar el código existente.
2. Implementar el cambio.
3. Ejecutar las pruebas correspondientes.
4. Ejecutar build.
5. Verificar errores de TypeScript/JavaScript.
6. Verificar errores del backend.
7. Verificar las migraciones.
8. Verificar que las funcionalidades anteriores continúan funcionando.
9. Corregir errores encontrados.
10. Volver a ejecutar las pruebas.

No consideres una tarea terminada únicamente porque el código fue escrito.

Debe estar verificada.

---

# 7. Regla de cambios

Antes de realizar modificaciones importantes:

1. Analiza el proyecto existente.
2. Identifica los archivos afectados.
3. Explica brevemente qué vas a modificar.
4. Explica las dependencias entre componentes.
5. Realiza el cambio.
6. Ejecuta las pruebas.
7. Comprueba el resultado.

Evita modificar archivos que no sean necesarios.

No crear archivos innecesarios.

No duplicar funcionalidades existentes.

No instalar dependencias sin justificar su necesidad.

---

# 8. Regla de seguridad

Nunca colocar secretos directamente en:

- código frontend;
- código de la extensión;
- repositorio;
- archivos JavaScript públicos;
- archivos Vue;
- archivos Nuxt;
- GitHub.

Nunca incluir:

```text
API_KEY
SECRET_KEY
DATABASE_PASSWORD
TOKEN
PRIVATE_KEY
```

directamente en el código.

Utilizar variables de entorno.

Mantener:

```text
.env
```

fuera del repositorio.

Crear:

```text
.env.example
```

con valores ficticios.

---

# 9. Regla específica para Google Maps

NO utilizar scraping del DOM de Google Maps como mecanismo principal para obtener información de empresas.

La prioridad es:

1. APIs oficiales de Google.
2. Place ID.
3. Places API.
4. Backend seguro.
5. Caching.
6. Optimización de solicitudes.

Si un dato no está disponible mediante la API oficial:

1. Identificarlo.
2. Explicar la limitación.
3. Determinar si puede obtenerse legítimamente de otra fuente pública.
4. Proponer una solución.
5. Implementarla solamente después de validar que sea apropiada.

---

# 10. Regla de costos

Antes de implementar operaciones masivas:

Analizar:

- cantidad de solicitudes;
- campos solicitados;
- Field Masks;
- costos;
- cuotas;
- límites;
- cache;
- posibles duplicados.

Evitar solicitar información innecesaria.

El sistema debe diseñarse para minimizar el número de solicitudes a Google.

---

# 11. Regla de calidad

El código debe priorizar:

- claridad;
- mantenibilidad;
- seguridad;
- escalabilidad;
- separación de responsabilidades;
- bajo acoplamiento;
- reutilización;
- manejo correcto de errores;
- documentación.

Evitar soluciones rápidas que funcionen solamente como demostración si posteriormente dificultarán la evolución del proyecto.

---

# 12. Regla de comunicación

Cuando exista una decisión técnica importante, no asumir silenciosamente.

Explicar:

```text
Problema
↓
Opciones
↓
Recomendación
↓
Motivo
```

Si una decisión puede afectar:

- costos;
- arquitectura;
- seguridad;
- API de Google;
- escalabilidad;
- compatibilidad;

debe señalarse antes de realizarla.

---

# 13. Objetivo final

El resultado debe ser una herramienta profesional denominada provisionalmente:

# Google Maps Business Data Extractor

Capaz de:

```text
1. Seleccionar una empresa en Google Maps.
2. Identificar su Place ID.
3. Obtener sus datos mediante Places API.
4. Mostrar la información.
5. Guardarla.
6. Evitar duplicados.
7. Buscar empresas dentro de un área.
8. Procesar múltiples resultados.
9. Complementar información pública cuando corresponda.
10. Filtrar empresas.
11. Exportar resultados.
12. Escalar posteriormente a grandes cantidades de registros.
```

La prioridad durante todo el desarrollo debe ser:

**Estabilidad > Seguridad > Corrección > Mantenibilidad > Rendimiento > Funcionalidades adicionales**

No sacrificar estabilidad para agregar funcionalidades rápidamente.
