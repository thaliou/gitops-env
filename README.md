# gitops-env — dépôt « env » (état désiré du cluster)

Tout ce qui tourne dans le cluster est décrit ici. ArgoCD lit ce dépôt et applique son contenu.
Aucune modification manuelle du cluster n'est conservée : ArgoCD la corrige (selfHeal).

```
gitops-env/
├── argocd/
│   ├── root-app.yaml            # App of Apps (seul manifeste appliqué à la main)
│   └── apps/
│       ├── 00-policies.yaml     # wave -1 : règles Gatekeeper
│       ├── 10-ci-pipelines.yaml # wave 0  : Tasks/Pipeline Tekton (depuis gitops-app)
│       ├── 20-demo-api-dev.yaml # wave 1  : app en dev
│       └── 20-demo-api-prod.yaml#          app en prod
├── charts/demo-api/             # chart Helm (labels + limites conformes aux règles)
├── envs/
│   ├── dev/values.yaml          # tag mis à jour automatiquement par Tekton
│   └── prod/values.yaml         # tag mis à jour par Pull Request (promotion)
├── policies/
│   ├── templates/               # 4 ConstraintTemplates (Rego)
│   └── constraints/             # 4 Constraints (deny, namespaces app-dev / app-prod)
└── policy-tests/                # tests hors cluster : gator verify policy-tests/
```

Vérifications locales :

```bash
helm lint charts/demo-api -f envs/dev/values.yaml
helm template demo-api charts/demo-api -f envs/prod/values.yaml
gator verify policy-tests/
```
