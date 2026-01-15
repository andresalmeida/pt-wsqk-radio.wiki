# Frontend Vue.js

Esta página documenta la implementación del frontend en Vue.js 3 con Vite, incluyendo la estructura del proyecto, componentes desarrollados, integración con la API de Drupal y deployment.

---

## Stack Tecnológico

| Tecnología | Versión | Propósito |
|------------|---------|-----------|
| **Vue.js** | 3.4.x | Framework frontend reactivo |
| **Vite** | 5.0.x | Build tool ultra rápido |
| **Axios** | 1.6.x | Cliente HTTP para API |
| **Vue Router** | 4.2.x | Routing SPA |
| **CSS3** | - | Estilos personalizados |

---

## Estructura del Proyecto

```
frontend/
├── index.html              # HTML base
├── package.json            # Dependencias npm
├── vite.config.js          # Configuración de Vite
├── public/                 # Assets estáticos
│   └── favicon.ico
└── src/
    ├── main.js             # Entry point
    ├── App.vue             # Componente raíz
    ├── style.css           # Estilos globales
    ├── assets/             # Imágenes, logos
    │   └── logo.svg
    └── components/         # Componentes Vue
        ├── ProgramasList.vue
        ├── ProgramCard.vue
        ├── ConductoresList.vue
        ├── NoticiasList.vue
        ├── NoticiaCard.vue
        └── Footer.vue
```
---

## Instalación Local

### Requisitos Previos

- Node.js 20.x o superior
- npm 10.x o superior

```bash
node --version  # v20.10.0
npm --version   # 10.2.3
```

### Setup del Proyecto

```bash
# 1. Entrar a la carpeta frontend
cd frontend/

# 2. Instalar dependencias
npm install

# 3. Configurar variables de entorno (opcional)
echo "VITE_API_URL=http://localhost" > .env.local

# 4. Iniciar servidor de desarrollo
npm run dev
```

**Salida esperada:**
```
  VITE v5.0.10  ready in 542 ms

  ➜  Local:   http://localhost:3000/
  ➜  Network: use --host to expose
  ➜  press h + enter to show help
```

### Scripts Disponibles

```bash
# Desarrollo (hot reload)
npm run dev

# Build para producción
npm run build

# Preview del build
npm run preview

# Linter (si está configurado)
npm run lint
```

---

## Configuración

### vite.config.js

```javascript
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  server: {
    port: 3000,
    host: true,  // Expone en red local
    proxy: {
      // Opcional: Proxy para evitar CORS en desarrollo
      '/api': {
        target: 'http://drupal',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  },
  build: {
    outDir: 'dist',
    assetsDir: 'assets',
    sourcemap: false,
    minify: 'terser'
  }
})
```

### package.json

```json
{
  "name": "wsqk-frontend",
  "version": "1.0.0",
  "description": "Frontend Vue.js para WSQK Radio",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "vue": "^3.4.15",
    "axios": "^1.6.5"
  },
  "devDependencies": {
    "@vitejs/plugin-vue": "^5.0.3",
    "vite": "^5.0.10"
  }
}
```

---

## Componente Principal (App.vue)

### Estructura

```vue
<template>
  <div id="app">
    <header class="hero">
      <img src="/logo.svg" alt="WSQK Radio" class="logo">
      <h1>WSQK 95.7 FM - The Squawk</h1>
      <p class="tagline">La voz de Hawkins, Indiana</p>
    </header>

    <main class="container">
      <ProgramasList />
      <ConductoresList />
      <NoticiasList />
    </main>

    <Footer />
  </div>
</template>

<script>
import ProgramasList from './components/ProgramasList.vue'
import ConductoresList from './components/ConductoresList.vue'
import NoticiasList from './components/NoticiasList.vue'
import Footer from './components/Footer.vue'

export default {
  name: 'App',
  components: {
    ProgramasList,
    ConductoresList,
    NoticiasList,
    Footer
  }
}
</script>

<style>
@import './style.css';

.hero {
  text-align: center;
  padding: 3rem 1rem;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

.hero .logo {
  width: 120px;
  height: 120px;
  margin-bottom: 1rem;
}

.hero h1 {
  font-size: 2.5rem;
  margin: 0;
}

.hero .tagline {
  font-size: 1.2rem;
  opacity: 0.9;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 2rem 1rem;
}
</style>
```

---

## Componente: ProgramasList.vue

### Funcionalidad

- Consume `/jsonapi/node/programa`
- Muestra lista de programas de radio
- Incluye imagen, título, descripción, horario

### Código Completo

```vue
<template>
  <section class="programas-section">
    <h2>Nuestros Programas</h2>
    
    <div v-if="loading" class="loading">
      Cargando programas...
    </div>

    <div v-else-if="error" class="error">
      Error al cargar programas: {{ error }}
    </div>

    <div v-else class="programas-grid">
      <ProgramCard 
        v-for="programa in programas" 
        :key="programa.id"
        :programa="programa"
      />
    </div>
  </section>
</template>

<script>
import axios from 'axios'
import ProgramCard from './ProgramCard.vue'

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'

export default {
  name: 'ProgramasList',
  components: {
    ProgramCard
  },
  data() {
    return {
      programas: [],
      loading: true,
      error: null
    }
  },
  async mounted() {
    await this.fetchProgramas()
  },
  methods: {
    async fetchProgramas() {
      try {
        const response = await axios.get(
          `${API_URL}/jsonapi/node/programa?include=field_imagen&sort=-created`
        )
        
        // Procesar datos de JSON:API
        this.programas = response.data.data.map(item => {
          // Buscar imagen en included
          let imageUrl = null
          if (item.relationships.field_imagen?.data) {
            const imageId = item.relationships.field_imagen.data.id
            const imageData = response.data.included?.find(
              inc => inc.id === imageId && inc.type === 'file--file'
            )
            if (imageData) {
              imageUrl = `${API_URL}${imageData.attributes.uri.url}`
            }
          }

          return {
            id: item.id,
            title: item.attributes.title,
            description: item.attributes.body?.processed || '',
            horario: item.attributes.field_horario,
            imageUrl,
            created: new Date(item.attributes.created)
          }
        })

        this.loading = false
      } catch (err) {
        console.error('Error fetching programas:', err)
        this.error = err.message
        this.loading = false
      }
    }
  }
}
</script>

<style scoped>
.programas-section {
  margin-bottom: 4rem;
}

.programas-section h2 {
  font-size: 2rem;
  margin-bottom: 2rem;
  text-align: center;
  color: #333;
}

.programas-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(300px, 1fr));
  gap: 2rem;
}

.loading, .error {
  text-align: center;
  padding: 2rem;
  font-size: 1.2rem;
}

.error {
  color: #dc3545;
  background: #f8d7da;
  border-radius: 8px;
}
</style>
```

---

## Componente: ProgramCard.vue

### Card individual para cada programa

```vue
<template>
  <article class="program-card">
    <div class="card-image">
      <img 
        v-if="programa.imageUrl" 
        :src="programa.imageUrl" 
        :alt="programa.title"
      >
      <div v-else class="placeholder-image">
        📻
      </div>
    </div>
    
    <div class="card-content">
      <h3>{{ programa.title }}</h3>
      <div class="horario">
        📅 {{ programa.horario }}
      </div>
      <div 
        class="description" 
        v-html="programa.description"
      ></div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'ProgramCard',
  props: {
    programa: {
      type: Object,
      required: true
    }
  }
}
</script>

<style scoped>
.program-card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  transition: transform 0.3s, box-shadow 0.3s;
}

.program-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 12px rgba(0,0,0,0.15);
}

.card-image {
  height: 200px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.placeholder-image {
  font-size: 4rem;
}

.card-content {
  padding: 1.5rem;
}

.card-content h3 {
  margin: 0 0 1rem 0;
  color: #333;
  font-size: 1.5rem;
}

.horario {
  color: #667eea;
  font-weight: 600;
  margin-bottom: 1rem;
}

.description {
  color: #666;
  line-height: 1.6;
}

.description p {
  margin: 0;
}
</style>
```

<img width="1083" height="701" alt="Screenshot 2026-01-14 at 8 54 04 PM" src="https://github.com/user-attachments/assets/f9c8f28c-9c70-41a3-b9e9-ef91c8ff511d" />

---

## Componente: ConductoresList.vue

Similar estructura a ProgramasList:

```vue
<template>
  <section class="conductores-section">
    <h2>Nuestros Conductores</h2>
    
    <div v-if="loading" class="loading">
      Cargando conductores...
    </div>

    <div v-else class="conductores-grid">
      <div 
        v-for="conductor in conductores" 
        :key="conductor.id"
        class="conductor-card"
      >
        <img 
          v-if="conductor.imageUrl" 
          :src="conductor.imageUrl" 
          :alt="conductor.name"
          class="conductor-photo"
        >
        <h3>{{ conductor.name }}</h3>
        <div class="bio" v-html="conductor.bio"></div>
      </div>
    </div>
  </section>
</template>

<script>
import axios from 'axios'

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'

export default {
  name: 'ConductoresList',
  data() {
    return {
      conductores: [],
      loading: true
    }
  },
  async mounted() {
    try {
      const response = await axios.get(
        `${API_URL}/jsonapi/node/conductor?include=field_foto`
      )
      
      this.conductores = response.data.data.map(item => {
        let imageUrl = null
        if (item.relationships.field_foto?.data) {
          const imageId = item.relationships.field_foto.data.id
          const imageData = response.data.included?.find(
            inc => inc.id === imageId
          )
          if (imageData) {
            imageUrl = `${API_URL}${imageData.attributes.uri.url}`
          }
        }

        return {
          id: item.id,
          name: item.attributes.title,
          bio: item.attributes.body?.processed || '',
          imageUrl
        }
      })

      this.loading = false
    } catch (err) {
      console.error('Error fetching conductores:', err)
      this.loading = false
    }
  }
}
</script>

<style scoped>
.conductores-section {
  margin-bottom: 4rem;
}

.conductores-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
  gap: 2rem;
}

.conductor-card {
  background: white;
  padding: 2rem;
  border-radius: 12px;
  text-align: center;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
}

.conductor-photo {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  object-fit: cover;
  margin-bottom: 1rem;
}

.conductor-card h3 {
  color: #333;
  margin-bottom: 1rem;
}

.bio {
  color: #666;
  font-size: 0.9rem;
  line-height: 1.5;
}
</style>
```

---

## Componente: NoticiasList.vue

```vue
<template>
  <section class="noticias-section">
    <h2>Últimas Noticias</h2>
    
    <div v-if="loading" class="loading">
      Cargando noticias...
    </div>

    <div v-else class="noticias-list">
      <NoticiaCard 
        v-for="noticia in noticias" 
        :key="noticia.id"
        :noticia="noticia"
      />
    </div>
  </section>
</template>

<script>
import axios from 'axios'
import NoticiaCard from './NoticiaCard.vue'

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'

export default {
  name: 'NoticiasList',
  components: {
    NoticiaCard
  },
  data() {
    return {
      noticias: [],
      loading: true
    }
  },
  async mounted() {
    try {
      const response = await axios.get(
        `${API_URL}/jsonapi/node/noticia?sort=-created&page[limit]=5`
      )
      
      this.noticias = response.data.data.map(item => ({
        id: item.id,
        title: item.attributes.title,
        content: item.attributes.body?.processed || '',
        created: new Date(item.attributes.created)
      }))

      this.loading = false
    } catch (err) {
      console.error('Error fetching noticias:', err)
      this.loading = false
    }
  }
}
</script>

<style scoped>
.noticias-section {
  margin-bottom: 4rem;
}

.noticias-list {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}
</style>
```

---

## Integración con API

### Configuración de Axios

Crear `src/api.js`:

```javascript
import axios from 'axios'

const API_URL = import.meta.env.VITE_API_URL || 'http://localhost'

const api = axios.create({
  baseURL: `${API_URL}/jsonapi`,
  headers: {
    'Content-Type': 'application/vnd.api+json',
    'Accept': 'application/vnd.api+json'
  }
})

// Interceptor para logging
api.interceptors.request.use(config => {
  console.log('API Request:', config.url)
  return config
})

// Interceptor para errores
api.interceptors.response.use(
  response => response,
  error => {
    console.error('API Error:', error.response?.data || error.message)
    return Promise.reject(error)
  }
)

export default api
```

### Uso en Componentes

```javascript
import api from '@/api'

// En lugar de axios.get
const response = await api.get('/node/programa')
```

---

## Manejo de Errores

### Error Boundary Component

```vue
<template>
  <div class="error-boundary">
    <slot v-if="!hasError"></slot>
    
    <div v-else class="error-message">
      <h3>Algo salió mal</h3>
      <p>{{ errorMessage }}</p>
      <button @click="resetError">Reintentar</button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ErrorBoundary',
  data() {
    return {
      hasError: false,
      errorMessage: ''
    }
  },
  errorCaptured(err) {
    this.hasError = true
    this.errorMessage = err.message
    return false
  },
  methods: {
    resetError() {
      this.hasError = false
      this.errorMessage = ''
      this.$forceUpdate()
    }
  }
}
</script>
```

---

## Build para Producción

### Compilar Assets

```bash
npm run build
```

**Salida:**
```
vite v5.0.10 building for production...
✓ 45 modules transformed.
dist/index.html                   0.52 kB │ gzip: 0.35 kB
dist/assets/index-a3b2c1d4.css    8.42 kB │ gzip: 2.15 kB
dist/assets/index-e5f6g7h8.js    95.23 kB │ gzip: 35.67 kB
✓ built in 3.45s
```

### Estructura de dist/

```
dist/
├── index.html
└── assets/
    ├── index-[hash].css
    ├── index-[hash].js
    └── logo-[hash].svg
```

### Configuración NGINX para SPA

```nginx
server {
    listen 3000;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location /assets/ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## Deployment

### Docker (Producción)

Crear `Dockerfile` en `frontend/`:

```dockerfile
FROM node:20-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 3000
CMD ["nginx", "-g", "daemon off;"]
```

**Build y run:**
```bash
docker build -t wsqk-frontend .
docker run -p 3000:3000 wsqk-frontend
```

### Integración con docker-compose.yml

```yaml
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    ports:
      - "3000:3000"
    depends_on:
      - drupal
    environment:
      - VITE_API_URL=http://drupal
```

<img width="1338" height="788" alt="Screenshot 2026-01-14 at 8 54 46 PM" src="https://github.com/user-attachments/assets/7fb0331b-d6a2-4805-be7a-10efd80b7c25" />

---

## Performance

### Lazy Loading de Componentes

```javascript
// En App.vue
const ProgramasList = defineAsyncComponent(() =>
  import('./components/ProgramasList.vue')
)
```

### Code Splitting

Vite automáticamente hace code splitting:

```javascript
// router/index.js
const routes = [
  {
    path: '/programas',
    component: () => import('@/views/Programas.vue')
  }
]
```

### Optimización de Imágenes

```vue
<img 
  :src="imageUrl" 
  loading="lazy"
  width="300"
  height="200"
>
```

---

## Testing

### Unit Tests con Vitest

```bash
npm install -D vitest @vue/test-utils
```

**Ejemplo de test:**
```javascript
import { mount } from '@vue/test-utils'
import ProgramCard from '@/components/ProgramCard.vue'

describe('ProgramCard', () => {
  it('renders program title', () => {
    const wrapper = mount(ProgramCard, {
      props: {
        programa: {
          title: 'Morning Show',
          horario: 'Lunes a Viernes'
        }
      }
    })
    expect(wrapper.text()).toContain('Morning Show')
  })
})
```

---

## Troubleshooting

### Problema: CORS Error

**Síntoma:**
```
Access to XMLHttpRequest blocked by CORS policy
```

**Solución:**
1. Verificar `services.yml` en Drupal (ver [API Configuration](API-Configuration.md#configuración-cors))
2. Verificar que `allowedOrigins` incluya `http://localhost:3000`
3. Limpiar caché de Drupal: `drush cr`

### Problema: Imágenes no cargan

**Causa:** URL relativa sin dominio base

**Solución:**
```javascript
// Agregar API_URL
imageUrl = `${API_URL}${imageData.attributes.uri.url}`
```

### Problema: Hot Reload no funciona

**Solución:**
```bash
# Reiniciar Vite dev server
npm run dev
```

---

## Próximos Pasos

- [API Configuration](API-Configuration.md) - Configurar backend
- [Deployment AWS](Deployment-AWS.md) - Deploy en producción
- [Troubleshooting](Troubleshooting.md) - Más problemas comunes

---

*Última actualización: Enero 2026*
