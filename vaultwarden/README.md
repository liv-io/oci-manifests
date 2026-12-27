# vaultwarden

## Index

- [About](#about)
- [Dependencies](#dependencies)
  - [Resources](#resources)
- [Deployment](#deployment)
  - [Bootstrap](#bootstrap)
    - [namespaces](#namespaces)
  - [Infra](#infra)
    - [traefik](#traefik)
  - [Apps](#apps)
    - [vaultwarden](#vaultwarden)
- [Commands](#commands)
- [License](#license)
- [Credits](#credits)
- [Appendix](#appendix)

## About

OCI manifest for `vaultwarden`.

## Dependencies

### Resources

|Name|Type|Version|
|:---|:---|:---|
|[local-path-provisioner](https://github.com/rancher/local-path-provisioner)|Kustomize|`0.0.39`|
|[traefik-helm-chart](https://github.com/traefik/traefik-helm-chart)|Helm|`43.4.0`|
|[vaultwarden](https://github.com/liv-io/oci-containers/tree/main/vaultwarden)|Container|`1.38.0-5`|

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
    name: vaultwarden
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -f ./bootstrap/namespaces.yaml
  kubectl apply --dry-run=server -f ./bootstrap/namespaces.yaml
  kubectl apply -f ./bootstrap/namespaces.yaml
  ```
### Infra

#### traefik

> [!NOTE]
> Instructions are located in the main [README.md](../README.md#traefik)

### Apps

#### vaultwarden

- Create manifest directory
  ```
  install --directory --mode=0755 ./apps/vaultwarden
  ```

- Patch upstream manifest
  ```
  cat <<EOF > ./apps/vaultwarden/kustomization.yaml
  EOF
  ```

- Render and apply manifest
  ```
  kubectl apply --dry-run=client -k ./apps/vaultwarden/
  kubectl apply --dry-run=server -k ./apps/vaultwarden/
  kubectl apply -k ./apps/vaultwarden/
  ```

- Validate deployment
  ```
  kubectl rollout status -n vaultwarden deployment/vaultwarden
  kubectl logs -n vaultwarden deployment/vaultwarden --tail=100
  ```

- Get `vaultwarden`
  ```
  curl --proto '=https' --tlsv1.3 --request GET --location https://vault.liv.io
  ```

## Commands

- Stop container
  ```
  kubectl scale deployment vaultwarden --replicas=0 -n vaultwarden
  ```

- Start container
  ```
  kubectl scale deployment vaultwarden --replicas=1 -n vaultwarden
  ```

- Inspect container
  ```
  kubectl exec -it -n vaultwarden deployment/vaultwarden -- ps -ef
  kubectl exec -it -n vaultwarden deployment/vaultwarden -- vaultwarden --version
  ```

- Show detailed description
  ```
  kubectl describe pod -n vaultwarden
  ```

- Inspect logs
  ```
  kubectl logs -n vaultwarden deployment/vaultwarden --tail=100 -f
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

- [vaultwarden](https://github.com/dani-garcia/vaultwarden)
