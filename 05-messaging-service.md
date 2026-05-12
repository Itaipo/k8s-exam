kubectl expose pod messaging \
      --name=messaging-service \
      --port=6379 \
      --target-port=6379 \
      --type=ClusterIP