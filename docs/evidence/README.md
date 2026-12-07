# Evidencia de Sprint 000

La preparación local con SpecForge 0.1.0 produjo un Discovery completo, un manifiesto válido y un plan de bootstrap validado para el destino evaluado en esa sesión. El perfil público contiene una ruta de ejemplo. Cada nuevo destino requiere regenerar el plan y vincular su aprobación al digest resultante.

Las comprobaciones de Discovery se reproducen desde la raíz de una clonación con SpecForge 0.1.0 disponible:

```sh
specforge discover --input .specforge/discovery.json --profile .specforge/readiness.json --json
specforge manifest validate --input .specforge/manifest.json --json
specforge readiness evaluate --gate G0 --profile .specforge/readiness.json --discovery .specforge/discovery.json --json
specforge restore --json
specforge context-audit --json
```

El alcance de esta evidencia es la definición del producto. La implementación y la aceptación del MVP se evalúan por separado.
