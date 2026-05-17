---
sidebar_position: 1
---

# Introducción y Arquitectura

## Arquitectura de la aplicación

La plataforma **SPORA** sigue una arquitectura fuertemente desacoplada con separación absoluta entre el frontend y el backend, donde cada pieza reside en su propio repositorio (patrón multirrepo). 

- **Frontend (`spora-client`)**: Actúa como una **Single Page Application (SPA)** enriquecida con capacidades de gráficos 3D y motor generativo, operando enteramente del lado del cliente sin backend propio.
- **Backend (`spora-server`)**: Es una **API REST pura** desarrollada en Node.js y Express. Se encarga de la persistencia de datos, seguridad, flujos de moderación y comunicación externa (emails y TTS). No sirve ningún HTML más allá de respuestas de estado.

La integración se realiza a través de HTTP/REST, securizada con **tokens JWT (Access y Refresh)** en cada transacción.

```mermaid
flowchart TB
    subgraph client["spora-client · SPA"]
        A["React 19 + Vite"]
        E["Iframe generativo · P5.js"]
        A --> E
    end

    subgraph server["spora-server · API REST"]
        B["Express · JWT Access + Refresh"]
        D["Nodemailer · SMTP"]
        B -.-> D
    end

    C[("MongoDB")]

    A -->|"HTTP REST · Bearer JWT"| B
    B -->|Mongoose| C
```

## Lenguajes de programación y requisitos de versiones

Ambos ecosistemas comparten JavaScript como base, pero el cliente se inclina fuertemente por TypeScript.

### Entorno Base Común
- **Node.js**: `>= 18` (Node 20 es usado en el CI/CD de GitHub Actions)
- **Gestor de Paquetes**: `npm >= 9`

### Frontend (`spora-client`)
- **Lenguaje Principal**: TypeScript (`~5.8`)
- **Framework Reactivo**: React `^19.2`
- **Herramienta de Build**: Vite `^7.2`
- **Enrutamiento**: React Router `^7.13`
- **Estilos y Animación**: Tailwind CSS `^4.1` y Motion `^12.29`
- **Motor Gráfico (3D)**: Three.js `^0.167` junto a `@react-three/fiber`, `@react-three/drei` y `@react-three/rapier`.

### Backend (`spora-server`)
- **Lenguaje Principal**: JavaScript (CommonJS)
- **Framework Web**: Express `^4.19`
- **Base de Datos**: MongoDB (compatible con MongoDB Atlas o instancias locales)
- **ORM / Modelado**: Mongoose `^8.8`
- **Seguridad**: `bcryptjs`, `jsonwebtoken`, `helmet`, `express-rate-limit`
- **Dependencias extra**: `voipi` (para Text-To-Speech) y `nodemailer`.
