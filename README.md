# Demo DevOps Python

API de usuarios dockerizada, publicada con un pipeline de CI/CD y desplegada en Kubernetes.

Este repositorio corresponde a la prueba técnica de DevOps. La aplicación base es la demo de Python/Django. Sobre esa base se agregaron contenedor, manifiestos de Kubernetes, pipeline y documentación.

- Repositorio: https://github.com/wilo96/devsu-devops-python
- Pipeline: https://github.com/wilo96/devsu-devops-python/actions
- Imagen: `ghcr.io/wilo96/devsu-devops-python:1.0.0`
- Acceso local de la app: http://users.local/api/users/

El despliegue de esta prueba se hizo en un clúster local de Docker Desktop. Por eso no hay una URL pública en internet.

## Qué se entrega

| Requisito | Resolución |
|---|---|
| Dockerizar la aplicación | `Dockerfile`, `.dockerignore` y `entrypoint.sh` |
| Variables de entorno, puerto, usuario no root y health check | Imagen y endpoint `/api/health/` |
| Pipeline como código | GitHub Actions en `.github/workflows/ci-cd.yml` |
| Build, tests, análisis estático y cobertura | Job `test` |
| Construcción y publicación de imagen | Job `build-and-push` hacia GHCR |
| Escaneo de vulnerabilidades | Trivy, paso opcional incluido |
| Kubernetes con 2 réplicas y HPA | Deployment + HorizontalPodAutoscaler |
| ConfigMap, Secret e Ingress | Manifiestos en `k8s/` |
| Deploy en el pipeline | Job `deploy`, preparado para un clúster con `KUBE_CONFIG` |
| Documentación | README |

## Arquitectura

```mermaid
flowchart LR
    Dev[Push a main] --> GH[GitHub Actions]
    GH --> Test[Tests / Flake8 / Bandit / Coverage]
    Test --> Build[Docker build]
    Build --> Trivy[Trivy scan]
    Trivy --> GHCR[GHCR]
    GHCR --> K8s[Kubernetes Docker Desktop]
    User[Navegador o curl] --> Ingress[Ingress users.local]
    Ingress --> Svc[Service ClusterIP]
    Svc --> Pod1[Pod 1 Gunicorn]
    Svc --> Pod2[Pod 2 Gunicorn]
    HPA[HPA 2 a 5 réplicas] --> K8s
```

Flujo de una petición:

```mermaid
sequenceDiagram
    participant Cliente
    participant Ingress
    participant Service
    participant Pod
    Cliente->>Ingress: GET http://users.local/api/users/
    Ingress->>Service: reenvía al puerto 80
    Service->>Pod: reparte a una réplica en el puerto 8000
    Pod-->>Cliente: JSON de usuarios
```

## Estructura del repositorio

```text
.
├── api/                         # App Django de usuarios
├── demo/                        # Configuración del proyecto
├── k8s/                         # Manifiestos de Kubernetes
│   ├── 00-namespace.yaml        # Nombre en orden alfabético
│   ├── configmap.yaml
│   ├── secret.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── hpa.yaml
├── .github/workflows/ci-cd.yml  # Pipeline
├── Dockerfile
├── entrypoint.sh
├── requirements.txt
├── requirements-dev.txt
└── README.md
```

## Requisitos

- Docker Desktop con Kubernetes habilitado
- `kubectl`
- Python 3.11
- Git

En Docker Desktop: Settings > Kubernetes > Enable Kubernetes.

## Ejecutar la aplicación en local

```bash
git clone https://github.com/wilo96/devsu-devops-python.git
cd devsu-devops-python

python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Crear un archivo `.env` en la raíz. Este archivo no se sube al repositorio.

```text
DJANGO_SECRET_KEY=poner-clave-nueva
DATABASE_NAME=db.sqlite3
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
```

```bash
python manage.py migrate
python manage.py test
python manage.py runserver 8000
```

La API queda en http://localhost:8000/api/users/

## Construir y probar la imagen

```bash
docker build -t devsu-devops-python:local .

docker run --rm -d \
  --name devsu-python \
  -p 8000:8000 \
  -e DJANGO_SECRET_KEY='django-insecure-local-docker-key' \
  -e DEBUG=True \
  -e ALLOWED_HOSTS='*' \
  devsu-devops-python:local
```

Comprobar:

```bash
docker ps
curl http://127.0.0.1:8000/api/health/
curl http://127.0.0.1:8000/api/users/
```

Detener el contenedor:

```bash
docker stop devsu-python
```

### Decisiones de la imagen

- Base `python:3.11-slim` para reducir tamaño.
- Dependencias instaladas antes de copiar el código, para aprovechar la caché de Docker.
- Proceso con usuario `appuser`, sin root.
- `entrypoint.sh` ejecuta migraciones y luego Gunicorn.
- Gunicorn escucha en `0.0.0.0:8000`, necesario dentro del contenedor y de Kubernetes.
- `HEALTHCHECK` consulta `/api/health/`.
- El `SECRET_KEY` no queda escrito en la imagen. Se inyecta en tiempo de ejecución.

## Desplegar en Kubernetes

### 1. Componentes del clúster

Ingress NGINX:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.11.3/deploy/static/provider/cloud/deploy.yaml

kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

Metrics Server, necesario para el HPA:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

En Docker Desktop el parche de TLS suele ser necesario para que `kubectl top nodes` responda.

### 2. Aplicar los manifiestos

```bash
kubectl apply -f k8s/
kubectl get all -n devsu
kubectl get hpa,ingress -n devsu
```

Los pods deben quedar `1/1 Running`.

### 3. Resolver el host local

```bash
sudo sh -c 'grep -q "users.local" /etc/hosts || echo "127.0.0.1 users.local" >> /etc/hosts'
```

### 4. Validar

```bash
curl http://users.local/api/health/
curl http://users.local/api/users/
curl -X POST http://users.local/api/users/ \
  -H "Content-Type: application/json" \
  -d '{"dni":"0911122233","name":"KubeUser"}'
```

### Recursos usados

| Recurso | Función |
|---|---|
| Namespace `devsu` | Aísla la aplicación |
| ConfigMap | `DEBUG`, `ALLOWED_HOSTS`, `DATABASE_NAME`, `PORT` |
| Secret | `DJANGO_SECRET_KEY` |
| Deployment | 2 réplicas, probes, requests y limits |
| Service ClusterIP | Expone los pods dentro del clúster |
| Ingress | Publica la app en `users.local` |
| HPA | Mínimo 2 réplicas, máximo 5, objetivo de CPU 70% |

Las probes de liveness y readiness consultan `/api/health/` y envían el header `Host: localhost`. Django rechaza hosts que no están en `ALLOWED_HOSTS`; sin ese header la probe recibe HTTP 400 y el pod no queda Ready.

## Pipeline

El workflow está en `.github/workflows/ci-cd.yml` y se ejecuta en cada push o pull request a `main`.

```mermaid
flowchart TD
    A[Push a main] --> B[Job test]
    B --> C[Job build-and-push]
    C --> D[Job deploy]
    B --> B1[Flake8]
    B --> B2[Bandit]
    B --> B3[Tests y coverage]
    C --> C1[Docker build]
    C --> C2[Trivy]
    C --> C3[Push a GHCR]
    D --> D1{Existe KUBE_CONFIG?}
    D1 -->|No| D2[Deja registro de deploy local]
    D1 -->|Sí| D3[kubectl apply y rollout]
```

Jobs:

1. `test`: instala dependencias, corre Flake8, Bandit, tests unitarios y cobertura.
2. `build-and-push`: construye la imagen, la escanea con Trivy y la publica en GHCR con el tag del commit y `latest`.
3. `deploy`: si existe el secret `KUBE_CONFIG`, aplica los manifiestos. Si no existe, deja constancia de que el clúster de esta prueba es local.

Resultado público del pipeline:

https://github.com/wilo96/devsu-devops-python/actions

Para ver cobertura, análisis y publicación de la imagen, abrir la última ejecución en verde.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/health/` | Estado de la aplicación |
| GET | `/api/users/` | Lista usuarios |
| GET | `/api/users/<id>/` | Obtiene un usuario |
| POST | `/api/users/` | Crea un usuario |

Crear usuario:

```json
{
  "dni": "0911122233",
  "name": "KubeUser"
}
```

Health check:

```json
{
  "status": "ok"
}
```

## Limitaciones de esta demo

Estas limitaciones se dejan explícitas para la revisión:

1. **SQLite**  
   La aplicación usa un archivo local. Con 2 réplicas, cada pod tiene su propia base. Un usuario creado en un pod puede no aparecer si la siguiente petición cae en el otro. Para producción corresponde una base compartida, por ejemplo PostgreSQL.

2. **Clúster local**  
   La app se valida en Docker Desktop. No hay DNS público ni certificado TLS, porque el entorno no está expuesto a internet.

3. **Deploy automático**  
   GitHub Actions no puede entrar al clúster de la máquina local. El job de deploy queda listo para un clúster remoto si se configura `KUBE_CONFIG`. En esta prueba el despliegue se realiza con `kubectl apply -f k8s/`.

4. **Secret de demostración**  
   El `secret.yaml` contiene una clave de prueba codificada en Base64. Base64 no cifra. En un entorno real el secreto no debería vivir en el repositorio.

## Qué agregaría para producción

- PostgreSQL como base compartida, con backups.
- Imagen fijada por digest o por tag inmutable del commit, no solo `latest`.
- Secretos en un gestor externo, no en Git.
- TLS con cert-manager y un DNS real.
- NetworkPolicy para limitar tráfico entre pods.
- PodDisruptionBudget para no bajar de 2 réplicas en un mantenimiento.
- Resource quotas y un namespace por ambiente: dev, staging y prod.
- Observabilidad: logs centralizados, métricas y alertas.
- El HPA ya escala por CPU; en producción se puede sumar memoria o métricas de aplicación.

## Comandos útiles

```bash
kubectl get pods -n devsu
kubectl logs -n devsu deploy/devsu-python
kubectl describe hpa devsu-python -n devsu
kubectl get ingress -n devsu
docker pull ghcr.io/wilo96/devsu-devops-python:1.0.0
```

## Autor

Wilson Calle  
Prueba técnica DevOps
