# AGENTS.md — mapa de la organización tco-temuco

Guía para personas y agentes de IA que trabajan en cualquier repositorio de la organización. Las reglas específicas de cada repo viven en su propio `AGENTS.md` y de la carpeta correspondiente; tienen prioridad sobre esta guía general.

## Repositorios

| Repositorio | Visibilidad | Rol |
| --- | --- | --- |
| `.github` | Público | Perfil de la org, archivos de comunidad por defecto y este mapa. Sin código de producto ni secretos. |
| `tco-temuco` | Privado | Producto propio: guía ciudadana de Temuco (`tco.`). App Astro SSR + PostgreSQL/Drizzle, panel PYME y resumen municipal. |
| `plantilla-proyecto` | Privado (template) | Base Astro + TypeScript + Bun para nuevos proyectos: `AGENTS.md`, `docs/STACK.md`, CI, Dependabot y presupuesto de bundle. |

## Convenciones para agentes

- Lee primero el `AGENTS.md` del repo y el de la carpeta donde vas a trabajar.
- **Criterio de tecnología (ver `plantilla-proyecto/docs/STACK.md`):** elegir el stack según la necesidad real del proyecto y pensando siempre en **dispositivos modestos**. Prohibido elegir React, SPAs pesadas, JavaScript sin tipos o tooling lento solo por inercia de IA. Las tecnologías de referencia (Astro, Svelte/SvelteKit, Bun, Go, Rust, Vite+/Oxc, Tauri/GPUI, etc.) son **ejemplos de partida, no una lista cerrada**: se promueve innovar con herramientas modernas y **estables para producción** respaldadas por documentación oficial, métricas y un ADR en `docs/adr/`. En proyectos de clientes con requisitos enterprise, el contrato manda y se documenta el contexto.
- **Flujo (estándar `octalitycl/standards` adaptado):** en repos desplegables, ramas `main`/`dev`; features/fixes salen de `dev` y van con PR a `dev`; `main` solo se actualiza con PR `dev` -> `main` mergeado por el release owner (`sebitabravo`) con **Create a merge commit**. Squash y rebase están deshabilitados. Nada de commits directos a `main`/`dev`. `guard.yml` valida rama, Conventional Commits, cuerpo del PR ≥ 20 caracteres, sin `Co-authored-by`, y audita el merge a `main`. Tras promover `dev` -> `main`, recrear `dev` desde `main` (lo borra `delete_branch_on_merge`). En repos sin deploy (como `.github`) se trabaja con ramas cortas y PR contra `main`.
- **Permisos:** solo owners (`sebitabravo`, `franbuilds`) tienen write/admin y mergean. El equipo `colaboradores` (`BorBP`, `noagame`) tiene **read** en repos internos y programa/propone cambios por fork privado + PR; nunca se le da write ni acceso a repos de clientes. Si un PR viene de un fork, el owner revisa y mergea.
- Usa tu propia sesión `gh` autenticada para leer o crear issues y PRs; nunca compartas tokens ni los escribas en archivos.
- Antes de editar datos verificables (precios, horarios, eventos, locales), confirma la fuente oficial; no inventes datos.
- Nunca subas secretos, `.env` reales ni datos personales. `.env.example` documenta solo nombres.
- Acciones de GitHub fijadas por SHA completo; la org solo permite actions GitHub-owned y la allowlist explícita (`oven-sh/setup-bun@*`, `pnpm/action-setup@*`, `kentaro-m/auto-assign-action@*`), sin creadores verificados genéricos.
- Cada repo con agentes incluye `.claude/skills/` repo-locales (`branch-pr`, `commit-hygiene`, `docs-alignment`, `issue-creation` y `testing-coverage` donde haya tests) y documenta decisiones/no-goals en su `AGENTS.md` + `docs/adr/`.
- Infraestructura agnóstica al proveedor (Cloudflare Pages/Workers, AWS Amplify u otro según presupuesto y arquitectura; sin acoplamiento a Vercel). Cuando haya CI de despliegue a la nube, usar OIDC en vez de llaves estáticas.
- Commits convencionales (inglés) y PRs pequeños con descripción, cambios, pruebas ejecutadas y riesgos.
- Todo cambio de comportamiento actualiza tests y documentación (`README.md`, `AGENTS.md` o `docs/`) en el mismo PR.
- Cambios de esquema (en `tco-temuco`, hoy con pnpm): `src/db/schema.ts` → `pnpm db:generate` → revisar SQL en `drizzle/` → `pnpm db:migrate`; nunca `db:push` en producción.

## Privacidad y cumplimiento

- Ley 21.719 y Ley 21.595: sin datos personales en métricas, sin tokens en analytics y agregados con umbral mínimo `k >= 3`.
- Los datos de clientes son confidenciales: cada cliente tiene su propio repo privado (`cliente-<slug>`) con acceso limitado al equipo asignado.

## Repos futuros

Solo se crea un repo nuevo cuando tenga ciclo de vida propio (deploy o cron independiente, segundo producto o cliente nuevo). Nombres sugeridos: `cliente-<slug>` (privado) y `tco-<área>` para productos internos.
