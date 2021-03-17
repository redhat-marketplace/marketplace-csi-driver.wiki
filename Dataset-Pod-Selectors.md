## Target specific pods

As seen in the [previous topic](https://github.com/redhat-marketplace/marketplace-csi-driver/wiki/Mount-Datasets), adding a dataset to a namespace will make it available to all pods in the namespace. Pod selectors allow us to target specific pods within a namespace for a given dataset. Pod selectors support both **`matchLabels`** and **`matchExpressions`**. The supported operators for matchExpressions are **`In, NotIn, Exists and DoesNotExist`**

In the sample below, we want dataset `com-avi-dep` to be made available only to pods that have both `tier` label with value `cache`, and `environment` label with either a value of `dev` or `test`
```
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: com-avi-dep
  namespace: test
spec:
  bucket: rhmccp-77a82d75-cd42-4f93-b4a6-42d23ffbf16a
  podSelectors:
    - matchLabels:
        "tier": "cache"
      matchExpressions:
      - key: environment
        operator: In
        values:
          - "dev"
          - "test"
```


## Example

Say we have the following Pods in `test` namespace:

```
apiVersion: v1
kind: Pod
metadata:
  name: pod1
  namespace: test
spec:
  containers:
    - name: nginx
      image: nginx
---
apiVersion: v1
kind: Pod
metadata:
  name: pod2
  namespace: test
  labels:
    test-label-1: valueA
    test-label-2: valueB
spec:
  containers:
    - name: nginx
      image: nginx
---
apiVersion: v1
kind: Pod
metadata:
  name: pod3
  namespace: test
  labels:
    test-label-1: valueC
    test-label-2: valueD
spec:
  containers:
    - name: nginx
      image: nginx
```

With MarketplaceDataset settings below, 
* Dataset `fortune-500-headquarters` will be made available to `pod2`
* Dataset `cms-medicare-charges` will be made available to both `pod2` and `pod3`
* No dataset will be mounted to `pod1`

```
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: fortune-500-headquarters
  namespace: test
spec:
  bucket: rhmccp-36eee7f7-21df-4748-b68e-ac0a55a1f887
  podSelectors:
    - matchLabels:
        "test-label-1": "valueA"
        "test-label-2": "valueB"
---
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: cms-medicare-charges
  namespace: test
spec:
  bucket: rhmccp-2f1cb8d0-442b-478f-8847-3d82f9f8144c
  podSelectors:
    - matchExpressions:
      - key: test-label-1
        operator: In
        values:
          - "valueA"
          - "valueC"
      - key: test-label-2
        operator: In
        values:
          - "valueB"
          - "valueD"
```