# Flux infra

# Bootstrap

```shell
kubectl create ns flux-system

kubectl -n flux-system create secret generic cluster-settings \
  --from-literal=cluster_subdomain=example.com

cat ~/age.agekey |
kubectl create secret generic sops-age \
--namespace=flux-system \
--from-file=age.agekey=/dev/stdin

kubectl apply -f clusters/core/instance.yaml
```
