# Deployment en AWS EC2

Esta guía documenta el proceso completo de deployment del proyecto WSQK The Squawk en un servidor AWS EC2 Ubuntu 22.04 LTS.

---

## Resumen del Servidor

| Especificación | Valor |
|----------------|-------|
| **Proveedor** | AWS EC2 |
| **Región** | us-east-1 (N. Virginia) |
| **Tipo instancia** | t2.micro (1GB RAM, 1 vCPU) |
| **OS** | Ubuntu 22.04 LTS |
| **IP Pública** | 44.222.104.105 |
| **Storage** | 20GB SSD |
| **URLs** | http://44.222.104.105 (Drupal)<br/>http://44.222.104.105:3000 (Frontend) |

---

## Paso 1: Crear Instancia EC2

### 1.1 Desde AWS Console

1. Accede a AWS Console → EC2 → Launch Instance
2. Configuración:

**Name and tags:**
```
Name: wsqk-radio-server
Environment: production
Project: wsqk-radio
```

**AMI:**
- Ubuntu Server 22.04 LTS (HVM), SSD Volume Type
- Architecture: 64-bit (x86)

[Captura: Selección de AMI Ubuntu 22.04]

**Instance type:**
- t2.micro (1GB RAM, 1 vCPU)
- Free tier eligible

**Key pair:**
- Create new key pair
- Name: `wsqk-radio-key`
- Type: RSA
- Format: .pem (for SSH)
- Descargar y guardar en `~/.ssh/`

```bash
# Dar permisos correctos a la key
chmod 400 ~/.ssh/wsqk-radio-key.pem
```

<img width="988" height="532" alt="Screenshot 2026-01-14 at 8 56 54 PM" src="https://github.com/user-attachments/assets/d728ed28-f0b1-453c-ac91-35380f5aa002" />

**Network settings:**
- VPC: Default
- Subnet: No preference
- Auto-assign public IP: Enable

**Firewall (Security Group):**
Crear nuevo security group `wsqk-radio-sg`:

| Type | Protocol | Port | Source | Descripción |
|------|----------|------|--------|-------------|
| SSH | TCP | 22 | My IP | SSH access |
| HTTP | TCP | 80 | 0.0.0.0/0 | Drupal backend |
| Custom TCP | TCP | 3000 | 0.0.0.0/0 | Vue frontend |

<img width="1032" height="758" alt="Screenshot 2026-01-14 at 8 57 21 PM" src="https://github.com/user-attachments/assets/2ab2d8d3-5272-486a-9258-16e1141f7a42" />

**Storage:**
- 20 GB gp3 SSD
- Delete on termination: Yes

### 1.2 Launch Instance

Click "Launch instance" y esperar a que el estado sea "Running".

<img width="1032" height="814" alt="Screenshot 2026-01-14 at 8 58 16 PM" src="https://github.com/user-attachments/assets/07b280ab-4fb8-4097-b730-f08eececc3e9" />

---

## Paso 2: Conectar vía SSH

### 2.1 Obtener IP pública

En AWS Console → EC2 → Instances, copiar "Public IPv4 address": `44.222.104.105`

### 2.2 Conectar

```bash
# Primera conexión
ssh -i ~/.ssh/wsqk-radio-key.pem ubuntu@44.222.104.105

# Primera vez preguntará:
# Are you sure you want to continue connecting (yes/no/[fingerprint])? yes

# Ya conectado, deberías ver:
# ubuntu@ip-172-31-x-x:~$
```

<img width="665" height="453" alt="Screenshot 2026-01-14 at 8 58 46 PM" src="https://github.com/user-attachments/assets/abf39f33-2834-4f6f-b6db-32b1a13cc32a" />

---

## Paso 3: Configuración Inicial del Servidor

### 3.1 Actualizar sistema

```bash
sudo apt update
sudo apt upgrade -y
sudo reboot
```

**Nota:** Después del reboot, esperar 1 minuto y reconectar con SSH.

### 3.2 Configurar timezone

```bash
sudo timedatectl set-timezone America/Lima
timedatectl
```

### 3.3 Configurar hostname

```bash
sudo hostnamectl set-hostname wsqk-radio
sudo nano /etc/hosts
```

Agregar:
```
127.0.0.1   wsqk-radio
```

---

## Paso 4: Crear Usuario de Deployment

### 4.1 Crear usuario wsqk_deploy

```bash
# Crear usuario
sudo adduser wsqk_deploy

# Prompt pedirá password - usar uno seguro
# Otros campos (Full Name, etc.) son opcionales

# Agregar a grupo sudo
sudo usermod -aG sudo wsqk_deploy

# Agregar a grupo docker (lo crearemos después)
sudo usermod -aG docker wsqk_deploy
```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 31 06 PM" src="https://github.com/user-attachments/assets/72002084-fb2b-488a-8cd5-e1a978de6faf" />

### 4.2 Configurar SSH para el nuevo usuario

```bash
# Copiar authorized_keys de ubuntu a wsqk_deploy
sudo mkdir -p /home/wsqk_deploy/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/wsqk_deploy/.ssh/
sudo chown -R wsqk_deploy:wsqk_deploy /home/wsqk_deploy/.ssh
sudo chmod 700 /home/wsqk_deploy/.ssh
sudo chmod 600 /home/wsqk_deploy/.ssh/authorized_keys
```

### 4.3 Probar conexión con nuevo usuario

```bash
# En tu máquina local
ssh -i ~/.ssh/wsqk-radio-key.pem wsqk_deploy@44.222.104.105

# Deberías poder conectar y hacer sudo sin password
sudo whoami
# root
```

---

## Paso 5: Configurar Firewall (UFW)

```bash
# Instalar UFW (viene por defecto en Ubuntu)
sudo apt install -y ufw

# Permitir SSH (importante antes de habilitar)
sudo ufw allow 22/tcp comment 'SSH'

# Permitir HTTP
sudo ufw allow 80/tcp comment 'Drupal backend'

# Permitir puerto frontend
sudo ufw allow 3000/tcp comment 'Vue frontend'

# Habilitar firewall
sudo ufw enable

# Verificar reglas
sudo ufw status verbose
```

**Salida esperada:**
```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere         # SSH
80/tcp                     ALLOW IN    Anywhere         # Drupal backend
3000/tcp                   ALLOW IN    Anywhere         # Vue frontend
```

<img width="822" height="540" alt="Screenshot 2026-01-14 at 3 35 35 PM" src="https://github.com/user-attachments/assets/732f7972-696b-464a-8795-dc542288eade" />

---

## Paso 6: Instalar Docker

### 6.1 Instalar Docker Engine

```bash
# Agregar GPG key de Docker
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
  sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Agregar repositorio
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Actualizar e instalar
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verificar instalación
docker --version
docker compose version
```

<img width="665" height="453" alt="Screenshot 2026-01-14 at 9 00 43 PM" src="https://github.com/user-attachments/assets/6add1094-af71-4194-b241-b9c9b46f1f19" />

### 6.2 Configurar permisos Docker

```bash
# Agregar usuario al grupo docker
sudo usermod -aG docker $USER

# Aplicar cambios (logout/login o ejecutar)
newgrp docker

# Verificar que funciona sin sudo
docker ps
```

### 6.3 Habilitar Docker al inicio

```bash
sudo systemctl enable docker
sudo systemctl start docker
sudo systemctl status docker
```

---

## Paso 7: Clonar Repositorio

### 7.1 Instalar Git

```bash
sudo apt install -y git
git --version
```

### 7.2 Clonar proyecto

```bash
cd ~
git clone https://github.com/[usuario]/pt-wsqk-radio.git
cd pt-wsqk-radio

# Verificar estructura
ls -la
```

---

## Paso 8: Configurar Variables de Entorno

### 8.1 Archivo .env principal

```bash
cat > .env << 'EOF'
MYSQL_ROOT_PASSWORD=root_password_2024
MYSQL_DATABASE=wsqk_db
MYSQL_USER=wsqk_user
MYSQL_PASSWORD=wsqk_password_2024
EOF
```

### 8.2 Archivo .env del frontend

```bash
cat > frontend/.env << 'EOF'
VITE_API_URL=http://44.222.104.105
EOF
```

**Importante:** Usar la IP pública del servidor, no localhost.

---

## Paso 9: Levantar Contenedores

### 9.1 Pull de imagen de Docker Hub

```bash
# Asegurarse que docker-compose.yml usa la imagen de Docker Hub
grep "image: adaghost" docker-compose.yml

# Debería mostrar:
#   image: adaghost/wsqk-drupal:latest
```

### 9.2 Levantar servicios

```bash
docker compose up -d --build
```

**Salida esperada:**
```
[+] Running 5/5
 ✔ Network pt-wsqk-radio_wsqk_network  Created
 ✔ Container wsqk_mysql                Started
 ✔ Container wsqk_drupal               Started
 ✔ Container wsqk_nginx                Started
 ✔ Container wsqk_frontend             Started
```

### 9.3 Verificar contenedores

```bash
docker ps

# Ver logs
docker compose logs -f
```

<img width="665" height="453" alt="Screenshot 2026-01-14 at 9 01 20 PM" src="https://github.com/user-attachments/assets/0b3581cf-b3b8-4cc5-bc4b-2ff476439d4a" />

---

## Paso 10: Instalar Drupal y Dependencias

### 10.1 Instalar dependencias de Composer

```bash
docker exec -it wsqk_drupal composer install --no-interaction
```

### 10.2 Configurar base de datos

Drupal puede estar ya instalado si migraste un dump de MySQL. Si es instalación nueva:

```bash
docker exec -it wsqk_drupal vendor/bin/drush site:install standard \
  --site-name="WSQK The Squawk" \
  --account-name=admin \
  --account-pass=admin_secure_password \
  --db-url=mysql://wsqk_user:wsqk_password_2024@mysql/wsqk_db \
  -y
```

### 10.3 Habilitar módulos

```bash
docker exec -it wsqk_drupal vendor/bin/drush en jsonapi -y
docker exec -it wsqk_drupal vendor/bin/drush theme:enable wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush config:set system.theme default wsqk_theme -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

---

## Paso 11: Migrar Base de Datos (Si ya tienes contenido)

### 11.1 Exportar desde local

En tu máquina local:

```bash
# Exportar dump
docker exec wsqk_mysql mysqldump -u wsqk_user -pwsqk_password_2024 wsqk_db > wsqk_db_backup.sql

# Comprimir
gzip wsqk_db_backup.sql
```

### 11.2 Transferir al servidor

```bash
# Desde tu máquina local
scp -i ~/.ssh/wsqk-radio-key.pem wsqk_db_backup.sql.gz wsqk_deploy@44.222.104.105:~/
```

### 11.3 Importar en servidor

```bash
# En el servidor
gunzip wsqk_db_backup.sql.gz

# Importar
docker exec -i wsqk_mysql mysql -u wsqk_user -pwsqk_password_2024 wsqk_db < wsqk_db_backup.sql

# Limpiar caché
docker exec -it wsqk_drupal vendor/bin/drush cr

# Eliminar dump
rm wsqk_db_backup.sql
```

---

## Paso 12: Migrar Archivos de Imágenes

### 12.1 Exportar desde local

En tu máquina local:

```bash
cd drupal/web/sites/default/
tar -czf files_backup.tar.gz files/

# Transferir
scp -i ~/.ssh/wsqk-radio-key.pem files_backup.tar.gz wsqk_deploy@44.222.104.105:~/
```

### 12.2 Importar en servidor

```bash
# En el servidor
cd ~/pt-wsqk-radio/drupal/web/sites/default/

# Si existe carpeta files, hacer backup
mv files files_old

# Extraer
tar -xzf ~/files_backup.tar.gz

# Dar permisos
docker exec -it wsqk_drupal chown -R www-data:www-data /var/www/html/web/sites/default/files
docker exec -it wsqk_drupal chmod -R 755 /var/www/html/web/sites/default/files

# Limpiar
rm ~/files_backup.tar.gz
```

---

## Paso 13: Configurar Drupal para Producción

### 13.1 Actualizar settings.php

```bash
docker exec -it wsqk_drupal nano /var/www/html/web/sites/default/settings.php
```

Agregar al final:

```php
// Base URL configuration
$settings['file_public_base_url'] = 'http://44.222.104.105/sites/default/files';
$base_url = 'http://44.222.104.105';

// Trusted host patterns
$settings['trusted_host_patterns'] = [
  '^44\.222\.104\.105$',
  '^localhost$',
];

// Disable CSS/JS aggregation for initial testing
// $config['system.performance']['css']['preprocess'] = FALSE;
// $config['system.performance']['js']['preprocess'] = FALSE;
```

### 13.2 Limpiar caché

```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

---

## Paso 14: Verificación Final

### 14.1 Checklist

- [ ] Drupal accesible: http://44.222.104.105
- [ ] Drupal admin: http://44.222.104.105/user/login
- [ ] JSON:API responde: http://44.222.104.105/jsonapi
- [ ] Contenido visible: http://44.222.104.105/jsonapi/node/programa
- [ ] Frontend accesible: http://44.222.104.105:3000
- [ ] Imágenes cargan correctamente
- [ ] No errores CORS en console
- [ ] Firewall configurado: `sudo ufw status`
- [ ] Docker auto-start: `sudo systemctl is-enabled docker`

<img width="1175" height="835" alt="Screenshot 2026-01-14 at 9 02 19 PM" src="https://github.com/user-attachments/assets/fd273922-c372-4790-b074-9171afdb11fd" />

### 14.2 Pruebas de API

```bash
# Desde el servidor o tu máquina local
curl http://44.222.104.105/jsonapi/node/programa | jq

# Verificar CORS
curl -I -H "Origin: http://44.222.104.105:3000" \
  http://44.222.104.105/jsonapi/node/programa | grep -i access-control
```

---

## Mantenimiento y Operaciones

### Reiniciar servicios

```bash
# Reiniciar todos
docker compose restart

# Reiniciar uno específico
docker compose restart drupal
docker compose restart frontend
```

### Ver logs

```bash
# Logs en tiempo real
docker compose logs -f

# Solo Drupal
docker compose logs -f drupal

# Solo NGINX
docker compose logs -f nginx
```

### Actualizar código

```bash
cd ~/pt-wsqk-radio

# Pull cambios
git pull origin main

# Reconstruir contenedores
docker compose down
docker compose up -d --build

# Instalar nuevas dependencias si hay
docker exec -it wsqk_drupal composer install

# Limpiar caché
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Backup automático

Crear script de backup:

```bash
nano ~/backup.sh
```

```bash
#!/bin/bash
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_DIR=~/backups/$DATE

mkdir -p $BACKUP_DIR

# Backup MySQL
docker exec wsqk_mysql mysqldump -u wsqk_user -pwsqk_password_2024 wsqk_db | gzip > $BACKUP_DIR/db.sql.gz

# Backup files
tar -czf $BACKUP_DIR/files.tar.gz ~/pt-wsqk-radio/drupal/web/sites/default/files

echo "Backup completed: $BACKUP_DIR"

# Eliminar backups más antiguos de 7 días
find ~/backups -type d -mtime +7 -exec rm -rf {} +
```

```bash
chmod +x ~/backup.sh

# Agregar a crontab (diario a las 2 AM)
crontab -e
```

```
0 2 * * * /home/wsqk_deploy/backup.sh
```

---

## Problemas Conocidos y Soluciones

### Problema: Contenedores se detienen después de reboot

**Solución:** Agregar restart policy:

```yaml
# docker-compose.yml
services:
  nginx:
    restart: unless-stopped
  drupal:
    restart: unless-stopped
  mysql:
    restart: unless-stopped
  frontend:
    restart: unless-stopped
```

### Problema: Out of memory en t2.micro

**Síntomas:** Contenedores se detienen aleatoriamente

**Solución 1:** Upgrade a t2.small (2GB RAM)

**Solución 2:** Configurar swap

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### Problema: Docker Hub rate limit

**Error:** `You have reached your pull rate limit`

**Solución:** Login en Docker Hub

```bash
docker login
# Ingresar username y password de Docker Hub
```

---

## Monitoreo

### Ver uso de recursos

```bash
# CPU y memoria por contenedor
docker stats

# Espacio en disco
df -h

# Logs de sistema
sudo journalctl -u docker -f
```

[Captura: docker stats mostrando uso de recursos]

---

## URLs Finales

| Servicio | URL | Descripción |
|----------|-----|-------------|
| Drupal Backend | http://44.222.104.105 | Tema wsqk_theme |
| Drupal Admin | http://44.222.104.105/user/login | Panel de administración |
| JSON:API | http://44.222.104.105/jsonapi | API REST |
| Frontend Vue | http://44.222.104.105:3000 | SPA para usuarios finales |

---

*Última actualización: Enero 2026*
