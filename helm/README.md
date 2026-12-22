# Método 2: Helm

Um chart com um ficheiro de values por ambiente. Corre os comandos a partir da raiz do repo, depois da [preparação](../README.md#preparação).

## Instalar com o ArgoCD

| Ambiente | Comando | Endereço |
|---|---|---|
| dev | `kubectl apply -f argocd/hero-helm-dev.yaml` | http://helm-dev.localhost:8080 |
| prod | `kubectl apply -f argocd/hero-helm-prod.yaml` | http://helm-prod.localhost:8080 |

Carrega em **Sync** em cada Application.

## Upgrade de v1 para v2

1. Em `helm/argocd-hero/values-dev.yaml`, muda `tag: v1` para `v2`.
2. Faz commit e push.
3. No ArgoCD, carrega em **Refresh**. A app passa a `OutOfSync`. Vê o **Diff** e carrega em **Sync**.
4. Recarrega a página: o estagiário passou a herói.
5. O `prod` continua em v1. Para promover a versão, repete em `helm/argocd-hero/values-prod.yaml`.

Para voltar atrás, faz `git revert` do commit, push e Sync.

## Instalar sem o ArgoCD

Serve para comparar. Apaga este namespace antes de instalares com o ArgoCD, porque o endereço é o mesmo.

```sh
kubectl create namespace manual
helm -n manual install argocd-hero helm/argocd-hero -f helm/argocd-hero/values-dev.yaml

kubectl delete namespace manual
```
