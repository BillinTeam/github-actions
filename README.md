# ⚙️ github-actions

Composite actions reutilizables (`action.yaml`) para los workflows de GitHub de Billin.

Cada carpeta del raíz es una action. En otros repos se referencian así:

```yaml
- uses: BillinTeam/github-actions/<nombre-de-la-carpeta>@v2.32
  with:
    # inputs de esa action
```

> 💡 En producción usa siempre un tag `@v2.N`. El SHA del commit sirve solo para probar un cambio antes de publicar el tag.

---

## 🏷️ Versionado

Todas las actions comparten **el mismo número de versión**. Un tag `v2.N` apunta a un commit de `main` y fija el estado de **todas** las actions en ese momento.

| Concepto | Detalle |
|----------|---------|
| 📌 Tag actual | `v2.32` |
| ⏭️ Próximo tag | `v2.33` |
| 📦 Helm | **4.0.4** en `delivery-k8s` y `helm-push` |
| 📄 helmfile | **v1.8.3** (compatible con Helm 4) |
| 🔐 sops | **v3.6.1** — en `delivery-k8s` queda en `/usr/local/bin` |
| 📚 Chart Museum | plugin **v0.11.1** (`helm cm-push`) |
| 🔑 helm-secrets | **jkroepke/helm-secrets 4.7.10** (3 plugins) |
| ✍️ Referencia YAML | `@v2.32` (con prefijo `v`) |

Al subir de versión en un repo consumidor (tortilla, gofre, gofrera…), alinea **todas** las referencias `BillinTeam/github-actions/*` al mismo tag, salvo que haya un motivo documentado para quedarse en uno anterior.

Si el workflow ejecuta `azure/setup-helm` **antes** de llamar a `delivery-k8s` o `helm-push`, usa también Helm **4.0.4**.

---

## 🗺️ Flujo habitual

Así encajan las actions en un ciclo de feature / hotfix:

```text
PR abierto          →  📝 pr-title-validator
CI (lint / test)    →  🟢 setup-node
Build + push imagen →  🔐 gcp-auth  →  🐳 docker-push
Deploy feat/dev     →  🔐 gcp-auth  →  🌿 feat-branch-name  →  ☸️ delivery-k8s
Publicar chart      →  🔐 gcp-auth  →  📦 helm-push
Borrar la rama      →  🔐 gcp-auth  →  🧹 destroy-environment
```

`gcp-auth` deja `gcloud` (y, si hace falta, `kubectl`) listos para el resto de pasos del mismo job.

---

## 🧩 Acciones disponibles

| Action | Para qué sirve |
|--------|----------------|
| [`setup-node`](#-setup-node) | Checkout, Node y caché de `node_modules` |
| [`pr-title-validator`](#-pr-title-validator) | Valida el título del PR con Conventional Commits |
| [`gcp-auth`](#-gcp-auth) | Login en GCP y, opcionalmente, credenciales de GKE |
| [`feat-branch-name`](#-feat-branch-name) | Calcula namespace y nombre corto de feat/hotfix |
| [`docker-push`](#-docker-push) | Build y push de imagen a Artifact Registry |
| [`helm-push`](#-helm-push) | Empaqueta el chart y lo sube a Chart Museum |
| [`delivery-k8s`](#️-delivery-k8s) | Despliega en GKE con helmfile + helm-secrets |
| [`destroy-environment`](#-destroy-environment) | Borra el namespace efímero al eliminar la rama |

---

### 🟢 setup-node

Hace checkout del repo, instala Node y cachea `~/.npm` y `node_modules` usando `package-lock.json`.

La clave de caché incluye la versión de Node, para no reutilizar módulos nativos compilados con otra versión.

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `node-version` | `20.x` | Cualquier valor que acepte `actions/setup-node` |
| Output | `dependencies-cache-hit` | — | `'true'` si la caché acertó; útil para saltarse `npm ci` |

```yaml
- uses: BillinTeam/github-actions/setup-node@v2.32
  id: setup-node
  with:
    node-version: '20.x'

- name: Install dependencies
  if: steps.setup-node.outputs.dependencies-cache-hit != 'true'
  run: npm ci
```

---

### 📝 pr-title-validator

Comprueba que el título del PR sigue [Conventional Commits](https://www.conventionalcommits.org/):

```text
tipo(scope opcional)!: descripción
```

Tipos aceptados: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, `test`.

Si el título no cumple, comenta en el PR y **falla el job**. Si cumple, actualiza el comentario de éxito.

Necesita el evento `pull_request` (`opened`, `synchronize`, `edited`) y un token con permiso para comentar.

| | Nombre | Notas |
|--|--------|-------|
| Input | `repo-token` | Normalmente `${{ secrets.GITHUB_TOKEN }}` |

```yaml
on:
  pull_request:
    types: [opened, synchronize, edited]

jobs:
  pr-title:
    runs-on: ubuntu-22.04
    steps:
      - uses: BillinTeam/github-actions/pr-title-validator@v2.32
        with:
          repo-token: ${{ secrets.GITHUB_TOKEN }}
```

---

### 🔐 gcp-auth

Autentica el job en Google Cloud (`google-github-actions/auth` + `setup-gcloud`) e instala `gke-gcloud-auth-plugin`.

Con `getGkeCredentials: "true"` también obtiene credenciales del cluster GKE. En ese caso hace falta `gcpZone`. El nombre del cluster se toma de `gcpProjectId` (en Billin coinciden, p. ej. `billin-dev`).

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `gcpProjectId` | — | Obligatorio. También se usa como nombre del cluster GKE |
| Input | `gcpServiceAccountKey` | — | JSON de la service account |
| Input | `getGkeCredentials` | `"false"` | `"true"` para dejar `kubectl` listo |
| Input | `gcpZone` | `""` | Obligatorio si pides credenciales de GKE |

```yaml
- uses: BillinTeam/github-actions/gcp-auth@v2.32
  with:
    gcpProjectId: billin-dev
    gcpServiceAccountKey: ${{ secrets.GCP_GITHUB_ACTIONS_SERVICE_ACCOUNT_KEY }}
    getGkeCredentials: "true"
    gcpZone: europe-west1-b
```

> ⚠️ `docker-push`, `helm-push`, `delivery-k8s` y `destroy-environment` asumen que este login (o uno equivalente) ya se ha hecho en el mismo job.

---

### 🌿 feat-branch-name

A partir del nombre de la rama genera:

- `namespace`: `{appPrefix}-ft-{nombre}` o `{appPrefix}-hot-{nombre}`
- `branch_short`: `ft-{nombre}` o `hot-{nombre}`

El nombre se pasa a minúsculas, `_` se convierte en `-`, se recorta a **30 caracteres** y se eliminan guiones finales. Así el namespace de Kubernetes queda válido aunque el recorte caiga justo en un `-`.

El workflow tiene que definir estas variables de entorno:

```yaml
env:
  REGEX_FEATURE_BRANCH: '^(feature|feat|ft)'
  REGEX_HOTFIX_BRANCH: '^(hotfix|ht)'
```

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `appPrefix` | — | Prefijo del namespace, p. ej. `tortilla` |
| Input | `deployFromPR` | `""` | Si tiene valor, lee `GITHUB_HEAD_REF` (útil en PRs). Si está vacío, usa `GITHUB_REF` |
| Output | `namespace` | — | Namespace de Kubernetes |
| Output | `branch_short` | — | Nombre corto (`ft-…` / `hot-…`) |

```yaml
- uses: BillinTeam/github-actions/feat-branch-name@v2.32
  id: feat-branch-name
  with:
    appPrefix: tortilla
```

---

### 🐳 docker-push

Construye la imagen, la etiqueta, la sube a Artifact Registry (`europe-west1-docker.pkg.dev`) y exporta el digest SHA256.

Ejecuta `gcloud auth configure-docker`, así que el job tiene que estar ya autenticado en GCP.

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `dockerfilePath` | `Dockerfile` | Ruta al Dockerfile |
| Input | `dockerImageUrl` | — | URL sin tag, p. ej. `europe-west1-docker.pkg.dev/billin-dev/breakfast-registry/gofrera` |
| Input | `dockerImageTag` | `latest` | En CI suele ser `${{ github.sha }}` |
| Input | `gcpProjectId` | — | Proyecto GCP |
| Input | `gcpServiceAccountKey` | — | JSON de la service account |
| Output | `docker_image_sha` | — | Digest `sha256:…` para helmfile / chart |

```yaml
- uses: BillinTeam/github-actions/gcp-auth@v2.32
  with:
    gcpProjectId: ${{ env.GCP_PROJECT_ID }}
    gcpServiceAccountKey: ${{ secrets.GCP_GITHUB_ACTIONS_SERVICE_ACCOUNT_KEY }}

- uses: BillinTeam/github-actions/docker-push@v2.32
  id: docker-push
  with:
    dockerImageUrl: europe-west1-docker.pkg.dev/billin-dev/breakfast-registry/mi-app
    dockerImageTag: ${{ github.sha }}
    gcpProjectId: ${{ env.GCP_PROJECT_ID }}
    gcpServiceAccountKey: ${{ secrets.GCP_GITHUB_ACTIONS_SERVICE_ACCOUNT_KEY }}
```

---

### 📦 helm-push

Instala Helm **4.0.4**, desencripta el fichero de repos con sops, escribe tag y digest de la imagen en `values.yaml`, empaqueta el chart y lo publica en Chart Museum con `helm cm-push`.

El job necesita:

- login previo en GCP
- la clave de sops en el entorno (la misma que usa el repo para desencriptar)
- Helm 4 si el workflow llama a `setup-helm` por su cuenta

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `helmChartPath` | — | Carpeta del chart |
| Input | `helmRepoFilePath` | `helm.repositories.yaml` | Fichero **encriptado** con sops |
| Input | `helmChartPackageVersion` | — | Versión del chart (suele coincidir con el tag de imagen) |
| Input | `chartMuseumRepoName` | — | Nombre del repo Helm ya añadido, p. ej. `billin-dev` |
| Input | `gcpProjectId` | — | Proyecto GCP |
| Input | `gcpServiceAccountKey` | — | JSON de la service account |
| Input | `dockerImageTag` | — | Tag que se escribe en values |
| Input | `dockerImageTagKeyPath` | `base.deployment.image.tag` | Ruta YAML en notación de puntos |
| Input | `dockerImageDigest` | — | Digest que se escribe en values |
| Input | `dockerImageDigestKeyPath` | `base.deployment.image.digest` | Ruta YAML en notación de puntos |

```yaml
- uses: BillinTeam/github-actions/helm-push@v2.32
  with:
    helmChartPath: deploy/chart
    helmChartPackageVersion: ${{ github.sha }}
    chartMuseumRepoName: billin-dev
    gcpProjectId: billin-dev
    gcpServiceAccountKey: ${{ secrets.GCP_GITHUB_ACTIONS_SERVICE_ACCOUNT_KEY }}
    dockerImageTag: ${{ github.sha }}
    dockerImageDigest: ${{ needs.docker.outputs.docker_image_sha }}
```

---

### ☸️ delivery-k8s

Despliega la aplicación en GKE:

1. Instala Helm **4.0.4**
2. Instala **sops** en `/usr/local/bin` (helm-secrets lo busca en el `PATH`)
3. Desencripta los repos Helm y obtiene credenciales del cluster
4. Descarga **helmfile v1.8.3** e instala **jkroepke/helm-secrets 4.7.10**
5. Ejecuta `helmfile sync` en `deploy/<environment>/helmfile.yaml` (rutas configurables)

Antes del sync exporta `HELM_SECRETS_HELM_PATH` y `HELMFILE_RENDER_YAML=true`, necesarios con Helm 4 y con plantillas Go en el helmfile.

En `environment: feat` exporta `NAMESPACE` y `BRANCH_SHORT` a partir de `featNamespace` y `featBranchShort`.

| | Nombre | Default | Notas |
|--|--------|---------|-------|
| Input | `gkeClusterName` | — | Obligatorio |
| Input | `gcpClusterZone` | — | Obligatorio |
| Input | `environment` | `""` | Carpeta dentro de `baseDeployDir` (`feat`, `dev`…) |
| Input | `baseDeployDir` | `deploy` | En varios repos es `deploy/environments` |
| Input | `helmfileName` | `helmfile.yaml` | |
| Input | `helmRepoFilePath` | `helm.repositories.yaml` | Fichero encriptado |
| Input | `featNamespace` | `""` | Salida de `feat-branch-name` |
| Input | `featBranchShort` | `""` | Salida de `feat-branch-name` |
| Input | `helmfileVersion` | `v1.8.3` | Helm 4 necesita `>= v1.2.0` |
| Input | `helmSecretsVersion` | `4.7.10` | Helm 4 necesita `>= 4.7.0` |
| Input | `dockerImageDigest` | `""` | Si viene informado, hace `--set` del digest |
| Input | `dockerImageDigestKeyPath` | `base.deployment.image.digest` | |
| Input | `dockerImageTag` | `""` | Si viene informado, hace `--set` del tag |
| Input | `dockerImageTagKeyPath` | `base.deployment.image.tag` | |
| Input | `dockerImageTagEnv` | `""` | Exporta el tag como variable de entorno para el helmfile |
| Input | `dockerImageTagEnvName` | `DOCKER_IMAGE_TAG` | Nombre de esa variable |
| Input | `extraHelmEnvVars` | `""` | Lista separada por espacios; cada entrada se pasa como `--set base.deployment.environment.extraVarsObject.<var>` |

```yaml
- uses: BillinTeam/github-actions/delivery-k8s@v2.32
  with:
    baseDeployDir: deploy/environments
    environment: feat
    featNamespace: ${{ steps.feat-branch-name.outputs.namespace }}
    featBranchShort: ${{ steps.feat-branch-name.outputs.branch_short }}
    gkeClusterName: billin-dev
    gcpClusterZone: europe-west1-b
    dockerImageDigest: ${{ needs.docker.outputs.docker_image_sha }}
```

El job tiene que estar autenticado en GCP (`gcp-auth`) y tener la clave de sops en el entorno. Esta action pide ella misma las credenciales del cluster con `gcloud container clusters get-credentials`.

---

### 🧹 destroy-environment

Se usa en el workflow de `delete` de rama. Calcula el mismo namespace que `feat-branch-name` y ejecuta:

```bash
kubectl delete namespace "$NAMESPACE" --ignore-not-found
```

Si el namespace ya no existe (o nunca se creó), el job termina bien.

También recorta el nombre a 30 caracteres y quita guiones finales, igual que `feat-branch-name`.

Necesita `kubectl` autenticado y las mismas regex de entorno:

```yaml
env:
  REGEX_FEATURE_BRANCH: '^(feature|feat|ft)'
  REGEX_HOTFIX_BRANCH: '^(hotfix|ht)'
```

| | Nombre | Notas |
|--|--------|-------|
| Input | `namespacePrefix` | Mismo valor que `appPrefix` en el deploy |
| Input | `gkeClusterName` | Cluster del que se obtienen credenciales |
| Input | `gcpClusterZone` | Zona del cluster |
| Output | `branch_short` | `ft-…` / `hot-…`, o vacío si la rama no es feat/hotfix |

```yaml
- uses: BillinTeam/github-actions/destroy-environment@v2.32
  id: destroy-environment
  env:
    REGEX_FEATURE_BRANCH: ${{ env.REGEX_FEATURE_BRANCH }}
    REGEX_HOTFIX_BRANCH: ${{ env.REGEX_HOTFIX_BRANCH }}
  with:
    namespacePrefix: tortilla
    gkeClusterName: billin-dev
    gcpClusterZone: europe-west1-b
```

---

## 📍 Dónde se usa cada action

Referencia de workflows consumidores. Las versiones pineadas en cada repo pueden ir por detrás del tag actual; al actualizar, súbelas juntas a `@v2.32`.

| Action | Uso típico |
|--------|------------|
| `setup-node` | install, lint, test, build |
| `pr-title-validator` | workflow `pr-title` |
| `gcp-auth` | helm-deploy, docker, e2e, destroy |
| `feat-branch-name` | deploy de feat/hotfix |
| `docker-push` | job de imagen |
| `helm-push` | publicación del chart |
| `delivery-k8s` | helmfile sync a GKE |
| `destroy-environment` | workflow `destroy-feature` (`on: delete`) |

---

## 🚀 Publicar una nueva versión

1. **Cambios en una rama**
   - Modifica las actions necesarias.
   - Añade al [historial](#-historial-de-versiones) una sección `### TAG 2.N` con una línea clara del cambio.
   - Actualiza en este README el tag actual, el próximo tag y los ejemplos `@v2.N`.

2. **Merge a `main`**
   - El tag se crea sobre el commit que ya está en `origin/main` (normalmente el merge del PR).

3. **Crear y subir el tag**

   ```bash
   cd /path/to/github-actions
   git fetch origin
   git checkout main
   git pull origin main

   # Confirma que HEAD es el commit que quieres publicar
   git log -1 --oneline

   # Tag ligero (el estilo habitual del repo)
   git tag v2.33

   # Opcional: tag anotado
   # git tag -a v2.33 -m "descripción corta del cambio"

   git push origin v2.33
   ```

4. **Comprobar en GitHub**
   - En **Releases / Tags** debe aparecer `v2.33`.
   - Prueba en un workflow: `uses: BillinTeam/github-actions/delivery-k8s@v2.33`.

5. **Repos consumidores**
   - Abre un PR que cambie las referencias al nuevo tag.
   - Un solo tag actualiza todas las actions; no hace falta publicar cada carpeta.

### ⚠️ Notas

- **No reescribas tags** ya usados en producción (`git tag -f` / force-push). Los workflows cachean por referencia y un tag movido rompe la reproducibilidad.
- Aunque el cambio afecte a una sola action, se incrementa el `v2.N` global.
- Para probar **antes** del tag, apunta temporalmente a un SHA (`@<commit-full-sha>`) solo en ramas de prueba.

---

## 📜 Historial de versiones

Los tags `v2.15`–`v2.17` existen en remoto y no tienen entrada aquí. El detalle está en `git log` entre esos tags.

### TAG 2.32

`feat-branch-name` y `destroy-environment`: recortar guiones finales del nombre de rama (máx. 30 caracteres) para que el namespace no termine en `-`.

### TAG 2.31

`setup-node`: usar el `node-version` recibido (antes se ignoraba y siempre se instalaba `20.x`) e incluir esa versión en la clave de caché de `node_modules`.

### TAG 2.30

`destroy-environment`: `kubectl delete namespace --ignore-not-found`, para que el destroy no falle si el namespace ya se había borrado o nunca se creó.

### TAG 2.29

`delivery-k8s`: instalar **sops** en `/usr/local/bin` para que **jkroepke/helm-secrets** lo encuentre al desencriptar (antes solo existía `./sops` en el workspace).

### TAG 2.28

`delivery-k8s`: **helmfile** [**v1.8.3**](https://github.com/helmfile/helmfile) (sustituye `roboll/helmfile` v0.132; compatible con Helm 4); tarball `helmfile_*_linux_amd64.tar.gz`; `HELMFILE_RENDER_YAML=true` para `helmfile.yaml` con plantillas Go.

### TAG 2.27

`delivery-k8s`: sustituir **zendesk/helm-secrets** por **jkroepke/helm-secrets** **4.7.10** (tres `.tgz`); exportar `HELM_SECRETS_HELM_PATH` antes de `helmfile sync`.

### TAG 2.26

`helm-push`: plugin chartmuseum de **v0.10.4** a **v0.11.1** (soporte Helm 4 para `helm cm-push`).

### TAG 2.25

Fijar Helm **4.0.4** (`azure/setup-helm@v4.2.0`) al inicio de `delivery-k8s` y `helm-push`.

### TAG 2.24

Helm 4: `--verify=false` al instalar plugins desde URLs git (`helm-secrets` en `delivery-k8s`, chartmuseum en `helm-push`).

### TAG 2.23

Variables extra de entorno para Helm en `delivery-k8s` y refactor de actions.

### TAG 2.22

Corrección de formato YAML en `gcp-auth`.

### TAG 2.21

`gcpZone` deja de ser obligatorio en `gcp-auth`.

### TAG 2.20

Nueva action `gcp-auth`.

### TAG 2.19

Login a Google Artifact Registry en `docker-push`.

### TAG 2.18

`helm-push`: uso de `helm cm-push` (Chart Museum).

### TAG 2.14

`setup-node`: Node 20.x.

### TAG 2.8

`setup-node`: Node 16.x.

### TAG 2.7

`setup-node`: Node 14.x.
