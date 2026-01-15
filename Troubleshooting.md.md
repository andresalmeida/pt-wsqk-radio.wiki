# Troubleshooting

Esta página documenta **todos los problemas encontrados durante el desarrollo y deployment** del proyecto WSQK The Squawk, junto con sus soluciones detalladas.

---

## Índice de Problemas

1. [Vendor folder faltante después de clonar](#2-vendor-folder-faltante)
2. [Docker image incompatible con arquitectura](#3-docker-image-incompatible-con-arquitectura)
3. [YAML syntax error en services.yml](#4-yaml-syntax-error-en-servicesyml)
4. [CORS bloqueando requests del frontend](#5-cors-bloqueando-requests)
5. [Imágenes no cargan desde el frontend](#6-im%C3%A1genes-no-cargan-desde-el-frontend)
6. [CSS del tema no aplica](#7-css-del-tema-no-aplica)
7. [Frontend muestra "Error al cargar programas"](#9-frontend-muestra-error-al-cargar-programas)
8. [MySQL container fails healthcheck](#10-mysql-container-fails-healthcheck)

---

## 1. Vendor Folder Faltante

### Problema

Después de clonar el repositorio en el servidor AWS EC2 y ejecutar `docker-compose up`, Drupal fallaba con:

```
Warning: require(/var/www/html/vendor/autoload.php): Failed to open stream: 
No such file or directory
```

**Causa:** La carpeta `vendor/` está en `.gitignore` (correctamente), pero el servidor no tenía las dependencias instaladas.

### Solución

```bash
# Entrar al contenedor de Drupal
docker exec -it wsqk_drupal bash

# Instalar dependencias de Composer
composer install --no-interaction --optimize-autoloader

# Salir
exit

# Verificar que vendor/ existe
docker exec -it wsqk_drupal ls -la /var/www/html/vendor/

# Reiniciar contenedor
docker-compose restart drupal
```

**Salida esperada:**
```
Loading composer repositories with package information
Installing dependencies from lock file
Package operations: 187 installs, 0 updates, 0 removals
  - Installing drupal/core-recommended (10.2.0): Extracting archive
  ...
Generating autoload files
```

### Prevención

En el servidor, después de hacer `git pull`, ejecutar automáticamente:

```bash
docker exec -it wsqk_drupal composer install
```

O usar un script de deployment:

```bash
#!/bin/bash
# deploy.sh
git pull origin main
docker-compose down
docker-compose up -d --build
docker exec -it wsqk_drupal composer install
docker exec -it wsqk_drupal vendor/bin/drush cr
```

---

## 2. Docker Image Incompatible con Arquitectura

### Problema

La imagen inicial de Drupal se construyó en una Mac M1 (ARM64), pero el servidor AWS EC2 usa arquitectura AMD64:

```bash
docker-compose up -d
# Error: exec /usr/local/sbin/php-fpm: exec format error
```

**Causa:** Docker buildx no estaba configurado para multi-arquitectura.

### Solución

#### Construcción multi-arquitectura

```bash
# Crear builder de buildx
docker buildx create --name multiarch --use
docker buildx inspect --bootstrap

# Build para AMD64 y ARM64
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t adaghost/wsqk-drupal:latest \
  --push \
  -f Dockerfile.drupal \
  .
```

**Salida esperada:**
```
[+] Building 245.3s (12/12) FINISHED
 => [linux/amd64 1/6] FROM docker.io/library/php:8.2-fpm
 => [linux/arm64 1/6] FROM docker.io/library/php:8.2-fpm
 ...
 => exporting to image
 => => pushing layers
 => => pushing manifest for docker.io/adaghost/wsqk-drupal:latest
```

#### Actualizar docker-compose.yml

```yaml
drupal:
  image: adaghost/wsqk-drupal:latest  # Usar imagen de Docker Hub
  # build:                             # Comentar build local
  #   context: .
  #   dockerfile: Dockerfile.drupal
```

#### Verificar en servidor

```bash
# En el servidor EC2
docker-compose pull
docker-compose up -d

# Verificar arquitectura
docker exec -it wsqk_drupal uname -m
# Salida: x86_64 (AMD64)
```

### Lección Aprendida

- Siempre construir imágenes multi-arch para deployment
- Publicar en Docker Hub para portabilidad
- Verificar arquitectura del servidor antes de deployment

---

## 3. YAML Syntax Error en services.yml

### Problema

Después de configurar CORS en `drupal/web/sites/default/services.yml`, Drupal mostraba error 500:

```
The website encountered an unexpected error. Please try again later.
```

**Logs de error:**
```
ParseException: Unexpected characters near "['GET']" at line 8
```

**Código incorrecto:**
```yaml
cors.config:
  enabled: true
  allowedMethods: ['GET', 'POST']  # ❌ YAML inválido
```

### Causa Raíz

YAML no acepta sintaxis de array inline como `['value']`. Debe usar formato de lista YAML con guiones.

### Solución

```yaml
parameters:
  cors.config:
    enabled: true
    allowedHeaders:
      - '*'
    allowedMethods:
      - GET
      - POST
      - OPTIONS
    allowedOrigins:
      - 'http://localhost:3000'
      - 'http://44.222.104.105:3000'
    exposedHeaders: false
    maxAge: 3600
    supportsCredentials: true
```

**Limpiar caché después del cambio:**
```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Verificación

```bash
# Verificar sintaxis YAML
docker exec -it wsqk_drupal php -r "yaml_parse_file('/var/www/html/web/sites/default/services.yml');"

# Si no hay salida, la sintaxis es correcta
```

### Prevención

- Usar linter de YAML en el editor (extensión YAML de VSCode)
- Verificar sintaxis antes de hacer commit
- Siempre limpiar caché después de modificar `services.yml`

---

## 5. CORS Bloqueando Requests

### Problema

El frontend Vue.js (http://localhost:3000) intentaba hacer requests a la API de Drupal (http://localhost), pero el navegador bloqueaba con:

```
Access to XMLHttpRequest at 'http://localhost/jsonapi/node/programa' 
from origin 'http://localhost:3000' has been blocked by CORS policy: 
No 'Access-Control-Allow-Origin' header is present on the requested resource.
```

### Causa

Por defecto, Drupal no permite requests cross-origin. El frontend y la API están en dominios diferentes (puertos distintos).

### Solución

#### Paso 1: Configurar CORS en services.yml

Ya documentado en [Problema #4](#4-yaml-syntax-error-en-servicesyml).

#### Paso 2: Limpiar caché de Drupal

```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

**Importante:** Los cambios en `services.yml` NO se aplican sin limpiar caché.

#### Paso 3: Verificar headers CORS

```bash
curl -I http://localhost/jsonapi/node/programa
```

**Salida esperada:**
```
HTTP/1.1 200 OK
Server: nginx
Content-Type: application/vnd.api+json
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: *
```

### Verificación desde Frontend

En la consola del navegador (http://localhost:3000):

```javascript
fetch('http://localhost/jsonapi/node/programa')
  .then(res => {
    console.log('Status:', res.status);
    console.log('Headers:', res.headers.get('Access-Control-Allow-Origin'));
    return res.json();
  })
  .then(data => console.log('Data:', data))
```

Si no hay error CORS, los datos se imprimen correctamente.

---

## 5. Imágenes no Cargan desde el Frontend

### Problema

El frontend mostraba correctamente títulos y descripciones de programas/conductores/noticias, pero las imágenes aparecían rotas.

**En el código de Vue.js:**
```javascript
// Antes (incorrecto)
getImage(imageUrl) {
  return `http://localhost${imageUrl}`
}
```

**La API devolvía:**
```json
{
  "attributes": {
    "uri": {
      "url": "/sites/default/files/2026-01/programa.jpg"
    }
  }
}
```

**URL generada:** `http://localhost/sites/default/files/...` (incorrecto en servidor)

### Causa Raíz

El código tenía hardcodeada la URL `http://localhost`, que funcionaba en desarrollo local pero fallaba en el servidor (IP: 44.222.104.105).

### Solución

#### Paso 1: Crear archivo .env en frontend

```bash
# Desarrollo local
cat > frontend/.env << 'EOF'
VITE_API_URL=http://localhost
EOF

# Servidor producción
cat > frontend/.env << 'EOF'
VITE_API_URL=http://44.222.104.105
EOF
```

#### Paso 2: Modificar componentes Vue

**Noticias.vue, Programas.vue, Conductores.vue:**
```javascript
<script>
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'

export default {
  methods: {
    getImage(imageUrl) {
      if (!imageUrl) return ''
      return `${API_URL}${imageUrl}`  // ✅ Usa variable de entorno
    }
  }
}
</script>
```

#### Paso 3: Reiniciar frontend

```bash
docker-compose restart frontend
```

#### Paso 4: Configurar base URL en Drupal (opcional)

Editar `drupal/web/sites/default/settings.php`:

```php
$settings['file_public_base_url'] = 'http://44.222.104.105/sites/default/files';
$base_url = 'http://44.222.104.105';
```

### Verificación

```bash
# Verificar URL de imagen en API
curl http://44.222.104.105/jsonapi/node/programa | jq '.included[] | select(.type=="file--file") | .attributes.uri.url'

# Salida esperada: "/sites/default/files/2026-01/programa.jpg"

# Verificar URL completa en navegador
# http://44.222.104.105/sites/default/files/2026-01/programa.jpg
```

---

## 6. CSS del Tema no Aplica

### Problema

El tema `wsqk_theme` estaba activo, pero los estilos CSS no se aplicaban. La página se veía sin formato.

**Síntomas:**
- El archivo `wsqk_theme/css/style.css` existía
- El archivo era accesible directamente: http://localhost/themes/custom/wsqk_theme/css/style.css
- Pero en el HTML no aparecía el `<link>` al CSS

### Causa Raíz

Drupal tiene activada por defecto la **Agregación de CSS**. Cuando está activa:

1. Drupal combina todos los CSS en un archivo
2. Lo guarda en `/sites/default/files/css/`
3. Sirve ese archivo combinado

Pero la carpeta `css/` dentro de `files/` no existía o no tenía permisos de escritura, causando errores 404 en el CSS agregado.

### Solución

#### Opción 1: Crear carpeta y dar permisos

```bash
docker exec -it wsqk_drupal mkdir -p /var/www/html/web/sites/default/files/css
docker exec -it wsqk_drupal chmod -R 777 /var/www/html/web/sites/default/files
docker exec -it wsqk_drupal chown -R www-data:www-data /var/www/html/web/sites/default/files

# Limpiar caché
docker exec -it wsqk_drupal vendor/bin/drush cr
```

#### Opción 2: Desactivar agregación (solo desarrollo)

1. Ve a `/admin/config/development/performance`
2. Desmarcar "Aggregate CSS files"
3. Desmarcar "Aggregate JavaScript files"
4. Guardar configuración

### Verificación

```bash
# Ver código fuente HTML
curl http://localhost/user/login | grep -i stylesheet

# Deberías ver:
# <link rel="stylesheet" href="/themes/custom/wsqk_theme/css/style.css">
# O si la agregación está activa:
# <link rel="stylesheet" href="/sites/default/files/css/css_xxx.css">
```

### Prevención

En el Dockerfile, crear la carpeta desde el inicio:

```dockerfile
RUN mkdir -p /var/www/html/web/sites/default/files/css \
    && chown -R www-data:www-data /var/www/html/web/sites/default/files
```

---

## 7. Frontend Muestra "Error al Cargar Programas"

### Problema

El componente Vue.js mostraba el mensaje genérico "Error al cargar programas" sin más detalles.

### Debugging

#### Paso 1: Revisar Network tab en DevTools

- Status de request: 200 OK ✅
- Headers CORS presentes ✅
- Response body vacío ❌

```json
{
  "data": []  // ❌ No hay programas
}
```

**Causa:** No había contenido creado en Drupal.

#### Paso 2: Verificar API directamente

```bash
curl http://localhost/jsonapi/node/programa | jq '.data'
# Salida: []
```

#### Paso 3: Crear contenido

1. Login en Drupal: http://localhost/user/login
2. Ir a "Content" > "Add content" > "Programa"
3. Crear al menos un programa
4. Refrescar frontend

### Mejora en el Código

Agregar manejo de errores más específico:

```javascript
async mounted() {
  try {
    const response = await axios.get(`${API_URL}/jsonapi/node/programa`)
    
    if (response.data.data.length === 0) {
      this.error = 'No hay programas disponibles. Crea contenido en Drupal.'
    } else {
      this.programas = response.data.data
    }
  } catch (err) {
    console.error('Error detallado:', err.response?.data || err.message)
    this.error = `Error al cargar programas: ${err.message}`
  } finally {
    this.loading = false
  }
}
```

---

## 8. MySQL Container Fails Healthcheck

### Problema

El contenedor de MySQL no pasaba el healthcheck y reiniciaba constantemente:

```bash
docker ps
# CONTAINER ID   STATUS
# abc123         Up 2 minutes (unhealthy)   wsqk_mysql
```

```bash
docker-compose logs mysql
# mysqld: [Warning] World-writable config file '/etc/mysql/my.cnf' is ignored
# mysqld: [ERROR] Can't start server: Bind on TCP/IP port: Address already in use
```

### Causas Posibles

1. **Puerto 3306 en uso:**
   ```bash
   # Verificar
   sudo lsof -i :3306
   
   # Detener MySQL del host
   sudo systemctl stop mysql
   ```

2. **Permisos incorrectos en volumen:**
   ```bash
   # Eliminar volumen y recrear
   docker-compose down -v
   docker-compose up -d
   ```

3. **Healthcheck demasiado agresivo:**
   ```yaml
   healthcheck:
     test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
     interval: 10s
     timeout: 5s
     retries: 5
     start_period: 30s  # ✅ Dar tiempo al inicio
   ```

### Solución

```bash
# 1. Detener todo
docker-compose down -v

# 2. Limpiar MySQL del host si existe
sudo systemctl stop mysql
sudo systemctl disable mysql

# 3. Levantar contenedores
docker-compose up -d

# 4. Ver logs
docker-compose logs -f mysql

# Deberías ver:
# [Server] /usr/sbin/mysqld: ready for connections
```

---

## Checklist de Debugging General

Cuando algo falla, seguir este orden:

1. **Ver logs:**
   ```bash
   docker-compose logs -f [servicio]
   ```

2. **Verificar estado de contenedores:**
   ```bash
   docker ps
   docker-compose ps
   ```

3. **Verificar conectividad:**
   ```bash
   # Desde host
   curl http://localhost/jsonapi
   
   # Desde un contenedor a otro
   docker exec -it wsqk_drupal ping mysql
   ```

4. **Verificar permisos:**
   ```bash
   docker exec -it wsqk_drupal ls -la /var/www/html
   ```

5. **Limpiar caché:**
   ```bash
   docker exec -it wsqk_drupal vendor/bin/drush cr
   ```

6. **Reiniciar servicios:**
   ```bash
   docker-compose restart [servicio]
   ```

7. **Rebuild completo:**
   ```bash
   docker-compose down
   docker-compose up -d --build
   ```

---

## Recursos Útiles

- [Drupal Status Report](http://localhost/admin/reports/status) - Verificar estado del sistema
- [Drupal Watchdog](http://localhost/admin/reports/dblog) - Logs de Drupal
- Docker logs - Ver logs de contenedores
- Browser DevTools Network - Verificar requests HTTP
- Browser DevTools Console - Ver errores JavaScript

---

*Última actualización: Enero 2026*
