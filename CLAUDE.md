# Portfolio (hamzakhadri.com)

## Workflow Git (décision de Hamza)

Les modifications demandées par Hamza sont **fusionnées automatiquement** dans `main`, sans validation supplémentaire.

Après chaque modification :
1. Vérifier que `npx vite build` passe. S'il échoue, corriger avant de fusionner.
2. Pousser la branche de travail et ouvrir la PR.
3. Passer la PR en "ready for review", puis activer l'auto-merge en squash.
4. Si l'auto-merge est refusé par le repo, fusionner en squash directement (`PUT repos/{owner}/{repo}/pulls/{n}/merge`, `merge_method=squash`), puis le dire à Hamza.

Notes :
- Un merge sur `main` déclenche le déploiement (`.github/workflows/deploy.yml`) : ne jamais fusionner un build cassé.
- Cette règle ne s'applique qu'aux changements demandés par Hamza lui-même.
- Répondre à Hamza en français, ton concis.
