# enowshop-infra

Infrastructure files (Kubernetes manifests and a small compose file) for the e-nowshop e-commerce study project. See the system overview in [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user).

Status: academic/study project, not production.

## Contents

```
ingress/ingress-resource.yaml   nginx ingress with cert-manager (Let's Encrypt) for api.e-nowshop.com.br
certs/clusterissuer.yaml        cert-manager ClusterIssuer
db/                             PostgreSQL services
keyclock/                       Keycloak StatefulSet and services, PostgreSQL for Keycloak (secrets, storage)
mongodb/                        MongoDB deployment, Helm values, and a MongoDB UI
kafka/, kafka-zookeeper-service.yaml   Kafka and Zookeeper (plain manifests and a Strimzi variant)
kube/components.yaml            metrics-server components
prometheus-values.yaml          Helm values for Prometheus
docker-compose.yaml             local PostgreSQL plus a migrations container (built from a separate project)
```

## Routing

The ingress maps paths on one host to the services, stripping the prefix:

- `/user` to the user API, `/invetory` to the inventory API, `/admin` to the administrative API, `/order` to the order API, `/metrics` to the metrics API, `/postgres` to PostgreSQL.

## How to run

Apply the manifests you need with `kubectl apply -f <file>`; the MongoDB and Prometheus parts are intended for Helm (see the values files). The compose file expects a local checkout of `e-nowshop-migrations` for the `migrations` service. See the files for details; nothing here has been packaged into a single install script.

## Related repositories

- [e-nowshop-api-user](https://github.com/GustavoSwDaniel/e-nowshop-api-user) (overview)
- [e-nowshop-api-order](https://github.com/GustavoSwDaniel/e-nowshop-api-order)
- [e-nowshop-api-invetory](https://github.com/GustavoSwDaniel/e-nowshop-api-invetory)
- [e-nowshop-api-administrative](https://github.com/GustavoSwDaniel/e-nowshop-api-administrative)
- [e-nowshop-api-metrics](https://github.com/GustavoSwDaniel/e-nowshop-api-metrics)
- [e-nowshop-models](https://github.com/GustavoSwDaniel/e-nowshop-models), [e-nowshop-payment](https://github.com/GustavoSwDaniel/e-nowshop-payment)
- [e-nowshop-tasks](https://github.com/GustavoSwDaniel/e-nowshop-tasks), [e-nowshop-worker](https://github.com/GustavoSwDaniel/e-nowshop-worker)
- [e-nowshop-frontend](https://github.com/GustavoSwDaniel/e-nowshop-frontend)

Original list (Portuguese): "Projeto E-commerce" with links to the repositories above and the Kubernetes files kept in each service's `cid/` folder.

## Limitations

- Study setup: single replicas, development-style secrets and values committed in some manifests, no automated deployment from this repository.
- The Kubernetes manifests of the services themselves are in each service's `cid/` folder, not here.
