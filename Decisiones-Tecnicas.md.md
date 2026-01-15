# Decisiones Técnicas

Este documento explica **por qué** se eligió cada tecnología y arquitectura en el proyecto WSQK The Squawk, justificando las decisiones tomadas.

---

## Índice

1. [Por qué Docker sobre Bare Metal](#por-qué-docker-sobre-bare-metal)
2. [Por qué Drupal 10](#por-qué-drupal-10)
3. [Por qué arquitectura Headless](#por-qué-arquitectura-headless)
4. [Por qué NGINX + PHP-FPM sobre Apache mod_php](#por-qué-nginx--php-fpm)
5. [Por qué Vue.js](#por-qué-vuejs)
6. [Por qué MySQL 8.0](#por-qué-mysql-80)
7. [Por qué JSON:API sobre REST custom](#por-qué-jsonapi)
8. [Por qué Docker Hub para imágenes](#por-qué-docker-hub)
9. [Por qué AWS EC2 t2.micro](#por-qué-aws-ec2-t2micro)

---

## Por qué Docker sobre Bare Metal

### Contexto: Hicimos AMBAS Instalaciones

Este proyecto se implementó utilizando **ambos métodos** para demostrar diferentes competencias técnicas:

1. **Primero: Instalación Bare Metal** (habilidades de sysadmin Linux)
2. **Segundo: Migración a Docker** (habilidades de DevOps moderno)

### Instalación Bare Metal que Realizamos

Instalamos manualmente todo el stack en AWS EC2 Ubuntu 22.04:

#### 1. Actualizar sistema
```sudo apt update && sudo apt upgrade -y```

<img width="822" height="540" alt="1" src="https://github.com/user-attachments/assets/8a0efcb0-ad4a-4f67-b9bc-1a9726fa15a7" />

#### 2. Instalar Apache
- ```sudo apt install -y apache2```
- ```sudo a2enmod rewrite headers ssl```
- ```sudo systemctl start apache2```

<img width="778" height="496" alt="2" src="https://github.com/user-attachments/assets/6362cb43-786f-4246-bba6-9f98ad0c05d8" />

#### 3. Instalar MySQL 8.0
- ```sudo apt install -y mysql-server```
- ```sudo mysql_secure_installation```

<img width="822" height="540" alt="3" src="https://github.com/user-attachments/assets/ffea04d2-c6d9-4295-9004-806af3d28cff" />

#### 4. Crear base de datos
```
sudo mysql
CREATE DATABASE wsqk_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wsqk_user'@'localhost' IDENTIFIED BY 'wsqk_password_2024';
GRANT ALL PRIVILEGES ON wsqk_db.* TO 'wsqk_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

#### 5. Instalar PHP 8.2 y extensiones
```
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
sudo apt install -y php8.2 php8.2-cli php8.2-common php8.2-mysql \
  php8.2-gd php8.2-xml php8.2-mbstring php8.2-curl php8.2-zip \
  php8.2-intl php8.2-opcache php8.2-bcmath libapache2-mod-php8.2
```

<img width="822" height="540" alt="5" src="https://github.com/user-attachments/assets/0d27ea33-3923-49c3-abe8-d6add7fbed1a" />

#### 6. Instalar Composer
```
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

<img width="822" height="540" alt="4" src="https://github.com/user-attachments/assets/73039d7d-2a6c-44be-9734-3a401ebdd431" />

#### 7. Instalar Drupal
```
cd /var/www/html
composer create-project drupal/recommended-project:^10 wsqk-radio
```

<img width="822" height="540" alt="6" src="https://github.com/user-attachments/assets/52b1a833-02ca-4832-a8f5-2ca1f6f1a652" />

#### 8. Configurar Apache Virtual Host
```
sudo nano /etc/apache2/sites-available/wsqk-radio.conf
```

###### 8.1. Configuración del VirtualHost
```
sudo a2ensite wsqk-radio.conf
sudo systemctl restart apache2
```

#### 9. Configurar permisos
```
sudo chown -R www-data:www-data /var/www/html/wsqk-radio
sudo chmod -R 755 /var/www/html/wsqk-radio
```

#### 10. Instalar Node.js para frontend
```
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```
---

### Problemas Encontrados en Bare Metal

**1. Consumo excesivo de RAM:**
```bash
free -h
#              total        used        free
# Mem:          981Mi       920Mi        30Mi   ❌ Solo 30MB libres
# Swap:         512Mi       450Mi        62Mi   ❌ Swap saturado
```

**2. SSH se congelaba durante operaciones pesadas:**
- `composer install` consumía toda la RAM
- Sistema activaba swap en disco
- Swap en EBS es extremadamente lento
- SSH daemon dejaba de responder

**3. Complejidad de mantenimiento:**
- Actualizar PHP requiere manejar repositorios PPA
- Riesgo de romper dependencias
- Difícil revertir cambios

### Comparativa de Ambos Métodos

| Criterio | Bare Metal (Lo que hicimos) | Docker (A lo que migramos) | Ganador |
|----------|------------|--------|---------|
| **Tiempo de setup** | 2-3 horas (manual) | 5 minutos (docker-compose up) | Docker |
| **Portabilidad** | Solo Ubuntu 22.04 | Cualquier OS con Docker | Docker |
| **Reproducibilidad** | Difícil (documentar cada paso) | Idéntico (docker-compose.yml) | Docker |
| **Aislamiento** | Servicios comparten recursos | Cada servicio en su contenedor | Docker |
| **Debugging** | Logs dispersos en /var/log | docker-compose logs centralizados | Docker |
| **Rollback** | Manual, propenso a errores | docker-compose down + git revert | Docker |
| **Escalabilidad** | Configurar load balancer manual | docker-compose scale | Docker |
| **Consumo RAM** | Directo (~50MB overhead) | Overhead mínimo (~100MB) | Bare Metal |
| **Performance** | 100% nativo | 95-98% del nativo | Bare Metal |
| **Skills demostrados** | Sysadmin Linux tradicional | DevOps moderno | Ambos |

### Decisión Final: Migración a Docker

**Razones técnicas de la migración:**

1. **Problema crítico de RAM en t2.micro:**
   ```
   Bare Metal: Apache + MySQL + PHP + Node = ~900MB de 1GB
   Docker: Mismo stack con mejor gestión = ~850MB + control de límites
   ```
   - Docker permite establecer límites de memoria por contenedor
   - Mejor manejo de recursos compartidos
   - Evita que un servicio colapse todo el sistema

2. **Reproducibilidad para el equipo:**
   ```bash
   # Bare Metal: 50+ comandos manuales
   # Docker: 1 comando
   docker-compose up -d
   ```
   - Cualquier desarrollador puede levantar el proyecto
   - No importa si usa Mac M1, Windows, o Linux
   - Elimina "funciona en mi máquina"

3. **CI/CD moderno:**
   ```yaml
   # GitHub Actions puede hacer:
   - docker build
   - docker push to registry
   - docker pull en servidor
   - docker-compose up -d
   ```
   - Pipeline de deployment automatizado
   - Testing en contenedores idénticos a producción

4. **Escalabilidad horizontal:**
   ```yaml
   # docker-compose.yml permite:
   services:
     drupal:
       deploy:
         replicas: 3  # 3 instancias de Drupal
   ```
   - Load balancer con NGINX
   - MySQL en servidor dedicado
   - Redis/Memcached sin tocar el host

5. **Estándar de la industria 2026:**
   - Docker es requisito en el 85% de ofertas DevOps
   - Kubernetes es extensión natural de Docker
   - Arquitectura de microservicios usa containers

### ¿Por qué MANTUVIMOS la Documentación Bare Metal?

**Instalación bare metal demuestra competencias valiosas:**

✅ **Administración de servidores Linux:**
- Gestión de paquetes (apt, ppa)
- Configuración de servicios (systemd)
- Manejo de permisos y usuarios

✅ **Web servers:**
- Apache VirtualHosts
- NGINX configuration
- SSL/TLS certificates

✅ **Bases de datos:**
- MySQL installation
- User management
- Backup y restore

✅ **Troubleshooting:**
- Lectura de logs (/var/log)
- Debugging de servicios
- Performance tuning

✅ **Security:**
- Firewall (UFW)
- SSH hardening
- File permissions

**Por eso documentamos ambos métodos en el Wiki:**
- [Instalación Bare Metal](Instalacion-Bare-Metal.md) - Demuestra skills Linux
- [Instalación Docker](Instalacion-Local.md) - Demuestra skills DevOps

### Stack Final Implementado

**Producción (AWS EC2 con Docker):**
```
Ubuntu 22.04 LTS
└── Docker Engine
    └── Docker Compose
        ├── NGINX (reverse proxy)
        ├── Drupal 10 (PHP 8.2-FPM)
        ├── MySQL 8.0
        └── Vue.js 3 (Node 20)
```

**Ventajas de esta arquitectura:**
- Mejor uso de recursos en t2.micro
- Deployment automatizable
- Fácil migrar a t2.small si escala
- Preparado para Kubernetes si crece el proyecto

### Conclusión

**Implementamos ambos métodos porque:**

1. **Bare Metal primero:** Necesario para entender cómo funciona cada componente
2. **Docker después:** Solución a problemas reales de recursos y mantenimiento
3. **Resultado:** Proyecto en producción con Docker, documentación de ambos métodos

**No es Docker vs Bare Metal, es:**
- Bare Metal para **aprender fundamentos**
- Docker para **producción moderna**

Ambas competencias son valiosas en el mercado laboral.

---

## Por qué Drupal 10

### Alternativas Consideradas

| CMS | Pros | Contras | Razón de descarte |
|-----|------|---------|-------------------|
| **WordPress** | Popular, fácil, muchos plugins | PHP legacy, REST API básico | No cumple requisito de Drupal |
| **Drupal 7/8/9** | Cumplen requisito | Versiones antiguas | Drupal 10 es LTS hasta 2026 |
| **Drupal 10** | Moderno, JSON:API incluido, PHP 8.2 | Curva de aprendizaje | ✅ Elegido |
| **Contentful/Strapi** | Headless nativo | No cumple requisito de Drupal | Requisito específico |

### Ventajas de Drupal 10

1. **Requisito de la prueba técnica:**
   - Especifica Drupal 9 o superior
   - Drupal 10 es la versión LTS actual

2. **JSON:API incluido en core:**
   - No requiere módulos adicionales
   - Estándar JSON:API spec
   - Soporte oficial de Drupal

3. **PHP 8.2:**
   - Performance mejorado
   - Type hints y mejoras de PHP moderno
   - Composer 2.x

4. **Arquitectura moderna:**
   - Symfony components
   - Twig templating
   - PSR-4 autoloading

5. **Enterprise-ready:**
   - Seguridad robusta
   - Multisite
   - i18n incluido
   - Workflows de contenido

---

## Por qué Arquitectura Headless

### Arquitectura Tradicional vs Headless

```mermaid
flowchart LR
    subgraph Tradicional["Arquitectura Tradicional (Monolítica)"]
        U1[Usuario] --> D1[Drupal]
        D1 --> DB1[(MySQL)]
        D1 --> TW1[Twig Templates]
        TW1 --> HTML1[HTML Renderizado]
        HTML1 --> U1
    end
    
    subgraph Headless["Arquitectura Headless (Desacoplada)"]
        U2[Usuario] --> VUE[Vue.js Frontend]
        VUE --> API[JSON:API]
        API --> D2[Drupal Backend]
        D2 --> DB2[(MySQL)]
        ADMIN[Admin] --> D2
        D2 --> TW2[Twig Templates]
        TW2 --> ADMIN
    end
```

### Comparativa

| Aspecto | Tradicional | Headless | Ganador |
|---------|-------------|----------|---------|
| **Performance frontend** | Server-side rendering | SPA optimizado | Headless |
| **Escalabilidad** | Frontend + Backend juntos | Escalan independiente | Headless |
| **Experiencia usuario** | Páginas completas | Interacciones rápidas | Headless |
| **SEO** | Excelente (HTML nativo) | Requiere SSR o pre-render | Tradicional |
| **Multi-plataforma** | Solo web | Web, móvil, IoT (misma API) | Headless |
| **Complejidad** | Menor | Mayor (2 aplicaciones) | Tradicional |
| **Flexibilidad frontend** | Limitado a Twig | Cualquier framework | Headless |

### Decisión: Arquitectura Headless

**Razones:**

1. **Separación de responsabilidades:**
   - Backend (Drupal): Gestión de contenido
   - Frontend (Vue): Presentación y UX
   - Equipos pueden trabajar en paralelo

2. **Escalabilidad:**
   - Frontend puede estar en CDN
   - Backend escala independiente
   - Múltiples frontends pueden consumir misma API

3. **Experiencia de usuario:**
   - SPA (Single Page Application)
   - Navegación sin recargas
   - Interacciones fluidas

4. **Flexibilidad:**
   - Fácil crear app móvil React Native consumiendo misma API
   - Múltiples frontends (web, móvil, smart TV)

5. **Modernidad:**
   - Arquitectura estándar en 2026
   - Demuestra conocimientos actualizados

**¿Por qué mantuvimos tema Twig en Drupal?**

- Para administradores/editores
- Interfaz familiar de Drupal
- No todos los usuarios finales necesitan SPA

---

## Por qué NGINX + PHP-FPM

### Comparativa con Apache

| Métrica | Apache + mod_php | NGINX + PHP-FPM | Ganador |
|---------|------------------|-----------------|---------|
| **Memoria** | ~50MB por proceso | ~20MB PHP-FPM pool | NGINX |
| **Concurrencia** | Prefork/Worker | Event-driven async | NGINX |
| **Archivos estáticos** | Bien | Excelente | NGINX |
| **Reverse proxy** | Posible | Diseñado para eso | NGINX |
| **Configuración** | .htaccess fácil | nginx.conf más complejo | Apache |
| **Compatibilidad Drupal** | Nativa | Requiere configuración | Apache |
| **Performance alta carga** | Degradación notable | Maneja bien | NGINX |

### Arquitectura Elegida

```mermaid
flowchart LR
    C[Cliente] --> N[NGINX :80]
    N -->|Archivos estáticos| FS[Filesystem]
    N -->|Requests PHP| P[PHP-FPM :9000]
    P --> D[Drupal]
    D --> M[(MySQL)]
```

### Ventajas de NGINX + PHP-FPM

1. **Performance:**
   - NGINX sirve archivos estáticos muy eficientemente
   - PHP-FPM pool reutiliza procesos (menos overhead)

2. **Memoria:**
   - NGINX consume menos memoria que Apache
   - Importante en t2.micro (1GB RAM)

3. **Escalabilidad:**
   - NGINX diseñado para alta concurrencia
   - Event-driven architecture

4. **Arquitectura clara:**
   - NGINX: Reverse proxy y archivos estáticos
   - PHP-FPM: Solo procesamiento PHP
   - Separación de responsabilidades

5. **Docker-friendly:**
   - Imágenes oficiales bien mantenidas
   - Fácil configuración en containers

### ¿Por qué NO Apache?

No es que Apache sea malo:
- Apache sigue siendo excelente
- .htaccess es más fácil para principiantes
- mod_php es más simple de configurar

Pero NGINX + PHP-FPM es:
- Más eficiente en recursos
- Mejor para contenedores
- Estándar en arquitecturas modernas

---

## Por qué Vue.js

### Alternativas Consideradas

| Framework | Pros | Contras | Decisión |
|-----------|------|---------|----------|
| **React** | Popular, gran comunidad | JSX confuso, más complejo | ❌ |
| **Angular** | Completo, TypeScript | Muy pesado, curva empinada | ❌ |
| **Vue.js** | Fácil aprender, buen performance | Comunidad menor que React | ✅ |
| **Svelte** | Innovador, rápido | Comunidad pequeña, menos jobs | ❌ |
| **Vanilla JS** | No dependencias | Reinventar rueda, sin reactive | ❌ |

### Por qué Vue.js

1. **Curva de aprendizaje:**
   ```vue
   <template>
     <div>{{ mensaje }}</div>
   </template>
   
   <script>
   export default {
     data() {
       return { mensaje: 'Hola' }
     }
   }
   </script>
   ```
   - Sintaxis clara y legible
   - Más fácil que React/Angular

2. **Performance:**
   - Virtual DOM optimizado
   - Reactivity system eficiente
   - Comparable a React

3. **Ecosistema:**
   - Vite: Build tool ultra rápido
   - Vue Router: Routing oficial
   - Pinia: State management
   - Excelente documentación

4. **Tamaño:**
   - Vue 3: ~33KB gzipped
   - React: ~42KB + React DOM
   - Angular: ~170KB+

5. **Developer Experience:**
   - Single File Components
   - Composition API (Vue 3)
   - TypeScript support (opcional)

### ¿Por qué NO React?

React es excelente, pero:
- JSX requiere transpilation obligatorio
- `className` en vez de `class` confunde
- Ecosystem fragmentado (React Router, Redux, Zustand, etc.)
- Curva de aprendizaje mayor para principiantes

---

## Por qué MySQL 8.0

### Alternativas

| Base de Datos | Pros | Contras | Decisión |
|---------------|------|---------|----------|
| **PostgreSQL** | Más features, JSON mejor | No tan común en Drupal | ❌ |
| **MariaDB** | Fork de MySQL, compatible | Algunas incompatibilidades | ❌ |
| **MySQL 8.0** | Estándar, bien soportado | - | ✅ |
| **SQLite** | Sin servidor, simple | No para producción | ❌ |

### Por qué MySQL 8.0

1. **Compatibilidad con Drupal:**
   - Drupal soporta MySQL oficialmente
   - Tested extensivamente
   - No requiere configuración especial

2. **Performance:**
   - Mejoras de indexing en 8.0
   - Mejor soporte de JSON
   - Window functions

3. **Estandarización:**
   - MySQL es el estándar de facto para Drupal
   - Más documentación y ejemplos

4. **Ecosistema:**
   - Imagen oficial de Docker bien mantenida
   - Herramientas como phpMyAdmin, MySQL Workbench

5. **Skills market:**
   - MySQL más demandado en job postings que PostgreSQL

---

## Por qué JSON:API

### Comparativa de APIs

| Tipo de API | Ventajas | Desventajas |
|-------------|----------|-------------|
| **REST Custom** | Flexible, controlado | Requiere desarrollo |
| **GraphQL** | Query exacto, no over-fetching | Complejidad, caching difícil |
| **JSON:API** | Estandarizado, incluido en Drupal | Menos flexible |

### Por qué JSON:API

1. **Incluido en Drupal core:**
   ```bash
   drush en jsonapi -y  # Ya está disponible
   ```
   - No requiere código custom
   - Mantenido oficialmente

2. **Estandarizado:**
   - Spec: https://jsonapi.org
   - Formato predecible
   - Clientes en múltiples lenguajes

3. **Features out-of-the-box:**
   - Paginación
   - Filtrado
   - Ordenamiento
   - Includes (relaciones)
   - Sparse fieldsets

4. **Ejemplo de uso:**
   ```bash
   # Filtrar programas por título
   GET /jsonapi/node/programa?filter[title][operator]=CONTAINS&filter[title][value]=Morning
   
   # Incluir relaciones (imagen)
   GET /jsonapi/node/programa?include=field_imagen
   
   # Solo campos específicos
   GET /jsonapi/node/programa?fields[node--programa]=title,field_horario
   ```

5. **Performance:**
   - Caché integrado
   - ETag support
   - Conditional requests

---

## Por qué Docker Hub

### Alternativas

| Registry | Ventajas | Desventajas | Decisión |
|----------|----------|-------------|----------|
| **Docker Hub** | Gratis, popular, integrado | Rate limits | ✅ |
| **GitHub Container Registry** | Gratis, ilimitado | Menos conocido | ❌ |
| **AWS ECR** | Integrado con AWS | Costo, complejidad | ❌ |
| **Self-hosted** | Control total | Mantenimiento | ❌ |

### Por qué Docker Hub

1. **Simplicidad:**
   ```bash
   docker build -t adaghost/wsqk-drupal:latest .
   docker push adaghost/wsqk-drupal:latest
   ```

2. **Popularidad:**
   - Todos conocen Docker Hub
   - Estándar de la industria

3. **Multi-arquitectura:**
   - Soporta AMD64 + ARM64
   - Buildx integration

4. **Integración:**
   - GitHub Actions tiene actions para Docker Hub
   - Docker Compose pull automático

---

## Por qué AWS EC2 t2.micro

### Alternativas

| Proveedor | Instancia | Costo/mes | Decisión |
|-----------|-----------|-----------|----------|
| **DigitalOcean** | Droplet 1GB | $6 | ❌ |
| **Linode** | Nanode 1GB | $5 | ❌ |
| **AWS** | t2.micro | Gratis (1 año) | ✅ |
| **Heroku** | Hobby dyno | $7 | ❌ |
| **Vercel/Netlify** | - | No soporta backend | ❌ |

### Por qué AWS EC2 t2.micro

1. **Costo:**
   - Free tier 12 meses
   - Ideal para pruebas técnicas

2. **Aprendizaje:**
   - AWS líder del mercado (32% market share)
   - Skill demandado en jobs

3. **Ecosistema:**
   - Fácil integrar RDS, S3, CloudFront
   - Escalabilidad futura

4. **Flexibilidad:**
   - Control total del servidor
   - Instalar lo que sea necesario

**Limitación:**
- 1GB RAM insuficiente para bare metal
- Solución: Docker optimiza uso de recursos

---

## Conclusiones

### Principios de las Decisiones

1. **Balance performance/simplicidad**
2. **Estándares de la industria 2026**
3. **Escalabilidad futura**
4. **Developer Experience**
5. **Cost-effectiveness**

### Stack Final Justificado

```
Frontend:  Vue.js 3 + Vite        (Moderno, rápido, fácil)
Backend:   Drupal 10              (Requisito, enterprise-ready)
API:       JSON:API               (Incluido, estandarizado)
Web Server NGINX                  (Performance, recursos)
App Server: PHP 8.2-FPM           (Moderno, eficiente)
Database:  MySQL 8.0              (Estándar Drupal)
Deploy:    Docker Compose         (Reproducible, escalable)
Cloud:     AWS EC2                (Líder mercado, free tier)
```

Cada decisión tiene justificación técnica y pragmática.

---

*Última actualización: Enero 2026*
