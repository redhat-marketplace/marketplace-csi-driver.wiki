## Target specific pods

As seen in the [previous topic](https://github.com/redhat-marketplace/marketplace-csi-driver/wiki/Mount-Datasets), adding a dataset to a namespace will make it available to all pods in the namespace. Pod selectors allow us to target specific pods within a namespace for a given dataset. Pod selectors support both **`matchLabels`** and **`matchExpressions`**. The supported operators for matchExpressions are **`In, NotIn, Exists and DoesNotExist`**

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
