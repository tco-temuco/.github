# Gobernanza y operación — tco-temuco

Reglas para operar la empresa y sus proyectos en GitHub con el plan gratuito (GitHub Free).

## Roles y permisos

- **Owners:** `sebitabravo` y `franbuilds` (dos owners para continuidad).
- **Equipo `core`:** fundadores con permiso write en `plantilla-proyecto` y `.github`.
- **Permiso base de la org:** `none`. Cada repo privado se comparte solo con el equipo o miembros asignados.
- **Repos de clientes:** privados, un repo por cliente (`cliente-<slug>`), acceso limitado al equipo asignado. Nunca compartir un repo entre clientes.
- **2FA:** obligatoria para todos los miembros de la organización.

## Repositorios

| Repo | Visibilidad | Uso |
| --- | --- | --- |
| `.github` | Público | Perfil de la org, archivos de comunidad por defecto y este mapa operativo. |
| `tco-temuco` | Privado | Producto propio `tco.` (guía ciudadana de Temuco). |
| `plantilla-proyecto` | Privado (template) | Base Astro + TypeScript + Bun: `AGENTS.md`, `docs/STACK.md`, CI, Dependabot y presupuesto de bundle. |
| `cliente-<slug>` | Privado | Proyecto para un cliente específico. Se crea desde `plantilla-proyecto`. |

Un repo nuevo solo se crea cuando tiene ciclo de vida propio (deploy o cron independiente, segundo producto o cliente nuevo).

## Reglas de trabajo

- PRs pequeños, un objetivo por PR, squash merge y borrar la rama al integrar.
- CI en verde obligatorio en la práctica antes de mergear (`check`, `lint`, `test` y `audit` si aplica).
- Todo cambio de comportamiento actualiza tests y documentación en el mismo PR.
- Commits convencionales en inglés, sin attribution de IA.
- Actions fijadas por SHA completo; la org solo permite GitHub-owned, verified, `pnpm/action-setup@*` y `oven-sh/setup-bun@*`.
- Estándar técnico del equipo (stack, rendimiento, Bun/Astro/Svelte/Go/Rust, excepciones enterprise): `plantilla-proyecto/docs/STACK.md`.
- Permisos de workflow por defecto: `read`, sin aprobar PRs automáticamente.
- Secretos solo en el gestor del hosting o `.env` local; nunca en el repo. `.env.example` documenta solo nombres.

### Plan GitHub Free

- En repos **privados**, GitHub Free no permite rulesets ni branch protection. El control es CI en PR + revisión humana + solo owners con rol admin en los repos.
- En `.github` **público** sí hay ruleset activo `protege-main`: exige PR, bloquea borrado y force push de `main`.
- `plantilla-proyecto` tiene alertas de Dependabot y security updates activos. Secret scanning/push protection no está disponible en privados Free.
- Immutable releases está activado a nivel de organización.

## Incorporar un proyecto de cliente

1. Crear el repo desde `plantilla-proyecto` como **privado** con nombre `cliente-<slug>`.
2. Completar `AGENTS.md` y `README.md` (dueño, estado, deploy, stack).
3. Dar acceso solo a los miembros/equipo que trabajarán en el contrato (el permiso base es `none`).
4. Definir en el README quién es dueño del código y la licencia según el contrato.
5. Configurar deploy y secretos fuera de GitHub; verificar CI y Dependabot.
6. Al cierre del contrato: exportar o transferir el repo según contrato y revocar accesos.

## Trabajo con IA

- Cada repo tiene `AGENTS.md` en la raíz y reglas adicionales por carpeta cuando haga falta; `CLAUDE.md` apunta a `AGENTS.md`. El estándar de stack del equipo está en `plantilla-proyecto/docs/STACK.md` y se aplica antes de elegir framework o dependencias.
- Este repo `.github/AGENTS.md` es el mapa de la organización para agentes.
- Cada agente usa la sesión `gh` personal de su desarrollador; nunca se comparten tokens.
- La persona que firma el PR responde por el código aunque lo haya generado una IA.
