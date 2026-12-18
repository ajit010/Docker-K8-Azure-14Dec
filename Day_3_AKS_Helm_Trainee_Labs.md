# Day 3 — AKS and Helm: Hands-on Lab Guide

**Modules 7, 8, 9 and 9A** | Ubuntu administration VM | Azure Kubernetes Service

Complete the eight labs in order. Reuse the Azure Container Registry (ACR) and Order Management Application images (`order-app:v1` and `order-app:v2`) from earlier labs. Use only ythe authorized training subscription and resources. Azure compute, storage, networking and monitoring may incur charges.

## Lab 1 – Create AKS and integrate Azure Container Registry

**Duration: 60 minutes**

**Objective:** Create a real AKS cluster, connect to it using kubectl, authorize ACR image pulls and deploy the existing application.

### Step 1 – Prerequisite checks

Before starting, confirm the following:

| Requirement                | Purpose                         |
| -------------------------- | ------------------------------- |
| Azure subscription         | Create Azure resources          |
| AKS creation permissions   | Provision cluster               |
| Role assignment permission | Integrate ACR and assign access |
| Regional VM quota          | Create worker nodes             |
| Existing ACR               | Store application images        |
| Ubuntu administration VM   | Execute Azure CLI and kubectl   |

### Step 2 – Create AKS using Azure Portal

Open [Azure Portal](https://portal.azure.com).

Search for **Kubernetes services → Create → Kubernetes cluster**.

Choose **AKS Standard** (not AKS Automatic).

Configure the following.

#### Basics tab

| Setting            | Lab value                                       |
| ------------------ | ----------------------------------------------- |
| Subscription       | Existing training subscription                  |
| Resource group     | `rg-container-training`                         |
| Cluster name       | `aks-training`                                  |
| Region             | Same region as the existing ACR, where possible |
| Kubernetes version | Supported GA version available in the portal    |
| Pricing tier       | Free for training, if available                 |
| Availability zones | Optional for lab simplicity                     |

The Free management tier does not make worker VMs, disks, monitoring or load balancing free.

#### Node pools tab

| Setting        | Lab value                               |
| -------------- | --------------------------------------- |
| Pool name      | `agentpool`                             |
| Mode           | System                                  |
| OS             | Linux                                   |
| OS SKU         | Supported Ubuntu option                 |
| Node size      | Standard_D2s_v5 or supported equivalent |
| Node count     | 2                                       |
| Autoscaling    | Manual initially                        |
| Node public IP | Disabled                                |

Use an alternative supported VM SKU if the suggested size is unavailable or exceeds quota.

Use one node only if required by the lab budget.

#### Access and identity

Select managed Microsoft Entra authentication with Azure RBAC for Kubernetes authorization where permitted.

Use managed identities for Azure resource access.

#### Networking

| Setting               | Lab value                                                            |
| --------------------- | -------------------------------------------------------------------- |
| API server access     | Public, restricted to authorized management addresses where possible |
| Network configuration | Azure CNI Overlay                                                    |
| Load balancer         | Standard                                                             |
| Ingress add-on        | Not required for today's core labs                                   |
| Private cluster       | No, for lab simplicity                                               |

If using authorized API Server IP ranges, include the actual outbound public IP of the Ubuntu administration VM. If you need to inspect Kubernetes resources through the portal, the laptop/browser access path may also need to be authorized.

#### Integrations

Select the existing ACR if the portal supports integration and the registry uses conventional RBAC Registry Permissions mode.

Verify authorization in Step 7.

#### Monitoring

Enable Container Insights/container logging if the training subscription and budget allow it.

Select or create the associated Log Analytics workspace.

#### Review and create

Review the configuration and click **Create**.

Wait for provisioning to complete before connecting.

Follow the [official AKS portal deployment guide](https://learn.microsoft.com/en-us/azure/aks/kubernetes-walkthrough-portal) if portal labels differ.

### Step 3 – Explore the newly created AKS cluster

Open the AKS resource in Azure Portal.

Inspect these sections:

| Portal section       | What to inspect                         |
| -------------------- | ------------------------------------------- |
| Overview             | Cluster status and Kubernetes version       |
| Node pools           | Worker node size and count                  |
| Networking           | Network plugin and cluster network settings |
| Access control       | Azure permissions                           |
| Kubernetes resources | Workloads, Services and configuration       |
| Monitoring           | Cluster health and resource observations    |
| Properties           | Infrastructure and cluster information      |

Do not modify the generated infrastructure directly.

### Step 4 – Connect Azure CLI to AKS

On the Ubuntu administration VM:

Set the variables for your environment in the same shell. Replace the ACR name before running the commands.

```bash
RG=rg-container-training
AKS=aks-training
ACR=YOUR_ACR_NAME
az account show -o table
# If not signed in, run az login first.
LOGIN_SERVER=$(az acr show -n "$ACR" --query loginServer -o tsv)
az aks list -o table
```

Retrieve cluster credentials:

```bash
az aks get-credentials \
  -g "$RG" \
  -n "$AKS" \
  --overwrite-existing
```

Verify the context:

```bash
kubectl config current-context
```

Expected:

```text
aks-training
```

#### If kubelogin is required

Install the Azure-supported Kubernetes CLI tools:

```bash
sudo az aks install-cli
```

Configure the kubeconfig to use the existing Azure CLI sign-in:

```text
kubelogin convert-kubeconfig -l azurecli
```

Check:

```bash
kubectl version
```

The kubectl client should be within the supported version skew of the API Server.

#### If kubectl returns Forbidden

The user has authenticated but does not have sufficient Kubernetes resource permissions.

For the dedicated training cluster, the administrator can assign the appropriate **Azure Kubernetes Service RBAC Cluster Admin** role when using Azure RBAC authorization.

Do not use broad administrator permissions as the normal production access model.

### Step 5 – Verify AKS worker nodes

```bash
kubectl get nodes
```

Example output:

```text
NAME                         STATUS   ROLES
aks-agentpool-xxxxx-vmss...  Ready    <none>
aks-agentpool-xxxxx-vmss...  Ready    <none>
```

Actual names will vary.

Check additional details:

```bash
kubectl get nodes -o wide
```

Inspect:

- Node private IP.
- Kubernetes version.
- Ubuntu operating system.
- Container runtime.

Check system components:

```bash
kubectl get pods -n kube-system
```

#### Compare with Day 2 kind

| Day 2                                      | Day 3                                              |
| ------------------------------------------ | -------------------------------------------------- |
| kind node inside Docker container          | Actual Azure worker VM                             |
| Self-contained learning cluster            | Azure-managed Kubernetes                           |
| Control plane visible as local system Pods | Managed control plane operated separately by Azure |
| Local image import                         | Private registry image pull                        |
| Port forwarding for access                 | Real Azure Load Balancer available                 |

### Step 6 – Integrate AKS with ACR

For the conventional RBAC Registry Permissions mode selected on Day 2:

```bash
ACR_ID=$(az acr show -n "$ACR" --query id -o tsv)
az aks update \
  -g "$RG" \
  -n "$AKS" \
  --attach-acr "$ACR_ID"
```

This configures the appropriate pull access for the kubelet identity.

#### Important: If the ACR uses ABAC permissions

Do not use `--attach-acr` for ABAC-enabled registries.

Instead, retrieve the kubelet identity's object ID:

```bash
az aks show \
  -g "$RG" \
  -n "$AKS" \
  --query identityProfile.kubeletidentity.objectId \
  -o tsv
```

In ACR → Access control (IAM), assign **Container Registry Repository Reader** to the AKS kubelet managed identity, with an appropriate scope.

Microsoft specifically distinguishes this authorization model from conventional `AcrPull` integration.

### Step 7 – Verify registry connectivity

```bash
az aks check-acr \
  -g "$RG" \
  -n "$AKS" \
  --acr "$LOGIN_SERVER"
```

Allow time for role assignments to propagate if access initially fails.

### Step 8 – Create today's namespace and directory

```bash
kubectl create namespace training
mkdir -p ~/day3-aks
cd ~/day3-aks
```

### Step 9 – Deploy an image directly from ACR

Create an initial Deployment:

```bash
kubectl create deployment order-app \
  --image="$LOGIN_SERVER/order-app:v1" \
  --replicas=2 \
  -n training
```

Watch the rollout:

```bash
kubectl rollout status deployment/order-app -n training
```

Verify the Pods:

```bash
kubectl get pods -n training -o wide
```

Expected: Two running application Pods.

**This is the most important achievement of Module 7.** An image built on Day 1, uploaded to ACR on Day 2, is now running on Azure Kubernetes Service without manually copying it to the worker nodes.

#### Lab 1 checkpoints

- AKS cluster created successfully.
- Node resource group explored.
- kubectl connected to AKS.
- Worker nodes in Ready state.
- ACR authorization configured.
- Existing application image pulled directly from ACR.
- Two application Pods running.

## Lab 2 – Deploy and expose the Order Management Application

**Duration: 60 minutes**

Manage the existing application declaratively using YAML.

Service types: ClusterIP is internal, NodePort exposes a node port, and LoadBalancer provisions a cloud load balancer. Ingress defines HTTP routing rules and requires a controller; Gateway API is an alternative for new deployments.

### Step 1 – Prepare the project

```bash
cd ~/day3-aks
```

Verify the registry variable:

```bash
echo "$LOGIN_SERVER"
```

Ensure the namespace exists:

```bash
kubectl get namespace training
```

### Step 2 – Create the Deployment manifest

```bash
nano deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: order-app
  namespace: training
spec:
  replicas: 2
  selector:
    matchLabels:
      app: order-app
  template:
    metadata:
      labels:
        app: order-app
    spec:
      containers:
        - name: order-app
          image: YOUR_LOGIN_SERVER/order-app:v1
          ports:
            - containerPort: 5000
          env:
            - name: APP_ENV
              value: aks
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: 50m
              memory: 64Mi
            limits:
              cpu: 250m
              memory: 128Mi
```

Replace `YOUR_LOGIN_SERVER` with the actual ACR login server.

### Step 3 – Apply the Deployment

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/order-app -n training
```

```bash
kubectl get pods -n training -o wide
```

Because the existing Deployment from Lab 1 uses the same application name and selector, this updates its configuration.

### Step 4 – Understand application health probes

| Probe     | Main responsibility                                      |
| --------- | -------------------------------------------------------- |
| Readiness | Is the application ready to receive traffic?             |
| Liveness  | Is the application stuck or unhealthy enough to restart? |
| Startup   | Has a slow-starting application finished initializing?   |

That is why simply checking whether a container process exists is insufficient.

In our current stateless application, `/health` is a simple endpoint suitable for teaching. In production, liveness and readiness checks often need different logic. For example, a temporary database outage should not necessarily cause every application container to restart.

### Step 5 – Create a ClusterIP Service

```bash
nano service.yaml
```

Add:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: training
spec:
  type: ClusterIP
  selector:
    app: order-app
  ports:
    - port: 80
      targetPort: 5000
```

Apply:

```bash
kubectl apply -f service.yaml
```

Verify:

```bash
kubectl get svc -n training
```

Expected:

```text
NAME            TYPE        PORT(S)
order-service   ClusterIP   80/TCP
```

### Step 6 – Test internal Service communication

Create a temporary client Pod:

```bash
kubectl run client \
  --image=busybox:1.36 \
  -n training \
  --command -- sleep 3600
```

Wait for it to be ready:

```bash
kubectl wait --for=condition=Ready \
  pod/client -n training --timeout=120s
```

Execute:

```bash
kubectl exec client -n training -- \
  wget -qO- http://order-service
```

Expected response:

```text
<h1>Order Management Application - V1</h1>
<p>Environment: aks</p>
```

Check DNS:

```bash
kubectl exec client -n training -- \
  nslookup order-service
```

CoreDNS resolves the Service name to its internal ClusterIP.

### Step 7 – Demonstrate NodePort

Edit the Service:

```bash
nano service.yaml
```

Change:

```yaml
type: ClusterIP
```

To:

```yaml
type: NodePort
```

Apply:

```bash
kubectl apply -f service.yaml
kubectl get svc -n training
```

Example output:

```text
order-service   NodePort   80:31234/TCP
```

The assigned node port will vary.

Keep worker nodes private.

### Step 8 – Expose the application using an Azure Load Balancer

Edit `service.yaml` again.

Replace its contents with:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: order-service
  namespace: training
spec:
  type: LoadBalancer
  loadBalancerSourceRanges:
    - YOUR_PUBLIC_IP/32
  selector:
    app: order-app
  ports:
    - port: 80
      targetPort: 5000
```

Replace `YOUR_PUBLIC_IP/32` with your permitted public source IP/CIDR. Use the public egress IP of the machine from which you will access the application.

If testing from both the administration VM and laptop, include both permitted public source ranges.

Apply:

```bash
kubectl apply -f service.yaml
```

Watch the Service:

```bash
kubectl get svc -n training -w
```

Initially:

```text
EXTERNAL-IP
<pending>
```

After Azure provisions the necessary load-balancing resources, an external IP should appear.

Press `Ctrl+C` after the address becomes available.

### Step 9 – Access the application

Open a browser on your laptop:

```text
http://EXTERNAL_IP
```

Expected: **Order Management Application - V1**, Environment: `aks`.

Verify the health endpoint:

```text
http://EXTERNAL_IP/health
```

Expected:

```text
{"status":"healthy"}
```

#### Lab 2 checkpoints

- Application managed using a Deployment manifest.
- Readiness and liveness probes configured.
- ClusterIP connectivity verified.
- NodePort behaviour explored.
- Azure Load Balancer created.
- Application accessible through Azure external IP.

## Lab 3 – ConfigMaps, Secrets and persistent storage

**Duration: 40 minutes**

ConfigMaps store non-sensitive configuration; Secrets store sensitive values (base64 is not encryption). A PVC requests persistent storage, a PV represents the storage, and a StorageClass defines provisioning.

### Activity A – Configure the existing application using a ConfigMap

#### Step 1 – Create a ConfigMap

```bash
cd ~/day3-aks
nano configmap.yaml
```

Add:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: order-config
  namespace: training
data:
  APP_ENV: production
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Verify:

```bash
kubectl get configmaps -n training
kubectl describe configmap order-config -n training
```

#### Step 2 – Update the Deployment

Edit:

```bash
nano deployment.yaml
```

Find the existing environment configuration:

```yaml
env:
  - name: APP_ENV
    value: aks
```

Replace it with:

```yaml
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: order-config
        key: APP_ENV
```

Keep the existing image, replicas, health probes and resource configuration unchanged.

Apply:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/order-app -n training
```

Refresh the application in the browser.

Expected:

```text
Order Management Application - V1
Environment: production
```

#### Key learning

The image remains unchanged.

#### Step 3 – Change the ConfigMap again

Edit `configmap.yaml` and change:

```yaml
APP_ENV: production
```

To:

```yaml
APP_ENV: testing
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Refresh the browser.

The existing Pods may still display `production`.

**Answer:** Environment variables are initialized when the container starts. Updating a ConfigMap does not automatically update the environment variables of already-running containers.

Restart the Deployment:

```bash
kubectl rollout restart deployment/order-app -n training
kubectl rollout status deployment/order-app -n training
```

Refresh again.

Expected:

```text
Environment: testing
```

ConfigMaps consumed as mounted files can receive updates under supported conditions. The application may still need to reload those files.

Environment-variable consumption normally requires creating new containers to receive updated values.

### Activity B – Configure a Kubernetes Secret

#### Step 1 – Create a demonstration Secret

Use the dummy token below; never use a real credential.

```bash
kubectl create secret generic order-secret \
  --from-literal=API_TOKEN=demo-training-token \
  -n training
```

Verify:

```bash
kubectl get secrets -n training
```

Inspect metadata:

```bash
kubectl describe secret order-secret -n training
```

The describe output shows the key name and size rather than directly printing the value.

#### Step 2 – Consume the Secret

Edit `deployment.yaml`.

Extend the existing `env` section:

```yaml
env:
  - name: APP_ENV
    valueFrom:
      configMapKeyRef:
        name: order-config
        key: APP_ENV

  - name: API_TOKEN
    valueFrom:
      secretKeyRef:
        name: order-secret
        key: API_TOKEN
```

Apply:

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deployment/order-app -n training
```

#### Step 3 – Verify that the Secret is available

```bash
kubectl exec deployment/order-app -n training -- \
  python -c 'import os; print("Token configured:", bool(os.getenv("API_TOKEN")))'
```

Expected:

```text
Token configured: True
```

We verify the presence of the Secret without displaying its actual contents.

The Flask application does not authenticate with this token; this exercise demonstrates configuration injection only.

Do not enter real passwords through the demonstration CLI pattern, because they could be captured in shell history or process information.

### Activity C – Create persistent storage backed by Azure Disk

Use a separate BusyBox Pod to verify persistent storage.

#### Step 1 – Explore StorageClasses

```bash
kubectl get storageclass
```

Look for:

```text
managed-csi
```

AKS supports an Azure Disk-backed `managed-csi` StorageClass.

#### Step 2 – Create a PVC

```bash
nano pvc.yaml
```

Add:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: order-data
  namespace: training
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: managed-csi
  resources:
    requests:
      storage: 1Gi
```

Apply:

```bash
kubectl apply -f pvc.yaml
```

Verify:

```bash
kubectl get pvc -n training
```

The PVC may initially show `Pending`.

This can be normal when the StorageClass uses delayed binding until a consuming Pod is scheduled.

#### Step 3 – Create a Pod that uses the PVC

```bash
nano storage-pod.yaml
```

Add:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
  namespace: training
spec:
  containers:
    - name: storage
      image: busybox:1.36
      command: ["sleep", "3600"]
      volumeMounts:
        - name: order-storage
          mountPath: /data
  volumes:
    - name: order-storage
      persistentVolumeClaim:
        claimName: order-data
```

Apply:

```bash
kubectl apply -f storage-pod.yaml
```

Wait:

```bash
kubectl wait --for=condition=Ready \
  pod/storage-pod -n training --timeout=300s
```

Check:

```bash
kubectl get pvc -n training
kubectl get pv
```

Expected: PVC status `Bound`.

#### Step 4 – Write business demonstration data

```bash
kubectl exec -it storage-pod -n training -- sh
```

Inside:

```bash
echo "Customer Order 101" > /data/order.txt
cat /data/order.txt
```

```bash
exit
```

#### Step 5 – Delete and recreate the Pod

```bash
kubectl delete pod storage-pod -n training
kubectl apply -f storage-pod.yaml
```

Wait for the recreated Pod, then verify the file:

```bash
kubectl wait --for=condition=Ready pod/storage-pod -n training --timeout=300s
kubectl exec storage-pod -n training -- \
  cat /data/order.txt
```

Expected:

```text
Customer Order 101
```

#### Step 6 – Explore Azure infrastructure

Open Azure Portal.

Navigate to the AKS node resource group and inspect the managed disks.

The dynamically provisioned application disk should be identifiable through its associated PV information.

```bash
kubectl get pv
kubectl describe pvc order-data -n training
```

The Azure Disk remains separate from the Pod.

The data survives Pod replacement, although deleting the PVC may delete the backing disk depending on its reclaim policy.

#### Lab 3 checkpoints

- ConfigMap created and consumed by the application.
- Configuration updated without rebuilding the image.
- Secret injected into application container.
- Secret presence verified without exposing the value.
- PVC and PV created.
- Data retained after Pod recreation.

## Lab 4 – Rolling updates and rollbacks

**Duration: 30 minutes**

### Step 1 – Verify the current application

```bash
kubectl get deployment order-app -n training
```

Confirm that two application replicas are ready.

Check the current image:

```bash
kubectl describe deployment order-app -n training
```

The image should reference `order-app:v1`.

### Step 2 – Configure the update strategy

Edit:

```bash
nano deployment.yaml
```

Immediately below `replicas: 2`, add:

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

Maintain the correct indentation.

Apply:

```bash
kubectl apply -f deployment.yaml
```

One extra Pod is permitted; the strategy aims to retain both available replicas.

This requires sufficient cluster capacity.

### Step 3 – Prepare to observe the update

Open a second SSH session.

Execute:

```bash
kubectl get pods -n training -w
```

Keep this terminal running.

### Step 4 – Deploy version 2

From the first SSH terminal:

```bash
kubectl set image deployment/order-app \
  order-app="$LOGIN_SERVER/order-app:v2" \
  -n training
```

Watch the rollout:

```bash
kubectl rollout status deployment/order-app -n training
```

Observe the old and new Pods in the second terminal.

Press `Ctrl+C` in the watcher after the rollout completes.

### Step 5 – Verify the new version

Refresh the application in the browser.

Expected:

Environment: testing

The environment value remains `testing` because it comes from the ConfigMap and overrides the image's default environment configuration.

### Step 6 – Explore ReplicaSets and rollout history

```bash
kubectl get replicasets -n training
```

You should see the old ReplicaSet with zero active replicas and the new ReplicaSet with two replicas.

View history:

```bash
kubectl rollout history deployment/order-app -n training
```

The revision numbers may be higher than 1 and 2 because earlier configuration changes also created Deployment revisions.

### Step 7 – Demonstrate rollback

Assume that testing identifies a defect in version 2.

Execute:

```bash
kubectl rollout undo deployment/order-app -n training
kubectl rollout status deployment/order-app -n training
```

Refresh the browser.

Expected:

```text
Order Management Application - V1
Environment: testing
```

#### Important production consideration

A Deployment rollback restores a prior Pod template configuration.

It does not automatically restore database data, reverse database migrations or revert external systems such as ConfigMaps that were changed independently.

#### Lab 4 checkpoints

- Rolling update strategy configured.
- Version 2 deployed from ACR.
- Old and new ReplicaSets inspected.
- Rollout history verified.
- Application successfully rolled back to version 1.

## Lab 5 – Manual scaling, automatic scaling and Azure monitoring

**Duration: 40 minutes**

HPA changes Pod replica counts based on metrics; Cluster Autoscaler adjusts worker node capacity. CPU utilization for HPA is relative to CPU requests. Requests inform scheduling; limits constrain consumption. Metrics Server provides live resource metrics; Azure Monitor provides broader telemetry.

### Activity A – Manual application scaling

#### Step 1 – Check the current application

```bash
kubectl get deployment -n training
kubectl get pods -n training
```

#### Step 2 – Scale from two to four replicas

```bash
kubectl scale deployment order-app \
  --replicas=4 \
  -n training
```

Verify:

```bash
kubectl get pods -n training -o wide
```

Observe which worker nodes receive the application Pods.

#### Step 3 – Scale back to two

```bash
kubectl scale deployment order-app \
  --replicas=2 \
  -n training
```

### Activity B – Verify resource metrics

```bash
kubectl top nodes
kubectl top pods -n training
```

Example:

```text
NAME                  CPU(cores)   MEMORY(bytes)
order-app-xxxxx       3m           30Mi
order-app-yyyyy       2m           30Mi
```

These are illustrative values. Actual usage will depend on the workload.

If metrics are not available yet, inspect the Metrics API:

```bash
kubectl get apiservice v1beta1.metrics.k8s.io
```

AKS normally provides Metrics Server. Allow time for metrics collection on a newly created cluster before troubleshooting further.

### Activity C – Demonstrate HPA

Use a dedicated PHP/Apache workload for HPA testing.

Our Flask Order Management Application performs very little computation, so generating enough CPU load on it may be inconsistent. This separate workload allows us to demonstrate autoscaling without modifying the capstone application.

#### Step 1 – Create an HPA demonstration Deployment

```bash
cd ~/day3-aks
nano hpa-demo.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hpa-demo
  namespace: training
spec:
  replicas: 1
  selector:
    matchLabels:
      app: hpa-demo
  template:
    metadata:
      labels:
        app: hpa-demo
    spec:
      containers:
        - name: hpa-demo
          image: registry.k8s.io/hpa-example
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: 200m
              memory: 64Mi
            limits:
              cpu: 500m
              memory: 128Mi
---
apiVersion: v1
kind: Service
metadata:
  name: hpa-demo
  namespace: training
spec:
  selector:
    app: hpa-demo
  ports:
    - port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f hpa-demo.yaml
```

Wait for readiness:

```bash
kubectl rollout status deployment/hpa-demo -n training
```

#### Step 2 – Create the HPA

```bash
nano autoscaler.yaml
```

Add:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: hpa-demo
  namespace: training
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: hpa-demo
  minReplicas: 1
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

Apply:

```bash
kubectl apply -f autoscaler.yaml
```

Verify:

```bash
kubectl get hpa -n training
```

Expected initially:

```text
NAME       MINPODS   MAXPODS   REPLICAS
hpa-demo   1         5         1
```

CPU metrics may initially show `unknown`.

#### Step 3 – Generate controlled application traffic

Open a second SSH session.

Use a temporary client Pod to send requests to the dedicated internal demonstration Service:

```bash
kubectl run load-generator \
  --image=busybox:1.36 \
  --restart=Never \
  -n training \
  --command -- /bin/sh -c \
  "while true; do wget -q -O- http://hpa-demo; done"
```

This traffic stays within the authorized training Kubernetes namespace. The demonstration Service is not exposed publicly.

#### Step 4 – Observe HPA

```bash
kubectl get hpa -n training -w
```

From another terminal:

```bash
kubectl get pods -n training
```

After sufficient CPU utilization is observed, HPA should increase the desired replica count.

Check detailed HPA information:

```bash
kubectl describe hpa hpa-demo -n training
```

If a single client does not generate sufficient CPU demand, a second client Pod can be created using the same command and a different name. Keep the exercise bounded by the five-replica maximum.

#### Step 5 – Stop the load

```bash
kubectl delete pod load-generator -n training
```

Also remove any additional load-generator Pod you created.

Observe:

```bash
kubectl get hpa -n training
```

Scale-down normally takes longer because HPA uses stabilization behaviour to avoid frequent replica fluctuations. The default downscale stabilization window is commonly five minutes.

#### Step 6 – Remove the HPA demonstration

After observing the scale-up:

```bash
kubectl delete -f autoscaler.yaml
kubectl delete -f hpa-demo.yaml
```

This removes only the HPA demonstration resources.

### Activity D – Explore Cluster Autoscaler

Navigate to Azure Portal → AKS → Node pools → select the system pool.

Explore:

- Current node count.
- Manual scaling.
- Autoscaling settings.
- Minimum and maximum node counts.

Optional (only if quota and budget permit):

```bash
az aks nodepool update \
  -g "$RG" \
  --cluster-name "$AKS" \
  -n agentpool \
  --enable-cluster-autoscaler \
  --min-count 2 \
  --max-count 3
```

This assumes the pool is actually named `agentpool` and has two nodes. Adjust values to match the lab environment.

### Activity E – Explore Azure Monitor and Container Insights

Open:

**Azure Portal → AKS → Monitoring → Insights**

If Container Insights was enabled at cluster creation, explore:

| View        | What to inspect                                |
| ----------- | ------------------------------------------- |
| Cluster     | Overall resource utilization and health     |
| Nodes       | CPU, memory and node status                 |
| Controllers | Deployment and workload state               |
| Containers  | Container-level resource usage and restarts |
| Logs        | Application and infrastructure telemetry    |

If monitoring is disabled, enable Container Insights from the portal or use:

```bash
az aks enable-addons \
  -g "$RG" \
  -n "$AKS" \
  --addons monitoring
```

This may create or attach a Log Analytics workspace and incur ingestion charges.

Container Insights uses Azure Monitor collection components to provide container monitoring.

#### Optional KQL demonstration

In the Logs section, when the `ContainerLogV2` table is populated:

```text
ContainerLogV2
| where PodNamespace == "training"
| project TimeGenerated, PodName, ContainerName, LogMessage
| order by TimeGenerated desc
| take 20
```

If logs have not arrived yet, generate a few application requests and continue with the live `kubectl logs` demonstration. Newly enabled monitoring can require additional collection time.

#### Lab 5 checkpoints

- Manually scaled the Order Management Application.
- CPU and memory metrics inspected.
- HPA created successfully.
- Controlled traffic generated.
- Automatic scaling observed.
- HPA test resources removed.
- Cluster Autoscaler settings explored.
- Azure monitoring explored.

## Lab 6 – Troubleshooting common AKS failures

**Duration: 20 minutes**

Do not deliberately break the main application used by the remaining Helm lab.

### Scenario 1 – ImagePullBackOff

A developer specifies an incorrect image tag.

Create a disposable Deployment with a deliberately nonexistent image version:

```bash
kubectl create deployment bad-image \
  --image="$LOGIN_SERVER/order-app:does-not-exist" \
  -n training
```

Check:

```bash
kubectl get pods -n training
```

Expected eventual status:

```text
ErrImagePull
```

Or:

```text
ImagePullBackOff
```

Copy the actual Pod name.

```bash
kubectl describe pod POD_NAME -n training
```

Look at Events.

#### Fix the application

```bash
kubectl set image deployment/bad-image \
  "*=$LOGIN_SERVER/order-app:v1" \
  -n training
kubectl rollout status deployment/bad-image -n training
```

Clean up:

```bash
kubectl delete deployment bad-image -n training
```

**Learning:** Verify repository, image tag, registry permissions and network connectivity before concluding that Kubernetes itself is broken.

### Scenario 2 – CrashLoopBackOff

Create a separate demonstration Deployment whose main process repeatedly exits with an error:

```bash
nano crash-demo.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: crash-demo
  namespace: training
spec:
  replicas: 1
  selector:
    matchLabels:
      app: crash-demo
  template:
    metadata:
      labels:
        app: crash-demo
    spec:
      containers:
        - name: demo
          image: busybox:1.36
          command: ["sh", "-c"]
          args:
            - "echo Application startup failed; exit 1"
```

Apply:

```bash
kubectl apply -f crash-demo.yaml
kubectl get pods -n training
```

View logs:

```bash
kubectl logs deployment/crash-demo -n training
```

Expected:

```text
Application startup failed
```

Inspect the Pod and restart count:

```bash
kubectl get pods -n training
```

After repeated failures, Kubernetes may show `CrashLoopBackOff`.

Remove the demo:

```bash
kubectl delete -f crash-demo.yaml
```

### Scenario 3 – Service selector mismatch

Create a disposable Service:

```bash
nano bad-service.yaml
```

Add:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bad-service
  namespace: training
spec:
  selector:
    app: wrong-name
  ports:
    - port: 80
      targetPort: 5000
```

Apply:

```bash
kubectl apply -f bad-service.yaml
```

Inspect:

```bash
kubectl describe service bad-service -n training
```

Expected: No usable endpoints.

Check the actual Pod labels:

```bash
kubectl get pods -n training --show-labels
```

Edit the Service:

```yaml
selector:
  app: order-app
```

Apply again:

```bash
kubectl apply -f bad-service.yaml
kubectl describe service bad-service -n training
```

Matching application endpoints should now appear.

Clean up:

```bash
kubectl delete -f bad-service.yaml
```

## Lab 7 – Create and deploy a custom Helm chart on AKS

**Duration: 35 minutes**

**Objective:** Package the existing Order Management Application deployment into a reusable Helm chart.

| Component           | Source                |
| ------------------- | --------------------- |
| AKS cluster         | Created earlier today |
| ACR                 | Created on Day 2      |
| Docker images       | Created on Day 1      |
| Deployment concepts | Days 2 and 3          |
| Service concepts    | Days 2 and 3          |
| ConfigMap           | Created earlier today |

Use `helm-demo` to isolate Helm releases from the existing `training` workloads.

A chart packages Kubernetes templates and values; a release is an installed chart instance. Helm renders manifests and manages release history. The chart version, app version and image tag are distinct.

### Step 1 – Install Helm on the Ubuntu VM

Check whether Helm is installed:

```bash
helm version
```

If unavailable, install Helm using the official Helm 4 installation script.

```bash
curl -fsSL -o get_helm.sh \
  https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-4
```

Review the downloaded script according to your organization's software installation policy.

```bash
chmod 700 get_helm.sh
./get_helm.sh
```

Verify:

```bash
helm version
```

The examples in this lab use commands common to Helm 3 and Helm 4. Helm 4 is the selected installation path for this training.

### Step 2 – Verify cluster connectivity

```bash
kubectl config current-context
```

Expected:

```text
aks-training
```

```bash
kubectl get nodes
```

Create a separate namespace:

```bash
kubectl create namespace helm-demo
```

### Step 3 – Explore the standard Helm chart skeleton

```bash
mkdir -p ~/day3-helm
cd ~/day3-helm
```

Generate a sample chart structure:

```bash
helm create sample-chart
```

Explore:

```bash
ls sample-chart
ls sample-chart/templates
```

### Step 4 – Create a minimal custom chart

```bash
mkdir -p order-chart/templates
cd order-chart
```

The project will contain:

```text
order-chart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    └── configmap.yaml
```

### Step 5 – Create Chart.yaml

```bash
nano Chart.yaml
```

Add:

```yaml
apiVersion: v2
name: order-chart
description: Order Management Application on AKS
type: application
version: 0.1.0
appVersion: "1.0"
```

The chart's `appVersion` does not automatically update the container image tag. That relationship must be explicitly defined by the templates or release configuration.

### Step 6 – Create values.yaml

```bash
nano values.yaml
```

Add:

```yaml
replicaCount: 1

image:
  repository: YOUR_LOGIN_SERVER/order-app
  tag: "v1"

appEnv: development

service:
  type: ClusterIP
  port: 80

resources:
  requests:
    cpu: 50m
    memory: 64Mi
  limits:
    cpu: 250m
    memory: 128Mi
```

Replace `YOUR_LOGIN_SERVER` with the actual ACR login server.

### Step 7 – Create the ConfigMap template

```bash
nano templates/configmap.yaml
```

Add:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ .Release.Name }}-config
data:
  APP_ENV: {{ .Values.appEnv | quote }}
```

### Step 8 – Create the Deployment template

```bash
nano templates/deployment.yaml
```

Add:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}
    spec:
      containers:
        - name: order-app
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: 5000
          env:
            - name: APP_ENV
              valueFrom:
                configMapKeyRef:
                  name: {{ .Release.Name }}-config
                  key: APP_ENV
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
          resources:
            requests:
              cpu: {{ .Values.resources.requests.cpu | quote }}
              memory: {{ .Values.resources.requests.memory | quote }}
            limits:
              cpu: {{ .Values.resources.limits.cpu | quote }}
              memory: {{ .Values.resources.limits.memory | quote }}
```

### Step 9 – Create the Service template

```bash
nano templates/service.yaml
```

Add:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ .Release.Name }}-service
spec:
  type: {{ .Values.service.type }}
  selector:
    app: {{ .Release.Name }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: 5000
```

The chart uses release-specific resource names, allowing us to deploy multiple independent application instances into the same namespace.

### Step 10 – Validate the chart

Return to the parent directory:

```bash
cd ~/day3-helm
```

Lint:

```bash
helm lint ./order-chart
```

Expected:

```text
1 chart(s) linted, 0 chart(s) failed
```

The linter may provide informational recommendations, such as an optional icon.

#### Render the chart without deploying it

```bash
helm template order-dev ./order-chart \
  -n helm-demo
```

Inspect the rendered ConfigMap, Deployment and Service.

`helm template` helps us inspect the manifests before sending them to Kubernetes. It does not create resources in the cluster.

### Step 11 – Install the Helm release

```bash
helm install order-dev ./order-chart \
  -n helm-demo \
  --wait \
  --timeout 5m
```

Command options:

| Argument        | Meaning                                     |
| --------------- | ------------------------------------------- |
| `helm install`  | Install an application release              |
| `order-dev`     | Release name                                |
| `./order-chart` | Local chart directory                       |
| `-n helm-demo`  | Target Kubernetes namespace                 |
| `--wait`        | Wait for relevant resources to become ready |

Expected output includes:

```text
NAME: order-dev
NAMESPACE: helm-demo
STATUS: deployed
REVISION: 1
```

### Step 12 – Verify Helm and Kubernetes resources

```bash
helm list -n helm-demo
kubectl get deployments,pods,services,configmaps \
  -n helm-demo
```

Expected resources include:

```text
deployment/order-dev
service/order-dev-service
configmap/order-dev-config
```

One running application Pod should be available.

### Step 13 – Access the Helm-deployed application

Run:

```bash
kubectl port-forward \
  service/order-dev-service \
  8085:80 \
  -n helm-demo
```

Keep this terminal open.

From another SSH session:

```bash
curl http://localhost:8085
```

Expected:

```text
Order Management Application - V1
Environment: development
```

For browser access, open an SSH tunnel from the laptop:

```bash
ssh -i docker-vm_key.pem \
  -L 8085:127.0.0.1:8085 \
  azureuser@PUBLIC_IP
```

Open Chrome:

```text
http://localhost:8085
```

Environment: development

Stop port forwarding with `Ctrl+C` before proceeding.

#### Lab 7 checkpoints

- Helm installed on Ubuntu VM.
- Standard chart structure explored.
- Custom Chart.yaml created.
- Default values.yaml configured.
- Deployment, Service and ConfigMap templates created.
- Chart lint and rendering successful.
- Helm release deployed.
- Application accessibility verified.

## Lab 8 – Helm upgrades, rollbacks and multiple environments

**Duration: 30 minutes**

### Activity A – Deploy the same chart with production configuration

#### Step 1 – Create a production values file

```bash
cd ~/day3-helm
nano values-prod.yaml
```

Add:

```yaml
replicaCount: 3

appEnv: production

image:
  tag: "v1"
```

Helm merges the provided overrides with the chart's default values.

#### Step 2 – Install a second release

```bash
helm install order-prod ./order-chart \
  -f values-prod.yaml \
  -n helm-demo \
  --wait \
  --timeout 5m
```

Verify:

```bash
helm list -n helm-demo
kubectl get deployments -n helm-demo
```

Expected:

```text
NAME         READY
order-dev    1/1
order-prod   3/3
```

#### Step 3 – Compare the two releases

Check the release configurations:

```bash
helm get values order-dev -n helm-demo --all
helm get values order-prod -n helm-demo --all
```

Access the production demonstration:

```bash
kubectl port-forward \
  service/order-prod-service \
  8086:80 \
  -n helm-demo
```

From another terminal:

```bash
curl http://localhost:8086
```

Expected:

```text
Order Management Application - V1
Environment: production
```

Stop port forwarding.

For real production isolation, separate namespaces, clusters, identities and security policies may be appropriate. These release names represent a training example, not a production security boundary.

### Activity B – Upgrade a Helm release

#### Step 1 – Create a version 2 override file

```bash
nano values-prod-v2.yaml
```

Add:

```yaml
replicaCount: 3

appEnv: production

image:
  tag: "v2"
```

#### Step 2 – Preview the new release configuration

```bash
helm template order-prod ./order-chart \
  -f values-prod-v2.yaml \
  -n helm-demo
```

Observe that the image tag is now `v2`.

#### Step 3 – Upgrade the production release

```bash
helm upgrade order-prod ./order-chart \
  -f values-prod-v2.yaml \
  -n helm-demo \
  --wait \
  --timeout 5m
```

Verify:

```bash
helm list -n helm-demo
```

Check rollout:

```bash
kubectl rollout status deployment/order-prod -n helm-demo
```

Verify the updated image:

```bash
kubectl describe deployment order-prod -n helm-demo
```

Access the application again through port forwarding.

```bash
kubectl port-forward \
  service/order-prod-service \
  8086:80 \
  -n helm-demo
```

From the second terminal:

```bash
curl http://localhost:8086
```

Expected:

```text
Order Management Application - V2
Environment: production
```

#### Step 4 – View Helm release history

```bash
helm history order-prod -n helm-demo
```

Example:

```text
REVISION   STATUS       CHART
1          superseded   order-chart-0.1.0
2          deployed     order-chart-0.1.0
```

The chart package version has not changed because only the supplied release values changed.

The image version has changed from `v1` to `v2`.

These are distinct versioning concepts.

### Activity C – Roll back the Helm release

Stop the previous port-forward session.

Assume that the production test identifies a defect in version 2.

```bash
helm rollback order-prod 1 \
  -n helm-demo \
  --wait \
  --timeout 5m
```

Check:

```bash
helm history order-prod -n helm-demo
```

Example:

```text
REVISION   STATUS
1          superseded
2          superseded
3          deployed
```

A rollback creates another Helm release revision rather than deleting the release history.

Access the application again.

Expected:

```text
Order Management Application - V1
Environment: production
```

#### Kubernetes rollback vs. Helm rollback

| Kubernetes Deployment rollback        | Helm rollback                                         |
| ------------------------------------- | ----------------------------------------------------- |
| `kubectl rollout undo`                | `helm rollback`                                       |
| Operates on a Deployment              | Operates on a Helm release                            |
| Restores a previous Pod template      | Restores a previous release configuration             |
| Does not manage other chart resources | Can restore multiple resources managed by the release |
| Kubernetes rollout history            | Helm release revision history                         |

Helm rollback does not automatically reverse database operations, restore deleted external data or undo every possible hook side effect.

#### Important production practice

Avoid manually modifying Helm-managed resources unless intentionally troubleshooting. Use the Helm chart and values as the primary source of configuration.

Also note that changing only the ConfigMap values in this minimal chart will not necessarily recreate application Pods when their environment variable references remain unchanged. For that specific change, restart the Deployment or introduce a configuration checksum annotation in a more advanced chart.

#### Lab 8 checkpoints

- Environment-specific values file created.
- Second release installed from the same chart.
- Different replica counts verified.
- Version 2 deployed using Helm upgrade.
- Helm revision history explored.
- Previous release restored using Helm rollback.
### Helm chart repositories and packaging

**Duration: 15 minutes, including final Helm revision**

In an enterprise environment, teams need to distribute reusable charts to other developers and deployment pipelines.

There are two common distribution approaches.

| Traditional Helm repository           | OCI registry                               |
| ------------------------------------- | ------------------------------------------ |
| Contains packaged charts and an index | Stores charts as OCI artifacts             |
| Uses Helm repository URLs             | Uses `oci://` registry references          |
| Common for public chart distribution  | Useful for enterprise registry integration |
| `helm repo add`                       | `helm registry login`                      |

Helm supports both chart repositories and OCI-based chart distribution.

#### Activity A – Explore a public Helm repository

```bash
helm repo add prometheus-community \
  https://prometheus-community.github.io/helm-charts
helm repo update
```

```bash
helm search repo prometheus-community/prometheus
```

Inspect the chart metadata:

```bash
helm show chart prometheus-community/prometheus
```

Inspect the chart only; do not install Prometheus.

#### Activity B – Package the custom chart

```bash
cd ~/day3-helm
helm package ./order-chart
```

Expected:

```text
order-chart-0.1.0.tgz
```

Verify:

```bash
ls -lh *.tgz
```

Inspect the package:

```bash
helm show chart order-chart-0.1.0.tgz
```

The archive is ready for distribution.

#### Optional extension – Store the Helm chart in ACR

The same ACR can store both Docker images and Helm charts as separate OCI artifacts.

Authenticate Helm using the current Azure CLI identity's temporary registry access token:

```bash
az acr login -n "$ACR" \
  --expose-token \
  --query accessToken \
  -o tsv | helm registry login "$LOGIN_SERVER" \
  --username 00000000-0000-0000-0000-000000000000 \
  --password-stdin
```

Push the packaged chart:

```bash
helm push order-chart-0.1.0.tgz \
  "oci://$LOGIN_SERVER/helm"
```

The resulting repository path should be:

```text
helm/order-chart
```

Verify the chart:

```bash
helm show chart \
  "oci://$LOGIN_SERVER/helm/order-chart" \
  --version 0.1.0
```

In Azure Portal → ACR → Repositories, inspect the chart repository alongside the existing application image repository.

This optional extension requires appropriate registry push permissions. If ABAC repository-scoped access is configured, ensure the identity can write to the new chart repository.
## Troubleshooting reference

### AKS creation and authentication

| Problem                  | Diagnostic                       | Resolution                                    |
| ------------------------ | -------------------------------- | --------------------------------------------- |
| Cluster creation fails   | Azure deployment error           | Check quota, SKU availability and permissions |
| kubectl unauthorized     | Azure login and kubeconfig       | Renew authentication                          |
| kubectl Forbidden        | Kubernetes or Azure RBAC         | Configure appropriate access                  |
| Wrong Kubernetes cluster | `kubectl config current-context` | Select correct context                        |
| ACR image pull denied    | `az aks check-acr`               | Verify kubelet identity permissions           |
| API Server unreachable   | Cluster access settings          | Check authorized IP ranges and networking     |

### Application deployment and operations

| Problem                             | Diagnostic                     | Resolution                                |
| ----------------------------------- | ------------------------------ | ----------------------------------------- |
| Pod Pending                         | `kubectl describe pod NAME`    | Check capacity and scheduling             |
| ImagePullBackOff                    | Pod events                     | Verify image, registry and identity       |
| CrashLoopBackOff                    | `kubectl logs NAME --previous` | Fix application startup                   |
| External IP pending                 | `kubectl describe svc NAME`    | Check Azure load balancer provisioning    |
| No Service endpoints                | `kubectl get endpointslices`   | Verify labels and readiness               |
| ConfigMap updated but app unchanged | Inspect environment injection  | Recreate Pods if needed                   |
| PVC Pending                         | `kubectl describe pvc NAME`    | Check StorageClass, consuming Pod and CSI |
| HPA metrics unknown                 | `kubectl top pods`             | Verify Metrics API and resource requests  |
| OOMKilled                           | `kubectl describe pod NAME`    | Review memory consumption and limits      |

### Helm

| Problem                                | Diagnostic                         | Resolution                                                        |
| -------------------------------------- | ---------------------------------- | ----------------------------------------------------------------- |
| Chart syntax error                     | `helm lint`                        | Correct YAML or template expressions                              |
| Unexpected configuration               | `helm template`                    | Inspect rendered manifests                                        |
| Existing release name                  | `helm list -A`                     | Upgrade existing release or choose another name                   |
| Kubernetes resource ownership conflict | Inspect existing resource metadata | Avoid sharing resource names with independently managed resources |
| Release failed                         | `helm status RELEASE`              | Check Kubernetes events and Pods                                  |
| Image pull failure                     | `kubectl describe pod`             | Correct image or ACR permissions                                  |
| Values not applied                     | `helm get values RELEASE --all`    | Verify the supplied values file                                   |
| Wrong namespace                        | `helm list -A`                     | Use the correct namespace                                         |
| Application unavailable after upgrade  | `helm history RELEASE`             | Diagnose and perform an appropriate rollback                      |

## End-of-lab cleanup

Keep resources if required for subsequent training. Otherwise, after confirming that these are your dedicated lab resources, remove the workloads and releases or ask the subscription administrator to remove the dedicated AKS cluster. Do not delete shared ACRs, resource groups or storage. Deleting a PVC may delete its backing disk.
