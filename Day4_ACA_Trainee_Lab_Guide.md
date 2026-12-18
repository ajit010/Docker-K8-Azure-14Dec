# Day 4 | ShopCart on Azure Container Apps
**Participant lab guide** · Docker, AKS & Azure Container Apps

## Goal and prerequisites

Deploy the same Node.js + PostgreSQL ShopCart application on Azure Container Apps (ACA), configure it, manage revisions, observe it, and automate its release. Compare it with the AKS deployment you completed on Day 3.

- Use your existing Ubuntu VM with Azure CLI, Docker, Git, curl and kubectl.
- Reuse the existing ACR and AKS cluster; do not recreate either.
- Use Bash. Keep the same terminal open; variables are needed throughout.
- An Azure account with resource creation, ACR image access, and role assignment permissions is required. ACR Tasks may require separate permission. GitHub Actions requires a writable fork and ability to grant federated identity permissions.
- Use dummy customer data only. The new ACA database is independent of AKS and has temporary storage; data can be lost when the database replica is replaced.
- Do not scale the database. ShopCart uses in-memory sessions, so use only the public product API during multi-replica and traffic-splitting tests.
- Cloud resources incur charges. Follow cleanup at the end. Stop on unexpected command errors and ask the trainer before continuing.

Source: https://github.com/ajit010/ShopCart----NodeJS-Project

## Lab A — Deploy ShopCart to ACA

### A1. Confirm existing resources and set variables

```bash
az account show -o table
kubectl config current-context
kubectl get nodes
kubectl get deploy,svc,pvc -n shopcart
az acr list -o table

read -rp "Existing ACR name: " ACR
read -rp "Existing ShopCart image tag (e.g. 1.0): " TAG
LOCATION=centralindia
RG="rg-shopcart-day4-$(date +%s)"
ENV=env-shopcart
APP=shopcart
DB=db
REPO=shopcart
ACR_SERVER=$(az acr show -n "$ACR" --query loginServer -o tsv)
ACR_ID=$(az acr show -n "$ACR" --query id -o tsv)
az acr repository show-tags -n "$ACR" --repository "$REPO" -o table
echo "$ACR_SERVER/$REPO:$TAG"
```

Use the actual image repository and tag from Day 3. Change LOCATION if required. Keep the printed resource group name for cleanup.

### A2. Create the environment

```bash
az extension add --name containerapp --upgrade
az provider register -n Microsoft.App --wait
az provider register -n Microsoft.OperationalInsights --wait
az provider register -n Microsoft.ManagedIdentity --wait
az group create -n "$RG" -l "$LOCATION"
az containerapp env create -n "$ENV" -g "$RG" \
  -l "$LOCATION" --logs-destination log-analytics
az containerapp env list -g "$RG" -o table
```

### A3. Quick portal exercise

In Azure Portal search **Container Apps → Create**. Select your new Day 4 resource group and existing environment. Name the application `hello-aca`, select image `mcr.microsoft.com/k8se/quickstart:latest`, Consumption profile, enable external HTTP ingress, target port 80. Create and open its URL. Delete only this sample app afterward:

```bash
az containerapp delete -n hello-aca -g "$RG" --yes
```

### A4. Deploy PostgreSQL privately

```bash
DB_PASSWORD=$(openssl rand -hex 16)
SESSION_SECRET=$(openssl rand -hex 32)

az containerapp create -n "$DB" -g "$RG" --environment "$ENV" \
  --image docker.io/library/postgres:16-alpine \
  --cpu 0.5 --memory 1.0Gi --min-replicas 1 --max-replicas 1 \
  --ingress internal --transport tcp --target-port 5432 \
  --exposed-port 5432 \
  --secrets "postgres-password=$DB_PASSWORD" \
  --env-vars POSTGRES_USER=postgres POSTGRES_DB=shopcart \
    POSTGRES_PASSWORD=secretref:postgres-password

az containerapp logs show -n "$DB" -g "$RG" --type console --tail 30
```

Wait for PostgreSQL to report that it is ready to accept connections. Keep the password variables until A6. Do not display or share them.

### A5. Configure passwordless ACR pulls

Create a user-assigned managed identity and grant only its required registry pull access.

```bash
az identity create -n mi-shopcart-pull -g "$RG" -o none
IDENTITY_ID=$(az identity show -n mi-shopcart-pull -g "$RG" \
  --query id -o tsv)
PRINCIPAL_ID=$(az identity show -n mi-shopcart-pull -g "$RG" \
  --query principalId -o tsv)
az acr show -n "$ACR" --query roleAssignmentMode -o tsv
az acr config authentication-as-arm show -r "$ACR"
```

Inspect the registry's **Properties → Role assignment permissions mode** in the portal. Select only the matching role:

```bash
# For RBAC Registry Permissions:
PULL_ROLE=AcrPull
# For RBAC Registry + ABAC Repository Permissions, instead use:
# PULL_ROLE="Container Registry Repository Reader"

PULL_ASSIGNMENT=$(az role assignment create \
  --assignee-object-id "$PRINCIPAL_ID" \
  --assignee-principal-type ServicePrincipal \
  --role "$PULL_ROLE" --scope "$ACR_ID" --query id -o tsv)
```

If ARM audience token authentication is disabled, ask the trainer/registry owner; do not change a shared registry without approval. Roles may take several minutes to propagate. Do not switch ACR permission mode.

### A6. Deploy the existing ShopCart image

```bash
az containerapp create -n "$APP" -g "$RG" --environment "$ENV" \
  --image "$ACR_SERVER/$REPO:$TAG" \
  --user-assigned "$IDENTITY_ID" \
  --registry-server "$ACR_SERVER" --registry-identity "$IDENTITY_ID" \
  --cpu 0.5 --memory 1.0Gi --min-replicas 1 --max-replicas 1 \
  --ingress external --transport http --target-port 3000 \
  --secrets "database-url=postgresql://postgres:$DB_PASSWORD@db:5432/shopcart" \
    "session-secret=$SESSION_SECRET" \
  --env-vars PORT=3000 DATABASE_URL=secretref:database-url \
    SESSION_SECRET=secretref:session-secret APP_VERSION=v1

unset DB_PASSWORD SESSION_SECRET

FQDN=$(az containerapp show -n "$APP" -g "$RG" \
  --query properties.configuration.ingress.fqdn -o tsv)
URL="https://$FQDN"
echo "$URL"
az containerapp revision list -n "$APP" -g "$RG" -o table
curl -fsS --retry 5 --retry-all-errors "$URL/api/products"
```

Open the HTTPS URL and register a dummy user, log in, browse products, add to cart, place an order and view history.

**Checkpoint A:** A healthy ShopCart revision returns product JSON; both Container Apps exist; the database is internal only.

## Lab B — Configuration, networking and scaling

### B1. Inspect configuration

In Portal: ShopCart → Containers / Environment variables, Secrets, Ingress, and Identity. Do not reveal actual secret values.

```bash
az containerapp secret list -n "$APP" -g "$RG" --query '[].name' -o table
az containerapp ingress show -n "$APP" -g "$RG"
az containerapp ingress show -n "$DB" -g "$RG"
az containerapp show -n "$APP" -g "$RG" --query identity
```

Check: PORT=3000; DATABASE_URL and SESSION_SECRET use secret references. ShopCart uses external HTTP ingress (HTTPS endpoint); db uses internal TCP 5432.

### B2. Configure HTTP scaling

```bash
az containerapp update -n "$APP" -g "$RG" \
  --min-replicas 2 --max-replicas 3 \
  --scale-rule-name http-rule --scale-rule-http-concurrency 10
az containerapp show -n "$APP" -g "$RG" --query properties.template.scale
REVISION=$(az containerapp show -n "$APP" -g "$RG" \
  --query properties.latestReadyRevisionName -o tsv)
az containerapp replica list -n "$APP" -g "$RG" --revision "$REVISION" -o table
```

Wait until the latest revision is ready (revision list). Observe two replicas in Portal. Generate product requests; a small burst may not actually cause scale-out.

```bash
seq 1 150 | xargs -P 20 -I '{}' curl -fsS -o /dev/null "$URL/api/products"
```

Explore scale-to-zero as a configuration (idle scale-down is asynchronous; a new request wakes the app):

```bash
az containerapp update -n "$APP" -g "$RG" --min-replicas 0 --max-replicas 3
az containerapp show -n "$APP" -g "$RG" --query properties.template.scale
# Restore single replica before browser tests:
az containerapp update -n "$APP" -g "$RG" --min-replicas 1 --max-replicas 1
```

**Checkpoint B:** Show scale configuration, replica count, and successful product API after restoring one replica.

## Lab C — Revisions, canary and rollback

### C1. Capture stable revision and enable multiple mode

Wait until the latest revision is ready.

```bash
az containerapp revision list -n "$APP" -g "$RG" -o table
REV1=$(az containerapp show -n "$APP" -g "$RG" \
  --query properties.latestReadyRevisionName -o tsv)
az containerapp revision set-mode -n "$APP" -g "$RG" --mode multiple
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$REV1=100"
```

### C2. Create a second revision

```bash
SUFFIX="demo-v2-$(date +%s)"
az containerapp update -n "$APP" -g "$RG" \
  --set-env-vars APP_VERSION=v2 --revision-suffix "$SUFFIX"
REV2="$APP--$SUFFIX"
az containerapp revision list -n "$APP" -g "$RG" -o table
```

Verify both revisions are healthy/active in Portal. APP_VERSION is only a revision configuration marker; the original UI does not read it.

### C3. Split traffic, promote and roll back

```bash
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$REV1=80" "$REV2=20"
az containerapp ingress traffic show -n "$APP" -g "$RG" -o table

for i in {1..30}; do
  curl -fsS -o /dev/null -w '%{http_code}\n' "$URL/api/products"
done
```

Check revision management and revision-level request metrics in the portal. Do not expect an exact 80:20 count in a small sample.

```bash
# Promote v2.
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$REV1=0" "$REV2=100"
# Roll back to v1.
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$REV1=100" "$REV2=0"
curl -fsS "$URL/api/products"
```

**Checkpoint C:** Screenshot configured 80:20 weights, 100% promotion, and 100% rollback. Use the public API only.

## Lab D — Monitoring and troubleshooting

### D1. Logs and metrics

```bash
az containerapp logs show -n "$APP" -g "$RG" --type console --tail 30
az containerapp logs show -n "$APP" -g "$RG" --type system --tail 30
```

Portal → ShopCart → Monitoring → Metrics. View requests, replicas, CPU and memory; filter by revision when available. Generate more API requests if charts are empty; telemetry can take time to appear.

Open linked Log Analytics workspace → Logs. Try:

```kusto
ContainerAppConsoleLogs_CL
| where ContainerAppName_s == "shopcart"
| project TimeGenerated, RevisionName_s, Log_s
| order by TimeGenerated desc
| take 30
```

```kusto
ContainerAppSystemLogs_CL
| where ContainerAppName_s == "shopcart"
| order by TimeGenerated desc
| take 30
```

If the environment uses resource-specific tables instead, inspect the available schema and use the corresponding table and columns.

### D2. Controlled bad deployment

Keep the healthy revision pinned to 100%. Do not use this exercise on a production app.

```bash
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$REV1=100" "$REV2=0"
BAD_SUFFIX="broken-$(date +%s)"
az containerapp update -n "$APP" -g "$RG" \
  --image "$ACR_SERVER/$REPO:does-not-exist-$BAD_SUFFIX" \
  --revision-suffix "$BAD_SUFFIX" --no-wait
az containerapp revision list -n "$APP" -g "$RG" -o table
az containerapp logs show -n "$APP" -g "$RG" --type system --tail 50
curl -fsS "$URL/api/products"
```

The update can be rejected before a revision is created, or create an unhealthy revision. Investigate the actual error. If present, deactivate the unhealthy revision.

```bash
az containerapp revision deactivate -n "$APP" -g "$RG" \
  --revision "$APP--$BAD_SUFFIX"
```

Restore a valid image and single revision mode for CI/CD.

```bash
STABLE_SUFFIX="stable-$(date +%s)"
az containerapp update -n "$APP" -g "$RG" \
  --image "$ACR_SERVER/$REPO:$TAG" \
  --set-env-vars APP_VERSION=stable --revision-suffix "$STABLE_SUFFIX"
az containerapp revision list -n "$APP" -g "$RG" -o table
```

Wait until the stable revision is healthy and active.

```bash
az containerapp ingress traffic set -n "$APP" -g "$RG" \
  --revision-weight "$APP--$STABLE_SUFFIX=100"
az containerapp revision set-mode -n "$APP" -g "$RG" --mode single
curl -fsS "$URL/api/products"
```

**Checkpoint D:** Identify the failure in Azure, show healthy public API, and verify stable revision.

## Lab E — Automated image build and deployment

### E1. Make a visible version change

Go to your existing local ShopCart repository. Verify path and working tree:

```bash
cd ~/ShopCart----NodeJS-Project
git status --short
ls
cat Dockerfile
grep -n '<title>' public/index.html
```

Edit `public/index.html` (or locate the actual HTML entry page from the Dockerfile/source if its path differs):

```bash
nano public/index.html
```

Change its title to `ShopCart - ACA Version 2`. Save. Do not commit secret files.

### E2. Create and execute a reusable build-and-deploy script

Create `deploy-aca.sh` in the repository:

```bash
cat > deploy-aca.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
ACR="${1:?ACR name required}"
RG="${2:?ACA resource group required}"
APP="${3:-shopcart}"
REPO="${4:-shopcart}"
TAG="day4-$(date +%Y%m%d%H%M%S)"
ACR_SERVER=$(az acr show -n "$ACR" --query loginServer -o tsv)
BUILD_DIR=$(mktemp -d)
trap 'rm -rf "$BUILD_DIR"' EXIT

# Use tracked source, plus this lab's edited HTML.
git archive HEAD | tar -x -C "$BUILD_DIR"
cp public/index.html "$BUILD_DIR/public/index.html"
IMAGE="$ACR_SERVER/$REPO:$TAG"

# ACR Tasks cloud build and push.
az acr build -r "$ACR" -t "$REPO:$TAG" \
  -f Dockerfile "$BUILD_DIR"
echo "Image: $IMAGE"

# Run only with the stable single-revision mode from Lab D.
az containerapp update -n "$APP" -g "$RG" --image "$IMAGE" \
  --set-env-vars "APP_VERSION=$TAG"
FQDN=$(az containerapp show -n "$APP" -g "$RG" \
  --query properties.configuration.ingress.fqdn -o tsv)
READY=$(az containerapp show -n "$APP" -g "$RG" \
  --query properties.latestReadyRevisionName -o tsv)
DEPLOYED=$(az containerapp revision show -n "$APP" -g "$RG" \
  --revision "$READY" --query 'properties.template.containers[0].image' -o tsv)
test "$DEPLOYED" = "$IMAGE"
curl -fsS --retry 5 --retry-all-errors "https://$FQDN/api/products"
echo
curl -fsS "https://$FQDN" | grep -i '<title>'
echo "Deployment smoke test passed: $IMAGE"
SCRIPT
chmod +x deploy-aca.sh
./deploy-aca.sh "$ACR" "$RG" "$APP" "$REPO"
```

If ACR Tasks is unavailable (including registry permission mode/policy), ask the trainer. With permitted Docker/ACR push access, replace only the cloud build line with `az acr login -n "$ACR"`, `docker build -t "$IMAGE" "$BUILD_DIR"` and `docker push "$IMAGE"`.

```bash
az acr repository show-tags -n "$ACR" --repository "$REPO" -o table
az containerapp revision list -n "$APP" -g "$RG" -o table
curl -fsS "$URL" | grep -i '<title>'
```

**Checkpoint E:** Confirm the new immutable-style tag, healthy revision, product API, and updated HTML title.

### E3. GitHub Actions (trainer-guided / if permitted)

Fork the original GitHub repository. Use your actual default branch (assumed `main` below). Ask the trainer before granting roles to identities or enabling a deployment workflow.

Create a dedicated CI identity. Do not reuse the runtime pull identity.

```bash
az identity create -n mi-shopcart-cicd -g "$RG" -o none
CI_CLIENT=$(az identity show -n mi-shopcart-cicd -g "$RG" --query clientId -o tsv)
CI_PRINCIPAL=$(az identity show -n mi-shopcart-cicd -g "$RG" --query principalId -o tsv)
TENANT=$(az account show --query tenantId -o tsv)
SUBSCRIPTION=$(az account show --query id -o tsv)
read -rp "GitHub owner: " GITHUB_OWNER
read -rp "Fork repository name: " GITHUB_REPO
BRANCH=main
az identity federated-credential create -g "$RG" \
  --identity-name mi-shopcart-cicd --name github-deploy \
  --issuer https://token.actions.githubusercontent.com \
  --subject "repo:$GITHUB_OWNER/$GITHUB_REPO:ref:refs/heads/$BRANCH" \
  --audiences api://AzureADTokenExchange

# Choose role matching ACR mode (same check as A5).
PUSH_ROLE=AcrPush
# PUSH_ROLE="Container Registry Repository Writer" # ABAC
CI_PUSH_ASSIGNMENT=$(az role assignment create \
  --assignee-object-id "$CI_PRINCIPAL" --assignee-principal-type ServicePrincipal \
  --role "$PUSH_ROLE" --scope "$ACR_ID" --query id -o tsv)
CI_READ_ASSIGNMENT=$(az role assignment create \
  --assignee-object-id "$CI_PRINCIPAL" --assignee-principal-type ServicePrincipal \
  --role Reader --scope "$ACR_ID" --query id -o tsv)
APP_ID=$(az containerapp show -n "$APP" -g "$RG" --query id -o tsv)
az role assignment create --assignee-object-id "$CI_PRINCIPAL" \
  --assignee-principal-type ServicePrincipal --role Contributor \
  --scope "$APP_ID" -o none
```

In GitHub fork → Settings → Secrets and variables → Actions → Variables, create AZURE_CLIENT_ID (CI_CLIENT), AZURE_TENANT_ID (TENANT), AZURE_SUBSCRIPTION_ID (SUBSCRIPTION), ACR_NAME (ACR), ACR_SERVER, RESOURCE_GROUP (RG), CONTAINER_APP (APP), IMAGE_REPO (REPO). These are identifiers, not passwords. Allow role propagation.

Create `.github/workflows/deploy-shopcart.yml` in the fork; adjust branch name if needed:

```yaml
name: ShopCart CI-CD
on:
  workflow_dispatch:
  push:
    branches: [main]
permissions:
  id-token: write
  contents: read
concurrency:
  group: shopcart-deployment
  cancel-in-progress: false
jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    env:
      ACR: ${{ vars.ACR_NAME }}
      ACR_SERVER: ${{ vars.ACR_SERVER }}
      RG: ${{ vars.RESOURCE_GROUP }}
      APP: ${{ vars.CONTAINER_APP }}
      REPO: ${{ vars.IMAGE_REPO }}
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - name: Build and push
        run: |
          az acr login -n "$ACR"
          IMAGE="$ACR_SERVER/$REPO:gha-${GITHUB_SHA::12}-$GITHUB_RUN_ID-$GITHUB_RUN_ATTEMPT"
          docker build -t "$IMAGE" .
          docker push "$IMAGE"
          echo "IMAGE=$IMAGE" >> "$GITHUB_ENV"
      - name: Deploy and validate
        run: |
          az extension add --name containerapp --upgrade
          az containerapp update -n "$APP" -g "$RG" --image "$IMAGE"
          READY=$(az containerapp show -n "$APP" -g "$RG" --query properties.latestReadyRevisionName -o tsv)
          DEPLOYED=$(az containerapp revision show -n "$APP" -g "$RG" --revision "$READY" --query 'properties.template.containers[0].image' -o tsv)
          test "$DEPLOYED" = "$IMAGE"
          FQDN=$(az containerapp show -n "$APP" -g "$RG" --query properties.configuration.ingress.fqdn -o tsv)
          curl -fsS --retry 5 --retry-all-errors "https://$FQDN/api/products"
```

Commit the workflow, enable Actions if required, run on the default branch. Observe each job step. Make another small title change and commit it; inspect the new tag and ACA revision. Disable the workflow before cleanup.

## Mini-demo — Container Apps Jobs

A Job runs to completion. This example prints a message rather than producing a real report.

```bash
az containerapp job create -n shopcart-report-job -g "$RG" \
  --environment "$ENV" --trigger-type Manual --replica-timeout 60 \
  --replica-retry-limit 0 --replica-completion-count 1 --parallelism 1 \
  --image docker.io/library/busybox:1.36 --cpu 0.25 --memory 0.5Gi \
  --command /bin/echo --args "ShopCart report job completed"
az containerapp job start -n shopcart-report-job -g "$RG"
az containerapp job execution list -n shopcart-report-job -g "$RG" -o table
```

## Lab F — Capstone

Do not recreate Day 3 resources.

1. Verify ACR image tags.
2. Show existing AKS deployment, Pods, Services, PVC and public endpoint.
3. Show ACA HTTPS endpoint and test product API and browser functionality at single replica.
4. Identify internal DB ingress, secret references and registry pull identity.
5. Show revision weights screenshot, logs, metrics and latest automated deployment.
6. Compare AKS and ACA for ingress, scaling, releases, storage and operational responsibility.
7. Submit screenshots of both endpoints, ACR tags, ACA traffic weights, and automation result plus a short comparison. Do not include passwords, tokens or real customer data.

## Cleanup

Confirm that RG is the dedicated Day 4 group, not the original AKS/ACR group. Disable any GitHub workflow first. Remove only captured lab role assignments from the shared registry before deleting the group.

```bash
echo "$RG"
az resource list -g "$RG" -o table
# Only if this group belongs exclusively to Day 4:
for ASSIGNMENT in "${PULL_ASSIGNMENT:-}" "${CI_PUSH_ASSIGNMENT:-}" "${CI_READ_ASSIGNMENT:-}"; do
  if [ -n "$ASSIGNMENT" ]; then
    az role assignment delete --ids "$ASSIGNMENT"
  fi
done
az group delete -n "$RG" --yes
```

Day 3 AKS and ACR remain. Day 4 tags remain unless separately removed with the trainer's approval.

## Troubleshooting quick reference

| Symptom | Check |
|---|---|
| Image pull error | Registry endpoint, tag, role mode, token setting, propagation, firewall |
| DB connection error | db logs, internal TCP ingress, matching secret, app startup timing |
| Public API fails | Ingress target port 3000, revision health, console/system logs |
| Scale not immediate | Metric delay, measured concurrent traffic and configured replica bounds |
| Login inconsistent | In-memory sessions; use one replica and one active traffic target |
| GitHub login fails | Exact fork/branch federated subject, OIDC permission, IDs |
| Deployment failed | System logs; verify latest ready revision and image tag |

