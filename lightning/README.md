# lightning

## Index

- [About](#about)
- [Dependencies](#dependencies)
  - [Resources](#resources)
- [Deployment](#deployment)
  - [Bootstrap](#bootstrap)
    - [namespaces](#namespaces)
  - [Infra](#infra)
    - [local-path-provisioner](#local-path-provisioner)
    - [traefik](#traefik)
  - [Apps](#apps)
    - [lightning](#lightning)
- [Commands](#commands)
- [License](#license)
- [Credits](#credits)
- [Appendix](#appendix)

## About

OCI manifest for `lightning`.

## Dependencies

### Resources

|Name|Type|Version|
|:---|:---|:---|
|[lightning](https://github.com/liv-io/oci-containers/tree/main/lightning)|Container|`26.12.-1`|
|[local-path-provisioner](https://github.com/rancher/local-path-provisioner)|Kustomize|`0.0.39`|
|[traefik-helm-chart](https://github.com/traefik/traefik-helm-chart)|Helm|`43.3.0`|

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
    name: lightning
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -f ./bootstrap/namespaces.yaml
  kubectl apply --dry-run=server -f ./bootstrap/namespaces.yaml
  kubectl apply -f ./bootstrap/namespaces.yaml
  ```

- Define lightning secrets
  ```
  kubectl create secret generic lightning-secrets --namespace=lightning --from-literal=BITCOIN_RPCPASSWORD="U-JL.FNdKEU9Vkc-g9AjLk9rrAH.svev" --dry-run=client -o yaml | kubectl apply -f -
  ```

### Infra

#### local-path-provisioner

> [!NOTE]
> Instructions are located in the main [README.md](../README.md#local-path-provisioner)

#### traefik

> [!NOTE]
> Instructions are located in the main [README.md](../README.md#traefik)

### Apps

#### lightning

- Create manifest directory
  ```
  install --directory --mode=0755 ./apps/lightning
  ```

- Patch upstream manifest
  ```
  cat <<EOF > ./apps/lightning/kustomization.yaml
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -k ./apps/lightning/
  kubectl apply --dry-run=server -k ./apps/lightning/
  kubectl apply -k ./apps/lightning/
  ```

- Validate deployment
  ```
  kubectl rollout status -n lightning deployment/lightning
  kubectl logs -n lightning deployment/lightning --tail=100
  ```

- Get `lightning` health
  ```
  curl --proto '=https' --tlsv1.3 --request GET --location https://lightning.liv.io
  ```

## Commands

- Stop container
  ```
  kubectl scale deployment lightning --replicas=0 -n lightning
  ```

- Start container
  ```
  kubectl scale deployment lightning --replicas=1 -n lightning
  ```

- Inspect container
  ```
  kubectl exec -it -n lightning deployment/lightning -- ps -ef
  kubectl exec -it -n lightning deployment/lightning -- lightning --version
  ```

- Show detailed description
  ```
  kubectl describe pod -n lightning
  ```

- Inspect logs
  ```
  kubectl logs -n lightning deployment/lightning --tail=100 -f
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

- [lightning](https://blockstream.com/lightning)
