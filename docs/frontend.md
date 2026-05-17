---
sidebar_position: 3
---

# Frontend (SPA)

El cliente de SPORA (`spora-client`) es una SPA inmersiva, desarrollada en React 19 y TypeScript. Destaca por integrar una rica capa tridimensional y un motor de arte generativo.

## Estructura de Vistas (Pages)

Las pantallas principales de enrutamiento se encuentran en `src/views/`:
- **`Home.tsx`** (`/`): Landing page del proyecto.
- **`Garden.tsx`** (`/garden`): Espacio de descubrimiento primario (floras en estado "blossoming").
- **`Greenhouse.tsx`** (`/greenhouse`): Archivo de obras finalizadas o "sealed".
- **`Installation.tsx`** (`/laboratory`): El Laboratorio de creación, un espacio interactivo reservado para usuarios autenticados, donde el texto acciona el análisis morfológico.
- **`FloraReader.tsx` y `FloraDetail.tsx`**: Experiencias inmersivas para consumir una Flora individual, escuchar su lectura (Text-to-Speech) y explorar su metamorfosis genética.
- **`Profile.tsx` y `PublicProfile.tsx`**: Interfaces de perfil, con grafos sociales, seguidores y estadísticas del autor.
- **`AdminPanel.tsx`**: Consola de gestión de datos para moderadores (estadísticas en PDF y tablas).

## Organización de Componentes

La carpeta `src/components/` abandona la arquitectura plana tradicional para dividir los componentes por **dominio de negocio**:

- `admin/`: Paneles y tablas de gestión.
- `backgrounds/`: Soluciones visuales de fondo y canvas de P5/Three.js.
- `flora/`: Componentes modulares (`FloraCard.tsx`, `FeaturedFlora.tsx`, `GreenhouseFloraCard.tsx`).
- `laboratory/`: Interfaz de creación como `LabTutorialOverlay.tsx` y física avanzada como `Lanyard.tsx`.
- `layout/`: Elementos comunes de envoltura estructural.
- `ui/`: Primitivas reutilizables y consistentes estilizadas con Tailwind CSS v4 y `clsx`.

## Motor 3D y Generativo
El frontend se apoya en el ecosistema **Three.js** (`@react-three/fiber`, `@react-three/drei`, `@react-three/rapier`) para generar representaciones en tres dimensiones y simulaciones físicas (como en el componente `Lanyard.tsx`).

Además, integra mecánicas estáticas generativas compiladas durante el build stage a través de scripts personalizados (`scripts/generate-installation-lexicons.ts`), que generan _lexicons_ inyectables dentro del motor iframe de P5.js.
