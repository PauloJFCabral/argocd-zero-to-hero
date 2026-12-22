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
| `sync-waves/` | Exemplo de sync options, waves e hooks com uma base de dados |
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

## Sync waves, hooks e sync options

Uma app precisa de um Postgres com o schema criado antes de arrancar. O exemplo tem duas variantes com os mesmos manifestos:

| Variante | Pasta | Endereço |
|---|---|---|
| Sem waves | `sync-waves/sem-waves` | http://sem-waves.localhost:8080 |
| Com waves | `sync-waves/com-waves` | http://com-waves.localhost:8080 |

O Traefik tem de estar instalado: sem ele, o Ingress não fica `Healthy` e o smoke test não corre.

### 1. O problema: sem waves

```sh
kubectl apply -f argocd/hero-sem-waves.yaml
```

Carrega em **Sync**. O ArgoCD cria tudo ao mesmo tempo e o Job tenta criar o schema com o Postgres ainda a arrancar:

```sh
kubectl -n hero-sem-waves logs job/schema-setup
# connection to server at "postgres" failed: Connection refused
```

A página abre na mesma, mas a base de dados ficou sem tabelas e a Application fica `Degraded`.

### 2. A solução: com waves

```sh
kubectl apply -f argocd/hero-com-waves.yaml
```

Abre `sync-waves/com-waves/kustomization.yaml`: só acrescenta anotações. O ArgoCD passa à wave seguinte quando a anterior está `Healthy`.

| Ordem | O que corre | Anotação |
|---|---|---|
| 1 | Postgres, volume e SQL | nenhuma: wave 0 por omissão |
| 2 | Job `schema-setup`, que cria as tabelas | `sync-wave: "1"` e `hook: Sync` |
| 3 | App, Service e Ingress | `sync-wave: "2"` |
| 4 | Job `smoke-test`, que verifica a tabela e a página | `hook: PostSync` |

Carrega em **Sync**, segue a ordem na UI e vê os Jobs:

```sh
kubectl -n hero-com-waves logs job/schema-setup
kubectl -n hero-com-waves logs job/smoke-test
```

O Job não é `PreSync` porque, na primeira instalação, correria antes de o Postgres existir.

### 3. Experimentar

- **Migração:** acrescenta isto ao `data` do ConfigMap em `sync-waves/sem-waves/schema.yaml`, e depois commit, push e Sync em `hero-com-waves`.

  ```yaml
    002-level.sql: |
      ALTER TABLE students ADD COLUMN IF NOT EXISTS level text NOT NULL DEFAULT 'zero';
  ```

- **Falha:** escreve SQL inválido e muda a app para `v2` no mesmo commit. O sync falha na wave 1 e a página continua em v1.

### Sync options usadas

| Opção | Onde | Efeito |
|---|---|---|
| `CreateNamespace=true` | Application | Cria o namespace |
| `PruneLast=true` | Application com waves | Apaga o que saiu do Git só no fim do sync |
| `ApplyOutOfSyncOnly=true` | Application com waves | Aplica só os recursos que mudaram |
| `Prune=false,Delete=false` | Volume do Postgres | Os dados sobrevivem ao prune e a apagar a Application |

Para apagar tudo, incluindo os volumes protegidos, apaga as Applications e depois corre `kubectl delete namespace hero-sem-waves hero-com-waves`.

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
