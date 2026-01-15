# Tema Personalizado de Drupal

Esta página documenta el tema personalizado `wsqk_theme` creado para la interfaz administrativa de Drupal, incluyendo configuración, estructura, personalización y estilos aplicados.

---

## ¿Por Qué Un Tema Personalizado?

### Razones

1. **Identidad Visual:** Aplicar los colores y estilo de la marca WSQK Radio
2. **Experiencia Admin:** Mejorar la UX para editores de contenido
3. **Personalización:** Layouts específicos para los content types (Programa, Conductor, Noticia)
4. **Aprendizaje:** Demostrar conocimientos de theming en Drupal
5. **Control Total:** No depender de temas contrib que pueden tener features innecesarias

### Alternativas Consideradas

| Tema | Ventaja | Desventaja | Decisión |
|------|---------|------------|----------|
| **Bartik** | Incluido en core | Deprecado en Drupal 9+ | ❌ |
| **Olivero** | Nuevo tema por defecto | Difícil personalizar | ❌ |
| **Claro** | Tema admin moderno | Solo para backend | Usado para admin |
| **Bootstrap** | Framework popular | Pesado, overkill | ❌ |
| **Custom** | Control total | Más trabajo | ✅ Elegido |

**Decisión:** Tema custom para frontend (aunque es headless), Claro para admin.

---

## Estructura del Tema

```
drupal/web/themes/custom/wsqk_theme/
├── wsqk_theme.info.yml          # Configuración del tema
├── wsqk_theme.libraries.yml     # CSS y JS assets
├── wsqk_theme.theme             # Preprocess functions (PHP)
├── logo.svg                     # Logo de WSQK Radio
├── screenshot.png               # Preview del tema
├── css/
│   ├── style.css                # Estilos principales
│   ├── layout.css               # Grid y layouts
│   └── components.css           # Componentes reutilizables
├── js/
│   └── scripts.js               # JavaScript custom
└── templates/
    ├── page--front.html.twig    # Template homepage
    ├── node--programa.html.twig # Template para Programas
    ├── node--conductor.html.twig
    ├── node--noticia.html.twig
    └── block--system-branding-block.html.twig
```
---

## Archivo de Configuración (wsqk_theme.info.yml)

```yaml
name: 'WSQK Theme'
type: theme
description: 'Tema personalizado para WSQK 95.7 FM - The Squawk Radio'
package: Custom
core_version_requirement: ^10

base theme: stable9

regions:
  header: Header
  primary_menu: 'Primary menu'
  secondary_menu: 'Secondary menu'
  page_top: 'Page top'
  page_bottom: 'Page bottom'
  highlighted: Highlighted
  breadcrumb: Breadcrumb
  content: Content
  sidebar_first: 'Sidebar first'
  sidebar_second: 'Sidebar second'
  footer: Footer

libraries:
  - wsqk_theme/global-styling
  - wsqk_theme/global-scripts

# Deshabilitar caché en desarrollo
# settings:
#   twig_debug: true
#   twig_auto_reload: true
#   twig_cache: false
```

### Explicación de Configuración

| Campo | Valor | Propósito |
|-------|-------|-----------|
| `name` | WSQK Theme | Nombre visible en /admin/appearance |
| `type` | theme | Indica que es un tema (no módulo) |
| `core_version_requirement` | ^10 | Compatible con Drupal 10.x |
| `base theme` | stable9 | Hereda de tema base estable |
| `regions` | header, content, footer... | Regiones disponibles para bloques |
| `libraries` | global-styling, global-scripts | Assets CSS/JS a cargar |

---

## Definición de Libraries (wsqk_theme.libraries.yml)

```yaml
global-styling:
  version: 1.0
  css:
    theme:
      css/style.css: {}
      css/layout.css: {}
      css/components.css: {}

global-scripts:
  version: 1.0
  js:
    js/scripts.js: {}
  dependencies:
    - core/drupal
    - core/jquery

# Library específica para programas
programa-styling:
  version: 1.0
  css:
    theme:
      css/programa.css: {}
```

### Cargar Library Condicionalmente

En `wsqk_theme.theme`:

```php
<?php

/**
 * Implements hook_preprocess_page().
 */
function wsqk_theme_preprocess_page(&$variables) {
  // Cargar library solo en páginas de programa
  $node = \Drupal::routeMatch()->getParameter('node');
  if ($node && $node->bundle() == 'programa') {
    $variables['#attached']['library'][] = 'wsqk_theme/programa-styling';
  }
}
```

---

## Estilos CSS

### css/style.css (Principales)

```css
/**
 * WSQK Theme - Estilos Principales
 */

:root {
  --color-primary: #667eea;
  --color-secondary: #764ba2;
  --color-accent: #f093fb;
  --color-dark: #2d3748;
  --color-light: #f7fafc;
  --color-text: #4a5568;
  --font-body: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  --font-heading: 'Poppins', sans-serif;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: var(--font-body);
  color: var(--color-text);
  line-height: 1.6;
  background: var(--color-light);
}

h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-heading);
  color: var(--color-dark);
  margin-bottom: 1rem;
}

h1 {
  font-size: 3rem;
  font-weight: 700;
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

h2 {
  font-size: 2.5rem;
  font-weight: 600;
}

h3 {
  font-size: 1.8rem;
}

a {
  color: var(--color-primary);
  text-decoration: none;
  transition: color 0.3s;
}

a:hover {
  color: var(--color-secondary);
  text-decoration: underline;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 1rem;
}

/* Header */
.site-header {
  background: linear-gradient(135deg, var(--color-primary), var(--color-secondary));
  color: white;
  padding: 2rem 0;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.site-branding {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.site-logo {
  width: 80px;
  height: 80px;
}

.site-name {
  font-size: 2rem;
  margin: 0;
  color: white;
}

.site-slogan {
  font-size: 1rem;
  opacity: 0.9;
}

/* Navigation */
.main-navigation {
  background: var(--color-dark);
  padding: 1rem 0;
}

.main-navigation ul {
  list-style: none;
  display: flex;
  gap: 2rem;
  margin: 0;
}

.main-navigation a {
  color: white;
  padding: 0.5rem 1rem;
  border-radius: 4px;
  transition: background 0.3s;
}

.main-navigation a:hover {
  background: var(--color-primary);
  text-decoration: none;
}

/* Content */
.main-content {
  padding: 3rem 0;
}

/* Cards */
.card {
  background: white;
  border-radius: 12px;
  padding: 2rem;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 12px rgba(0,0,0,0.15);
}

/* Buttons */
.btn {
  display: inline-block;
  padding: 0.75rem 1.5rem;
  background: var(--color-primary);
  color: white;
  border-radius: 8px;
  font-weight: 600;
  transition: background 0.3s;
}

.btn:hover {
  background: var(--color-secondary);
  text-decoration: none;
}

/* Footer */
.site-footer {
  background: var(--color-dark);
  color: white;
  padding: 3rem 0 1rem;
  margin-top: 4rem;
}

.footer-content {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-bottom: 2rem;
}

.footer-bottom {
  text-align: center;
  padding-top: 2rem;
  border-top: 1px solid rgba(255,255,255,0.1);
  opacity: 0.7;
}

/* Responsive */
@media (max-width: 768px) {
  h1 {
    font-size: 2rem;
  }
  
  .main-navigation ul {
    flex-direction: column;
    gap: 0.5rem;
  }
  
  .footer-content {
    grid-template-columns: 1fr;
  }
}
```

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 41 12 PM" src="https://github.com/user-attachments/assets/cbe4d5dc-bf0b-4d48-8766-18430f27cc41" />

### css/layout.css (Grid Layouts)

```css
/**
 * Layout Grid Systems
 */

.grid {
  display: grid;
  gap: 2rem;
}

.grid-2 {
  grid-template-columns: repeat(2, 1fr);
}

.grid-3 {
  grid-template-columns: repeat(3, 1fr);
}

.grid-4 {
  grid-template-columns: repeat(4, 1fr);
}

.grid-auto {
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
}

/* Flexbox utilities */
.flex {
  display: flex;
}

.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.flex-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

/* Spacing utilities */
.mt-1 { margin-top: 0.5rem; }
.mt-2 { margin-top: 1rem; }
.mt-3 { margin-top: 1.5rem; }
.mt-4 { margin-top: 2rem; }

.mb-1 { margin-bottom: 0.5rem; }
.mb-2 { margin-bottom: 1rem; }
.mb-3 { margin-bottom: 1.5rem; }
.mb-4 { margin-bottom: 2rem; }

.p-1 { padding: 0.5rem; }
.p-2 { padding: 1rem; }
.p-3 { padding: 1.5rem; }
.p-4 { padding: 2rem; }
```

### css/components.css (Componentes)

```css
/**
 * Reusable Components
 */

/* Badge */
.badge {
  display: inline-block;
  padding: 0.25rem 0.75rem;
  background: var(--color-primary);
  color: white;
  border-radius: 20px;
  font-size: 0.875rem;
  font-weight: 600;
}

/* Alert */
.alert {
  padding: 1rem 1.5rem;
  border-radius: 8px;
  margin-bottom: 1rem;
}

.alert-success {
  background: #d4edda;
  color: #155724;
  border: 1px solid #c3e6cb;
}

.alert-error {
  background: #f8d7da;
  color: #721c24;
  border: 1px solid #f5c6cb;
}

/* Loading Spinner */
.spinner {
  border: 4px solid rgba(0,0,0,0.1);
  border-left-color: var(--color-primary);
  border-radius: 50%;
  width: 40px;
  height: 40px;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

/* Image with overlay */
.image-overlay {
  position: relative;
  overflow: hidden;
  border-radius: 12px;
}

.image-overlay img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s;
}

.image-overlay:hover img {
  transform: scale(1.1);
}

.image-overlay-content {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  padding: 1.5rem;
  background: linear-gradient(transparent, rgba(0,0,0,0.8));
  color: white;
}
```

---

## Templates Twig

### templates/page--front.html.twig (Homepage)

```twig
{#
/**
 * Template para la página de inicio
 */
#}
<div class="front-page">
  <header class="site-header">
    {{ page.header }}
    
    <div class="hero-section">
      <div class="container">
        <h1>WSQK 95.7 FM - The Squawk</h1>
        <p class="hero-tagline">La voz de Hawkins, Indiana</p>
        <a href="/programas" class="btn btn-hero">Ver Programación</a>
      </div>
    </div>
  </header>

  {% if page.highlighted %}
    <div class="highlighted">
      <div class="container">
        {{ page.highlighted }}
      </div>
    </div>
  {% endif %}

  <main class="main-content">
    <div class="container">
      {{ page.content }}
    </div>
  </main>

  <footer class="site-footer">
    {{ page.footer }}
  </footer>
</div>
```

### templates/node--programa.html.twig

```twig
{#
/**
 * Template para nodos de tipo Programa
 */
#}
<article class="node node--programa">
  <div class="node-content">
    
    {% if content.field_imagen %}
      <div class="programa-image">
        {{ content.field_imagen }}
      </div>
    {% endif %}

    <div class="programa-info">
      <h1>{{ label }}</h1>
      
      {% if content.field_horario %}
        <div class="programa-horario">
          <span class="icon">📅</span>
          {{ content.field_horario }}
        </div>
      {% endif %}

      <div class="programa-description">
        {{ content.body }}
      </div>

      <div class="programa-meta">
        <span class="meta-item">
          Publicado: {{ node.created.value|date('d/m/Y') }}
        </span>
      </div>
    </div>

  </div>
</article>

<style>
.node--programa {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.node-content {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 2rem;
}

.programa-image {
  height: 400px;
}

.programa-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.programa-info {
  padding: 2rem;
}

.programa-horario {
  display: inline-block;
  padding: 0.5rem 1rem;
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
  border-radius: 20px;
  margin-bottom: 1.5rem;
  font-weight: 600;
}

.programa-meta {
  margin-top: 2rem;
  padding-top: 1rem;
  border-top: 1px solid #e2e8f0;
  color: #718096;
  font-size: 0.875rem;
}
</style>
```

### templates/node--conductor.html.twig

```twig
{#
/**
 * Template para nodos de tipo Conductor
 */
#}
<article class="node node--conductor">
  <div class="conductor-card">
    
    {% if content.field_foto %}
      <div class="conductor-photo">
        {{ content.field_foto }}
      </div>
    {% endif %}

    <div class="conductor-info">
      <h1>{{ label }}</h1>
      
      <div class="conductor-bio">
        {{ content.body }}
      </div>
    </div>

  </div>
</article>

<style>
.node--conductor {
  background: white;
  border-radius: 12px;
  padding: 3rem;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  text-align: center;
}

.conductor-photo {
  margin-bottom: 2rem;
}

.conductor-photo img {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid #667eea;
}

.conductor-info h1 {
  margin-bottom: 1rem;
}

.conductor-bio {
  max-width: 600px;
  margin: 0 auto;
  color: #4a5568;
  line-height: 1.8;
}
</style>
```

---

## JavaScript (js/scripts.js)

```javascript
/**
 * WSQK Theme JavaScript
 */

(function (Drupal, $) {
  'use strict';

  Drupal.behaviors.wsqkTheme = {
    attach: function (context, settings) {
      
      // Smooth scroll para anchors
      $('a[href^="#"]', context).once('smooth-scroll').on('click', function(e) {
        const target = $(this.getAttribute('href'));
        if (target.length) {
          e.preventDefault();
          $('html, body').animate({
            scrollTop: target.offset().top - 100
          }, 800);
        }
      });

      // Mobile menu toggle
      $('.mobile-menu-toggle', context).once('mobile-menu').on('click', function() {
        $('.main-navigation').toggleClass('is-open');
      });

      // Lazy loading de imágenes
      if ('IntersectionObserver' in window) {
        const imageObserver = new IntersectionObserver((entries, observer) => {
          entries.forEach(entry => {
            if (entry.isIntersecting) {
              const img = entry.target;
              img.src = img.dataset.src;
              img.classList.remove('lazy');
              observer.unobserve(img);
            }
          });
        });

        document.querySelectorAll('img.lazy').forEach(img => {
          imageObserver.observe(img);
        });
      }

      // Console log para debugging
      console.log('WSQK Theme loaded');
    }
  };

})(Drupal, jQuery);
```

---

## Preprocess Functions (wsqk_theme.theme)

```php
<?php

/**
 * @file
 * Functions to support theming in the WSQK theme.
 */

use Drupal\Core\Url;

/**
 * Implements hook_preprocess_HOOK() for page templates.
 */
function wsqk_theme_preprocess_page(&$variables) {
  // Agregar clases CSS basadas en ruta
  $route_name = \Drupal::routeMatch()->getRouteName();
  $variables['attributes']['class'][] = 'page-' . str_replace('.', '-', $route_name);

  // Agregar variables custom
  $variables['site_slogan'] = 'La voz de Hawkins, Indiana';
}

/**
 * Implements hook_preprocess_HOOK() for node templates.
 */
function wsqk_theme_preprocess_node(&$variables) {
  $node = $variables['node'];
  
  // Formato de fecha legible
  $variables['formatted_date'] = \Drupal::service('date.formatter')
    ->format($node->getCreatedTime(), 'custom', 'd/m/Y H:i');
  
  // Agregar clase CSS por bundle
  $variables['attributes']['class'][] = 'node--type-' . $node->bundle();
  
  // Para programas, agregar clase si tiene imagen
  if ($node->bundle() == 'programa' && $node->hasField('field_imagen') && !$node->get('field_imagen')->isEmpty()) {
    $variables['attributes']['class'][] = 'has-image';
  }
}

/**
 * Implements hook_preprocess_HOOK() for block templates.
 */
function wsqk_theme_preprocess_block(&$variables) {
  // Agregar ID del bloque como clase
  if (isset($variables['elements']['#id'])) {
    $variables['attributes']['class'][] = 'block-' . $variables['elements']['#id'];
  }
}

/**
 * Implements hook_theme_suggestions_HOOK_alter() for page templates.
 */
function wsqk_theme_theme_suggestions_page_alter(array &$suggestions, array $variables) {
  // Agregar sugerencia para front page
  if (\Drupal::service('path.matcher')->isFrontPage()) {
    $suggestions[] = 'page__front';
  }
  
  // Agregar sugerencia por content type
  if ($node = \Drupal::routeMatch()->getParameter('node')) {
    $suggestions[] = 'page__node__' . $node->bundle();
  }
}

/**
 * Implements hook_theme_suggestions_HOOK_alter() for node templates.
 */
function wsqk_theme_theme_suggestions_node_alter(array &$suggestions, array $variables) {
  $node = $variables['elements']['#node'];
  $view_mode = $variables['elements']['#view_mode'];
  
  // Agregar sugerencia por bundle y view mode
  $suggestions[] = 'node__' . $node->bundle() . '__' . $view_mode;
}
```

---

## Activar el Tema

### Vía UI (Drupal Admin)

1. Login: http://localhost/user/login
2. Ve a: `/admin/appearance`
3. Encuentra "WSQK Theme"
4. Click "Install and set as default"

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 42 14 PM" src="https://github.com/user-attachments/assets/01ad8de4-1dd2-4cc8-a268-4b459de41609" />

### Vía Drush

```bash
# Listar temas disponibles
docker exec -it wsqk_drupal vendor/bin/drush theme:list

# Instalar tema
docker exec -it wsqk_drupal vendor/bin/drush theme:enable wsqk_theme

# Establecer como tema por defecto
docker exec -it wsqk_drupal vendor/bin/drush config:set system.theme default wsqk_theme

# Limpiar caché
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Verificar Tema Activo

```bash
docker exec -it wsqk_drupal vendor/bin/drush config:get system.theme

# Salida esperada:
# 'system.theme:default': wsqk_theme
```

---

## Configuración de Tema Admin (Claro)

Para mantener Claro en la interfaz administrativa:

```bash
# Instalar Claro como tema admin
docker exec -it wsqk_drupal vendor/bin/drush theme:enable claro
docker exec -it wsqk_drupal vendor/bin/drush config:set system.theme admin claro
```

**Resultado:**
- Frontend: `wsqk_theme`
- Backend: `claro`

<img width="1083" height="788" alt="Screenshot 2026-01-14 at 8 42 38 PM" src="https://github.com/user-attachments/assets/a47d0558-1732-4397-97dd-e35fc05c9b6c" />

---

## Debugging del Tema

### Habilitar Twig Debug

Editar `settings.php`:

```php
$settings['twig_debug'] = TRUE;
$settings['twig_auto_reload'] = TRUE;
$settings['twig_cache'] = FALSE;
```

```bash
docker exec -it wsqk_drupal nano /var/www/html/web/sites/default/settings.php
```

**Agregar al final:**

```php
// Development settings
if (file_exists($app_root . '/' . $site_path . '/settings.local.php')) {
  include $app_root . '/' . $site_path . '/settings.local.php';
}

$settings['twig_debug'] = TRUE;
$settings['twig_auto_reload'] = TRUE;
$settings['cache']['bins']['render'] = 'cache.backend.null';
$settings['cache']['bins']['page'] = 'cache.backend.null';
$settings['cache']['bins']['dynamic_page_cache'] = 'cache.backend.null';
```

**Limpiar caché:**
```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

### Inspeccionar Templates

Con Twig Debug habilitado, el HTML incluye comentarios:

```html
<!-- THEME DEBUG -->
<!-- THEME HOOK: 'node' -->
<!-- FILE NAME SUGGESTIONS:
   * node--programa--full.html.twig
   * node--programa.html.twig
   x node--full.html.twig
   * node.html.twig
-->
<!-- BEGIN OUTPUT from 'themes/custom/wsqk_theme/templates/node--programa.html.twig' -->
...
<!-- END OUTPUT from 'themes/custom/wsqk_theme/templates/node--programa.html.twig' -->
```

---

## Troubleshooting

### Problema: Cambios CSS no se aplican

**Causa:** Caché de Drupal

**Solución:**
```bash
docker exec -it wsqk_drupal vendor/bin/drush cr
```

O deshabilitar caché en desarrollo (ver sección Debugging).

### Problema: Template Twig no se encuentra

**Checklist:**
1. ¿Nombre correcto? `node--programa.html.twig`
2. ¿En carpeta templates/? `themes/custom/wsqk_theme/templates/`
3. ¿Caché limpiada? `drush cr`
4. ¿Twig debug habilitado? Verificar HTML source

### Problema: JavaScript no funciona

**Verificar:**
1. Library definida en `wsqk_theme.libraries.yml`
2. Library cargada en `wsqk_theme.info.yml`
3. Ruta correcta: `js/scripts.js`
4. Console del navegador para errores

### Problema: Imágenes no cargan

**Verificar:**
```bash
# Permisos del tema
docker exec -it wsqk_drupal ls -la /var/www/html/web/themes/custom/wsqk_theme

# Debe ser readable
chmod -R 755 drupal/web/themes/custom/wsqk_theme
```

---

## Mejoras Futuras

### Implementaciones Posibles

1. **Subtheme:** Crear subtheme de Bootstrap o Foundation
2. **Pattern Lab:** Integrar con Atomic Design
3. **Sass/Less:** Usar preprocesador CSS
4. **TypeScript:** Reescribir scripts.js en TS
5. **Storybook:** Documentar componentes
6. **Webpack:** Bundler moderno para assets
7. **PostCSS:** Autoprefixer y optimizaciones

---

## Recursos

### Documentación Oficial

- [Theming Drupal](https://www.drupal.org/docs/theming-drupal)
- [Twig Templates](https://www.drupal.org/docs/theming-drupal/twig-in-drupal)
- [Create a Theme](https://www.drupal.org/docs/develop/theming-drupal/creating-a-custom-theme)

### Herramientas

- Drupal Console: `drupal generate:theme`
- Twig Xdebug: Breakpoints en templates
- Browser DevTools: Inspeccionar CSS aplicado

---

## Próximos Pasos

- [Arquitectura del Sistema](Arquitectura-del-Sistema.md) - Visión general
- [Frontend Vue.js](Frontend-Vue.md) - Frontend headless
- [Troubleshooting](Troubleshooting.md) - Problemas comunes

---

*Última actualización: Enero 2026*
