# 10-maps-app

Mapas y permisos de ubicación.

## Stack

- React 19.1.0
- React Native 0.81.5
- Expo 54.0.36
- TypeScript 5.9.2
- Zustand 5.0.15
- Expo Router 6.0.24

## Arquitectura

- `PermissionsCheckerProvider` redirige según el estado del permiso.

### Estructura

| Ruta | Contenido |
|---|---|
| `app/` | loading, permissions, map |
| `core/actions/permissions/` | Permisos |
| `presentation/` | components, hooks, providers, store (Zustand) |
| `infrastructure/interfaces/` | Tipos |

## Puesta en marcha

```bash
pnpm install
pnpm start
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `pnpm start` | `expo start` |
| `pnpm run reset-project` | `node ./scripts/reset-project.js` |
| `pnpm run android` | `expo start --android` |
| `pnpm run ios` | `expo start --ios` |
| `pnpm run web` | `expo start --web` |
| `pnpm run lint` | `expo lint` |
