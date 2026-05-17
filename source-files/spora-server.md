# SPORA Server — Documentación Técnica

---

## Arquitectura de la aplicación

`spora-server` es un **backend puro** (API REST). No contiene ningún frontend. Es la capa de servidor de la plataforma SPORA, que se espera consuma un cliente SPA separado (la variable `FRONTEND_URL` apunta a `http://localhost:5173`, lo que sugiere un frontend en Vite/React en otro repositorio).

**Separación**: backend/frontend completamente desacoplados. Este repo solo expone una API HTTP.

```
Cliente SPA (repo separado)
        │  HTTP + JWT Bearer
        ▼
  spora-server (este repo)
        │
        ▼
   MongoDB (sporadb)
``` 

---

## Lenguajes de programación y versiones

| Tecnología | Versión mínima |
|---|---|
| Node.js | >= 18 |
| npm | >= 9 |
| Express | 4.x |
| Mongoose | 8.x |
| MongoDB | cualquier URI compatible | [3](#0-2) [4](#0-3) 

Todo el código es **JavaScript** (CommonJS, sin TypeScript).

---

## Backend

### Endpoints

La API está montada bajo el prefijo `/api`. El punto de entrada de rutas es `src/app.js`. [5](#0-4) 

#### Health
| Método | Ruta |
|---|---|
| `GET` | `/api/health` |

#### Autenticación (`/api/auth`)
| Método | Ruta | Auth requerida |
|---|---|---|
| `POST` | `/api/auth/signup` | No |
| `POST` | `/api/auth/signin` | No |
| `POST` | `/api/auth/refresh` | No (usa cookie) |
| `POST` | `/api/auth/logout` | No |
| `GET` | `/api/auth/me` | Sí |
| `PATCH` | `/api/auth/me` | Sí | [6](#0-5) 

#### Floras (`/api/floras`)
| Método | Ruta | Auth requerida | Rol |
|---|---|---|---|
| `GET` | `/api/floras` | Opcional | — |
| `GET` | `/api/floras/:id` | No | — |
| `POST` | `/api/floras/screen-preview` | Sí | cultivator/admin |
| `POST` | `/api/floras` | Sí | cultivator/admin |
| `PATCH` | `/api/floras/:id` | Sí | cultivator/admin |
| `DELETE` | `/api/floras/:id` | Sí | cultivator/admin | [7](#0-6) 

#### Social (`/api/follows`, `/api/users`)
| Método | Ruta | Auth |
|---|---|---|
| `GET` | `/api/follows/me/following` | Sí |
| `POST` | `/api/follows/:userId` | Sí |
| `DELETE` | `/api/follows/:userId` | Sí |
| `GET` | `/api/follows/:userId/status` | Sí |
| `GET` | `/api/users/by-username/:username` | No |
| `GET` | `/api/users/:id/followers` | No |
| `GET` | `/api/users/:id/following` | No | [8](#0-7) [9](#0-8) 

#### Reports, Contact y Reader
| Método | Ruta | Auth |
|---|---|---|
| `POST` | `/api/reports` | Sí |
| `POST` | `/api/contact` | No |
| `POST` | `/api/reader/tts` | No | [10](#0-9) [11](#0-10) [12](#0-11) 

#### Admin (`/api/admin`) — solo rol `admin`
| Método | Ruta |
|---|---|
| `GET` | `/api/admin/metrics` |
| `GET` | `/api/admin/usage` |
| `GET` | `/api/admin/usage/charts` |
| `GET/PATCH` | `/api/admin/users`, `/api/admin/users/batch`, `/api/admin/users/:id/role`, `/api/admin/users/:id/status` |
| `DELETE` | `/api/admin/users/:id` |
| `GET/PATCH` | `/api/admin/reports`, `/api/admin/reports/signal`, `/api/admin/reports/batch`, `/api/admin/reports/:id` |
| `GET/PATCH` | `/api/admin/floras`, `/api/admin/flagged`, `/api/admin/floras/batch`, `/api/admin/floras/:id/status` | [13](#0-12) 

---

### Mecanismos de autenticación

Se usa un **sistema de doble token JWT** sin login de terceros (no hay OAuth/Google):

- **Access token**: JWT de corta duración (**15 minutos**), enviado como `Bearer` en el header `Authorization`.
- **Refresh token**: JWT de larga duración (**7 días**), almacenado en una **cookie HTTP-only segura**. [14](#0-13) 

El middleware `requireAuth` valida el access token y comprueba que el usuario tenga `accountStatus === "active"`. El middleware `requireRole(...roles)` verifica el rol del usuario. [15](#0-14) 

**Roles disponibles**:
- `cultivator`: usuario estándar, puede crear/gestionar sus propias Floras.
- `admin`: acceso completo a moderación, usuarios y métricas.

**Estados de cuenta**: `active`, `suspended`, `deleted`. [16](#0-15) 

---

## Frontend

Este repositorio **no contiene frontend**. No hay componentes React ni estructura de cliente. El frontend es un proyecto separado (probablemente en otro repositorio). Este repo solo sirve la API.

---

## Modelos de datos principales

### `User`
Campos clave: `username`, `email`, `password` (bcrypt), `role`, `accountStatus`, `emailVerified`, `stats`, `followersCount`, `followingCount`. [17](#0-16) 

### `Flora`
Incluye: `title`, `text`, `authorId`, `coAuthors[]`, `lineage` (generation, parentFloraId, rootFloraId), `status` (`blossoming`/`sealed`/`hidden`), `generative` (soilId, seed con sentiment + morphology + visual), `stats`, `license`. [18](#0-17) 

### Otros modelos
- `Follow` — relaciones seguidor/seguido.
- `Report` — reportes de contenido por usuarios.
- `AdminLog` — auditoría de acciones administrativas.



---

## Estructura del proyecto

```
spora-server/
├── index.js                  # Entrypoint: arranca src/server.js
├── src/
│   ├── app.js                # Composición Express (middleware + rutas)
│   ├── server.js             # Conexión a MongoDB y app.listen()
│   ├── controllers/          # Lógica de negocio por dominio
│   ├── routes/               # Definición de rutas (+ tests de rutas)
│   ├── models/               # Esquemas Mongoose
│   ├── middleware/           # auth.js, error.js
│   ├── lib/                  # Utilidades: parseCorsOrigin, passwordPolicy,
│   │                         #   refreshCookie, scanSensitiveLanguage, trustProxy
│   ├── services/             # emailService.js, languageScreenReport.js
│   └── config/               # db.js y helpers de configuración
├── config/                   # Configuración estática de moderación
├── test/                     # jest.setup.js
├── scripts/                  # Scripts de administración
├── .env.example
├── jest.config.js
├── render.yaml               # Blueprint de despliegue en Render
└── postman_collection.json   # Colección de pruebas manuales
``` [19](#0-18) 

---

## Uso de la aplicación

### Registro (`POST /api/auth/signup`)
```json
{
  "username": "miusuario",
  "displayName": "Mi Nombre",
  "email": "correo@ejemplo.com",
  "password": "MiContraseña123!"
}
```
La contraseña pasa por una política de validación (`passwordPolicy.js`). La respuesta incluye el `token` (access) y el refresh token se establece automáticamente en cookie. [20](#0-19) 

### Inicio de sesión (`POST /api/auth/signin`)
```json
{
  "username": "miusuario",
  "password": "MiContraseña123!"
}
```
Devuelve `{ token, user }`. El refresh token se renueva en cookie. [21](#0-20) 

### Acciones principales de un usuario (`cultivator`)
- **Crear una Flora**: `POST /api/floras` con `Authorization: Bearer <token>`.
- **Ver Floras**: `GET /api/floras` (público, con auth opcional para contenido personalizado).
- **Hacer un "cutting"** (derivar una Flora existente): `POST /api/floras` incluyendo `lineage.parentFloraId` en el body.
- **Actualizar perfil**: `PATCH /api/auth/me` (soporta subida de avatar vía base64 a Cloudinary).
- **Seguir a un usuario**: `POST /api/follows/:userId`.
- **Reportar contenido**: `POST /api/reports`.
- **Escuchar una Flora** (TTS): `POST /api/reader/tts`.
- **Previsualizar moderación** antes de publicar: `POST /api/floras/screen-preview`.

---

## Lanzamiento en local

### Requisitos
- Node.js >= 18
- npm >= 9
- MongoDB (local, Docker, o URI de Atlas)

### Pasos
```bash
git clone https://github.com/sammytsukino/spora-server.git
cd spora-server
npm install
cp .env.example .env
# Editar .env con tus valores
npm run dev
``` [22](#0-21) 

### Variables de entorno obligatorias

| Variable | Descripción |
|---|---|
| `PORT` | Puerto del servidor (default: 4000) |
| `JWT_SECRET` | Secreto JWT, mínimo 32 caracteres |
| `MONGODB_URI` | URI de conexión a MongoDB |
| `CORS_ORIGIN` | Origen(es) permitidos (ej: `http://localhost:5173`) |
| `FRONTEND_URL` | URL del SPA (para magic links en emails) | [23](#0-22) 

### Variables opcionales (por funcionalidad)

| Variable | Para qué |
|---|---|
| `CLOUDINARY_CLOUD_NAME/API_KEY/API_SECRET` | Subida de avatares y thumbnails |
| `SMTP_HOST/PORT/USER/PASS/SECURE/FROM` | Emails transaccionales (verificación, alertas admin) |
| *(VoiPi no requiere API key)* | TTS usa fallback: edge-tts → google-tts → piper | [24](#0-23) 

**No se requiere registro en Google Developer Console ni ningún proveedor OAuth.** No hay login social.

---

## Despliegue en la nube

El proyecto incluye un `render.yaml` para despliegue en **Render.com**:

```yaml
services:
  - type: web
    name: spora-api
    runtime: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    healthCheckPath: /api/health
``` [25](#0-24) 

**Proceso**:
1. Conectar el repositorio en [render.com](https://render.com).
2. Render detecta el `render.yaml` automáticamente (o se configura manualmente).
3. Las variables de entorno secretas (`JWT_SECRET`, `MONGODB_URI`, credenciales SMTP/Cloudinary) se configuran en el panel de Render, **no** en el archivo yaml.
4. El build ejecuta `npm install` y el start `node index.js`.

**Variables de entorno en producción**: las mismas que en local, más `NODE_ENV=production` (ya incluido en `render.yaml`). En producción, `CORS_ORIGIN` debe ser explícito (nunca `*`). [26](#0-25) 

**CI/CD**: Existe el archivo `.github/workflows/test.yml`, lo que indica que hay un pipeline de GitHub Actions que ejecuta los tests. No se pudo leer su contenido completo, pero dado el patrón de commits y la configuración de Jest con umbrales de cobertura (80% statements, 70% branches), es probable que los tests se ejecuten en cada push/PR. [27](#0-26) 

---

## GitHub

### Estructura del repositorio
- **Monorrepo**: un único repositorio para todo el backend. El frontend es un proyecto separado.
- **Un único contribuidor** visible (`sammytsukino`). No hay evidencia de ramas de feature ni estrategia de branching documentada; los commits van directamente.

### Estructura de commits
Se sigue **Conventional Commits**:

| Prefijo | Uso |
|---|---|
| `feat:` | Nueva funcionalidad |
| `fix:` | Corrección de bugs |
| `docs:` | Documentación |
| `refactor:` | Refactorización sin cambio de comportamiento |
| `chore:` | Tareas de mantenimiento |
| `test:` | Tests | [28](#0-27) 

---

## Decisiones de diseño destacadas

1. **Modelo Soil/Seed para arte generativo**: en lugar de almacenar renders pesados, se guardan solo parámetros (sentiment del texto, morfología, paleta de colores). Esto hace el sistema ligero y portable. [29](#0-28) 

2. **Doble token JWT**: access token de 15 min (Bearer) + refresh token de 7 días (cookie HTTP-only). Equilibrio entre seguridad y UX sin necesidad de re-login frecuente. [30](#0-29) 

3. **Moderación automática integrada en el flujo de publicación**: al crear/actualizar una Flora, se ejecuta automáticamente un escáner de lenguaje sensible (`scanSensitiveLanguage.js`) y se sincroniza con el modelo `Report` para alertar a los admins. [31](#0-30) 

4. **`optionalAuth` en listado de Floras**: el endpoint `GET /api/floras` acepta auth opcional, permitiendo respuestas personalizadas para usuarios autenticados sin bloquear el acceso público. [32](#0-31) 

5. **Endpoint `screen-preview`**: permite al usuario previsualizar si su texto pasará la moderación antes de publicar, sin crear la Flora. [33](#0-32) 

6. **VoiPi con fallback en cadena**: el TTS intenta `edge-tts` → `google-tts` → `piper`, sin requerir API key, lo que lo hace funcional sin configuración adicional. [34](#0-33) 

7. **Anonimización de autores**: el modelo `Flora` soporta `isAuthorAnonymized` y `coAuthors[].isAnonymized`, preservando la operabilidad de las Floras derivadas incluso si un autor es eliminado. [35](#0-34) 

8. **Arquitectura limpia por capas**: `routes/` solo conecta endpoints, `controllers/` orquesta request/response, `services/` contiene lógica reutilizable cross-dominio, `lib/` contiene utilidades puras. Esto está documentado explícitamente en las Clean Code Guidelines del README. [36](#0-35)

### Citations

**File:** README.md (L41-47)
```markdown
## ♢ Backend Architecture

### Runtime and Security
▸ Node.js + Express  
▸ MongoDB + Mongoose  
▸ `helmet`, `cors`, `express-rate-limit`, `cookie-parser`  
▸ `express-async-errors` for async error propagation
```

**File:** README.md (L119-122)
```markdown
### Core
▸ Node.js (>=18)  
▸ Express 4  
▸ MongoDB + Mongoose 8
```

**File:** README.md (L154-205)
```markdown
### Installation
```bash
git clone https://github.com/sammytsukino/spora-server.git
cd spora-server
npm install
```

### Environment Variables
Create `.env` in repository root (same level as `index.js`).

Minimal local setup:
```env
PORT=4000
JWT_SECRET=use_a_long_random_string_at_least_32_chars
MONGODB_URI=mongodb://localhost:27017/sporadb
CORS_ORIGIN=http://localhost:5173
FRONTEND_URL=http://localhost:5173
```

Also supported (optional / feature-dependent):
```env
# Legacy Mongo alias also accepted
MONGO_URL=

# SMTP for transactional emails
# (account verification + admin report alerts + admin contact alerts)
SMTP_HOST=
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=
SMTP_PASS=
SMTP_FROM=

# Cloudinary for avatar/flora thumbnails
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Reader TTS uses VoiPi (no API key required by default)
# It will try edge-tts, then google-tts, then piper.
```

Important startup constraints:
▸ `JWT_SECRET` is mandatory and must be at least 32 characters  
▸ In production, `CORS_ORIGIN` must be explicit (never `*`)

### Run
```bash
npm run dev   # nodemon index.js
# or
npm start     # node index.js
```
```

**File:** README.md (L224-240)
```markdown
```text
spora-server/
├── index.js                      # Main runtime entry; boots src/server.js
├── src/
│   ├── app.js                    # Express app composition (routes + middleware)
│   ├── server.js                 # Server bootstrap and DB connection
│   ├── config/                   # Config helpers
│   ├── controllers/              # Domain/business handlers
│   ├── lib/                      # Auth/session/security utility modules
│   ├── middleware/               # Auth + error middleware
│   ├── models/                   # Mongoose domain models
│   ├── routes/                   # Route modules for modular stack
│   └── services/                 # Email and moderation supporting services
├── config/                       # Shared static moderation config
├── postman_collection.json       # API testing collection
└── README.md
```
```

**File:** README.md (L254-287)
```markdown
## ◈ Clean Code Guidelines

These conventions keep `spora-server` maintainable and aligned with current architecture:

### 1) Keep domain boundaries clear
▸ `routes/` only wires endpoints and middleware  
▸ `controllers/` handle request/response orchestration  
▸ `services/` own reusable cross-domain logic (email, moderation helpers, etc.)  
▸ `models/` remain focused on schema/domain shape

### 2) Validate early, fail explicitly
▸ Validate required input fields at controller entry  
▸ Return precise HTTP status + concise error messages  
▸ Avoid silent fallbacks unless explicitly intended for non-critical integrations

### 3) Preserve platform invariants
▸ Keep lineage/moderation/auth rules explicit (not implicit in side effects)  
▸ Protect role/account-status checks close to route boundaries  
▸ Use small helpers for repeated policy logic

### 4) Prefer readable constants over magic values
▸ Extract limits/time windows/status names into named constants  
▸ Use descriptive names (`MAX_MESSAGE_LENGTH`, `ACCESS_TOKEN_EXPIRY`) over inline literals

### 5) Keep async flows understandable
▸ Use early returns to reduce nesting  
▸ Group independent async calls with `Promise.all` where safe  
▸ Log integration failures with context (SMTP/Cloudinary/TTS) without leaking sensitive data

### 6) Protect API contracts
▸ Update README and route docs when endpoint behavior changes  
▸ Keep response shapes stable for frontend consumers  
▸ Add or update tests for changed auth/moderation/email-critical paths

```

**File:** .env.example (L1-17)
```text
# Copy to .env for local dev. On Render, set these in Environment.

NODE_ENV=development

# Required in production (Render / Atlas)
MONGODB_URI=mongodb+srv://USER:PASS@cluster.mongodb.net/sporadb

# Required: signing access + refresh JWTs
JWT_SECRET=change_me_min_32_chars_random_string________

# Comma-separated browser origins allowed to call the API with credentials.
# Example: https://spora.vercel.app,https://spora-git-main-yourteam.vercel.app
CORS_ORIGIN=http://localhost:5173

# Public URL of the SPA (magic links, emails)
FRONTEND_URL=http://localhost:5173

```

**File:** .env.example (L21-34)
```text
# Cloudinary (avatars / uploads) — optional if unused
# CLOUDINARY_CLOUD_NAME=
# CLOUDINARY_API_KEY=
# CLOUDINARY_API_SECRET=

# Email (contact form, admin report alerts) — optional; see src/services/emailService.js
# SMTP_HOST=
# SMTP_PORT=587
# SMTP_USER=
# SMTP_PASS=
# SMTP_SECURE=false
# SMTP_FROM=SPORA <noreply@yourdomain.com>

# Reader TTS — optional, powered by VoiPi
```

**File:** package.json (L38-40)
```json
  "engines": {
    "node": ">=18"
  }
```

**File:** src/app.js (L43-50)
```javascript
app.use("/api/auth", authRoutes);
app.use("/api/floras", floraRoutes);
app.use("/api/reports", reportRoutes);
app.use("/api/admin", adminRoutes);
app.use("/api/follows", followRoutes);
app.use("/api/users", userRoutes);
app.use("/api/reader", readerRoutes);
app.use("/api/contact", contactRoutes);
```

**File:** src/routes/auth.js (L14-19)
```javascript
router.post("/signup", signUp);
router.post("/signin", signIn);
router.post("/refresh", refresh);
router.post("/logout", logout);
router.get("/me", requireAuth, me);
router.patch("/me", requireAuth, updateProfile);
```

**File:** src/routes/floras.js (L14-24)
```javascript
router.get("/", optionalAuth, listFloras);
router.post(
  "/screen-preview",
  requireAuth,
  requireRole("cultivator", "admin"),
  previewFloraScreening
);
router.get("/:id", getFlora);
router.post("/", requireAuth, requireRole("cultivator", "admin"), createFlora);
router.patch("/:id", requireAuth, requireRole("cultivator", "admin"), updateFlora);
router.delete("/:id", requireAuth, requireRole("cultivator", "admin"), deleteFlora);
```

**File:** src/routes/follows.js (L7-10)
```javascript
router.get("/me/following", requireAuth, getFollowingIds);
router.post("/:userId", requireAuth, follow);
router.delete("/:userId", requireAuth, unfollow);
router.get("/:userId/status", requireAuth, checkFollowStatus);
```

**File:** src/routes/users.js (L7-9)
```javascript
router.get("/by-username/:username", getByUsername);
router.get("/:id/followers", getFollowers);
router.get("/:id/following", getFollowing);
```

**File:** src/routes/reports.js (L7-7)
```javascript
router.post("/", requireAuth, createReport);
```

**File:** src/routes/contact.js (L7-7)
```javascript

```

**File:** src/routes/reader.js (L7-7)
```javascript

```

**File:** src/routes/admin.js (L24-43)
```javascript
router.use(requireAuth, requireRole("admin"));

router.get("/metrics", getMetrics);
router.get("/usage", getUsage);
router.get("/usage/charts", getUsageCharts);
router.get("/users", listUsers);
router.patch("/users/batch", batchUpdateUsers);
router.patch("/users/:id/role", updateUserRole);
router.patch("/users/:id/status", updateUserStatus);
router.delete("/users/:id", softDeleteUser);

router.get("/reports", listReports);
router.get("/reports/signal", getReportSignal);
router.patch("/reports/batch", batchUpdateReports);
router.patch("/reports/:id", updateReport);

router.get("/flagged", listFlagged);
router.get("/floras", listAdminFloras);
router.patch("/floras/batch", batchUpdateFloras);
router.patch("/floras/:id/status", updateFloraStatus);
```

**File:** src/controllers/authController.js (L24-40)
```javascript
const ACCESS_TOKEN_EXPIRY = "15m";
const REFRESH_TOKEN_EXPIRY = "7d";

function signAccessToken(user) {
  return jwt.sign(
    { sub: user._id.toString(), role: user.role, type: "access" },
    process.env.JWT_SECRET,
    { expiresIn: ACCESS_TOKEN_EXPIRY }
  );
}

function signRefreshToken(user) {
  return jwt.sign(
    { sub: user._id.toString(), role: user.role, type: "refresh" },
    process.env.JWT_SECRET,
    { expiresIn: REFRESH_TOKEN_EXPIRY }
  );
```

**File:** src/controllers/authController.js (L54-93)
```javascript
async function signUp(req, res) {
  const { username, displayName, email, password } = req.body;
  if (!username || !email || !password) {
    return res.status(400).json({ error: "Missing fields" });
  }

  const passwordError = validatePassword(password);
  if (passwordError) {
    return res.status(400).json({
      error: passwordError,
      code: "WEAK_PASSWORD",
    });
  }

  const existing = await User.findOne({
    $or: [{ username }, { email: email.toLowerCase() }],
  });
  if (existing) {
    return res.status(409).json({ error: "User already exists" });
  }

  const hash = await bcrypt.hash(password, 10);
  const user = await User.create({
    username,
    displayName,
    email: email.toLowerCase(),
    password: hash,
    emailVerified: true,
  });

  const token = signAccessToken(user);
  const refreshToken = signRefreshToken(user);
  setRefreshTokenCookie(res, refreshToken);

  res.status(201).json({
    message: "Account created.",
    token,
    user: publicUser(user),
  });
}
```

**File:** src/controllers/authController.js (L95-121)
```javascript
async function signIn(req, res) {
  const { username, password } = req.body;
  if (!username || !password) {
    return res.status(400).json({ error: "Missing fields" });
  }

  const user = await User.findOne({ username: String(username).trim() });
  if (!user || user.accountStatus !== "active") {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  const ok = await bcrypt.compare(password, user.password);
  if (!ok) {
    return res.status(401).json({ error: "Invalid credentials" });
  }

  user.lastLoginAt = new Date();
  await user.save();

  const token = signAccessToken(user);
  const refreshToken = signRefreshToken(user);
  setRefreshTokenCookie(res, refreshToken);
  res.json({
    token,
    user: publicUser(user),
  });
}
```

**File:** src/middleware/auth.js (L4-35)
```javascript
async function requireAuth(req, res, next) {
  const header = req.headers.authorization;
  if (!header || !header.startsWith("Bearer ")) {
    return res.status(401).json({ error: "Missing token" });
  }

  const token = header.replace("Bearer ", "").trim();
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);
    if (payload.type === "refresh") {
      return res.status(401).json({ error: "Invalid token" });
    }
    const user = await User.findById(payload.sub);
    if (!user || user.accountStatus !== "active") {
      return res.status(401).json({ error: "Invalid user" });
    }
    req.user = user;
    next();
  } catch (err) {
    return res.status(401).json({ error: "Invalid token" });
  }
}

function requireRole(...roles) {
  return (req, res, next) => {
    const userRole = req.user?.role;
    if (!userRole || !roles.includes(userRole)) {
      return res.status(403).json({ error: "Forbidden" });
    }
    next();
  };
}
```

**File:** src/models/User.js (L3-32)
```javascript
const userSchema = new mongoose.Schema(
  {
    username: { type: String, unique: true, required: true, trim: true },
    displayName: { type: String, trim: true },
    avatar: { type: String, trim: true },
    bio: { type: String, trim: true, maxlength: 500 },
    followersCount: { type: Number, default: 0 },
    followingCount: { type: Number, default: 0 },
    email: { type: String, unique: true, required: true, lowercase: true },
    password: { type: String, required: true },
    role: { type: String, enum: ["cultivator", "admin"], default: "cultivator" },
    accountStatus: {
      type: String,
      enum: ["active", "suspended", "deleted"],
      default: "active",
    },
    isAnonymized: { type: Boolean, default: false },
    stats: {
      florasCreated: { type: Number, default: 0 },
      cuttingsTaken: { type: Number, default: 0 },
      totalFloras: { type: Number, default: 0 },
    },
    lastLoginAt: { type: Date },
    deletedAt: { type: Date },
    emailVerified: { type: Boolean, default: false },
    emailVerificationToken: { type: String },
    emailVerificationExpires: { type: Date },
  },
  { timestamps: true }
);
```

**File:** src/models/Flora.js (L14-71)
```javascript
const floraSchema = new mongoose.Schema(
  {
    title: { type: String, required: true, maxlength: 100 },
    text: { type: String, required: true },
    authorId: { type: mongoose.Schema.Types.ObjectId, ref: "User" },
    authorUsername: { type: String },
    isAuthorAnonymized: { type: Boolean, default: false },
    coAuthors: [coAuthorSchema],
    lineage: {
      generation: { type: Number, default: 0 },
      parentFloraId: { type: mongoose.Schema.Types.ObjectId, ref: "Flora" },
      rootFloraId: { type: mongoose.Schema.Types.ObjectId, ref: "Flora" },
      childrenCount: { type: Number, default: 0 },
    },
    status: {
      type: String,
      enum: ["blossoming", "sealed", "hidden"],
      default: "blossoming",
    },
    isHidden: { type: Boolean, default: false },
    generative: {
      soilId: { type: String },
      soilName: { type: String },
      labState: { type: mongoose.Schema.Types.Mixed },
      seed: {
        sentiment: {
          score: { type: Number },
          label: { type: String },
        },
        morphology: {
          characterCount: { type: Number },
          wordCount: { type: Number },
          lineCount: { type: Number },
        },
        visual: {
          colorPalette: [{ type: String }],
          elementCount: { type: Number },
          movementSpeed: { type: Number },
          complexity: { type: Number },
        },
      },
    },
    license: {
      type: mongoose.Schema.Types.Mixed,
    },
    stats: {
      views: { type: Number, default: 0 },
      cuttingsTaken: { type: Number, default: 0 },
      downloads: { type: Number, default: 0 },
    },
    publishedAt: { type: Date },
    sealedAt: { type: Date },
    thumbnailUrl: { type: String },
    deletedAt: { type: Date },
    isDeleted: { type: Boolean, default: false },
  },
  { timestamps: true }
);
```

**File:** render.yaml (L1-14)
```yaml
# Render Blueprint: https://render.com/docs/blueprint-spec
# Create a Web Service from this repo; Render can import this file or you can
# paste equivalent settings in the dashboard. Set secrets in the Render UI.

services:
  - type: web
    name: spora-api
    runtime: node
    plan: free
    buildCommand: npm install
    startCommand: npm start
    healthCheckPath: /api/health
    envVars:
      - key: NODE_ENV
```

**File:** jest.config.js (L17-24)
```javascript
  coverageThreshold: {
    global: {
      statements: 80,
      branches: 70,
      functions: 75,
      lines: 80,
    },
  },
```

**File:** src/services/languageScreenReport.js (L1-1)
```javascript
const { scanSensitiveLanguage } = require("../lib/scanSensitiveLanguage");
```

**File:** src/server.js (L12-12)
```javascript
      console.log("[reader/tts] VoiPi enabled with provider fallback: edge-tts -> google-tts -> piper");
```
