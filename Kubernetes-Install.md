# Installation


```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 10.197.34.67:6443 --token t2kfkt.st1d1ig34vpp4lue \
    --discovery-token-ca-cert-hash sha256:ffc00d2ac23e267d45429974739f02d5d5ab51956ac8c060e10ed9beefa97ee4 

```