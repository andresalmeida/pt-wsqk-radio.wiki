# Content Types

Esta página documenta los tres Content Types personalizados creados para WSQK The Squawk: **Programa**, **Conductor** y **Noticia**.

---

## Diagrama de Relaciones

```mermaid
erDiagram
    PROGRAMA {
        int nid PK
        string title "Nombre del programa"
        text body "Descripción del show"
        string field_horario "Horario de transmisión"
        file field_imagen "Imagen del programa"
        datetime created
        datetime changed
    }
    
    CONDUCTOR {
        int nid PK
        string title "Nombre del conductor"
        text body "Biografía"
        file field_foto "Foto del conductor"
        string field_redes_sociales "Handle de redes"
        datetime created
        datetime changed
    }
    
    NOTICIA {
        int nid PK
        string title "Titular"
        text body "Contenido completo"
        file field_imagen "Imagen destacada"
        datetime created
        datetime changed
    }
```

---

## Content Type: Programa

### Descripción

Representa los shows de radio transmitidos por WSQK. Cada programa tiene un nombre, descripción, horario y una imagen promocional.

### Campos

| Campo | Machine Name | Tipo | Requerido | Descripción |
|-------|--------------|------|-----------|-------------|
| Título | `title` | Text (plain) | ✅ | Nombre del programa |
| Descripción | `body` | Text (formatted, long) | ✅ | Descripción del show, historia, etc. |
| Horario | `field_horario` | Text (plain) | ✅ | Días y horario de transmisión |
| Imagen | `field_imagen` | Image | ✅ | Imagen promocional del programa |

### Creación vía UI

1. Ve a `/admin/structure/types/add`
2. Completa:
   - **Name:** Programa
   - **Machine name:** `programa` (se genera automáticamente)
   - **Description:** "Shows de radio transmitidos por WSQK"

<img width="1083" height="727" alt="Screenshot 2026-01-14 at 8 21 18 PM" src="https://github.com/user-attachments/assets/5e011b3f-ab77-4799-9931-c7cb4ea88533" />

3. Guarda el content type

4. Agrega campos personalizados:

**Campo: Horario**
- `/admin/structure/types/manage/programa/fields/add-field`
- **Field type:** Text (plain)
- **Label:** Horario
- **Machine name:** `field_horario`
- **Help text:** "Ejemplo: Lunes a Viernes, 6:00 AM - 10:00 AM"
- **Required:** Yes

**Campo: Imagen**
- `/admin/structure/types/manage/programa/fields/add-field`
- **Field type:** Image
- **Label:** Imagen
- **Machine name:** `field_imagen`
- **Allowed file extensions:** `png gif jpg jpeg`
- **Maximum upload size:** 10 MB
- **Maximum image resolution:** 1920x1080
- **Minimum image resolution:** 400x300

<img width="1083" height="727" alt="Screenshot 2026-01-14 at 8 21 41 PM" src="https://github.com/user-attachments/assets/94613095-2b88-4e2a-ae5d-4e1bec87c0fa" />

### JSON:API Endpoint

```
GET /jsonapi/node/programa
```

**Respuesta de ejemplo:**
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
        "title": "The Morning Squawk",
        "created": "2026-01-14T02:03:37+00:00",
        "changed": "2026-01-14T10:22:15+00:00",
        "body": {
          "value": "<p>El show matutino más escuchado de Hawkins. Noticias locales, música y el mejor café de la mañana.</p>",
          "format": "basic_html",
          "processed": "<p>El show matutino más escuchado de Hawkins...</p>"
        },
        "field_horario": "Lunes a Viernes, 6:00 AM - 10:00 AM"
      },
      "relationships": {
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
        "uri": {
          "value": "public://2026-01/morning-squawk.jpg",
          "url": "/sites/default/files/2026-01/morning-squawk.jpg"
        }
      }
    }
  ]
}
```

### Contenido de Ejemplo

**The Morning Squawk**
```
Título: The Morning Squawk
Descripción: El show matutino más escuchado de Hawkins. Noticias locales, 
             música y el mejor café de la mañana.
Horario: Lunes a Viernes, 6:00 AM - 10:00 AM
Imagen: morning-squawk.jpg
```

**Night Owl Radio**
```
Título: Night Owl Radio
Descripción: Música y misterio después de medianoche. El soundtrack perfecto 
             para las noches de Hawkins.
Horario: Lunes a Sábado, 10:00 PM - 2:00 AM
Imagen: night-owl.jpg
```

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 22 12 PM" src="https://github.com/user-attachments/assets/ad5271a4-00d8-452e-953a-5afd79ae2666" />

---

## Content Type: Conductor

### Descripción

Representa a los locutores/DJs de la radio. Cada conductor tiene biografía, foto y sus redes sociales.

### Campos

| Campo | Machine Name | Tipo | Requerido | Descripción |
|-------|--------------|------|-----------|-------------|
| Título | `title` | Text (plain) | ✅ | Nombre del conductor |
| Biografía | `body` | Text (formatted, long) | ✅ | Historia, experiencia, intereses |
| Foto | `field_foto` | Image | ✅ | Foto del conductor |
| Redes Sociales | `field_redes_sociales` | Text (plain) | ✅ | Handle de redes (Twitter, Instagram, etc.) |

### Creación vía UI

1. Ve a `/admin/structure/types/add`
2. Completa:
   - **Name:** Conductor
   - **Machine name:** `conductor`
   - **Description:** "Locutores y DJs de WSQK"

3. Agrega campos:

**Campo: Foto**
- **Field type:** Image
- **Label:** Foto
- **Machine name:** `field_foto`
- **Required:** No
- **File settings:** Similar a Imagen de Programa

**Campo: Redes Sociales**
- **Field type:** Text (plain)
- **Label:** Redes Sociales
- **Machine name:** `field_redes_sociales`
- **Help text:** "Ejemplo: @eddie_munson"
- **Required:** No

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 23 00 PM" src="https://github.com/user-attachments/assets/f9e0dc5a-d8a4-4e4c-a0de-fd8d47190936" />

### JSON:API Endpoint

```
GET /jsonapi/node/conductor
```

**Respuesta de ejemplo:**
```json
{
  "data": [
    {
      "type": "node--conductor",
      "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "attributes": {
        "title": "Eddie Munson",
        "body": {
          "value": "<p>Líder del Hellfire Club y DJ de rock. Especialista en heavy metal y D&D.</p>"
        },
        "field_redes_sociales": "@eddie_the_freak"
      },
      "relationships": {
        "field_foto": {
          "data": {
            "type": "file--file",
            "id": "file-uuid-here"
          }
        }
      }
    }
  ]
}
```

### Contenido de Ejemplo

**Eddie Munson**
```
Título: Eddie Munson
Biografía: Líder del Hellfire Club y DJ de rock. Especialista en heavy metal, 
           Dungeons & Dragons, y cultura alternativa de los 80s.
Foto: eddie-munson.jpg
Redes: @eddie_the_freak
```

**Robin Buckley**
```
Título: Robin Buckley
Biografía: Experta en música indie y cultura pop. Políglota y amante del cine 
           francés. Toca el saxofón en su tiempo libre.
Foto: robin-buckley.jpg
Redes: @robin_buckley
```

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 23 20 PM" src="https://github.com/user-attachments/assets/f3a7c539-f3d9-44f3-9416-836cd0cdc155" />

---

## Content Type: Noticia

### Descripción

Noticias locales de Hawkins. Eventos, anuncios y novedades de la comunidad.

### Campos

| Campo | Machine Name | Tipo | Requerido | Descripción |
|-------|--------------|------|-----------|-------------|
| Título | `title` | Text (plain) | ✅ | Titular de la noticia |
| Contenido | `body` | Text (formatted, long) | ✅ | Cuerpo completo de la noticia |
| Imagen | `field_imagen` | Image | ❌ | Imagen destacada |

### Creación vía UI

1. Ve a `/admin/structure/types/add`
2. Completa:
   - **Name:** Noticia
   - **Machine name:** `noticia`
   - **Description:** "Noticias locales de Hawkins"

3. Agrega campo:

**Campo: Imagen**
- Similar configuración que en Programa
- **Machine name:** `field_imagen`

### Configuración Adicional

#### Habilitar fecha de publicación en vista

1. Ve a `/admin/structure/types/manage/noticia/display`
2. Arrastra el campo "Authored on" al área visible
3. Configura formato de fecha: "Medium" o "Custom"

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 24 27 PM" src="https://github.com/user-attachments/assets/7f96d56b-2d6e-4fda-86dd-9dca043d2161" />

### JSON:API Endpoint

```
GET /jsonapi/node/noticia
```

**Respuesta de ejemplo:**
```json
{
  "data": [
    {
      "type": "node--noticia",
      "id": "noticia-uuid",
      "attributes": {
        "title": "Extrañas luces vistas sobre el laboratorio de Hawkins",
        "created": "2026-01-14T03:45:22+00:00",
        "body": {
          "value": "<p>Residentes reportan actividad inusual...</p>"
        }
      },
      "relationships": {
        "field_imagen": {
          "data": {
            "type": "file--file",
            "id": "imagen-uuid"
          }
        }
      }
    }
  ]
}
```

### Contenido de Ejemplo

**Noticia 1**
```
Título: Extrañas luces vistas sobre el laboratorio de Hawkins
Contenido: Residentes de Hawkins reportan actividad inusual en el 
           antiguo laboratorio. Autoridades locales investigan.
Imagen: laboratorio-luces.jpg
Fecha: Enero 14, 2026
```

**Noticia 2**
```
Título: El Hellfire Club gana torneo regional de D&D
Contenido: El grupo liderado por Eddie Munson se corona campeón 
           en la competencia de Dungeons & Dragons más grande del estado.
Imagen: hellfire-trophy.jpg
Fecha: Enero 13, 2026
```

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 24 53 PM" src="https://github.com/user-attachments/assets/0a6e18fd-3d59-4693-ac21-079425c45722" />

---

## Configuración de Permisos

### Permisos de Usuario Anónimo (API Pública)

Para que la API JSON funcione sin autenticación:

1. Ve a `/admin/people/permissions`
2. Busca "View published content"
3. Marca el checkbox para "Anonymous user"
4. Guarda permisos

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 27 00 PM" src="https://github.com/user-attachments/assets/68c7355b-ab26-49eb-accf-0dc24eb33ec9" />

### Roles Personalizados

**Editor de Contenido:**
```
Permisos:
- Create new Programa content
- Edit own Programa content
- Create new Conductor content
- Edit own Conductor content
- Create new Noticia content
- Edit own Noticia content
- Use the administration toolbar
```

**Administrador de Radio:**
```
Permisos:
- Todos los permisos de Editor
- Delete any Programa content
- Delete any Conductor content
- Delete any Noticia content
- Administer content types
```

---

## Exportar/Importar Configuración

### Exportar Content Types

```bash
# Exportar toda la configuración
docker exec -it wsqk_drupal vendor/bin/drush config:export -y

# Archivos generados en:
# drupal/config/sync/
```

**Archivos relevantes generados:**
- `node.type.programa.yml`
- `node.type.conductor.yml`
- `node.type.noticia.yml`
- `field.storage.node.field_horario.yml`
- `field.field.node.programa.field_horario.yml`
- etc.

### Importar en otro ambiente

```bash
# Importar configuración
docker exec -it wsqk_drupal vendor/bin/drush config:import -y
docker exec -it wsqk_drupal vendor/bin/drush cr
```

---

## Validación de Campos

### Validaciones implementadas

**Imagen (todas):**
- Formatos permitidos: PNG, GIF, JPG, JPEG
- Tamaño máximo: 10 MB
- Resolución mínima: 400x300
- Resolución máxima: 1920x1080

**Horario (Programa):**
- Campo de texto libre
- Pattern sugerido: "Días, HH:MM AM/PM - HH:MM AM/PM"
- Ejemplo: "Lunes a Viernes, 6:00 AM - 10:00 AM"

**Redes Sociales (Conductor):**
- Campo de texto libre
- Pattern sugerido: "@username"

### Agregar validación personalizada (opcional)

Para validar formato de horario con expresiones regulares:

```php
// En un módulo custom o mediante hook_form_alter()
function wsqk_custom_form_node_programa_form_alter(&$form, &$form_state, $form_id) {
  $form['field_horario']['widget'][0]['value']['#element_validate'][] = 'wsqk_validate_horario';
}

function wsqk_validate_horario($element, &$form_state) {
  $value = $element['#value'];
  $pattern = '/^[A-Za-z\s]+,\s\d{1,2}:\d{2}\s(AM|PM)\s-\s\d{1,2}:\d{2}\s(AM|PM)$/';
  
  if (!preg_match($pattern, $value)) {
    form_error($element, t('El horario debe seguir el formato: "Lunes a Viernes, 6:00 AM - 10:00 AM"'));
  }
}
```

---

## Migración de Datos

### Importar contenido desde CSV

Si tienes contenido en CSV, puedes usar el módulo Migrate:

```bash
# Instalar módulo
docker exec -it wsqk_drupal composer require drupal/migrate_plus drupal/migrate_tools
docker exec -it wsqk_drupal vendor/bin/drush en migrate_plus migrate_tools -y
```

**Ejemplo de CSV para Programas:**
```csv
title,body,field_horario,field_imagen
"The Morning Squawk","El show matutino más escuchado","Lunes a Viernes, 6:00 AM - 10:00 AM","morning.jpg"
"Night Owl Radio","Música y misterio después de medianoche","Lunes a Sábado, 10:00 PM - 2:00 AM","night.jpg"
```

---

## Troubleshooting

### Problema: Campo personalizado no aparece en JSON:API

**Causa:** El campo no está habilitado para JSON:API

**Solución:**
1. Ve a `/admin/config/services/jsonapi/resource_types`
2. Encuentra el content type
3. Verifica que todos los campos estén habilitados

### Problema: Imágenes no se cargan en el frontend

**Causa:** URL de imagen relativa sin dominio base

**Solución:** Ver [Troubleshooting](Troubleshooting.md) - sección "Imágenes no cargan"

### Problema: No puedo crear contenido

**Causa:** Permisos insuficientes

**Solución:**
```bash
# Verificar permisos
docker exec -it wsqk_drupal vendor/bin/drush user:role:add editor admin

# O agregar permisos vía UI en /admin/people/permissions
```

---

## Próximos Pasos

- [Tema Personalizado](Tema-Personalizado.md) - Cómo se muestra el contenido en Drupal
- [API Configuration](API-Configuration.md) - Configuración de JSON:API
- [Frontend Vue.js](Frontend-Vue.md) - Cómo consume el frontend estos content types

---

*Última actualización: Enero 2026*
