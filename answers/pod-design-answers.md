
### 1. Get pods with label information
    kubectl get pods --show-labels

### 2. Create 5 nginx pods (2 env=prod, 3 env=dev)
    kubectl run nginx-prod-1 --image=nginx --labels=env=prod
    kubectl run nginx-prod-2 --image=nginx --labels=env=prod
    kubectl run nginx-dev-1  --image=nginx --labels=env=dev
    kubectl run nginx-dev-2  --image=nginx --labels=env=dev
    kubectl run nginx-dev-3  --image=nginx --labels=env=dev

### 3. Verify all pods are created with correct labels
    kubectl get pods --show-labels

### 4. Get pods with label env=dev
    kubectl get pods -l env=dev

### 5. Get pods with label env=dev and also output the labels
    kubectl get pods -l env=dev --show-labels

### 6. Get pods with label env=prod
    kubectl get pods -l env=prod

### 7. Get pods with label env=prod and also output the labels
    kubectl get pods -l env=prod --show-labels

### 8. Get pods with label env
    kubectl get pods -l env

### 9. Get pods with labels env=dev and env=prod
    kubectl get pods -l 'env in (dev,prod)'

### 10. Get pods with labels env=dev and env=prod and output the labels
    kubectl get pods -l 'env in (dev,prod)' --show-labels

### 11. Change the label for one of the pods to env=uat and verify
    kubectl label pod nginx-dev-3 env=uat --overwrite
    kubectl get pods --show-labels

### 12. Remove the labels from the pods we created and verify
    kubectl label pod nginx-prod-1 nginx-prod-2 nginx-dev-1 nginx-dev-2 nginx-dev-3 env-
    kubectl get pods --show-labels

### 13. Add the label app=nginx for all the pods and verify
    kubectl label pods --all app=nginx
    kubectl get pods --show-labels

### 14. Get all the nodes with labels
    kubectl get nodes --show-labels

### 15. Label the worker node nodeName=nginxnode
    kubectl label node <worker-node-name> nodeName=nginxnode

### 16. Pod scheduled on the worker via nodeSelector — add nodeSelector to the given YAML

```yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: nginx
  name: nginx
spec:
  nodeSelector:
    nodeName: nginxnode
  containers:
  - image: nginx
    name: nginx
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Never
status: {}
```

Apply:

    kubectl apply -f nginx.yaml

### 17. Verify pod is scheduled on the right node — fix if not
    kubectl get pod nginx -o wide
    # if Pending, nodeSelector is immutable on a running pod:
    kubectl delete pod nginx
    kubectl apply -f nginx.yaml

### 18. Verify the pod nginx has the label
    kubectl get pod nginx --show-labels