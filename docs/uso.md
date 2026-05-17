---
sidebar_position: 5
---

# Uso de la Aplicación

El usuario (`cultivator`) transita por la aplicación a lo largo de cuatro flujos principales: Descubrimiento, Creación, Conexión y Moderación. 

## Cómo Registrarse e Iniciar Sesión

- **Registro**: Se accede a `/signup`. Los campos obligatorios (`username`, `displayName`, `email` y `password`) cuentan con validaciones estrictas. El `username` no acepta caracteres extraños, y el `password` se valida forzando alta entropía antes del envío a la API (mayúsculas, minúsculas, números, caracteres especiales y un mínimo de 8 caracteres). 
- **Login**: Se realiza desde `/signin`. Tras el proceso exitoso, el servidor establece la cookie de sesión (`HTTP-Only`) silenciosamente y devuelve un Access Token al frontend. De manera fluida, el usuario es devuelto a su página pretendida originariamente, o bien redirigido al `/garden`.

## Journey: Descubrimiento
- **Garden**: Galería principal en `/garden`, orientada al consumo de Floras que están "blossoming" (vivas).
- **Greenhouse**: Un archivo histórico localizado en `/greenhouse` para piezas cerradas o selladas.

## Journey: Creación (El Laboratorio)
Para crear contenido, es obligatorio iniciar sesión. En `/laboratory`, el **Cultivator** teclea texto en un editor especial. Mientras el usuario escribe, en segundo plano se aplican rutinas de análisis (sentiment y morphology). Esta "semilla digital" genera una previsualización en tiempo real a cargo de simulaciones 3D. Finalmente, el usuario elige el tipo de publicación y la licencia antes de subir la obra a la plataforma.

## Acciones Secundarias (Visualización y Comunidad)
- **Hacer un "Cutting"**: Mientras un usuario explora la flora de otro en su visor detallado (`/flora/:id`), puede arrancar una obra hija (Cutting) que preserva y respeta el linaje original.
- **Red Social y Seguimientos**: A nivel social, el usuario puede acceder a perfiles como `/profile/:username`, donde figuran las redes de `followers` y `following`. Un usuario puede decidir, libremente, seguir la creación de otro cultivador.
- **Lector Activo (TTS)**: Un motor Text-To-Speech permite opcionalmente escuchar el poema visual dentro del _Flora Reader_ de forma accesible e inmersiva.
