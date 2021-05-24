Namespaces starting with `openshift-` and `kube-` are protected from automatic dataset mounting. Marketplace dataset operator will not automatically add dataset volumes to workloads in these namespaces.

If there is a need to mount dataset volume in a Pod in any of these namespaces, it can be done by updating Pod yaml to explicitly mount dataset volume. A sample pod yaml for this shown below:

```
apiVersion: v1
kind: Pod
metadata:
  name: csi-rhm-cos-nginx-manual
spec:
  containers:
    - name: <container-name>
      image: <container-image>
      volumeMounts:
        - mountPath: /var/redhat-marketplace/datasets
          name: rhm-datasets
          mountPropagation: HostToContainer
  volumes:
    - name: rhm-datasets
      persistentVolumeClaim:
        claimName: csi-rhm-cos-pvc
```
