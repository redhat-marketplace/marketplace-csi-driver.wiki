## Prerequisite

1. Create or get your pull secret from [Red Hat Marketplace](https://marketplace.redhat.com/en-us/documentation/clusters#get-pull-secret).

2. Create a Kubernetes secret in the openshift-redhat-marketplace namespace with the name `redhat-marketplace-pull-secret` and key `PULL_SECRET` with the value of the Red hat Marketplace Pull Secret.

```sh
# Replace ${PULL_SECRET} with your secret from Red Hat Marketplace
oc create secret generic redhat-marketplace-pull-secret -n  openshift-redhat-marketplace --from-literal=PULL_SECRET=${PULL_SECRET}
```

## Install

**Note:** Please follow namespace recommendations in the instructions below. This is mandatory for the CSI driver to work properly.

1. From Operator Hub in your cluster console, install the Red Hat Marketplace Dataset Operator in the **`openshift-operators`** namespace. Installation mode should be **`All namespaces on the cluster`**.

4. Create an instance of Marketplace CSIDriver in **`openshift-redhat-marketplace`** namespace. Use the default values in the form/yaml.