## Cloudbeaver Helm chart for Kubernetes

#### Minimum requirements:

* Kubernetes >= 1.23
* 2 CPUs
* 4Gb RAM
* Linux or macOS as deploy host
* `git` and `kubectl` installed
* Helm and the controller you select below

#### Supported Ingress Controllers:

Install one controller and set `ingressController` in `values.yaml` to match it:

* **nginx** (default) - [F5 NGINX Ingress Controller OSS](https://docs.nginx.com/nginx-ingress-controller/install/helm/) with NGINX 1.29.6 or later. Set its class in `nginxIngressClass`.
* **haproxy** - [HAProxy Ingress](https://haproxy-ingress.github.io/docs/getting-started/), or the built-in router on [OpenShift](#openshift-deployment).
* **envoy** - [Envoy Gateway](https://gateway.envoyproxy.io/docs/tasks/quickstart/) with the experimental Gateway API CRDs. Set its class in `envoyGatewayClass`. `ingressAnnotations` do not apply.
* **alb** - [AWS Load Balancer Controller](../AWS/aws-eks/README.md).

To install the default controller:

```sh
helm install f5-nginx oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 --namespace nginx-ingress --create-namespace \
  --set-string controller.config.entries.http2=true
```

### User and permissions changes

Starting from CloudBeaver v25.0 process inside the container now runs as the ‘dbeaver’ user (‘UID=8978’), instead of ‘root’.  
If a user with ‘UID=8978’ already exists in your environment, permission conflicts may occur.  
Additionally, the default Docker volumes directory’s ownership has changed.  
Previously, the volumes were owned by the ‘root’ user, but now they are owned by the ‘dbeaver’ user (‘UID=8978’).  

### How to run services
- Clone this repo from GitHub: `git clone https://github.com/dbeaver/cloudbeaver-deploy`
- `cd cloudbeaver-deploy/k8s`
- `cp ./values.yaml.example ./values.yaml`
- Edit chart values in `values.yaml` (use any text editor)
- You must set the `cloudbeaver_db_password` variable before deploying the cluster. The database password is empty by default and the deployment will fail without it.
- Configure domain and SSL certificate (optional)
  - Point `cloudbeaverBaseDomain` to the load balancer. For Envoy, use the Gateway address after deployment.
  - If you set the *HTTPS* endpoint scheme, then create a valid TLS certificate for the domain endpoint `cloudbeaverBaseDomain` and place it into `k8s/ingressSsl`:  
    Certificate: `ingressSsl/fullchain.pem`  
    Private Key: `ingressSsl/privkey.pem`
- Deploy Cloudbeaver with Helm: `helm install cloudbeaver ./ --values ./values.yaml`

### Version update procedure

**If you use community `ingress-nginx`:** [migrate to F5](https://docs.nginx.com/nginx-ingress-controller/install/migrate-ingress-nginx/) or another controller first. For F5, replace `nginx.ingress.kubernetes.io/*` keys in `ingressAnnotations` with [`nginx.org/*` keys](https://docs.nginx.com/nginx-ingress-controller/configuration/ingress-resources/advanced-configuration-with-annotations/). F5 rejects the whole Ingress if one value is invalid.

Keep your existing `values.yaml` and database PVC. Do not copy the new `values.yaml.example` over it. The example selects PostgreSQL 18 for new installations; a chart without `postgres.image` keeps PostgreSQL 13. Changing the image does not migrate an existing database.

1. Change directory to `cloudbeaver-deploy/k8s`.
2. Update your deployment files:
   - Fetch the latest changes: `git fetch`.
   - Switch to the deployment branch or exact Git tag, for example `git checkout 26.3.0`.
3. For stable releases starting with 26.3, set `cloudbeaver.imageTag` to `"26.3"` in `values.yaml` to follow that release line, or use a full tag such as `"26.3.0.1"` to pin an exact release. `26.3` is an image tag, not a Git ref. Set `cloudbeaver.pullPolicy` to `Always` for a rolling tag. Keep `ea` for Early Access.
4. Upgrade the cluster: `helm upgrade cloudbeaver ./ --values ./values.yaml`.

Run the Helm upgrade even if the rolling tag hasn’t changed. The chart replaces the CloudBeaver pods so they pull the current image.

### OpenShift deployment

You need additional configuration changes

- In `values.yaml` change the `ingressController` value to `haproxy`
- Add security context  
  Uncomment the following lines in `cloudbeaver.yaml` files in [templates/deployment](templates/deployment):
    ```yaml
          # securityContext:
          #     runAsUser: 1000
          #     runAsGroup: 1000
          #     fsGroup: 1000
          #     fsGroupChangePolicy: "Always"
    ```

The chart detects OpenShift automatically. If you run `helm template` without a cluster, add `--api-versions route.openshift.io/v1`.

### Digital Ocean proxy configuration

For a managed DigitalOcean load balancer, enable PROXY protocol on both the load balancer and ingress controller. These settings do not apply to k3s ServiceLB (Klipper).

In the ingress controller Service annotations:

- `service.beta.kubernetes.io/do-loadbalancer-enable-proxy-protocol: "true"`
- `service.beta.kubernetes.io/do-loadbalancer-hostname: "cloudbeaverBaseDomain"`

In the F5 controller ConfigMap, set `proxy-protocol: "true"`, `real-ip-header: "proxy_protocol"` and `set-real-ip-from` to the load balancer ranges.

### Real client IP

Set `forwardProxy: true` to read the client IP from forwarded headers. The example values disable it. If you omit it, the image default applies.

**Enable it only if** clients cannot bypass your trusted proxies, and the first proxy overwrites client-supplied `Forwarded` and `X-Forwarded-*` headers. Otherwise, clients can forge their IP.

| Controller | Client-supplied headers |
| --- | --- |
| `nginx` | Not removed by default. Apply the settings below. |
| `haproxy` | Replaced. On OpenShift behind a trusted HTTP proxy, set `haproxy.router.openshift.io/set-forwarded-headers: "append"`. |
| `envoy` | Replaced. Behind another HTTP proxy, the client IP is lost. |
| `alb` | ALB appends to `X-Forwarded-For`. Remove forged values before ALB. |

For F5 as the first proxy, set `controller.enableSnippets=true` and the ConfigMap key `disable-forwarded-headers: "true"` in the F5 chart. Both affect every Ingress of the controller. Then set in `values.yaml`:

```yaml
forwardProxy: true
ingressAnnotations:
  nginx.org/proxy-set-headers: "X-Forwarded-For: ${remote_addr},X-Forwarded-Host: ${host},X-Forwarded-Port: ${server_port},X-Forwarded-Proto: ${scheme},Forwarded:"
```

If a load balancer or proxy is in front of the controller:

- **Network load balancer:** preserve the source IP (`externalTrafficPolicy: Local` on the controller Service), or enable PROXY protocol on both sides.
- **HTTP proxy before F5:** in the F5 ConfigMap, set `real-ip-header: "X-Forwarded-For"`, `real-ip-recursive: "true"` and `set-real-ip-from` to the proxy ranges.
- **TLS ends at that proxy:** also set `nginx.org/ssl-redirect: "false"` and `nginx.org/redirect-to-https: "true"` in `ingressAnnotations` to avoid a redirect loop.

`ingressAnnotations` adds or overrides annotations on the chart's Ingress resources. For ALB, it also overrides `aws.annotations`. After deployment, send a request with a forged `X-Forwarded-For` and check the IP the application records.
