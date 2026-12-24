# MLOps Evidence

Implemented:
- [x] reproducible training code
- [x] version-pinned dependencies
- [x] evaluation metadata contract
- [x] serialized preprocessing + estimator
- [x] FastAPI inference service
- [x] input validation
- [x] automated tests
- [x] multi-stage Docker build
- [x] CI training and metric gate
- [x] Kubernetes deployment definition

## Run on a local Kubernetes cluster (December 2026)

kind with Kubernetes 1.37, using `k8s-local/` (the manifests in `k8s/` with a locally built image).

- [x] container image builds
- [x] Kubernetes deployment became Ready, 2 of 2 replicas, no restarts
- [x] `/healthz` responded `{"status":"healthy"}`
- [x] `/predict` returned a valid response for a sample record (class `malignant`)
- [x] model metrics reported by the running service: accuracy 0.982, precision 0.986, recall 0.986, F1 0.986 on the 20% test split (114 records)

Not covered: publishing the image to a registry, a cloud LoadBalancer, load or latency testing. The metrics come from a small public teaching dataset and say nothing about clinical use.

Reproduce:

```bash
docker build -t mlops-prediction-platform:local .
kind load docker-image mlops-prediction-platform:local
kubectl apply -k k8s-local
kubectl -n mlops-platform port-forward svc/prediction-api 8080:80
```
