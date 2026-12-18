# Implementación: Control de límite diario de consumo de Google APIs

Implementa un sistema de **control y protección de consumo diario** para las APIs de Google Maps Platform utilizadas por este proyecto.

## Objetivo principal

El sistema debe impedir que la aplicación realice solicitudes ilimitadas a Google Maps / Places API.

Quiero establecer un **límite máximo diario configurable** de solicitudes.

Cuando se alcance dicho límite, el sistema debe bloquear automáticamente nuevas solicitudes durante el resto del día.

---

## Requisitos

### 1. Límite configurable

Crear una configuración:

```text
DAILY_API_LIMIT
```

El valor debe poder modificarse fácilmente mediante variables de entorno o configuración del backend.

Ejemplo:

```text
DAILY_API_LIMIT=100
```

El número `100` es solamente un ejemplo.

No asumir que ese será el límite definitivo.

---

### 2. Contador diario

El backend debe mantener un contador de solicitudes realizadas durante el día.

Ejemplo:

```text
Fecha: 2026-09-09

Solicitudes realizadas: 73
Límite diario: 100
Restantes: 27
```

El contador debe reiniciarse automáticamente al comenzar un nuevo día.

Utilizar la zona horaria configurada para el proyecto.

---

### 3. Verificación antes de cada solicitud

ANTES de realizar cualquier solicitud facturable a Google Places API:

```text
Solicitud del usuario
        ↓
Verificar límite diario
        ↓
¿Quedan solicitudes?
       / \
     Sí   No
     ↓     ↓
Consultar  Bloquear
Google     solicitud
```

Nunca realizar primero la consulta a Google y comprobar el límite después.

La comprobación debe ocurrir antes de consumir la API.

---

### 4. Cuando se alcance el límite

Si:

```text
solicitudes_realizadas >= DAILY_API_LIMIT
```

no realizar ninguna nueva solicitud a Google.

Devolver un error controlado al frontend:

```text
Se alcanzó el límite diario de consultas configurado.
Las consultas se habilitarán nuevamente mañana.
```

No mostrar errores técnicos innecesarios al usuario.

---

### 5. Evitar condiciones de carrera

El contador debe implementarse de forma segura.

Si dos o más solicitudes llegan simultáneamente:

```text
Request A
Request B
Request C
```

no deben poder superar accidentalmente:

```text
DAILY_API_LIMIT
```

La operación de comprobar e incrementar el contador debe ser atómica o utilizar un mecanismo equivalente apropiado para la infraestructura utilizada.

---

### 6. Diferenciar tipos de solicitudes

El sistema debe estar preparado para contabilizar diferentes operaciones.

Por ejemplo:

```text
PLACE_DETAILS
TEXT_SEARCH
NEARBY_SEARCH
```

No es necesario implementar todos los tipos inmediatamente, pero la arquitectura debe permitir agregarlos posteriormente.

Ejemplo:

```text
2026-09-09

Place Details: 30
Text Search:   20
Nearby Search: 10

Total:         60
```

---

### 7. Dashboard de consumo

Preparar el backend para que posteriormente el frontend pueda mostrar:

```text
CONSUMO DIARIO

Solicitudes utilizadas: 73
Límite diario:          100
Solicitudes restantes:  27

██████████████░░░░░░

73%
```

Por ahora no es necesario crear un dashboard complejo si todavía no existe.

Pero la API debe proporcionar esta información.

Ejemplo conceptual:

```text
GET /api/usage
```

Respuesta:

```json
{
  "date": "2026-09-09",
  "limit": 100,
  "used": 73,
  "remaining": 27,
  "percentage": 73
}
```

La estructura final puede modificarse si existe una mejor solución.

---

### 8. Protección adicional

Agregar una segunda protección para evitar errores de configuración.

Si:

```text
DAILY_API_LIMIT
```

no existe, es inválido o es menor que 1:

NO permitir que el sistema funcione sin límite.

Debe utilizarse un comportamiento seguro, por ejemplo:

```text
FAIL CLOSED
```

Es decir:

> Si no existe un límite válido, bloquear las solicitudes a Google hasta que se configure correctamente.

---

### 9. Logs

Registrar eventos importantes:

```text
API request allowed
API request blocked
Daily limit reached
Daily counter reset
Invalid API limit configuration
```

No registrar:

- API keys
- tokens
- contraseñas
- secretos

---

### 10. Testing

Crear pruebas para verificar como mínimo:

#### Caso 1

```text
Límite: 100
Uso: 50

Resultado:
Solicitud permitida
```

#### Caso 2

```text
Límite: 100
Uso: 99

Resultado:
Solicitud permitida
Uso final: 100
```

#### Caso 3

```text
Límite: 100
Uso: 100

Resultado:
Solicitud bloqueada
```

#### Caso 4

```text
Límite: 100
Uso: 100
Nueva solicitud

Resultado:
Google NO debe recibir ninguna solicitud
```

#### Caso 5

Solicitudes simultáneas.

Verificar que el sistema no pueda superar el límite debido a condiciones de carrera.

#### Caso 6

Cambio de día.

Verificar que el contador se reinicie correctamente.

#### Caso 7

Configuración inválida.

Verificar que el sistema bloquee las solicitudes en lugar de funcionar sin protección.

---

# Regla fundamental

Este sistema es una **capa de seguridad económica**.

Nunca debe existir un camino dentro de la aplicación que permita realizar una solicitud a Google Places API sin pasar previamente por el sistema de control de consumo.

Toda funcionalidad futura que utilice Google Places API debe integrarse mediante este mecanismo.

No crear excepciones para:

- búsqueda individual;
- búsqueda por área;
- Place Details;
- Text Search;
- Nearby Search;
- procesos automáticos;
- jobs;
- queues.

Todas deben respetar el límite diario.

---

# Antes de implementar

Primero analiza la arquitectura actual del proyecto y determina:

1. Dónde debe vivir el contador.
2. Qué tabla/estructura debe utilizarse.
3. Cómo garantizar atomicidad.
4. Cómo manejar el cambio de día.
5. Cómo integrar el límite con los servicios existentes de Google API.

Después implementa la solución.

No reestructures partes no relacionadas del proyecto.

Al finalizar:

- ejecutar tests;
- ejecutar build;
- verificar que no existan errores;
- explicar qué archivos fueron modificados;
- explicar cómo configurar `DAILY_API_LIMIT`.
