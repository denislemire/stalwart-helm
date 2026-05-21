# Stalwart Helm Chart

Helm chart for [Stalwart](https://stalw.art/) mail and collaboration server on Kubernetes.

Based on the [official Kubernetes deployment guide](https://stalw.art/docs/cluster/orchestration/kubernetes/).

## Features

- StatefulSet with stable hostnames and PVCs per replica
- `config.json` ConfigMap (DataStore only)
- Secret-backed environment variables (`recoveryAdmin`, `extraEnvFromSecret`)
- HTTP Ingress (optional) for management / JMAP web
- Traefik `IngressRouteTCP` (optional) for SMTP, IMAP, and related mail ports
- Liveness and readiness probes on `/healthz/live` and `/healthz/ready`
- Optional Prometheus ServiceMonitor

## Install

```bash
helm repo add stalwart https://github.com/denislemire/stalwart-helm/releases/download/v0.1.0/  # or use OCI / local path
helm install mail ./stalwart-helm -f examples/minimal-rocksdb.yaml
```

From a local checkout:

```bash
helm install mail . -f examples/minimal-rocksdb.yaml
```

## Bootstrap

1. Install with `recoveryAdmin.enabled: true` and a strong password.
2. Port-forward the management listener: `kubectl port-forward svc/mail-stalwart 8080:8080`
3. Open `http://127.0.0.1:8080/admin` and complete the setup wizard.
4. Disable `recoveryAdmin` and upgrade once a permanent administrator exists.

See [Stalwart bootstrap documentation](https://stalw.art/docs/cluster/orchestration/kubernetes/#bootstrapping).

## External storage and OIDC

Blob store, search store, OIDC directories, and mail listener tuning are configured in the Stalwart database after install (WebUI or `stalwart-cli apply`). Pass store credentials via `extraEnvFromSecret` and reference them from declarative config.

## Traefik TCP mail

When fronting Stalwart with Traefik, enable `ingressRouteTcp` and define matching Traefik entryPoints with Proxy Protocol v2. See `examples/traefik-tcp-mail.yaml` and [Stalwart Traefik docs](https://stalw.art/docs/server/reverse-proxy/traefik/).

## Restricted Pod Security

For `restricted` namespaces, set `containerSecurityContext` with `NET_BIND_SERVICE` — see the commented block in `examples/traefik-tcp-mail.yaml` and the [Kubernetes doc](https://stalw.art/docs/cluster/orchestration/kubernetes/#restricted-pod-security-standards).

## Releases

Tagged releases publish a packaged chart artifact. See [GitHub Releases](https://github.com/denislemire/stalwart-helm/releases).

## License

Chart templates are provided as-is. Stalwart is licensed separately — see [stalwartlabs/stalwart](https://github.com/stalwartlabs/stalwart).
