<div align="center">

# ⚡ GitCard Studio

**Tarjetas dinámicas para tu perfil de GitHub que no caen por rate limits, soportan repositorios privados e incluyen un estudio web interactivo.**

[![Estudio en Vivo](https://img.shields.io/badge/Estudio_en_Vivo-gitcard--studio.creativecode.com.co-38bdf8?style=flat-square&logo=vercel&logoColor=white)](https://gitcard-studio.creativecode.com.co/)
[![Licencia: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE)
[![GitHub Stars](https://img.shields.io/github/stars/creativecodeco/gitcard-studio?style=flat-square)](https://github.com/creativecodeco/gitcard-studio/stargazers)
[![GitHub Sponsors](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?style=flat-square&logo=github)](https://github.com/sponsors/joaltoroc)
[![Visitas al Perfil](https://gitcard-studio.creativecode.com.co/api/badge?username=joaltoroc&type=views&color=38bdf8)](https://gitcard-studio.creativecode.com.co/)

[🌐 English](README.md) · **🇪🇸 Español** · [🚀 Abrir Estudio en Vivo](https://gitcard-studio.creativecode.com.co/) · [📖 Endpoints API](#-endpoints-de-la-api) · [🐳 Autohospedaje](#-desarrollo-local-y-autohospedaje)

<br />

[![Estudio Interactivo GitCard Studio](docs/studio-preview.png)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=tokyonight&locale=es)

*👆 Haz clic para abrir el estudio en vivo — personaliza tus tarjetas, previsualiza tu README completo y copia el Markdown en un clic (sin instalar nada).*

</div>

---

## ¿Por qué GitCard Studio?

La mayoría de generadores de tarjetas para GitHub fallan cuando más los necesitas: las instancias públicas agotan los límites de tasa de GitHub, los avatares externos se rompen detrás del proxy Camo, el trabajo en repositorios privados queda invisible y ajustar parámetros en URLs a mano es tedioso.

**GitCard Studio** resuelve esto como **estudio web en vivo** y como **microservicio open-source autohospedable**, construido con **NestJS, Fastify, TypeScript y Astro**:

- **14 Tarjetas e Insignias en Vivo** — Estadísticas generales, lenguajes más usados, matriz de hábitos de commit 7x24, racha de contribuciones, rango de desarrollador, trofeos, tech stack, repositorios destacados, vistas por proyecto, sponsors, estado del día, matriz temporal e insignias estilo Shields.io.
- **18 Temas Curados + Paleta Personalizada** — `dark`, `light`, `tokyonight`, `glassmorphism`, `neon`, `radical`, `dracula`, `nord`, `catppuccin` (4 variantes), `cyberpunk`, `gruvbox`, `synthwave`, `midnight`, `retrowave`, `solarized` y colores hex personalizados.
- **Sin Caídas por Rate Limits y Bypass de Proxy Camo** — Doble caché LRU + Redis (TTL de 2 horas) protege contra el límite de 5.000 req/h de GitHub, y la incrustación de avatares en Base64 del lado del servidor garantiza renderizado perfecto en `camo.githubusercontent.com`.
- **Repositorios Privados y Organizaciones (OAuth en 1 Clic)** — Conexión de solo lectura con GitHub App OAuth (o PAT), cifrado AES-256-GCM en reposo y controles completos de exportación/eliminación GDPR.
- **Exportación SVG + PNG y 7 Idiomas** — Renderizado vectorial SVG o imagen PNG (`&format=png`) traducido dinámicamente a `es`, `en`, `fr`, `de`, `pt`, `ja` y `zh`.
- **Seguridad de Grado Empresarial** — Auditado bajo OWASP Top 10, validación regex estricta y sanitización XML/XSS, cabeceras Fastify Helmet, rate limiting por niveles y contenedor Docker sin usuario root.

---

## ⚡ Inicio Rápido (Pega en tu README de GitHub)

Reemplaza `tu-usuario` por tu usuario de GitHub, o arma tu README completo visualmente en **[gitcard-studio.creativecode.com.co](https://gitcard-studio.creativecode.com.co/)**:

```markdown
<!-- Tarjeta de Estadísticas Generales -->
[![Estadísticas de GitHub](https://gitcard-studio.creativecode.com.co/api/stats?username=tu-usuario&theme=tokyonight&locale=es)](https://gitcard-studio.creativecode.com.co/)

<!-- Lenguajes más Usados -->
[![Lenguajes más Usados](https://gitcard-studio.creativecode.com.co/api/languages?username=tu-usuario&theme=tokyonight&locale=es)](https://gitcard-studio.creativecode.com.co/)

<!-- Matriz de Hábitos de Commit 7x24 -->
[![Actividad de Commits](https://gitcard-studio.creativecode.com.co/api/commit-activity?username=tu-usuario&theme=neon&locale=es)](https://gitcard-studio.creativecode.com.co/)

<!-- Insignia de Visitas al Perfil -->
[![Visitas al Perfil](https://gitcard-studio.creativecode.com.co/api/badge?username=tu-usuario&type=views&color=38bdf8)](https://gitcard-studio.creativecode.com.co/)
```

---

## ✨ Galería de Tarjetas SVG en Vivo

*Cada tarjeta es renderizada en tiempo real por la API de GitCard Studio — haz clic en cualquiera para personalizarla:*

<div align="center">

| 📊 Estadísticas Generales (`dark`) | 💻 Lenguajes más Usados (`tokyonight`) |
| :---: | :---: |
| [![Tarjeta de Estadísticas](https://gitcard-studio.creativecode.com.co/api/stats?username=joaltoroc&theme=dark&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=dark&locale=es) | [![Tarjeta de Lenguajes](https://gitcard-studio.creativecode.com.co/api/languages?username=joaltoroc&theme=tokyonight&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=tokyonight&locale=es) |

| 📅 Matriz de Hábitos 7x24 (`neon`) | 🔥 Racha de Contribuciones (`radical`) |
| :---: | :---: |
| [![Matriz de Hábitos](https://gitcard-studio.creativecode.com.co/api/commit-activity?username=joaltoroc&theme=neon&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=neon&locale=es) | [![Racha de Contribuciones](https://gitcard-studio.creativecode.com.co/api/streak?username=joaltoroc&theme=radical&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=radical&locale=es) |

| 🎖️ Rango de Desarrollador (`glassmorphism`) | ⭐ Repositorios Destacados (`solarized`) |
| :---: | :---: |
| [![Rango de Desarrollador](https://gitcard-studio.creativecode.com.co/api/rank?username=joaltoroc&theme=glassmorphism&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=glassmorphism&locale=es) | [![Repositorios Destacados](https://gitcard-studio.creativecode.com.co/api/top-repos?username=joaltoroc&theme=solarized&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=solarized&locale=es) |

| 🏆 Trofeos e Hitos Alcanzados (`dark`) |
| :---: |
| [![Trofeos en GitHub](https://gitcard-studio.creativecode.com.co/api/trophies?username=joaltoroc&theme=dark&locale=es)](https://gitcard-studio.creativecode.com.co/?user=joaltoroc&theme=dark&locale=es) |

</div>

---

## 🥊 Comparativa frente a Alternativas Tradicionales

| Característica | GitCard Studio | Alternativas Tradicionales (`github-readme-stats`, etc.) |
| :--- | :--- | :--- |
| **Disponibilidad y Rate Limits** | Doble **Caché LRU + Redis (2h TTL)** evita agotar la cuota de la API de GitHub. | ⚠️ Instancias públicas frecuentemente bloqueadas o caídas. |
| **Repositorios Privados y Orgs** | **GitHub App OAuth en 1 clic** con cifrado criptográfico AES-256-GCM. | ❌ Requiere tokens PAT manuales o carece de soporte. |
| **Compatibilidad Proxy Camo** | **Incrustación de avatares en Base64** en servidor para `camo.githubusercontent.com`. | ⚠️ Imágenes externas fallan con frecuencia detrás de Camo. |
| **Matriz de Hábitos (7x24)** | **Mapa de calor semanal por horas (168 celdas)** con tu rutina real de código. | ❌ No disponible o limitado a totales por día. |
| **Temas y Formatos** | **18 temas + paleta Custom**, exportación **SVG y PNG**, **7 idiomas**. | ⚠️ Pocos temas, solo SVG y configuración manual por URL. |
| **Estudio Web y README en 1 Clic** | **Panel en Astro** con vista previa en vivo, layouts y copia rápida de Markdown. | ❌ Edición manual de parámetros en URLs crudas. |
| **Seguridad** | **Auditado OWASP Top 10**, validación regex estricta, Helmet, Docker sin root. | ⚠️ Susceptibles a inyecciones SVG, ReDoS o SSRF. |

---

## 📡 Endpoints de la API

URL base: `https://gitcard-studio.creativecode.com.co`

| Endpoint | Descripción | Parámetros Requeridos |
| :--- | :--- | :--- |
| `GET /api/stats` | Estadísticas generales (commits, estrellas, PRs, issues, seguidores, forks) | `username` |
| `GET /api/languages` | Distribución de lenguajes más usados ponderada por bytes | `username` |
| `GET /api/commit-activity` | Matriz semanal 7x24 de hábitos de commit por hora | `username` |
| `GET /api/streak` | Racha activa, racha más larga y días activos totales | `username` |
| `GET /api/rank` | Tarjeta de rango/grado de desarrollador (`S+`, `A+`, `B`, etc.) | `username` |
| `GET /api/trophies` | Trofeos e hitos alcanzados en GitHub | `username` |
| `GET /api/top-repos` | Tarjeta con los repositorios más destacados | `username` |
| `GET /api/tech-stack` | Tarjeta visual de stack tecnológico inferido de tus repositorios | `username` |
| `GET /api/repo` | Tarjeta individual de un repositorio destacado | `username`, `repo` |
| `GET /api/repo-views` | Tarjeta estilizada con contador de visitas por proyecto | `username`, `repo` |
| `GET /api/sponsors` | Resumen del perfil de GitHub Sponsors (mensuales y únicos) | `username` |
| `GET /api/today-status` | Insignia en vivo con el estado de commits del día actual | `username` |
| `GET /api/timeline-matrix` | Matriz horaria de distribución de commits por período | `username` |
| `GET /api/views` | Insignia de contador de visitas al perfil o proyecto | `username` *(opcional `repo`)* |
| `GET /api/badge` | Insignia SVG personalizable estilo Shields.io | `username`, `type` |

### Parámetros Comunes

| Parámetro | Valores | Por defecto |
| :--- | :--- | :--- |
| `username` | Usuario u organización de GitHub válido (`/^[a-z\d](?:[a-z\d]\|-(?=[a-z\d])){0,38}$/i`) | *Obligatorio* |
| `theme` | `dark`, `light`, `neon`, `glassmorphism`, `solarized`, `radical`, `tokyonight`, `catppuccin_latte`, `catppuccin_frappe`, `catppuccin_macchiato`, `catppuccin_mocha`, `dracula`, `nord`, `cyberpunk`, `gruvbox`, `synthwave`, `midnight`, `retrowave` | `dark` |
| `locale` / `lang` | `es`, `en`, `fr`, `de`, `pt`, `ja`, `zh` | `es` |
| `format` | `svg`, `png` | `svg` |
| `card_width` | Ancho personalizado en píxeles o porcentaje (ej. `495`, `100%`) | Por defecto de tarjeta |

---

## 🚀 Desarrollo Local y Autohospedaje

### Requisitos Previos

- **Node.js** v24 o superior
- **pnpm** v12+ (gestor de paquetes del monorepo)
- **PostgreSQL** (y **Redis** opcional para caché distribuido)
- *(Opcional)* Token de acceso personal de GitHub (`GITHUB_TOKEN`) para elevar el límite a 5.000 req/h

### Instalación

```bash
git clone https://github.com/creativecodeco/gitcard-studio.git
cd gitcard-studio
pnpm install
cp .env.example .env
```

Configura las variables principales en `.env`:
- `GITHUB_TOKEN`: Token PAT de GitHub para mayor cuota de API.
- `ENCRYPTION_KEY`: Clave hexadecimal de 64 caracteres para cifrado AES-256-GCM.
- `METRICS_KEY`: Clave secreta obligatoria para acceder a `/api/metrics` y `/admin/metrics` (responde `403` si no está definida).
- `DATABASE_URL` (o `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD`, `DB_DATABASE`).
- `REDIS_URL` *(opcional)*: Habilita caché distribuido con fallback automático a LRU en memoria.

### Scripts Disponibles

```bash
pnpm dev            # Backend NestJS + Fastify en modo watch (http://localhost:3000)
pnpm dev:frontend   # Servidor de desarrollo del frontend Astro
pnpm build          # Compilación de producción (Astro estático + NestJS backend)
pnpm start          # Inicia el servidor compilado de producción
pnpm test           # Ejecuta pruebas unitarias e integración con Vitest
pnpm test:e2e       # Ejecuta suite End-to-End con Playwright
pnpm scan:all       # Escaneo completo (seguridad, integridad, arquitectura, buenas prácticas y dependencias)
pnpm format:check && pnpm lint
```

<details>
<summary><strong>🏗️ Arquitectura del Proyecto (Monorepo Clean Architecture)</strong></summary>

```text
gitcard-studio/
├── backend/src/
│   ├── domain/              # Entidades de negocio puras y contratos de repositorios
│   ├── use-cases/           # Orquestadores de aplicación (cards, history, metrics, tokens, users)
│   ├── adapters/            # Presentadores SVG/PNG, conversor de imágenes, repositorios GitHub y TypeORM
│   ├── infrastructure/      # Caché Redis/LRU, PostgreSQL/TypeORM, seguridad AES-256-GCM, i18n y logger
│   ├── modules/             # Controladores NestJS + Fastify (cards, auth, tokens, metrics, webhooks, api-v1)
│   └── main.ts              # Arranque Fastify con Helmet, CORS, rate-limit, Brotli/Gzip y ETag
├── frontend/src/            # Estudio web estático construido en Astro 7
│   ├── components/          # ControlPanel, CardPreview, CardFilterBar, SampleReadmeSection y modales
│   ├── pages/               # index, centro de ayuda, privacidad, términos, admin/metrics y sitemap
│   └── utils/               # Generador de URLs y README, almacenamiento cifrado AEAD, i18n (7 idiomas)
└── Dockerfile               # Imagen multi-etapa node:24-alpine bajo usuario no-root `node`
```

</details>

<details>
<summary><strong>📊 Panel de Métricas Admin y 🔒 Seguridad OWASP</strong></summary>

- **Panel Administrativo (`/admin/metrics`)**: Autenticado mediante cabecera `x-api-key` contra `METRICS_KEY`. Muestra KPIs en tiempo real (renders totales, usuarios activos, perfiles con README verificado), gráficas de distribución por tarjeta, origen de tráfico (Camo vs. web directa) y auditoría individual o en lote de READMEs en GitHub.
- **Alineación OWASP Top 10**: Validación regex y escape XML/HTML estricto (`escapeXml`, `sanitizeColor`, `sanitizeBadgeLabel`), protección SSRF en llamadas salientes, cifrado AES-256-GCM de tokens OAuth/PAT y cookies `HttpOnly`, rate limiting por niveles que devuelve tarjetas SVG válidas en caso de bloqueo y denegación `403` por defecto en métricas. Consulta [SECURITY.md](SECURITY.md) para reporte responsable.

</details>

<details>
<summary><strong>🐳 Despliegue en Docker y Coolify</strong></summary>

1. Crea una nueva **Application** en Coolify conectada a este repositorio de GitHub.
2. Selecciona **Dockerfile** como método de compilación y expón el puerto `3000`.
3. Añade un servicio de **PostgreSQL** (y opcionalmente **Redis**).
4. Configura las variables de entorno (`DATABASE_URL` o `DB_*`, `ENCRYPTION_KEY`, `GITHUB_TOKEN`, `METRICS_KEY`).
5. Haz clic en **Deploy** — el `Dockerfile` multi-etapa compila Astro y NestJS y ejecuta la aplicación bajo el usuario sin privilegios `node`.

</details>

---

## 💖 Apoya el Proyecto y Contribuye

- **Patrocina el desarrollo continuo:** [GitHub Sponsors (@joaltoroc)](https://github.com/sponsors/joaltoroc)
- **Contribuye:** Revisa la [Guía de Contribución (CONTRIBUTING.md)](CONTRIBUTING.md) para normas de estilo, límites de Clean Architecture y envío de Pull Requests.
- **Licencia:** Bajo licencia [MIT](LICENSE). Desarrollado y mantenido por **[CreativeCode.com.co](https://creativecode.com.co)**.
