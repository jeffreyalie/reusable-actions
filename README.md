# Usage

## Clean up
```bash
jobs:
  # ----------------------------------------------------------------
  # Job clean directories
  # ----------------------------------------------------------------
  clean_dir:
    uses: admin/reusable-workflows/kubernetes/.gitea/workflows/cleanup.yaml@main
    with:
      helm_dir: "./helm-chart/kubernetes-app-nginx"
```
## Connect to openbao
```bash
jobs:
  # ----------------------------------------------------------------
  # Job clean directories
  # ----------------------------------------------------------------
  connect_openbao:
    uses: admin/reusable-workflows/kubernetes/.gitea/workflows/connect-openbao.yaml@main
```