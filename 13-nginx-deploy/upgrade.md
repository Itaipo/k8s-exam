

## 1. Apply the initial deployment (nginx:1.16)
    kubectl apply -f nginx-deploy.yaml

## 2. Upgrade to nginx:1.17 with a rolling update
    kubectl set image deploy nginx-deploy nginx=nginx:1.17

## 3. Record the change in the rollout history
    kubectl annotate deploy nginx-deploy \
      kubernetes.io/change-cause="Upgrade nginx to 1.17" \
      --overwrite

## 4. Verify the rollout
    kubectl rollout status deploy nginx-deploy
    kubectl rollout history deploy nginx-deploy

