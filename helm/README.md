# Helm releases

| Release | Namespace | Chart | Versão |
|---|---|---|---|
| kube-prometheus-stack | monitoring | prometheus-community/kube-prometheus-stack | 96.5.0 |
| loki | monitoring | grafana/loki | 7.7.0 |
| alloy | monitoring | grafana/alloy | 1.17.0 |

Repositórios:

```bash
sudo helm repo add prometheus-community https://prometheus-community.github.io/helm-charts --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm repo add grafana https://grafana.github.io/helm-charts --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm repo update --kubeconfig /etc/rancher/k3s/k3s.yaml
```

Instalar/atualizar (o mesmo comando serve para os dois casos):

```bash
sudo helm upgrade --install <release> <chart> --version <versão> -n monitoring \
  -f helm/<release>/values.yaml --kubeconfig /etc/rancher/k3s/k3s.yaml
```

Ao subir a versão do kube-prometheus-stack, atualize os CRDs antes do `helm upgrade`. O Helm só instala a pasta
`crds/` quando os CRDs não existem e nunca os atualiza:

```bash
sudo helm pull prometheus-community/kube-prometheus-stack --version <versão> --untar --untardir /tmp/kps
sudo k3s kubectl apply --server-side --force-conflicts -f /tmp/kps/kube-prometheus-stack/charts/crds/crds/
sudo rm -rf /tmp/kps
```

Pré-requisitos fora do Git:

- `manifests/monitoring/namespace.yaml` aplicado antes dos charts.
- Secret `grafana-admin` (chaves `admin-user` e `admin-password`) no namespace `monitoring`.
