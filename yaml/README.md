# Método 1: YAML

Manifestos simples: um Deployment, um Service e um Ingress. Corre os comandos a partir da raiz do repo, depois da [preparação](../README.md#preparação).

## Instalar com o ArgoCD

```sh
kubectl apply -f argocd/hero-yaml.yaml
```

Carrega em **Sync** e abre http://yaml.localhost:8080.

## Upgrade de v1 para v2

1. Em `yaml/deployment.yaml`, muda `image: pjfcabral/argocd-hero:v1` para `v2`.
2. Faz commit e push.
3. No ArgoCD, carrega em **Refresh**. A app passa a `OutOfSync`. Vê o **Diff** e carrega em **Sync**.
4. Recarrega a página: o estagiário passou a herói.

Para voltar atrás, faz `git revert` do commit, push e Sync.

## Instalar sem o ArgoCD

Serve para comparar. Apaga este namespace antes de instalares com o ArgoCD, porque o endereço é o mesmo.

```sh
kubectl create namespace manual
kubectl -n manual apply -f yaml/

kubectl delete namespace manual
```
