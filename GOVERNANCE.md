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
- Actions fijadas por SHA completo; la org solo permite actions GitHub-owned y la allowlist explícita (`oven-sh/setup-bun@*`, `pnpm/action-setup@*`), con `verified_allowed: false` para reducir superficie de ataque en la cadena de suministro. Si se conecta AWS/Amplify vía OIDC, sumar `aws-actions/*` a la allowlist.
- Aprobación de workflows en forks externos configurada en `all_external_contributors`.
- Criterio tecnológico e innovación (principios para dispositivos modestos, anti-inercia, libertad para tecnologías modernas estables en producción y excepciones enterprise): `plantilla-proyecto/docs/STACK.md`.
- Permisos de workflow por defecto: `read`, sin aprobar PRs automáticamente.
- Squash merge configurado con título y cuerpo del PR (`PR_TITLE` + `PR_BODY`) y borrado automático de ramas.
- Secretos solo en el gestor del hosting o `.env` local; nunca en el repo. `.env.example` documenta solo nombres. En despliegues cloud desde CI usar OIDC, nunca llaves estáticas de larga duración.

### Plan GitHub Free y mitigaciones

- En repos **privados**, GitHub Free no permite rulesets ni branch protection. El control es CI en PR + revisión humana + solo owners con rol admin en los repos.
- En `.github` **público** sí hay ruleset activo `protege-main`: exige PR, check obligatorio `validate`, bloquea borrado y force push de `main` y solo permite squash. Cuando el equipo fundador acepte las invitaciones, subir `required_approving_review_count` a `1` y activar `require_code_owner_review`.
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
