# Política de seguridad

## Versiones soportadas

Solo la rama `main` de cada repositorio recibe correcciones de seguridad.

## Reportar una vulnerabilidad

No abras un issue público para reportar vulnerabilidades.

Escríbenos a **contacto.tco.temuco@gmail.com** con:

- Repositorio, commit o URL afectada.
- Descripción del problema y pasos para reproducirlo.
- Impacto estimado.
- Evidencia o proof of concept, si lo tienes.

También puedes usar **Security → Report a vulnerability** (GitHub Security Advisories) en el repositorio correspondiente cuando esté habilitado.

Confirmaremos la recepción por correo y coordinaremos la corrección y divulgación responsable. No incluyas datos personales de terceros ni secretos reales en el reporte.

## Prácticas obligatorias

- 2FA obligatoria en accesos a GitHub, hosting, DNS y base de datos.
- Secretos solo en gestores de secretos; `.env` nunca se versiona.
- Actions fijadas por SHA completo y restringidas a GitHub-owned y la allowlist explícita de la org (`verified_allowed: false`: `oven-sh/setup-bun@*`, `pnpm/action-setup@*`, `kentaro-m/auto-assign-action@*`).
- Despliegues desde CI a la nube mediante OIDC (sin llaves estáticas en GitHub Secrets).
- Dependabot y dependency graph forzados en privados (`tco-privados-free`) más escaneo de secretos con Gitleaks en CI; secret scanning y push protection nativos activos en repos públicos.
- Immutable releases activado a nivel de organización.
- Sin datos personales en logs, métricas ni reportes agregados.
