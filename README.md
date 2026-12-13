# home-ops

Kubernetes manifests for a self-hosted homelab cluster running on k3s.

## Cluster

All four are Lenovo ThinkCentre M75q Gen 2 tiny PCs (AMD Ryzen, x86_64).

| Node | Role | CPU | Cores / threads | RAM | Storage |
|------|------|-----|-----------------|-----|---------|
| homelab-server | control-plane | Ryzen 5 PRO 4650GE | 6 / 12 | 64 GB | 1 TB NVMe (Samsung 990 PRO) |
| homelab-worker1 | worker | Ryzen 3 5300GE | 4 / 8 | 32 GB | 512 GB NVMe (Samsung PM981a) |
| homelab-worker2 | worker | Ryzen 3 5300GE | 4 / 8 | 32 GB | 512 GB NVMe (Samsung PM981a) |
| homelab-worker3 | worker | Ryzen 7 PRO 4750GE | 8 / 16 | 32 GB | 512 GB NVMe (WD SN740) + 2 TB USB HDD (WD Green, file archive) |

Total: 22 cores / 44 threads, 160 GB RAM.

- **OS:** Ubuntu 24.04 LTS
- **K8s:** k3s v1.36.7, upgraded by system-upgrade-controller (`kubernetes/apps/system-upgrade`)
- **Ingress:** Traefik (k3s built-in, 2 replicas) with a Let's Encrypt wildcard certificate from cert-manager (Cloudflare DNS-01)
- **Monitoring:** kube-prometheus-stack, Grafana dashboards, alerts to Telegram (incl. Flux and disk SMART health); Gatus checks every site end to end (status page at `status.*`)
- **Storage:** Longhorn (3 copies of every volume, 4 for Postgres, Redis and n8n data), backed up to Cloudflare R2 daily + weekly; nightly encrypted Postgres dump to R2
- **Access:** all hostnames are home-network only (the router forwards no ports)
- **Domain:** kept out of git (`${SECRET_DOMAIN}`, see [Secrets](#secrets)), DNS at Cloudflare (see [DNS](#dns))

k3s settings that live on the server, not in git: `/etc/rancher/k3s/config.yaml` on homelab-server
contains only

```yaml
disable:
  - local-storage # k3s's local-path storage (unused since 2026-12-05; Longhorn is the only default)
# Nodes share container images with each other (k3s's built-in Spegel), so pods start
# faster after a power-on and don't depend on Docker Hub limits. Added 2026-12-13.
embedded-registry: true
```

For that, every node (server and workers) also has `/etc/rancher/k3s/registries.yaml`
(nodes reach each other on TCP 5001 and 6443):

```yaml
mirrors:
  "*": # every registry may be served by other nodes first
```

Rebuilding the server means recreating that file before starting k3s.

Every node (server and workers) also needs this in `/etc/multipath.conf`, added on 2026-12-12.
Without it, Ubuntu's multipathd can grab a Longhorn volume as it is attached to a node, and the
pod then hangs in `PodInitializing` with `mount failed: ... already mounted or mount point busy`
(see [docs/troubleshooting.md](docs/troubleshooting.md#longhorn)):

```
blacklist {
    device {
        vendor "IET"
        product "VIRTUAL-DISK"
    }
}
```

## DNS

Cloudflare DNS, free plan. Every record is **DNS only** (grey cloud): Cloudflare only answers
lookups and never proxies traffic.

| Record | Points to | Why |
|---|---|---|
| `*` (A) | private LAN IP of homelab-server | every app hostname (`n8n.`, `grafana.`, `hermes.` …) resolves to the server, which is always on; ServiceLB there forwards 80/443 to Traefik on the workers |
| `@` (TXT) | `v=spf1 -all` | the domain sends no email |
| `_dmarc` (TXT) | `v=DMARC1; p=reject; sp=reject; adkim=s; aspf=s` | mail claiming to be from the domain or a subdomain is rejected (anti-spoofing) |
| `_acme-challenge` (TXT, temporary) | created and removed by cert-manager | proves domain ownership for the wildcard certificate (DNS-01) |

- **Home-network only:** the names resolve to private addresses and the router forwards no
  ports, so the apps can't be reached from the internet. Opening a port on the router would
  change that for every app at once.
- **Don't switch on Cloudflare's proxy** (orange cloud): it can't reach private addresses.
- **Only the server is in DNS** (worker1 was removed 2026-12-06), so workers can be switched off
  at night without browsers hanging on a dead address. The server is the single entry point:
  if it is off, the apps can't be reached by name.
- **Sending email from the domain later** needs the SPF and DMARC records changed first.
- The cert-manager API token can only edit DNS records in this one zone (see [docs/secrets.md](docs/secrets.md)).

## Structure

```
kubernetes/
├── flux/cluster/                 # Flux entry point (bootstrap points here)
│   ├── flux-system/              # Flux components + GitRepository (generated)
│   └── ks.yaml                   # cluster-apps -> kubernetes/apps
│
└── apps/                         # One Flux Kustomization (ks.yaml) per app
    ├── namespace.yaml            # n8n-prod (prune disabled)
    ├── traefik/                  # HelmChartConfig (2 replicas) + default TLSStore (wildcard cert from cert-manager)
    ├── database/                 # Postgres + Redis (+ n8n-credentials.sops.yaml)
    ├── n8n-service/              # n8n main + worker, poppler  (n8n.*)
    ├── stirling-pdf/             # PDF toolkit  (pdf.*, NodePort 30001)
    ├── observability/            # Grafana      (grafana.*, NodePort 30002)
    │   └── gatus/                # Status page + site checks (status.*), finds Ingresses itself
    ├── filebrowser-quantum/      # File archive, FileBrowser Quantum on worker3 (archive.*)
    ├── ai/hermes/                # Hermes agent: Telegram + OpenRouter (hermes.*, NodePort 30003)
    └── longhorn-service/         # Longhorn UI ingress  (longhorn.*)
```

Each app folder holds a `ks.yaml` (the Flux Kustomization) and an `app/` folder with the manifests.

## Secrets

Secrets are encrypted with SOPS + age and decrypted by Flux in the cluster.
See [docs/secrets.md](docs/secrets.md). Never commit an unencrypted secret.

For status checks and fixes, see [docs/troubleshooting.md](docs/troubleshooting.md).
The domain and email addresses are kept in the encrypted `kubernetes/apps/cluster-secrets.sops.yaml`
and filled in by Flux (`${SECRET_DOMAIN}` etc. in the manifests).

## Checks

Every pull request runs two checks (`.github/workflows/validate.yaml`). Run them locally before pushing:

```bash
./scripts/check-secrets.sh       # no plaintext secrets: every *.sops.yaml value encrypted, no Secret manifests, no tokens/keys
./scripts/validate-manifests.sh  # every kustomization builds and passes Kubernetes/CRD schema validation (needs kubeconform)
```

