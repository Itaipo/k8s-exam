

## 1 Create the pod
    kubectl apply -f nginx-resolver.yaml

## 2 Expose it as a service
    kubectl expose pod nginx-resolver \
      --name=nginx-resolver-service \
      --port=80 \
      --target-port=80 \
      --type=ClusterIP

## 3 Look up the SERVICE by name and record output
    kubectl run dns-test \
      --image=busybox:1.28 \
      --rm -it --restart=Never \
      -- nslookup nginx-resolver-service \
      > /root/nginx-itaipollak.svc

## 4 Look up the POD by its DNS name, record output
    POD_IP=$(kubectl get pod nginx-resolver -o jsonpath='{.status.podIP}' | tr '.' '-')

    kubectl run dns-test-pod \
      --image=busybox:1.28 \
      --rm -it --restart=Never \
      -- nslookup ${POD_IP}.default.pod.cluster.local \
      > /root/nginx-itaipollak.pod