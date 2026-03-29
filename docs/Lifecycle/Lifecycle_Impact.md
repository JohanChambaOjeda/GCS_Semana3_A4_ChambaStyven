# Impacto de Cambio por Fase del Ciclo
Cambio simulado: Caso 2 - 2FA para administradores

| Fase | Que cambia | EC afectados | Riesgo si no se controla | Evidencia de validacion |
|---|---|---|---|---|
| Requisitos | Agregar RNF de autenticacion doble | SRS_v1.md | Ambiguedad en alcance | Checklist de revision |
| Diseno | Actualizar arquitectura de auth | SDD_v1.md | Diseno incompatible | Revision de diagramas |
| Implementacion | Nuevo modulo 2FA en AuthController | /src | Codigo sin pruebas | Code review |
| Pruebas | Casos de prueba para 2FA | /tests | Regresiones no detectadas | Ejecucion de suite |
| Despliegue | Actualizar config de autenticacion | /config | Falla en produccion | Smoke test post-deploy |

## Fase mas costosa
La fase de Pruebas es la mas costosa para cambios no controlados porque un error no detectado aqui llega a produccion y afecta a todos los usuarios.
