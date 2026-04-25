# API

El backend de EPIS Analytics expone endpoints REST mediante FastAPI.

## Base URL local

```text
http://127.0.0.1:8000
```

## Endpoints principales

| Endpoint | Metodo | Descripcion | Seguridad |
| :- | :-: | :- | :- |
| `/api/health` | GET | Verifica estado de la API | Publico |
| `/api/estudiantes` | GET | Lista estudiantes disponibles | Publico |
| `/api/auth/login` | POST | Inicia sesion | Publico |
| `/api/auth/me` | GET | Retorna datos de sesion | Bearer token |
| `/api/auth/logout` | POST | Cierre logico de sesion | Publico |
| `/api/dashboard/perfil` | GET | Dashboard personal | Bearer token |
| `/api/dashboard/global` | GET | Dashboard global | Bearer token |

## Login

Request:

```json
{
  "username": "Nombre del estudiante",
  "password": "epis123"
}
```

Response:

```json
{
  "estudiante": "Nombre del estudiante",
  "display_name": "Nombre del estudiante",
  "username": "Nombre del estudiante",
  "access_token": "token_firmado",
  "token_type": "bearer",
  "is_authenticated": true
}
```

## Uso del token

Las rutas protegidas requieren:

```http
Authorization: Bearer token_firmado
```

## Dashboard personal

Ejemplo:

```text
GET /api/dashboard/perfil?estudiante=Nombre%20del%20estudiante&red_social=LinkedIn
```

Si `red_social` no se envia o se envia como vista general, el backend retorna informacion consolidada.

## Dashboard global

Ejemplo:

```text
GET /api/dashboard/global?red_social=YouTube
```

Retorna alcance por ciclo, interacciones por red y ranking de participacion.
