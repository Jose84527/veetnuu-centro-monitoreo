# VE'ETNU'U — Centro de Monitoreo

Documento de arquitectura, convenciones y flujo de trabajo del frontend.
Este documento es la referencia viva del proyecto: se actualiza cuando se toma una decisión nueva, no solo al inicio.

---

## 1. Contexto del proyecto

Centro de monitoreo web para el sistema de seguridad personal VeeTnu'u. Recibe y muestra en tiempo real, sobre un mapa, las alertas emitidas desde la app móvil (desarrollada por otro miembro del equipo). Este repositorio cubre exclusivamente el **frontend** del centro de monitoreo (backend y app móvil son repos aparte).

Este proyecto es una reescritura completa desde cero de una versión previa (`veetnuu-monitoreo` legacy), tomando como referencia sus decisiones de diseño visual y algunos aprendizajes de implementación, pero sin heredar su código.

---

## 2. Stack

- Angular 21 (standalone components, Signals)
- TypeScript
- Tailwind CSS
- Angular Router, HttpClient, Functional Interceptors, Reactive Forms
- Node.js 24 LTS / npm
- Docker (despliegue)

---

## 3. Principios de arquitectura

1. **Feature-based.** El código se organiza por dominio funcional, no por tipo de archivo.
2. **Repository pattern para datos.** Cada feature expone un contrato de datos (interfaz) y un repositorio abstracto. Hoy el repositorio se implementa con datos simulados; cuando exista el backend, se agrega una implementación con `HttpClient` y se cambia el *provider* — los componentes no se tocan.
3. **Contenedor vs. presentacional.** Los componentes que hablan con servicios (contenedores) están separados de los que solo reciben `input()` y emiten `output()` (presentacionales).
4. **UI compartida centralizada.** Cualquier pieza visual que se repite (botones, badges, tarjetas base) vive en `shared/ui` y se construye una sola vez.
5. **OnPush por defecto.** Todo componente usa `ChangeDetectionStrategy.OnPush`.
6. **Signals sobre decoradores clásicos.** `input()` / `output()` / `model()` en vez de `@Input()` / `@Output()`.

---

## 4. Estructura de carpetas

```
veetnuu-centro-monitoreo/
├── docs/
│   ├── ARCHITECTURE.md
│   └── bitacora/
│       └── YYYY-MM-DD.md
├── docker/
│   ├── Dockerfile
│   └── nginx.conf
├── docker-compose.yml
├── frontend/
│   └── src/
│       └── app/
│           ├── core/
│           │   ├── guards/
│           │   ├── interceptors/
│           │   ├── services/
│           │   └── layout/
│           ├── shared/
│           │   ├── ui/
│           │   ├── pipes/
│           │   └── directives/
│           └── features/
│               ├── auth/
│               ├── dashboard/
│               ├── alertas/
│               │   ├── data/
│               │   │   ├── alerta.interface.ts
│               │   │   ├── alertas.repository.ts
│               │   │   └── alertas.service.ts
│               │   ├── mocks/
│               │   │   └── alertas-mock.repository.ts
│               │   ├── pages/
│               │   └── components/
│               ├── estaciones/
│               ├── reportes/
│               └── configuracion/
```

Cada feature con datos sigue el mismo patrón `data/` + `mocks/` que `alertas/`.

---

## 5. Convenciones de código

- Nombres de archivos, variables y rutas en **español**, consistente con el dominio del proyecto.
- Componentes: `input()` / `output()`, `OnPush`, sin lógica de negocio (solo orquestación visual).
- Servicios: exponen `Observable<T>` o `Signal<T>`, nunca datos síncronos hardcodeados directamente.
- Los datos simulados **solo existen dentro de `mocks/`** — ningún componente ni servicio "real" contiene arrays de prueba embebidos.
- Piezas visuales repetidas se extraen a `shared/ui` antes de duplicarse una segunda vez.

---

## 6. Flujo de trabajo por feature

1. **Planeación** — se define en conversación qué interfaces, componentes y relaciones necesita la pieza.
2. **Contrato de datos** — se escriben las interfaces y el repositorio (mock) antes del HTML.
3. **Construcción incremental** — se arma por partes, con revisión visual en cada paso.
4. **Revisión** — validación antes de continuar.
5. **Commit(s) semánticos**.
6. **Entrada de bitácora**.

No se avanza a la siguiente feature sin cerrar el ciclo de la anterior.

---

## 7. Git

### Ramas
- `main` — protegida, siempre desplegable. Sin commits directos.
- `feature/<nombre-corto>` — una rama por pieza de trabajo.
- `fix/<nombre-corto>` — correcciones.
- `chore/<nombre-corto>` — tareas de mantenimiento (config, dependencias, docker, etc.).
- Merge a `main` vía Pull Request.

### Commits — Conventional Commits en español
```
tipo(scope): descripción breve en minúsculas, modo imperativo
```
Tipos: `feat`, `fix`, `refactor`, `docs`, `style`, `test`, `chore`

Ejemplos:
- `feat(alertas): agregar listado de incidentes criticos`
- `refactor(shared): extraer componente badge-prioridad`
- `docs(bitacora): sesion 2026-08-09`
- `chore(docker): configurar build multi-stage`

---

## 8. Bitácora de desarrollo

Una entrada por **sesión de trabajo real** en `docs/bitacora/YYYY-MM-DD.md`, con este formato:

```markdown
# Sesión YYYY-MM-DD

## Qué se hizo
- ...

## Decisiones tomadas
- ...

## Pendientes / siguiente sesión
- ...
```

---

## 9. Docker

### Objetivo
Contenedor de producción del frontend, servido por Nginx, construido en multi-stage para mantener la imagen final ligera. `docker-compose.yml` en la raíz queda preparado para anexar el servicio del backend cuando se desarrolle.

### Estructura
- `docker/Dockerfile` — build multi-stage: etapa 1 compila con Node, etapa 2 sirve el `dist/` con Nginx.
- `docker/nginx.conf` — configuración de Nginx para servir una SPA de Angular (fallback a `index.html` en rutas).
- `docker-compose.yml` — orquesta el servicio `frontend`; se le agregará `backend` y `db` en su momento.

### Estado
Pendiente de implementación — se construye en la fase de setup base, una vez confirmado el diagnóstico del entorno local.

---

## 10. Roadmap de construcción

1. Setup base — Angular CLI, Tailwind, Prettier, estructura de carpetas, Docker, primer commit
2. `core` — layout shell, `AuthService` (mock), guards, interceptor
3. `shared/ui` — piezas base reutilizables
4. `dashboard` — mapa en tiempo real
5. `alertas`
6. `estaciones`
7. `reportes`
8. `configuracion`

---

## 11. Diagnóstico de entorno (registro)

_Se completa una vez que el usuario ejecute el diagnóstico local._

| Herramienta | Versión requerida | Versión instalada | Estado |
|---|---|---|---|
| Node.js | 20.19+ / 22.12+ | — | Pendiente |
| npm | — | — | Pendiente |
| Angular CLI | 21.x | — | Pendiente |
| Git | — | — | Pendiente |
| Docker | — | — | Pendiente |
| Docker Compose | — | — | Pendiente |
