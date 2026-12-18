# Règles du dépôt — WarLike Virtual Idols — SEVEN

## Ce dépôt

Le site vitrine de sept artistes virtuelles et un studio dans le navigateur (`studio.html`) : visionneuse 3D, import de modèles, couches faciales, synchronisation labiale. Site statique. Toutes les fiches sont éditorialement provisoires.

## Avant de proposer un changement

```sh
npm test
```

## Interdit ici

- Modifier l'identité, l'origine, la description ou le style d'une artiste sans demande du propriétaire : c'est un contenu éditorial, et il est provisoire.
- Reprendre le nom, le visage, la voix ou le style d'une artiste ou d'un groupe réels ; présenter une artiste virtuelle comme une personne réelle (WL-REPO-004, WL-HONEST-001).
- Ajouter un modèle, une image ou un son dont les droits ne sont pas établis. Un modèle généré se note avec sa provenance dans `assets/meshy-avatar-roster.json`.
- Envoyer à un serveur les modèles, images ou sons importés dans le studio : ils restent sur la machine de l'utilisateur.
- Effacer les brouillons ou les favoris enregistrés (WL-DATA-001). Clés : `warlike-idol-editor-draft-v1`, `warlike-idol-favorites-v1`.
- Charger une bibliothèque depuis un autre site : three.js est servi depuis `vendor/` (WL-WEB-004). Modifier la table d'import de `studio.html` sans mettre à jour son empreinte dans `_headers` (`npm test` le signale).

## Autorisations

- Travail sur branche dédiée ; cinq pull requests ouvertes au plus (WL-PR-005).
- Ouvrir une PR, fusionner, modifier `main`, déployer ou toucher à Cloudflare : autorisation explicite du propriétaire (WL-PR-006).

## Règles communes

Ce dépôt suit la bible de production WarLike (dépôt `WarLike-Bible-`). Quand les capacités changent, le README et la version changent dans la même PR (WL-WORK-004).
