# Journal de décisions

Format imposé : ce qui était proposé / ce que j'ai retenu / pourquoi.

## D01 — Environnement : swap désactivé dans la VM
- **Proposé :** l'installeur Debian crée une partition de swap.
- **Retenu :** swap désactivé (`swapoff -a`, ligne commentée dans `/etc/fstab`).
- **Pourquoi :** Kubernetes est prévu sans swap ; avec du swap, la pression mémoire de l'épreuve 7 serait absorbée par le disque au lieu de provoquer les évictions / OOM à observer.

## D02 — Accès au dépôt depuis la VM : deploy key
- **Proposé :** clé SSH ou jeton liés à mon compte GitHub.
- **Retenu :** une deploy key ED25519 limitée au dépôt `kactus-iac`, avec écriture.
- **Pourquoi :** moindre privilège ; une VM compromise n'expose que ce dépôt, et la clé se révoque depuis les réglages du dépôt.

## D03 — Capacité réelle du cluster : 6 Gio, pas ce qu'annonce le nœud
- **Proposé :** se fier à `kubectl describe node` (4 CPU, ~7,76 Gio allouables).
- **Retenu :** raisonner sur 6144 Mo (limite cgroup du conteneur-nœud Minikube, `--memory=6144`).
- **Pourquoi :** avec le driver docker, le kubelet voit toute la VM ; l'ordonnanceur peut accepter plus que ce que le conteneur peut fournir, et c'est alors le OOM killer du noyau qui tranche.
