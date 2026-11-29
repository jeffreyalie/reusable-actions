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