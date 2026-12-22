# ArgoCD Zero to Hero

App de demonstração do curso. É uma página web com duas versões:

| Versão | Nível | Imagem |
|---|---|---|
| v1 | Zero: o polvo estagiário | `pjfcabral/argocd-hero:v1` |
| v2 | Hero: o polvo super-herói | `pjfcabral/argocd-hero:v2` |

O repo começa todo em **v1**. O upgrade para v2 é um commit que muda uma linha.

## Exemplos

Cada pasta tem as suas instruções. Faz primeiro a preparação.

| Exemplo | O que mostra |
|---|---|
| [1. YAML](yaml/README.md) | Manifestos simples e o primeiro upgrade |
| [2. Helm](helm/README.md) | Chart com values para `dev` e `prod` |
| [3. Kustomize](kustomize/README.md) | Base com overlays para `dev` e `prod` |
| [4. Sync waves](sync-waves/README.md) | Schema de base de dados com waves, hooks e sync options |

Outras pastas: `argocd/` tem as Applications, `traefik/` os values do Ingress controller e [`app/`](app/README.md) o código da página.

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

Se o browser não resolver os endereços `*.localhost`, junta-os ao `/etc/hosts` a apontar para `127.0.0.1`.

## Passo seguinte: sync automático

Numa `Application`, acrescenta `automated` ao `syncPolicy`:

```yaml
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## Resolução de problemas

### `argocd-applicationset-controller` em `CrashLoopBackOff`

Falta o CRD `ApplicationSet`. É demasiado grande para o `kubectl apply` normal e só entra com `--server-side`. Usa a versão do teu ArgoCD:

```sh
kubectl apply --server-side \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/v3.6.7/manifests/crds/applicationset-crd.yaml
kubectl -n argocd rollout restart deploy/argocd-applicationset-controller
```

### Erros `i/o timeout` no ArgoCD (kind)

A Application fica em `Unknown`, ou não se apaga, com erros como `lookup argocd-repo-server ... i/o timeout`. O `kindnet`, a rede do kind, pode estar sem memória. Aumenta os limites:

```sh
kubectl -n kube-system set resources ds/kindnet \
  --requests=cpu=100m,memory=50Mi --limits=cpu=500m,memory=200Mi
```

Repete o comando sempre que recriares o cluster.
