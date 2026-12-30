# Contribuir en tco.

Estas reglas aplican a todos los repositorios de la organización `tco-temuco`.

## Flujo de trabajo

1. **Issue primero (cuando aplique):** describe el problema o cambio esperado con contexto reproducible.
2. **Rama corta desde `main`:** `feat/<tema>`, `fix/<tema>`, `docs/<tema>` o `chore/<tema>`.
3. **PR pequeño:** un objetivo por PR; incluye qué cambió, por qué, pruebas ejecutadas y riesgos.
4. **CI en verde:** los comandos del repo según su stack (`bun run check`, `bun run lint`, `bun test` en proyectos nuevos con Bun; `pnpm check`, `pnpm lint`, `pnpm test` en `tco-temuco`). El audit se define en cada repo.
5. **Revisión:** al menos otra persona (o un agente revisor) revisa antes de integrar. Quien firma el PR asume la responsabilidad del código, aunque lo haya generado una IA.
6. **Integración:** squash merge y eliminar la rama.

## Commits

- Formato convencional en inglés: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`.
- Sin attribution de IA ni trailers automáticos.
- Un commit final limpio por PR (squash usando el título y cuerpo del PR).

## Reglas técnicas

- **Agentes de IA:** leen `AGENTS.md` raíz y el de la carpeta; si un cambio modifica reglas o comandos, actualiza el `AGENTS.md` correspondiente.
- **Tests:** todo arreglo lleva un test que falle sin él. Los tests no dependen de la fecha, red ni precios que cambian.
- **Datos reales:** nunca inventar precios, horarios, locales o eventos; citar la fuente y fecha de revisión.
- **Migraciones:** `src/db/schema.ts` → `pnpm db:generate` → revisar SQL en `drizzle/` → commit → `pnpm db:migrate` antes de desplegar. Cambios aditivos; nunca `db:push` en producción.
- **Acciones de GitHub:** fijadas por SHA completo; solo actions GitHub-owned y la allowlist explícita de la org (`oven-sh/setup-bun@*`, `pnpm/action-setup@*`).
- **Secretos:** nunca en el repo. Usa `.env` local o el gestor de secretos del hosting; `.env.example` solo documenta nombres.
- **Privacidad:** sin datos personales en métricas ni texto libre; Ley 21.719 y umbral `k >= 3` en agregados.
- **Dependencias:** usar el gestor y lockfile del repo (Bun por defecto en proyectos nuevos: `bun ci` y `bun.lock`; `tco-temuco` hoy usa pnpm). No agregar dependencias sin justificar en el PR ni mezclar lockfiles.

## Comportamiento

Al participar aplica el [Código de Conducta](./CODE_OF_CONDUCT.md). Para vulnerabilidades usa [SECURITY.md](./SECURITY.md), nunca un issue público.
