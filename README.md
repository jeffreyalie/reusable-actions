# Usage
```bash
      - name: Connecto to Openbao
        uses: http://gitea.local/admin/reusable-actions/kubernetes/connect_openbao@main
        with:
            VAULT_ADDR:
            VAULT_ROLE_ID:
            VAULT_SECRET_ID:
```
```bash
      - name: Get kubeconfig for helm connection
        uses: http://gitea.local/admin/reusable-actions/kubernetes/get_kubeconfig@main
        with:
            VAULT_ADDR:
            VAULT_TOKEN:
```
```bash
      - name: Create harbor-pull secret to namespace for container to pull
        uses: http://gitea.local/admin/reusable-actions/kubernetes/harbor_secrets_to_namespace@main
        with:
          IMAGEPULLSECRETS:
          NAMESPACE:
          VAULT_ADDR:
          VAULT_TOKEN:
          HARBOR_ADDRESS:
```
```bash
      - name: Delete kubeconfig file
        uses: http://gitea.local/admin/reusable-actions/kubernetes/delete_kubeconfig@main
        if: always()    # MUST USE
```