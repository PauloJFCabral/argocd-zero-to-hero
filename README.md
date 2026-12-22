# ArgoCD Zero to Hero

App de demonstração do curso. É uma página web com duas versões:

| Versão | Nível | Imagem |
|---|---|---|
| v1 | Zero: o polvo estagiário | `pjfcabral/argocd-hero:v1` |
| v2 | Hero: o polvo super-herói | `pjfcabral/argocd-hero:v2` |

O repo começa todo em **v1**. O upgrade para v2 é um commit que muda uma linha.

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `app/` | Código da página e Dockerfile |
| `yaml/` | Método 1: manifestos simples |
| `helm/argocd-hero/` | Método 2: chart com `values-dev.yaml` e `values-prod.yaml` |
| `kustomize/` | Método 3: `base` e overlays `dev` e `prod` |
| `argocd/` | Uma `Application` por instalação |
| `traefik/` | Values do Ingress controller |

## Preparação

Precisas de um cluster com o ArgoCD instalado no namespace `argocd`, do `kubectl` e do `helm`.

1. Faz fork deste repo, clona-o e aponta as Applications para o teu fork:

   ```sh
   # Linux: usa "sed -i" em vez de "sed -i ''"
   sed -i '' 's#github.com/PauloJFCabral#github.com/O-TEU-USER#' argocd/*.yaml
   git commit -am "Usar o meu fork" && git push
   ```

2. Instala o Traefik:

   ```sh
   helm install traefik oci://ghcr.io/traefik/helm/traefik --version 43.3.1 \
     --namespace traefik --create-namespace --values traefik/values.yaml --wait
   ```

3. Deixa este comando a correr noutro terminal:

   ```sh
   kubectl -n traefik port-forward svc/traefik 8080:80
   ```

## Instalar com o ArgoCD

Aplica só o método da aula. O sync é manual: carrega em **Sync** na UI ou usa o comando `argocd app sync`.

| Método | Comando | Endereço |
|---|---|---|
| YAML | `kubectl apply -f argocd/hero-yaml.yaml` | http://yaml.localhost:8080 |
| Helm dev | `kubectl apply -f argocd/hero-helm-dev.yaml` | http://helm-dev.localhost:8080 |
| Helm prod | `kubectl apply -f argocd/hero-helm-prod.yaml` | http://helm-prod.localhost:8080 |
| Kustomize dev | `kubectl apply -f argocd/hero-kustomize-dev.yaml` | http://kustomize-dev.localhost:8080 |
| Kustomize prod | `kubectl apply -f argocd/hero-kustomize-prod.yaml` | http://kustomize-prod.localhost:8080 |

Se o browser não resolver estes endereços, junta-os ao `/etc/hosts` a apontar para `127.0.0.1`.

## Upgrade de v1 para v2

1. Muda `v1` para `v2` no ficheiro do método:

   | Método | Ficheiro | Linha |
   |---|---|---|
   | YAML | `yaml/deployment.yaml` | `image: ...:v1` |
   | Helm | `helm/argocd-hero/values-dev.yaml` | `tag: v1` |
   | Kustomize | `kustomize/overlays/dev/kustomization.yaml` | `newTag: v1` |

2. Faz commit e push.
3. No ArgoCD, carrega em **Refresh**. A app passa a `OutOfSync`. Vê o **Diff** e carrega em **Sync**.
4. Recarrega a página: o estagiário passou a herói.
5. No Helm e no Kustomize, repete com o ficheiro de `prod` para promover a versão.

Para voltar atrás, faz `git revert` do commit, push e Sync.

## Passo seguinte: sync automático

Numa `Application`, acrescenta `automated` ao `syncPolicy`:

```yaml
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Instalar sem o ArgoCD

Serve para comparar os métodos. Usa um namespace à parte e apaga-o antes de instalares o mesmo método com o ArgoCD, porque os hosts são iguais.

```sh
kubectl create namespace manual

# Escolhe um
kubectl -n manual apply -f yaml/
helm -n manual install argocd-hero helm/argocd-hero -f helm/argocd-hero/values-dev.yaml
kubectl -n manual apply -k kustomize/overlays/dev

kubectl delete namespace manual
```

## Publicar as imagens (só o dono do repo)

As imagens estão no Docker Hub, em `pjfcabral/argocd-hero`. Depois de alterares `app/`, publica-as à mão:

```sh
docker login
docker buildx create --name hero --driver docker-container   # só na primeira vez
for v in v1 v2; do
  docker buildx build --builder hero --platform linux/amd64,linux/arm64 \
    --build-arg VERSION=$v -t pjfcabral/argocd-hero:$v --push app
done
```
