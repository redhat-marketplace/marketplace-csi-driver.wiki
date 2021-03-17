## Automatic mounting of datasets

Coming soon! You will be able to mount datasets from [Red Hat Marketplace dataset subscriptions page](https://marketplace.redhat.com/en-us/workspace/datasets)

## Manual mounting of datasets

Use MarketPlaceDataset Custom Resource to set up entitled datasets.

```yaml
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: <DATASET_NAME>
  namespace: <NAMESPACE>
spec:
  bucket: <BUCKET_NAME>
```

* `DATASET_NAME` will be the folder name where dataset bucket will be mounted
* `NAMESPACE` namespace for dataset resource
* `BUCKET_NAME` is dataset bucket name _(Note: this is usually the edition Id)_

**Example:**
```
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: us-labor-stats
  namespace: test
spec:
  bucket: rhmccp-ae4ac7b9-38e6-4c5f-8e5b-566b7cfed37d
```

Bucket `rhmccp-ae4ac7b9-38e6-4c5f-8e5b-566b7cfed37d` will be mounted as `var/redhat-marketplace/datasets/us-labor-stats` folder in all pods in the `test` namespace
