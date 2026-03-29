# Plan de Gestion de Configuracion

## Elementos de Configuracion (EC)

| EC | Ubicacion | Por que es EC | Quien lo modifica |
|---|---|---|---|
| SRS_v1.md | /docs/SRS/ | Define requisitos; cambia alcance y pruebas | Analista |
| config.example | /config/ | Parametriza el sistema; afecta ejecucion | DevOps |
| test_auth.md | /tests/ | Valida calidad; detecta regresiones | QA |
| SDD_v1.md | /docs/ | Define arquitectura; afecta implementacion | Arquitecto |
| main.php | /src/ | Codigo fuente principal del sistema | Developer |
| Quality_Model.md | /docs/Quality/ | Define metricas de calidad del producto | QA Lead |
| Lifecycle_Impact.md | /docs/Lifecycle/ | Documenta impacto de cambios por fase | PM |
| deploy.sh | /scripts/ | Script de despliegue; afecta produccion | DevOps |
