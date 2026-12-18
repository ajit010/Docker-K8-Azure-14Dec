# Lab 2 – Deploy ShopCart on Azure Kubernetes Service (AKS)

## Objective

Migrate the existing ShopCart application from self-managed Kubernetes (K3s) to AKS. Push the application image to Azure Container Registry (ACR), provision persistent storage for PostgreSQL, and validate all three Kubernetes Service types.

## Prerequisites

- Completed Lab 1, including the seven YAML manifests in `k8s/` and the local Docker image `shopcart:1.0`.
- Ubuntu VM with Docker, Azure CLI, kubectl and OpenSSL installed.
- Azure subscription with resource creation and role assignment permissions, and sufficient regional VM quota.

Only two manifest changes are required for the migration: use the ACR image endpoint and replace the `local-path` StorageClass with `managed-csi`.

> Azure compute, registry, disks and networking resources may incur charges.

## Step 1 – Sign in to Azure

Run all shell commands from the Ubuntu VM in the same terminal session unless specified otherwise.

```bash
az login --use-device-code
az account show -o table

RG=rg-shopcart-lab
LOCATION=centralindia
AKS=aks-shopcart
ACR=shopcartacr$RANDOM$RANDOM
```

Verify the selected subscription. The ACR name must be globally unique; adjust the region if required by quota or SKU availability.

## Step 2 – Create the resource group and ACR

```bash
az group create --name "$RG" --location "$LOCATION"

az acr create \
  --resource-group "$RG" \
  --name "$ACR" \
  --sku Basic \
  --role-assignment-mode rbac

ACR_SERVER=$(az acr show --name "$ACR" --query loginServer -o tsv)
echo "$ACR_SERVER"
```

Use RBAC-only registry permissions for this lab.

## Step 3 – Push the ShopCart image

```bash
az acr login --name "$ACR"
docker tag shopcart:1.0 "$ACR_SERVER/shopcart:1.0"
docker push "$ACR_SERVER/shopcart:1.0"

az acr repository list --name "$ACR" -o table
az acr repository show-tags --name "$ACR" --repository shopcart -o table
```

**Expected:** Repository `shopcart` with tag `1.0`.

## Step 4 – Create AKS and integrate ACR

```bash
az aks create \
  --resource-group "$RG" \
  --name "$AKS" \
  --node-count 1 \
  --node-vm-size Standard_D2s_v5 \
  --enable-managed-identity \
  --attach-acr "$ACR" \
  --generate-ssh-keys
```

If using an existing AKS cluster, set `RG` and `AKS` to its actual resource group and name, then run the following instead of creating a cluster:

```bash
az aks update --resource-group "$RG" --name "$AKS" --attach-acr "$ACR"
```

Verify registry connectivity:

```bash
az aks check-acr --resource-group "$RG" --name "$AKS" --acr "$ACR_SERVER"
```

`--attach-acr` grants pull access to the AKS kubelet identity. No registry access key or `imagePullSecret` is required for this integration.

> For ABAC-enabled registries, do not use `--attach-acr`. Assign the **Container Registry Repository Reader** role to the AKS kubelet identity instead.

## Step 5 – Connect kubectl to AKS

Use a separate kubeconfig to preserve the self-managed cluster configuration.

```bash
az aks get-credentials \
  --resource-group "$RG" \
  --name "$AKS" \
  --file "$HOME/.kube/aks-config"

export KUBECONFIG="$HOME/.kube/aks-config"
kubectl config current-context
kubectl get nodes
kubectl get pods -A
kubectl get storageclass
```

**Expected:** The AKS context is selected, the worker node is `Ready`, and `managed-csi` is available.

## Step 6 – Copy the Lab 1 manifests

Starting inside the original `k8s/` directory:

```bash
cd ..
cp -r k8s k8s-aks
cd k8s-aks
```

Modify only the AKS copy of the manifests.

## Step 7 – Configure Azure Disk storage

Update `01-pvc.yaml` to use `managed-csi` instead of `local-path`.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pgdata
  namespace: shopcart
spec:
  storageClassName: managed-csi
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

AKS dynamically provisions an Azure Managed Disk when the PVC is consumed. The actual disk size may be rounded to a supported size.

## Step 8 – Configure the ACR image

Update `04-app-deployment.yaml`:

```bash
sed -i "s|image: shopcart:1.0|image: $ACR_SERVER/shopcart:1.0|" \
  04-app-deployment.yaml

grep image: 04-app-deployment.yaml
```

**Expected:** The image references your ACR login server and `shopcart:1.0`.

## Step 9 – Create the namespace and Secret

```bash
kubectl create namespace shopcart

DB_PASSWORD=$(openssl rand -hex 16)
SESSION_SECRET=$(openssl rand -hex 32)

kubectl -n shopcart create secret generic shopcart-secret \
  --from-literal=POSTGRES_PASSWORD="$DB_PASSWORD" \
  --from-literal=DATABASE_URL="postgresql://postgres:$DB_PASSWORD@db:5432/shopcart" \
  --from-literal=SESSION_SECRET="$SESSION_SECRET"

unset DB_PASSWORD SESSION_SECRET
```

Use newly generated credentials for this lab. Do not print or commit Secret values.

## Step 10 – Deploy PostgreSQL and ShopCart

```bash
kubectl apply -f 01-pvc.yaml
kubectl apply -f 02-db-deployment.yaml
kubectl apply -f 03-db-service.yaml

kubectl rollout status deployment/db -n shopcart --timeout=600s

kubectl apply -f 04-app-deployment.yaml
kubectl rollout status deployment/shopcart -n shopcart --timeout=600s

kubectl get pods -n shopcart
kubectl get pvc -n shopcart
kubectl get pv
```

**Expected:** PostgreSQL and ShopCart Pods are running and ready; PVC `pgdata` is `Bound`.

## Step 11 – Test Kubernetes Services

### A. ClusterIP – Internal access

```bash
kubectl apply -f 05-app-clusterip.yaml

kubectl run tester --image=busybox:1.36 --restart=Never \
  -it --rm -n shopcart -- sh
```

Inside the test Pod:

```sh
wget -qO- http://shopcart-internal/api/products
nslookup db
exit
```

**Expected:** Product API responds and the database Service name resolves.

### B. NodePort – Node-level access

```bash
kubectl apply -f 06-app-nodeport.yaml
kubectl get svc -n shopcart
kubectl get nodes -o wide
```

From a VM with connectivity to the AKS worker subnet, replace the placeholder with the actual node private IP:

```bash
curl http://AKS_NODE_PRIVATE_IP:30080
```

Alternatively, test from a temporary Pod if network policies permit. AKS nodes normally lack individual public IPs, so direct internet access to NodePort is generally unavailable.

### C. LoadBalancer – External access

Add the following field under `spec` in `07-app-loadbalancer.yaml`. Replace the example IP with your permitted public egress IP/CIDR before applying.

```yaml
  loadBalancerSourceRanges:
    - 203.0.113.10/32
```

```bash
kubectl apply -f 07-app-loadbalancer.yaml
kubectl get svc -n shopcart -w
```

Once `shopcart-lb` receives an external IP instead of `<pending>`, press `Ctrl+C`. Open `http://EXTERNAL_IP` in your browser using the assigned address.

**Expected:** The ShopCart application loads from the Azure external endpoint.

AKS configures the public IP and load balancer rules automatically, potentially reusing its existing managed load balancer.

## Step 12 – Inspect Azure infrastructure

```bash
az aks show --resource-group "$RG" --name "$AKS" \
  --query nodeResourceGroup -o tsv
```

Open the returned node resource group in Azure Portal and inspect:

| Resource | Purpose |
|---|---|
| Virtual Machine Scale Set | Worker nodes |
| Load Balancer / Public IP | External application access |
| Managed Disk | PostgreSQL persistent storage |
| Network Security Group | Network traffic rules |
| Virtual Network | Cluster networking |

## Troubleshooting reference

Replace `POD_NAME` with the actual Pod name.

| Issue | Diagnostic command |
|---|---|
| Wrong cluster | `kubectl config current-context` |
| Pod startup / image pull | `kubectl describe pod POD_NAME -n shopcart` |
| Application crash | `kubectl logs deployment/shopcart -n shopcart` |
| Previous container crash | `kubectl logs POD_NAME --previous -n shopcart` |
| Database failure | `kubectl logs deployment/db -n shopcart` |
| PVC pending | `kubectl describe pvc pgdata -n shopcart` |
| Service connectivity | `kubectl get endpointslices -n shopcart` |
| LoadBalancer pending | `kubectl describe svc shopcart-lb -n shopcart` |
| DNS failure | `nslookup db` (inside test Pod) |
| Cluster events | `kubectl get events -n shopcart` |

For `ImagePullBackOff`, verify the registry endpoint, image tag, network access and kubelet identity permissions.

## Docker Compose vs K3s vs AKS

| Capability | Docker Compose | Self-managed K3s | AKS |
|---|---|---|---|
| Runtime | Docker | containerd | containerd |
| Orchestration | Basic | Kubernetes | Kubernetes |
| Deployment controller / multi-node scheduling | No | Yes | Yes |
| Service discovery | Docker DNS | CoreDNS | CoreDNS |
| Internal access | Docker network | ClusterIP | ClusterIP |
| External access | Port mapping | NodePort / ServiceLB | Azure Load Balancer |
| Persistent storage | Docker volume | Local PV | Azure Managed Disk |
| Scaling / recovery | Basic scaling and restart policies | Kubernetes controllers | Kubernetes controllers |
| Control plane management | N/A | Self-managed | Microsoft |
| Worker management | Self-managed | Self-managed | Shared responsibility |
| Image registry | Optional | Optional for single node | ACR or another registry |

## Completion checklist

- [ ] ShopCart image pushed to ACR and AKS pull access verified.
- [ ] AKS context selected and worker node ready.
- [ ] PostgreSQL and ShopCart deployed successfully.
- [ ] Azure Disk-backed PVC bound.
- [ ] ClusterIP, NodePort and LoadBalancer behavior validated.
- [ ] ShopCart accessible through the permitted external endpoint.
- [ ] AKS-managed infrastructure inspected in Azure Portal.

## Cleanup (after all dependent labs)

Retain resources if needed for subsequent exercises. When finished, delete the resource group only if it was created exclusively for this lab and contains no shared or required resources. Deletion is irreversible and removes the application data and registry as well.

```bash
az resource list --resource-group "$RG" -o table
# Run only after confirming that the entire group can be deleted:
az group delete --name "$RG"
```

Restore your previous kubeconfig selection when returning to the self-managed cluster (if you previously used the default kubeconfig, run `unset KUBECONFIG`).
