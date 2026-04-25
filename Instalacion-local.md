# Instalacion local

Esta pagina describe como ejecutar EPIS Analytics en ambiente local.

## Requisitos

| Herramienta | Uso |
| :- | :- |
| Python | Backend FastAPI |
| pip | Instalacion de dependencias Python |
| Node.js | Frontend Angular |
| npm | Dependencias frontend |
| Git | Control de versiones |
| Terraform | Validacion de infraestructura |
| Infracost | Analisis de costos cloud |

## Backend

Desde la raiz del proyecto:

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
python -m pytest -q
python -m uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
```

URL local del backend:

```text
http://127.0.0.1:8000
```

Endpoint de salud:

```text
http://127.0.0.1:8000/api/health
```

## Frontend

Desde la carpeta `epis-web`:

```bash
cd epis-web
npm install
npm test -- --watch=false
npm run build
npm start
```

URL local del frontend:

```text
http://127.0.0.1:4200/login
```

## Usuario demo

El sistema crea usuarios demo a partir de la lista de estudiantes.

```text
Usuario: nombre del estudiante seleccionado
Contrasena: epis123
```

## Validacion Terraform

Desde `infra/terraform`:

```bash
terraform init
terraform fmt -recursive
terraform validate
```

## Analisis de costos

Desde `infra/terraform`:

```bash
infracost breakdown --path . --terraform-var frontend_bucket_name=epis-analytics-dev-frontend-demo
```
