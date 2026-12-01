# Repository Guidelines

## Project Structure & Module Organization

The Kubernetes deployment lives in `fleet/piwigo/`. It is a Kustomize bundle
applied by Rancher Fleet from the `main` branch; the GitRepo registration is in
the `spainip/infra` repository (`fleet/piwigo-gitrepo.yaml`). Do not add a
second copy of the workloads elsewhere.

## Build, Test, and Development Commands

There is no application build here. Render the bundle before pushing:

```sh
kubectl kustomize fleet/piwigo
```

CI (`.github/workflows/validate.yaml`) parses the YAML and renders the bundle
on every push and pull request.

## Coding Style & Naming Conventions

Follow the formatting of the neighbouring manifests: two-space indentation,
lowercase hyphenated resource names, `app.kubernetes.io/*` labels, and one
resource family per file. Keep image tags and digests pinned.

## Testing Guidelines

Post-merge checks are the ones that matter:

```sh
kubectl -n kerk1v get gitrepo piwigo
kubectl -n piwigo get deploy,pods,pvc
curl -I https://photo.kerkhoff.es/
```

## Commit & Pull Request Guidelines

Write concise imperative commit subjects. Pull requests should state the
change, the checks run, and any data or certificate impact.

## Security & Configuration

Never commit plaintext credentials. The database password is a SealedSecret
sealed to the `sealed-secrets-controller` in `kube-system`. The gallery is
public, so anything committed here is world-readable.
