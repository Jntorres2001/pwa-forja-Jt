# 🛠️ La Forja del Desarrollador PWA - Boilerplate PWA con Material Design Lite
## Nombre : Jennifer Torres

Este proyecto es una **plantilla base (boilerplate)** para el desarrollo de **Aplicaciones Web Progresivas (PWA)** modernas. El objetivo es proporcionar un entorno de desarrollo profesional, automatizado y optimizado desde el primer momento, utilizando herramientas como:

- 📡 Servidor local con recarga en vivo (`live-server`)
- 🧹 Análisis de calidad de código con `ESLint`
- 🎨 Formateo automático de código con `Prettier`
- 📦 Scripts personalizados con `npm`
- 🎨 Estilos con [Material Design Lite (MDL)](https://getmdl.io/)

> ⚙️ Esta plantilla no contiene una PWA completa, sino los cimientos para construir una desde cero de forma profesional.

---

## 📁 Estructura del Proyecto


![Preview del componente](./capturas/image.png)

-----------------------------------------------------
---

## 🚀 Scripts disponibles

Estos scripts están definidos en `package.json` y permiten automatizar tareas comunes del desarrollo web:

| Comando              | Descripción |
|----------------------|-------------|
| `npm run dev`        | Inicia el servidor de desarrollo con recarga en vivo usando `live-server`. Ideal para desarrollo. |
| `npm run lint`       | Ejecuta `ESLint` para analizar el código JavaScript y detectar errores o malas prácticas. |
| `npm run format`     | Ejecuta `Prettier` para formatear automáticamente todos los archivos del proyecto. |
| `npm run serve`      | Lanza el servidor de producción usando `http-server`, sin caché (`-c-1`). Ideal para pruebas con service worker. |

---

## 🌐 Tecnologías utilizadas

| Herramienta            | Propósito |
|------------------------|----------|
| [Material Design Lite](https://getmdl.io) | Estilo visual y componentes UI |
| [Live Server](https://www.npmjs.com/package/live-server) | Recarga automática en el navegador |
| [ESLint](https://eslint.org) | Revisión de calidad del código JavaScript |
| [Prettier](https://prettier.io) | Formateo automático del código fuente |
| [http-server](https://www.npmjs.com/package/http-server) | Simulación de servidor para pruebas PWA |

---

## 🔧 Configuración rápida

### 1. Clonar el repositorio

   ```bash
git clone https://github.com/Jntorres2001/pwa-forja-Jt.git
cd forja-pwa
   ```

 ### 2. Instalar dependencias  
    npm install

 ### 3. Iniciar el servidor de desarrollo
    npm run dev
 ### 4. Lint o Formato
    npm run lint     # Verifica errores de código JS
    npm run format   # Aplica formato con Prettier



##  ¿Qué contiene el manifest.json?

-----------------------------------------------
Archivo mínimo de manifiesto para PWAs:
```json 
{
  "name": "Mi PWA de Ejemplo",
  "short_name": "PWA",
  "start_url": "index.html",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#3f51b5",
  "icons": [
    {
      "src": "assets/icon-192.png",
      "sizes": "192x192",
      "type": "image/png"
    }
  ]
}

```
## ¿Qué hace el sw.js?
Un Service Worker básico para cachear archivos esenciales y permitir el funcionamiento offline.
```js
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open('pwa-cache').then(cache => {
      return cache.addAll([
        '/',
        '/index.html',
        '/css/style.css',
        '/js/app.js',
        '/manifest.json'
      ]);
    })
  );
});

self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(response => response || fetch(event.request))
  );
});
```
## Recomendaciones Finales
* Siempre ejecutar npm run format antes de subir cambios.

* Usar npm run serve cuando pruebes el funcionamiento offline o con service workers.

* Personaliza manifest.json y sw.js al crear una PWA real.

