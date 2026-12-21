# step-ca

## Index

- [About](#about)
- [Dependencies](#dependencies)
  - [Resources](#resources)
- [Deployment](#deployment)
  - [Bootstrap](#bootstrap)
    - [namespaces](#namespaces)
  - [Infra](#infra)
    - [local-path-provisioner](#local-path-provisioner)
  - [Apps](#apps)
    - [step-ca](#step-ca)
- [Commands](#commands)
- [License](#license)
- [Credits](#credits)
- [Appendix](#appendix)

## About

OCI manifest for `step-ca`.

## Dependencies

### Resources

|Name|Type|Version|
|:---|:---|:---|
|[local-path-provisioner](https://github.com/rancher/local-path-provisioner)|Kustomize|`0.0.39`|
|[step-ca](https://github.com/liv-io/oci-containers/tree/main/step-ca)|Container|`0.31.0-1`|

## Deployment

- Create GitOps repository
  ```
  git init -b main example-env
  cd ./example-env/
  ```

- Create GitOps directory structure
  ```
  install --directory --mode=0755 ./bootstrap ./apps ./infra
  ```

### Bootstrap

#### namespaces

- Create namespaces file
  ```
  cat <<EOF > ./bootstrap/namespaces.yaml
  apiVersion: v1
  kind: Namespace
  metadata:
    name: step-ca
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -f ./bootstrap/namespaces.yaml
  kubectl apply --dry-run=server -f ./bootstrap/namespaces.yaml
  kubectl apply -f ./bootstrap/namespaces.yaml
  ```
### Infra

#### local-path-provisioner

> [!NOTE]
> Instructions are located in the main [README.md](../README.md#local-path-provisioner)

### Apps

#### step-ca

- Create manifest directory
  ```
  install --directory --mode=0755 ./apps/step-ca
  ```

- Patch upstream manifest
  ```
  cat <<EOF > ./apps/step-ca/kustomization.yaml
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -k ./apps/step-ca/
  kubectl apply --dry-run=server -k ./apps/step-ca/
  kubectl apply -k ./apps/step-ca/
  ```

- Validate deployment
  ```
  kubectl rollout status -n step-ca deployment/step-ca
  kubectl logs -n step-ca deployment/step-ca --tail=100
  ```

## Commands

- Stop container
  ```
  kubectl scale deployment step-ca --replicas=0 -n step-ca
  ```

- Start container
  ```
  kubectl scale deployment step-ca --replicas=1 -n step-ca
  ```

- Inspect container
  ```
  kubectl exec -it -n step-ca deployment/step-ca -- ps -ef
  kubectl exec -it -n step-ca deployment/step-ca -- step-ca --version
  ```

- Show detailed description
  ```
  kubectl describe pod -n step-ca
  ```

- Inspect logs
  ```
  kubectl logs -n step-ca deployment/step-ca --tail=100 -f
  ```

- Get image versions
  ```
  kubectl get nodes -o json | jq -r '.items[].status.images[].names[]' | sort -u
  ```

## License

See `LICENSE` file for more information.

## Credits

See `CREDITS.md` file for more information.

## Appendix

- [Step CA](https://smallstep.com/docs/step-ca)
