---

# Deployments

### 1. Create a deployment called webapp with image nginx with 5 replicas

   1.1 Create the YAML:

       kubectl create deploy webapp --image=nginx --dry-run=client -o yaml > webapp.yaml

   1.2 Edit `webapp.yaml` and set:

       spec:
         replicas: 5

   Apply:

       kubectl apply -f webapp.yaml

### 2. Get the deployment rollout status
    kubectl rollout status deploy webapp

### 3. Get the replicaset created by this deployment
    kubectl get rs -l app=webapp

### 4. EXPORT the YAML of the replicaset and pods
    kubectl get rs   -l app=webapp -o yaml > webapp-rs.yaml
    kubectl get pods -l app=webapp -o yaml > webapp-pods.yaml

### 5. Delete the deployment and watch pods being deleted
    kubectl delete deploy webapp
    kubectl get pods -w

### 6. Create deployment with nginx:1.17.1 and container port 80

   6.1 Generate YAML:

       kubectl create deploy webapp --image=nginx:1.17.1 --dry-run=client -o yaml > webapp.yaml

   6.2 Edit `webapp.yaml` so `containers[0]` has a ports section:

       containers:
       - image: nginx:1.17.1
         name: nginx
         ports:
         - containerPort: 80

   Apply and verify:

       kubectl apply -f webapp.yaml
       kubectl describe deploy webapp | grep Image

### 7. Update deployment to image 1.17.4 and verify
    kubectl set image deploy webapp nginx=nginx:1.17.4
    kubectl rollout status deploy webapp
    kubectl describe deploy webapp | grep Image

### 8. Check rollout history
    kubectl rollout history deploy webapp

### 9. Undo to previous version (1.17.1) and verify
    kubectl rollout undo deploy webapp
    kubectl describe deploy webapp | grep Image

### 10. Update with wrong image 1.100 — verify something is wrong

   10.1 Break the deployment:

       kubectl set image deploy webapp nginx=nginx:1.100
       kubectl get pods       # ImagePullBackOff / ErrImagePull

   10.2 Undo to previous version:

       kubectl rollout undo deploy webapp
       kubectl get pods

   10.3 / 10.4 History of a specific revision:

       kubectl rollout history deploy webapp --revision=7

   10.5 Update to image `latest` and check history:

       kubectl set image deploy webapp nginx=nginx:latest
       kubectl rollout history deploy webapp

### 11. Autoscale: min 10, max 20, target CPU 85%
    kubectl autoscale deploy webapp --min=10 --max=20 --cpu-percent=85
    kubectl get hpa
    kubectl get deploy webapp     # replicas ramp up to 10

### 13. Clean the cluster
    kubectl delete hpa webapp
    kubectl delete deploy webapp

### 14. Create a job that runs 10 times sequentially

   14.1 Generate YAML:

       kubectl create job hello-job --image=busybox --dry-run=client -o yaml \
         -- echo "Hello I am from job" > hello-job.yaml

   14.2 Edit `hello-job.yaml` and add to `spec:`:

       spec:
         completions: 10
         parallelism: 1     # parallelism: 1 = one pod at a time = sequential

   Apply and verify:

       kubectl apply -f hello-job.yaml
       kubectl get jobs
       kubectl get pods -l job-name=hello-job