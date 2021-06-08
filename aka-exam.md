
###  1 RBAC

https://blog.csdn.net/u011127242/article/details/113962123

```

kubectl create clusterrole  deployment-clusterrole   --verb=create --resource=Deployment,Statefulset,Daemonset --dry-run-client -o yaml >deployment-clusterrole.yaml

kubectl create namespace app-team1  --dry-run=client -o yaml > app-team1.yaml

kubectl create serviceaccount  cicd-token -n app-team1 --dry-run=client -o yaml > cicd-token.yaml

kubectl create clusterrolebinding deployment-clusterrolebinding --clusterrole=deployment-clusterrole --serviceaccount=app-team1:cicd-token --dry-run=client -o yaml > deployment-clusterrolebinding.yaml

```

### 2 

https://blog.csdn.net/u011127242/article/details/113962210
```
kubectl cordon dawang-ubuntu-03 
kubectl drain dawang-ubuntu-03  --ignore-daemonsets --delete-local-data --force

```