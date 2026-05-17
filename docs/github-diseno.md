---
sidebar_position: 7
---

# GitHub y Decisiones de Diseño

## Enfoque de Repositorios (GitHub)

### Multirrepo Puro
La arquitectura general impone un esquema multirrepo de separación absoluta entre las tecnologías, los ciclos de vida, dependencias y ramas de los mundos Cliente (`spora-client`) y Servidor (`spora-server`).

### Estrategia de Ramas

En **`spora-client`**, el control de versiones no se reduce a un único _trunk_: conviven una rama de integración estable y varias ramas temáticas de larga duración. Cada una aísla un tipo de riesgo (producto, estética, rebrand) para poder iterar sin pisar el código desplegable.

| Rama | Propósito | Notas |
| --- | --- | --- |
| **`main`** | Integración estable | Histórico donde se van colgando los trabajos validados y listos para producción (Vercel monitoriza esta rama). |
| **`dev`** | Playground | Rama de experimentación: pruebas rápidas de APIs, hooks, prototipos y cambios que no deben contaminar `main`. |
| **`editorial`** | Decisiones estéticas | Exploración de tipografía, ritmo visual, copy y narrativa de interfaz sin forzar merges prematuros. |
| **`hero`** | Feature vertical | Desarrollo iterativo del hero de la landing; ha evolucionado de forma continua desde el inicio del proyecto hasta el estado actual. |
| **`newUI`** | Rebrand descartado | Rebrand completo de la interfaz; rama conservada como referencia histórica tras descartar esa dirección visual. |

En **`spora-server`**, el flujo es más lineal: la actividad principal se concentra en `main`, con CI en cada `push` y `pull_request` (`.github/workflows/test.yml`).

#### Por qué este modelo de ramas

Trabajar por ramas temáticas ha permitido **experimentar en paralelo sin perder trabajo**: un rebrand entero (`newUI`), iteraciones profundas del hero o pruebas editoriales pueden convivir con una `main` siempre recuperable. Los merges hacia `main` quedan reservados para piezas ya validadas; el resto permanece aislado hasta decidir integrar, archivar o descartar.

```text
main ─────────●────●────●────●  (estable, desplegable)
                 ╲
dev ──────────────●──●──●       (playground)
editorial ────────────●──●──●    (estética / copy)
hero ─────────────────●──●──●──● (hero en evolución)
newUI ────●──●──●  (rebrand; no integrado)
```

### Estructura de Commits
Se adopta formalmente el estándar **Conventional Commits** para generar históricos semánticos y automatizables:
- `feat:` Inserciones de producto.
- `fix:` Correcciones de errores técnicos.
- `docs:` Modificaciones de la documentación (como los extensos `README.md`).
- `refactor:` Mejoras puras de calidad de código sin alterar producto.
- `chore:`, `test:`, `style:` (para dependencias, flujos, etc.).

---

## Decisiones de Arquitectura y Diseño Reseñables

A nivel de software, el ecosistema de SPORA ha justificado sus arquitecturas bajo varias filosofías de negocio y mantenimiento:

### 1. El Iframe Generativo 
El corazón de la aplicación en el navegador consiste en un fichero HTML estático emitiendo P5.js bajo un `<iframe>` interno (`Installation.html`). La comunicación con el mundo React/TypeScript solo ocurre vía `postMessage`.
- **Ventaja**: El motor visual queda completamente agnóstico al ciclo de vida de React y permite una ejecución de alta velocidad sin desencadenar mutaciones masivas en el Virtual DOM, posibilitando la independencia generativa a largo plazo.

### 2. Regeneración basada en Semillas en vez de Imágenes Pesadas
Una Flora no guarda gigabytes de _renders_ de vídeo o imagen en el servidor. La base de datos, en cambio, almacena únicamente una "semilla paramétrica" minúscula (`sentiment`, `morphology`, `visual parameters`) proveniente del texto. El cliente recrea por completo el arte generativo dinámico localmente cada vez que un usuario visualiza la obra (ahorro de espacio asintótico y coste 0 en CDN).

### 3. Sincronización Pre-Build (Lexicons)
Existe una variable de "verdad única" entre el contexto React (TypeScript) y el mundo estático Iframe P5.js en formato de `lexicons`. Antes de cada Build se exige correr un _script_ de precompilación que unifica y expone estas reglas lingüísticas en `public/installation/mood-lexicons.js`.

### 4. Robustez en el Refresco de Tokens (Cola de Peticiones Interceptoras)
Al estar el Refresh Token secuestrado en una cookie inaccesible para JavaScript, el cliente depende exclusivamente de interceptar la primera llamada `401 Unauthorized`. Para evitar que múltiples errores 401 concurrentes (muy común en cargas de Single Page Applications ricas) terminen atacando repetitivamente a la API de `/refresh`, Axios se configuró con una **cola estática** que suspende al resto de promesas hasta que el token sea renovado.

### 5. Continuidad Colaborativa vs Autoría Exponencial ("Unsign")
Uno de los retos de diseño de producto más intrincados: ¿Qué ocurre si un usuario colabora, crea derivados y luego decide borrar su cuenta, mutilando todo el ecosistema? 
La decisión fue la implementación del mecanismo **Unsign**: los autores pueden "desvincular" temporal o permanentemente su nombre y autoría del sistema sin destrozar la obra final (`isAuthorAnonymized = true`). La Flora permanece bajo un _"Forgotten Author"_ y las derivadas ("Cuttings") subsiguientes no colapsan por referencias rotas en Mongoose. 

### 6. Sistema de _Clean Code_ Estricto Documentado
Cada sub-repositorio cuenta con una guía de limpieza estricta (ej. `spora-client` dicta pautas como *Prefer typed, explicit data contracts* y *Avoid duplicated UI logic*), y el servidor implementa rutinas segregadas donde `src/routes` nunca asume operaciones de negocio ni lógica de modelado. Todo se concentra en `src/controllers` apoyados en `src/services`.
