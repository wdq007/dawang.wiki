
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

### 4

```
kubectl exec -it -n kube-system etcd-dawang-unbuntu-01 -- etcd --version


export ENDPOINT=https://127.0.0.1:2379
ETCDCTL_API=3 etcdctl --endpoints $ENDPOINT  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key snapshot save  /var/lib/backup/etcd-snapshot.db

ETCDCTL_API=3 etcdctl --write-out=table snapshot status /var/lib/backup/etcd-snapshot.db

ETCDCTL_API=3 etcdctl --endpoints $ENDPOINT  --cacert=/etc/kubernetes/pki/etcd/ca.crt --cert=/etc/kubernetes/pki/etcd/server.crt --key=/etc/kubernetes/pki/etcd/server.key  snapshot restore /var/lib/backup/etcd-snapshot.db

```

### Extra

```
apt-mark unhold kubeadm && \
apt-get update && apt-get install -y kubeadm=1.20.1-00 --allow-downgrades && \
apt-mark hold kubeadm

apt-mark unhold kubelet kubectl && \
    apt-get update && apt-get install -y kubelet=1.20.1-00 kubectl=1.20.1-00 --allow-downgrades  && \
    apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet
```