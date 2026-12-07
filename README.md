# kactus-iac

Infrastructure as Code du projet Kactus : déploiement GitOps (Argo CD) de WordPress et de sa base
sur un cluster Minikube local. Ce dépôt est la source unique de vérité : aucun changement manuel
sur le cluster, tout passe par un commit.

- Namespace du site : `kactus-aeat`
- Image web : `kactus-web:aeat<version>`
- Journal de décisions : [DECISIONS.md](DECISIONS.md)
