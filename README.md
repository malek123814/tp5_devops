# TP5 : Déploiement d'une application MERN avec Helm et Argo CD

**Étudiant :** Malek Bejaoui

## Architecture

| Composant | Image | Service | Port |
|---|---|---|---|
| mongodb | `mongo:7` | ClusterIP | 27017 |
| server | `malekbejaoui1/mern-server` | LoadBalancer | 9000 |
| client | `malekbejaoui1/mern-client` | LoadBalancer | 3000 |

Le server se connecte à la base avec `mongodb://mongodb:27017/todos`.
Le client tourne dans le navigateur et appelle l'API sur `http://localhost:9000`.

```text
mern-charts/   un chart Helm par composant
argocd/        les 3 applications Argo CD
screenshots/   les captures
```

## Déploiement avec Helm

```bash
helm upgrade --install mongodb ./mern-charts/mongodb -n mern --create-namespace
helm upgrade --install server ./mern-charts/server -n mern
helm upgrade --install client ./mern-charts/client -n mern
kubectl get pods,svc -n mern
```

À COMPLÉTER : capture des pods et de l'application.

## Déploiement avec Argo CD

```bash
kubectl apply -f ./argocd/applications.yaml
```

À COMPLÉTER : capture des 3 applications.

## Test GitOps

À COMPLÉTER : changement de `replicaCount`, captures avant et après la synchronisation.

## Difficultés rencontrées

À COMPLÉTER

## Conclusion

À COMPLÉTER

## Source du projet

Adapté depuis https://github.com/mayssadhahri1/tp5-helm-argocd
