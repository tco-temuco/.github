# Contribuir en tco.

Estas reglas aplican a todos los repositorios de la organización `tco-temuco` y adaptan el estándar [`octalitycl/standards`](https://github.com/octalitycl/standards).

## Flujo de trabajo

- **Repos desplegables (por defecto):** dos ramas, `main` (producción) y `dev` (integración). Features/fixes salen de `dev` y abren PR contra `dev`.
- **Repos sin deploy (ej. `.github`):** solo `main`; ramas cortas y PR contra `main`.
- **Nada de commits directos a `main` ni `dev`.** En repos privados Free el control es `guard.yml` (en `.github` público es el ruleset `protege-main`).
- **Nombre de rama:** `^(feat|fix|chore|docs|style|refactor|perf|test|build|ci)/[a-z0-9._-]+$`. Excepción: `dependabot/*`.

## Flujo paso a paso

1. **Rama desde `dev`:** `git checkout dev && git pull origin dev && git checkout -b feat/<tema>`.
2. **Commits — Conventional Commits:** `type(scope): mensaje en imperativo`, en inglés o español según el repo, sujeto ≤ 50 caracteres. Tipos: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`. Sin `Co-authored-by`, `[AI]` ni rastro de IA. Hook local (donde exista): `bun run hooks:install`.
3. **PR pequeño contra `dev`** (o `main` si el repo no usa `dev`): título Conventional Commits, descripción ≥ 20 caracteres con qué cambia, por qué y cómo se probó.
4. **CI en verde:** `guard.yml` valida rama, título, commits, cuerpo y ausencia de `Co-authored-by`. `ci.yml` corre calidad con el stack del repo (`bun run check/lint/test:coverage/build/verify:bundle/audit` en proyectos nuevos; `pnpm` en `tco-temuco`) y Gitleaks.
5. **Revisión humana:** al menos otra persona (o un agente revisor) antes de integrar. Quien firma el PR responde por el código aunque lo haya generado una IA.
6. **Merge a `dev`:** cualquiera del equipo con CI verde, usando **"Create a merge commit"** (nunca squash ni rebase; están deshabilitados).
7. **Promoción `dev` -> `main`:** PR `dev` -> `main`, mergeado **solo por el owner del release** (`sebitabravo` mientras el Vercel Hobby team sea suyo) con **"Create a merge commit"**. `guard.yml` audita `merged_by` después del merge.
8. **Recrear `dev`:** `delete_branch_on_merge` borra `dev` al promover; inmediatamente `git checkout -B dev origin/main && git push origin dev`.

## Por qué merge commit y no squash

En Vercel Hobby (gratis) solo el owner del team es member; Vercel bloquea deploys de commits de otros autores. El squash conserva el autor original de la rama; el merge commit real asigna la autoría a quien mergea. Por eso `vercel.json` desactiva deploys de `dev` y ramas feature y solo `main` despliega, mergeado por el owner.

> En repos privados con GitHub Free no hay rulesets/branch protection nativa. `guard.yml` bloquea push directo en la práctica y valida reglas, pero **no impide técnicamente el click Merge**: es control social posterior. Si el repo pasa a público o Github Team, migrar a rulesets nativos.

## Commits

- Formato convencional en inglés: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`, `perf:`, `style:`, `build:`, `ci:`.
- Sin attribution de IA ni trailers automáticos.
- Un cambio lógico por commit; no mezclar concerns.

## Reglas técnicas

- **Agentes de IA:** leen `AGENTS.md` raíz, el de la carpeta y `.claude/skills/` del repo; si un cambio modifica reglas o comandos, actualiza el `AGENTS.md` correspondiente.
- **Estándar de stack:** `plantilla-proyecto/docs/STACK.md` (principios, referencias, excepciones enterprise) y ADR en `docs/adr/` del proyecto.
- **Tests:** todo arreglo lleva un test que falle sin él; los tests no dependen de fecha, red ni precios cambiantes. La cobertura se exige con umbral en CI (`bun run test:coverage`).
- **Datos reales:** nunca inventar precios, horarios, locales o eventos; citar la fuente y fecha de revisión.
- **Migraciones:** `src/db/schema.ts` → `pnpm db:generate` → revisar SQL en `drizzle/` → commit → `pnpm db:migrate` antes de desplegar. Cambios aditivos; nunca `db:push` en producción.
- **Acciones de GitHub:** fijadas por SHA completo; solo GitHub-owned y la allowlist explícita (`oven-sh/setup-bun@*`, `pnpm/action-setup@*`, `kentaro-m/auto-assign-action@*`), con `verified_allowed: false`.
- **Secretos:** nunca en el repo. Usa `.env` local o el gestor de secretos del hosting; `.env.example` solo documenta nombres. CI de deploy usa OIDC, no llaves estáticas.
- **Privacidad:** sin datos personales en métricas ni texto libre; Ley 21.719 y umbral `k >= 3` en agregados.
- **Dependencias:** gestor y lockfile del repo (Bun por defecto en proyectos nuevos: `bun ci` y `bun.lock`; `tco-temuco` hoy usa pnpm). No mezclar lockfiles. Dependabot apunta a `dev`.

## Roles, permisos y aportes de `colaboradores`

- **Owners (`sebitabravo`, `franbuilds`):** únicos con admin/write y únicos que mergean PRs a `dev`/`main`.
- **Equipo `colaboradores` (`BorBP`, `noagame`):** solo **read** en repos internos. Pueden programar en su propio fork, pero no pushear al upstream, crear ramas ahí, mergear PRs, borrar ramas ni modificar workflows.
- En repos privados Free no hay ruleset nativo: la protección real es **no otorgar write** más la revisión de owners y `guard.yml`. Nunca agregar a `colaboradores` con permiso write.
- Los repos de clientes no se comparten con `colaboradores`.

### Flujo intuitivo para programar como colaborador (fork + PR)

1. **Fork privado:** en GitHub abre el repo y pulsa **Fork**, o:
   ```bash
   gh repo fork tco-temuco/plantilla-proyecto --clone
   cd plantilla-proyecto
   ```
2. **Rama nueva desde `dev`:** `git checkout dev && git pull origin dev && git checkout -b feat/mi-aporte`.
3. **Instala y programa:** `bun install && bun run hooks:install`; haz tu cambio y corre la verificación local (`bun run check`, `bun run lint`, `bun run test:coverage`, `bun run build`, `bun run verify:bundle`).
4. **Commit y push a tu fork:** commits Conventional, sin `Co-authored-by`; `git push -u origin feat/mi-aporte`.
5. **Abre el PR al upstream:**
   ```bash
   gh pr create --repo tco-temuco/plantilla-proyecto --base dev --head <tu-usuario>:feat/mi-aporte \
     --title "feat(scope): descripcion" --body "Que cambia, por que y como se probo"
   ```
   También puedes usar el botón **Contribute → Open pull request** en GitHub.
6. **Revisión y merge:** CI/guard corren sobre el PR. Un owner revisa, comenta y mergea con **Create a merge commit** (solo owners pueden mergear). El PR de fork no recibe secretos ni permisos de escritura.
7. **Actualiza tu fork:** en GitHub **Sync fork**, o `git fetch upstream && git checkout dev && git merge --ff-only upstream/dev && git push`.

Si tu fork no aparece como opción, revisa que la org tenga habilitado fork privado y que tengas acceso de lectura al repo (`colaboradores`).

## Comportamiento

Al participar aplica el [Código de Conducta](./CODE_OF_CONDUCT.md). Para vulnerabilidades usa [SECURITY.md](./SECURITY.md), nunca un issue público.
