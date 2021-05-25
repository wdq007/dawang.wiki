

## Implement etcd backup and restore


```
kubectl exec -it -n kube-system etcd-dawang-ubuntu-01 -- etcd --version
```

```

ETCDCTL_API=3 etcdctl --endpoints $ENDPOINT snapshot save snapshotdb

ETCDCTL_API=3 etcdctl --write-out=table snapshot status snapshotdb

```