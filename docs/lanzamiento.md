---
sidebar_position: 6
---

# Lanzamiento y Despliegue

La plataforma asume un modelo "desacoplado" clásico. Al no existir dependencia de servicios de Google, OAuth o Login Social de terceros, levantar ambos repositorios es sumamente ágil.

## Entorno Local (Desarrollo)

Para un entorno local completo necesitas: Node 18+ y una base de datos MongoDB ejecutándose localmente (o un clúster gratis en la nube como Atlas).

### Arrancando el Backend (`spora-server`)
1. Clonar el repositorio `spora-server`.
2. `npm install`
3. Crear el archivo `.env` basado en `.env.example`:
   ```env
   PORT=4000
   JWT_SECRET=super_secret_min_32_chars
   MONGODB_URI=mongodb://localhost:27017/sporadb
   CORS_ORIGIN=http://localhost:5173
   FRONTEND_URL=http://localhost:5173
   ```
4. `npm run dev` para usar nodemon e iniciar el servidor en el puerto indicado.

*(Adicionalmente, se pueden activar integraciones transaccionales introduciendo las claves SMTP en este mismo `.env` o las claves de Cloudinary para permitir la subida de avatares).*

### Arrancando el Frontend (`spora-client`)
1. Clonar el repositorio `spora-client`.
2. `npm install`
3. Crear el `.env` con: `VITE_API_BASE_URL=http://localhost:4000/api`
4. Ejecutar el _pre-build_: `npm run generate:lexicons`. Es estrictamente necesario para que los "diccionarios de análisis" estén disponibles para la simulación iframe de p5.js en public.
5. Iniciar la app de Vite: `npm run dev` (abre el puerto 5173 por defecto).

---

## Despliegue en la Nube

### El Cliente (SPA) en Vercel
- El repositorio está preparado con un archivo base de enrutamiento `vercel.json` en la raíz.
- En la plataforma de Vercel, al importar el proyecto Github, Vercel detecta Vite automáticamente (`npm run build` como _Build Command_ y `dist` como _Output Directory_).
- Se debe inyectar la variable de entorno `VITE_API_BASE_URL` apuntando a la URL pública final de la API REST.

### El Servidor en Render
- Se adjunta un archivo nativo llamado `render.yaml` dentro del repositorio, estandarizando su _blueprint_:
  - Ejecuta un simple contenedor web (Plan: Free).
  - Comando de instalación: `npm install`. Comando de arranque: `npm start`.
  - Chequeo de salud (Health Check) en `/api/health`.
- Tras conectar con Render, las variables sensibles (`MONGODB_URI` desde Mongo Atlas, `JWT_SECRET`, configuración SMTP, y las reglas estrictas de CORS `CORS_ORIGIN`) se ingresan a través del Dashboard de Render. Se requiere forzosamente setear `NODE_ENV=production`.

### Despliegue Continuo (CI/CD)
No hay scripts de despliegue automático hacia servidores incluidos en el repositorio, delegando el CD directamente a las plataformas nativas de Vercel/Render (que monitorizan `main`). Sin embargo, ambos repositorios poseen rutinas de **Continuous Integration (CI)** activas en `.github/workflows/test.yml` que lanzan comprobaciones automatizadas de Node (v20) y pruebas en cada `push` o `pull_request` a la rama principal:
```yaml
      - run: npm ci
      - run: npm run test:coverage
```
