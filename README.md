# SecurityForge · Sprint 000

SecurityForge convierte reportes defensivos de seguridad en decisiones de entrega reproducibles. El piloto se enfoca en pull requests de repositorios autorizados y usa datos sintéticos durante la definición.

**Usuario inicial** · Mantenedor de un repositorio o responsable de CI/CD.  
**Resultado** · Dictamen explicable para un commit y una política específicos, con acciones de remediación.  
**Relación con Forge** · SpecForge gobierna requisitos, sprints y continuidad. PipelineForge integra el dictamen en CI/CD. SecurityForge concentra la evaluación defensiva.

## Leer primero

- [Definición del producto, controles y Sprint 000](docs/sprint-000.md)
- [Discovery](.specforge/discovery.json), [Project Manifest](.specforge/manifest.json) y [perfil de readiness](.specforge/readiness.json)
- [Perfil de bootstrap](.specforge/bootstrap-profile.json) y [evidencia de ejecución](docs/evidence)

El Sprint 000 documenta y verifica el diseño inicial. El MVP queda propuesto. El equipo de revisión puede recuperar el estado con `specforge restore --json` y `specforge context-audit --json` desde una clonación del repositorio. La restauración comprueba integridad del contexto, mientras la aceptación del diseño corresponde a una revisión aparte.
