## Unit tests

Switch to project folder `driver` or `operator` and run `make test`

## E2E tests

E2E tests require that you are connected to an OpenShift/K8s cluster with the [operator deployed](https://github.com/redhat-marketplace/marketplace-csi-driver/wiki/Development#deploy-to-minikube). Switch to `operator` folder and run `make teste2e`

## Testing with OLM 

You will need [opm](https://docs.openshift.com/container-platform/4.6/cli_reference/opm-cli.html) installed.
_Note: you do not need podman if you have docker_

### Create catalog image using opm

```
opm index add --bundles <YOUR_REGISTRY>/marketplace-dataset-operator-manifest:<VERSION> --tag <YOUR_REGISTRY>/my-catalog:<CATALOG_VERSION> 
```

OR, if you are using docker instead of podman

```
opm index add --bundles <YOUR_REGISTRY>/marketplace-dataset-operator-manifest:<VERSION> --tag <YOUR_REGISTRY>/my-catalog:<CATALOG_VERSION> -c docker
```

### Add catalog source to your OpenShift cluster

```
apiVersion: operators.coreos.com/v1alpha1
kind: CatalogSource
metadata:
  name: my-test-catalog
  namespace: openshift-marketplace
spec:
  sourceType: grpc
  image: <YOUR_REGISTRY>/my-catalog:<CATALOG_VERSION>
```

It may take a minute for the new catalog to take effect. Once ready, you should be able to install the development version of the operator from OperatorHub.


