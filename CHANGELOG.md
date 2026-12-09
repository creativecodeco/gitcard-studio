# Changelog

Todos los cambios notables en este proyecto serán documentados en este archivo.

## [1.24.0] - 2026-12-09

### ✨ Documentación, Páginas Legales, Centro de Ayuda y Optimización del Monorepo

- **Endpoint de Términos de Servicio y Centro de Ayuda Actualizado**:
  - Agregada ruta dedicada `GET /terms` en `RootController` y actualizadas las páginas legales (`terms.astro`, `privacy.astro`) y las 5 guías del Centro de Ayuda (`/help/*`).
  - Corregido el renderizado HTML de etiquetas `<code>` y `<em>` en `terms.astro` y `privacy.astro`, añadida declaración explícita de analítica agregada (Google Analytics 4) en `privacy.astro` y sincronizado `sitemap.xml.ts` incluyendo `/help/organizations` y `/terms`.
- **Rediseño de README Multilingüe y Captura Real del Studio**:
  - Separada la documentación en [README.md](./README.md) (inglés) y [README.es.md](./README.es.md) (español) eliminando la duplicación de tarjetas SVG en vivo.
  - Incorporada captura en alta definición del Live Studio (`docs/studio-preview.png`) y documentación completa de los 15 endpoints, 18 temas + paleta personalizada, exportación SVG/PNG y soporte de 7 idiomas.
- **Actualización de Políticas de Seguridad y Arquitectura**:
  - Actualizado [SECURITY.md](./SECURITY.md) con el rate limiting por niveles (`300 req/min` general y `60 req/min` sensible), validación regex `owner/repo`, protección SSRF, cookies `HttpOnly` (`gcs_session`), almacenamiento cifrado AEAD y retención anonimizada a 90 días.
  - Sincronizados `.agents/ARCHITECTURE.md` y `CONTRIBUTING.md`.
- **Actualización de Dependencias, Overrides `:peer` y Optimización de Tests**:
  - Actualizado `pnpm` a **`12.28.0`** (monorepo y `Dockerfile`), `@nestjs/*` (`12.6.3`), `@fastify/static` (`11.0.0`, con bloqueo de dotfiles por defecto), `@fastify/compress` (`9.3.1`), `@fastify/helmet` (`13.2.1`), `ioredis` (`6.1.1`), `typeorm` (`1.1.4`), `astro` (`7.4.14`), `vitest` (`5.1.2`), `@playwright/test` (`1.65.2`), `eslint` (`10.16.0`), `@typescript-eslint/*` (`8.75.0`) y `prettier` (`3.10.2`).
  - Migrado el bloque deprecado `peerDependencyRules` a `overrides` con selectores `:peer` y versiones exactas en `pnpm-workspace.yaml`, eliminando overrides redundantes (`fastify`, `happy-dom`) y pasando `pnpm peers check` con 0 incidencias.
  - Habilitada la ejecución paralela de suites en `backend/vitest.config.mts` (`fileParallelism: true`) y mocking de `fetch` en `sponsorsCard.test.ts`, reduciendo el tiempo de pruebas de backend de ~7.5s a ~1.3s.

## [1.23.0] - 2026-11-17

### ⚡ Refinamiento de Métricas de Actividad y Caché de Alto Rendimiento

- **Cálculo Preciso de Usuarios Activos (`getUniqueUsersCount`)**:
  - Optimizado el cálculo en `TypeORMMetricsRepository.getUniqueUsersCount()` mediante consulta relacional `COUNT(DISTINCT u.username)` que excluye usuarios anónimos o no inicializados (`username != 'unknown'`) y contabiliza exclusivamente perfiles con actividad real comprobada (al menos un render de tarjetas en origen Web o GitHub Camo, visitas de perfil, visitas de repositorio registradas en `repo_metrics` o verificación de README).
  - Prevenida la creación de usuarios fantasma `'unknown'` en `recordHit()`, `getOrIncrementProfileViews()` e `incrementRepoViewCounters()`.
- **Capa de Caché en Memoria y Cabeceras HTTP de Rendimiento**:
  - Implementada caché interna con TTL de 60 segundos en `TypeORMMetricsRepository` con invalidación reactiva ante nuevas inserciones y fallback tolerante a fallos.
  - Incorporada cabecera HTTP `Cache-Control: public, max-age=60, s-maxage=60, stale-while-revalidate=30` en el endpoint `GET /api/metrics/users/count`.

## [1.22.0] - 2026-11-17

### 🧪 Suite de Pruebas de Usuario E2E, Aislamiento de Rate Limiting y Resiliencia de Logs

- **Suite Completa de Pruebas de Usuario E2E con Playwright (`frontend/tests-e2e/app.spec.ts`)**:
  - Implementada una suite de 9 pruebas de usuario End-to-End con ejecución en Chromium headless shell y guardián estricto de integridad de registros (`attachZeroErrorLogGuards`).
  - Monitoreo en tiempo real de `console.error`, excepciones no capturadas de página (`pageerror`) y respuestas del servidor con estado HTTP `>= 500` o `429`.
  - Cobertura integral de flujos: carga inicial, aceptación de privacidad, alternancia de modo oscuro/claro, renderizado de las 14 tarjetas, filtrado por categorías (`stats`, `activity`, `repos`, `badges`, `all`), selección dinámica de repositorios (`owner/repo`), cambio de formato (`SVG`/`PNG`), enlace Markdown (`linked`/`raw`), selector de ancho (`card_width`), paleta personalizada `Custom 🎨`, conmutación entre los 7 idiomas (`es`, `en`, `fr`, `de`, `pt`, `ja`, `zh`), generador de README (layouts vertical y tabla 2 columnas) con vista previa HTML en vivo y notificación Toast de portapapeles.
  - Pruebas E2E de seguridad de sesión OAuth, purga automática por detección de manipulación manual en DevTools (`Tamper Guard`), modal GDPR de borrado de datos y desconexión de cuenta.
  - Pruebas E2E de analítica administrativa en `/admin/metrics` con autenticación por cabecera `X-API-Key`, paginación, búsqueda reactiva, visualización de KPIs y auditoría de perfiles en bloque.
  - Prueba de estrés con ráfagas concurrentes contra el backend real de Fastify/NestJS (`/api/metrics/users/count`, `/api/config`, `/api/badge`, `/health`) confirmando cero bloqueos o errores de tasa no esperados.
- **Aislamiento de Buckets de Rate Limiting y Preservación de Códigos HTTP**:
  - Separación de claves de rate limiting en `main.ts` entre rutas sensibles (`sensitive:${ip}`, 10 req/min) y rutas generales (`general:${ip}`, 100 req/min), previniendo inanición de cuota en el contador global de usuarios `/api/metrics/users/count`.
  - Ajuste en `AllExceptionsFilter` para preservar códigos de estado nativos de Fastify (`.statusCode`), reportando errores `429 Too Many Requests` como advertencias y evitando transformaciones a `500 Internal Server Error`.
- **Configuración y Optimización de Vitest en Backend**:
  - Actualizado `backend/vitest.config.mts` con filtro explícito `include: ['tests/**/*.{test,spec}.ts']` para prevenir ejecuciones redundantes en artefactos compilados de `dist/`.

## [1.21.0] - 2026-11-05

### 🔒 Blindaje Criptográfico Integral, Cifrado de Almacenamiento Local/Cookies y Remediación OWASP Top 10

- **Almacenamiento Cifrado e Inmune a Modificación Manual (`Cookies`, `localStorage` y `sessionStorage`)**:
  - Implementado [`secureStorage.ts`](frontend/src/utils/secureStorage.ts) en el frontend con **Cifrado Autenticado con Datos Asociados (AEAD: flujo CTR SHA-256 + IV aleatorio de 96 bits vía `crypto.getRandomValues` + etiqueta HMAC-SHA256 de 128 bits en tiempo constante)** (`gcs_enc_v1.<ivHex>.<cipherHex>.<macHex>`).
  - Ninguna preferencia, usuario o clave de administración (`gh_active_user`, `registered-github-username`, `gh_session_token`, `gitcard-studio-metrics-key`, `theme`, `gitcard_privacy_accepted`, `app_locale`) se almacena en texto plano en `localStorage` ni `sessionStorage`.
  - Guardián de integridad en tiempo real (`secureStorage.installIntegrityGuard`) que detecta y purga automáticamente cualquier valor modificado manualmente desde DevTools o copiado entre claves (`AAD` vinculado a ámbito, origen y nombre de clave), así como sesiones huérfanas.
  - Actualizado [`generateOAuthSessionToken`](backend/src/infrastructure/security/security.ts) y [`decryptOAuthSessionToken`](backend/src/infrastructure/security/security.ts) para emitir tokens de sesión cifrados y autenticados en el servidor con **AES-256-GCM** (`gcss_v2.<iv>.<cipher>.<authTag>`) junto con una cookie de sesión **`gcs_session` (`HttpOnly; SameSite=Lax; Secure`)** en los flujos de GitHub App OAuth y registro PAT.
- **Control de Acceso Estricto (OWASP A01 — Prevención de IDOR, CSRF y Suplantación de Cuenta)**:
  - Remediada vulnerabilidad IDOR en `POST /api/users/export` (`TokensController.exportData`) exigiendo verificación criptográfica de propiedad de la cuenta.
  - Verificación de coincidencia de propietario (`profileData.login === expectedUsername`) en `validateTokenScopes` para impedir envenenamiento de cuentas ajenas al registrar un PAT.
  - Protección CSRF con parámetro `state` criptográfico en el flujo OAuth de GitHub App (`GET /api/auth/github` y `/api/auth/github/callback`).
  - Restringidos `GET /api/users/repos` y `GET /api/users/me/metrics` para que `connected: true`, metadatos de token y repositorios privados/de organización solo se devuelvan cuando el solicitante presenta una sesión cifrada o PAT válido perteneciente al propietario (`isAuthorizedOwner`).
  - Eliminado el envío de `METRICS_KEY` por query string (`?key=...`) en el panel `/admin/metrics`, transmitiéndose exclusivamente mediante la cabecera HTTP `x-api-key`.
- **Seguridad Criptográfica, Sanitización XSS/SVG y Prevención de SSRF/DoS (OWASP A02, A03, A05, A10)**:
  - Cifrado AES-256-GCM versionado (`v1:encrypted:authTag`) con retrocompatibilidad y validación obligatoria de `ENCRYPTION_KEY` (mínimo 32 caracteres) y `GITHUB_WEBHOOK_SECRET` en producción, más verificación HMAC de webhooks sobre `req.rawBody` en tiempo constante.
  - Sanitización estricta de fuentes (`getFontFamily` whitelist), colores (`sanitizeColor`), atributos `width` y etiquetas `<title>`/`<desc>` en `rankCard.ts`, `trophiesCard.ts`, `repoCard.ts`, `languagesCard.ts` y `topReposCard.ts`.
  - Añadidas cabeceras de seguridad `Content-Security-Policy: default-src 'none'; img-src data:; style-src 'unsafe-inline'` y `X-Content-Type-Options: nosniff` en todas las respuestas SVG de `CardsController`.
  - Validación anti-SSRF (`validateAvatarUrl`), bloqueo de redirecciones (`redirect: 'error'`), validación de MIME `image/*` y límite de 5 MB en `avatar.ts`.
  - Límite de entrada SVG (512 KB) y caché LRU acotada por SHA-256 en el conversor PNG (`imageConverter.ts`), además de _rate-limiting_ escalonado en `main.ts` (`30 req/min` en rutas sensibles y `300 req/min` en tarjetas).
- **Resiliencia en Renovación de Tokens OAuth, Persistencia de Métricas y Calidad de Código**:
  - Implementado mutex por usuario (`inFlightTokenRefreshes`) en `refreshGitHubAppToken` (`security.ts`) para evitar condiciones de carrera cuando múltiples tarjetas solicitan simultáneamente la renovación de un `refresh_token` de un solo uso.
  - Añadidas las columnas `tech_stack_web` y `tech_stack_github` en `UserMetric.ts` y migración automática en `database.ts`, eliminando los ternarios anidados en `TypeORMMetricsRepository.ts` y `webhooks.controller.ts`.
  - Optimizada la carga inicial de tarjetas en `CardPreview.astro` e `index.astro` para evitar bloqueos del overlay `#global-loading` en imágenes con `display: none`.
- **Actualización y Sincronización de Dependencias Monorepo (`package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml`, `Dockerfile`)**:
  - **Gestor de Paquetes**: Actualizado `pnpm` a **`12.21.0`** en `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` y `Dockerfile`.
  - **Root (`package.json`)**: `@typescript-eslint/eslint-plugin` y `@typescript-eslint/parser` (`8.73.0`), `eslint` (`10.15.0`) y `prettier` (`3.10.1`).
  - **Backend (`backend/package.json`)**: `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-fastify` y `@nestjs/testing` (`12.5.1`), `@fastify/cors` (`11.4.3`), `@fastify/static` (`10.1.11`), `@fastify/compress` (`9.3.0`), `@fastify/etag` (`6.2.2`), `@fastify/rate-limit` (`11.2.2`), `fastify` (`5.12.8`), `typeorm` (`1.1.3`), `dotenv` (`18.0.10`), `@types/node` (`26.6.6`), `tsc-alias` (`1.9.10`) y `vitest` (`5.1.0`).
  - **Frontend (`frontend/package.json`)**: `astro` (`7.4.12`), `@playwright/test` (`1.65.1`) y `vitest` (`5.1.0`).
  - **Workspace (`pnpm-workspace.yaml`)**: Sincronizado `overrides.fastify` a `5.12.8`, añadido `peerDependencyRules.allowedVersions` para `ioredis` (`6.0.0`) y `typescript` (`7.0.2`), y actualizado `minimumReleaseAgeExclude`.

## [1.20.0] - 2026-10-27

### ✨ Nuevas Características

- **Tarjeta SVG de Visitas del Proyecto (`GET /api/repo-views`) y Contador por Proyecto (`GET /api/views?repo=...`)**:
  - Implementado el presentador SVG [`repoViewsCard.ts`](backend/src/adapters/presenters/repoViewsCard.ts) y el caso de uso [`GetRepoViewsCardUseCase.ts`](backend/src/use-cases/cards/GetRepoViewsCardUseCase.ts) que generan una tarjeta estilizada por repositorio mostrando metadatos del proyecto (propietario, nombre, descripción, lenguaje principal, estrellas y forks) junto con una insignia destacada de visitas en tiempo real.
  - Extendido el endpoint `GET /api/views` y el caso de uso [`RecordRepoViewUseCase.ts`](backend/src/use-cases/metrics/RecordRepoViewUseCase.ts) para soportar el parámetro opcional `repo`, permitiendo llevar contadores independientes por repositorio sin incrementar ni contaminar las visitas globales del perfil.
  - Creada la entidad PostgreSQL [`RepoMetric`](backend/src/infrastructure/database/entities/RepoMetric.ts) (`repo_metrics`) con clave primaria compuesta `(username, repo)` y trazabilidad de impactos desde GitHub Camo y Web Directa, integrada en los flujos GDPR de exportación (`ExportUserDataUseCase`) y purga (`PurgeUserDataUseCase`), así como en el verificador de READMEs (`VerifyUserReadmeUseCase`).
- **Selector de Repositorios Accesibles y Soporte de Organizaciones (`GET /api/users/repos`)**:
  - Añadido el endpoint `GET /api/users/repos` en [`AuthController`](backend/src/modules/auth/auth.controller.ts) y la propiedad `accessible_repos` en `GET /api/users/me/metrics` para listar automáticamente todos los repositorios a los que el usuario tiene acceso (propios, colaborador y miembro de organizaciones si está autenticado con PAT o GitHub App; o repositorios públicos en modo público).
  - Actualizada la validación [`GITHUB_REPO_REGEX`](backend/src/domain/entities/Validation.ts) y [`ApiGitHubRepository.getFeaturedRepo`](backend/src/adapters/repositories/ApiGitHubRepository.ts) para admitir tanto el formato `owner/repo` (ej. `creativecodeco/ui`) como solo el nombre corto `repo` (ej. `ui`), resolviendo automáticamente repositorios alojados en organizaciones o de colaborador cuando no existen bajo el namespace personal del usuario.
  - Incorporado en [`PrivateTokenModal.astro`](frontend/src/components/PrivateTokenModal.astro) un selector desplegable (`#repo-select-auth`), campo de texto sincronizado (`#repo-input-auth`) y autocompletado (`#user-repos-datalist`) disponible tanto en modo público como con cuenta conectada (PAT / GitHub App).
- **Integración en Estudio Web, Métricas del Usuario y Panel de Administración**:
  - Añadida la tarjeta **Visitas del Proyecto (Repositorio)** en la galería principal de [`index.astro`](frontend/src/pages/index.astro) bajo las pestañas **Todas (14)** y **Repositorios (4)**.
  - Actualizado el panel de métricas personales del usuario en [`PrivateTokenModal.astro`](frontend/src/components/PrivateTokenModal.astro) con el contador de **Visitas Proyectos** (`#metric-repo-views`) y el desglose detallado de visitas por cada repositorio (`#metric-repo-breakdown`).
  - Actualizado el dashboard administrativo [`admin/metrics.astro`](frontend/src/pages/admin/metrics.astro) con tarjetas KPI de **Visitas Proyectos** y **Renders Repo Views**, integración en la gráfica de distribución de tarjetas y columna dedicada **Visitas Proyectos** con tooltip de desglose por repositorio en la tabla de usuarios.
  - Traducciones completas añadidas en los 7 idiomas soportados (`es`, `en`, `fr`, `de`, `pt`, `ja`, `zh`).

## [1.19.1] - 2026-10-26

### 🔒 Auditoría de Seguridad, Sincronización y Actualización de Dependencias Monorepo

- **Remediación de Vulnerabilidades (`pnpm audit` — 0 vulnerabilidades)**:
  - Actualizado `happy-dom` a **`21.0.4`** (y fijado en `overrides` de `pnpm-workspace.yaml`) para corregir la vulnerabilidad High `GHSA-834v-8h66-3h79` (`CVE-2026-33943`).
  - Actualizado `fastify` a **`5.12.7`** (y fijado en `overrides` de `pnpm-workspace.yaml`) para corregir la vulnerabilidad Low `GHSA-389g-gv7q-r4x8`.
- **Actualización de Dependencias Exactas**:
  - **Root (`package.json`)**: `prettier-plugin-astro` (`1.1.2`).
  - **Backend (`backend/package.json`)**: `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-fastify` y `@nestjs/testing` (`12.2.0`), `@fastify/compress` (`9.2.2`), `@fastify/cors` (`11.3.1`), `@fastify/etag` (`6.2.1`), `@fastify/helmet` (`13.2.0`), `@fastify/rate-limit` (`11.2.1`), `@fastify/static` (`10.1.7`), `fastify` (`5.12.7`), `typeorm` (`1.1.2`), `dotenv` (`18.0.9`), `@types/node` (`26.6.5`), `tsc-alias` (`1.9.9`) y `vitest` (`5.0.5`).
  - **Frontend (`frontend/package.json`)**: `astro` (`7.4.2`), `@astrojs/check` (`0.9.12`), `@playwright/test` (`1.64.1`), `happy-dom` (`21.0.4`) y `vitest` (`5.0.5`).
- **Sincronización de Versión Monorepo**:
  - Actualizada la versión del proyecto a **`v1.19.1`** de forma sincronizada en `root`, `backend`, `frontend`, `sonar-project.properties` y `.agents/ARCHITECTURE.md`.

## [1.19.0] - 2026-10-13

### 🚀 Vitrina Visual de Tarjetas y Enlaces Clicables de Adquisición

- **Vitrina Visual en Vivo en README (`README.md`)**:
  - Incorporada una galería visual responsiva en tablas con previsualizaciones reales generadas por la API en producción en diversos temas (`dark`, `tokyonight`, `neon`, `radical`, `glassmorphism`, `solarized`).
  - Añadida una matriz comparativa detallada (_Why GitCard Studio?_) contrastando el proyecto frente a alternativas tradicionales en resiliencia de límites de tasa, soporte de repositorios privados, compatibilidad con proxy Camo de GitHub, matriz de hábitos de commit 7x24 y cumplimiento OWASP Top 10.
  - Sincronizada la documentación completa en inglés y español con insignias interactivas.
- **Formato de Enlace Markdown en el Panel de Control (`ControlPanel.astro` & `index.astro`)**:
  - Añadido el control _Enlace en Markdown_ (`link-style-select`) con modos _Tarjeta Clicable (Recomendado)_ y _Solo Imagen_.
  - Actualizada la generación dinámica para envolver el código copiado de cada tarjeta individual y el `README.md de Ejemplo` con enlaces clicables hacia el estudio web interactivo (`[![Título](url)](generator_url)`).
- **Utilidad de Generación de README (`readmeGenerator.ts`)**:
  - Añadido el parámetro opcional `linkCards` para envolver tarjetas en enlaces clicables preservando retrocompatibilidad total.
  - Añadida suite de pruebas unitarias en `sampleReadme.test.ts`.
- **Sincronización de Internacionalización (7 Idiomas)**:
  - Añadidas las claves `link_style_label`, `link_style_linked` y `link_style_raw` a todos los diccionarios de i18n (`es.ts`, `en.ts`, `fr.ts`, `de.ts`, `pt.ts`, `ja.ts`, `zh.ts`).
- **Sincronización de Versión Monorepo**:
  - Actualizada la versión del proyecto a **`v1.19.0`** de forma sincronizada en `root`, `backend`, `frontend` y `sonar-project.properties`.

## [1.18.1] - 2026-10-07

### 🧹 Correcciones de SonarCloud & Calidad de Código

- **Corrección de Code Smells & Advertencias de SonarCloud**:
  - Extraído el inicializador de conexión asíncrono de Redis fuera del constructor en `RedisCacheAdapter.ts` mediante `initRedisConnection()`.
  - Simplificada la expresión regular de limpieza de URLs en `errorCard.ts` (`\S+`) para prevenir el cálculo de tiempo super-lineal debido a backtracking.
  - Reemplazadas las funciones globales `parseInt` y `parseFloat` por `Number.parseInt` y `Number.parseFloat` en los presentadores de tarjetas y ayudantes de consulta (`languagesCard.ts`, `statsCard.ts`, `theme.ts`, `card-query.helpers.ts`).
  - Reemplazado `isNaN` por `Number.isNaN` en `rankCard.ts`.
  - Removido el operador ternario redundante en `statsCard.ts` (`itemsPerRow = 3`).
  - Agregado manejo explícito con `await` en todas las llamadas a `clearCache` en repositorios, controladores de Fastify/NestJS y Casos de Uso (`CachedGitHubRepository.ts`, `auth.controller.ts`, `cards.controller.ts`, `tokens.controller.ts`, `RegisterOAuthTokenUseCase.ts`, `RegisterUserTokenUseCase.ts`, `RevokeUserTokenUseCase.ts`).
- **Sincronización de Versión Monorepo**:
  - Actualizada la versión del proyecto a **`v1.18.1`** de forma sincronizada entre los paquetes de `root`, `backend` y `frontend`.

## [1.18.0] - 2026-10-07

### 🌐 Arquitectura Modular de i18n, Cobertura del 100% y Corrección en Métricas

- **Arquitectura Modular de i18n (`frontend/src/utils/i18n/`)**:
  - Refactorizado el diccionario de internacionalización anteriormente monolítico en 7 archivos independientes dentro de `frontend/src/utils/i18n/locales/` (`es.ts`, `en.ts`, `fr.ts`, `de.ts`, `pt.ts`, `ja.ts`, `zh.ts`).
  - Definido `LocaleDictionary = Record<TranslationKey, string>` en `types.ts` para garantizar a nivel de compilación en TypeScript que cualquier clave añadida en Español debe existir obligatoriamente en los demás 6 idiomas.
- **Traducción Completa de Interfaz, Notificaciones & Tooltips**:
  - Sincronizadas 13 claves en todos los diccionarios (`loading`, `account_active_status`, `guide_public_title`, `guide_app_title`, `guide_pat_title`, `btn_download_svg_title`, `btn_download_png_title`, `privacy_banner_aria_label`, `msg_account_disconnected`, `msg_no_active_user_export`, `msg_export_success`, `msg_export_error`, `readme_preview_section_title`).
  - Actualizada la función `updateDomTranslations()` para dar soporte a tooltips (`[data-i18n-title]`), placeholders y etiquetas accesibles (`[data-i18n-aria-label]`).
  - Internacionalizadas notificaciones toast dinámicas en `PrivateTokenModal.astro` y textos de componentes en `CardPreview.astro` y `PrivacyConsentBanner.astro`.
- **Corrección en Persistencia de Métricas Backend**:
  - Corregido mapeo de la propiedad `tech-stack` a `tech_stack` en `TypeORMMetricsRepository.ts` para alinearse con la entidad `UserMetric` en TypeORM/PostgreSQL.
- **Regla de Proyecto Registrada**:
  - Creada la regla `.agents/rules/i18n-synchronization.md` documentando la arquitectura modular de i18n y la regla de sincronización estricta.
- **Sincronización de Versión Monorepo**:
  - Actualizada la versión del proyecto a **`v1.18.0`** de forma sincronizada en `root`, `backend` y `frontend`.

## [1.17.0] - 2026-10-07

### 🚫 Manejo de Usuarios Inexistentes, Cancelación de Peticiones y Notificaciones Toast

- **Cancelación Activa de Peticiones (`AbortController`)**:
  - Implementado un `AbortController` global (`activeCardFetchController`) en la vista del frontend (`index.astro`) para abortar de inmediato las peticiones HTTP y descargas de tarjetas en vuelo al consultar un usuario o cambiar de búsqueda.
- **Detección Temprana y Toast de Error (`msg_user_not_found`)**:
  - Incorporada verificación síncrona/asíncrona de existencia de usuario en GitHub. Si el usuario no existe (`404` / `Usuario no encontrado`), se abortan todas las demás solicitudes de tarjetas, se oculta el overlay de carga, se limpian las imágenes en vista previa configurando placeholders de error y se dispara un Toast de notificación localizado (`msg_user_not_found`).
- **Sincronización de Versión Monorepo**:
  - Actualizada la versión del proyecto a **`v1.17.0`** de forma sincronizada entre `root`, `backend` y `frontend`.

## [1.16.0] - 2026-10-07

### 📦 Actualización de Versión, Documentación e Integridad Monorepo

- **Gestión Estricta de Versiones Monorepo**:
  - Incrementada la versión del proyecto a **`v1.16.0`** de forma sincronizada en los paquetes raíz (`gitcard-studio`), backend (`gitcard-studio-backend`) y frontend (`gitcard-studio-frontend`).
  - Sincronización y actualización de dependencias monorepo (`@typescript-eslint/*` 8.71.1, `dotenv` 18.0.6, `nanoid` 3.3.20, `postcss` 8.5.29, `vite` 8.3.3, `@playwright/test` 1.64.0) alineadas con la configuración del proyecto.
- **Verificación Completa de Integridad y Arquitectura**:
  - Ejecución de la suite completa de agentes de escaneo (`security`, `code-integrity`, `architecture`, `best-practices`, `dependencies`) y verificación previa a la liberación del build de producción.

## [1.15.0] - 2026-10-04

### 📦 Sincronización y Estabilización de Dependencias Monorepo

- **Gestión Estricta de Dependencias**:
  - Actualizadas dependencias del monorepo a versiones fijas estables (`@eslint/js` 10.0.1, `@typescript-eslint/*` 8.71.0, `eslint` 10.12.0, `eslint-config-prettier` 10.1.8, `globals` 17.13.0, `prettier` 3.9.9, `pnpm` 12.9.1).
  - Verificación y alineación del 100% de las dependencias exactas y compartidas entre raíz, `backend` y `frontend`.
- **Verificación de Auditoría e Integridad**:
  - Ejecución y paso limpio del escaneo integral de agentes (`security`, `code-integrity`, `architecture`, `best-practices`, `dependencies`).

## [1.14.0] - 2026-09-24

### 📈 Desglose Analítico de Métricas (Formato, Idioma y Temas)

- **Persistencia de Contexto Extendido en Base de Datos (`RequestLog`)**:
  - Incorporadas columnas `theme`, `format` (SVG / PNG) y `locale` (ES / EN) en las entidades TypeORM e interfaces de dominio `HitContext`.
  - Agregación eficiente en la base de datos PostgreSQL utilizando `COALESCE` para garantizar el conteo retrocompatible con registros históricos.
- **Nuevo Endpoint Autenticado (`GET /api/metrics/breakdown`)**:
  - Endpoint de métricas desglosadas por formato, idioma y temas preferidos por los usuarios, protegido con `METRICS_KEY`.
- **Visualización en Dashboard Administrativo (`/admin/metrics`)**:
  - Incorporado nuevo gráfico interactivo Chart.js (`#chart-breakdown`) en la interfaz de métricas para visualizar las preferencias del usuario en tiempo real.

## [1.13.0] - 2026-09-24

### ✨ Selección Multi-formato (SVG / PNG) y Generador de Temas Personalizados

- **Selector de Formato de Salida en UI (`ControlPanel.astro`)**:
  - Incorporado menú desplegable interactivo para alternar entre el formato vectorial animado (`SVG`) y la renderización en alta resolución (`PNG`) generada en backend mediante `@resvg/resvg-js`.
- **Panel de Personalización Dinámica de Colores (Custom Theme Colors)**:
  - Añadido selector de color (`color pickers`) interactivo para Fondo (`bg_color`), Título (`title_color`), Texto (`text_color`), Acento/Iconos (`icon_color`) y Borde (`border_color`).
  - Actualización automática de la vista previa de las 12 tarjetas y del código Markdown listo para copiar.
- **Sincronización de pnpm (12.6.0) y Actualización de Dependencias Monorepo**:
  - Actualizado el gestor de paquetes a **`pnpm@12.6.0`** en el `Dockerfile` (etapas `builder` y `runner`), `package.json`, `pnpm-workspace.yaml` y la documentación (`.agents/ARCHITECTURE.md`).
  - Actualizadas dependencias del monorepo (`astro` 7.3.4, `fastify` 5.12.5, `@nestjs/*` 12.1.0, `@typescript-eslint/*` 8.70.1, `eslint` 10.11.0, `prettier` 3.9.9, `vitest` 5.0.1) a sus versiones fijas exactas.

## [1.12.2] - 2026-09-14

### 📜 Actualización y Sincronización Integral de Términos y Privacidad

- **Política de Privacidad (`privacy.astro`)**:
  - Actualizada la especificación criptográfica para reflejar el cifrado autenticado de alta seguridad **`AES-256-GCM`** con vectores de inicialización (IV) únicos y base de datos PostgreSQL, sustituyendo referencias legadas.
  - Documentada formalmente la integración dual: conexión 1-clic con **GitHub App** (OAuth de solo lectura de metadatos con tokens resguardados exclusivamente en backend) y **Personal Access Tokens (PAT)** Fine-grained con alcance mínimo.
  - Documentados los mecanismos de autoservicio para el Derecho al Olvido y RGPD / Ley 1581: acción inmediata de **"Desconectar"**, purga atómica irreversible con **"Eliminar Mi Cuenta y Datos"** (`DELETE /api/users/me`) y portabilidad de datos con **"📥 Descargar mis Datos (JSON)"** (`POST /api/users/export`).
- **Términos de Servicio (`terms.astro`)**:
  - Actualizada la fecha de vigencia a **14 de Septiembre, 2026**.
  - Detallada la suite completa de tarjetas y widgets SVG disponibles (matriz horaria 7x24 de hábitos de commit, racha de contribución, rango de desarrollador, trofeos, sponsors, repositorios top y contador de visitas).
  - Incorporadas cláusulas de uso responsable para herramientas de auditoría en tiempo real y refresco de caché.
- **Armonización de Marca y Logotipo**:
  - Homogeneizado el encabezado del logotipo con la marca oficial **`GitCard Studio`** en todas las páginas de ayuda (`help/*.astro`), privacidad y términos.
  - Actualizada la etiqueta por defecto en insignias SVG (`badge.presenter.ts`) a `'gitcard studio'`.
- **Sincronización de pnpm (12.6.0) y Actualización de Dependencias**:
  - Actualizado el gestor de paquetes a **`pnpm@12.6.0`** en el `Dockerfile` (etapas `builder` y `runner`), alineado con `packageManager` en `package.json`, `pnpm-workspace.yaml` y la documentación del proyecto (`.agents/ARCHITECTURE.md`).
  - Actualizadas dependencias del monorepo (`astro`, `fastify`, `@nestjs/*`, `@typescript-eslint/*`, `eslint`, `prettier`, `astro-eslint-parser`, `vitest`) a sus versiones fijas estables.

## [1.12.1] - 2026-09-14

### 🔄 Corrección del Flujo de Desconexión y Restauración de UI OAuth

- **Restauración Inmediata del Botón de Conexión (`PrivateTokenModal.astro`)**:
  - Corregido el problema donde `#token-unregistered` retenía la clase CSS `hidden` tras desconectar la cuenta, impidiendo que el botón `[ 🐙 Conectar con GitHub App ]` reapareciera.
  - Al pulsar "Desconectar", la interfaz ahora activa de forma directa la pestaña de GitHub App (`switchModeTab('app')`) y remueve la clase `hidden`, garantizando que el usuario visualice inmediatamente el botón de reconexión.
  - En `switchModeTab('app')`, asegurada la remoción automática de `hidden` en `#token-unregistered` siempre que no exista una sesión activa.
  - Se añadió notificación tipo toast (`triggerToast('Cuenta desconectada exitosamente.')`) para retroalimentación instantánea al usuario.
- **Sincronización de Estado Global en Frontend (`index.astro`)**:
  - Invocado `showUnregisteredState()` en el listener del evento global `app:user-disconnected` para resetear el DOM del cliente de forma sincronizada.
- **Soporte de Desconexión para Cuentas OAuth en Backend (`auth.controller.ts`)**:
  - Adaptada la verificación de tokens en `disconnectAccount` (`POST /api/auth/disconnect`) y `deleteUserAccount` (`DELETE /api/users/me`) para admitir la desconexión y purga de usuarios con tokens OAuth tipo `app_user` gestionados a nivel de servidor, sin requerir token en el cliente y preservando la verificación estricta para tokens PAT.
  - Añadidas pruebas unitarias en `backend/tests/auth.test.ts` para cubrir la desconexión de cuentas OAuth y eliminación de caché.

## [1.12.0] - 2026-09-14

### 🔍 Auditoría de READMEs en GitHub & Detección en Tiempo Real

- **Verificación de Uso de GitCard Studio en Perfiles**: Implementado el caso de uso `VerifyUserReadmeUseCase` para auditar el contenido de los READMEs de perfil en GitHub (`https://github.com/{username}/{username}`), detectando de forma automatizada tarjetas incrustadas (`stats`, `languages`, `repo`, `streak`, `rank`, `views`, etc.) o menciones de marca.
- **Auditoría Masiva de Perfiles (`POST /api/metrics/verify-readmes-batch`)**: Nuevo endpoint administrativo protegido con `METRICS_KEY` que ejecuta auditorías en paralelo controlado (concurrencia de 4 peticiones) sobre la totalidad de los usuarios registrados en `user_metrics`, deduplicando usuarios y actualizando métricas globales.
- **Auditoría Individual (`POST /api/metrics/verify-readme`)**: Endpoint para auditar y validar individualmente perfiles con feedback instantáneo.
- **Validación y Refresco Forzado de Caché**:
  - Incorporado el parámetro `forceRefresh` para invalidar y purgar claves `readme:${username}` antes de solicitar el contenido en GitHub, evitando auditorías con datos obsoletos.
  - Implementado `isReadmeCached` en `CachedGitHubRepository` para validar que la caché ha sido reindexada y confirmada con el contenido fresco de GitHub.
  - El resultado de la auditoría expone indicadores `cacheRefreshed` y `cacheValidated`.

### 📊 Panel de Administración de Métricas (`/admin/metrics`)

- **Botón "Auditar Todos"**: Añadido control interactivo con indicador visual de progreso y animación para auditar en lote todos los perfiles de la base de datos.
- **Toggle de Refresco de Caché**: Checkbox "Actualizar Caché" para controlar si la auditoría consulta en vivo GitHub o lee de caché.
- **Insignia Dinámica de Estado**: Badge contextual (`#audit-status-badge`) con mensajes en tiempo real sobre el progreso de auditoría y validación de caché.
- **KPI de READMEs Confirmados**: Tarjeta de métricas `#kpi-verified` que refleja en tiempo real la cantidad de usuarios activos con GitCard Studio en su README.
- **Diferenciación de Origen de Tráfico**: Distinción clara en la tabla de usuarios entre peticiones reales desde GitHub Camo (`last_github_hit`), previsualizaciones directas de la web (`last_web_hit`) y estado de verificación del README.

### 🗄️ Base de Datos & Migración Automática

- **Ampliación de `UserMetric`**: Agregadas las columnas `readme_verified` (boolean), `readme_verified_at` (timestamp), `detected_cards` (varchar), `last_github_hit` (timestamp) y `last_web_hit` (timestamp).
- **Migración Idempotente**: Incorporada sentencia `ALTER TABLE user_metrics ADD COLUMN IF NOT EXISTS ...` en `database.ts` para despliegues fluidos sin pérdida de datos.

## [1.11.0] - 2026-09-07

### 🛡️ Mitigación de Alertas de Seguridad CodeQL (OWASP & CWE)

- **Validación Estricta de URLs de la API de GitHub (Alerta #83, CWE-20)**: Reemplazada la comprobación de subcadenas `url.includes('https://api.github.com/user/repos')` por parseo seguro mediante `new URL(url)` en `ApiGitHubRepository.ts`, validando estrictamente que el origen coincida con `https://api.github.com` y comprobando directamente la propiedad `pathname !== '/user/repos'` para prevenir falsificaciones o bypasses de subcadenas.
- **Prevención Integral de Reflected XSS en Insignias SVG (Alerta #82, CWE-79)**:
  - **Barrera de Reemplazo en `sanitizeBadgeLabel`**: Actualizada la función para aplicar una expresión regular global con clase de caracteres invertida (`trimmed.replace(/[^a-z\d\s\-_.:/]/gi, '')`), garantizando una barrera formal de sanitización reconocida por CodeQL.
  - **Reconstrucción Numérica Segura en `sanitizeColor`**: Implementada la reconstrucción limpia de colores mediante `parseInt` y `parseFloat` para componentes RGB/RGBA y HSL/HSLA, y extracción limpia de caracteres hexadecimales (`[0-9a-fA-F]`), impidiendo que valores contaminados de entrada alcancen el atributo SVG `fill`.
  - **Escape de Atributos SVG en Presentadores**: Asegurado el escape estricto con `escapeXml` de los colores de fondo e insignias (`labelBg`, `valueBg` y `rightColor`) en `badge.presenter.ts` y `viewsBadge.ts`.
  - **Blindaje Universal en `escapeXml`**: Asegurado que todas las rutas de ejecución en `escape.ts` ejecuten el reemplazo global de entidades XML (`&lt;`, `&gt;`, `&amp;`, `&apos;`, `&quot;`) para cualquier tipo de dato de entrada.

### 🤖 Agente Especializado de Dependencias (`dependency-agent`)

- **Nuevo Agente de Auditoría de Dependencias**: Creadas las directivas `.agents/rules/dependency-agent.md`, la habilidad `.agents/skills/dependency-agent/SKILL.md` y el script de escaneo `.agents/skills/dependency-agent/scripts/dependency-scan.js`.
- **Integración en la Suite de Escaneo**: Añadido el comando `pnpm deps:scan` e integrado en `pnpm scan:all` para auditar automáticamente que todas las dependencias usen versiones exactas (sin `^` o `~`), estén sincronizadas entre `package.json`, `backend/package.json` y `frontend/package.json`, y mantengan alineado el lockfile.

### 🚀 Rendimiento HTTP, Compresión y Optimización Global

- **Compresión y ETags Nivel Servidor (`@fastify/compress` & `@fastify/etag`)**: Registrados los módulos `@fastify/compress@9.2.0` (Brotli/Gzip) y `@fastify/etag@6.2.0` en `main.ts`, reduciendo entre 60% y 80% el tamaño del payload y permitiendo respuestas `304 Not Modified`.
- **Ajuste de Conexiones Fastify (Keep-Alive & Timeouts)**: Configurado `keepAliveTimeout: 65000` y `headersTimeout: 66000` en `FastifyAdapter` para optimizar la estabilidad en proxies inversos (Cloudflare/Nginx/Traefik).
- **Pool de Conexiones TypeORM (PostgreSQL)**: Configurado el pool de conexiones con `max: 20`, `idleTimeoutMillis: 30000` y `connectionTimeoutMillis: 3000` en `database.ts`.
- **Estrategia de Evicción LRU en Caché Memoria**: Implementado un límite de 5.000 entradas y evicción LRU en `MemoryCacheAdapter` (`RedisCacheAdapter.ts`) para evitar fugas de RAM.
- **Minificación de HTML y CSS en Astro (`compressHTML` & `content-visibility`)**: Activado `compressHTML: true` en `astro.config.mjs`, añadido `<link rel="dns-prefetch" href="https://api.github.com" />` en `BaseLayout.astro` y configurado `content-visibility: auto` en `global.css`.
- **Minificación de Marcado SVG (`minifySvg`)**: Creada la función `minifySvg` en `escape.ts` para eliminar indentaciones redundantes y espacios entre etiquetas XML en la generación de tarjetas SVG.

### 📦 Actualización de Dependencias

- **Actualización de Paquetes en Monorepo**: Actualizados `@typescript-eslint/eslint-plugin` y `@typescript-eslint/parser` a `8.70.0` en `package.json`, y `@types/node` a `26.5.0` en `backend/package.json` (manteniendo `fastify@5.12.1` alineado con `@nestjs/platform-fastify@12.0.1`).
- **Sincronización de pnpm (12.3.4)**: Actualizado el gestor de paquetes a `pnpm@12.3.4` en el `Dockerfile` (etapas `builder` y `runner`), alineado con `packageManager` en `package.json` y la documentación del proyecto (`.agents/ARCHITECTURE.md`).

## [1.10.5] - 2026-09-04

### 📦 Optimización y Saneamiento del Árbol de Dependencias

- **Eliminación Total de `overrides` Obsoletos**: Removidos los bloques de anulación de versiones en `package.json`, `backend/package.json` y `pnpm-workspace.yaml`.
- **Desbloqueo de `find-my-way` (9.7.0 → 9.9.0)**: Eliminada la anulación que forzaba el downgrade a 9.7.0, resolviendo naturalmente a la versión `9.9.0` requerida por NestJS 12 y compartida sin conflictos con Fastify.
- **Limpieza de `brace-expansion`**: Eliminada la anulación a 5.0.9 al ser resuelta de manera nativa y segura por `minimatch@10.2.6 (^5.0.8)` sin vulnerabilidades detectadas.
- **Alineación de `fastify` (5.12.1)**: Estandarizada la versión exacta en `backend/package.json` a `5.12.1`, coincidiendo con `@nestjs/platform-fastify@12.0.1` y eliminando conflictos de tipos TypeScript en `FastifyInstance`.
- **Actualización de Dependencias**: Actualizados `vitest@5.0.0`, `astro@7.3.1`, `@playwright/test@1.63.0`, `happy-dom@20.14.0`, `typeorm@1.1.1`, `@types/node@26.4.1`, `tsc-alias@1.9.4` y `tsx@4.23.13`.
- **Soporte `DATABASE_URL` y Resiliencia**: Añadido soporte de conexión completa mediante `DATABASE_URL` en `database.ts` con fallback a credenciales individuales.
- **Indexación de Base de Datos**: Creados índices en `RequestLog` (`username` y `created_at`) para acelerar consultas analíticas y reportes.
- **Prevención de Caché en Respuestas de Error**: Añadida cabecera `Cache-Control: no-cache, no-store, must-revalidate` en tarjetas SVG de error (400 y 500) en `CardsController.ts`.
- **Inyección Limpia en Casos de Uso**: Refactorizado `ExportUserDataUseCase` y `tokens.module.ts` para inyectar `Repository<UserToken>` a través del constructor.
- **Accesibilidad Web (a11y)**: Sincronizado dinámicamente el atributo `lang` en `<html>` de `BaseLayout.astro` y añadido `aria-label` descriptivo en `ThemeToggle.astro`.

## [1.10.4] - 2026-08-29

### 🧪 Expansión de Cobertura de Pruebas Unitarias

- **Pruebas Unitarias de Controladores (`cards.controller.spec.ts`)**: Integradas 7 pruebas unitarias para el `CardsController` verificando la renderización de tarjetas, cabeceras HTTP `Content-Type: image/svg+xml`, purga explícita de caché (`cache=false`, `refresh=true`) y gestión de contadores de visitas de perfil.
- **Validación y Parseo de Parámetros (`cardQueryHelpers.spec.ts`)**: Agregadas pruebas para `extractThemeOverrides` y `extractCardWidth` validando alias de color (`bg_color`, `icon_color`, `lang`), sanitización estricta y rechazo de payloads XSS.
- **Utilidades de Escape e Infraestructura (`escape.spec.ts` & `allExceptionsFilter.spec.ts`)**: Creadas suites de prueba para sanitización de caracteres especiales XML en `escapeXml` y captura de excepciones globales con `AllExceptionsFilter` (400 Bad Request y 500 Internal Server Error).
- **Actualización de Documentación de Arquitectura (`.agents/ARCHITECTURE.md`)**: Sincronizado el recuento de pruebas unitarias backend a 32 archivos y 132 pruebas aprobadas.

## [1.10.3] - 2026-08-29

### 🛡️ Depuración Automática de Tokens Inválidos & Fallback de Endpoints GitHub API

- **Manejo de Errores de Refresco (`bad_refresh_token`)**: Actualizado `security.ts` para eliminar automáticamente registros de tokens obsoletos o revocados (`tokenRepo.deleteToken(username)`) cuando la llamada a la API de GitHub OAuth retorna `bad_refresh_token` o la fecha `expires_at` haya vencido y el refresco falle.
- **Prevención de Errores 401 en Tarjetas**: Actualizado `getDecryptedToken` para retornar `undefined` si un token expirado no se puede refrescar, permitiendo que las tarjetas (_Stats_, _Rank_, _Trophies_, _Sponsors_) realicen el fallback automático al endpoint público `/users/${username}` sin generar errores 401 en los registros del servidor.
- **Reintento de Consulta GraphQL (`fetchGraphQL`)**: Implementada la reintención automática con `process.env.GITHUB_TOKEN` si el token provisto por el usuario responde con `401 Unauthorized` en las consultas GraphQL.

## [1.10.2] - 2026-08-27

### 📊 Ordenación Interactiva en Panel de Métricas (`/admin/metrics`)

- **Ordenación por Columnas en Tabla (`metrics.astro`)**: Implementada la ordenación dinámica bidireccional por cualquiera de las 4 columnas de la tabla de perfiles activos (`Usuario`, `Total Renders`, `Vistas de Perfil` y `Última Actividad`), incluyendo indicadores visuales de dirección (`▲` / `▼`) y resaltado del encabezado activo.

### 👁️ Precisión del Conteo de Visitas de Perfil (`profile_views`)

- **Previsualizaciones en Vivo (`cardUrls.ts` & `index.astro`)**: Configurado el parámetro `&preview=true` de forma transparente en las tarjetas de previsualización en vivo del constructor web UI para evitar incrementos accidentales en las estadísticas reales del perfil del usuario, garantizando que solo las solicitudes provenientes del `README.md` en GitHub incrementen el contador.

## [1.10.1] - 2026-08-27

### ⚡ Refresco e Invalidación Dinámica de Caché

- **Refresco Forzado por Parámetro (`CardsController.ts`)**: Implementados los parámetros `refresh=true`, `cache=false`, `cache_seconds=0` y `cache_bust` para invalidar y purgar instantáneamente las tarjetas cacheadas en Redis/memoria y consultar datos en vivo directamente a GitHub.
- **Acción Unificada en Frontend (`index.astro`)**: Unificada la purga y recarga de caché en el botón principal _"Refrescar Tarjetas"_ / _"Generar Tarjetas"_ (`#btn-generate` y `#btn-generate-auth`), eliminando botones sobrantes por tarjeta y notificando al usuario mediante avisos flotantes (_toasts_).
- **Auto-Purga en Gestión de Tokens (`TokensController.ts`)**: Añadida la llamada automática a `githubRepo.clearCache(username)` al registrar, revocar o purgar un token de usuario.

### 🛡️ Exportación de Datos de Usuario Robusta (GDPR / Habeas Data)

- **Resolución Automática de Tokens (`TokensController.ts`)**: Integrada la búsqueda y descifrado automático de tokens de usuario desde PostgreSQL (`getDecryptedToken`) en el endpoint `@Post('users/export')`, resolviendo errores `400 Bad Request` en usuarios autenticados con GitHub App.
- **Transmisión de Credenciales (`PrivateTokenModal.astro`)**: Actualizado el botón de exportación para transmitir encabezados de autenticación `Authorization: Bearer <token>` cuando existen credenciales guardadas en la sesión.

## [1.10.0] - 2026-08-27

### 🚀 Actualización Major de Dependencias & Ecosistema (NestJS 12 & TypeScript 7)

- **Ecosistema NestJS (v11 → v12)**: Actualizados los paquetes principales `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-fastify` y `@nestjs/testing` a la versión `12.0.1`.
- **Compilador TypeScript (v5/v6 → v7)**: Estandarizada la versión del compilador TypeScript a `7.0.2` en todo el monorepo (backend y frontend).
- **Migración del Servidor de Desarrollo (`tsx`)**: Reemplazada la dependencia `ts-node-dev` por `tsx@4.23.12` para una ejecución rápida, nativa y compatible con TypeScript 7 en `pnpm dev`.
- **Reglas de Calidad y Limpieza de Código Estricta**: Configurada la regla `@typescript-eslint/no-unused-vars` en nivel `error` estricto en ESLint (`eslint.config.mjs`) y eliminadas las dependencias e importaciones sin uso en controladores.
- **Transformaciones de Entorno**: Integradas decoraciones `@Type` y `@Transform` en `env.config.ts` para la conversión automática de variables numéricas y booleanas desde `.env`.
- **Inyección de Dependencias Robusta**: Añadidos decoradores `@Inject(...)` explícitos en los controladores del servidor NestJS 12.

## [1.9.2] - 2026-08-26

### 🎨 Rediseño de Tarjetas de Error y Validación 404 Consistente

- **Presentador Rediseñado `renderErrorCard` (`errorCard.ts`)**: Reestructurada la generación SVG de errores con envoltura de texto en `<tspan>` (máximo 46 caracteres por línea) para evitar el desbordamiento de la tarjeta, soporte dinámico de temas, cabecera de marca `renderBrandHeader` y sanitización estricta XML.
- **Manejo Consistente de Usuarios Inexistentes (404)**: Integrada la validación previa de existencia de usuario en `getUserCommitActivity` (`ApiGitHubRepository.ts`). Ahora los endpoints `/api/commit-activity`, `/api/today-status` y `/api/timeline-matrix` capturan el error 404 y devuelven la tarjeta estandarizada de error _"Usuario no encontrado"_.
- **Agregación Dinámica Real de Commits**: Reemplazados los datos estáticos (_mock_) en `today-status` y `timeline-matrix` por la extracción real de `commitsToday` y la matriz de periodos desde la API GraphQL de GitHub.
- **Resolución de Referencia `triggerToast` (`PrivateTokenModal.astro`)**: Definida la función helper `triggerToast` para notificaciones flotantes en acciones de exportación y purga de datos GDPR.

### 🛡️ Cumplimiento de Habeas Data, Transparencia y Exportación de Datos

- **Exportación de Datos (Portabilidad / Derecho de Consulta - Ley 1581 / GDPR)**: Creado el caso de uso `ExportUserDataUseCase` y el endpoint `@Post('users/export')` en `tokens.controller.ts` para permitir a los usuarios consultar y descargar un informe estructurado en formato JSON con la totalidad de sus datos almacenados.
- **Acción de Descarga en UI (`PrivateTokenModal.astro`)**: Integrado el botón _"📥 Descargar mis Datos (JSON)"_ en el panel activo de cuenta con disparador de descarga directa.
- **Términos y Condiciones de Servicio (`terms.astro`)**: Creada la página formal de Términos de Servicio (`/terms.html`) que regula el uso aceptable, límites de la API y condiciones del servicio.
- **Transparencia en Política de Privacidad (`privacy.astro`)**: Enriquecida la política con la identificación formal del Responsable del Tratamiento de Datos (CreativeCode.com.co), canales oficiales para ejercicio de Derechos ARCO (`privacidad@creativecode.com.co`), tiempos de respuesta legal (PQR) y declaración explícita del uso funcional de `localStorage`.
- **Aviso de Privacidad y Consentimiento de Almacenamiento Local (`PrivacyConsentBanner.astro`)**: Creado el banner flotante sutil para informar al usuario al ingresar por primera vez sobre la utilización de memoria local sin cookies de terceros.

## [1.9.1] - 2026-08-25

### 🛡️ Resiliencia y Fallback de Autenticación en API de GitHub

- **Manejo Defensivo de Errores `401 Bad Credentials` (`ApiGitHubRepository.ts`)**: Implementado mecanismo automático de fallback a los endpoints públicos de la API de GitHub (`/users/{username}/repos`) en caso de recibir respuestas `401 Unauthorized` por tokens privados o globales caducados/inválidos, garantizando la renderización continua de las tarjetas de repositorio.

## [1.9.0] - 2026-08-25

### ⚡ Integración de Redis & Arquitectura de Caché Distribuido

- **Conectividad Real a Redis (`RedisCacheAdapter.ts`)**: Integrado `ioredis@6.0.0` para habilitar caché distribuido persistente cuando las variables `REDIS_HOST` o `REDIS_URL` están presentes, con reconexión automática y fallback defensivo a memoria.
- **Integración con GitHub Repository (`CachedGitHubRepository.ts`)**: Migrada la capa de almacenamiento en caché de tarjetas (estadísticas, lenguajes, repositorio destacado, top repositorios, racha, sponsors y matriz de commits) a `CacheStore` / `RedisCacheAdapter`.
- **Invalidación por Webhooks & Patrones (`flushPattern`)**: Optimizado el filtrado por comodines en Redis para la limpieza instantánea de caché al recibir webhooks de push en `webhooks.controller.ts`.

## [1.8.3] - 2026-08-24

### 🤖 Ecosistema de Agentes Especializados & Auditoría Automatizada (`pnpm scan:all`)

- **Sistema de Agentes Dedicados**: Creación e integración de 4 agentes especializados para garantizar la calidad del repositorio:
  - **`cybersecurity-agent`**: Auditorías OWASP Top 10, sanitización XSS/SVG, prevención de SSRF/Inyección SQL y control de credenciales (`pnpm security:scan`).
  - **`code-integrity-agent`**: Cumplimiento estricto de ESLint, Prettier, detección de código muerto y tipado inmutable (`pnpm integrity:scan`).
  - **`architecture-agent`**: Verificación de límites de capa Clean Architecture, aislamiento del dominio y sincronización de documentación/versiones (`pnpm architecture:scan`).
  - **`best-practices-agent`**: Programación defensiva con cláusulas de guardia (negación primero), modificadores `readonly` y versiones fijas exactas (`pnpm best-practices:scan`).
- **Comando Unificado de Escaneo**: Añadido `pnpm scan:all` para ejecutar de forma consecutiva la suite completa de agentes antes de cada commit.

### 📦 Gestor de Paquetes & Actualizaciones de Dependencias

- **Sincronización de pnpm**: Actualizado el gestor de paquetes a `pnpm@11.24.0` en el `Dockerfile` (etapas builder y runner) y alineado con `packageManager` en `package.json`.
- **Remediación de Seguridad en Dependencias (`pnpm audit`)**: Actualizado la anulación de `brace-expansion` a `5.0.9` en `pnpm-workspace.yaml`, logrando 0 vulnerabilidades reportadas.
- **Actualización de Dependencias Frontend**: Actualizado `astro` a `7.2.5` y `happy-dom` a `20.11.6` en `frontend/package.json`.

## [1.8.2] - 2026-08-19

### 🛡️ Agente de Ciberseguridad & Auditorías de Seguridad Automatizadas

- **Integración del Agente de Ciberseguridad (`.agents/skills/cybersecurity-agent/SKILL.md`)**: Creada habilidad especializada para auditorías pre-commit alineadas con las directrices OWASP Top 10.
- **Herramienta de Análisis Estático Automatizado (`security-scan.js`)**: Creado el script de escaneo `.agents/skills/cybersecurity-agent/scripts/security-scan.js` e integrado en `package.json` mediante el comando `pnpm security:scan`.
- **Regla Global de Workspace (`.agents/rules/security-agent.md`)**: Añadida directiva obligatoria de revisión de ciberseguridad para todo cambio de código.
- **Sanitización de Tarjetas SVG**: Sanitizados los campos dinámicos de entrada (`name`, `username`, `owner`, `repo`, `language`, `license`) mediante `escapeXml()` en los presentadores de tarjetas `repoCard.ts`, `sponsorsCard.ts` y `statsCard.ts`.

## [1.8.1] - 2026-08-08

### 🎯 Sistema de Filtrado de Tarjetas por Categoría & UI Reactiva

- **Filtrado Dinámico por Categorías (`CardFilterBar.astro`)**: Añadida barra de navegación por pestañas (_Todas_, _Estadísticas Principales_, _Repositorios_, _Productividad & Racha_, _Premios & Insignias_) con conteo de tarjetas e insignias animadas.
- **Modularización del Panel de Control (`ControlPanel.astro`, `SampleReadmeSection.astro`, `cardUrls.ts`)**: Desacoplada la interfaz del frontend en componentes aislados con helper dedicado para la construcción de URLs de tarjetas.

### 🎨 Mejoras de Accesibilidad (WCAG 2.2 AA) & Estilos

- **Optimización de Ratios de Contraste**: Corregidos colores de texto y fondos en insignias activas de filtro (`.filter-tab.active .filter-badge`), estado copiado en botones (`.copy-btn.copied`), y selectores en modo claro.
- **Correcciones de Tipado y Limpieza**: Ajustados tipos implícitos de Astro/JSX (`Astro.props`) y eliminadas referencias y variables sin uso.

## [1.8.0] - 2026-08-08

### 🚀 Nuevas Tarjetas SVG de Gamificación & Productividad

- **Mini-Badge Dinámico "Today's Commit Status" (`GET /api/today-status`)**: Módulo presentador `todayStatusBadge.presenter.ts` que consulta el estado de contribuciones en el día actual (`🔥 Activo hoy • X commits` o `💤 Descansando hoy`).
- **Tarjeta "Coding Productivity Timeline" (`GET /api/timeline-matrix`)**: Presentador gráfico SVG `timelineMatrixCard.ts` con desglose visual de horas de programación en 4 franjas horarias (_Mañana_, _Tarde_, _Noche_ y _Madrugada_).
- **Builder de Temas Personalizados (Custom Theme Permalinks)**: Sobreescritura dinámica de colores mediante query params (`theme=custom&bg=HEX&accent=HEX...`) validado por la regex de seguridad OWASP `sanitizeColor`.

### 🖼️ Exportación Multiformato (PNG / SVG) & Encabezados CDN

- **Convertidor Gráfico SVG -> PNG (`imageConverter.ts`)**: Módulo de renderizado mediante `@resvg/resvg-js` para entregar buffers PNG de alta resolución cuando se incluye `?format=png`.
- **Encabezados HTTP CDN**: Directivas `Cache-Control: public, max-age=7200, s-maxage=7200` y etiquetas `ETag` para aceleración global en CDNs (Cloudflare / Fastly).

### ⚡ Caché Distribuido (Stale-While-Revalidate) & Webhooks de GitHub

- **Capa de Caché Distribuido (`RedisCacheAdapter.ts`)**: Almacenamiento en caché de alta velocidad con fallback en memoria.
- **Endpoint de Webhooks de GitHub (`POST /api/webhooks/github`)**: Verificación de firma HMAC `X-Hub-Signature-256` para invalidar inmediatamente la caché del usuario al recibir eventos de commit (`push`).

### 🔑 API Pública REST JSON para Desarrolladores & Claves API

- **Endpoint JSON v1 (`GET /api/v1/user/stats`)**: Exposición de datos de usuario en formato JSON estructurado listo para consumir en sitios web personales o portafolios (React/Next.js/Vue).
- **Entidad Base de Datos de API Keys (`ApiKeyEntity.ts`)**: Almacenamiento cifrado de API Keys con scopes y expiración.

### 📊 Integración en Frontend Astro & Dashboard de Métricas Avanzado

- **Actualización de Vistas Previas**: Integración del catálogo completo de 12 tarjetas en el builder del README y la vista previa interactiva de `index.astro`.
- **Gráficos Chart.js**: Actualización de la vista `/admin/metrics` con desglose en tiempo real de todas las tarjetas.

## [1.7.4] - 2026-08-07

### 🧹 Calidad de Código & Limpieza de Incidencias Sonar (0 Incidencias)

- **Remediación Completa de Incidencias SonarCloud**: Corregidas las 23 incidencias detectadas por SonarScanner en la plataforma:
  - **Simplificación de Expresiones Regulares (`S5843`)**: Optimizadas las expresiones regulares de colores RGB y HSL en `theme.ts` reduciendo la complejidad cognitiva por debajo de los límites exigidos.
  - **Extracción de Operadores Ternarios Anidados (`S3358`)**: Refactorizada la lógica de asignación de etiquetas en `CardsController.ts` y las insignias de persona de productividad en `commitActivityCard.ts`.
  - **Refactorización Ciclomática y Clean Code (`S3776`, `S7723`)**: Extraídas las funciones auxiliares `calculatePersona`, `buildHeatmapSvg`, `fetchPagedRepositories` y `populateCommitCalendarMatrix` en `commitActivityCard.ts` y `ApiGitHubRepository.ts`. Reemplazadas todas las invocaciones `Array()` por `new Array()`.
  - **Firma Type-Safe de Repositorio de Tokens (`S107`)**: Introducida la interfaz `SaveTokenParams` y sobrecarga de métodos en `ITokenRepository` y `TypeORMTokenRepository` reduciendo la firma a 1 parámetro objeto.
  - **Gestión Robusta de Pruebas Unitarias (`S8968`)**: Actualizados los callbacks de pruebas en `history.test.ts`, `metrics.test.ts`, `purge.test.ts` y `viewsBadge.test.ts` para invocar `ctx.skip()` cuando la base de datos PostgreSQL no se encuentra inicializada.

### 📦 Modularización de Utilidades Frontend

- **Módulo Centralizado de Escapado HTML**: Creada la utilidad reutilizable `escapeHtml` en `frontend/src/utils/escape.ts` e importada dinámicamente en `index.astro` y `admin/metrics.astro` eliminando duplicación de código.

## [1.7.3] - 2026-07-31

### 🏷️ Estandarización de Marca & Placeholders de Usuario

- **Limpieza de Referencias Legacy**: Reemplazadas de forma exhaustiva todas las cadenas y variables legacy (`github-helpers`) por `gitcard-studio` en los `User-Agent` del backend, almacenamiento de `sessionStorage`, scripts de pruebas unitarias y configuración de Playwright.
- **Estandarización de Placeholders de Usuario**: Unificados todos los campos de entrada de usuario (`username-input`, `token-username`, `purge-username`) en `PrivateTokenModal.astro` para usar una única constante de ejemplo bilingüe (`ej. octocat` / `e.g. octocat`) mediante la clave de i18n `username_placeholder`.

### ⚙️ Actualización de Entorno y Herramientas

- **Actualización de Runtime y Package Manager**: Actualizado Node.js a `v24.19.0` y pnpm a `11.20.0` en `package.json` (`packageManager`) y `Dockerfile` (etapas `builder` y `runner`).

### 🔒 Auditoría & Remediación de Seguridad OWASP

- **Protección contra Broken Access Control (OWASP A01)**: Implementada verificación obligatoria de token y coincidencia de identidad con la API de GitHub en `deleteUserAccount` (`DELETE /api/users/me`) y `disconnectAccount` (`POST /api/auth/disconnect`) para prevenir la eliminación o desconexión no autorizada de cuentas por terceros.
- **Prevención de Inyección de Atributos SVG / XSS (OWASP A03)**:
  - Incorporada función `sanitizeColor` en `theme.ts` y `badge.presenter.ts` con validación estricta por expresiones regulares para formatos hex, RGB/RGBA y HSL/HSLA, filtrando cualquier payload malicioso de atributos SVG.
  - Validación con expresiones regulares del parámetro `card_width` / `width` (`/^\d+(?:px|%)?$/i`) en `card-query.helpers.ts`.

## [1.7.2] - 2026-07-31

### 🎨 Rebranding Oficial a GitCard Studio & Mejoras de Identidad

- **Rebranding Completo**: Renombrado el proyecto de `github-helpers` a **GitCard Studio** (`gitcard-studio`) en los paquetes raíz (`root`), backend (`gitcard-studio-backend`) y frontend (`gitcard-studio-frontend`).
- **Sincronización Visual y SEO**:
  - Actualizados los títulos, logos, encabezados y metadatos SEO / JSON-LD (`WebApplication.name`) en el generador web de Astro y las tarjetas SVG.
  - Actualizado el pie de página predeterminado de las plantillas Markdown generadas a `*Generated with [GitCard Studio]*`.
  - Actualizada la documentación de gobernanza ([`README.md`](README.md), [`SECURITY.md`](SECURITY.md) y [`CONTRIBUTING.md`](CONTRIBUTING.md)) reflejando la nueva identidad visual y marca propia del proyecto.
  - Ajustadas las suites de pruebas unitarias y E2E para validar el nuevo nombre e interfaz de usuario de GitCard Studio.

## [1.7.1] - 2026-07-30

### 🐛 Correcciones en Autenticación, Repos Privados y Flujo de Desconexión

- **Metadatos y Contribuciones Privadas en GraphQL (`viewer`)**: Actualizadas las consultas GraphQL (`getUserLanguagesViaGraphQL`, `getUserStreakViaGraphQL`, `getUserTopReposViaGraphQL`, `getUserCommitActivity`) para consultar el nodo `viewer` cuando se proporciona un token de usuario autenticado, permitiendo incluir contribuciones y repositorios privados.
- **Alcance OAuth Ampliado (`read:user,repo`)**: Añadido el scope `read:user,repo` en la URL de inicio de sesión de GitHub OAuth para autorizar lectura de contribuciones y repositorios privados.
- **Garantía y Flujo de Desconexión de Cuenta**:
  - Limpieza total e incondicional de `localStorage`, `sessionStorage` y `CacheStorage` al presionar **Desconectar Cuenta**.
  - Eliminación de bucles de recarga y parámetros residuales (`?auth_success=1&username=...`) de la barra de direcciones mediante navegación limpia y `history.replaceState`.
  - Generación automática inmediata de tarjetas públicas en **🌐 Modo Público (Sin Cuenta)** tras desconectar la sesión sin perder el nombre de usuario del campo de entrada.
  - Inicialización robusta del script en `PrivateTokenModal.astro` comprobando `document.readyState` para garantizar la asignación de eventos aun si la página ya finalizó de cargar.
- **Sincronización de URLs en README.md Masivo**: Corregida la generación masiva del bloque de README.md para utilizar URLs de producción idénticas al copiado individual (sin parámetros `&preview=true` ni marcas temporales `&t=...`).

## [1.7.0] - 2026-07-30

### ✨ Matriz de Hábitos de Commit, Badges Personalizados y SEO de Alto Impacto

- **Matriz de Hábitos de Commit (`/api/commit-activity`)**: Creado caso de uso `GetUserCommitActivityCardUseCase`, adaptador GraphQL para consultar `contributionCalendar` anual de GitHub API y presentador de mapa de calor semanal (grilla 7x24) de distribución horaria de commits con 7 temas de color.
- **Insignias SVG Personalizadas & Contador de Vistas (`/api/badge`)**: Creado presentador `renderBadgeSVG` con diseño tipo Shields.io para representar el contador de visitas al perfil (`profile_views`) y grados/rangos del desarrollador en tarjetas livianas para incrustar en GitHub.
- **Optimización SEO Avanzada & Rich Snippets**: Incorporado marcado estructurado JSON-LD `WebApplication` (Schema.org), etiquetas alternativas `hreflang` (`es`, `en`, `x-default`), meta etiquetas Open Graph/Twitter y 20 keywords/topics de alto impacto en búsqueda.
- **Mejoras UX / UI en Generador de README**:
  - Ocultamiento automático de la barra de pestañas de autenticación en `PrivateTokenModal.astro` cuando el usuario ya ha iniciado sesión.
  - Corrección de la vista previa en tiempo real utilizando URLs `rawUrl` con marcas de tiempo (`timestamp`) para forzar la actualización del navegador e invalidar la caché antigua de la matriz de commits.
  - Inclusión de las 10 tarjetas activas generadas exitosamente (incluyendo el contador de visitas) en la plantilla Markdown y vista previa HTML con enlace al generador web al pie.
- **Suite de Gobernanza Abierta & Seguridad**: Creados los archivos oficiales [`CONTRIBUTING.md`](CONTRIBUTING.md), [`SECURITY.md`](SECURITY.md) y [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) con políticas OWASP, formato de contribución bilingüe y estándar Contributor Covenant v2.1.

## [1.6.0] - 2026-07-29

### ✨ Autenticación GitHub App & Dashboard de Métricas de Usuario

- **Autorización Directa con GitHub App (OAuth Web Flow)**: Incorporado flujo completo de vinculación "Conectar con GitHub App" (`/api/auth/github` y `/api/auth/github/callback`) con soporte de **Refresh Tokens** automáticos (renovación transparente antes de la expiración de 8 horas) y alcance de solo lectura de metadata de repositorios públicos, privados y organizaciones.
- **Opción de PAT Manual Secundaria**: Mantenida la alternativa de registrar un Personal Access Token (PAT) de forma secundaria para usuarios avanzados o despliegues self-hosted.
- **Panel de Métricas Personales**: Añadido endpoint `/api/users/me/metrics` y componente frontend interactivo en `PrivateTokenModal.astro` para que los usuarios autenticados consulten sus propias métricas personales (visitas a perfil `profile_views` y conteo de renders de tarjetas de estadísticas, lenguajes, repositorios y racha).
- **Eliminación Directa de Cuenta (GDPR)**: Incorporado el endpoint `DELETE /api/users/me` y modal de confirmación en la interfaz para permitir a los usuarios purgar de forma irreversible sus tokens cifrados y registros del servidor.

## [1.5.3] - 2026-07-28

### 🚀 Mejoras de Rendimiento, Accesibilidad y Resiliencia en Pruebas

- **Gestión de Memoria y LRU en Caché de Avatares (`avatar.ts`)**: Creado módulo centralizado de caché en memoria con límite máximo de 500 elementos y rutina de evicción automática (`cleanCache`) para registros expirados (TTL de 1 hora) o antiguos.
- **Accesibilidad Universal SVG (WCAG 2.2)**: Integradas etiquetas semánticas `<title>` y `<desc>` en todos los presentadores de tarjetas SVG (`statsCard`, `sponsorsCard`, `languagesCard`, `repoCard`, `rankCard`, `streakCard`, `topReposCard`, `trophiesCard`, `viewsBadge`, `errorCard`) para optimizar lectores de pantalla.
- **Resiliencia y Aislamiento en Pruebas Unitarias**: Manejada la desconexión de PostgreSQL en `initDatabase()` durante la ejecución de tests en Vitest (`NODE_ENV === 'test'`), permitiendo que la suite completa pase al 100% (18/18 suites, 99/99 tests) de manera aislada sin depender de base de datos activa.
- **Calidad de Código y Limpieza Linter**: Corregida asignación inútil `let sponsorsContent: string;` respetando reglas de linter y consolidado el uso DRY de `fetchAvatarBase64`.

## [1.5.2] - 2026-07-27

### 🧹 Calidad de Código y Limpieza de Incidencias Sonar

- **Resolución de Code Smells y Reducción de Complejidad**:
  - Removido import sin uso `getTranslations` en `repoCard.ts`.
  - Refactorizado `TRANSLATIONS` en `backend/src/adapters/presenters/i18n.ts` y `frontend/src/utils/i18n.ts` a diccionarios estáticos, reduciendo la complejidad cognitiva de 27 y 82 a 0 y eliminando ramas ternarias duplicadas (`total: 'Total Sponsors:'` y `title_sponsors`).
  - Reemplazado `Object.prototype.hasOwnProperty.call()` por `Object.hasOwn()` en `ApiGitHubRepository.ts`.
  - Mejorado el contraste de texto e indicador activo en `global.css` (`body.light-mode .readme-layout-btn.active`) logrando un ratio de contraste 8.3:1 acorde a normas WCAG AA/AAA.
  - Actualizado `combined_issues.json` resolviendo y cerrando las 8 incidencias abiertas (`CLOSED / FIXED`).

## [1.5.1] - 2026-07-27

### 🔒 Mitigación de Vulnerabilidades de Seguridad (CodeQL Alerts #73, #74, #75)

- **Corrección de Sanitización de URL (`renderBrandHeader`)**: Sustituido el chequeo por subcadena `path.startsWith('github.com')` en `theme.ts` por una expresión regular estricta para desinfectar prefijos de dominio y aplicado escape XML (`escapeXml`) para evitar inyecciones en el marcado SVG.
- **Protección contra Path Traversal (`HtmlFileService`)**: Implementada validación rigurosa de límites de directorio en `readPublicFile()` (`html-file.service.ts`), asegurando que las rutas solicitadas no puedan salir de la carpeta `PUBLIC_DIR` (rechazando caracteres nulos y secuencias `../`).
- **Nuevas Suites de Pruebas**: Añadidos tests unitarios en `backend/tests/theme.spec.ts` y `backend/tests/htmlFileService.spec.ts` para verificar la prevención de inyecciones, sanitización de marca y bloqueo de traversals.

## [1.5.0] - 2026-07-27

### ✨ Nueva Tarjeta de GitHub Sponsors (`/api/sponsors`)

- **Métricas y Grid de Patrocinadores**: Implementada la nueva tarjeta `/api/sponsors` para renderizar información completa de patrocinios tanto de mantenimiento como de aportes a terceros (cuentas de usuario u organización). Incluye desglose de patrocinadores mensuales y de pago único, cálculo estimado de ingresos mensuales, avatar grid interactivo y tarjeta de invitación cuando no existen patrocinadores activos.
- **Caso de Uso y Persistencia**: Creados `SponsorStats` domain entity, `GetUserSponsorsCardUseCase`, adaptador GraphQL en `ApiGitHubRepository`, caché de 2 horas en `CachedGitHubRepository` y contador global de renders `sponsorsRenders` en TypeORM metrics.
- **Soporte Frontend & i18n**: Integrado componente de vista previa, internacionalización bilingüe (`es`/`en`) y soporte en el generador de README de la aplicación web.

### 🎨 Refactorización DRY y Estandarización de Layout en Presentadores SVG

- **Función Reutilizable `renderBrandHeader`**: Centralizado el subtítulo/marca superior derecho `github.com/...` en `theme.ts` y consumido de forma DRY en todas las tarjetas SVG (`statsCard`, `languagesCard`, `rankCard`, `repoCard`, `streakCard`, `topReposCard`, `trophiesCard`, `sponsorsCard`).
- **Encabezados e Iconografía**: Integrado el título traducido (`${t.trophies.title}`) e iconografía en `trophiesCard` y el título (`${t.streak.title}`) en `streakCard` con márgenes adaptativos (`paddingY = 42`) para evitar cualquier superposición visual.

### 🖥️ Optimización de Layout Responsivo Frontend (`.app-container`)

- **Ampliación de Ancho Máximo**: Aumentado `.app-container` a `1440px` centrado con padding adaptativo `clamp(20px, 3vw, 40px)` para un óptimo aprovechamiento del espacio en monitores de escritorio (FHD, 2K, 4K).
- **Sticky Configuration Sidebar**: Panel de controles `.config-panel` fijado (`position: sticky; top: 24px;`) en resoluciones de escritorio.
- **Grid Responsivo de 2 Columnas**: La vista previa `.cards-preview-container` evoluciona a un grid adaptativo de 2 columnas en monitores `≥ 1150px`.
- **Límite de Ancho Estándar (`505px`)**: Delimitado el ancho máximo de wrappers para evitar deformaciones cuando la opción Estándar (495px) se encuentra activa, manteniendo las tarjetas en su proporción óptima.
- **Snippets Markdown en Tiempo Real**: Actualización instantánea de los bloques de código Markdown del README al interactuar con selectores de ancho, temas e idioma.

## [1.4.7] - 2026-07-24

### 🛠️ Correcciones de Configuración y Resolución de Módulos TypeScript

- **Resolución de alias de módulos en tests (`@/*`)**: Actualizado `backend/tsconfig.json` para incluir `"tests/**/*"` en la propiedad `"include"` y establecer `"rootDir": "./"`. Esto resuelve los errores de importación de módulos (como `Cannot find module '@/...'`) en el entorno de desarrollo y servidor de lenguaje TypeScript (IDE) al trabajar con archivos dentro de `backend/tests/`.
- **Aislamiento de compilación para producción**: `pnpm build` continúa utilizando `tsconfig.build.json` para compilar exclusivamente `src/` hacia `dist/`, manteniendo el bundle libre de artefactos de prueba.

## [1.4.6] - 2026-07-24

### 🐛 Corrección de Contadores Globales del Dashboard

- **Métricas globales leídas desde la base de datos** (`TypeORMMetricsRepository`): `getMetrics()` devolvía un caché en memoria por instancia (`globalMetricsCache`) que nunca se poblaba en la instancia del `MetricsModule`, por lo que los KPIs globales del panel admin (`Total Renders`, `Views` y el gráfico por tipo de tarjeta) mostraban siempre cero. Ahora `getMetrics()` es `async` y consulta directamente la tabla `global_metrics`, que es la fuente de verdad que `recordHit()` persiste.
- **Eliminación del caché en memoria**: Removidos `globalMetricsCache`, `loadGlobalMetricsCache()` y las rutas que lo actualizaban (el `.then()` de `recordHit()` y los incrementos dentro de `incrementProfileViewCounters()`). Un caché por proceso resultaba incorrecto además con más de una réplica.
- **Instancia huérfana de bootstrap**: Eliminada la instancia de `TypeORMMetricsRepository` creada y descartada en `main.ts` (nunca se inyectaba en el contenedor de NestJS).
- **Contrato actualizado**: `IMetricsRepository.getMetrics` pasa a `Promise<Metrics>` y `MetricsController.getMetrics` a `async`.

### 🧪 Tests

- Nuevo `backend/tests/metricsRepository.getMetrics.spec.ts`: verifica con `AppDataSource` mockeado que `getMetrics()` lee los contadores de `global_metrics` y que los valores ausentes caen a `0`.
- Nuevo caso en `backend/tests/metrics.test.ts`: una instancia separada del repositorio (escenario del dashboard) refleja los hits registrados por otra instancia.
- Specs de `MetricsController` adaptados al `getMetrics` asíncrono y removido el mock obsoleto `loadGlobalMetricsCache` en `recordProfileView.spec.ts`.

## [1.4.5] - 2026-07-24

### 🛠️ Correcciones de Calidad SonarCloud & Refactorización Clean Code

- **Correcciones SonarCloud**:
  - Removidas redundancias de caracteres en expresiones regulares (`[a-z0-9-]`) en `TypeORMMetricsRepository`.
  - Aplicado el operador de coalescencia nula (`??`) en `RecordProfileViewUseCase` y `SaveUserStatsHistoryUseCase`.
  - Migrado el reemplazo de cadenas a `String.prototype.replaceAll` y lectura de data-attributes a `.dataset` en `frontend/src/utils/i18n.ts`.
  - Mejorada la aserción de longitud en pruebas unitarias (`toHaveLength`) en `viewsBadge.test.ts`.
- **Accesibilidad y Metadatos**:
  - Ajustado el contraste de color WCAG para botones en modo claro (`global.css`).
  - Agregada la lista oficial de `keywords` del proyecto en el `package.json` raíz.

## [1.4.4] - 2026-07-24

### 🛠️ Refactorización y Calidad de Código (Sonar & Clean Code)

- **Reducción de Complejidad Cognitiva**: Refactorizado el método `getOrIncrementProfileViews` en `TypeORMMetricsRepository` para reducir su complejidad cognitiva por debajo del umbral de 15.
- **Parámetros por Defecto de ES6 (`prefer-default-parameters`)**: Refactorizado el método `determineTrafficSource` en `TypeORMMetricsRepository` para usar valores por defecto en la firma del método (`userAgent: string = ''`, `referer: string = ''`), eliminando la reasignación/fallback manual de variables en el cuerpo del método.

## [1.4.3] - 2026-07-24

### 🐛 Correcciones en el Contador de Visitas de GitHub (`/api/views`)

- **Persistencia e Incremento de Visitas**: Refactorizada la clase `RecordProfileViewUseCase` para garantizar que las solicitudes del badge de visitas desde GitHub (Camo proxy) y sitios externos incrementen correctamente el contador en la base de datos PostgreSQL/TypeORM.
- **Cabeceras Anti-Caché para GitHub Camo**: Configurado el encabezado de respuesta HTTP `Cache-Control: max-age=0, s-maxage=0, no-cache, no-store, must-revalidate` en `getProfileViews` de `CardsController` para cumplir la especificación de GitHub Camo y evitar que la imagen SVG quede congelada en el proxy CDN de GitHub.
- **Soporte de Previsualización Web (`preview=true`)**: Integrado el parámetro de consulta `preview=true` en la app web de Astro (`index.astro`) para omitir el autoincremento en el dashboard de vista previa sin interferir en la URL del badge copiado para GitHub.
- **Pruebas Unitarias**: Añadidos 3 tests unitarios en `recordProfileView.spec.ts` que validan el comportamiento de incremento y el manejo de parámetros de vista previa.

## [1.4.2] - 2026-07-24

### ♻️ Arquitectura NestJS — Controladores Estándar, DI e i18n Backend

- **Controladores NestJS Estándar (sin `@Req/@Res`)**: Refactorizados `TokensController` y `MetricsController` para eliminar el uso innecesario de objetos de bajo nivel de Fastify (`FastifyRequest`, `FastifyReply`). Los métodos retornan objetos/promesas directamente y lanzan excepciones idiomáticas de NestJS (`BadRequestException`, `UnauthorizedException`, `ForbiddenException`, `InternalServerErrorException`).
- **DTOs con `class-validator` y `class-transformer`**: Creados `RegisterTokenDto`, `RevokeTokenDto`, `PurgeUserDto`, `MetricsHistoryQueryDto` y `MetricsKeyQueryDto` con validación declarativa y coerción automática de tipos. El `ValidationPipe` global ahora usa `forbidNonWhitelisted: true` para rechazar campos desconocidos.
- **Validación de Entorno en Bootstrap** (`env.config.ts`): Al iniciar el servidor, se validan todas las variables de entorno requeridas (`GITHUB_TOKEN`, `DATABASE_URL`, `ENCRYPTION_KEY`, `METRICS_KEY`) con `class-validator`. El proceso falla inmediatamente si falta alguna variable crítica.
- **Sistema de i18n Backend** (`backendI18n.ts`): Diccionario bilingüe (`es`/`en`) con interfaz tipada `BackendMessages`. Los controladores de tokens y métricas responden en el idioma del cliente según el campo `locale` del DTO o query.
- **Inyección de Dependencias Correcta en `MetricsController`**: Eliminada la instancia directa `new TypeORMMetricsRepository()` del constructor. Ahora se inyecta via el token `IMetricsRepository` del contenedor de NestJS. `MetricsModule` actualizado para registrar el provider correctamente.
- **`HtmlFileService`** (`html-file.service.ts`): Servicio NestJS inyectable que encapsula todo acceso a `fs` para servir archivos HTML. `RootController` ya no importa `fs`/`path` directamente. El parámetro de slug ahora usa `@Param('slug')` en lugar de `@Req()`.
- **`renderErrorCard` Presenter Compartido** (`errorCard.ts`): Extraída la función `renderErrorCard` de `CardsController` a `@/adapters/presenters/errorCard` — reusable e independientemente testeable.
- **Helpers de Query de Tarjetas** (`card-query.helpers.ts`): Funciones `extractThemeOverrides()` y `extractCardWidth()` extraídas de `CardsController` a un módulo dedicado. Query tipado como `Record<string, unknown>` en todo el controlador.
- **`GlobalExceptionsFilter`** (`all-exceptions.filter.ts`): Filtro global `@Catch()` registrado en `main.ts` que captura excepciones no manejadas, las loguea con contexto completo de request y nunca filtra stack traces al cliente.
- **IP Segura en Registro de Tokens**: Reemplazado el uso de `x-forwarded-for` (falsificable por el cliente) por el decorador `@Ip()` de NestJS, que obtiene la IP real desde el socket de Fastify.

### 🧪 Tests Unitarios de Controladores (25 nuevos tests)

- **`tokens.controller.spec.ts`** (11 tests): Guard clauses, error paths, i18n en respuestas (`locale=en`), flujos exitosos de registro, revocación y purga.
- **`metrics.controller.spec.ts`** (14 tests): Validación de clave de métricas, cobertura completa de endpoints, mock de `IMetricsRepository` via DI.
- Total de tests: **76 tests** pasando (51 anteriores + 25 nuevos).

## [1.4.1] - 2026-07-24

### 🛠️ Refactorización y Buenas Prácticas (Clean Code)

- **Eliminación de Operadores Ternarios Anidados**: Extraída la ternaria anidada en `RootController` ([root.controller.ts](file:///Users/joaltoroc/Code/creativecodeco/github-helpers/backend/src/modules/root/root.controller.ts)) a sentencias `if / else if` independientes para evitar problemas de mantenibilidad (`no-nested-ternary`).
- **Remoción de Usuario por Defecto**: Removido el valor fallback por defecto `'creativecode'` en `targetUsername`. Ahora la vista previa solo reemplaza metadatos sociales si la petición incluye un parámetro `user`/`username` válido.
- **Uso de Guard Clauses (Negación Primero)**: Refactorizado el flujo de control en `RootController` para utilizar guard clauses con negación primero (`if (!targetUsername) { return; }`), evitando anidar la lógica principal dentro de bloques condicionales `if` positivos.
- **Directrices de Desarrollo en `.agents/AGENTS.md`**: Actualizado el archivo de reglas del proyecto incorporando explícitamente los principios de Clean Code y el patrón Guard Clauses con negación al inicio.

## [1.4.0] - 2026-07-24

### ⚡ Migración de Framework Backend a NestJS + Fastify

- **Adopción de NestJS Framework & Adaptador HTTP Fastify**:
  - Sustitución de Express.js por **NestJS (`@nestjs/core`, `@nestjs/common`)** utilizando **Fastify (`@nestjs/platform-fastify`, `fastify`)** para multiplicar el rendimiento de peticiones HTTP (2x–4x más rápido en entrega de tarjetas SVG y endpoints JSON).
  - Reestructuración de controladores en módulos fuertemente tipados con Inyección de Dependencias (DI): `AppModule`, `CardsModule`, `TokensModule`, `MetricsModule` y `RootModule`.
  - Integración de seguridad OWASP mediante `@fastify/helmet`, `@fastify/cors` y `@fastify/static`.
  - Inclusión de cabeceras estáticas de control de caché (`Cache-Control: public, max-age=31536000, immutable` para assets `/_astro/`) y manejo de errores 404 estáticos para garantizar compatibilidad estricta con MIME checking en navegadores.

### 🚀 Nuevas Funcionalidades

- **Integración con GitHub GraphQL API v4 (`https://api.github.com/graphql`)**:
  - Migración de consultas de datos de usuarios, lenguajes, repositorios top y rachas de contribución a la API v4 de GraphQL en una sola petición POST.
  - Uso automático del `GITHUB_TOKEN` del servidor para todas las peticiones globales y del PAT (`userToken`) del usuario registrado cuando está disponible.
  - Soporte completo para métricas de organizaciones privadas (`ownerAffiliations: [OWNER, COLLABORATOR, ORGANIZATION_MEMBER]`) y contribuciones privadas (`restrictedContributionsCount`).
- **README.md de Ejemplo Dinámico**:
  - Se implementó un panel reactivo en `index.astro` que genera una plantilla Markdown completa y lista para copiar con el saludo al usuario y la colección de tarjetas que se renderizaron exitosamente.
  - Botón de copiado con retroalimentación vía Toast notification y soporte multilingüe completo (español e inglés).
- **Reorganización de la Sección de Ayuda en Sub-páginas**:
  - Reestructuración completa del Centro de Ayuda desde un archivo único en 4 sub-páginas dedicadas:
    - `/help/github-profile`: Guía paso a paso para crear el perfil especial en GitHub.
    - `/help/tokens`: Creación y permisos de solo lectura para Personal Access Tokens (PAT).
    - `/help/security`: Explicación del cifrado AES-256-GCM y protección de datos.
    - `/help/revocation`: Proceso de revocación de tokens y eliminación definitiva (GDPR).
  - Hub principal `/help` con tarjetas de categoría navegables y redirección inteligente de hashes (`#github-profile` -> `/help/github-profile`).

### 📝 Sistema de Logging Estructurado & Observabilidad

- **Módulo Centralizado de Logging (`backend/src/infrastructure/logging/logger.ts`)**:
  - Implementación de un logger estructurado en formato JSON para producción y formateado en desarrollo.
  - Enmascaramiento y redactado automático de tokens, secretos y credenciales en metadatos (`[REDACTED]`).
  - Middleware de Express `requestLoggerMiddleware` para trazabilidad de peticiones HTTP en `/api/*` y `/health` (método, ruta, status, tiempo de respuesta en ms y user-agent).
  - Migración completa de todas las invocaciones `console.log`, `console.warn` y `console.error` del backend hacia el logger centralizado.

### 🌐 Arquitectura i18n & Refactorización del Frontend

- **Módulo Centralizado de Internacionalización (`src/utils/i18n.ts`)**:
  - Implementación de un diccionario fuertemente tipado en TypeScript para `'es'` y `'en'` que abarca interfaz, mensajes de estado, toasts de notificación, errores de red, modales y encabezados del README live.
  - Función auxiliar `t(key, locale, params?)` que reemplaza todas las comparaciones ternarias estáticas dispersas (`currentLocale === 'en' ? ... : ...`) y soporta interpolación de parámetros dinámicos (ej. `{username}`).
  - Función `updateDomTranslations(locale)` para actualizar automáticamente los atributos `[data-i18n]` y `[data-i18n-placeholder]` en el DOM.
- **Limpieza de Código y Tipos**:
  - Eliminación de la variable no utilizada `currentReadmeTab` y de la copia local del objeto `TRANSLATIONS` en `index.astro`.
  - Corrección de la configuración de TypeScript en `frontend/tsconfig.json` removiendo la opción obsoleta `"baseUrl": "."`.

### 🧪 Pruebas Unitarias

- **Suite para `i18n` Frontend**: Creado `frontend/tests/i18nFrontend.test.ts` para verificar la paridad de claves entre idiomas, interpolación de variables y comportamientos de fallback.
- **Suite para `readmeGenerator`**: Creado `frontend/tests/sampleReadme.test.ts` para verificar la generación correcta de plantillas Markdown bilingües y la integración con las tarjetas activas.

### 🛠️ Entorno y Gestor de Paquetes

- **Actualización de pnpm**: Actualizado el gestor de paquetes a `pnpm@11.17.0` en el `Dockerfile` (etapas builder y runner) y en la configuración de `packageManager` de `package.json`.

## [1.3.0] - 2026-07-22

### 🔒 Seguridad y Correcciones SonarCloud

- **Resolución de Vulnerabilidades**:
  - Se añadieron cabeceras seguras `rel="noopener noreferrer"` en todos los enlaces del frontend con `target="_blank"`.
  - Se configuró la descarga segura de `pnpm@11.15.1` y se añadió el flag `--ignore-scripts` en las etapas del Dockerfile para mitigar riesgos en dependencias de ciclo de vida.
- **Reducción de Complejidad Cognitiva**:
  - Refactorizado `ApiGitHubRepository` desglosando la complejidad de las consultas y formateo de datos en múltiples métodos auxiliares privados.
  - Refactorizado `SaveUserStatsHistoryUseCase` extrayendo las sub-rutinas en métodos privados `updateEntry` y `createEntry` de baja complejidad.
  - Simplificación del código de `trophiesCard` abstrayendo la correspondencia de rangos en un helper específico.
- **Optimización de Estructuras y Desempeño**:
  - Reemplazados los operadores ternarios anidados de `ApiGitHubRepository` y `streakCard` por sentencias condicionales explícitas.
  - Reemplazado el uso ineficiente de `.replace` encadenado con expresiones regulares por `.replaceAll()` en `topReposCard`.
  - Conversión del arreglo de ámbitos sensibles `dangerousScopes` en `security.ts` a un `Set` para búsquedas en tiempo O(1) con `.has()`.
  - Marcados los mapas de caché privada en `CachedGitHubRepository` como de solo lectura (`readonly`).
  - Removido el constructor inútil en `TypeORMMetricsRepository`.
  - Reemplazados los parseadores nativos globales (`parseInt` y `parseFloat`) por sus métodos estáticos de `Number` correspondientes para consistencia de tipos.

### 🎨 Accesibilidad (WCAG AA)

- **Contraste de Color en global.css**:
  - Ajustados los botones y estados (`.primary-btn`, `.danger-btn`, `.copy-btn.copied`) con colores WCAG AA complacientes (> 4.5:1 de ratio).
  - Eliminado el uso de fondos semitransparentes `rgba` en el botón de light-mode, reemplazándolo por color sólido para garantizar relaciones de contraste superiores a 9.4:1 de forma estática.

### 🧪 Pruebas Unitarias

- **Migración a Aserciones Semánticas**:
  - Se reemplazaron todas las aserciones de longitud basadas en `.length` con `.toBe()` por la aserción semántica dedicada `.toHaveLength()` en las suites de pruebas unitarias (`history`, `purge`, `security`, `github`).
  - Reemplazada la aserción estática obvia `expect(1+1).toBe(2)` en `sample.test.ts` por una validación dinámica.

## [1.2.2] - 2026-07-21

### 🚀 Nuevas Funcionalidades

- **Sincronización de Parámetros en URL**: Se añadió lógica para leer y escribir los parámetros `user` y `theme` directamente desde la barra de direcciones del navegador en caliente (utilizando `window.history.pushState`). Esto mantiene una URL única, limpia y fácilmente compartible por usuario con su configuración seleccionada.
- **Soporte de Búsqueda Dinámica por Parámetro de URL**: El backend de Express en `/` intercepta las solicitudes para parsear tanto `user` como `username` de la consulta y generar las meta-etiquetas de redes sociales en concordancia.
- **Internacionalización Completa (UI i18n & SVG locale)**:
  - Se añadieron diccionarios de traducción en español (`es`) e inglés (`en`) en backend para las 5 tarjetas SVG.
  - Se implementó un selector de idioma en el panel del frontend que sincroniza con la query de URL `?locale=en|es` y actualiza reactivamente el idioma de la página completa (`index.astro`, modal de tokens privados, modal de purga GDPR y mensajes Toast en caliente) sin recargas.
- **Panel de Administración de Métricas (`/admin/metrics`)**:
  - Interfaz web segura con vista de analíticas de uso global en tiempo real (KPIs de hits, gráfico Doughnut de distribución de tarjetas, gráfico Stacked Bar para tráfico de GitHub Camo vs Web Directa y tabla de usuarios).
  - **Gráfico de Historial Temporal (Line Chart)**: Endpoint `/api/metrics/history` y gráfico interactivo Chart.js para visualizar hits de renders diarios en el panel.
  - **Auto-Refresco y Polling**: Checkbox de refresco automático cada 30 segundos y botón manual de actualización rápida con spinner animado.
  - **Búsqueda y Paginación**: Tabla de perfiles con entrada de filtro en tiempo real y paginación de 10 elementos por página.

### 🎨 Frontend / UX

- **Notificaciones Toasts Premium**: Implementado un sistema de toasts flotantes animados en la esquina inferior derecha con curvas de rebote sutiles (`cubic-bezier`), barra de progreso de autodescarte e íconos dinámicos en reemplazo de los textos en línea de copiado.

### 🔒 Seguridad

- **Políticas CSP Flexibles**: Se añadió el dominio de entrega de contenido seguro `https://cdn.jsdelivr.net` a la directiva `scriptSrc` en la configuración de Helmet para permitir la carga segura de la librería Chart.js en el dashboard.

### 🧪 Pruebas

- **Pruebas End-to-End (E2E) con Playwright**: Incorporados 12 casos de prueba integrales para verificar interacciones (incluyendo cambio de idioma en caliente, traducción de placeholders y textos de UI, búsqueda y paginación de perfiles en el dashboard, sincronización de la URL y el flujo de gráficos con mocks herméticos robustos).- **Pruebas Unitarias de Traducción**: Creado `backend/tests/i18n.test.ts` con 6 tests unitarios en Vitest para validar la correcta sustitución de cadenas de idioma en todas las tarjetas de acuerdo con el parámetro `locale`.
- **Aislamiento en Vitest**: Excluidas las especificaciones de Playwright en la suite de pruebas unitarias en `vitest.config.ts`.

## [1.2.1] - 2026-07-21

### 🚀 Nuevas Funcionalidades

- **Tarjeta de Top Repositorios** (`/api/top-repos`): Nuevo endpoint SVG que muestra los 4 repositorios más destacados del usuario (por estrellas), con nombre, descripción, lenguaje con color, conteo de estrellas y forks. Soporta todos los temas y ancho personalizado.
- **5 Nuevos Temas Premium**: Se añadieron `catppuccin_mocha`, `nord`, `cyberpunk`, `gruvbox` y `synthwave` al sistema de temas en `theme.ts`.
- **Aliases de Color Comunitarios**: El controlador de tarjetas acepta ahora los alias estándar de la comunidad `title_color`, `bg_color`, `icon_color`, `border_color`, `text_color`, `secondary_color` y `bg_gradient`.
- **Personalización del Ancho de Tarjeta**: Todos los presentadores SVG soportan el parámetro `card_width` (e.g. `card_width=100%`, `card_width=600`, `full_width=true`). La coordenada `viewBox` se mantiene fija para preservar el layout interno.

### 🎨 Frontend

- **Nuevos botones de tema** en el panel de configuración (Catppuccin, Nord, Cyberpunk, Gruvbox, Synthwave).
- **Control de Ancho de Tarjeta**: Botones "Estándar (495px)" y "Ancho Completo (100%)" + campo de ancho personalizado con botón "Aplicar". El parámetro `card_width` se inyecta en todas las URLs generadas.
- **Vista previa de Top Repositorios**: Nueva tarjeta de previsualización con generador de código Markdown.

### 🧪 Pruebas

- **10 nuevas pruebas unitarias** en `topReposCard.test.ts`: validación de estructura SVG, aplicación de temas, formato K-suffix de conteos, soporte de ancho 100% y personalizado, truncado de descripciones, y los 5 nuevos temas.

## [1.2.0] - 2026-07-21

### 🏗️ Arquitectura y Estructura (Monorepo)

- **Separación de Backend en Carpeta Dedicada**: Reestructuración completa del monorepo moviendo el código fuente del backend (`src/`) y las pruebas (`tests/`) al subdirectorio dedicado `backend/` para evitar la mezcla de configuraciones en la raíz del proyecto.
- **Configuración de pnpm workspaces**: Ajustado el archivo [pnpm-workspace.yaml](file:///Users/joaltoroc/Code/creativecodeco/github-helpers/pnpm-workspace.yaml) para registrar de forma separada los paquetes `"backend"` y `"frontend"`.
- **Simplificación del package.json Raíz**: Rediseñado el package.json de la raíz del monorepo para servir únicamente como orquestador de dependencias compartidas y comandos globales (`build`, `dev`, `test`, `lint`, `format`).

### 📦 Gestión de Dependencias

- **Eliminación de release-it**: Se removió por completo la suite de automatización `release-it` y `@release-it/conventional-changelog` del proyecto, delegando la gestión de versiones directamente a los agentes de IA mediante directrices explícitas en `AGENTS.md`.
- **Fijación de Versiones de Dependencias**: Se eliminaron los caracteres de rango `^` y `~` de todas las dependencias en los tres archivos `package.json` del monorepo para asegurar la consistencia absoluta de versiones probadas localmente. Se documentó esta regla en `AGENTS.md`.

### ⚙️ Herramientas de Desarrollo y Calidad (TypeScript / Linters / Pruebas)

- **Soporte Nativo de TypeScript en Frontend**: Creado el archivo de compilación [frontend/tsconfig.json](file:///Users/joaltoroc/Code/creativecodeco/github-helpers/frontend/tsconfig.json) heredando de `astro/tsconfigs/strict`.
- **Migración a ESLint Flat Config (ESM)**: Creado [eslint.config.mjs](file:///Users/joaltoroc/Code/creativecodeco/github-helpers/eslint.config.mjs) con soporte ESM completo para integrar de manera nativa TypeScript y componentes Astro (`eslint-plugin-astro` v3 y `astro-eslint-parser` v3) con cero errores y cero advertencias.
- **Entorno de Pruebas Unitarias**: Configurada la suite de pruebas unitarias con Vitest y `happy-dom` en el frontend ([frontend/vitest.config.ts](file:///Users/joaltoroc/Code/creativecodeco/github-helpers/frontend/vitest.config.ts)) junto a un script unificado de ejecución paralela (`pnpm -r test`).

## [1.1.1] - 2026-07-21

### 🏗️ Base de Datos

- **Migración a PostgreSQL con TypeORM**: Reemplazo completo de la base de datos SQLite y su controlador de bajo nivel `sqlite3` por una arquitectura basada en TypeORM con PostgreSQL para mejorar la seguridad (prevención de inyección SQL), concurrencia y flexibilidad de despliegue.
- **Entidades de Dominio e Infraestructura**: Mapeo completo de las tablas `global_metrics`, `user_metrics`, `request_log` y `user_tokens` mediante decoradores TypeORM.

### 🐳 Docker & Despliegue

- **Simplificación del Contenedor**: Eliminación del entrypoint script `docker-entrypoint.sh` y la dependencia de volumen persistente local. El contenedor ahora se inicia directamente con el usuario no privilegiado `node`.

### 🔒 Seguridad

- **Políticas de Secretos**: Modificación de las directrices en `AGENTS.md` prohibiendo la lectura/escritura del archivo `.env` por parte de agentes de IA para salvaguardar secretos locales de producción.

### 📡 Rutas de la API (Corrección)

- **Corrección de Error 404**: Solucionado el error 404 en las tarjetas de racha (`/api/streak`) y trofeos (`/api/trophies`) corrigiendo su registro en el servidor de Express.

### 🎨 Frontend / UX

- **Configuración del Contador de Visitas**: Reubicación de las opciones de configuración del contador de visitas del perfil dentro de su propia tarjeta de vista previa.
- **Optimización de Foco**: Implementación de actualización en tiempo real que mantiene el foco del teclado al escribir, previniendo reinicios molestos del DOM.

## [1.1.0] - 2026-07-17

### ✨ Características

- **Repositorios Privados**: Actualización del endpoint de la API and del widget SVG para permitir la visualización de métricas de repositorios privados mediante la inclusión del parámetro `private` y la configuración de un token de acceso en el archivo `.env`.
- **Refactor a Clean Architecture**: Reestructuración completa del código fuente para implementar principios de Clean Architecture.

## [1.0.0] - 2026-07-16

### ✨ Características

- **Gestión de Versiones**: Integración de `release-it` y `@release-it/conventional-changelog` para automatizar futuros lanzamientos y el mantenimiento del historial de cambios de forma semántica.
- **Configuración del Agente**: Adición de directrices de codificación para asistentes de IA en [.agents/AGENTS.md](./.agents/AGENTS.md).

### 🔒 Seguridad (Alineación OWASP)

- **Protección contra Abuso (Rate Limiting)**: Implementación de `express-rate-limit` con un límite de 100 peticiones por cada 15 minutos. En caso de superarse el límite, responde de manera compatible con un SVG en los endpoints de las tarjetas y con JSON en la API de métricas.
- **Cabeceras Seguras**: Integración de `helmet` configurado con políticas de origen cruzado para admitir la incrustación segura de tarjetas en READMEs externos.
- **Validación Estricta de Parámetros**: Validación por expresiones regulares en parámetros `username` y `repo` de la API para prevenir vulnerabilidades de SSRF y inyecciones de rutas.
- **Seguridad por Defecto (Access Control)**: Restricción automática de acceso en `/api/metrics` con error `403` si la variable `METRICS_KEY` no se encuentra configurada en el entorno.

### 🐳 Docker & Despliegue

- **Mitigación de Fuga de Datos**: Corrección en las instrucciones `COPY` del [Dockerfile](./Dockerfile) sustituyendo los patrones glob con comodines (`*`) por nombres de archivo explícitos (`pnpm-lock.yaml`, `pnpm-workspace.yaml`).
- **Documentación de Persistencia**: Actualización de [README.md](./README.md) con las instrucciones para montar un volumen persistente en `/usr/src/app/data` y evitar la pérdida de la base de datos de métricas SQLite al recrear contenedores en Docker o Coolify.

---

**Versión actualmente expuesta / en producción:** v1.24.0
