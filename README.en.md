# K8s Practice

## What we did:
Pushed our Flask image to DockerHub
and deployed it on Kubernetes.

## Commands learned:
- docker login
- docker push username/image:v1
- kubectl apply -f deployment.yaml
- kubectl apply -f service.yaml
- kubectl get pods
- kubectl scale deployment flask-app --replicas=5
- kubectl delete pod <pod-name>
- kubectl logs <pod-name>
- kubectl exec -it <pod-name> -- bash
- kubectl delete -f deployment.yaml
