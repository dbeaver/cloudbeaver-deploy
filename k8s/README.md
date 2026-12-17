## Cloudbeaver Helm chart for Kubernetes

#### Minimum requirements:

* Kubernetes >= 1.23
* 2 CPUs
* 4Gb RAM
* Linux or macOS as deploy host
* `git` and `kubectl` installed
* Helm and an ingress controller

#### Supported Ingress Controllers:

* **nginx** - F5 NGINX Ingress Controller OSS (default)
* **envoy** - Envoy Gateway (Gateway API)
* **haproxy** - HAProxy Ingress Controller  
* **alb** - AWS Application Load Balancer (for AWS EKS)

For AWS EKS specific deployment instructions, see [AWS EKS deployment guide](../AWS/aws-eks/README.md).


### Envoy Gateway

Install [Envoy Gateway](https://gateway.envoyproxy.io/docs/tasks/quickstart/) with its Helm chart (tested with v1.8.0).
The chart uses `sessionPersistence` in HTTPRoute, so the cluster needs the experimental-channel Gateway API CRDs. The Envoy Gateway Helm chart installs them. With standard-channel CRDs, the API server rejects or drops this field, and sticky sessions do not work.
Run `kubectl get gatewayclass`. Set `envoyGatewayClass` to the name of an accepted class with controller `gateway.envoyproxy.io/gatewayclass-controller`.

```yaml
ingressController: envoy
envoyGatewayClass: eg
```

The chart creates a Gateway, HTTPRoute and BackendTrafficPolicy instead of an Ingress. It ignores `ingressAnnotations`.
Point `cloudbeaverBaseDomain` to the Gateway address. For `httpScheme: https`, provide the certificate files in `httpsCertPath`. The Gateway redirects HTTP to HTTPS.
Envoy pins each session to a pod with the `cb-node-id` cookie for four days. The cookie stores the pod address, so scaling does not move existing sessions. If the pod is gone, Envoy picks another one and replaces the cookie. Envoy Gateway does not set the `Secure` attribute on this cookie.
Envoy supports WebSocket upgrades by default. The request and stream idle timeouts are one hour.

### F5 NGINX Ingress Controller

For `ingressController: nginx`, install [F5 NGINX Ingress Controller OSS](https://docs.nginx.com/nginx-ingress-controller/install/helm/), not the retired community `ingress-nginx`. The example uses controller 5.8.2 (Kubernetes 1.25 or later). Cookie affinity requires NGINX 1.29.6 or later. NGINX Plus is not required.

On a new cluster with the `nginx` class available, run:

```sh
helm install f5-nginx oci://ghcr.io/nginx/charts/nginx-ingress \
  --version 2.9.2 --namespace nginx-ingress --create-namespace
```

**Before upgrading from community ingress-nginx**, plan a maintenance window. The application chart does not replace the controller.

1. Install F5 with the command above and add `--set controller.ingressClass.name=f5-nginx`. Use a separate namespace if the old controller uses `nginx-ingress`.
2. Set `nginxIngressClass: f5-nginx` in the application values. [Translate custom annotations](https://docs.nginx.com/nginx-ingress-controller/install/migrate-ingress-nginx/) and controller settings. Do not reuse `nginx.ingress.kubernetes.io/*` annotations.
3. Upgrade the application chart. This moves the Ingress to F5 and stops the old controller from serving it. Check the Ingress events, TLS, WebSocket connections and `cb-node-id` cookie against the new load balancer with the application hostname.
4. Point DNS to the new load balancer. Keep the old controller until all its workloads have migrated. To roll back, restore the previous Helm release and DNS target.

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
  - Add an A record in your DNS hosting for a value of `cloudbeaverBaseDomain` variable with load balancer IP address.
  - If you set the *HTTPS* endpoint scheme, then create a valid TLS certificate for the domain endpoint `cloudbeaverBaseDomain` and place it into `k8s/ingressSsl`:  
    Certificate: `ingressSsl/fullchain.pem`  
    Private Key: `ingressSsl/privkey.pem`
- Deploy Cloudbeaver with Helm: `helm install cloudbeaver ./ --values ./values.yaml`

### Version update procedure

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

### Digital Ocean proxy configuration

For a managed DigitalOcean load balancer, enable PROXY protocol on both the load balancer and ingress controller. These settings do not apply to k3s ServiceLB (Klipper).

In the ingress controller Service annotations:

- `service.beta.kubernetes.io/do-loadbalancer-enable-proxy-protocol: "true"`
- `service.beta.kubernetes.io/do-loadbalancer-hostname: "cloudbeaverBaseDomain"`

In the F5 controller ConfigMap, set `proxy-protocol: "true"` and `real-ip-header: "proxy_protocol"`. Restrict `set-real-ip-from` to trusted load balancer source ranges. Coordinate both changes to avoid interrupting traffic.

### Real client IP

The example values disable forwarded-header processing (`forwardProxy: false`). After restricting backend access to trusted proxies and sanitizing incoming headers as described below, opt in through chart values:

```yaml
forwardProxy: true
ingressAnnotations: {}
```

`forwardProxy` sets `CLOUDBEAVER_APP_FORWARD_PROXY` on CloudBeaver. Set it to `false` to disable forwarded-header processing. Omitting it preserves the image/configuration default; old values files keep their previous behavior.

`ingressAnnotations` adds or overrides annotations for the selected controller without duplicate keys. For ALB, precedence is built-in annotations, then `aws.annotations`, then `ingressAnnotations`. For example:

```yaml
ingressController: alb
ingressAnnotations:
  alb.ingress.kubernetes.io/load-balancer-attributes: "idle_timeout.timeout_seconds=600,routing.http.xff_header_processing.mode=append"
```

The chart configures the application and its Ingress, not an external ingress controller or its Service. Configure that upstream separately:

| Traffic path | Required upstream configuration |
| --- | --- |
| k3s ServiceLB or source-preserving L4 LB → ingress | Preserve source IP; use `externalTrafficPolicy: Local` on the ingress controller's external Service where needed. Send traffic only to nodes with ready local ingress endpoints. |
| ALB → application | Forward `X-Forwarded-For` (ALB defaults to append mode). `externalTrafficPolicy: Local` does not recover the client IP from ALB connections. |
| ALB / trusted HTTP proxy → ingress | In the F5 controller ConfigMap, set `real-ip-header: "X-Forwarded-For"` and `real-ip-recursive: "true"`. Restrict `set-real-ip-from` to trusted upstream ranges. |
| NLB → ingress | For instance targets, preserve source IP and avoid Service SNAT (usually `Local`). For IP targets, check `preserve_client_ip.enabled` and network support. Alternatively, enable PROXY protocol v2 on both NLB and ingress. |

**Trust boundary:** enable `forwardProxy` only when backend access is restricted to trusted proxies (network policy/firewall/security groups). The chart does not enforce this restriction. The first trusted HTTP proxy must remove client-supplied `Forwarded` and `X-Forwarded-*` headers and construct authoritative values; subsequent proxies must trust only known upstreams. ALB append mode alone does not sanitize a forged leading `X-Forwarded-For` entry: use a sanitizing trusted edge if clients can supply these headers. Never trust arbitrary source CIDRs. If the upstream has already lost the IP without forwarding it, the chart cannot recover it.

After deployment, make a fresh request/session and compare the expected public client IP with ingress access logs and application audit/session records (QM where available). A node/pod address indicates source-IP loss upstream. Also verify that forged forwarded headers do not change the recorded IP and that direct backend access is blocked.
