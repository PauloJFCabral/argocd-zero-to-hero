# Método 3: Kustomize

Uma `base` comum e um overlay por ambiente. Corre os comandos a partir da raiz do repo, depois da [preparação](../README.md#preparação).

## Instalar com o ArgoCD

| Ambiente | Comando | Endereço |
|---|---|---|
| dev | `kubectl apply -f argocd/hero-kustomize-dev.yaml` | http://kustomize-dev.localhost:8080 |
| prod | `kubectl apply -f argocd/hero-kustomize-prod.yaml` | http://kustomize-prod.localhost:8080 |

Carrega em **Sync** em cada Application.

## Upgrade de v1 para v2

1. Em `kustomize/overlays/dev/kustomization.yaml`, muda `newTag: v1` para `v2`.
2. Faz commit e push.
3. No ArgoCD, carrega em **Refresh**. A app passa a `OutOfSync`. Vê o **Diff** e carrega em **Sync**.
4. Recarrega a página: o estagiário passou a herói.
5. O `prod` continua em v1. Para promover a versão, repete em `kustomize/overlays/prod/kustomization.yaml`.

Para voltar atrás, faz `git revert` do commit, push e Sync.

## Instalar sem o ArgoCD

Serve para comparar. Apaga este namespace antes de instalares com o ArgoCD, porque o endereço é o mesmo.

```sh
kubectl create namespace manual
kubectl -n manual apply -k kustomize/overlays/dev

kubectl delete namespace manual
```
