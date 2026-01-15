# Arquitectura del Sistema

## Visión General

WSQK The Squawk implementa una arquitectura **headless/desacoplada** donde el CMS (Drupal) y el frontend (Vue.js) son aplicaciones independientes que se comunican a través de una API REST.

### Beneficios de esta Arquitectura

- **Separación de responsabilidades:** Backend maneja contenido, frontend maneja presentación
- **Escalabilidad:** Cada componente puede escalar independientemente
- **Flexibilidad:** Múltiples frontends pueden consumir la misma API
- **Mejor experiencia de desarrollo:** Equipos frontend/backend trabajan en paralelo
- **Performance:** Frontend optimizado para UX, backend para gestión de contenido

---

## Diagrama de Arquitectura General

```mermaid
flowchart TB
    subgraph Cliente["Cliente - Navegador Web"]
        U1[Usuario Final<br/>Puerto 3000]
        U2[Administrador<br/>Puerto 80]
    end

    subgraph Docker["Docker Compose - Red Bridge wsqk_network"]
        subgraph NGINX["NGINX Container"]
            RP[Reverse Proxy<br/>nginx:alpine<br/>Puerto 80]
        end
        
        subgraph Drupal["Drupal Container"]
            D[Drupal 10 CMS<br/>PHP 8.2-FPM<br/>Puerto 9000]
            API[JSON:API Module]
            TW[wsqk_theme<br/>Twig Templates]
        end
        
        subgraph MySQL["MySQL Container"]
            DB[(MySQL 8.0<br/>Puerto 3306<br/>wsqk_db)]
        end
        
        subgraph Vue["Frontend Container"]
            FE[Vue.js 3<br/>Node 20<br/>Vite Dev Server<br/>Puerto 3000]
        end
    end

    subgraph External["Servicios Externos"]
        GH[GitHub<br/>pt-wsqk-radio]
        DH[Docker Hub<br/>adaghost/wsqk-drupal]
    end

    U1 -->|HTTP GET| FE
    U2 -->|HTTP| RP
    FE -->|API REST<br/>/jsonapi/node/*| RP
    RP -->|FastCGI<br/>Puerto 9000| D
    D -->|SQL Queries| DB
    API --> DB
    TW -.->|Templates<br/>para Admin| D
    
    D -.->|git pull| GH
    Drupal -.->|docker pull| DH

    style U1 fill:#e1f5ff
    style U2 fill:#fff3e0
    style FE fill:#4caf50
    style D fill:#2196f3
    style DB fill:#ff9800
    style RP fill:#9c27b0
```

---

## Diagrama de Flujo de Datos

### Flujo 1: Usuario Final (Frontend Desacoplado)

```mermaid
sequenceDiagram
    participant U as Usuario
    participant V as Vue.js Frontend<br/>(Puerto 3000)
    participant N as NGINX<br/>(Puerto 80)
    participant D as Drupal PHP-FPM<br/>(Puerto 9000)
    participant DB as MySQL<br/>(Puerto 3306)

    Note over U,DB: Flujo de carga de Programas

    U->>V: Accede a http://localhost:3000
    V->>V: Vue Router carga componente
    activate V
    V->>N: GET /jsonapi/node/programa
    Note right of V: Headers:<br/>Accept: application/vnd.api+json
    N->>D: FastCGI proxy request
    activate D
    D->>DB: SELECT * FROM node WHERE type='programa'
    DB-->>D: Resultados (título, body, field_horario, field_imagen)
    D->>D: JSON:API serializa respuesta
    D-->>N: HTTP 200 + JSON Response
    deactivate D
    Note left of D: Headers:<br/>Access-Control-Allow-Origin: *<br/>Content-Type: application/vnd.api+json
    N-->>V: JSON Data
    V->>V: Parsea JSON y renderiza componente
    V-->>U: UI con lista de programas
    deactivate V

    Note over U,DB: Carga de imágenes

    U->>V: Navegador carga <img src="...">
    V->>N: GET /sites/default/files/2026-01/programa.jpg
    N->>D: Request archivo estático
    D-->>N: Imagen desde filesystem
    N-->>V: Imagen
    V-->>U: Renderiza imagen
```

### Flujo 2: Administrador (Drupal Tradicional)

```mermaid
sequenceDiagram
    participant A as Administrador
    participant N as NGINX
    participant D as Drupal
    participant DB as MySQL

    Note over A,DB: Login y gestión de contenido

    A->>N: POST /user/login
    N->>D: Proxy request
    D->>DB: SELECT * FROM users WHERE name='admin'
    DB-->>D: Datos de usuario
    D->>D: Verifica password hash
    D-->>N: Set-Cookie: session_token
    N-->>A: Redirect a /admin/content

    Note over A,DB: Crear nuevo Programa

    A->>N: GET /node/add/programa
    N->>D: Request formulario
    D->>D: Renderiza form con wsqk_theme
    D-->>N: HTML (Twig template)
    N-->>A: Página de creación

    A->>N: POST /node/add/programa<br/>title, body, field_horario, field_imagen
    N->>D: Proxy request
    D->>DB: INSERT INTO node (type, title, ...)
    D->>DB: INSERT INTO node__body (body_value, ...)
    D->>DB: INSERT INTO node__field_horario (...)
    DB-->>D: OK
    D->>D: Limpia caché
    D-->>N: Redirect a /node/123
    N-->>A: Confirmación
```

---

## Componentes del Sistema

### 1. NGINX (Reverse Proxy)

**Función:** Recibir todas las peticiones HTTP y enrutarlas al servicio correcto

**Configuración clave:**
```nginx
# Peticiones PHP → Drupal
location ~ \.php$ {
    fastcgi_pass drupal:9000;
    fastcgi_index index.php;
    include fastcgi_params;
    fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
}

# Archivos estáticos con caché
location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
    expires 1M;
    add_header Cache-Control "public, immutable";
}
```

**Puerto expuesto:** 80 (host) → 80 (container)
---

### 2. Drupal 10 + PHP-FPM

**Función:** CMS backend, gestión de contenido y API REST

**Características:**
- PHP 8.2-FPM (FastCGI Process Manager)
- Drupal 10.x instalado vía Composer
- Módulo JSON:API habilitado
- Tema custom `wsqk_theme`
- Extensiones PHP: gd, pdo_mysql, zip, intl, opcache, xml

**Dockerfile customizado:**
```dockerfile
FROM php:8.2-fpm

RUN apt-get update && apt-get install -y \
    git unzip libpng-dev libjpeg-dev libfreetype6-dev \
    libzip-dev libicu-dev libxml2-dev mariadb-client

RUN docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j$(nproc) \
    gd pdo pdo_mysql zip intl opcache xml

COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

WORKDIR /var/www/html
RUN chown -R www-data:www-data /var/www/html

EXPOSE 9000
CMD ["php-fpm"]
```

**Puerto interno:** 9000 (comunicación con NGINX)

<img width="1392" height="842" alt="Screenshot 2026-01-14 at 7 14 24 PM" src="https://github.com/user-attachments/assets/31fabdd8-bd86-47d8-bd1c-e126dd0179c0" />

---

### 3. MySQL 8.0

**Función:** Base de datos relacional para Drupal

**Configuración:**
- Base de datos: `wsqk_db`
- Usuario: `wsqk_user`
- Tablas principales: `node`, `users`, `node__body`, `node__field_*`
- Healthcheck: `mysqladmin ping` cada 10 segundos

**Esquema de tablas relevantes:**

```mermaid
erDiagram
    node ||--o{ node__body : "has"
    node ||--o{ node__field_horario : "has"
    node ||--o{ node__field_imagen : "has"
    node ||--o{ node__field_foto : "has"
    node ||--o{ node__field_redes_sociales : "has"
    
    node {
        int nid PK
        string type
        string title
        int uid FK
        timestamp created
        timestamp changed
    }
    
    node__body {
        int entity_id FK
        text body_value
        text body_format
    }
    
    node__field_horario {
        int entity_id FK
        string field_horario_value
    }
    
    node__field_imagen {
        int entity_id FK
        int field_imagen_target_id FK
    }
```
---

### 4. Vue.js 3 Frontend

**Función:** SPA (Single Page Application) que consume la API

**Stack:**
- Vue.js 3.4 (Composition API)
- Vite 5.0 (Build tool y dev server)
- Axios 1.6 (HTTP client)
- Variables de entorno vía `import.meta.env`

**Componentes:**
```
src/
├── App.vue              # Layout principal con navegación
├── components/
│   ├── Programas.vue    # GET /jsonapi/node/programa
│   ├── Conductores.vue  # GET /jsonapi/node/conductor
│   └── Noticias.vue     # GET /jsonapi/node/noticia
└── main.js              # Entry point
```

**Puerto expuesto:** 3000 (host) → 3000 (container)

<img width="1200" height="800" alt="Screenshot 2026-01-14 at 7 15 01 PM" src="https://github.com/user-attachments/assets/b7deaef8-c7c8-437f-9be9-a11cf341e67e" />

---

## Comunicación entre Contenedores

### Red Docker Bridge

Todos los contenedores están en la red `wsqk_network` (modo bridge):

```yaml
networks:
  wsqk_network:
    driver: bridge
```

**Ventajas:**
- Los contenedores se comunican por nombre (DNS interno)
- Aislamiento de la red del host
- No es necesario exponer puertos internos

**Ejemplo de comunicación:**
```php
// En Drupal settings.php
$databases['default']['default'] = [
  'host' => 'mysql',  // Nombre del contenedor, no localhost
  'database' => 'wsqk_db',
  'username' => 'wsqk_user',
  'password' => getenv('MYSQL_PASSWORD'),
];
```

```javascript
// En Vue.js
const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'
axios.get(`${API_URL}/jsonapi/node/programa`)
```

---

## Volúmenes de Docker

### Volúmenes Bind Mount (desarrollo)

```yaml
volumes:
  - ./drupal:/var/www/html          # Código Drupal
  - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
  - ./frontend:/app                  # Código Vue.js
```

**Ventaja:** Cambios en código local se reflejan inmediatamente en el contenedor

### Volúmenes Named (persistencia)

```yaml
volumes:
  mysql_data:

services:
  mysql:
    volumes:
      - mysql_data:/var/lib/mysql
```

**Ventaja:** Datos persisten aunque el contenedor se elimine

<img width="822" height="540" alt="Screenshot 2026-01-14 at 7 16 05 PM" src="https://github.com/user-attachments/assets/a685d339-52ce-4985-8d4e-71adbd956113" />

---

## Flujo de Autenticación

### JSON:API (sin autenticación básica)

El frontend consume endpoints públicos de JSON:API sin autenticación:

```javascript
// No requiere auth para lectura
axios.get('http://localhost/jsonapi/node/programa')
```

**Configuración en Drupal:**
- Permisos anónimos: "View published content" ✅
- JSON:API: endpoint `/jsonapi` público por defecto

### Drupal Admin (Cookie-based)

Los editores se autentican vía formulario tradicional:

1. POST `/user/login` con username/password
2. Drupal genera sesión y Set-Cookie
3. Navegador envía cookie en requests subsecuentes
4. Drupal valida sesión en cada request

---

## Consideraciones de Seguridad

### Variables de Entorno

Credenciales sensibles en archivos `.env` (no en Git):

**Raíz del proyecto:**
```bash
MYSQL_ROOT_PASSWORD=root_password_2024
MYSQL_DATABASE=wsqk_db
MYSQL_USER=wsqk_user
MYSQL_PASSWORD=wsqk_password_2024
```

**Frontend:**
```bash
VITE_API_URL=http://localhost
```

### CORS (Cross-Origin Resource Sharing)

Configurado en `drupal/web/sites/default/services.yml`:

```yaml
cors.config:
  enabled: true
  allowedHeaders: ['*']
  allowedMethods: ['GET', 'POST', 'OPTIONS']
  allowedOrigins: ['http://localhost:3000', 'http://44.222.104.105:3000']
  exposedHeaders: false
  maxAge: 3600
  supportsCredentials: true
```

**Importante:** En producción, restringir `allowedOrigins` a dominios específicos.

---

## Escalabilidad

### Escalado Horizontal

```mermaid
flowchart LR
    LB[Load Balancer] --> D1[Drupal Instance 1]
    LB --> D2[Drupal Instance 2]
    LB --> D3[Drupal Instance 3]
    D1 --> DB[(MySQL Master)]
    D2 --> DB
    D3 --> DB
    DB --> DBR[(MySQL Replica)]
```

**Posibles mejoras:**
- Multiple instancias de Drupal detrás de un load balancer
- Redis/Memcached para caché compartida
- MySQL replication (master-slave)
- CDN para archivos estáticos

### Separación de Ambientes

```mermaid
flowchart TB
    subgraph Dev["Desarrollo - Local"]
        DEV[Docker Compose<br/>localhost]
    end
    
    subgraph Staging["Staging - AWS"]
        STG[EC2 t2.small<br/>staging.wsqk.com]
    end
    
    subgraph Prod["Producción - AWS"]
        PROD[EC2 t2.medium<br/>wsqk.com]
    end
    
    DEV -->|git push| GH[GitHub]
    GH -->|CI/CD| STG
    STG -->|Manual approval| PROD
```

---

## Monitoreo y Logs

### Logs de Docker

```bash
# Ver logs en tiempo real
docker-compose logs -f

# Logs de un servicio específico
docker-compose logs -f nginx
docker-compose logs -f drupal

# Últimas 100 líneas
docker-compose logs --tail=100 drupal

<img width="822" height="540" alt="Screenshot 2026-01-14 at 7 12 41 PM" src="https://github.com/user-attachments/assets/c1afcb0f-0cff-449e-a47a-564e9fa0b9df" />

```

### Logs de Drupal

**Ubicación:** `/var/www/html/web/sites/default/files/logs/` (si se configura)

**Watchdog (DB logs):**
```bash
docker exec -it wsqk_drupal vendor/bin/drush watchdog:show
```

### Logs de NGINX

**Ubicación dentro del contenedor:**
- Access log: `/var/log/nginx/access.log`
- Error log: `/var/log/nginx/error.log`

```bash
docker exec -it wsqk_nginx tail -f /var/log/nginx/access.log
```

---

## Próximos Pasos

Ahora que entiendes la arquitectura, continúa con:

- [Instalación Local con Docker](Instalacion-Local.md) - Cómo levantar todo el stack
- [Decisiones Técnicas](Decisiones-Tecnicas.md) - Por qué elegimos cada tecnología
- [API Configuration](API-Configuration.md) - Detalle de JSON:API y CORS

---

*Última actualización: Enero 2026*
