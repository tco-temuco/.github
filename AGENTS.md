# AGENTS.md — mapa de la organización tco-temuco

Guía para personas y agentes de IA que trabajan en cualquier repositorio de la organización. Las reglas específicas de cada repo viven en su propio `AGENTS.md` y de la carpeta correspondiente; tienen prioridad sobre esta guía general.

## Repositorios

| Repositorio | Visibilidad | Rol |
| --- | --- | --- |
| `.github` | Público | Perfil de la org, archivos de comunidad por defecto y este mapa. Sin código de producto ni secretos. |
| `tco-temuco` | Privado | Producto propio: guía ciudadana de Temuco (`tco.`). App Astro SSR + PostgreSQL/Drizzle, panel PYME y resumen municipal. |
| `plantilla-proyecto` | Privado (template) | Esqueleto base para nuevos proyectos: `AGENTS.md`, CI, Dependabot y convenciones. |

## Convenciones para agentes

- Lee primero el `AGENTS.md` del repo y el de la carpeta donde vas a trabajar.
- Usa tu propia sesión `gh` autenticada para leer o crear issues y PRs; nunca compartas tokens ni los escribas en archivos.
- Antes de editar datos verificables (precios, horarios, eventos, locales), confirma la fuente oficial; no inventes datos.
- Nunca subas secretos, `.env` reales ni datos personales. `.env.example` documenta solo nombres.
- Acciones de GitHub fijadas por SHA completo; la org solo permite actions GitHub-owned o verified.
- Commits convencionales (inglés) y PRs pequeños con descripción, cambios, pruebas ejecutadas y riesgos.
- Todo cambio de comportamiento actualiza tests y documentación (`README.md`, `AGENTS.md` o `docs/`) en el mismo PR.
- Cambios de esquema: `src/db/schema.ts` → `pnpm db:generate` → revisar SQL en `drizzle/` → `pnpm db:migrate`; nunca `db:push` en producción.

## Privacidad y cumplimiento

- Ley 21.719 y Ley 21.595: sin datos personales en métricas, sin tokens en analytics y agregados con umbral mínimo `k >= 3`.
- Los datos de clientes son confidenciales: cada cliente tiene su propio repo privado (`cliente-<slug>`) con acceso limitado al equipo asignado.

## Repos futuros

Solo se crea un repo nuevo cuando tenga ciclo de vida propio (deploy o cron independiente, segundo producto o cliente nuevo). Nombres sugeridos: `cliente-<slug>` (privado) y `tco-<área>` para productos internos.
