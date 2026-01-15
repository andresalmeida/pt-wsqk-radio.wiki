# WSQK The Squawk - Documentación Técnica

**Prueba Técnica - Software Development Consultant (CMS Drupal)**

Elaborado por: Andrés Almeida Jara
Fecha: Enero 2026  
Empresa: Business IT

---

## Descripción del Proyecto

WSQK The Squawk es una aplicación web para una estación de radio ficticia ubicada en Hawkins, Indiana (inspirada en Stranger Things). El proyecto implementa una arquitectura **headless/desacoplada** moderna donde:

- **Drupal 10** funciona como CMS backend y expone una API REST
- **Vue.js 3** consume la API y renderiza el frontend para usuarios finales
- **Tema Twig personalizado** para la interfaz de administración de contenido
- **Docker Compose** para containerización y deployment
- **AWS EC2** para el ambiente de producción

---

## Requisitos Cumplidos

| Requisito | Estado | Descripción |
|-----------|--------|-------------|
| Infraestructura Linux | ✅ | Contenedores Docker sobre Debian/Alpine + AWS EC2 Ubuntu 22.04 |
| Servidor Web | ✅ | NGINX como reverse proxy |
| PHP compatible | ✅ | PHP 8.2-FPM con extensiones requeridas |
| Base de datos | ✅ | MySQL 8.0 |
| Drupal 9+ | ✅ | Drupal 10.x instalado y configurado |
| Content Types | ✅ | Programa, Conductor, Noticia |
| Tema personalizado | ✅ | `wsqk_theme` con templates Twig |
| API REST | ✅ | JSON:API habilitado con CORS |
| Frontend desacoplado | ✅ | Vue.js 3 + Vite + Axios |
| Control de versiones | ✅ | GitHub con historial limpio |
| Deployment | ✅ | Docker Hub + AWS EC2 t2.micro |

---

## Tabla de Contenidos

### Arquitectura y Diseño
- [Arquitectura del Sistema](Arquitectura-del-Sistema.md) - Diagramas, flujos de datos y componentes
- [Decisiones Técnicas](Decisiones-Tecnicas.md) - Justificación de tecnologías elegidas

### Instalación y Configuración
- [Instalación Local con Docker](Instalacion-Local.md) - Setup desarrollo con Docker Compose
- [Instalación Bare Metal](Instalacion-Bare-Metal.md) - Setup manual Apache + MySQL (Linux skills)

### Backend - Drupal
- [Content Types](Content-Types.md) - Programa, Conductor, Noticia
- [Tema Personalizado](Tema-Personalizado.md) - `wsqk_theme` con Twig
- [Configuración API REST](API-Configuration.md) - JSON:API y CORS

### Frontend - Vue.js
- [Frontend Vue.js](Frontend-Vue.md) - Componentes y consumo de API

### Deployment
- [Deployment en AWS EC2](Deployment-AWS.md) - Servidor Linux, Docker, configuración

### Solución de Problemas
- [Troubleshooting](Troubleshooting.md) - Todos los problemas encontrados y sus soluciones

### Recursos
- [Referencias](Referencias.md) - Links útiles y documentación

---

## Quick Start

### Desarrollo Local

```bash
# Clonar repositorio
git clone https://github.com/[usuario]/pt-wsqk-radio.git
cd pt-wsqk-radio

# Crear archivo .env en raíz
cat > .env << EOF
MYSQL_ROOT_PASSWORD=root_password_2024
MYSQL_DATABASE=wsqk_db
MYSQL_USER=wsqk_user
MYSQL_PASSWORD=wsqk_password_2024
EOF

# Crear archivo .env en frontend
cat > frontend/.env << EOF
VITE_API_URL=http://localhost
EOF

# Levantar contenedores
docker-compose up -d --build

# Instalar Drupal y dependencias
docker exec -it wsqk_drupal composer install
docker exec -it wsqk_drupal vendor/bin/drush site:install standard \
  --site-name="WSQK The Squawk" \
  --account-name=admin \
  --account-pass=admin \
  --db-url=mysql://wsqk_user:wsqk_password_2024@mysql/wsqk_db -y

# Habilitar módulos y tema
docker exec -it wsqk_drupal vendor/bin/drush en jsonapi -y
docker exec -it wsqk_drupal vendor/bin/drush theme:enable wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush config:set system.theme default wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### URLs de Acceso

| URL | Descripción | Usuario | Contraseña |
|-----|-------------|---------|-----------|
| http://localhost | Drupal backend (tema custom) | admin | admin |
| http://localhost/jsonapi/node/programa | API REST endpoint | - | - |
| http://localhost:3000 | Frontend Vue.js | - | - |

---

## Servidor de Producción

**URL Pública:** http://44.222.104.105  
**Frontend:** http://44.222.104.105:3000

**Credenciales SSH:**
- Usuario: `wsqk_deploy`
- Servidor: AWS EC2 t2.micro (Ubuntu 22.04 LTS)
- Región: us-east-1

---

## Tecnologías Utilizadas

### Backend
- Drupal 10.x
- PHP 8.2-FPM
- MySQL 8.0
- Composer 2.x
- Drush 12.x

### Frontend
- Vue.js 3.x
- Vite 5.x
- Axios 1.x

### Infraestructura
- Docker & Docker Compose
- NGINX (Alpine)
- AWS EC2 (Ubuntu 22.04)
- UFW Firewall

### DevOps
- GitHub
- Docker Hub (multi-arch AMD64 + ARM64)
- Git (historial limpio sin credenciales)

---

## Estructura del Repositorio

```
wsqk-radio/
├── docker-compose.yml        # Orquestación de contenedores
├── Dockerfile.drupal         # Imagen PHP-FPM customizada
├── .env                      # Variables de entorno (gitignored)
├── .gitignore
├── README.md
│
├── nginx/
│   └── default.conf          # Configuración NGINX
│
├── drupal/
│   ├── composer.json
│   ├── vendor/               # Dependencias PHP (gitignored)
│   └── web/
│       ├── core/
│       ├── modules/
│       ├── sites/
│       │   └── default/
│       │       ├── settings.php
│       │       ├── services.yml
│       │       └── files/
│       └── themes/
│           └── custom/
│               └── wsqk_theme/
│
├── frontend/
│   ├── .env                  # API URL (gitignored)
│   ├── package.json
│   ├── vite.config.js
│   └── src/
│       ├── App.vue
│       ├── main.js
│       └── components/
│           ├── Programas.vue
│           ├── Conductores.vue
│           └── Noticias.vue
│
├── mysql/                    # Datos MySQL (gitignored)
│
└── docs/
    └── wiki/                 # Esta documentación
```

---

## Highlights del Proyecto

### Seguridad
- Credenciales en archivos `.env` excluidos de Git
- Historial de Git limpio (sin credenciales expuestas)
- Firewall UFW configurado (solo puertos necesarios)
- Usuario no-root para deployment (`wsqk_deploy`)

### Docker Multi-Arquitectura
- Imagen publicada en Docker Hub: `adaghost/wsqk-drupal:latest`
- Soporta AMD64 y ARM64
- Build con `docker buildx` para compatibilidad multiplataforma

### Deployment Profesional
- Servidor Linux configurado desde cero
- Configuración de usuarios y permisos
- Migración de base de datos local a servidor
- Transferencia de archivos de imágenes
- Variables de entorno por ambiente

### Troubleshooting Documentado
- Resolución de errores CORS
- Fix de YAML syntax en `services.yml`
- Configuración de URLs de imágenes
- Limpieza de caché de Drupal
- Instalación de `vendor/` faltante

---

## Próximos Pasos

Para continuar explorando la documentación, comienza por:

1. [Arquitectura del Sistema](Arquitectura-del-Sistema.md) - Entender cómo se comunican los componentes
2. [Instalación Local con Docker](Instalacion-Local.md) - Replicar el ambiente de desarrollo
3. [Troubleshooting](Troubleshooting.md) - Ver todos los problemas enfrentados y soluciones

---

*Documentación generada para la prueba técnica de Business IT - Enero 2026*
