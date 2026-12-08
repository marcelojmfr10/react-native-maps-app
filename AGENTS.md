# Expo HAS CHANGED

Read the exact versioned docs at https://docs.expo.dev/versions/v54.0.0/ before writing any code.

<!-- docs:arquitectura -->

# AGENTS.md — 10-maps-app

Mapas y permisos de ubicación.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.36
- TypeScript 5.9.2
- Zustand 5.0.15
- Expo Router 6.0.24

## Comandos

Gestor de paquetes: `pnpm`.

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |

## Estructura

| Ruta | Contenido |
|---|---|
| `app/` | loading, permissions, map |
| `core/actions/permissions/` | Permisos |
| `presentation/` | components, hooks, providers, store (Zustand) |
| `infrastructure/interfaces/` | Tipos |

## Arquitectura

- `PermissionsCheckerProvider` redirige según el estado del permiso.

## Convenciones

- Expo Router: rutas por archivos en `app/`, layouts en `_layout.tsx`.
- TypeScript; componentes funcionales.

Más detalle en [README.md](./README.md).
