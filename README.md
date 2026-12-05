# Sandbox de IA en GCP con Terraform

Plataforma para que los equipos de una empresa experimenten con IA generativa y aprendizaje automatico en Google Cloud sin poner en riesgo los datos ni el presupuesto. Todo se despliega con Terraform, desde una organizacion vacia hasta el sandbox de cada equipo, y cada cambio pasa por un pull request.

Proyecto del Equipo 4 para el reto "Sandbox de IA en GCP con Terraform".

## Que nos diferencia

| Diferenciador | Que recibe el cliente | Donde vive |
|---|---|---|
| Plantillas por perfil y talla | Un equipo pide un sandbox con siete datos. El perfil (rag, finetuning, modelos-abiertos, ml-clasico, agentes) decide servicios y permisos. La talla (s, m, l) decide presupuesto y cuota de GPU. | `stages/5-sandboxes/profiles.yaml`, `modules/sandbox-factory` |
| Costo por equipo y por experimento | Vistas en BigQuery que reparten la factura por equipo, centro de costos y experimento, y una vista con el gasto que nadie etiqueto. | `modules/cost-guard/views.tf` |
| Cadena de suministro segura | Imagenes y paquetes solo desde repositorios internos, con escaneo de vulnerabilidades y Binary Authorization en el cluster. | `modules/mlops`, `modules/gke-gpu` |

Sobre esa base, la plataforma incluye apagado automatico al agotar el presupuesto, GPU compartida y en Spot que escala a cero, perimetro de VPC Service Controls en dos pasos, llaves administradas por el cliente, lista de modelos permitidos, anonimizacion de datos antes de llegar a los equipos y un pipeline sin llaves.

## Arquitectura

```mermaid
flowchart TB
  subgraph org[Organizacion]
    subgraph boot[bootstrap]
      seed[Proyecto semilla<br/>estado de Terraform<br/>identidad federada]
    end
    subgraph common[common]
      hub[net-hub<br/>Shared VPC, NAT, DNS, VPN]
      sec[security<br/>llaves CMEK, secretos]
      log[logging<br/>auditoria, vistas de costo]
    end
    subgraph ai[ai-sandbox · perimetro VPC Service Controls]
      plat[ai-platform<br/>GKE con GPU, Vertex AI<br/>Artifact Registry, Model Armor<br/>apagado por presupuesto]
      data[ai-data<br/>raw → DLP → curated]
      s1[sandbox analitica]
      s2[sandbox vision]
      sn[sandbox ...]
    end
  end
  onprem[Centro de datos] <-- HA VPN --> hub
  gh[GitHub Actions] -- sin llaves --> seed
  hub --- plat
  hub --- s1
  hub --- s2
  data -- solo curated --> s1
  data -- solo curated --> s2
  plat -- imagenes y paquetes --> s1
  plat -- imagenes y paquetes --> s2
```

## Estructura

```
stages/            Seis etapas que se aplican en orden
  0-bootstrap      Proyecto semilla, estado, cuentas por etapa, identidad federada
  1-org            Carpetas, proyectos comunes, politicas de organizacion, auditoria
  2-security       Llaves CMEK, secretos, perimetro de VPC Service Controls
  3-networks       Shared VPC, NAT, DNS privado, firewall, VPN, pruebas de conectividad
  4-ai-platform    Datos, GPU, Vertex AI, guardrails, cadena de suministro, costos
  5-sandboxes      Un sandbox por archivo en teams/, segun el catalogo profiles.yaml
modules/           Modulos reutilizables, uno por capacidad
functions/         Funcion de apagado por presupuesto
policies/          Reglas en Rego para solicitudes de sandbox y planes de Terraform
tests/             Pruebas del perimetro, de red y de la funcion
scripts/           Vencimientos y conversion del formulario de solicitud
docs/              Guia para equipos, runbooks y decisiones de diseno
```

Cada etapa lee las salidas de las anteriores desde el estado remoto y usa su propia cuenta de servicio con los permisos minimos para lo que crea.

## Como pide un sandbox un equipo

Un archivo en `stages/5-sandboxes/teams/`:

```yaml
name: vision
owner_group: gcp-vision@example.com
cost_center: cc-2210
expires: "2027-02-28"
profile: finetuning
size: m
subnet_index: 1
```

Tambien se puede pedir con el formulario "Solicitud de sandbox" en Issues, que genera el archivo y abre el pull request. Las reglas de `policies/sandbox` revisan la solicitud antes de cualquier plan: el responsable debe ser un grupo, la vigencia no puede superar 180 dias, el presupuesto tiene tope y la GPU H100 exige una aprobacion. Al aprobar el pull request, el pipeline crea el proyecto con su subred, su presupuesto, sus permisos y sus etiquetas.

Detalle en [docs/guia-equipos.md](docs/guia-equipos.md).

## Despliegue

Requisitos: una organizacion de Google Cloud, una cuenta de facturacion, Terraform 1.9 o posterior y una persona con permisos de administrador de la organizacion para el primer paso.

1. Aplicar `stages/0-bootstrap` a mano, una sola vez:

   ```bash
   cd stages/0-bootstrap
   terraform init
   terraform apply -var org_id=... -var billing_account=... -var prefix=acme -var github_repo=AckerSaldana/SandboxTerraform
   ```

   Despues, mover su estado al bucket que acaba de crear: quitar el comentario del bloque `backend "gcs"` en `versions.tf` y ejecutar `terraform init -migrate-state -backend-config="bucket=<tfstate_bucket>" -backend-config="prefix=0-bootstrap"`.

2. Registrar en GitHub (Settings, Secrets and variables, Actions, Variables) las salidas del paso anterior:

   | Variable | Valor |
   |---|---|
   | `WIF_PROVIDER` | salida `wif_provider` |
   | `TFSTATE_BUCKET` | salida `tfstate_bucket` |
   | `TF_SA_ORG`, `TF_SA_SECURITY`, `TF_SA_NETWORKS`, `TF_SA_AI_PLATFORM`, `TF_SA_SANDBOXES` | salida `stage_service_accounts` |
   | `ORG_ID`, `BILLING_ACCOUNT`, `PREFIX` | los mismos del paso 1 |
   | `PLATFORM_GROUP`, `DATA_OWNERS_GROUP` | grupos de Google de plataforma y de duenos de datos |

3. Ejecutar el flujo `terraform` sobre `main`. Aplica las etapas 1 a 5 en orden.

4. Tareas manuales que Terraform no cubre:
   * Cargar el secreto compartido de la VPN en Secret Manager (`vpn-shared-secret`).
   * Activar la exportacion detallada de facturacion a BigQuery y escribir la tabla en `stages/4-ai-platform/config.auto.tfvars`.
   * Generar y versionar los archivos `.terraform.lock.hcl` con `terraform init` en cada etapa.
   * Proteger la rama `main` y exigir la revision de los responsables de `CODEOWNERS`.

5. Pasar los interruptores de prueba a obligatorio cuando los registros lo permitan: `perimeter_enforced`, `binauthz_enforced` y `cost_guard_dry_run`. Procedimiento en [docs/runbooks.md](docs/runbooks.md).

Mientras `WIF_PROVIDER` no exista, el pipeline solo ejecuta los controles de calidad.

## Calidad

Cada pull request ejecuta:

| Control | Herramienta |
|---|---|
| Formato y validacion de las seis etapas | `terraform fmt`, `terraform validate` |
| Pruebas de la fabrica de sandboxes con proveedores simulados | `terraform test` |
| Buenas practicas de Terraform | tflint |
| Reglas de solicitudes y sus pruebas | conftest |
| Reglas sobre el plan: sin acceso publico, sin roles basicos, sin llaves, CMEK, etiquetas | conftest |
| Pruebas de la funcion de apagado | unittest |
| Analisis estatico de seguridad (informativo) | checkov |

Despues del despliegue: `tests/perimetro.sh` y `tests/red.sh`. Cada semana el pipeline compara el codigo con lo desplegado y cada dia revisa los sandboxes por vencer.

## Estado

Las cinco etapas se desplegaron y quedaron en verde el 2 de diciembre de 2026, en una organizacion de prueba con credito gratuito y el prefijo `eq4`. Se crearon ocho proyectos: seed, net-hub, security, logging, ai-platform, ai-data y los sandboxes analitica y vision.

### Que quedo encendido y que quedo disenado

Lo disenado esta en el codigo y se enciende cambiando una variable. Quedo apagado porque la cuenta de prueba no da la cuota o el servicio necesario.

| Pieza | Variable | Valor actual | Para encenderla |
|---|---|---|---|
| Perimetro de VPC Service Controls | `perimeter_enforced` | `false`, solo registra | Revisar el dataset de violaciones y pasar a `true` |
| Binary Authorization | `binauthz_enforced` | `false`, solo registra | Pasar a `true` cuando las imagenes vengan del repositorio interno |
| Apagado por presupuesto | `cost_guard_dry_run` | `true`, solo avisa | Pasar a `false` despues de revisar los registros |
| Cluster de GKE con GPU | `enable_gke` | `false` | Requiere cuota de GPU y corregir el firewall (ver pendientes) |
| Endpoint privado de Vertex AI | `enable_private_endpoint` | `false` | Requiere cuota de endpoints con CMEK |
| Acceso temporal de administrador | `enable_pam` | `false` | Requiere Privileged Access Manager activo en la organizacion |
| HA VPN hacia la red de la empresa | `enable_hybrid` | `false` | Cargar antes el secreto `vpn-shared-secret` |
| Vector Search administrado | `enable_vector_search` | `false` | Tiene costo fijo por nodo |
| Vistas de costo por equipo | `billing_export_table` | sin valor | Activar la exportacion detallada de facturacion |
| Cuota de GPU por sandbox | `enforce_gpu_quota` | `false` | Confirmar los nombres en `gpu_quota_metrics` |

### Pruebas en vivo

Doce pruebas dieron el resultado esperado. De gobierno: compartir con una cuenta externa, crear la llave de una cuenta de servicio, crear un bucket fuera de la region permitida y usar una subred sin permiso fueron rechazados; como cuenta de servicio de un equipo se pudo leer la zona curated, no la zona raw, y no se pudo ver al otro equipo. De IA: un modelo de la lista respondio, uno fuera de la lista fue bloqueado, un RAG minimo cito la politica correcta, Model Armor detecto una inyeccion y un numero de tarjeta de prueba, y los prompts quedaron en los registros de auditoria.

Las pruebas se hicieron como administrador y como cuenta de servicio de un equipo. No se hicieron como persona del equipo ni desde dentro de la red privada. Tampoco se verifico en vivo la politica de maquinas sin IP externa ni el modelo `gemini-3.8-flash`. Todos los datos fueron ficticios.

### Permisos y ajustes que el despliegue real necesito

El codigo no cubre todavia estos pasos. Se hicieron a mano durante el primer despliegue y hay que repetirlos, o pasarlos a Terraform, en una organizacion nueva.

| Etapa | Error que aparece | Que se hizo |
|---|---|---|
| 4 y 5 | `enableXpnResource` denegado al asociar proyectos a la Shared VPC | `roles/compute.xpnAdmin` a las cuentas de las etapas 4 y 5 en la organizacion. El rol en la carpeta no basto |
| 4 y 5 | `serviceusage.services.use` denegado | `roles/serviceusage.serviceUsageConsumer` a las cuentas de las etapas 4 y 5. En la etapa 5 se otorgo en la organizacion |
| 4 | BigQuery no puede usar su llave | Permiso de cifrado y descifrado para el agente de servicio de BigQuery sobre la llave `bigquery` |
| 4 | La restriccion de dominios rechaza un enlace de IAM | Excepcion de `iam.allowedPolicyMemberDomains` solo en el proyecto ai-platform |
| 4 | Falla la construccion de la funcion de apagado | `roles/cloudbuild.builds.builder` a la cuenta de servicio predeterminada de Compute del proyecto ai-platform |
| 5 | Workbench no puede usar la llave ni la subred | Uso de la llave para los agentes de servicio del sandbox, las API de Notebooks y Compute activas en el proyecto del sandbox y `roles/compute.networkUser` en net-hub para esos agentes |
| 5 | Terraform quiere recrear el notebook en cada corrida | `ignore_changes` sobre los metadatos de la instancia, ya incluido en `modules/workbench` |

### Limites de una cuenta de prueba

* Cada cuenta de facturacion gratuita admite tres proyectos. La plataforma usa ocho, asi que se repartieron a mano entre tres cuentas. El pipeline recibe una sola en `BILLING_ACCOUNT`; con una cuenta de pago no hace falta repartir.
* Los presupuestos no fijan moneda y toman la de la cuenta de facturacion. En una cuenta que no este en dolares, los montos de `profiles.yaml` se leen en esa moneda.
* Los discos del cluster se dejaron en `pd-standard` de 50 GB por la cuota de SSD.

### Pendientes conocidos

* Con `enable_gke = true` los nodos no se registran, porque el firewall no permite el rango del plano de control (`172.16.0.0/28`). Falta agregar esa regla antes de encender el cluster.
* El registro de prompts en BigQuery depende del endpoint privado. Hoy los prompts quedan solo en los registros de auditoria.
* Faltan los archivos `.terraform.lock.hcl` de cada etapa.
* Confirmar la disponibilidad de GPU con inicio flexible en la region elegida.

## Equipo

Equipo 4 del curso Implementacion de Redes de Area Amplia y Servicios Distribuidos, Tecnologico de Monterrey, campus Monterrey. Socio formador: Banorte.

El trabajo se hizo en conjunto desde una sola cuenta, por eso los commits de la carga inicial llevan a los cinco integrantes como coautores.

| Integrante | GitHub |
|---|---|
| Acker Saldana | [AckerSaldana](https://github.com/AckerSaldana) |
| Jorge Garcia | [jorge5278](https://github.com/jorge5278) |
| Aldo Lopez | [leoruizzz](https://github.com/leoruizzz) |
| Francisco Vaquera | [FranciscoVaqueraSaavedra](https://github.com/FranciscoVaqueraSaavedra) |
| Tadeo Willis | [tadeowillis](https://github.com/tadeowillis) |

## Documentacion

* [Guia para equipos](docs/guia-equipos.md)
* [Runbooks](docs/runbooks.md)
* [Decisiones de diseno](docs/decisiones.md)
