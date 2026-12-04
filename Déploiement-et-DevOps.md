# Déploiement et DevOps

| Méthode | Contenu |
|---|---|
| Docker Compose | Toute la stack en local |
| Kustomize sur kind | Plateforme sur Kubernetes (`deploy/k8s/scripts/dev.sh up`) |
| Helm | Charts `smartrecruit` (plateforme et supervision) et `elk` (logs) |
| Terraform | Cluster kind, Ingress, Prometheus/Grafana, ELK, application |
| Ansible | Machine Ubuntu vierge vers plateforme complète |

**Pipeline GitHub Actions** : tests, validation IaC, construction des images (tag `sha-<commit>`), scan Trivy, CodeQL, déploiement sur la VM Azure, tests de fumée.

**Supervision** : Prometheus, Grafana, Alertmanager, ELK. Fiabilité : HPA, PDB, NetworkPolicies, TLS.

## Limites connues
- ELK en mode laboratoire (un nœud, sans X-Pack)
- Pas de destinataire Alertmanager
- État Terraform local
- Postgres unique, `user-service` limité à 1 réplique
- Secrets Kubernetes encodés en base64, non chiffrés
