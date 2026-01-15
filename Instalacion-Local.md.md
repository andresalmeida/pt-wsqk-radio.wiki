# Instalación Local con Docker

Esta guía te llevará paso a paso para levantar el proyecto completo en tu máquina local usando Docker Compose.

---

## Prerrequisitos

### Software Requerido

| Software | Versión Mínima | Propósito |
|----------|----------------|-----------|
| Docker Desktop | 24.x | Containerización |
| Docker Compose | 2.x | Orquestación |
| Git | 2.x | Control de versiones |
| Editor de código | Cualquiera | VS Code recomendado |

### Verificar Instalación

```bash
# Verificar Docker
docker --version
# Salida esperada: Docker version 24.x.x

# Verificar Docker Compose
docker-compose --version
# Salida esperada: Docker Compose version 2.x.x

# Verificar Git
git --version
# Salida esperada: git version 2.x.x
```

---

## Paso 1: Clonar el Repositorio

```bash
# Clonar desde GitHub
git clone https://github.com/[usuario]/pt-wsqk-radio.git
cd pt-wsqk-radio

# Verificar estructura
ls -la
```

**Salida esperada:**
```
drwxr-xr-x  docker-compose.yml
drwxr-xr-x  Dockerfile.drupal
drwxr-xr-x  .gitignore
drwxr-xr-x  README.md
drwxr-xr-x  drupal/
drwxr-xr-x  frontend/
drwxr-xr-x  nginx/
```

---

## Paso 2: Configurar Variables de Entorno

### Archivo .env en raíz del proyecto

Crea el archivo `.env` con las credenciales de MySQL:

```bash
cat > .env << 'EOF'
MYSQL_ROOT_PASSWORD=root_password_2024
MYSQL_DATABASE=wsqk_db
MYSQL_USER=wsqk_user
MYSQL_PASSWORD=wsqk_password_2024
EOF
```

**Importante:** Este archivo NO debe subirse a Git (ya está en `.gitignore`)

<img width="538" height="355" alt="Screenshot 2026-01-14 at 7 52 09 PM" src="https://github.com/user-attachments/assets/58418144-aeec-44bb-9a11-cff53d9485a3" />

### Archivo .env en frontend

Crea el archivo `frontend/.env` con la URL de la API:

```bash
cat > frontend/.env << 'EOF'
VITE_API_URL=http://localhost
EOF
```

**Nota:** En desarrollo local usamos `http://localhost` porque NGINX expone el puerto 80.

---

## Paso 3: Levantar los Contenedores

### Construcción inicial

```bash
# Construir imágenes y levantar contenedores
docker-compose up -d --build
```

**Salida esperada:**
```
[+] Building 45.2s (12/12) FINISHED
 => [drupal internal] load build definition from Dockerfile.drupal
 => => transferring dockerfile: 512B
 ...
[+] Running 5/5
 ✔ Network wsqk_network           Created
 ✔ Container wsqk_mysql           Started
 ✔ Container wsqk_drupal          Started
 ✔ Container wsqk_nginx           Started
 ✔ Container wsqk_frontend        Started
```

<img width="772" height="490" alt="Screenshot 2026-01-14 at 7 52 31 PM" src="https://github.com/user-attachments/assets/7392ce0f-f670-4148-9a6f-58515485a232" />

### Verificar contenedores activos

```bash
docker ps
```

**Salida esperada:**
```
CONTAINER ID   IMAGE                    STATUS         PORTS                  NAMES
abc123         nginx:alpine             Up 2 minutes   0.0.0.0:80->80/tcp     wsqk_nginx
def456         wsqk-radio-drupal        Up 2 minutes   9000/tcp               wsqk_drupal
ghi789         mysql:8.0                Up 2 minutes   3306/tcp, 33060/tcp    wsqk_mysql
jkl012         node:20-alpine           Up 2 minutes   0.0.0.0:3000->3000/tcp wsqk_frontend
```

### Ver logs en tiempo real

```bash
# Todos los servicios
docker-compose logs -f

# Solo un servicio
docker-compose logs -f drupal
```

---

## Paso 4: Instalar Drupal y Dependencias

### 4.1 Instalar dependencias de Composer

```bash
# Entrar al contenedor de Drupal
docker exec -it wsqk_drupal bash

# Dentro del contenedor
composer install --no-interaction --optimize-autoloader

# Salir del contenedor
exit
```

**Salida esperada:**
```
Loading composer repositories with package information
Installing dependencies (including require-dev) from lock file
Package operations: 187 installs, 0 updates, 0 removals
  - Installing drupal/core-recommended (10.2.0): Extracting archive
  - Installing drush/drush (12.4.3): Extracting archive
  ...
Generating autoload files
```

### 4.2 Instalar Drupal vía Drush

```bash
docker exec -it wsqk_drupal vendor/bin/drush site:install standard \
  --site-name="WSQK The Squawk" \
  --account-name=admin \
  --account-pass=admin \
  --db-url=mysql://wsqk_user:wsqk_password_2024@mysql/wsqk_db \
  --locale=es \
  -y
```

**Parámetros explicados:**
- `standard`: Perfil de instalación de Drupal
- `--site-name`: Nombre del sitio
- `--account-name/pass`: Usuario administrador
- `--db-url`: Conexión MySQL (usuario:password@host/database)
- `--locale=es`: Idioma español (opcional)
- `-y`: Confirmar automáticamente

**Salida esperada:**
```
 You are about to:
 * CREATE the 'wsqk_db' database.
 * IMPORT into 'wsqk_db' database.

 // Do you want to continue?: yes.

 [notice] Starting Drupal installation. This takes a while.
 [notice] Performed install task: install_select_language
 ...
 [success] Installation complete.
```

---

## Paso 5: Configurar Drupal

### 5.1 Habilitar módulo JSON:API

```bash
docker exec -it wsqk_drupal vendor/bin/drush en jsonapi -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

**Salida esperada:**
```
 [success] Successfully enabled: jsonapi
 [success] Cache rebuild complete.
```

### 5.2 Configurar CORS

Edita el archivo `drupal/web/sites/default/services.yml` y agrega/modifica:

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
      - 'http://localhost'
    exposedHeaders: false
    maxAge: 3600
    supportsCredentials: true
```

**Limpiar caché después del cambio:**
```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

<img width="239" height="162" alt="Screenshot 2026-01-14 at 7 55 47 PM" src="https://github.com/user-attachments/assets/8a2e9abf-897a-4c76-a621-a127070d2e16" />

### 5.3 Crear permisos de escritura en files/

```bash
docker exec -it wsqk_drupal mkdir -p /var/www/html/web/sites/default/files
docker exec -it wsqk_drupal chmod -R 777 /var/www/html/web/sites/default/files
docker exec -it wsqk_drupal chown -R www-data:www-data /var/www/html/web/sites/default/files
```

**Propósito:** Permitir que Drupal guarde archivos subidos, agregación de CSS/JS, etc.

---

## Paso 6: Activar Tema Personalizado

### 6.1 Habilitar tema wsqk_theme

```bash
docker exec -it wsqk_drupal vendor/bin/drush theme:enable wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush config:set system.theme default wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

**Salida esperada:**
```
 [success] Successfully enabled theme: wsqk_theme
 [success] Successfully set system.theme:default to wsqk_theme
 [success] Cache rebuild complete.
```

<img width="1127" height="745" alt="Screenshot 2026-01-14 at 7 56 32 PM" src="https://github.com/user-attachments/assets/e154dc4f-e928-42da-afb6-976b4118402b" />

---

## Paso 7: Crear Content Types

### Opción A: Crear manualmente vía UI

1. Accede a http://localhost/admin/structure/types
2. Crea los siguientes content types:

**Programa:**
- Machine name: `programa`
- Campos adicionales:
  - `field_horario` (Text - plain)
  - `field_imagen` (Image)

**Conductor:**
- Machine name: `conductor`
- Campos adicionales:
  - `field_foto` (Image)
  - `field_redes_sociales` (Text - plain)

**Noticia:**
- Machine name: `noticia`
- Campos adicionales:
  - `field_imagen` (Image)

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 7 57 37 PM" src="https://github.com/user-attachments/assets/3293a5d9-0fea-42d9-a41c-ef5771738a1e" />

### Opción B: Importar configuración (si existe export previo)

```bash
# Si tienes un export de configuración
docker exec -it wsqk_drupal vendor/bin/drush config:import -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

---

## Paso 8: Crear Contenido de Ejemplo

### Crear Programas

1. Ve a http://localhost/node/add/programa
2. Crea:
   - **The Morning Squawk**
     - Descripción: "El show matutino más escuchado de Hawkins"
     - Horario: "Lunes a Viernes, 6:00 AM - 10:00 AM"
     - Imagen: Sube una imagen
   
   - **Night Owl Radio**
     - Descripción: "Música y misterio después de medianoche"
     - Horario: "Lunes a Sábado, 10:00 PM - 2:00 AM"
     - Imagen: Sube una imagen

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 7 58 42 PM" src="https://github.com/user-attachments/assets/4c7b60bf-f6cb-4211-97e6-8efe3066329f" />

### Crear Conductores

1. Ve a http://localhost/node/add/conductor
2. Crea:
   - **Eddie Munson**
     - Biografía: "Líder de Hellfire Club y DJ de rock"
     - Foto: Sube imagen
     - Redes Sociales: "@eddie_the_freak"
   
   - **Robin Buckley**
     - Biografía: "Experta en música indie y cultura pop"
     - Foto: Sube imagen
     - Redes Sociales: "@robin_buckley"

### Crear Noticias

1. Ve a http://localhost/node/add/noticia
2. Crea:
   - **Extrañas luces vistas sobre el laboratorio**
     - Contenido: "Residentes reportan actividad inusual..."
     - Imagen: Sube imagen

---

## Paso 9: Verificar API REST

### Probar endpoints con curl

```bash
# Listar programas
curl http://localhost/jsonapi/node/programa | jq

# Listar conductores
curl http://localhost/jsonapi/node/conductor | jq

# Listar noticias
curl http://localhost/jsonapi/node/noticia | jq
```

**Salida esperada (ejemplo):**
```json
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
  "data": [
    {
      "type": "node--programa",
      "id": "uuid-here",
      "attributes": {
        "title": "The Morning Squawk",
        "body": {
          "value": "El show matutino más escuchado de Hawkins"
        },
        "field_horario": "Lunes a Viernes, 6:00 AM - 10:00 AM"
      }
    }
  ]
}
```

### Verificar CORS desde el navegador

Abre la consola del navegador en http://localhost:3000 y ejecuta:

```javascript
fetch('http://localhost/jsonapi/node/programa')
  .then(res => res.json())
  .then(data => console.log(data))
```

Si CORS está configurado correctamente, verás los datos en la consola.

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 7 59 39 PM" src="https://github.com/user-attachments/assets/91a39dd9-342a-4c89-9f5f-d40f5e378fc0" />
---

## Paso 10: Verificar Frontend Vue.js

### Instalar dependencias de Node (si es necesario)

El contenedor de frontend ejecuta `npm install` automáticamente, pero si hay problemas:

```bash
docker exec -it wsqk_frontend npm install
docker-compose restart frontend
```

### Acceder al frontend

Abre en tu navegador:
- **URL:** http://localhost:3000

**Deberías ver:**
- Encabezado con logo "WSQK The Squawk"
- Navegación: Programas, Conductores, Noticias
- Contenido cargado desde la API

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 00 22 PM" src="https://github.com/user-attachments/assets/bfaed4b8-6f62-457e-8885-d056bd14fbf0" />

### Verificar que carga datos de la API

En la consola del navegador (F12):
- Busca en Network > XHR
- Deberías ver requests a `/jsonapi/node/programa`, `/jsonapi/node/conductor`, etc.
- Status 200 OK
- Headers con `Access-Control-Allow-Origin: *`

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 00 59 PM" src="https://github.com/user-attachments/assets/14cc52fc-71b3-4b4f-9fbe-c2939749cf1c" />

---

## Paso 11: Verificar Acceso a Drupal Admin

### Login como administrador

1. Accede a http://localhost/user/login
2. Credenciales:
   - **Usuario:** admin
   - **Contraseña:** admin

3. Deberías ver el dashboard de Drupal con tema `wsqk_theme`

<img width="1083" height="727" alt="Screenshot 2026-01-14 at 8 01 40 PM" src="https://github.com/user-attachments/assets/5f286b43-75a6-4cb5-b8ff-04aa5b7ba310" />

### Áreas importantes del admin

| URL | Descripción |
|-----|-------------|
| /admin/content | Gestionar contenido |
| /admin/structure/types | Content types |
| /admin/structure/block | Bloques |
| /admin/config/services/jsonapi | Configuración JSON:API |
| /admin/appearance | Temas |

---

## Comandos Útiles para Desarrollo

### Reiniciar contenedores

```bash
# Reiniciar todos
docker-compose restart

# Reiniciar uno específico
docker-compose restart drupal
docker-compose restart frontend
```

### Ver logs

```bash
# Logs en tiempo real de todos los servicios
docker-compose logs -f

# Solo errores de NGINX
docker-compose logs nginx | grep error

# Últimas 50 líneas de Drupal
docker-compose logs --tail=50 drupal
```

### Limpiar caché de Drupal

```bash
# Con Drush (recomendado)
docker exec -it wsqk_drupal vendor/bin/drush cr

# Desde UI
# Ve a /admin/config/development/performance y click "Clear all caches"
```

### Acceder a la base de datos

```bash
# Entrar a MySQL
docker exec -it wsqk_mysql mysql -u wsqk_user -p
# Contraseña: wsqk_password_2024

# Dentro de MySQL
USE wsqk_db;
SHOW TABLES;
SELECT nid, title FROM node WHERE type='programa';
```

### Ejecutar comandos de Composer

```bash
# Instalar un módulo
docker exec -it wsqk_drupal composer require drupal/admin_toolbar

# Actualizar dependencias
docker exec -it wsqk_drupal composer update
```

---

## Detener y Limpiar

### Detener contenedores

```bash
# Detener pero mantener volúmenes
docker-compose down

# Detener y eliminar volúmenes (¡cuidado! se pierde la BD)
docker-compose down -v
```

### Limpiar imágenes no usadas

```bash
# Eliminar imágenes huérfanas
docker image prune -a

# Eliminar todo (imágenes, contenedores, volúmenes)
docker system prune -a --volumes
```

---

## Troubleshooting Común

### Problema: Puerto 80 o 3000 ya está en uso

**Error:**
```
Error starting userland proxy: listen tcp4 0.0.0.0:80: bind: address already in use
```

**Solución:**
```bash
# Identificar proceso usando el puerto
lsof -i :80
lsof -i :3000

# Detener el proceso o cambiar puerto en docker-compose.yml
# Ejemplo: cambiar puerto 80 a 8080
ports:
  - "8080:80"
```

### Problema: Contenedor de MySQL no levanta

**Error:**
```
wsqk_mysql exited with code 1
```

**Solución:**
```bash
# Ver logs
docker-compose logs mysql

# Eliminar volumen y recrear
docker-compose down -v
docker-compose up -d
```

### Problema: Drupal muestra "The website encountered an unexpected error"

**Causa probable:** Permisos incorrectos en `settings.php` o caché corrupta

**Solución:**
```bash
# Verificar permisos
docker exec -it wsqk_drupal ls -la /var/www/html/web/sites/default/

# Limpiar caché
docker exec -it wsqk_drupal vendor/bin/drush cr

# Si persiste, reconstruir
docker-compose down
docker-compose up -d --build
```

### Problema: Frontend no carga datos

**Síntomas:** Vue muestra "Error al cargar programas"

**Checklist:**
1. ¿La API responde?
   ```bash
   curl http://localhost/jsonapi/node/programa
   ```

2. ¿CORS está configurado?
   ```bash
   curl -I http://localhost/jsonapi/node/programa
   # Buscar: Access-Control-Allow-Origin
   ```

3. ¿El archivo `.env` de frontend está correcto?
   ```bash
   cat frontend/.env
   # Debe ser: VITE_API_URL=http://localhost
   ```

4. ¿El frontend reinició después de cambiar `.env`?
   ```bash
   docker-compose restart frontend
   ```

---

## Próximos Pasos

Instalación completa. Ahora puedes:

- [Crear Content Types personalizados](Content-Types.md)
- [Personalizar el tema wsqk_theme](Tema-Personalizado.md)
- [Configurar la API REST](API-Configuration.md)
- [Modificar componentes Vue](Frontend-Vue.md)

---

*Última actualización: Enero 2026*
