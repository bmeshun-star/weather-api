# Weather API: Manual and AI-Assisted Development

A hands-on Cloud/DevOps learning project that started with a Python weather API and grew to include a second service, containers, automated tests and image builds, and a Kubernetes deployment. It includes a manually developed Weather API, an AI-assisted version, and an Alert Service that consumes weather data.

This was my first project of this kind. I used AI as a development assistant for suggestions, implementation support, and troubleshooting—not as a replacement for understanding the code. I reviewed the implementation and tested the services so I could explain how they work and why they behave as they do.

![Python](https://img.shields.io/badge/Python-3.13%20image%20%2F%203.12%20CI-blue?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-used-009688?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-used-2496ED?logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-used-326CE5?logo=kubernetes&logoColor=white)

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Quick Start](#quick-start)
- [Manual and AI-Assisted Development](#manual-and-ai-assisted-development)
- [Docker and Docker Compose](#docker-and-docker-compose)
- [Testing and CI/CD](#testing-and-cicd)
- [Kubernetes Deployment](#kubernetes-deployment)
- [Challenges and Troubleshooting](#challenges-and-troubleshooting)
- [Screenshots](#screenshots)
- [Learning Outcomes](#learning-outcomes)
- [Future Improvements](#future-improvements)
- [References](#references)

## Project Overview

The project contains two FastAPI services:

- **Weather API** (`app.py`) looks up a city with the Open-Meteo Geocoding API and requests its current temperature and wind speed from the Open-Meteo Forecast API.
- **Alert Service** (`alert_service/app.py`) requests weather data from the Weather API and evaluates the returned temperature and wind speed against configurable thresholds.

The root `app.py` is the manually developed version. The alternative implementation in `ai-version/` is the AI-assisted version, with additional input validation and upstream error handling. The Alert Service lives in `alert_service/`.

The project demonstrates a progression through manual development and AI-assisted development, Docker and Docker Compose, pytest and GitHub Actions, GitHub Container Registry (GHCR), and Kubernetes deployment and service communication.

## Architecture

### Application architecture

```mermaid
flowchart LR
    Client[Client] -->|GET /weather?city=...| Weather[Weather API<br/>FastAPI]
    Client -->|GET /alert?city=...| Alert[Alert Service<br/>FastAPI]
    Weather -->|Geocoding request| OpenMeteoGeo[Open-Meteo Geocoding API]
    Weather -->|Current conditions request| OpenMeteoForecast[Open-Meteo Forecast API]
    Alert -->|GET /weather?city=...| Weather
```

The Weather API obtains a location from Open-Meteo and uses its coordinates to retrieve current weather. The Alert Service calls the Weather API rather than querying Open-Meteo directly.

### Kubernetes architecture

```mermaid
flowchart TB
    GHCR[(GitHub Container Registry)]
    subgraph Cluster[Kubernetes cluster]
        subgraph Namespace["weather-app namespace"]
            WeatherDeployment[Weather Deployment]
            WeatherPod[Weather Pod]
            WeatherService["Weather ClusterIP Service<br/>weather-service:8000"]
            AlertDeployment[Alert Deployment]
            AlertPod[Alert Pod]
            AlertService["Alert ClusterIP Service<br/>alert-service:8001"]
            AlertConfig["Alert ConfigMap<br/>alert-config"]
            WeatherDeployment --> WeatherPod
            AlertDeployment --> AlertPod
            WeatherService --> WeatherPod
            AlertService --> AlertPod
            AlertConfig -. environment variables .-> AlertPod
            AlertPod -->|Internal service discovery| WeatherService
        end
    end
    GHCR -->|weather-api:latest| WeatherPod
    GHCR -->|alert-service:latest| AlertPod
```

Both Services are `ClusterIP` resources, so they provide in-cluster access. The Alert Service uses `http://weather-service:8000/weather`; Kubernetes DNS resolves `weather-service` to the Weather Service inside the same `weather-app` namespace. The Weather Service then routes traffic to a Pod selected by its labels.

## Technology Stack

| Technology | Use in this project |
| --- | --- |
| Python | Application language; Docker images use Python 3.13, and GitHub Actions tests with Python 3.12 |
| FastAPI | HTTP API framework |
| Uvicorn | ASGI server for both applications |
| Requests | Calls to Open-Meteo and between services |
| Open-Meteo | Geocoding and current forecast data |
| Docker | Builds the Weather API and Alert Service images |
| Docker Compose | Runs both services on a shared network |
| pytest | Unit and API integration tests |
| GitHub Actions | Runs tests and builds/pushes container images |
| GHCR | Stores the published container images |
| Kubernetes | Deploys and connects the two services |
| kubectl | Applies manifests and inspects/manages Kubernetes resources |

## Quick Start

### Run both services with Docker Compose

From the repository root:

```bash
docker compose up --build
```

The Compose setup makes the APIs available on the host at:

| Service | URL | Endpoint |
| --- | --- | --- |
| Weather API | `http://localhost:8000` | `/weather?city=London` |
| Alert Service | `http://localhost:8001` | `/alert?city=London` |

Try the endpoints:

```bash
curl "http://localhost:8000/weather?city=London"
curl "http://localhost:8001/alert?city=London"
```

Stop the services with `Ctrl+C`, or run `docker compose down` in another terminal.

### Run the Weather API directly

Install the root application dependencies and start Uvicorn:

```bash
pip install -r requirements.txt
uvicorn app:app --reload
```

The Weather API's generated documentation is available at `http://localhost:8000/docs`. The Alert Service is configured to call the hostname `weather-service`, which is available on the Docker Compose and Kubernetes networks; running the Alert Service outside those networks requires equivalent network configuration.

## Manual and AI-Assisted Development

### Manual Weather API

The manual version is the root `app.py`. It accepts a city, requests geocoding data, retrieves current weather, and returns JSON containing the requested city and the current data.

### AI-assisted Weather API

The AI-assisted implementation is in `ai-version/`. It uses the same `/weather` endpoint and weather fields, and adds:

- Required, trimmed, non-empty city input validation.
- A 10-second timeout for upstream HTTP requests.
- Handling for failed upstream requests and invalid JSON responses.
- A `404` response when geocoding returns no matching location.
- A `502` response when an upstream lookup or forecast request fails.
- The matched country in the response when available.

Run this version from the repository root with its own dependencies:

```bash
pip install -r ai-version/requirements.txt
uvicorn app:app --app-dir ai-version --reload
```

The AI-assisted implementation helped me compare a minimal working API with a version that handles more input and upstream failure cases. AI suggestions still needed review and testing: understanding the request flow and taking responsibility for the final implementation remained my job.

### Manual and AI-assisted comparison

| Feature | Manual root version | AI-assisted version |
| --- | --- | --- |
| Endpoint | `GET /weather` | `GET /weather` |
| Geocoding | Open-Meteo, first result | Open-Meteo, first result |
| Current data | Temperature and wind speed | Temperature and wind speed |
| Input handling | Required `city` parameter | Required, trimmed, non-empty `city` |
| Upstream timeout | Not configured | 10 seconds |
| Upstream errors | Not explicitly converted to API errors | Converted to `502` responses |
| Unknown city | No explicit not-found handling | Returns `404` |
| Response | `city` and `current` | Matched `city`, `country`, and `current` |

This comparison made the trade-offs easier to see: AI assistance can help identify useful validation and error-handling improvements, but the code still needs to be reviewed and verified.

### Alert Service

The Alert Service exposes `GET /alert` with a required city query parameter. It requests `/weather` from `http://weather-service:8000`, then returns the city, alert result, message, temperature, and wind speed.

An alert is `true` when `temperature_2m > ALERT_TEMP_THRESHOLD` or `wind_speed_10m > ALERT_WIND_THRESHOLD`. The defaults are 30 and 40 respectively; the values can be supplied as environment variables. The message is `Weather alert: dangerous conditions` when an alert is raised and `Weather conditions are normal` otherwise.

```mermaid
flowchart LR
    Request[GET /alert?city=London] --> AlertApp[Alert Service]
    AlertApp --> WeatherRequest[GET /weather?city=London]
    WeatherRequest --> WeatherAPI[Weather API]
    WeatherAPI --> Data[Temperature and wind speed]
    Data --> Decision{Temperature > 30<br/>or wind speed > 40?}
    Decision -->|Yes| Warning[Dangerous conditions alert]
    Decision -->|No| Normal[Normal conditions]
```

## Docker and Docker Compose

### Build images

The root `Dockerfile` builds the Weather API image. The Alert Service has its own Dockerfile in `alert_service/`.

```bash
docker build -t weather-api .
docker build -t alert-service ./alert_service
```

Run the services together with Compose:

```bash
docker compose up --build
```

The `docker-compose.yml` file builds both services and publishes ports 8000 and 8001. Docker Compose places them on its default network, where the Alert Service can reach the Weather API using the Compose service name `weather-service`.

Other useful Compose commands:

```bash
docker compose up --build -d
docker compose ps
docker compose down
```

### GitHub Actions and GHCR

There are two workflows under `.github/workflows/`:

- `tests.yml` installs the application and development dependencies, sets up Python 3.12, and runs pytest on pull requests and pushes to `main`.
- `docker.yml` runs on pushes to `main`. It builds the Weather API and Alert Service images, logs in to GHCR using the workflow's `GITHUB_TOKEN`, tags the images, and pushes them to:
  - `ghcr.io/bmeshun-star/weather-api:latest`
  - `ghcr.io/bmeshun-star/alert-service:latest`

As a result, a push to `main` triggers the automated test workflow and the Docker build-and-push workflow independently. There is no dependency between them: the Docker workflow does not wait for the tests to pass before publishing images.

## Testing and CI/CD

The pytest suite is in `tests/` and currently covers:

- Four unit tests for `should_alert()`: normal conditions, temperature above threshold, wind speed above threshold, and values exactly at both thresholds.
- One integration test for the `/alert` endpoint. It uses FastAPI's `TestClient` and mocks the Weather API request, so the test exercises the endpoint and alert decision without depending on live weather data.

Unit tests isolate a piece of logic, such as the threshold decision. The integration test exercises the API endpoint and its interaction with the mocked weather response.

Install test dependencies and run the suite from the repository root:

```bash
pip install -r requirements.txt
pip install -r requirements_dev.txt
python -m pytest
```

The latest local result recorded for this project is **5 passed in 1.26s**. GitHub Actions uses Python 3.12 and runs `pytest --maxfail=1 --disable-warnings -q` for pull requests and pushes to `main`.

![Earlier local pytest run showing four unit tests passing](screenshots/local-test-passing.png)

This screenshot records an earlier four-test run; the current suite also includes the integration test described above.

![GitHub Actions test check for the Alert Service integration-test pull request](screenshots/github-action.png)

## Kubernetes Deployment

The Kubernetes manifests are in [`k8s/`](k8s/):

| Manifest | Resource |
| --- | --- |
| `namespace.yaml` | Creates the `weather-app` namespace |
| `weather-deployment.yaml` | Runs the Weather API Deployment and Pod |
| `weather-service.yaml` | Exposes Weather API Pods on port 8000 using `ClusterIP` |
| `alert-deployment.yaml` | Runs the Alert Service Deployment and Pod |
| `alert-service.yaml` | Exposes Alert Service Pods on port 8001 using `ClusterIP` |
| `alert-configmap.yaml` | Provides the alert threshold environment variables |

The Deployments use `ghcr.io/bmeshun-star/weather-api:latest` and `ghcr.io/bmeshun-star/alert-service:latest`. Each Deployment currently specifies one replica.

### Apply and inspect the deployment

Kubernetes commands require a configured `kubectl` context connected to a cluster. Create the namespace first, then apply the application manifests:

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/
```

Inspect the resources and wait for both Deployments to become available:

```bash
kubectl get all -n weather-app
kubectl get pods -n weather-app
kubectl rollout status deployment/weather-deployment -n weather-app
kubectl rollout status deployment/alert-deployment -n weather-app
kubectl describe deployment alert-deployment -n weather-app
```

The `kubectl get` commands show the namespace resources and Pod readiness. `rollout status` waits for a Deployment to finish updating, and `describe` provides details about its configuration and recent events.

### Configuration, health checks, and resources

`alert-configmap.yaml` creates the `alert-config` ConfigMap with `ALERT_TEMP_THRESHOLD` and `ALERT_WIND_THRESHOLD`, both set to 30 and 40. `alert-deployment.yaml` imports those keys into the Alert Service container as environment variables using `envFrom`.

Both Deployments define HTTP readiness and liveness probes against `/health`. The readiness probes start after 5 seconds and run every 10 seconds; the liveness probes start after 10 seconds and run every 20 seconds. The applications expose that health endpoint.

Each container requests `100m` CPU and `128Mi` memory, with limits of `500m` CPU and `256Mi` memory. These are the resource settings in the manifests, not a claim about production capacity.

### Scaling, updates, and rollback

The committed manifests specify one replica for each Deployment. I practised scaling the Weather Deployment to two replicas:

```bash
kubectl scale deployment/weather-deployment --replicas=2 -n weather-app
```

I then restored it to one replica, matching the committed manifest:

```bash
kubectl scale deployment/weather-deployment --replicas=1 -n weather-app
```

Kubernetes Deployments use rolling updates when the Pod template changes. For example, changing the image reference in the relevant Deployment manifest changes the Pod template; apply that change and check its progress:

```bash
kubectl apply -f k8s/weather-deployment.yaml
kubectl rollout status deployment/weather-deployment -n weather-app
kubectl rollout history deployment/weather-deployment -n weather-app
```

Reapplying an unchanged manifest does not by itself create a new rollout.

To undo the latest rollout:

```bash
kubectl rollout undo deployment/weather-deployment -n weather-app
```

The undo changes the live Deployment to a previous revision; it does not edit the manifest in `k8s/`. Restore the desired image/configuration in the YAML as needed and apply that declarative configuration again.

### End-to-end service check

The Alert Service's in-cluster request to `http://weather-service:8000/weather` uses Kubernetes service discovery. The `kubernetes-e2e-test.png` screenshot shows a temporary curl Pod making a request to `http://alert-service:8001/alert?city=London` within the `weather-app` namespace and receiving an alert response. That request exercises the Alert Service-to-Weather Service path.

An equivalent check, while the cluster is available and the Pods are ready, is:

```bash
kubectl run curl-test \
  --image=curlimages/curl \
  --restart=Never \
  -it --rm \
  -n weather-app \
  -- curl -sS "http://alert-service:8001/alert?city=London"
```

This test requires the deployed images and access from the cluster to the external Open-Meteo API.
The `--rm` option removes the temporary `curl-test` Pod after the command finishes.

## Challenges and Troubleshooting

These were learning and configuration issues encountered while developing and testing the Kubernetes deployment; they were not production incidents.

### Incorrect Kubernetes YAML fields

1. **What happened:** An early manifest contained incorrect Kubernetes YAML field names, including a namespace typo and an incorrect port field.
2. **Why it happened:** Kubernetes resource manifests must use the expected field names and values at the correct level of the resource schema.
3. **How it was resolved:** I corrected the manifest fields and namespace, then applied the manifests and inspected the resources to confirm they were created with the intended names and ports.
4. **What I learned:** Small YAML mistakes can prevent a resource from being accepted or make it differ from the intended configuration. Validating field names and checking the resulting resources are both important.

### `kubectl` without a configured cluster in Codespaces

1. **What happened:** Running `kubectl` in Codespaces returned connection errors for `localhost:8080`.
2. **Why it happened:** No Kubernetes cluster/context was configured for that environment, so `kubectl` had no reachable API server to contact.
3. **How it was resolved:** I used `kubectl` only after connecting it to a Kubernetes cluster with a configured context.
4. **What I learned:** Having the CLI installed is not the same as having a cluster connection. Check the current context and cluster access before applying manifests.

Useful context checks:

```bash
kubectl config current-context
kubectl config get-contexts
```

### Using the wrong namespace

1. **What happened:** Some resource checks or commands did not find the deployed resources when they targeted a different namespace.
2. **Why it happened:** The manifests place the application resources in `weather-app`; a command that omits that namespace may look in the default namespace instead.
3. **How it was resolved:** I used `-n weather-app` when inspecting and managing these resources.
4. **What I learned:** Namespace is part of a namespaced resource's identity. Include it consistently when running `kubectl` commands.

### A Deployment temporarily showed `0/1`

1. **What happened:** A Deployment briefly showed zero of one Pods ready while the container was starting.
2. **Why it happened:** The Pod had not yet become Ready; application startup and readiness checks were still in progress.
3. **How it was resolved:** I waited for startup and checked rollout status and Pod details to see when the readiness check completed.
4. **What I learned:** A short-lived `0/1` during startup is not by itself proof that deployment failed. Readiness status and Pod events help distinguish startup time from a persistent problem.

### Rolling back and restoring the declared configuration

1. **What happened:** After using `kubectl rollout undo`, the live Deployment no longer matched the current manifest.
2. **Why it happened:** A rollout undo changes the Deployment in the cluster to a previous revision; it does not rewrite the YAML file.
3. **How it was resolved:** I restored the desired settings in the manifest and applied it again.
4. **What I learned:** The manifest is the declarative configuration to keep in sync with the intended state. A rollback is useful for the live resource, but the file should also be reviewed and updated.

## Screenshots

### Development and Docker

#### Manual Weather API

![FastAPI documentation for the manual Weather API](screenshots/manual-api.png)

The Swagger UI shows the manually developed Weather API endpoint.

#### Docker image build

![Docker build output for the Weather API](screenshots/docker-build.png)

This shows the Weather API image being built from its Dockerfile.

#### Running container

![Running Weather API Docker container](screenshots/docker-container.png)

This shows the Weather API running in a Docker container.

#### Docker Compose

![Docker Compose building the Weather API and Alert Service](screenshots/compose.png)

This shows the Compose workflow for building and running the two services.

#### AI-assisted Weather API

![AI-assisted Weather API response](screenshots/ai-version.png)

The screenshot shows a response from the AI-assisted implementation.

#### Alert response and service communication

![Alert Service JSON response](screenshots/service-communication-2.png)

This shows an alert response returned by the Alert Service.

![Alert Service communicating with the Weather API](screenshots/service-communication.png)

This demonstrates the Alert Service receiving weather data from the Weather API.

### Kubernetes deployment

#### Deployments and Pods

![Kubernetes Deployments and Pods in the weather-app namespace](screenshots/kubernetes-deployments.png)

Both Deployments and their Pods are shown with one of one replicas ready.

#### Pods and ClusterIP Services

![Kubernetes Pods and ClusterIP Services](screenshots/kubernetes-pods-services.png)

The output shows the running Pods, both ClusterIP Services, and the Deployments in `weather-app`.

#### End-to-end request

![Kubernetes end-to-end Alert Service request](screenshots/kubernetes-e2e-test.png)

A temporary curl Pod calls the Alert Service by its Kubernetes Service name and receives a response.

#### Deployment configuration

![Alert Deployment configuration and health checks](screenshots/kubernetes-configuration.png)

The Deployment details show the Alert Service image, ConfigMap-based environment, health probes, and resource requests and limits.

## Learning Outcomes

This project grew through several connected steps:

```text
Python API
  -> Docker images
  -> Docker Compose services
  -> pytest and GitHub Actions
  -> GHCR image publishing
  -> Kubernetes Deployments, Services, and configuration
```

I progressed from writing a Python API and understanding its external API calls, to packaging the applications in containers and connecting them with Compose. I then added automated tests and GitHub Actions, published images to GHCR, and deployed both services to Kubernetes with internal service discovery.

The work also strengthened my understanding of how to inspect generated code, test behavior, read Kubernetes status and events, and maintain declarative configuration after making changes to live resources. AI helped with learning and development, but understanding, reviewing, and validating the result remained my responsibility.

## Future Improvements

These are possible next steps; they are not features claimed as completed:

- Add more test cases for Weather API success and failure paths.
- Extend the alert logic to consider additional weather conditions; its current temperature and wind thresholds are already configurable through environment variables.
- Improve error handling in the manually developed root Weather API.
- Use versioned image tags alongside `latest` to make image rollouts easier to identify.
- Explore additional Kubernetes monitoring and operational practices.

## References

- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [Uvicorn documentation](https://www.uvicorn.org/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Kubernetes documentation](https://kubernetes.io/docs/)
- [Open-Meteo documentation](https://open-meteo.com/en/docs)
