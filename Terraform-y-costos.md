# Terraform y costos

El proyecto incluye infraestructura como codigo en:

```text
infra/terraform
```

## Objetivo

Definir una infraestructura cloud minima para sustentar el analisis de factibilidad y estimar costos antes de un despliegue real.

## Recursos propuestos

| Recurso Terraform | Servicio AWS | Proposito |
| :- | :- | :- |
| `aws_instance.api` | EC2 t3.micro | Ejecutar backend FastAPI |
| `root_block_device` | EBS gp3 20 GB | Almacenamiento del servidor |
| `aws_s3_bucket.frontend` | S3 | Publicar build estatico de Angular |
| `aws_cloudfront_distribution.frontend` | CloudFront | Distribuir frontend con HTTPS y cache |
| `aws_security_group.api` | Security Group | Control de acceso |

## Archivos

| Archivo | Proposito |
| :- | :- |
| `main.tf` | Recursos AWS principales |
| `variables.tf` | Variables configurables |
| `outputs.tf` | Salidas del despliegue |
| `terraform.tfvars.example` | Ejemplo de configuracion |
| `user_data.sh.tftpl` | Configuracion inicial de EC2 |
| `README.md` | Instrucciones de uso |

## Validacion

```bash
terraform init
terraform fmt -recursive
terraform validate
```

Resultado validado:

```text
Terraform v1.14.9
Success! The configuration is valid.
```

## Estimacion de costos

```bash
infracost breakdown --path . --terraform-var frontend_bucket_name=epis-analytics-dev-frontend-demo
```

Resultado validado:

| Recurso | Costo mensual |
| :- | -: |
| EC2 t3.micro Linux | USD 7.59 |
| EBS gp3 20 GB | USD 1.60 |
| S3 Standard | Variable segun uso |
| CloudFront | Variable segun uso |
| **Total base estimado** | **USD 9.19** |

Equivalente referencial:

```text
USD 9.19 x S/ 3.75 = S/ 34.46 mensuales
```

## Nota sobre despliegue

No se debe ejecutar `terraform apply` sin revisar:

- Credenciales AWS.
- Presupuesto disponible.
- Nombre unico del bucket S3.
- Restriccion de SSH a una IP segura.
- Politicas de seguridad.
- Posibles costos reales.
