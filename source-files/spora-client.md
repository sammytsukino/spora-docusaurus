---

# SPORA Client — Documentación técnica completa

---

## 1. Arquitectura de la aplicación

`spora-client` es exclusivamente el **frontend** de una arquitectura cliente/servidor. No contiene backend propio. Se comunica con un servidor separado (`spora-server`) a través de una API REST bajo `/api`.

- **Tipo:** SPA (Single Page Application)
- **Separación:** Frontend puro. El backend es un proyecto independiente (`spora-server`).
- **Comunicación:** HTTP/REST mediante Axios, con tokens JWT en cabecera `Authorization: Bearer`. [1](#0-0) 

---

## 2. Lenguajes de programación y versiones requeridas

| Tecnología | Versión |
|---|---|
| Node.js | >= 18 |
| npm | >= 9 |
| TypeScript | ~5.8 |
| React | 19 |
| Vite | 7 |
| React Router | 7 |
| Tailwind CSS | 4 | [2](#0-1) [3](#0-2) 

El proyecto está escrito en **TypeScript** (`.tsx`/`.ts`), con la excepción del fichero de enrutado principal `src/router/Router.jsx`, que es JavaScript puro. [4](#0-3) 

---

## 3. Backend — Endpoints consumidos

Este repositorio **no implementa** endpoints; los consume. El contrato con `spora-server` cubre:

| Grupo | Ruta base | Uso |
|---|---|---|
| Auth | `/auth/*` | Login, registro, refresh token, verificación email |
| Floras | `/floras/*` | Crear, listar, actualizar Floras |
| Reader | `/reader/tts` | Text-to-Speech (ElevenLabs, opcional) |
| Follows | `/follows/*` | Grafo social (seguir/dejar de seguir) |
| Users | `/users/*` | Perfiles públicos |
| Reports | `/reports/*` | Reportes de moderación |
| Admin | `/admin/*` | Panel de administración y métricas |
| Contact | `/contact` | Formulario de contacto | [5](#0-4) 

No existe documentación OpenAPI en este repositorio. La URL base se configura con la variable de entorno `VITE_API_BASE_URL`.

---

## 4. Autenticación

El sistema usa **JWT con Access Token + Refresh Token**, sin login social de terceros.

- Los tokens se almacenan en `localStorage` bajo las claves `spora_token`, `spora_refresh_token` y `spora_user`.
- El cliente Axios tiene un **interceptor de respuesta** que, ante un `401`, intenta renovar el token llamando a `POST /auth/refresh`. Si falla, limpia la sesión y redirige al login.
- Hay dos roles: `cultivator` (usuario autenticado normal) y `admin`. [6](#0-5) 

**Guardas de ruta:**

| Guard | Fichero | Comportamiento |
|---|---|---|
| `ProtectedRoute` | `src/components/shared/ProtectedRoute.tsx` | Redirige a `/signup` si no hay token |
| `GuestRoute` | `src/components/shared/GuestRoute.tsx` | Redirige a `/profile` si ya hay sesión |
| `LabFullRoute` | `src/components/shared/LabFullRoute.tsx` | Requiere flag en `sessionStorage` o rol `admin` | [7](#0-6) 

Antes de cualquier interacción, el usuario debe aceptar los Términos y Condiciones. Esto se gestiona con `ConsentModal`, que persiste la aceptación en `localStorage` bajo `spora_consent_v1`. [8](#0-7) 

---

## 5. Frontend — Componentes principales

### Vistas (`src/views/`) [9](#0-8) 

| Vista | Ruta | Descripción |
|---|---|---|
| `Home.tsx` | `/` | Landing page |
| `Garden.tsx` | `/garden` | Galería de Floras en estado "blossoming" |
| `Greenhouse.tsx` | `/greenhouse` | Galería de Floras "sealed" (finalizadas) |
| `Installation.tsx` | `/laboratory` | Laboratorio creativo (motor generativo) |
| `FloraView.tsx` | `/flora/:id` | Vista de una Flora (contiene el Reader) |
| `FloraReader.tsx` | — | Visor inmersivo con iframe al motor p5.js |
| `FloraDetail.tsx` | `/flora/:id/details` | Metadatos, linaje y morfología de una Flora |
| `Profile.tsx` | `/profile` | Perfil propio del usuario autenticado |
| `PublicProfile.tsx` | `/profile/:username` | Perfil público de otro usuario |
| `AdminPanel.tsx` | `/admin` | Panel de administración (rol admin) |
| `SignIn.tsx` / `SignUp.tsx` | `/signin`, `/signup` | Autenticación |
| `Contact.tsx` | `/contact` | Formulario de contacto |
| `TermsConditions.tsx` | `/terms` | Términos y condiciones |

### Componentes por dominio (`src/components/`)

```
src/components/
├── admin/        # Gestión de usuarios, reportes, Floras (admin)
├── backgrounds/  # Fondos generativos y visuales
├── flora/        # FloraCard, FloraCardBase, etc.
├── home/         # HeroSection, SignInForm, SignUpForm, DeclarativeSection...
├── laboratory/   # LabTutorialOverlay, controles del laboratorio
├── layout/       # NavbarBase, FooterMain, FooterAlter, ScrollToTop
├── profile/      # Componentes de perfil y grafo social
├── reader/       # ReaderTutorialOverlay, controles del lector
├── shared/       # ConsentModal, ProtectedRoute, GuestRoute, FilterTabs...
├── team/         # Página del equipo
└── ui/           # Primitivas de UI reutilizables
```



### Librerías de API (`src/lib/`)

| Fichero | Responsabilidad |
|---|---|
| `api.ts` | Instancia Axios centralizada con interceptores |
| `auth.ts` | Login, registro, sesión, refresh token |
| `floras.ts` | CRUD de Floras |
| `followApi.ts` | Seguir/dejar de seguir usuarios |
| `usersApi.ts` | Búsqueda de usuarios por username |
| `profileApi.ts` | Datos de perfil y métricas |
| `admin-api.ts` | Endpoints de administración |
| `reports-api.ts` | Reportes de moderación |
| `morphology.ts` | Análisis de morfología del texto |
| `admin-pdf-export.ts` | Exportación de métricas a PDF (jsPDF) | [10](#0-9) 

---

## 6. Estructura del proyecto

```
spora-client/
├── .github/workflows/    # CI (test.yml)
├── public/               # Estáticos, incluye Installation.html (motor p5.js)
├── scripts/              # generate-installation-lexicons.ts (prebuild)
├── src/
│   ├── components/       # UI por dominio
│   ├── constants/        # routes.ts (fuente única de rutas)
│   ├── data/             # Datasets estáticos y generados
│   ├── hooks/            # Hooks reutilizables
│   ├── integration/      # Tests de integración
│   ├── lib/              # Clientes API y lógica de negocio
│   ├── router/           # Router.jsx
│   ├── test/             # Setup de tests
│   ├── test-utils/       # Fixtures de test
│   ├── views/            # Páginas/vistas
│   └── main.tsx          # Bootstrap de la app
├── .env.example
├── vercel.json
├── vite.config.ts
└── package.json
``` [11](#0-10) 

---

## 7. Uso de la aplicación (tutorial de usuario)

### Cómo registrarse

1. Ir a `/signup`.
2. Rellenar: `username` (mín. 3 caracteres, solo `[a-zA-Z0-9_]`), `displayName`, `email` y `password`.
3. La contraseña debe cumplir: mínimo 8 caracteres, mayúscula, minúscula, dígito, carácter especial, sin espacios.
4. Si el backend devuelve token inmediatamente, se redirige al Laboratorio. Si requiere verificación de email, redirige al login. [12](#0-11) 

### Cómo iniciar sesión

1. Ir a `/signin`.
2. Introducir email y contraseña.
3. Tras el login, se redirige a la ruta que el usuario intentaba visitar (o al Garden por defecto). [13](#0-12) 

### Acciones principales

| Acción | Dónde |
|---|---|
| **Explorar Floras activas** | `/garden` — galería con scroll infinito y filtros por generación |
| **Explorar Floras finalizadas** | `/greenhouse` — archivo permanente |
| **Crear una Flora** | `/laboratory` (requiere login) — escribir texto, el motor analiza morfología y genera la visualización |
| **Ver una Flora** | `/flora/:id` — visor inmersivo con motor p5.js en iframe, TTS opcional |
| **Hacer un "Cutting"** | Desde el visor de una Flora en estado "blossoming", crear una derivada |
| **Ver perfil propio** | `/profile` |
| **Ver perfil de otro usuario** | `/profile/:username` |
| **Seguir/dejar de seguir** | Desde el perfil público |
| **Reportar contenido** | Desde el visor de Flora |
| **Panel de admin** | `/admin` (solo rol `admin`) — gestión de usuarios, Floras, reportes y métricas |

---

## 8. Lanzamiento en local

### Requisitos

- Node.js >= 18
- npm >= 9
- Una instancia de `spora-server` corriendo (local o remota)

**No se necesita base de datos propia** (la gestiona el servidor). No hay login social, por lo que no se necesita Google Developer Console ni similar.

### Pasos

```bash
git clone https://github.com/sammytsukino/spora-client.git
cd spora-client
npm install
```

Crear `.env` en la raíz:

```env
VITE_API_BASE_URL=http://localhost:4000/api
``` [14](#0-13) 

```bash
npm run dev
# App disponible en http://localhost:5173
```

> **Nota:** El script `prebuild` (`npm run build`) ejecuta automáticamente `scripts/generate-installation-lexicons.ts`, que genera `public/installation/mood-lexicons.js` necesario para el motor p5.js. Con `npm run dev` esto **no** se ejecuta automáticamente; si es la primera vez, ejecutar antes: `npm run generate:lexicons`. [15](#0-14) 

### Scripts disponibles

```bash
npm run dev               # Servidor de desarrollo
npm run build             # Build de producción (incluye prebuild de lexicons)
npm run preview           # Preview del build
npm run lint              # ESLint
npm run test              # Tests en modo watch
npm run test:ui           # UI de Vitest
npm run test:coverage     # Cobertura
npm run generate:lexicons # Generar lexicons manualmente
```

---

## 9. Despliegue en la nube

### Plataforma

El proyecto está configurado para desplegarse en **Vercel**. [16](#0-15) 

```json
{
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

El rewrite catch-all es necesario para que el enrutado client-side (React Router) funcione correctamente en Vercel.

### Variables de entorno necesarias en producción

| Variable | Descripción |
|---|---|
| `VITE_API_BASE_URL` | URL base del backend, incluyendo `/api`. Ej: `https://spora-api.onrender.com/api` |

Solo se necesita esta variable. Al ser prefijada con `VITE_`, Vite la inyecta en el bundle del cliente. [17](#0-16) 

### CI/CD

Existe un workflow de GitHub Actions en `.github/workflows/test.yml` que ejecuta los tests automáticamente. No se ha podido leer su contenido completo, pero su existencia confirma que hay integración continua. No hay evidencia de un pipeline de despliegue automático a Vercel desde este repositorio (Vercel puede configurarse para desplegar automáticamente en cada push a `main` desde su dashboard, pero no hay un workflow de GitHub Actions para ello en el repo).

---

## 10. GitHub — Estructura del repositorio

### Monorrepo vs. multirrepo

Es **multirrepo**: el frontend (`spora-client`) y el backend (`spora-server`) son repositorios separados.

### Ramas

Solo hay evidencia de actividad en la rama principal (`main`). No se observan ramas de feature ni estrategia de branching documentada. Todos los commits van directamente a `main`.

### Estructura de commits

Se sigue **Conventional Commits** de forma consistente:

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bug |
| `refactor:` | Refactorización sin cambio de comportamiento |
| `docs:` | Cambios en documentación |
| `chore:` | Tareas de mantenimiento (deps, config) |
| `test:` | Añadir o modificar tests |
| `style:` | Cambios de estilo/formato | [18](#0-17) 

Ejemplos reales del historial:
- `feat: enhance image and video loading with retry logic`
- `fix: correct backdrop-filter property in index.css`
- `refactor: improve layout and spacing in LabTutorialOverlay`
- `docs: add Clean Code Guidelines section to README`
- `chore: update dependencies in package-lock.json`

---

## 11. Decisiones de diseño destacables

### Motor generativo en iframe (p5.js)
El Laboratorio (`Installation.html`) es un fichero HTML estático con un motor p5.js que corre dentro de un `<iframe>`. La comunicación entre React y el iframe se hace mediante `postMessage`. Esto permite que el motor generativo sea completamente independiente del ciclo de vida de React, evitando conflictos con el DOM y facilitando su portabilidad. [19](#0-18) 

### Prebuild de lexicons
Para que el motor p5.js (estático) tenga acceso a los mismos lexicons de análisis de texto que el código TypeScript, existe un script de prebuild (`scripts/generate-installation-lexicons.ts`) que exporta `MOOD_LEXICONS` como variable global `window.INSTALLATION_MOOD_LEXICONS` en un fichero JS estático. Esto evita duplicar datos y mantiene una única fuente de verdad. [20](#0-19) 

### Fuente única de verdad para rutas
Todas las rutas están centralizadas en `src/constants/routes.ts` como objeto `ROUTES` tipado con `as const`. Las rutas dinámicas se generan con funciones helper (`floraPath`, `profilePath`, etc.), eliminando strings mágicos en toda la aplicación. [21](#0-20) 

### Interceptor de refresh token con cola
El cliente Axios implementa una cola (`refreshSubscribers`) para que, si múltiples peticiones fallan con 401 simultáneamente mientras se renueva el token, todas esperen y se reintenten con el nuevo token en lugar de lanzar múltiples llamadas a `/auth/refresh`. [10](#0-9) 

### Anonimización ("Unsign")
Los usuarios pueden "desvincularse" de sus Floras sin eliminarlas. La autoría pasa a "Forgotten Author", preservando la obra pero disociando la identidad. Esto está reflejado en los términos y en la lógica de `profileApi.ts`. [22](#0-21) 

### Accesibilidad como requisito base
El README establece explícitamente la accesibilidad como requisito no opcional: landmarks semánticos, orden de headings, elementos interactivos con teclado, ARIA/alt text, y medios decorativos ocultos para tecnologías asistivas. [23](#0-22) 

### Diseño "Brutalist-Minimalist"
El sistema de diseño usa tipografías `Supply Mono` y `BIZ UDPMincho` con alto contraste, variables CSS centralizadas (`--spora-primary`, `--spora-accent`), y un color de acento que cambia dinámicamente según la ruta mediante `initAccentColorCycling`. [24](#0-23)

### Citations

**File:** README.md (L1-1)
```markdown
![SPORA-VISUAL](https://res.cloudinary.com/dsy30p7gf/image/upload/v1770388115/SPORA-LACE-TRANSPARENT-MINI_hzwlvt.webp)
```

**File:** README.md (L26-36)
```markdown
## ✿ What is SPORA Client?

`spora-client` is the living interface of SPORA: the place where writing turns into visual life and collaborative creation remains traceable, layered, and non-destructive.

This repository holds the complete front-of-house experience:
♦ Discovery spaces (Garden / Greenhouse)  
♦ Creation ritual (Laboratory / Installation)  
♦ Identity and social continuity (profiles + follow graph)  
♦ Stewardship tools (Admin Panel)  
♦ Reading layer with optional voice playback (Flora Reader)  
♦ Contact form flow that submits to backend and notifies admin emails
```

**File:** README.md (L127-131)
```markdown
```bash
Node.js >= 18
npm >= 9
spora-server running locally or remotely
```
```

**File:** README.md (L175-199)
```markdown
```text
spora-client/
├── public/                     # Static files
├── scripts/                    # Build-time content scripts
├── src/
│   ├── components/             # Reusable UI by domain
│   │   ├── admin/
│   │   ├── flora/
│   │   ├── home/
│   │   ├── laboratory/
│   │   ├── layout/
│   │   ├── profile/
│   │   ├── shared/
│   │   └── ui/
│   ├── constants/              # Route constants/helpers
│   ├── data/                   # Static and generated datasets
│   ├── hooks/                  # Reusable React hooks
│   ├── integration/            # Integration tests
│   ├── lib/                    # API clients + core frontend logic
│   ├── router/                 # Router configuration
│   ├── test/                   # Test setup
│   ├── views/                  # Top-level pages
│   └── main.tsx                # App bootstrap
└── README.md
```
```

**File:** README.md (L203-215)
```markdown
## ◉ Backend Contract (Required)

This client grows on top of `spora-server` endpoints under `/api`, including:
▸ Auth (`/auth/*`) with email verification + refresh token flow  
▸ Floras (`/floras/*`) for browse/create/update  
▸ Reader (`/reader/tts`) for voice generation (optional server config)  
▸ Follows (`/follows/*`) for social graph  
▸ Users (`/users/*`) for profile/public data  
▸ Reports (`/reports/*`) for moderation reports  
▸ Admin (`/admin/*`) for role-based moderation and metrics  
▸ Contact (`/contact`) for contact-form delivery to active admin recipients

Without a reachable backend, the collaborative lifecycle cannot be completed.
```

**File:** README.md (L237-242)
```markdown
### 2) Accessibility is a default requirement
▸ Use semantic landmarks/headings (`main`, valid heading order)  
▸ Keep interactive elements keyboard-usable (`button`/`Link` over clickable `div`)  
▸ Always provide labels/ARIA/alt text based on content meaning  
▸ Mark decorative media as hidden from assistive tech when appropriate

```

**File:** package.json (L6-16)
```json
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "prebuild": "tsx scripts/generate-installation-lexicons.ts",
    "generate:lexicons": "tsx scripts/generate-installation-lexicons.ts",
    "lint": "eslint .",
    "preview": "vite preview",
    "test": "vitest",
    "test:ui": "vitest --ui",
    "test:coverage": "vitest run --coverage"
  },
```

**File:** package.json (L29-35)
```json
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-router-dom": "^7.13.0",
    "tailwind-merge": "^3.4.0",
    "tailwindcss": "^4.1.18",
    "three": "^0.167.1",
    "uuid": "^13.0.0"
```

**File:** src/router/Router.jsx (L1-5)
```javascript
import { useEffect, useState } from "react";
import { BrowserRouter, Routes, Route, Navigate, useLocation } from "react-router-dom";
import Home from "../views/Home";
import Installation from "../views/Installation";
import ProtectedRoute from "../components/shared/ProtectedRoute";
```

**File:** src/router/Router.jsx (L88-90)
```javascript
      {!consentGiven && !isTermsPage && (
        <ConsentModal onAccept={() => setConsentGiven(true)} />
      )}
```

**File:** src/router/Router.jsx (L99-113)
```javascript
        <Route path={ROUTES.LABORATORY_FULL} element={<LabFullRoute><Installation fullLab /></LabFullRoute>} />
        <Route path={ROUTES.LABORATORY} element={<ProtectedRoute><Installation /></ProtectedRoute>} />
        <Route path={ROUTES.INSTALLATION} element={<Navigate to={ROUTES.LABORATORY} replace />} />
        <Route path={ROUTES.TEAM} element={<Team />} />
        <Route path={ROUTES.TERMS} element={<TermsConditions />} />
        <Route path={ROUTES.RESEARCH} element={<Navigate to={ROUTES.TERMS} replace />} />
        <Route path={ROUTES.CONTACT} element={<Contact />} />
        <Route path={ROUTES.SIGN_IN} element={<GuestRoute><SignIn /></GuestRoute>} />
        <Route path={ROUTES.SIGN_UP} element={<GuestRoute><SignUp /></GuestRoute>} />
        <Route path={ROUTES.PROFILE} element={<Profile />} />
        <Route path={`${ROUTES.PROFILE}/:username/followers`} element={<ProfileFollowers />} />
        <Route path={`${ROUTES.PROFILE}/:username/following`} element={<ProfileFollowing />} />
        <Route path={`${ROUTES.PROFILE}/:username`} element={<PublicProfile />} />
        <Route path={ROUTES.LICENSING} element={<Licensing />} />
        <Route path={ROUTES.ADMIN} element={<ProtectedRoute><AdminPanel /></ProtectedRoute>} />
```

**File:** src/lib/auth.ts (L3-5)
```typescript
export const TOKEN_KEY = "spora_token";
export const REFRESH_TOKEN_KEY = "spora_refresh_token";
export const USER_KEY = "spora_user";
```

**File:** src/views (L1-1)
```text
[{"name":"AdminPanel.tsx","path":"src/views/AdminPanel.tsx","sha":"13de39f1f248033272ff766f347214bf6adc4da1","size":11642,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/AdminPanel.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/AdminPanel.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/13de39f1f248033272ff766f347214bf6adc4da1","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/AdminPanel.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/AdminPanel.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/13de39f1f248033272ff766f347214bf6adc4da1","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/AdminPanel.tsx"}},{"name":"Background.tsx","path":"src/views/Background.tsx","sha":"aa63bf1b411251bff4fa817e96ab091a61b504f3","size":291,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Background.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Background.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/aa63bf1b411251bff4fa817e96ab091a61b504f3","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Background.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Background.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/aa63bf1b411251bff4fa817e96ab091a61b504f3","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Background.tsx"}},{"name":"Contact.tsx","path":"src/views/Contact.tsx","sha":"0db75f9c92d8e5d791b836383b3759842c35b9a3","size":6837,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Contact.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Contact.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0db75f9c92d8e5d791b836383b3759842c35b9a3","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Contact.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Contact.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0db75f9c92d8e5d791b836383b3759842c35b9a3","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Contact.tsx"}},{"name":"FloraDetail.tsx","path":"src/views/FloraDetail.tsx","sha":"8e3904c8b4137bf3cb6090a6e269649b9d68cbbf","size":30994,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraDetail.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraDetail.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/8e3904c8b4137bf3cb6090a6e269649b9d68cbbf","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/FloraDetail.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraDetail.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/8e3904c8b4137bf3cb6090a6e269649b9d68cbbf","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraDetail.tsx"}},{"name":"FloraReader.test.tsx","path":"src/views/FloraReader.test.tsx","sha":"0843bf93aeee71c6c0595982893d8d9c08294e78","size":2948,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraReader.test.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraReader.test.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0843bf93aeee71c6c0595982893d8d9c08294e78","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/FloraReader.test.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraReader.test.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0843bf93aeee71c6c0595982893d8d9c08294e78","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraReader.test.tsx"}},{"name":"FloraReader.tsx","path":"src/views/FloraReader.tsx","sha":"50d9e959be692ececded4ffeebfe6296e0c1a1ce","size":35670,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraReader.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraReader.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/50d9e959be692ececded4ffeebfe6296e0c1a1ce","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/FloraReader.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraReader.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/50d9e959be692ececded4ffeebfe6296e0c1a1ce","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraReader.tsx"}},{"name":"FloraView.tsx","path":"src/views/FloraView.tsx","sha":"c0d253af8fa21d2867d62f4e4c1d3f5626b0804a","size":307,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraView.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraView.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/c0d253af8fa21d2867d62f4e4c1d3f5626b0804a","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/FloraView.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/FloraView.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/c0d253af8fa21d2867d62f4e4c1d3f5626b0804a","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/FloraView.tsx"}},{"name":"Garden.tsx","path":"src/views/Garden.tsx","sha":"0d01ef481d4966fee7cd82a6dbfb0641aabba366","size":7563,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Garden.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Garden.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0d01ef481d4966fee7cd82a6dbfb0641aabba366","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Garden.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Garden.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/0d01ef481d4966fee7cd82a6dbfb0641aabba366","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Garden.tsx"}},{"name":"Greenhouse.tsx","path":"src/views/Greenhouse.tsx","sha":"2c6477a9cfd44e82b052c3f5df1f0c6b31b76ea5","size":8943,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Greenhouse.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Greenhouse.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/2c6477a9cfd44e82b052c3f5df1f0c6b31b76ea5","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Greenhouse.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Greenhouse.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/2c6477a9cfd44e82b052c3f5df1f0c6b31b76ea5","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Greenhouse.tsx"}},{"name":"Home.tsx","path":"src/views/Home.tsx","sha":"339cb5372ab3324550699d7143aaf29c6d4a852a","size":4376,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Home.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Home.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/339cb5372ab3324550699d7143aaf29c6d4a852a","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Home.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Home.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/339cb5372ab3324550699d7143aaf29c6d4a852a","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Home.tsx"}},{"name":"Installation.test.tsx","path":"src/views/Installation.test.tsx","sha":"fc2eca259b514c6d5033f27fa07fb2eca4ff3019","size":2325,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Installation.test.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Installation.test.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/fc2eca259b514c6d5033f27fa07fb2eca4ff3019","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Installation.test.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Installation.test.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/fc2eca259b514c6d5033f27fa07fb2eca4ff3019","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Installation.test.tsx"}},{"name":"Installation.tsx","path":"src/views/Installation.tsx","sha":"c5584d603792354e701a796808b4aafccb54d757","size":2714,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Installation.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Installation.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/c5584d603792354e701a796808b4aafccb54d757","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Installation.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Installation.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/c5584d603792354e701a796808b4aafccb54d757","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Installation.tsx"}},{"name":"LabFullUnlock.tsx","path":"src/views/LabFullUnlock.tsx","sha":"4d5a5c7b2f5216ad96a560a777d4d3c26606dc92","size":491,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/LabFullUnlock.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/LabFullUnlock.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/4d5a5c7b2f5216ad96a560a777d4d3c26606dc92","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/LabFullUnlock.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/LabFullUnlock.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/4d5a5c7b2f5216ad96a560a777d4d3c26606dc92","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/LabFullUnlock.tsx"}},{"name":"Licensing.tsx","path":"src/views/Licensing.tsx","sha":"d6b6fccfd77d57e612d2d253d476f8b7a5c7b0a7","size":1262,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Licensing.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Licensing.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/d6b6fccfd77d57e612d2d253d476f8b7a5c7b0a7","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Licensing.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Licensing.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/d6b6fccfd77d57e612d2d253d476f8b7a5c7b0a7","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Licensing.tsx"}},{"name":"Profile.tsx","path":"src/views/Profile.tsx","sha":"b761ccbcbd0d927b12ec9b556189e74fa906c44f","size":8890,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Profile.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Profile.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/b761ccbcbd0d927b12ec9b556189e74fa906c44f","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Profile.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Profile.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/b761ccbcbd0d927b12ec9b556189e74fa906c44f","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Profile.tsx"}},{"name":"ProfileFollowers.tsx","path":"src/views/ProfileFollowers.tsx","sha":"84318b896e79b63191d152b3b8f1478821a3ad41","size":3413,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/ProfileFollowers.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/ProfileFollowers.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/84318b896e79b63191d152b3b8f1478821a3ad41","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/ProfileFollowers.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/ProfileFollowers.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/84318b896e79b63191d152b3b8f1478821a3ad41","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/ProfileFollowers.tsx"}},{"name":"ProfileFollowing.tsx","path":"src/views/ProfileFollowing.tsx","sha":"8afd3ee69bf2caec6036884e6e04f0bb787ec8f6","size":3424,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/ProfileFollowing.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/ProfileFollowing.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/8afd3ee69bf2caec6036884e6e04f0bb787ec8f6","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/ProfileFollowing.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/ProfileFollowing.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/8afd3ee69bf2caec6036884e6e04f0bb787ec8f6","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/ProfileFollowing.tsx"}},{"name":"PublicProfile.tsx","path":"src/views/PublicProfile.tsx","sha":"b5df5beab1a96e6ead55dcbc10ad572d65c0453c","size":8601,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/PublicProfile.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/PublicProfile.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/b5df5beab1a96e6ead55dcbc10ad572d65c0453c","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/PublicProfile.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/PublicProfile.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/b5df5beab1a96e6ead55dcbc10ad572d65c0453c","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/PublicProfile.tsx"}},{"name":"SignIn.tsx","path":"src/views/SignIn.tsx","sha":"989741a7e96263c02d534a8d045d6957ca98c31c","size":2074,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/SignIn.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/SignIn.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/989741a7e96263c02d534a8d045d6957ca98c31c","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/SignIn.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/SignIn.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/989741a7e96263c02d534a8d045d6957ca98c31c","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/SignIn.tsx"}},{"name":"SignUp.tsx","path":"src/views/SignUp.tsx","sha":"49c523217831bcad519f88bfa4d23f22ec122c7a","size":2074,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/SignUp.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/SignUp.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/49c523217831bcad519f88bfa4d23f22ec122c7a","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/SignUp.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/SignUp.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/49c523217831bcad519f88bfa4d23f22ec122c7a","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/SignUp.tsx"}},{"name":"Team.tsx","path":"src/views/Team.tsx","sha":"495b48ead96265256a984ae578783be155b79219","size":1089,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Team.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Team.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/495b48ead96265256a984ae578783be155b79219","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/Team.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/Team.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/495b48ead96265256a984ae578783be155b79219","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/Team.tsx"}},{"name":"TermsConditions.tsx","path":"src/views/TermsConditions.tsx","sha":"46dcfb75406a9a7b84d03a7545d56b3718ea6134","size":6972,"url":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/TermsConditions.tsx?ref=main","html_url":"https://github.com/sammytsukino/spora-client/blob/main/src/views/TermsConditions.tsx","git_url":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/46dcfb75406a9a7b84d03a7545d56b3718ea6134","download_url":"https://raw.githubusercontent.com/sammytsukino/spora-client/main/src/views/TermsConditions.tsx","type":"file","_links":{"self":"https://api.github.com/repos/sammytsukino/spora-client/contents/src/views/TermsConditions.tsx?ref=main","git":"https://api.github.com/repos/sammytsukino/spora-client/git/blobs/46dcfb75406a9a7b84d03a7545d56b3718ea6134","html":"https://github.com/sammytsukino/spora-client/blob/main/src/views/TermsConditions.tsx"}}]
```

**File:** src/lib/api.ts (L1-3)
```typescript
import axios, {
  type AxiosError,
  type InternalAxiosRequestConfig,
```

**File:** src/components/home/SignUpForm.tsx (L33-47)
```typescript
    if (username.trim().length < MIN_USERNAME_LENGTH) {
      setError("Username must be at least 3 characters.")
      return
    }

    if (!USERNAME_ALLOWED_PATTERN.test(username)) {
      setError("Username can only contain letters, numbers, and underscores.")
      return
    }

    const passwordError = validatePasswordClient(password)
    if (passwordError) {
      setError(passwordError)
      return
    }
```

**File:** src/components/home/SignInForm.tsx (L42-45)
```typescript
      const fromState = (location.state as { from?: Location; message?: string })?.from
      const fromPath = fromState?.pathname
      const avoidLoop = !fromPath || DISALLOWED_REDIRECT_ROUTES.has(fromPath)
      navigate(avoidLoop ? ROUTES.GARDEN : fromPath, { replace: true })
```

**File:** .env.example (L1-7)
```text
# Vite: only variables prefixed with VITE_ are exposed to the client.

# Backend API base (must include /api). Local:
VITE_API_BASE_URL=http://localhost:4000/api

# Production example (your Render URL):
# VITE_API_BASE_URL=https://spora-api.onrender.com/api
```

**File:** vercel.json (L1-7)
```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "framework": "vite",
  "buildCommand": "npm run build",
  "outputDirectory": "dist",
  "rewrites": [{ "source": "/(.*)", "destination": "/index.html" }]
}
```

**File:** src/views/FloraReader.tsx (L1-1)
```typescript
import { Fragment, useCallback, useEffect, useRef, useState } from "react";
```

**File:** src/constants/routes.ts (L2-22)
```typescript
export const ROUTES = {
  HOME: "/",
  HOME_LEGACY: "/home",
  GARDEN: "/garden",
  GREENHOUSE: "/greenhouse",
  LABORATORY: "/laboratory",
  LABORATORY_FULL: "/laboratory/full",
  INSTALLATION: "/installation",
  TEAM: "/team",
  TERMS: "/terms",
  RESEARCH: "/research",
  CONTACT: "/contact",
  SIGN_IN: "/signin",
  SIGN_UP: "/signup",
  PROFILE: "/profile",
  ADMIN: "/admin",
  BACKGROUND: "/background",
  LICENSING: "/licensing",
  GROW: "/grow",
  FLORA: "/flora",
} as const;
```

**File:** src/views/TermsConditions.tsx (L91-97)
```typescript
              <strong>Unsign (Withdraw Signature / Anonymization):</strong> You may choose to unsign your Floras
              at any time from your profile settings. When you unsign a Flora:
            </p>
            <ul className="list-disc list-inside ml-2 space-y-2 mb-4">
              <li>The Flora remains visible and accessible on the platform.</li>
              <li>Your authorship is removed; the work is attributed to <em>Forgotten Author</em>.</li>
              <li>This process is irreversible. You cannot reclaim authorship once unsigned.</li>
```

**File:** src/index.css (L1-7)
```css
@import "tailwindcss";
@import "tw-animate-css";

*::selection {
  background: var(--spora-accent-secondary);
  color: var(--spora-primary);
}
```
