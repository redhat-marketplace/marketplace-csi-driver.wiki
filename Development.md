## Prerequisites

1. Install operator-sdk

   https://sdk.operatorframework.io/docs/installation/

2. Install go-bindata
   ```
   go get -u github.com/go-bindata/go-bindata/...
   ```

3. Minikube or any k8s/openshift cluster

   https://minikube.sigs.k8s.io/docs/start/

## Testing

### Publish your changes to an image registry

**Set IMAGE_REGISTRY environment variable**

```
export IMAGE_REGISTRY=<your image registry>
```

**Publish changes**

Depending on the changes made, you will need to run one or more of the following steps:

> **Publish driver**

  Update `VERSION` in driver/Makefile.
  ```
  cd driver
  make docker-publish
  ```

> **Publish operator**

  Update `VERSION`, `BUNDLE_IMAGE_VERSION` and `DRIVER_IMAGE_VERSION` in operator/Makefile.

  _**note:** `DRIVER_IMAGE_VERSION` should match version from driver/Makefile_
  ```
  cd operator
  make docker-publish
  make bundle-push
  ```

### Deploy to minikube

> **Generate dev manifest**

  ```
  cd operator
  make devmanifest
  ```

> **Install operator**

  ```
  kubectl apply -f operator/deploy/dev-operator.yaml
  ```

> **Deploy CSI Driver**

  ```
  kubectl apply -f operator/config/samples/marketplace_v1alpha1_marketplacecsidriver.yaml
  ```

