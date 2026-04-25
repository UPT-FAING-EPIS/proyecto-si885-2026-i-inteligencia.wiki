# Arquitectura

EPIS Analytics utiliza una arquitectura **cliente-servidor**. El frontend Angular funciona como cliente web y el backend FastAPI expone servicios REST para autenticacion, consulta de estudiantes y dashboards.

## Vista general

```text
Angular Frontend
  Componentes
  Servicios HTTP
  AuthGuard
  AuthInterceptor

FastAPI Backend
  Rutas / controladores
  Servicios de negocio
  Repositorios
  Modelos
  SQLite
```

## Capas del sistema

| Capa | Tecnologia | Responsabilidad |
| :- | :- | :- |
| Frontend | Angular | Login, navegacion, filtros, graficos y consumo de API |
| API | FastAPI | Endpoints REST, CORS, autenticacion y respuestas JSON |
| Servicios | Python | Analitica, autenticacion y generacion de datos |
| Repositorios | Python + SQLite | Acceso a publicaciones y usuarios |
| Modelos | Python dataclasses | Entidades como `Publicacion`, `FiltrosDashboard` y `Usuario` |
| Infraestructura | Terraform | Definicion de recursos cloud para despliegue propuesto |

## Autenticacion

El flujo de autenticacion usa usuario, contrasena y token firmado:

1. El usuario ingresa desde Angular.
2. Angular envia `username` y `password` a `/api/auth/login`.
3. FastAPI valida las credenciales en `AuthService`.
4. El backend retorna un token tipo `Bearer`.
5. Angular guarda la sesion en `sessionStorage`.
6. `AuthInterceptor` agrega el token a rutas protegidas del dashboard.
7. FastAPI valida el token antes de responder metricas privadas.

## Diagrama

El diagrama conceptual se mantiene en el archivo:

```text
arquitectura_epis.puml
```

## Tipo de arquitectura

El sistema no es un MVC clasico monolitico. Es una arquitectura cliente-servidor con backend organizado por capas. Angular actua como capa de presentacion y FastAPI concentra controladores REST, servicios, repositorios y modelos.
