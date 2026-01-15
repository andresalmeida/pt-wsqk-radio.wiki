# Instalación Bare Metal (Sin Docker)

Esta guía documenta la instalación manual de WSQK The Squawk directamente sobre un servidor Linux sin usar Docker. Este proceso demuestra conocimientos de:

- Administración de servidores Linux
- Configuración de Apache/NGINX
- Gestión de MySQL
- Configuración de PHP
- Gestión de servicios systemd

**Nota:** Aunque el proyecto está diseñado para Docker, se puede instalar manualmente. Este proceso se realizó inicialmente en AWS EC2 pero presentó limitaciones de RAM en instancias t2.micro (1GB), por lo que se migró a Docker.

---

## Prerrequisitos

### Servidor Linux

- Ubuntu 22.04 LTS (o Debian 11+)
- Mínimo 2GB RAM (t2.small en AWS)
- 20GB disco
- Acceso root o sudo

### Verificar sistema

```bash
# Verificar versión del OS
lsb_release -a

# Verificar RAM disponible
free -h

# Verificar espacio en disco
df -h
```

<img width="665" height="453" alt="Screenshot 2026-01-14 at 8 04 41 PM" src="https://github.com/user-attachments/assets/4c5d6818-316f-4b4a-80f9-42b586ffb568" />

---

## Paso 1: Actualizar Sistema

```bash
# Actualizar lista de paquetes
sudo apt update

# Actualizar paquetes instalados
sudo apt upgrade -y

# Instalar herramientas básicas
sudo apt install -y \
  curl \
  wget \
  git \
  unzip \
  software-properties-common \
  apt-transport-https \
  ca-certificates \
  gnupg \
  lsb-release
```

<img width="822" height="540" alt="1" src="https://github.com/user-attachments/assets/870bf4d9-50d8-47c2-b782-82bb0be93ff6" />

---

## Paso 2: Instalar Apache

```bash
# Instalar Apache 2.4
sudo apt install -y apache2

# Habilitar módulos necesarios
sudo a2enmod rewrite
sudo a2enmod headers
sudo a2enmod ssl

# Iniciar y habilitar Apache
sudo systemctl start apache2
sudo systemctl enable apache2

# Verificar estado
sudo systemctl status apache2
```

**Salida esperada:**
```
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/lib/systemd/system/apache2.service; enabled)
     Active: active (running) since Tue 2026-01-14 10:15:32 UTC
```

### Verificar acceso

```bash
# Obtener IP del servidor
curl ifconfig.me

# Visitar en navegador
# http://[IP-DEL-SERVIDOR]
# Deberías ver la página por defecto de Apache
```

---

## Paso 3: Instalar MySQL 8.0

### 3.1 Instalación

```bash
# Instalar MySQL Server
sudo apt install -y mysql-server

# Iniciar y habilitar MySQL
sudo systemctl start mysql
sudo systemctl enable mysql

# Verificar estado
sudo systemctl status mysql
```

### 3.2 Configuración inicial

```bash
# Ejecutar script de seguridad
sudo mysql_secure_installation
```

**Respuestas sugeridas:**
- VALIDATE PASSWORD COMPONENT: No (para desarrollo)
- Remove anonymous users: Yes
- Disallow root login remotely: Yes
- Remove test database: Yes
- Reload privilege tables: Yes

### 3.3 Crear base de datos y usuario

```bash
# Entrar a MySQL como root
sudo mysql

# Dentro de MySQL, ejecutar:
```

```sql
-- Crear base de datos
CREATE DATABASE wsqk_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;

-- Crear usuario
CREATE USER 'wsqk_user'@'localhost' IDENTIFIED BY 'wsqk_password_2024';

-- Otorgar permisos
GRANT ALL PRIVILEGES ON wsqk_db.* TO 'wsqk_user'@'localhost';

-- Aplicar cambios
FLUSH PRIVILEGES;

-- Verificar
SHOW DATABASES;
SELECT User, Host FROM mysql.user WHERE User = 'wsqk_user';

-- Salir
EXIT;
```

### 3.4 Verificar conexión

```bash
# Probar conexión con el nuevo usuario
mysql -u wsqk_user -p
# Contraseña: wsqk_password_2024

# Dentro de MySQL
USE wsqk_db;
EXIT;
```

---

## Paso 4: Instalar PHP 8.2

### 4.1 Agregar repositorio de PHP

```bash
# Agregar repositorio de Ondrej (PHP actualizado)
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

### 4.2 Instalar PHP y extensiones

```bash
# Instalar PHP 8.2 y módulos requeridos por Drupal
sudo apt install -y \
  php8.2 \
  php8.2-cli \
  php8.2-common \
  php8.2-mysql \
  php8.2-gd \
  php8.2-xml \
  php8.2-mbstring \
  php8.2-curl \
  php8.2-zip \
  php8.2-intl \
  php8.2-opcache \
  php8.2-bcmath \
  libapache2-mod-php8.2
```

### 4.3 Configurar PHP

```bash
# Editar php.ini
sudo nano /etc/php/8.2/apache2/php.ini
```

**Ajustes recomendados:**
```ini
memory_limit = 256M
upload_max_filesize = 64M
post_max_size = 64M
max_execution_time = 300
max_input_time = 300
date.timezone = America/Lima
```

### 4.4 Verificar instalación

```bash
# Verificar versión
php -v

# Salida esperada:
# PHP 8.2.x (cli)

# Ver módulos instalados
php -m | grep -E "gd|mysql|xml|curl|zip"
```

### 4.5 Reiniciar Apache

```bash
sudo systemctl restart apache2
```

---

## Paso 5: Instalar Composer

```bash
# Descargar instalador
php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

# Verificar hash (opcional pero recomendado)
php -r "if (hash_file('sha384', 'composer-setup.php') === file_get_contents('https://composer.github.io/installer.sig')) { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

# Instalar globalmente
php composer-setup.php
sudo mv composer.phar /usr/local/bin/composer

# Limpiar
php -r "unlink('composer-setup.php');"

# Verificar
composer --version
```

**Salida esperada:**
```
Composer version 2.x.x
```

<img width="822" height="540" alt="4" src="https://github.com/user-attachments/assets/e3048e67-8934-4ab3-af28-664fa8e9392b" />

---

## Paso 6: Instalar Drupal

### 6.1 Crear directorio del proyecto

```bash
# Crear directorio
sudo mkdir -p /var/www/wsqk-radio

# Cambiar permisos temporalmente para instalación
sudo chown -R $USER:$USER /var/www/wsqk-radio
cd /var/www/wsqk-radio
```

### 6.2 Instalar Drupal con Composer

```bash
# Instalar Drupal 10
composer create-project drupal/recommended-project:^10 drupal --no-interaction

# Instalar Drush
cd drupal
composer require drush/drush
```

**Nota:** Este proceso puede tardar varios minutos.

### 6.3 Configurar permisos

```bash
# Cambiar propietario a www-data (usuario de Apache)
sudo chown -R www-data:www-data /var/www/wsqk-radio

# Permisos de archivos y directorios
sudo find /var/www/wsqk-radio -type d -exec chmod 755 {} \;
sudo find /var/www/wsqk-radio -type f -exec chmod 644 {} \;

# Permisos especiales para files y private
sudo mkdir -p /var/www/wsqk-radio/drupal/web/sites/default/files
sudo chmod 775 /var/www/wsqk-radio/drupal/web/sites/default/files
sudo chown -R www-data:www-data /var/www/wsqk-radio/drupal/web/sites/default/files
```

---

## Paso 7: Configurar Apache Virtual Host

### 7.1 Crear archivo de configuración

```bash
sudo nano /etc/apache2/sites-available/wsqk-radio.conf
```

**Contenido:**
```apache
<VirtualHost *:80>
    ServerName wsqk.local
    ServerAlias www.wsqk.local
    ServerAdmin admin@wsqk.local
    
    DocumentRoot /var/www/wsqk-radio/drupal/web
    
    <Directory /var/www/wsqk-radio/drupal/web>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
    
    # Logs
    ErrorLog ${APACHE_LOG_DIR}/wsqk-error.log
    CustomLog ${APACHE_LOG_DIR}/wsqk-access.log combined
    
    # PHP settings
    <FilesMatch \.php$>
        SetHandler application/x-httpd-php
    </FilesMatch>
    
    # Security headers
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set X-XSS-Protection "1; mode=block"
</VirtualHost>
```

### 7.2 Habilitar sitio

```bash
# Deshabilitar sitio por defecto
sudo a2dissite 000-default.conf

# Habilitar nuevo sitio
sudo a2ensite wsqk-radio.conf

# Verificar configuración
sudo apache2ctl configtest

# Salida esperada: Syntax OK

# Reiniciar Apache
sudo systemctl restart apache2
```

### 7.3 Configurar /etc/hosts (desarrollo local)

Si estás trabajando localmente, agrega al archivo `/etc/hosts`:

```bash
sudo nano /etc/hosts
```

Agregar:
```
127.0.0.1   wsqk.local
```

---

## Paso 8: Instalar Drupal vía UI

### 8.1 Acceder al instalador

Abre en navegador:
- **Desarrollo local:** http://wsqk.local
- **Servidor remoto:** http://[IP-DEL-SERVIDOR]

<img width="1000" height="540" alt="Screenshot 2026-01-14 at 12 15 30 PM" src="https://github.com/user-attachments/assets/763f28f5-1977-44e9-b2da-143c02cc5b61" />

### 8.2 Completar instalación

**Paso 1: Choose language**
- Seleccionar: English (o Spanish si está disponible)

**Paso 2: Choose profile**
- Seleccionar: Standard

**Paso 3: Database configuration**
- Database type: MySQL, MariaDB, Percona Server, or equivalent
- Database name: `wsqk_db`
- Database username: `wsqk_user`
- Database password: `wsqk_password_2024`
- Advanced options:
  - Host: `localhost`
  - Port: `3306`

**Paso 4: Configure site**
- Site name: `WSQK The Squawk`
- Site email: `admin@wsqk.local`
- Username: `admin`
- Password: `admin` (cambiar en producción)
- Email: `admin@wsqk.local`
- Default country: United States
- Default timezone: America/New_York

---

## Paso 9: Configuración Post-Instalación

### 9.1 Habilitar JSON:API

```bash
cd /var/www/wsqk-radio/drupal

# Con Drush
sudo -u www-data vendor/bin/drush en jsonapi -y
sudo -u www-data vendor/bin/drush cr
```

O vía UI:
- Ir a /admin/modules
- Buscar "JSON:API"
- Marcar checkbox y guardar

### 9.2 Configurar CORS

```bash
# Copiar services.yml por defecto si no existe
cd /var/www/wsqk-radio/drupal/web/sites/default
sudo -u www-data cp default.services.yml services.yml
sudo chmod 666 services.yml

# Editar
sudo nano services.yml
```

**Agregar configuración CORS:**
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
      - '*'
    exposedHeaders: false
    maxAge: 3600
    supportsCredentials: true
```

**Limpiar caché:**
```bash
sudo -u www-data vendor/bin/drush cr
```

### 9.3 Configurar trusted_host_patterns

```bash
sudo nano /var/www/wsqk-radio/drupal/web/sites/default/settings.php
```

**Agregar al final:**
```php
$settings['trusted_host_patterns'] = [
  '^localhost$',
  '^wsqk\.local$',
  '^[IP-DEL-SERVIDOR]$',
];
```

---

## Paso 10: Instalar Node.js y Frontend

### 10.1 Instalar Node.js 20

```bash
# Agregar repositorio NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# Instalar Node.js y npm
sudo apt install -y nodejs

# Verificar instalación
node --version
npm --version
```

### 10.2 Clonar frontend

```bash
cd /var/www/wsqk-radio
git clone https://github.com/[usuario]/pt-wsqk-radio.git temp
mv temp/frontend .
rm -rf temp
```

### 10.3 Instalar dependencias

```bash
cd /var/www/wsqk-radio/frontend
npm install
```

### 10.4 Configurar .env

```bash
nano .env
```

**Contenido:**
```bash
VITE_API_URL=http://[IP-DEL-SERVIDOR]
```

### 10.5 Construir para producción

```bash
# Build de producción
npm run build

# Copiar dist a public_html
sudo cp -r dist/* /var/www/wsqk-radio/frontend-public/
```

### 10.6 Configurar Virtual Host para frontend

```bash
sudo nano /etc/apache2/sites-available/wsqk-frontend.conf
```

**Contenido:**
```apache
<VirtualHost *:3000>
    DocumentRoot /var/www/wsqk-radio/frontend-public
    
    <Directory /var/www/wsqk-radio/frontend-public>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
        
        # SPA routing
        RewriteEngine On
        RewriteBase /
        RewriteRule ^index\.html$ - [L]
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteRule . /index.html [L]
    </Directory>
</VirtualHost>
```

**Habilitar puerto 3000 en Apache:**
```bash
sudo nano /etc/apache2/ports.conf
```

Agregar:
```
Listen 3000
```

**Habilitar sitio:**
```bash
sudo a2ensite wsqk-frontend.conf
sudo systemctl restart apache2
```

---

## Paso 11: Configurar Firewall y Grupo de Usuarios

### Instalar y configurar UFW

```bash
# Instalar UFW
sudo apt install -y ufw

# Permitir SSH (importante si es servidor remoto)
sudo ufw allow 22/tcp

# Permitir HTTP
sudo ufw allow 80/tcp

# Permitir frontend
sudo ufw allow 3000/tcp

# Habilitar firewall
sudo ufw enable

# Verificar estado
sudo ufw status
```

**Salida esperada:**
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
3000/tcp                   ALLOW       Anywhere
```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 35 35 PM" src="https://github.com/user-attachments/assets/ed373586-9153-405d-b8e2-2141dc35d6d6" />

## Crear el usuario wsqk_deploy, darle permisos y agregarlo a un grupo:

```sudo add user wsqk_deploy```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 31 06 PM" src="https://github.com/user-attachments/assets/06cc9780-5c97-4d23-9bc5-7441a65138a4" />

```sudo usermod -aG sudo wsqk_deploy```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 31 49 PM" src="https://github.com/user-attachments/assets/e0b4d2c6-a18a-4530-9d50-542826bdd638" />

```sudo chown -R wsqk_deploy:wsqk_deploy /var/www/projects```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 32 50 PM" src="https://github.com/user-attachments/assets/cba5d966-876e-4905-83f5-8c8d8625f661" />

---

### 12.2 Reiniciar Apache

```bash
sudo systemctl restart apache2
```

---

## Paso 13: Verificación Final

### Checklist de verificación

- [ ] Apache está corriendo: `sudo systemctl status apache2`
- [ ] MySQL está corriendo: `sudo systemctl status mysql`
- [ ] Drupal accesible en http://[IP]/user/login
- [ ] JSON:API responde: `curl http://[IP]/jsonapi`
- [ ] Frontend accesible en http://[IP]:3000
- [ ] Firewall configurado: `sudo ufw status`

### Probar API

```bash
# Crear contenido de prueba en Drupal
# Luego probar endpoint
curl http://[IP]/jsonapi/node/programa | jq
```

<img width="665" height="453" alt="Screenshot 2026-01-14 at 8 07 25 PM" src="https://github.com/user-attachments/assets/53689497-1d76-4275-afeb-42c476f24805" />

---

## Mantenimiento y Comandos Útiles

### Logs de Apache

```bash
# Ver logs en tiempo real
sudo tail -f /var/log/apache2/wsqk-error.log
sudo tail -f /var/log/apache2/wsqk-access.log

# Buscar errores PHP
sudo grep "PHP" /var/log/apache2/wsqk-error.log
```

### Limpiar caché de Drupal

```bash
cd /var/www/wsqk-radio/drupal
sudo -u www-data vendor/bin/drush cr
```

### Backup de base de datos

```bash
# Exportar
mysqldump -u wsqk_user -p wsqk_db > wsqk_backup_$(date +%Y%m%d).sql

# Importar
mysql -u wsqk_user -p wsqk_db < wsqk_backup_20260114.sql
```

### Actualizar Drupal

```bash
cd /var/www/wsqk-radio/drupal
sudo -u www-data composer update drupal/core-recommended --with-dependencies
sudo -u www-data vendor/bin/drush updatedb -y
sudo -u www-data vendor/bin/drush cr
```

---

## Comparación: Bare Metal vs Docker

| Aspecto | Bare Metal | Docker |
|---------|------------|--------|
| **Configuración inicial** | Más complejo (múltiples pasos) | Simple (docker-compose up) |
| **Portabilidad** | Dependiente del OS | Funciona en cualquier sistema |
| **Aislamiento** | Servicios comparten el OS | Cada servicio aislado |
| **Consumo de recursos** | Menor overhead | Pequeño overhead |
| **Debugging** | Logs dispersos en /var/log | Logs centralizados con docker logs |
| **Escalabilidad** | Requiere configuración manual | Fácil con docker-compose scale |
| **Actualizaciones** | apt upgrade, composer update | Rebuild de imagen |
| **Reversión de cambios** | Complejo | Simple (revert a imagen anterior) |

**Conclusión:** Docker es preferible para desarrollo y despliegues modernos, pero bare metal demuestra conocimientos sólidos de administración Linux.

---

## Por qué Migramos a Docker

### Problemas encontrados en bare metal (AWS EC2 t2.micro)

1. **RAM insuficiente:**
   - t2.micro tiene solo 1GB RAM
   - MySQL + Apache + PHP + Node consumen ~800MB
   - Durante operaciones intensivas (composer install, drush cr), el servidor se quedaba sin memoria
   - Swap disk es extremadamente lento en EC2

2. **Complejidad de mantenimiento:**
   - Actualizar PHP requiere manejo cuidadoso de repositorios
   - Riesgo de romper dependencias
   - Configuración manual propensa a errores

3. **Falta de reproducibilidad:**
   - Difícil replicar el ambiente exacto en otra máquina
   - Problemas de "funciona en mi máquina"

4. **CI/CD complejo:**
   - Automatizar deployment requiere scripts bash complejos
   - Difícil hacer rollback de cambios

### Beneficios de Docker

1. **Ambiente consistente:** Mismo ambiente en desarrollo, staging y producción
2. **Gestión de recursos:** Mejor aislamiento y control de memoria
3. **Deployment simplificado:** `docker-compose up -d`
4. **Rollback fácil:** `docker-compose down && git checkout previous && docker-compose up`
5. **Escalabilidad:** Fácil agregar más instancias con load balancer

---

## Próximos Pasos

- [Volver a Instalación con Docker](Instalacion-Local.md) - Método recomendado
- [Deployment en AWS EC2](Deployment-AWS.md) - Cómo deployamos finalmente con Docker
- [Decisiones Técnicas](Decisiones-Tecnicas.md) - Por qué elegimos cada tecnología

---

*Última actualización: Enero 2026*
