# Publicar as imagens

Só para o dono do repo. Corre os comandos a partir da raiz do repo.

As imagens estão no Docker Hub, em `pjfcabral/argocd-hero`. Depois de alterares `app/`, publica-as à mão:

```sh
docker login
docker buildx create --name hero --driver docker-container   # só na primeira vez
for v in v1 v2; do
  docker buildx build --builder hero --platform linux/amd64,linux/arm64 \
    --build-arg VERSION=$v -t pjfcabral/argocd-hero:$v --push app
done
```
