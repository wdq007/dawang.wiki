
Check upgrade version

```
bob@dawang-ubuntu-01:~$ apt-cache madison kubeadm
kubeadm |  1.21.1-00 | https://apt.kubernetes.io kubernetes-xenial/main amd64 Packages
kubeadm |  1.20.7-00 | https://apt.kubernetes.io kubernetes-xenial/main amd64 Packages
kubeadm | 1.19.11-00 | https://apt.kubernetes.io kubernetes-xenial/main amd64 Packages

```

upgrade kubeadm on all nodes 

```
# replace x in 1.21.x-00 with the latest patch version
sudo apt-mark unhold kubeadm && \
sudo apt-get update && sudo apt-get install -y --allow-downgrades kubeadm=1.21.1-00 && \
sudo apt-mark hold kubeadm
-
# since apt-get version 1.1 you can also use the following method
sudo apt-get update && \
sudo apt-get install -y --allow-change-held-packages kubeadm=1.21.1-00
```

```
kubeadm version
# on control panel
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.21.1
# On nodes
sudo kubeadm upgrade node   
```
update network

- update flannel

upgrade kubelet
```
# upgrade kubelet 
# On all nodes
kubectl drain dawang-ubuntu-01 --ignore-daemonsets
kubectl drain dawang-ubuntu-02 --ignore-daemonsets
kubectl drain dawang-ubuntu-03 --ignore-daemonsets

sudo apt-mark unhold kubelet kubectl && \
sudo apt-get update && sudo apt-get install -y kubelet=1.21.1-00 kubectl=1.21.1-00 && \
sudo apt-mark hold kubelet kubectl

sudo systemctl daemon-reload
sudo systemctl restart kubelet

kubectl uncordon dawang-ubuntu-01
kubectl uncordon dawang-ubuntu-02
kubectl uncordon dawang-ubuntu-03

```

check status
```
kubectl get nodes
```

## Update OS

```
# Hold kubernetes from upgrading
sudo apt-mark hold kubeadm kubelet kubectl

# Upgrade node
kubectl drain dawang-ubuntu-02 --ignore-daemonsets
sudo apt update && sudo apt upgrade -y # Be careful about container runtime (e.g., docker) upgrade.

# Reboot node if necessary
sudo reboot

# Make worker node reschedulable
kubectl uncordon dawang-ubuntu-02 

```
