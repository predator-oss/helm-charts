# Predator Helm Charts

Helm charts for [Predator](https://github.com/predator-oss/predator), the
distributed API performance testing platform.

## Install

```bash
helm repo add predator-oss https://predator-oss.github.io/helm-charts
helm repo update
helm install predator predator-oss/predator
```

The chart runs Predator with the container images from
`ghcr.io/predator-oss/predator` and launches load-generating runners from
`ghcr.io/predator-oss/predator-runner`.

Every chart release is validated with `helm lint` and
[kubeconform](https://github.com/yannh/kubeconform) against Kubernetes 1.35
schemas in CI.

See [charts/predator/values.yaml](charts/predator/values.yaml) for all
configuration options.
