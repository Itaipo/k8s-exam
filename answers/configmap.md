# ConfigMap

### 1. Create config.txt with two key-value pairs and verify
    cat >> config.txt << EOF
    key1=value1
    key2=value2
    EOF
    cat config.txt

### 2. Create configmap `keyvalcfgmap` from the file and verify
    kubectl create configmap keyvalcfgmap --from-env-file=config.txt
    kubectl get cm keyvalcfgmap
    kubectl describe cm keyvalcfgmap

### 3. Create an nginx pod loading env from the configmap, verify, then delete

   3.1 Generate the pod YAML:

       kubectl run nginx --image=nginx --restart=Never --dry-run=client -o yaml > nginx-pod.yml

   3.2 Edit `nginx-pod.yml` so `containers[0]` has an `envFrom` block:

       containers:
       - image: nginx
         name: nginx
         envFrom:
         - configMapRef:
             name: keyvalcfgmap

   3.3 Apply, verify env vars inside the pod, then delete:

       kubectl apply -f nginx-pod.yml
       kubectl exec nginx -- printenv | grep -E '^key[12]='
       # expected:
       #   key1=value1
       #   key2=value2
       kubectl delete pod nginx