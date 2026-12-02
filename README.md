# Projet test — Workflow CI/CD d'équipe

## Branches

- `master` est protégée : **aucun push direct**, toute modification passe par une Pull Request.
- Chaque membre travaille sur une branche personnelle `feat/<nom>` ou `dev/<nom>`
  (minuscules, sans espace : `^(feat|dev)/[a-z0-9][a-z0-9._-]*$`).
- Les branches sont supprimées automatiquement après fusion.

```bash
git switch -c feat/<prenom>
git push -u origin feat/<prenom>
gh pr create --base master
```

## Checks obligatoires

| Check | Rôle |
|---|---|
| `CI Gate` | Résultat global du pipeline `CI` (détection de stack, build, tests) |
| `Branch Name Policy` | Refuse les PR dont la branche source n'est pas `feat/*` ou `dev/*` |

La CI détecte automatiquement la stack du dépôt (Node.js, Python, Java, PHP, Go, .NET,
Rust, Docker) et exécute les commandes adaptées. Pour ce dépôt : `npm install`, puis
`lint`, `build` et `test` si les scripts existent.

## Livraison après 10 Pull Requests

Le workflow `Release Gate` s'exécute à chaque push sur `master` :

1. il compte les PR fusionnées depuis la dernière release ;
2. il affiche le compteur `n / 10` dans le résumé du run ;
3. à partir de 10 PR, il crée une release GitHub
   (`release-AAAA.MM.JJ-<run>`) puis exécute l'étape `Deploy` (environnement
   `production`). La release remet le compteur à zéro.

Le seuil est configurable sans modifier le code via la variable de dépôt
`PR_THRESHOLD`. Le nom des branches se règle via `BRANCH_REGEX`, et la version de
Node.js via `NODE_VERSION`.

## Développement local

```bash
npm install
npm test
```
