# Troubleshooting

Flux applies `main` on its own within ~1–2 minutes of a merge. Nothing needs to be run
on the server for normal changes. These commands are for checking and fixing.

## Is everything healthy?

```bash
flux get ks -A                          # all Kustomizations: READY True?
flux get sources git -A                 # latest commit fetched from GitHub?
flux events -A --types=Warning          # recent problems
flux logs --all-namespaces --level=error --since=1h
flux tree ks flux-system                # what Flux manages
```

**Normal after a merge:** `n8n` briefly shows `dependency 'flux-system/database' is not ready`.
The database re-checks itself on every new commit; n8n retries within ~30s.

## Apply a merged change right now

```bash
flux reconcile ks cluster-apps --with-source
```

## Preview a change before merging

Use `flux diff`, not `kubectl diff`. It is a server-side dry run as Flux itself, fills in
`${SECRET_*}` placeholders, and shows fields Flux would remove:

```bash
git fetch -q origin && git checkout -q origin/<pr-branch>
flux diff ks <kustomization> --path ./kubernetes/apps/<app>/app
git checkout -q main
```

Fields set by hand (`kubectl edit`, `kubectl rollout restart`, `kubectl set`) are not in git, so
Flux removes them on its next apply. That can restart a pod (this happened to n8n once).

## Switching a Deployment to `strategy: Recreate`

Flux fails with `spec.strategy.rollingUpdate: Forbidden: may not be specified when strategy type
is 'Recreate'`: the live Deployment still carries Kubernetes' default rolling-update settings,
and Flux doesn't remove fields it never set. Clear them once, then let Flux apply the rest:

```bash
kubectl patch deploy <name> -n <ns> --type=json -p='[{"op":"remove","path":"/spec/strategy/rollingUpdate"},{"op":"replace","path":"/spec/strategy/type","value":"Recreate"}]'
flux reconcile ks <kustomization>
```

## A node is switched off without draining

Longhorn is set to `node-down-pod-deletion-policy: delete-both-statefulset-and-deployment-pod`, and
the apps (n8n, n8n-worker, Postgres, Redis, Grafana, Gatus, Hermes, Stirling PDF, poppler,
Prometheus, Alertmanager, Traefik) tolerate an unreachable node for only 60s, so they move on their
own after about 1-2 minutes. File Browser can only run on worker3 (USB disk) and waits for it. For a
planned shutdown, drain first and uncordon after:

```bash
kubectl drain <node> --ignore-daemonsets --delete-emptydir-data --pod-selector='app!=csi-attacher,app!=csi-provisioner'
kubectl uncordon <node>
```

While a node is cordoned (drain does that), Telegram stays quiet about it: its node-down alerts
and the knock-on ones (DaemonSets, pods not ready, targets down, Longhorn degraded) are muted.
`NodeCordonedTooLong` fires if it is still cordoned after 18h. Longhorn faulted volumes, disk,
Flux and backup alerts are never muted. Every Longhorn volume has at least 3 copies on different
nodes (4 for Postgres, Redis and n8n data), so any two nodes can be off at once.

CoreDNS (k3s's own, `kube-system/coredns`) runs 2 copies on different nodes, so name lookups
(`postgres`, `redis`, ...) keep working when a node goes. k3s's manifest sets no replica count, so
this was scaled by hand on 2026-12-12 and is not in git. After a k3s restart or upgrade, check it
is still 2 and scale it back if not:

```bash
kubectl get deploy coredns -n kube-system                               # READY 2/2
kubectl scale deploy coredns -n kube-system --replicas=2
```

## Switching the whole cluster off and on (e.g. leaving home)

Cordon every node first, so nothing gets moved around while nodes go down one by one (and node
alerts stay muted), then switch off with a short press of each power button (a clean OS
shutdown; never pull the plug or hold the button): worker3, worker2, worker1, server last.

```bash
kubectl cordon $(kubectl get nodes -o name)       # on the server, before switching off
# switch on: the server first, then the workers; when all are Ready:
kubectl get nodes
kubectl uncordon $(kubectl get nodes -o name)
```

Then check that everything came back (see "Is everything healthy?"). Nightly backups are skipped
while the cluster is off, so after more than 36h `PostgresBackupMissing` fires; run the backup by
hand (see Longhorn → Postgres dump).

## Never print secret values

Don't run `kubectl diff`, `kubectl get -o yaml/json` or `kubectl describe` on Secrets, and don't
`flux diff` a Kustomization that contains Secrets. See [secrets.md](secrets.md) for value-free checks.

## Pause Flux for one app

```bash
flux suspend ks <kustomization>   # Flux stops touching it; the cluster stays as it is
flux resume ks <kustomization>    # after fixing the repo
```

## After changing a secret

Pods read environment variables only at startup. Restart the app after Flux has applied the
new value, for example `kubectl rollout restart deployment/<name> -n <namespace>`.

## Traefik / certificates

All sites use one wildcard certificate (domain + `*.domain`) issued by cert-manager through
Cloudflare DNS: secret `kube-system/wildcard-tls`, set as Traefik's default by `tlsstore.yaml`.
cert-manager renews it 30 days before expiry. A new site only needs
`traefik.ingress.kubernetes.io/router.tls: "true"` on its Ingress.

```bash
kubectl get certificate -n kube-system wildcard     # READY True, expiry in the next command
kubectl get certificate -n kube-system wildcard -o jsonpath='{.status.notAfter}{"\n"}'
kubectl get challenges -A                           # only while a renewal is in progress
```

Traefik runs 2 copies on different nodes with rolling updates, so restarting or updating it
doesn't take the sites down. It has no volume: certificates live in the `wildcard-tls` Secret.

```bash
# Certificate each site actually serves (hostnames come from the Ingresses; run on a node)
for h in $(kubectl get ingress -A -o jsonpath='{range .items[*]}{.spec.rules[0].host}{"\n"}{end}'); do printf '%-28s ' $h; echo | timeout 5 openssl s_client -connect 127.0.0.1:443 -servername $h 2>/dev/null | openssl x509 -noout -subject -issuer -enddate | tr '\n' ' '; echo; done
```

Validate Traefik values against the chart before a PR (k3s ships its own build of the chart, e.g. `40.1.7+up40.1.0` from
https://k3s-io.github.io/k3s-charts; newer charts reject some
old keys, e.g. `ports.web.redirectTo`): render with `helm template` using the chart version from
`kubectl get helmchart traefik -n kube-system -o jsonpath='{.spec.chart}'`.

## Flux controllers crash after (re)bootstrap

Symptoms: `flux bootstrap` hangs on "waiting for GitRepository"; controllers in `CrashLoopBackOff`;
logs say `the server has asked for the client to provide credentials`; the k3s log
(`sudo journalctl -u k3s | grep 'invalid bearer'`) says `serviceaccounts ... not found`.

Cause: an old `flux-system` Kustomization stuck mid-deletion (from an earlier `flux uninstall`)
is finishing its deletion and pruning Flux itself. Check before bootstrapping:

```bash
kubectl get kustomizations,gitrepositories -A -o custom-columns=NAME:.metadata.name,DELETING:.metadata.deletionTimestamp
```

Fix, **in this order**:

```bash
kubectl patch kustomization flux-system -n flux-system --type=json -p='[{"op":"remove","path":"/metadata/finalizers"}]'
flux bootstrap github --owner=mformachine --repository=home-ops --branch=main --path=kubernetes/flux/cluster --personal --private=false
kubectl delete pods -n flux-system --all
```

## Removing Flux

Only with `flux uninstall`. Flux manages its own files (`kubernetes/flux/cluster/flux-system`);
deleting them or the `flux-system` Kustomization makes Flux prune itself, CRDs included.

## Longhorn

Longhorn is a Helm release managed by Flux (`kubernetes/apps/longhorn`). Its settings live under
`defaultSettings` in the HelmRelease, and Longhorn applies changes to them **live**, without a
Helm upgrade.

Some settings (`taintToleration`, `priorityClass`, `systemManagedComponentsNodeSelector`) restart
every Longhorn component and only apply cleanly when **all volumes are detached**: change them only
in a maintenance window with every app that uses a Longhorn volume stopped.

```bash
kubectl get volumes.longhorn.io -n longhorn-system -o custom-columns=PVC:.status.kubernetesStatus.pvcName,STATE:.status.state,HEALTH:.status.robustness,NODE:.status.currentNodeID
kubectl get ds -n longhorn-system        # DESIRED should equal the number of nodes
flux get hr -n longhorn-system
```

Upgrades: one minor version at a time (Renovate asks for approval on the dashboard), all volumes
healthy and freshly backed up first (there is no downgrade). After the Helm upgrade, Longhorn
moves each volume to the new engine by itself (`concurrentAutomaticEngineUpgradePerNodeLimit: 1`);
check that no volume is left on the old engine image:

```bash
kubectl get engineimages -n longhorn-system                 # the old one shows REFCOUNT 0 when done
kubectl get volumes.longhorn.io -n longhorn-system -o custom-columns=PVC:.status.kubernetesStatus.pvcName,IMAGE:.status.currentImage
```

If every `longhorn-manager` pod crash-loops after an upgrade with `failed calling webhook ...
certificate signed by unknown authority` (webhook CA regenerated, longhorn/longhorn#14120),
delete the two webhook configurations and restart the managers; they re-create them:

```bash
kubectl delete mutatingwebhookconfiguration longhorn-webhook-mutator
kubectl delete validatingwebhookconfiguration longhorn-webhook-validator
kubectl -n longhorn-system delete pod -l app=longhorn-manager
```

### Copies per volume

Every volume should have at least 3 copies, so any two nodes can be off. The `longhorn`
StorageClass makes 3 and `longhorn-ha` 4, but a volume keeps the count it was created with: check
and raise it live (Longhorn adds the copies by itself; lowering is never needed):

```bash
kubectl get volumes.longhorn.io -n longhorn-system -o custom-columns=VOLUME:.metadata.name,PVC:.status.kubernetesStatus.pvcName,COPIES:.spec.numberOfReplicas
kubectl patch volumes.longhorn.io -n longhorn-system <VOLUME> --type merge -p '{"spec":{"numberOfReplicas":3}}'
```

Grafana's volume was created with 2 and raised to 3 on 2026-12-12.

### Pod stuck in `PodInitializing`: "already mounted or mount point busy"

Seen on 2026-12-12 after two workers were switched off: n8n and Gatus moved to worker1 but hung in
`PodInitializing`; their events (`kubectl get events -n <ns> --field-selector reason=FailedMount`)
said `mount failed: exit status 32 ... already mounted or mount point busy`. Ubuntu's multipathd
had grabbed the freshly attached Longhorn disks (they appear as `IET VIRTUAL-DISK`). On that node:

```bash
sudo multipath -ll                                     # lists mpathX devices on IET VIRTUAL-DISK disks
grep -A5 blacklist /etc/multipath.conf                 # the Longhorn rule must be there (see README)
sudo systemctl restart multipathd                      # after adding it: releases the disks
```

The pods then mount on their next retry (within ~2 min). The rule is on every node since
2026-12-12; add it to any new or rebuilt node before it joins (README → Cluster).

### Backups (Cloudflare R2)

Longhorn backs up every volume in the `backup` group to R2 (bucket `home-ops-backups`, folder
`longhorn/`): daily at 02:00 UTC (keeps 7) and Sundays at 03:00 UTC (keeps 4). A volume joins the
group through two labels on its PVC (`recurring-job.longhorn.io/source: enabled` and
`recurring-job-group.longhorn.io/backup: enabled`). Prometheus and Alertmanager are not backed up.
A failed backup fires `LonghornBackupFailed` in Telegram.

```bash
kubectl get backuptarget -n longhorn-system                 # AVAILABLE true
kubectl get recurringjobs -n longhorn-system
kubectl get backups.longhorn.io -n longhorn-system --sort-by=.metadata.creationTimestamp | tail
```

Restore: Longhorn UI → Backup → pick the volume → Restore (to a new volume name), then point the
app's PVC at it, or create a PVC from the backup. Never add an R2 lifecycle rule for `longhorn/`:
backups share data blocks and Longhorn deletes old ones itself.

### Postgres dump (encrypted, R2)

CronJob `n8n-prod/postgres-backup` runs nightly at 01:30 UTC: `pg_dump --format=custom`, encrypted
with `age` to the repo's public key (`.sops.yaml`), uploaded to R2 `home-ops-backups/postgres/`
(an R2 lifecycle rule deletes them after 30 days). `PostgresBackupMissing` fires after 36h without
a successful run.

```bash
kubectl create job -n n8n-prod --from=cronjob/postgres-backup postgres-backup-manual   # run now
kubectl logs -n n8n-prod job/postgres-backup-manual -c dump; kubectl logs -n n8n-prod job/postgres-backup-manual -c upload
```

Restore (needs the age private key): download the `.dump.age` file from the R2 dashboard, then

```bash
age -d -i ~/.config/sops/age/keys.txt n8n-<date>.dump.age > n8n.dump    # macOS: ~/Library/Application Support/sops/age/keys.txt
pg_restore --clean --if-exists -h <host> -U <user> -d <db> n8n.dump     # into an n8n that is stopped
```
