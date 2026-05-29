# K8s Mustahkamlash

## Nima qildik:
O'z Flask image imizni DockerHub ga push qildik
va Kubernetes da ishga tushirdik.

## O'rganilgan buyruqlar:
- docker login
- docker push username/image:v1
- kubectl apply -f deployment.yaml
- kubectl apply -f service.yaml
- kubectl get pods
- kubectl scale deployment flask-app --replicas=5
- kubectl delete pod <pod-nomi>
- kubectl logs <pod-nomi>
- kubectl exec -it <pod-nomi> -- bash
- kubectl delete -f deployment.yaml
