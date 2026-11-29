# ntl-gestion-caisse-keepalive

**Veille automatique du serveur NTL GESTION CAISSE** — aucun code du projet NTL GESTION CAISSE n'est contenu ni modifié dans ce dépôt.

## Objectif

Le plan gratuit de l'hébergeur (Render) peut mettre un service en veille lorsqu'il ne reçoit aucune requête pendant une période prolongée. Ce dépôt envoie périodiquement des requêtes de vérification au serveur `ntl-caisse.onrender.com` pour limiter ce risque, et alerte en cas d'indisponibilité.

## Fonctionnement

| Composant | Rôle |
|---|---|
| **GitHub Action** (`.github/workflows/keepalive.yml`) | Toutes les 10 minutes (+ déclenchement manuel possible), envoie un `GET /api/health` vers le serveur et vérifie la réponse `{"ok":true}`. |
| **Alerte** | En cas d'échec, crée une Issue avec le label `keepalive-alert` (ou la met à jour, au maximum 1 commentaire / 30 min). |
| **Récupération** | Lorsque le serveur répond de nouveau, l'Issue d'alerte est fermée automatiquement. |
| **Page de statut** (`index.html`) | Page publique d'état du serveur, affichée via GitHub Pages ; se rafraîchit toute seule toutes les 30 secondes. |

## Points de vigilance

- **Aucune perturbation** : seules des requêtes `GET` en lecture sur l'endpoint de santé sont émises. Aucune donnée de caisse, aucun écrit, aucune session utilisateur n'est touché.
- **Solution 100 % gratuite** : GitHub Actions (heures gratuites pour les dépôts publics) + GitHub Pages.
- **Limite** : ce système réduit fortement le risque de mise en veille, mais **ne peut garantir** qu'un hébergeur ne mette jamais un service gratuit en veille — cela dépend des règles de l'hébergeur, hors de notre contrôle.
- **Déclenchement manuel** : `Actions` → *KeepAlive NTL GESTION CAISSE* → *Run workflow*.

## Page de statut

Une fois GitHub Pages activé (paramètres du dépôt → Pages → source `main` / `/`), la page est disponible à :

```
https://SYAPTECH.github.io/ntl-gestion-caisse-keepalive/
```

## Tests

Le workflow s'exécute automatiquement toutes les 10 minutes. Pour tester immédiatement : déclencher manuellement l'action (*Run workflow*) et vérifier le résultat dans le log (`✅ OK` / `❌ KO`).
