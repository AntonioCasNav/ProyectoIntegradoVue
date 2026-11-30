# ProyectoIntegradoVue (GameConnect)

Aplicación móvil y web para jugadores. Permite consultar estadísticas de partidas, compararse con otros jugadores en un ranking, gestionar amigos y chatear en tiempo real.

Este repositorio es el **cliente (frontend)** de GameConnect. Procede de mi **Trabajo de Fin de Grado (TFG)**.

> Completa aquí: título del TFG, titulación, centro y curso. Ejemplo: *"TFG del Grado en Desarrollo de Aplicaciones Multiplataforma, IES …, curso 2024/2025"*.

## Qué hace la aplicación

- **Registro e inicio de sesión** con verificación de email y recuperación de contraseña.
- **Estadísticas personales:** puntuación máxima, posición en el ranking, puntos, monedas y listado de partidas.
- **Ranking global y ranking entre amigos.**
- **Amigos:** búsqueda de usuarios y gestión de la lista de amigos.
- **Chat en tiempo real:** chats individuales y de grupo, con administración de participantes, nombre del grupo y marcado de mensajes como leídos.
- **Perfil:** cambio de nombre de usuario y de foto de perfil.
- **Skins:** el usuario elige su skin y se guarda en su cuenta.
- **Tema claro y oscuro.**

## Tecnologías

| Área | Tecnología |
| --- | --- |
| Framework | Vue 3 con TypeScript |
| Interfaz | Ionic Vue 8 e Ionicons |
| Empaquetado | Vite |
| App móvil | Capacitor 7 (Android) |
| Peticiones HTTP | Axios |
| Tiempo real | STOMP sobre WebSocket (`@stomp/stompjs`) |
| Pruebas | Vitest (unitarias) y Cypress (end to end) |
| Calidad de código | ESLint |

## Arquitectura

```
src/
├── views/        Pantallas (auth, chat, amigos, perfil, estadísticas, skins)
├── stats/        Componentes de ranking, partidas y skins
├── ui/           Componentes reutilizables (carga, errores, tarjetas, avatar)
├── composables/  Lógica compartida: useAuth, useApi, useTheme
├── services/     Cliente REST y WebSocket del chat
├── router/       Rutas de la aplicación
├── config/       Configuración centralizada de la API
├── styles/       Sistema de diseño y variables de tema
└── utils/        Validaciones, fechas y utilidades de usuario
```

El cliente se conecta a una API REST propia (`/auth` para autenticación y `/GameConnect` para datos) y a un endpoint WebSocket (`/ws`) para el chat. La sesión se guarda en `localStorage` con el token del usuario.

El **backend no está en este repositorio.**

## Requisitos

- Node.js 18 o superior
- npm
- Android Studio, solo si quieres compilar la app Android

## Puesta en marcha

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/AntonioCasNav/ProyectoIntegradoVue.git
   cd ProyectoIntegradoVue
   npm install
   ```

2. Crea un archivo `.env` en la raíz a partir de este ejemplo:

   ```env
   VITE_API_BASE_URL=https://tu-servidor
   VITE_API_ENDPOINT=/GameConnect
   VITE_AUTH_ENDPOINT=/auth
   VITE_WS_ENDPOINT=/ws
   VITE_APP_NAME=Game Stats
   VITE_APP_VERSION=1.0.0
   VITE_WS_RECONNECT_ATTEMPTS=5
   VITE_WS_RECONNECT_DELAY=2000
   ```

3. Arranca el servidor de desarrollo:

   ```bash
   npm run dev
   ```

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Servidor de desarrollo con Vite |
| `npm run build` | Comprueba tipos y genera la versión de producción en `dist/` |
| `npm run preview` | Sirve la versión de producción en local |
| `npm run lint` | Ejecuta ESLint |
| `npm run test:unit` | Pruebas unitarias con Vitest |
| `npm run test:e2e` | Pruebas end to end con Cypress |

## Compilar la app Android

1. Genera la versión web:

   ```bash
   npm run build
   ```

2. Sincroniza con Capacitor y abre el proyecto en Android Studio:

   ```bash
   npx cap sync android
   npx cap open android
   ```

## Estado del proyecto

Proyecto académico en desarrollo. Última actividad en el repositorio: junio de 2025.

## Autor

[@AntonioCasNav](https://github.com/AntonioCasNav)

## Licencia

Sin licencia definida. Añade un archivo `LICENSE` si quieres permitir su reutilización.
