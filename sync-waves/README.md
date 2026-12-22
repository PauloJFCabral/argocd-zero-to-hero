# Sync waves, hooks e sync options

Corre os comandos a partir da raiz do repo, depois da [preparação](../README.md#preparação).

Uma app precisa de um Postgres com o schema criado antes de arrancar. O exemplo tem duas variantes com os mesmos manifestos:

| Variante | Pasta | Endereço |
|---|---|---|
| Sem waves | `sync-waves/sem-waves` | http://sem-waves.localhost:8080 |
| Com waves | `sync-waves/com-waves` | http://com-waves.localhost:8080 |

O Traefik tem de estar instalado: sem ele, o Ingress não fica `Healthy` e o smoke test não corre.

## 1. O problema: sem waves

```sh
kubectl apply -f argocd/hero-sem-waves.yaml
```

Carrega em **Sync**. O ArgoCD cria tudo ao mesmo tempo e o Job tenta criar o schema com o Postgres ainda a arrancar:

```sh
kubectl -n hero-sem-waves logs job/schema-setup
# connection to server at "postgres" failed: Connection refused
```

A página abre na mesma, mas a base de dados ficou sem tabelas e a Application fica `Degraded`.

## 2. A solução: com waves

```sh
kubectl apply -f argocd/hero-com-waves.yaml
```

Abre `sync-waves/com-waves/kustomization.yaml`: reutiliza os manifestos e só acrescenta as anotações, o smoke test e outro endereço. O ArgoCD passa à wave seguinte quando a anterior está `Healthy`.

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

## 3. Experimentar

- **Migração:** acrescenta isto ao `data` do ConfigMap em `sync-waves/sem-waves/schema.yaml`, e depois commit, push e Sync em `hero-com-waves`.

  ```yaml
    002-level.sql: |
      ALTER TABLE students ADD COLUMN IF NOT EXISTS level text NOT NULL DEFAULT 'zero';
  ```

- **Falha:** escreve SQL inválido e muda a app para `v2` no mesmo commit. O sync falha na wave 1 e a página continua em v1.

## Sync options usadas

| Opção | Onde | Efeito |
|---|---|---|
| `CreateNamespace=true` | Application | Cria o namespace |
| `PruneLast=true` | Application com waves | Apaga o que saiu do Git só no fim do sync |
| `ApplyOutOfSyncOnly=true` | Application com waves | Aplica só os recursos que mudaram |
| `Prune=false,Delete=false` | Volume do Postgres | Os dados sobrevivem ao prune e a apagar a Application |

Para apagar tudo, incluindo os volumes protegidos, apaga as Applications e depois corre `kubectl delete namespace hero-sem-waves hero-com-waves`.
