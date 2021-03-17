The following sections apply only to datasets purchased from Red Hat Marketplace. Mounting will not work if you do not have an active subscription for a dataset.

## Automatic mounting of datasets

Coming soon! You will be able to mount datasets from [Red Hat Marketplace dataset subscriptions page](https://marketplace.redhat.com/en-us/workspace/datasets)

## Manual mounting of datasets

Use **MarketPlaceDataset** Custom Resource to set up entitled datasets.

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
* `BUCKET_NAME` is dataset bucket name 

Note:
`BUCKET_NAME` is `editionId` parameter from URL in Red Hat Marketplace Purchase page. 

**Example:**

Commercial Aviation Departures dataset has URL:
```
https://marketplace.redhat.com/commerce/configure?offeringId=9b9ca1f5f1cbef641586bd31bcead44d&editionId=rhmccp-77a82d75-cd42-4f93-b4a6-42d23ffbf16a
```
To mount this dataset, we will use `rhmccp-77a82d75-cd42-4f93-b4a6-42d23ffbf16a` as `BUCKET_NAME`.

If we apply the yaml below, Commercial Aviation Departures datasets will be mounted under `var/redhat-marketplace/datasets/com-avi-dep` folder in all pods in the `test` namespace

```
apiVersion: marketplace.redhat.com/v1alpha1
kind: MarketplaceDataset
metadata:
  name: com-avi-dep
  namespace: test
spec:
  bucket: rhmccp-77a82d75-cd42-4f93-b4a6-42d23ffbf16a
```
