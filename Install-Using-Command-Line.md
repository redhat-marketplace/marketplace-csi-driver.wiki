## Prerequisite

1. Create or get your pull secret from [Red Hat Marketplace](https://marketplace.redhat.com/en-us/documentation/clusters#get-pull-secret).

2. Create a Kubernetes secret in the openshift-redhat-marketplace namespace with the name `redhat-marketplace-pull-secret` and key `PULL_SECRET` with the value of the Red hat Marketplace Pull Secret.

```sh
# Replace ${PULL_SECRET} with your secret from Red Hat Marketplace
oc create secret generic redhat-marketplace-pull-secret -n  openshift-redhat-marketplace --from-literal=PULL_SECRET=${PULL_SECRET}
```

## Install

1. Install operator

   ```sh
   oc apply -f https://raw.githubusercontent.com/redhat-marketplace/marketplace-csi-driver/main/deploy/subscription.yaml
   ```

2. Verify operator install completed

   ```sh
   oc get csvs -n openshift-operators | grep "Red Hat Marketplace Dataset Operator"
   ```

   You should see dataset operator with *PHASE* `Succeeded`, for example:
   ```sh
   NAME                      DISPLAY                                VERSION   REPLACES   PHASE
   dataset-operator.v1.0.1   Red Hat Marketplace Dataset Operator   1.0.1                Succeeded
   ```

3. Install driver

   ```sh
   oc apply -f https://raw.githubusercontent.com/redhat-marketplace/marketplace-csi-driver/main/deploy/csidriver.yaml
   ```

4. Verify driver install completed

   ```sh
   oc get marketplacecsidrivers -n openshift-redhat-marketplace
   ```

   You should see both `True` for both `INSTALL_STATUS` and `DRIVER_STATUS`
   ```sh
   NAME                   INSTALL_STATUS   DRIVER_STATUS
   marketplacecsidriver   True             True
   ```
