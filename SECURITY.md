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
- Actions fijadas por SHA completo y restringidas a actions GitHub-owned o verified.
- Dependabot, dependency graph, secret scanning y push protection activos por defecto en la organización.
- Sin datos personales en logs, métricas ni reportes agregados.
