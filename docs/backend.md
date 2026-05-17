---
sidebar_position: 2
---

# Backend (API REST)

El backend de SPORA (`spora-server`) es una API REST pura construida sobre Express y conectada a MongoDB mediante Mongoose. 

## Endpoints Principales y Rutas

La API, que se expone bajo el prefijo `/api`, se segmenta en dominios funcionales concretos (`src/routes/`):

### Autenticación (`/api/auth`)
- `POST /api/auth/signup` - Registro de usuario (requiere validación fuerte de contraseña).
- `POST /api/auth/signin` - Inicio de sesión.
- `POST /api/auth/refresh` - Refresco automático de token usando cookie segura.
- `POST /api/auth/logout` - Cierre de sesión y limpieza de cookies.
- `GET /api/auth/me` - Perfil de usuario (requiere autenticación).
- `PATCH /api/auth/me` - Modificación del perfil y avatar (integración con Cloudinary).

### Floras (`/api/floras`)
- `GET /api/floras` - Listado paginado de floras con _auth opcional_ para priorización personalizada.
- `GET /api/floras/:id` - Detalles completos y linaje de una flora específica.
- `POST /api/floras/screen-preview` - Ejecuta un escáner de lenguaje sensible para evaluar un texto **antes** de publicarlo.
- `POST /api/floras` - Crear una nueva Flora o un "Cutting" (obras derivadas).
- `PATCH /api/floras/:id` - Editar o actualizar estado de publicación.
- `DELETE /api/floras/:id` - Eliminación lógica (soft delete).

### Social (`/api/follows` y `/api/users`)
- `GET /api/follows/me/following` - Listar cuentas seguidas.
- `POST /api/follows/:userId` - Seguir a un autor.
- `DELETE /api/follows/:userId` - Dejar de seguir a un autor.
- `GET /api/users/by-username/:username` - Obtención pública de perfiles.

### Otras Capacidades
- `POST /api/reports` - Reportar contenido inapropiado por los usuarios.
- `POST /api/contact` - Envía correos vía SMTP (`nodemailer`) a los administradores activos.
- `POST /api/reader/tts` - Conversión Text-to-Speech soportada por el paquete `voipi` (edge-tts fallback).

### Administración (`/api/admin`) (Solo Rol `admin`)
Capa exclusiva protegida por middleware de roles que incluye acceso a métricas globales (`/metrics`, `/usage`), reportes de uso gráfico (`/usage/charts`), baneos masivos o individuales de usuarios (`/users/batch`, `/users/:id/status`) y moderación integral de floras.

## Mecanismos de Autenticación

El sistema emplea un esquema de **doble token JWT** implementado internamente, garantizando seguridad sin depender de terceros (no hay login social tipo Google u OAuth).

- **Access Token (Corta duración)**: Un JWT de corta duración (típicamente 15 minutos) que se envía en cada petición al servidor en el header `Authorization: Bearer <token>`.
- **Refresh Token (Larga duración)**: Un JWT válido por 7 días, que se inyecta en una cookie `HTTP-Only` tras el login. No es accesible desde el cliente JavaScript, mitigando ataques XSS.
- **Roles**: Los roles disponibles en el sistema son `cultivator` (usuario convencional) y `admin` (moderador).
- **Estados de Cuenta**: Toda ruta protegida verifica mediante un middleware (en `src/middleware/auth.js`) que la cuenta no esté en estado `suspended` o `deleted`.
