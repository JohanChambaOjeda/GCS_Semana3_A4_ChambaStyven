# Modelo de Calidad ISO/IEC 25010

| Atributo | Definicion | Metrica verificable | EC que lo soporta |
|---|---|---|---|
| Funcionalidad | Cumplimiento de requisitos definidos | 100% de REQ implementados y probados | SRS_v1.md, /tests |
| Fiabilidad | Sistema opera sin fallos | Disponibilidad >= 99% mensual | /src, /config |
| Seguridad | Proteccion contra acceso no autorizado | 0 contrasenas en texto plano; bcrypt obligatorio | /config, /src |
| Mantenibilidad | Facilidad para modificar sin romper | Cobertura de pruebas >= 60% en funciones criticas | /tests, /src |
| Usabilidad | Facilidad de uso para el usuario | Tarea completada en <= 3 pasos por el 90% de usuarios | /docs/SRS |
| Rendimiento | Velocidad de respuesta del sistema | Respuesta <= 2s en el 95% de consultas | /src, /config |

## Metricas estrella
1. Seguridad: 0 contrasenas en texto plano - verificable con revision de codigo
2. Rendimiento: respuesta <= 2 segundos - verificable con pruebas de carga
