# webapp-gitops

GitOps repo for the guestbook app (FastAPI + MySQL write server + 2 read replicas).
Argo CD watches the `main` branch and keeps the `webapp-stack` namespace equal to what is in Git.

## Layout

```text
webapp-gitops/
├── charts/
│   └── webapp-stack/          # Helm chart: probes, rolling update, preStop, PDB
├── environments/
│   └── dev/
│       └── values.yaml        # only what differs for dev (image tag, readiness path)
└── argocd/
    └── application.yaml       # the Argo CD Application "webapp"
```

## How Argo CD uses it

1. `argocd/application.yaml` is applied once with `kubectl apply -f argocd/application.yaml`.
2. Argo CD clones this repo, runs `helm template` on `charts/webapp-stack` with release name `webapp`
   and the extra values file `../../environments/dev/values.yaml` (path is relative to the chart folder).
3. It applies the result to namespace `webapp-stack`.
   - `prune: true`: objects removed from Git are deleted from the cluster.
   - `selfHeal: true`: manual `kubectl` changes are reverted.

`helm list` shows nothing, because Argo CD (not Helm) owns the objects.

## Releasing

Change `environments/dev/values.yaml`, commit and push. For example, to move dev to `task5`:

```yaml
app:
  image:
    tag: task5
  readinessPath: /ready
```

Roll back with `git revert <commit>` and push.

## Notes

- The chart Secret has the course test passwords from Task 3. Do not do this with real passwords
  (use Sealed Secrets or External Secrets).
- Check the chart locally before pushing:

  ```bash
  helm lint charts/webapp-stack -f environments/dev/values.yaml
  helm template webapp charts/webapp-stack -n webapp-stack -f environments/dev/values.yaml
  ```
