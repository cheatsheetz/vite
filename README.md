# Vite Cheat Sheet

## Installation and Setup

### Create New Project
```bash
# Create project with template
npm create vite@latest my-project
cd my-project
npm install

# Or with specific template
npm create vite@latest my-react-app -- --template react
npm create vite@latest my-vue-app -- --template vue
npm create vite@latest my-vanilla-app -- --template vanilla

# Available templates
npm create vite@latest my-app -- --template react
npm create vite@latest my-app -- --template react-ts
npm create vite@latest my-app -- --template vue
npm create vite@latest my-app -- --template vue-ts
npm create vite@latest my-app -- --template preact
npm create vite@latest my-app -- --template preact-ts
npm create vite@latest my-app -- --template lit
npm create vite@latest my-app -- --template lit-ts
npm create vite@latest my-app -- --template svelte
npm create vite@latest my-app -- --template svelte-ts
npm create vite@latest my-app -- --template solid
npm create vite@latest my-app -- --template solid-ts
```

### Add to Existing Project
```bash
npm install --save-dev vite

# Add scripts to package.json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

### Basic Project Structure
```text
vite-project/
├── index.html          # Entry HTML file
├── src/
│   ├── main.js         # Entry JavaScript file
│   ├── style.css
│   └── components/
├── public/             # Static assets
├── vite.config.js      # Vite configuration
├── package.json
└── node_modules/
```

## Essential Commands

### Development
```bash
# Start development server
npm run dev
# or
npx vite

# Start with custom port
npm run dev -- --port 3000
npx vite --port 3000

# Start with host binding
npm run dev -- --host
npx vite --host 0.0.0.0

# Force dependency re-bundling
npm run dev -- --force
npx vite --force
```

### Building
```bash
# Build for production
npm run build
npx vite build

# Build with custom output directory
npx vite build --outDir custom-dist

# Build with source maps
npx vite build --sourcemap

# Build and emit declaration files (TypeScript)
npx vite build --emitDeclarationOnly
```

### Preview
```bash
# Preview production build
npm run preview
npx vite preview

# Preview with custom port
npm run preview -- --port 5000
npx vite preview --port 5000
```

## Configuration

### Basic vite.config.js
```javascript
import { defineConfig } from 'vite'

export default defineConfig({
  // Root directory
  root: './',
  
  // Base public path
  base: '/my-app/',
  
  // Server configuration
  server: {
    port: 3000,
    host: true,
    open: true,
    cors: true,
    proxy: {
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      }
    }
  },
  
  // Build configuration
  build: {
    outDir: 'dist',
    sourcemap: true,
    minify: 'terser',
    target: 'es2015',
    rollupOptions: {
      input: {
        main: 'index.html',
        admin: 'admin.html'
      }
    }
  },
  
  // Preview configuration
  preview: {
    port: 5000,
    host: true
  }
})
```

### Environment-based Configuration
```javascript
import { defineConfig } from 'vite'

export default defineConfig(({ command, mode }) => {
  const isDev = mode === 'development'
  
  return {
    define: {
      __DEV__: isDev,
    },
    server: {
      port: isDev ? 3000 : 5000,
    },
    build: {
      sourcemap: isDev,
      minify: isDev ? false : 'terser',
    }
  }
})
```

### Plugin Configuration
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import { resolve } from 'path'

export default defineConfig({
  plugins: [react()],
  
  resolve: {
    alias: {
      '@': resolve(__dirname, './src'),
      '@components': resolve(__dirname, './src/components'),
      '@utils': resolve(__dirname, './src/utils'),
    }
  },
  
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `@import "@/styles/variables.scss";`
      }
    }
  }
})
```

## Popular Plugins

### Framework Plugins
```bash
# React
npm install --save-dev @vitejs/plugin-react

# Vue
npm install --save-dev @vitejs/plugin-vue

# Svelte
npm install --save-dev @sveltejs/vite-plugin-svelte

# Solid
npm install --save-dev vite-plugin-solid

# Preact
npm install --save-dev @preact/preset-vite
```

### Utility Plugins
```bash
# Legacy browser support
npm install --save-dev @vitejs/plugin-legacy

# Environment variables
npm install --save-dev vite-plugin-env-compatible

# Bundle analyzer
npm install --save-dev rollup-plugin-visualizer

# ESLint integration
npm install --save-dev vite-plugin-eslint

# Mock API
npm install --save-dev vite-plugin-mock
```

### Plugin Usage Examples
```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import legacy from '@vitejs/plugin-legacy'
import { visualizer } from 'rollup-plugin-visualizer'

export default defineConfig({
  plugins: [
    react(),
    
    // Legacy browser support
    legacy({
      targets: ['defaults', 'not IE 11']
    }),
    
    // Bundle analysis
    visualizer({
      filename: 'dist/stats.html',
      open: true,
      gzipSize: true
    }),
    
    // ESLint
    eslint({
      cache: false,
      include: ['./src/**/*.js', './src/**/*.jsx'],
      exclude: []
    })
  ]
})
```

## Asset Handling

### Static Assets
```javascript
// Import static assets
import logoUrl from './assets/logo.png'
import iconUrl from './assets/icon.svg?url'
import iconRaw from './assets/icon.svg?raw'

// Use in code
const img = document.createElement('img')
img.src = logoUrl

// Explicit URL imports
import workletURL from 'extra-scalloped-border/worklet.js?url'
CSS.paintWorklet.addModule(workletURL)

// Dynamic imports
const imgUrl = new URL('./img.png', import.meta.url).href
```

### Public Directory
```text
public/
├── favicon.ico
├── robots.txt
└── images/
    └── logo.png

// Access in HTML
<link rel="icon" href="/favicon.ico">
<img src="/images/logo.png" alt="Logo">

// Access in JavaScript
fetch('/api/users')
```

### CSS Assets
```css
/* Import CSS */
@import './base.css';

/* URL references */
.logo {
  background: url('./assets/logo.png');
}

/* CSS Modules */
/* styles.module.css */
.button {
  padding: 12px 24px;
  background: blue;
}
```

```javascript
// Import CSS modules
import styles from './styles.module.css'

// Use in component
<button className={styles.button}>Click me</button>
```

## Environment Variables

### .env Files
```bash
# .env
VITE_APP_TITLE=My App
VITE_API_URL=https://api.example.com

# .env.local (git ignored)
VITE_SECRET_KEY=secret123

# .env.development
VITE_API_URL=http://localhost:8080

# .env.production
VITE_API_URL=https://prod-api.example.com
```

### Usage in Code
```javascript
// Access environment variables
console.log(import.meta.env.VITE_APP_TITLE)
console.log(import.meta.env.VITE_API_URL)

// Built-in variables
console.log(import.meta.env.MODE) // 'development' or 'production'
console.log(import.meta.env.DEV) // boolean
console.log(import.meta.env.PROD) // boolean

// TypeScript env types
interface ImportMetaEnv {
  readonly VITE_APP_TITLE: string
  readonly VITE_API_URL: string
}

interface ImportMeta {
  readonly env: ImportMetaEnv
}
```

## TypeScript Support

### TypeScript Configuration
```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ESNext",
    "lib": ["DOM", "DOM.Iterable", "ES6"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx"
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

### Vite TypeScript Config
```javascript
// vite.config.ts
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  esbuild: {
    jsxFactory: 'h',
    jsxFragment: 'Fragment',
  },
})
```

## CSS and Preprocessing

### CSS Modules
```javascript
// Component.module.css
.button {
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
}

.primary {
  background: blue;
  color: white;
}
```

```javascript
// Component.jsx
import styles from './Component.module.css'

export function Button({ primary }) {
  return (
    <button className={`${styles.button} ${primary ? styles.primary : ''}`}>
      Click me
    </button>
  )
}
```

### PostCSS Configuration
```javascript
// postcss.config.js
export default {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
}

// vite.config.js
export default defineConfig({
  css: {
    postcss: './postcss.config.js'
  }
})
```

### Sass/SCSS Support
```bash
npm install --save-dev sass
```

```javascript
// vite.config.js
export default defineConfig({
  css: {
    preprocessorOptions: {
      scss: {
        additionalData: `$injectedColor: orange;`
      }
    }
  }
})
```

## Development Features

### Hot Module Replacement (HMR)
```javascript
// Accept HMR updates for this module
if (import.meta.hot) {
  import.meta.hot.accept((newModule) => {
    if (newModule) {
      // Handle the updated module
    }
  })
}

// Accept updates for dependencies
if (import.meta.hot) {
  import.meta.hot.accept('./dependency.js', (newDep) => {
    // Handle updated dependency
  })
}

// Dispose callback
if (import.meta.hot) {
  import.meta.hot.dispose(() => {
    // Cleanup before module is replaced
  })
}
```

### Development Server Proxy
```javascript
// vite.config.js
export default defineConfig({
  server: {
    proxy: {
      // Proxy API requests
      '/api': {
        target: 'http://localhost:8080',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, '')
      },
      
      // Proxy WebSocket
      '/socket.io': {
        target: 'ws://localhost:3001',
        ws: true
      },
      
      // Regex proxy
      '^/fallback/.*': {
        target: 'http://jsonplaceholder.typicode.com',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/fallback/, '')
      }
    }
  }
})
```

## Build Optimization

### Bundle Splitting
```javascript
// vite.config.js
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          router: ['react-router-dom'],
          utils: ['lodash', 'date-fns']
        }
      }
    }
  }
})

// Or function-based chunking
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks(id) {
          if (id.includes('node_modules')) {
            return 'vendor'
          }
          if (id.includes('src/utils')) {
            return 'utils'
          }
        }
      }
    }
  }
})
```

### Library Mode
```javascript
// vite.config.js for library
import { defineConfig } from 'vite'
import { resolve } from 'path'

export default defineConfig({
  build: {
    lib: {
      entry: resolve(__dirname, 'lib/main.js'),
      name: 'MyLib',
      fileName: 'my-lib'
    },
    rollupOptions: {
      external: ['vue'],
      output: {
        globals: {
          vue: 'Vue'
        }
      }
    }
  }
})
```

### Performance Optimization
```javascript
// vite.config.js
export default defineConfig({
  build: {
    // Enable/disable minification
    minify: 'terser',
    
    // Terser options
    terserOptions: {
      compress: {
        drop_console: true,
        drop_debugger: true
      }
    },
    
    // Chunk size warning limit
    chunkSizeWarningLimit: 1000,
    
    // Disable CSS code splitting
    cssCodeSplit: false,
    
    // Generate source maps
    sourcemap: true,
    
    // Rollup options
    rollupOptions: {
      output: {
        // Customize chunk file names
        chunkFileNames: 'js/[name]-[hash].js',
        entryFileNames: 'js/[name]-[hash].js',
        assetFileNames: 'assets/[name]-[hash].[ext]'
      }
    }
  }
})
```

## Framework-Specific Examples

### React Setup
```bash
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': '/src',
    },
  },
})
```

### Vue Setup
```bash
npm create vite@latest my-vue-app -- --template vue
cd my-vue-app
npm install
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': '/src',
    },
  },
})
```

### Svelte Setup
```bash
npm create vite@latest my-svelte-app -- --template svelte
cd my-svelte-app
npm install
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'
import { svelte } from '@sveltejs/vite-plugin-svelte'

export default defineConfig({
  plugins: [svelte()],
})
```

## Advanced Features

### Custom Plugin Development
```javascript
// my-plugin.js
function myPlugin() {
  return {
    name: 'my-plugin',
    configureServer(server) {
      server.middlewares.use('/api/custom', (req, res, next) => {
        res.end('Hello from custom plugin!')
      })
    },
    transformIndexHtml(html) {
      return html.replace('<title>', '<title>My App - ')
    },
    handleHotUpdate({ file, server }) {
      console.log('File changed:', file)
      server.ws.send({
        type: 'full-reload'
      })
    }
  }
}

// vite.config.js
export default defineConfig({
  plugins: [myPlugin()]
})
```

### Glob Import
```javascript
// Import all modules in a directory
const modules = import.meta.glob('./dir/*.js')

// Eager import (bundled)
const modules = import.meta.globEager('./dir/*.js')

// With dynamic import
const modules = import.meta.glob('./dir/*.js')
for (const path in modules) {
  modules[path]().then((mod) => {
    console.log(path, mod)
  })
}

// Import as strings
const modules = import.meta.glob('./dir/*.js', { as: 'raw' })
```

## Testing Integration

### Vitest Setup
```bash
npm install --save-dev vitest

# Add to package.json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "coverage": "vitest run --coverage"
  }
}
```

```javascript
// vite.config.js
import { defineConfig } from 'vite'

export default defineConfig({
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.js'
  }
})
```

## Troubleshooting

### Common Issues
```bash
# Clear cache
rm -rf node_modules/.vite

# Force dependency re-bundling
npx vite --force

# Check for dependency issues
npm ls

# Update Vite
npm update vite
```

### Performance Issues
```javascript
// Optimize deps
export default defineConfig({
  optimizeDeps: {
    include: ['react', 'react-dom'],
    exclude: ['some-large-dep']
  }
})
```

### Build Issues
```javascript
// Debug build
export default defineConfig({
  build: {
    rollupOptions: {
      external: ['some-external-dep']
    }
  },
  logLevel: 'info'
})
```

## Migration from Other Tools

### From Webpack
```text
Key Differences:
- No webpack.config.js → vite.config.js
- No need for most loaders (built-in)
- Different plugin ecosystem
- ESM-first approach
- No need for babel for modern browsers

Migration Steps:
1. Install Vite and remove Webpack
2. Update scripts in package.json
3. Move index.html to root
4. Update imports to use ESM
5. Configure Vite plugins
6. Update environment variables (VITE_ prefix)
```

### From Create React App
```bash
# Eject CRA or start fresh
npm create vite@latest my-app -- --template react

# Move src files
# Update package.json scripts
# Install additional dependencies
# Update environment variable names
```

## Best Practices

### Performance
```text
1. Use dynamic imports for code splitting
2. Optimize dependency bundling
3. Use proper asset handling
4. Enable tree shaking
5. Monitor bundle size
```

### Development
```text
1. Use HMR effectively
2. Configure proper proxy settings
3. Use TypeScript for better DX
4. Set up ESLint and Prettier
5. Use proper environment variables
```

### Production
```text
1. Enable minification
2. Generate source maps for debugging
3. Use proper caching headers
4. Optimize assets
5. Use CDN for static assets
```

## Official Documentation

- [Vite Official Documentation](https://vitejs.dev/)
- [Vite Configuration](https://vitejs.dev/config/)
- [Vite Plugins](https://vitejs.dev/plugins/)
- [Vite API](https://vitejs.dev/guide/api-javascript.html)
- [Rollup Documentation](https://rollupjs.org/)
- [Vite GitHub Repository](https://github.com/vitejs/vite)
- [Awesome Vite](https://github.com/vitejs/awesome-vite)