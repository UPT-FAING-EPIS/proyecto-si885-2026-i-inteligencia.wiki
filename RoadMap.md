# RoadMap

El RoadMap define la evolucion del sistema EPIS Analytics desde el prototipo actual hacia una version mas completa.

## RoadMap general

| Fase | Periodo estimado | Objetivo | Estado |
| :- | :-: | :- | :-: |
| Fase 1 | Semana 1 | Analisis inicial y estructura base del proyecto | Completado |
| Fase 2 | Semana 2 | Modelos, repositorios y servicios base | Completado |
| Fase 3 | Semana 3 | Controladores/API y pruebas backend | Completado |
| Fase 4 | Semana 4 | Frontend Angular y dashboards | Completado |
| Fase 5 | Semana 5 | Login con token y rutas protegidas | Completado |
| Fase 6 | Semana 6 | Graficos, filtros por red social y responsividad | Completado |
| Fase 7 | Semana 7 | Documentacion FD01, FD02 y README | En progreso |
| Fase 8 | Semana 8 | Terraform, costos e infraestructura validada | En progreso |
| Fase 9 | Futuro | Integracion con datos reales o APIs externas | Pendiente |
| Fase 10 | Futuro | Despliegue cloud controlado | Pendiente |

## RoadMap funcional

| Funcionalidad | Prioridad | Estado | Observacion |
| :- | :-: | :-: | :- |
| Login real | Alta | Completado | Usuario, contrasena y token |
| Dashboard personal | Alta | Completado | Metricas por estudiante |
| Dashboard global | Alta | Completado | Agregados por ciclo y red |
| Filtro por red social | Alta | Completado | Todas, LinkedIn, Instagram, YouTube |
| Busqueda de estudiante | Media | Pendiente | Buscar y abrir perfil desde listado |
| Administracion de usuarios | Media | Pendiente | Cambio de contrasena y roles |
| Power BI simulado o embebido | Media | Pendiente | Evaluar alternativa visual |
| Exportacion de reportes | Baja | Pendiente | PDF o CSV |

## RoadMap tecnico

| Mejora tecnica | Prioridad | Estado | Beneficio |
| :- | :-: | :-: | :- |
| Pruebas unitarias backend | Alta | Completado | Reduce regresiones |
| Pruebas frontend | Media | Completado | Valida render inicial |
| Terraform | Alta | Completado | Infraestructura reproducible |
| Infracost | Alta | Completado | Costos antes de desplegar |
| CI/CD GitHub Actions | Media | Pendiente | Automatiza pruebas y build |
| PostgreSQL | Media | Pendiente | Mejor persistencia para produccion |
| HTTPS y dominio | Media | Pendiente | Acceso seguro en despliegue |
| Observabilidad | Baja | Pendiente | Logs y metricas de operacion |

## Hitos de entrega

| Hito | Criterio de aceptacion |
| :- | :- |
| Prototipo local funcional | Login, dashboard personal y global operan desde navegador |
| API validada | Pruebas backend pasan correctamente |
| Frontend validado | Build Angular y pruebas pasan correctamente |
| Documentacion base | FD01, FD02 y README completos |
| Infraestructura validada | `terraform validate` correcto e Infracost con costo estimado |
| Presentacion final | Demostracion del flujo completo y explicacion de arquitectura |
