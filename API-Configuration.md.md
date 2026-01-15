# Configuración de API REST

Esta página documenta la configuración del módulo JSON:API de Drupal y la implementación de CORS para permitir requests cross-origin desde el frontend Vue.js.

---

## Módulo JSON:API

### Qué es JSON:API

JSON:API es un módulo incluido en Drupal core desde la versión 8.7 que expone automáticamente todos los content types como endpoints REST siguiendo la especificación JSON:API.

**Ventajas:**
- No requiere escribir código custom
- Estandarizado (spec: https://jsonapi.org)
- Incluye paginación, filtrado, sorting automáticamente
- Soporta includes (relaciones)

### Habilitar JSON:API

```bash
# Vía Drush
docker exec -it wsqk_drupal vendor/bin/drush en jsonapi -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

**Vía UI:**
1. Login como admin: http://localhost/user/login
2. Ve a /admin/modules
3. Busca "JSON:API"
4. Marca el checkbox
5. Click "Install"

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 45 29 PM" src="https://github.com/user-attachments/assets/f81e43c0-08ae-4994-bfd6-cf8acd29b246" />

### Verificar Instalación

```bash
# Verificar que el endpoint raíz responde
curl http://localhost/jsonapi | jq

# Salida esperada:
{
  "jsonapi": {
    "version": "1.0",
    "meta": {
      "links": {
        "self": {
          "href": "http://jsonapi.org/format/1.0/"
        }
      }
    }
  },
  "data": [],
  "meta": {
    "links": {
      "self": {
        "href": "http://localhost/jsonapi"
      }
    }
  },
  "links": {
    "self": {
      "href": "http://localhost/jsonapi"
    }
  }
}
```

---

## Endpoints Generados Automáticamente

Una vez habilitado JSON:API, se generan automáticamente endpoints para todos los content types:

### Estructura de URLs

```
GET /jsonapi/node/{content_type}        # Lista de contenido
GET /jsonapi/node/{content_type}/{uuid} # Item específico
```

### Endpoints de WSQK

| Endpoint | Content Type | Descripción |
|----------|--------------|-------------|
| `/jsonapi/node/programa` | Programa | Lista de programas de radio |
| `/jsonapi/node/conductor` | Conductor | Lista de conductores |
| `/jsonapi/node/noticia` | Noticia | Lista de noticias |

### Ejemplo de Request

```bash
# Listar todos los programas
curl http://localhost/jsonapi/node/programa | jq

# Programa específico (requiere UUID)
curl http://localhost/jsonapi/node/programa/f8c2e3d1-4b5a-6c7d-8e9f-0a1b2c3d4e5f | jq
```

---

## Estructura de Respuesta JSON:API

### Respuesta de Lista (Collection)

```json
{
  "jsonapi": {
    "version": "1.0"
  },
  "data": [
    {
      "type": "node--programa",
      "id": "f8c2e3d1-4b5a-6c7d-8e9f-0a1b2c3d4e5f",
      "attributes": {
        "drupal_internal__nid": 1,
        "drupal_internal__vid": 1,
        "langcode": "en",
        "title": "The Morning Squawk",
        "created": "2026-01-14T02:03:37+00:00",
        "changed": "2026-01-14T10:22:15+00:00",
        "status": true,
        "body": {
          "value": "<p>El show matutino más escuchado de Hawkins.</p>",
          "format": "basic_html",
          "processed": "<p>El show matutino más escuchado de Hawkins.</p>",
          "summary": ""
        },
        "field_horario": "Lunes a Viernes, 6:00 AM - 10:00 AM"
      },
      "relationships": {
        "node_type": {
          "data": {
            "type": "node_type--node_type",
            "id": "programa"
          }
        },
        "uid": {
          "data": {
            "type": "user--user",
            "id": "admin-uuid"
          }
        },
        "field_imagen": {
          "data": {
            "type": "file--file",
            "id": "7d6c5b4a-3e2f-1a0b-9c8d-7e6f5a4b3c2d"
          }
        }
      }
    }
  ],
  "included": [
    {
      "type": "file--file",
      "id": "7d6c5b4a-3e2f-1a0b-9c8d-7e6f5a4b3c2d",
      "attributes": {
        "drupal_internal__fid": 1,
        "filename": "morning-squawk.jpg",
        "uri": {
          "value": "public://2026-01/morning-squawk.jpg",
          "url": "/sites/default/files/2026-01/morning-squawk.jpg"
        },
        "filemime": "image/jpeg",
        "filesize": 245678,
        "created": "2026-01-14T02:05:12+00:00"
      }
    }
  ],
  "links": {
    "self": {
      "href": "http://localhost/jsonapi/node/programa"
    }
  }
}
```

### Campos Importantes

**Attributes:**
- `title`: Título del contenido
- `created`: Fecha de creación (ISO 8601)
- `body.value`: HTML sin procesar
- `body.processed`: HTML procesado (con filtros)
- `field_*`: Campos personalizados

**Relationships:**
- Referencias a otros contenidos
- Incluye archivos (imágenes)
- Usuarios autores

**Included:**
- Datos relacionados expandidos
- Evita múltiples requests

---

## Features de JSON:API

### 1. Incluir Relaciones (Include)

Para incluir datos relacionados (como imágenes) en la misma respuesta:

```bash
GET /jsonapi/node/programa?include=field_imagen

# Resultado: La sección "included" contiene los datos del archivo
```

**En Vue.js:**
```javascript
const response = await axios.get(
  `${API_URL}/jsonapi/node/programa?include=field_imagen`
)
// response.data.included contiene las imágenes
```

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 46 54 PM" src="https://github.com/user-attachments/assets/2dbb0285-422c-47f1-b91c-dbff96ac3c9a" />

### 2. Filtrado

```bash
# Filtrar por título que contenga "Morning"
GET /jsonapi/node/programa?filter[title][operator]=CONTAINS&filter[title][value]=Morning

# Filtrar publicados
GET /jsonapi/node/noticia?filter[status]=1

# Filtrar por fecha
GET /jsonapi/node/noticia?filter[created][operator]=%3E&filter[created][value]=2026-01-01
```

**En Vue.js:**
```javascript
const params = {
  'filter[status]': 1,
  'filter[title][operator]': 'CONTAINS',
  'filter[title][value]': searchTerm
}
const response = await axios.get(`${API_URL}/jsonapi/node/programa`, { params })
```

### 3. Ordenamiento (Sort)

```bash
# Ordenar por fecha descendente
GET /jsonapi/node/noticia?sort=-created

# Ordenar por título ascendente
GET /jsonapi/node/programa?sort=title

# Múltiples criterios
GET /jsonapi/node/noticia?sort=-created,title
```

### 4. Paginación

```bash
# Primera página (25 items por defecto)
GET /jsonapi/node/programa?page[limit]=10&page[offset]=0

# Segunda página
GET /jsonapi/node/programa?page[limit]=10&page[offset]=10
```

**Respuesta incluye links:**
```json
{
  "links": {
    "self": { "href": "..." },
    "first": { "href": "..." },
    "prev": { "href": "..." },
    "next": { "href": "..." },
    "last": { "href": "..." }
  }
}
```

### 5. Sparse Fieldsets

Solicitar solo campos específicos:

```bash
# Solo título y horario
GET /jsonapi/node/programa?fields[node--programa]=title,field_horario

# Reduce tamaño de respuesta
```

---

## Configuración CORS

### Problema: Cross-Origin Resource Sharing

Por defecto, los navegadores bloquean requests de un dominio (http://localhost:3000 - Vue.js) a otro dominio (http://localhost - Drupal) por seguridad.

**Error típico:**
```
Access to XMLHttpRequest at 'http://localhost/jsonapi/node/programa' 
from origin 'http://localhost:3000' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

### Solución: Configurar services.yml

Editar `drupal/web/sites/default/services.yml`:

```bash
docker exec -it wsqk_drupal nano /var/www/html/web/sites/default/services.yml
```

**Configuración completa:**

```yaml
parameters:
  session.storage.options:
    # ... otras configuraciones ...
  
  cors.config:
    enabled: true
    allowedHeaders:
      - '*'
    allowedMethods:
      - GET
      - POST
      - PUT
      - PATCH
      - DELETE
      - OPTIONS
    allowedOrigins:
      - 'http://localhost:3000'
      - 'http://localhost'
      - 'http://44.222.104.105:3000'
      - 'http://44.222.104.105'
    allowedOriginsPatterns: []
    exposedHeaders: false
    maxAge: 3600
    supportsCredentials: true
```
<img width="1440" height="900" alt="Screenshot 2026-01-14 at 8 47 57 PM" src="https://github.com/user-attachments/assets/f828b266-2bf2-43b2-b844-d2422c18dc23" />


**Importante:** Después de editar `services.yml`, limpiar caché:

```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Configuración Explicada

| Parámetro | Valor | Explicación |
|-----------|-------|-------------|
| `enabled` | `true` | Activa CORS |
| `allowedHeaders` | `['*']` | Permite todos los headers |
| `allowedMethods` | `GET, POST, ...` | Métodos HTTP permitidos |
| `allowedOrigins` | Lista de URLs | Dominios permitidos |
| `maxAge` | `3600` | Caché de preflight (segundos) |
| `supportsCredentials` | `true` | Permite cookies |

### Verificar CORS

```bash
# Hacer request con Origin header
curl -I -H "Origin: http://localhost:3000" \
  http://localhost/jsonapi/node/programa

# Headers esperados:
# Access-Control-Allow-Origin: http://localhost:3000
# Access-Control-Allow-Methods: GET, POST, OPTIONS
# Access-Control-Allow-Headers: *
```

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 48 49 PM" src="https://github.com/user-attachments/assets/fba8d60d-4a9f-4679-8da5-b04f42c1b716" />

**Desde el navegador:**
```javascript
// En console de http://localhost:3000
fetch('http://localhost/jsonapi/node/programa')
  .then(res => res.json())
  .then(data => console.log('CORS OK:', data))
  .catch(err => console.error('CORS Error:', err))
```

---

## Permisos de Contenido

### Permitir Acceso Anónimo a la API

Para que la API funcione sin autenticación, configurar permisos:

1. Ve a `/admin/people/permissions`
2. Busca la sección "Node"
3. Marca para "Anonymous user":
   - **"View published content"** ✅
4. Guardar permisos

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 49 33 PM" src="https://github.com/user-attachments/assets/27382649-214c-42c4-b9e7-310d8cfb84cc" />

```bash
# Vía Drush
docker exec -it wsqk_drupal vendor/bin/drush role:perm:add anonymous 'view published content'
```

### Permisos Granulares (Opcional)

Para restringir por content type:

1. Instalar módulo Content Access: `composer require drupal/content_access`
2. Habilitar: `drush en content_access -y`
3. Configurar en `/admin/structure/types/manage/{content_type}/access`

---

## Autenticación (Opcional - No Usado en Este Proyecto)

Si necesitas autenticación:

### OAuth2 (Recomendado)

```bash
composer require drupal/simple_oauth
drush en simple_oauth -y
```

### Basic Auth

```bash
drush en basic_auth -y
```

**Request con auth:**
```javascript
axios.get('http://localhost/jsonapi/node/programa', {
  auth: {
    username: 'admin',
    password: 'admin'
  }
})
```

---

## Caché y Performance

### Configuración de Caché

JSON:API respeta la configuración de caché de Drupal:

```bash
# Verificar caché habilitada
docker exec -it wsqk_drupal vendor/bin/drush config:get system.performance

# Habilitar caché de páginas
docker exec -it wsqk_drupal vendor/bin/drush config:set system.performance cache.page.max_age 3600
```

### Headers de Caché

JSON:API incluye automáticamente:

```
Cache-Control: max-age=3600, public
ETag: "abc123..."
```

**Request condicional:**
```bash
curl -H 'If-None-Match: "abc123..."' http://localhost/jsonapi/node/programa
# Responde 304 Not Modified si no cambió
```

---

## Troubleshooting

### Problema: Endpoint 404

**Causa:** Módulo JSON:API no está habilitado

**Solución:**
```bash
docker exec -it wsqk_drupal vendor/bin/drush en jsonapi -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Problema: CORS sigue bloqueando

**Checklist:**
1. ¿Limpiaste caché después de editar services.yml?
   ```bash
   docker exec -it wsqk_drupal vendor/bin/drush cr
   ```

2. ¿El origen está en allowedOrigins?
   ```yaml
   allowedOrigins:
     - 'http://localhost:3000'  # ✅ Con http://
   ```

3. ¿Sintaxis YAML correcta?
   ```yaml
   # ❌ Incorrecto
   allowedMethods: ['GET']
   
   # ✅ Correcto
   allowedMethods:
     - GET
   ```

### Problema: Campos personalizados no aparecen

**Causa:** Campo no está expuesto en JSON:API

**Verificar:**
```bash
# Listar recursos disponibles
curl http://localhost/jsonapi | jq '.links'

# Ver campos del content type
curl http://localhost/jsonapi/node/programa | jq '.data[0].attributes | keys'
```

### Problema: Imágenes sin URL

**Causa:** No se incluyeron relaciones

**Solución:**
```bash
# Incluir field_imagen
GET /jsonapi/node/programa?include=field_imagen
```

**En Vue.js:**
```javascript
const response = await axios.get(
  `${API_URL}/jsonapi/node/programa?include=field_imagen`
)

// Buscar imagen en included
const imageData = response.data.included.find(
  item => item.type === 'file--file'
)
const imageUrl = imageData.attributes.uri.url
```

---

## Testing de la API

### Herramientas Recomendadas

**1. cURL (command line):**
```bash
curl http://localhost/jsonapi/node/programa | jq
```

**2. Postman / Insomnia (GUI):**
- Importar colección
- Configurar environment variables
- Testing automatizado

**3. Browser DevTools:**
- Network tab
- Ver requests y responses
- Headers CORS

### Script de Testing

```bash
#!/bin/bash
# test-api.sh

API_URL="http://localhost"

echo "Testing JSON:API endpoints..."

# Test 1: Programas
echo "1. GET /jsonapi/node/programa"
curl -s "${API_URL}/jsonapi/node/programa" | jq '.data | length'

# Test 2: Conductores
echo "2. GET /jsonapi/node/conductor"
curl -s "${API_URL}/jsonapi/node/conductor" | jq '.data | length'

# Test 3: Noticias
echo "3. GET /jsonapi/node/noticia"
curl -s "${API_URL}/jsonapi/node/noticia" | jq '.data | length'

# Test 4: CORS headers
echo "4. CORS headers check"
curl -I -H "Origin: http://localhost:3000" "${API_URL}/jsonapi/node/programa" | grep -i access-control

echo "All tests completed"
```

```bash
chmod +x test-api.sh
./test-api.sh
```
---

## Próximos Pasos

- [Frontend Vue.js](Frontend-Vue.md) - Cómo consumir esta API desde Vue
- [Troubleshooting](Troubleshooting.md) - Problemas comunes de API
- [Content Types](Content-Types.md) - Qué contenido expone la API

---

*Última actualización: Enero 2026*
