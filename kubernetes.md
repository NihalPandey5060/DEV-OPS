# Kubernetes Practical Guide — Nihal's Cheat Sheet

## 1. Overall Workflow

Whenever deploying an application using Kubernetes:

1. Prepare application.
2. Build Docker image.
3. Start/check Kubernetes cluster.
4. Create Kubernetes YAML manifests.
5. Deploy application.
6. Verify Pods and Deployments.
7. Expose application using Service.
8. Access application.
9. Update application when code changes.
10. Rollback if something breaks.

### Architecture

```text
Application Code
      |
      v
Docker Image
      |
      v
Kubernetes Deployment
      |
      v
Pods (Containers)
      |
      v
Kubernetes Service
      |
      v
Access Application
```

## 2. Important Kubernetes Concepts

| Component | Purpose |
|---|---|
| Cluster | Kubernetes environment |
| Node | Machine running workloads |
| Pod | Smallest deployable Kubernetes unit |
| Deployment | Manages Pods and replicas |
| Service | Provides stable network access to Pods |
| ConfigMap | Stores application configuration |
| Secret | Stores sensitive configuration |
| Namespace | Organizes Kubernetes resources |
| Ingress | Manages external HTTP/HTTPS access |
| PVC | Requests persistent storage |

## 3. Step 1 — Check Kubernetes

Open PowerShell in your project directory.

```powershell
# Check Docker
docker version

# Check Kubernetes version
kubectl version

# Check active context
kubectl config current-context

# Check cluster information
kubectl cluster-info

# Check available nodes
kubectl get nodes
```

Expected result: Kubernetes cluster should be accessible and nodes should be Ready.

## 4. Step 2 — Build Docker Image

```powershell
# Build image
docker build -t nihal-portfolio:v1 .

# List images
docker images

# Run container locally (assuming application listens on port 80)
docker run -p 8080:80 nihal-portfolio:v1
```

Test application at:

`http://localhost:8080`

Stop the container with Ctrl+C.

Remember:

- Dockerfile = Instructions to build image.
- Image = Packaged application.
- Container = Running instance of image.

## 5. Step 3 — Create Kubernetes YAML Files

Project structure:

```text
nihal-portfolio/
│
├── Dockerfile
├── index.html
│
└── k8s/
    ├── deployment.yaml
    └── service.yaml
```

### A. deployment.yaml

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nihal-portfolio

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nihal-portfolio

  template:
    metadata:
      labels:
        app: nihal-portfolio

    spec:
      containers:
        - name: portfolio
          image: nihal-portfolio:v1
          imagePullPolicy: IfNotPresent

          ports:
            - containerPort: 80
```

What this does:

- Creates a Deployment.
- Runs 2 replicas.
- Uses the specified Docker image.
- Runs the application on container port 80.
- Uses labels to identify application Pods.

### B. service.yaml

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nihal-portfolio-service

spec:
  type: NodePort

  selector:
    app: nihal-portfolio

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

Important:

- `port`: Service port.
- `targetPort`: Application container port.
- `nodePort`: Port exposed on the node.
- `selector`: Identifies the Pods receiving traffic.

Ensure the container port matches your actual application.

## 6. Step 4 — Deploy Application

```powershell
# Create/update Deployment
kubectl apply -f k8s/deployment.yaml

# Create/update Service
kubectl apply -f k8s/service.yaml
```

What happens:

1. Kubernetes receives YAML configuration.
2. Deployment creates Pods.
3. Kubernetes schedules Pods on nodes.
4. Containers start.
5. Service discovers matching Pods.

Important command:

```powershell
kubectl apply -f <filename.yaml>
```

`apply` creates or updates resources.

## 7. Step 5 — Verify Deployment

Run these commands:

```powershell
# List deployments
kubectl get deployments

# List Pods
kubectl get pods

# List Services
kubectl get services

# List resources
kubectl get all

# Describe Deployment
kubectl describe deployment nihal-portfolio

# Check rollout status
kubectl rollout status deployment/nihal-portfolio
```

Expected results:

| Resource | Expected state |
|---|---|
| Deployment | Ready |
| Pods | Running |
| Service | Created |
| Rollout | Successfully completed |

## 8. Step 6 — Access Application

Use port forwarding:

```powershell
kubectl port-forward service/nihal-portfolio-service 8080:80
```

Open:

`http://localhost:8080`

Keep the PowerShell window running.

Alternatively, if NodePort is configured and accessible:

`http://localhost:30080`

## 9. Step 7 — Debugging Commands

When something goes wrong:

```powershell
# Check Pods
kubectl get pods

# Detailed Pod information
kubectl describe pod <pod-name>

# View Pod logs
kubectl logs <pod-name>

# Follow logs live
kubectl logs -f <pod-name>

# View recent events
kubectl get events --sort-by=.metadata.creationTimestamp

# Check Deployment logs
kubectl logs deployment/nihal-portfolio

# Watch Pods
kubectl get pods -w
```

### Common Pod States

| State | Meaning |
|---|---|
| Pending | Waiting for scheduling/resources |
| Running | Pod is running |
| CrashLoopBackOff | Container repeatedly crashes |
| ImagePullBackOff | Kubernetes cannot pull image |
| Completed | Container finished successfully |

## 10. Step 8 — Update Application

Suppose you modify your portfolio's HTML or CSS.

Build a new Docker image:

```powershell
docker build -t nihal-portfolio:v2 .
```

Update Deployment:

```powershell
kubectl set image deployment/nihal-portfolio portfolio=nihal-portfolio:v2
```

Check rollout:

```powershell
kubectl rollout status deployment/nihal-portfolio
```

Verify:

```powershell
kubectl get pods
kubectl rollout history deployment/nihal-portfolio
```

Note: This assumes your locally built image is accessible to your cluster. Remote clusters generally require pushing the image to a container registry.

## 11. Step 9 — Rollback

If the new application version breaks:

```powershell
# Check rollout history
kubectl rollout history deployment/nihal-portfolio

# Rollback to previous revision
kubectl rollout undo deployment/nihal-portfolio

# Verify rollback
kubectl rollout status deployment/nihal-portfolio
```

Rollback restores the previous Deployment revision.

## 12. Step 10 — Scaling

Increase application replicas:

```powershell
kubectl scale deployment nihal-portfolio --replicas=3
```

Verify:

```powershell
kubectl get deployments
kubectl get pods
```

Kubernetes should maintain 3 replicas.

## 13. Other Important Commands

| Task | Command |
|---|---|
| List Pods | `kubectl get pods` |
| List Deployments | `kubectl get deployments` |
| List Services | `kubectl get svc` |
| List Nodes | `kubectl get nodes` |
| Get all resources | `kubectl get all` |
| Inspect Deployment | `kubectl describe deployment nihal-portfolio` |
| Inspect Pod | `kubectl describe pod POD_NAME` |
| View logs | `kubectl logs POD_NAME` |
| Enter container | `kubectl exec -it POD_NAME -- sh` |
| Scale deployment | `kubectl scale deployment nihal-portfolio --replicas=3` |
| Restart deployment | `kubectl rollout restart deployment/nihal-portfolio` |
| Rollback | `kubectl rollout undo deployment/nihal-portfolio` |
| View history | `kubectl rollout history deployment/nihal-portfolio` |
| Delete Deployment | `kubectl delete deployment nihal-portfolio` |
| Delete Service | `kubectl delete service nihal-portfolio-service` |
| Delete YAML resources | `kubectl delete -f k8s/` |

## 14. Tomorrow's Practical Checklist

Execute in this sequence:

```powershell
# 1. Check cluster
kubectl cluster-info

# 2. Check nodes
kubectl get nodes

# 3. Build Docker image (if needed)
docker build -t nihal-portfolio:v1 .

# 4. Apply Deployment
kubectl apply -f k8s/deployment.yaml

# 5. Apply Service
kubectl apply -f k8s/service.yaml

# 6. Check Deployment
kubectl get deployments

# 7. Check Pods
kubectl get pods

# 8. Check Services
kubectl get svc

# 9. Check rollout
kubectl rollout status deployment/nihal-portfolio

# 10. Access application
kubectl port-forward service/nihal-portfolio-service 8080:80
```

## 15. Learning Roadmap

Learn these topics in order:

1. Pods
2. Deployments
3. Services
4. YAML manifests
5. ConfigMaps and Secrets
6. Namespaces
7. Volumes and PersistentVolumeClaims
8. Ingress
9. Liveness and Readiness Probes
10. Horizontal Pod Autoscaler (HPA)
11. Helm
12. Kubernetes networking and RBAC

## 16. Practical Exercises

Use `nihal-portfolio` as your learning project.

- [ ] Deploy portfolio using Deployment and Service.
- [ ] Run 2 replicas.
- [ ] Delete one Pod and observe Kubernetes recreate it.
- [ ] Scale deployment to 3 replicas.
- [ ] Modify application and deploy v2.
- [ ] Check rollout history.
- [ ] Rollback to v1.
- [ ] Experiment with ConfigMaps and Secrets.
- [ ] Learn Ingress.

### Most Important Concept: Self-Healing

Try:

```powershell
kubectl get pods
```

Copy one Pod name and delete it:

```powershell
kubectl delete pod <pod-name>
```

Now run:

```powershell
kubectl get pods -w
```

Observe Kubernetes create a replacement Pod.

This demonstrates Kubernetes self-healing: the Deployment controller continuously tries to maintain the desired number of replicas.

---

## Final Reminder

Don't memorize commands blindly.

Understand these five things:

1. **Pod** — Where your container runs.
2. **Deployment** — Manages Pods and replicas.
3. **Service** — Provides network access.
4. **YAML** — Defines the desired configuration.
5. **kubectl** — Communicates with Kubernetes.

The goal is to understand what you're deploying, how to verify it, and how to troubleshoot it independently.

**One practical exercise at a time.**
