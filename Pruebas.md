# Pruebas

El proyecto incluye pruebas para backend, frontend, API e infraestructura.

## Backend

Comando:

```bash
python -m pytest -q
```

Resultado validado:

```text
50 passed
```

## Frontend

Desde `epis-web`:

```bash
npm test -- --watch=false
npm run build
```

Resultado validado:

```text
2 tests passed
Angular build correcto
```

## API

Flujos validados:

| Flujo | Resultado |
| :- | :- |
| `/api/health` | Responde `ok` |
| Login valido | Retorna token |
| Dashboard con token | Retorna metricas |
| Dashboard sin token | Retorna `401` |
| Red social invalida | Retorna error controlado |

## Terraform

Desde `infra/terraform`:

```bash
terraform init
terraform fmt -check -recursive
terraform validate
```

Resultado:

```text
Success! The configuration is valid.
```

## Infracost

Desde `infra/terraform`:

```bash
infracost breakdown --path . --terraform-var frontend_bucket_name=epis-analytics-dev-frontend-demo
```

Resultado:

```text
OVERALL TOTAL $9.19
```
