# Gobernanza y operación — tco-temuco

Reglas para operar la empresa y sus proyectos en GitHub con el plan gratuito (GitHub Free).

## Roles y permisos

- **Owners:** `sebitabravo` y `franbuilds` (dos owners para continuidad). Son los únicos con permisos de administración y los únicos que mergean cambios a `main`/`dev`.
- **Equipo `core` (write):** solo los owners (`sebitabravo`, `franbuilds`). Tiene permiso write en `plantilla-proyecto` y `.github`.
- **Equipo `colaboradores` (solo lectura en upstream):** `BorBP` y `noagame` (más los owners como maintainers del team). Permiso **pull/read** únicamente en repos internos (`plantilla-proyecto`, `.github`); **sin write, sin merge, sin ramas en el upstream**. Pueden programar y proponer cambios desde un **fork privado + Pull Request**, que los owners revisan y mergean.
- **Permiso base de la org:** `none`. Cada repo privado se comparte solo con el equipo o miembros asignados; un miembro sin team no ve repos privados.
- **Repos de clientes:** privados, un repo por cliente (`cliente-<slug>`), acceso limitado al equipo asignado. **Nunca** se agregan a `colaboradores` ni comparten entre clientes.
- **Repos futuros internos:** privados por defecto; añadir a `colaboradores` solo con permiso **pull** si el equipo debe verlos. Nunca dar write a quien no sea owner.
- **Fork privado:** habilitado (`members_can_fork_private_repositories: true`) para que `colaboradores` puedan programar y proponer cambios por fork + PR sin escribir en el repo upstream. `members_can_create_repositories`, delete repos, cambiar visibilidad y crear teams están deshabilitados para miembros.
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

- **Estándar de organización:** se adopta [`octalitycl/standards`](https://github.com/octalitycl/standards) adaptado a `tco.` (ver `plantilla-proyecto/docs/adr/0002-estandares-organizacion.md`): flujo `dev`/`main` en repos desplegables, merge commits únicamente, `guard.yml`, Dependabot a `dev`, cobertura exigida en CI y skills repo-locales en `.claude/skills/`.
- PRs pequeños, un objetivo por PR; **merge commits únicamente** (squash y rebase deshabilitados a nivel de repo) y borrar la rama al integrar.
- CI en verde obligatorio en la práctica antes de mergear (`check`, `lint`, `test:coverage`, `build`, `verify:bundle`, `audit` y Gitleaks según el repo).
- Todo cambio de comportamiento actualiza tests y documentación en el mismo PR.
- Commits convencionales, sin `Co-authored-by` ni attribution de IA.
- Actions fijadas por SHA completo; la org solo permite actions GitHub-owned y la allowlist explícita (`oven-sh/setup-bun@*`, `pnpm/action-setup@*`, `kentaro-m/auto-assign-action@*`), con `verified_allowed: false` para reducir superficie de ataque en la cadena de suministro. Si se conecta AWS/Amplify vía OIDC, sumar `aws-actions/*` a la allowlist.
- Aprobación de workflows en forks externos configurada en `all_external_contributors`.
- Criterio tecnológico e innovación (principios para dispositivos modestos, anti-inercia, libertad para tecnologías modernas estables en producción y excepciones enterprise): `plantilla-proyecto/docs/STACK.md`.
- Permisos de workflow por defecto: `read`, sin aprobar PRs automáticamente.
- Merge commits configurados como único método de merge (`allow_merge_commit=true`, squash y rebase deshabilitados) y borrado automático de ramas. Tras promover `dev` -> `main`, recrear `dev` de inmediato (`git checkout -B dev origin/main && git push origin dev`).
- Secretos solo en el gestor del hosting o `.env` local; nunca en el repo. `.env.example` documenta solo nombres. En despliegues cloud desde CI usar OIDC, nunca llaves estáticas de larga duración.

### Plan GitHub Free y mitigaciones

- En repos **privados**, GitHub Free no permite rulesets ni branch protection. El control es CI en PR + revisión humana + solo owners con rol admin en los repos.
- En `.github` **público** sí hay ruleset activo `protege-main`: exige PR, check obligatorio `validate`, bloquea borrado y force push de `main` y solo permite **merge commit**. Cuando el equipo fundador acepte las invitaciones, subir `required_approving_review_count` a `1` y activar `require_code_owner_review`.
- En repos privados desplegables, `.github/workflows/guard.yml` valida rama, título/commits convencionales, cuerpo del PR ≥ 20 caracteres, ausencia de `Co-authored-by` y audita que `main` lo haya mergeado el release owner (`sebitabravo`). Es control social posterior (no impide el click Merge), documentado en el `AGENTS.md` de cada proyecto.
- **Code Security Configurations separadas:** `tco-privados-free` (`enforced` por defecto en privados: Dependency Graph + Dependabot alerts + Dependabot security updates) y `GitHub recommended` (por defecto en públicos, con secret scanning y push protection).
- **Secret scanning gratuito en privados:** `plantilla-proyecto` incluye escaneo con Gitleaks (CLI MIT verificado por SHA256) en CI para suplir la ausencia de Secret Scanning nativo en privados Free.
- **Immutable releases (`all`):** activado en toda la organización. Todo release automatizado debe seguir el flujo **Draft → subir assets/checksums → Publish**, ya que una vez publicado no se pueden modificar assets ni reutilizar el tag.
- **Cuota de CI (2.000 min/mes en privados):** usar `concurrency` con `cancel-in-progress: true`, `cooldown` en Dependabot y agrupar actualizaciones menores/parche.

### Hosting y sostenibilidad financiera

- Infraestructura **agnóstica al proveedor** (sin acoplamiento por defecto a Vercel).
- Priorizar opciones de costo predecible a largo plazo según el tipo de proyecto: Cloudflare Pages/Workers para sitios Astro estáticos o SSR liviano, o AWS Amplify / AWS con **OIDC** y alertas de presupuesto (**AWS Budgets**) desde el día 1.
- Evaluar programas para startups/estudiantes (AWS Activate, GitHub for Startups) cuando se formalice la empresa.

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
