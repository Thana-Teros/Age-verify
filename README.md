# 🛡️ Age Verification Information Widget

Un widget statique et personnalisable à intégrer dans Odoo, WordPress ou tout autre site web.
Il affiche une **barrière d'information** demandant au visiteur de confirmer son âge, puis mémorise ce choix dans le stockage local du navigateur.

> Ce projet n'est pas une vérification d'âge fiable ni un contrôle d'accès. Toute logique exécutée uniquement dans un navigateur peut être contournée. Les contenus ou opérations réellement sensibles doivent être protégés côté serveur par un mécanisme adapté à votre contexte juridique.

## Fonctionnement

- Le conteneur Nginx sert un unique script JavaScript.
- Au démarrage, l'entrypoint encode les variables du fichier `.env` sans les interpoler dans du HTML ou du JavaScript.
- Le script crée la fenêtre avec des nœuds DOM et `textContent`, ce qui empêche les textes configurés d'être interprétés comme du HTML.
- L'acquittement est mémorisé dans `localStorage` sous la clé `age_verify_information_acknowledged_v1`.

Il n'y a ni cookie, ni session, ni stockage côté serveur.

## Configuration

Copiez l'exemple, puis conservez votre fichier réel hors de Git :

```sh
cp .env.example .env
```

La variable `AGE_VERIFY_VERSION` sélectionne l'image GHCR à déployer ; sa valeur doit être un tag Docker tel que `2.0.1`. Les autres variables ci-dessous configurent le widget :

```env
AGE_VERIFY_VERSION=2.0.1
AGE_LIMIT=18
TITLE_TEXT=AVEZ-VOUS PLUS DE __AGE_LIMIT__ ANS ?
DESCRIPTION_TEXT=En entrant sur ce site, vous confirmez avoir l'âge requis.
YES_BUTTON_TEXT=J'ai plus de __AGE_LIMIT__ ans
NO_BUTTON_TEXT=J'ai moins de __AGE_LIMIT__ ans
REDIRECT_URL=https://www.google.com
MODAL_BG_COLOR=#FDF1D3
TEXT_COLOR=#111111
BTN_YES_BG=#1b4332
BTN_YES_COLOR=#ffffff
BTN_NO_BG=#FDF1D3
BTN_NO_COLOR=#111111
```

`AGE_LIMIT` doit être un entier entre 1 et 120. `REDIRECT_URL` doit commencer par `https://` ou `http://`; autrement la valeur sûre par défaut est utilisée. Le marqueur `__AGE_LIMIT__` est remplacé dans les textes affichés.

## Déploiement

L'image publiée est disponible sur GitHub Container Registry (GHCR) pour `linux/amd64` et `linux/arm64`. Le fichier `.env` choisit une version stable avec `AGE_VERIFY_VERSION` ; la valeur par défaut est `2.0.1`.

```sh
docker compose pull
docker compose up -d
docker compose ps
```

Pour passer à une autre version publiée, modifiez `AGE_VERIFY_VERSION` dans `.env`, puis relancez `docker compose pull` et `docker compose up -d`. Les tags publiés utilisent le numéro de version sans le préfixe Git `V`, par exemple `2.0.1`.

Par défaut, Compose publie le service uniquement sur `127.0.0.1:8080`. Placez-le derrière un reverse proxy HTTPS, ou adaptez explicitement le mappage de port si une exposition réseau directe est réellement nécessaire.

Le conteneur s'exécute sans privilège root, avec système de fichiers en lecture seule, capacités Linux retirées et vérification d'état. Le seul emplacement inscriptible est `/tmp`, monté temporairement : il contient le script configuré et les fichiers temporaires Nginx. L'image de base Nginx est versionnée et Dependabot surveille ses mises à jour.

## Intégration

Ajoutez le script à votre site :

```html
<script src="https://votre-domaine/age-verify.js" defer></script>
```

Le serveur du widget doit être accessible depuis le navigateur du visiteur. Servez-le en HTTPS lorsque le site hôte est en HTTPS.

## Qualité et maintenance

Le workflow CI vérifie la syntaxe JavaScript et shell, exécute les tests de sécurité statiques et construit une image de test à chaque pull request et push. Le workflow de publication construit et publie sur GHCR une image multiarchitecture à chaque release stable publiée ; le tag Git `V2.0.1` devient le tag Docker `2.0.1`.

Pour vérifier une modification locale :

```sh
node --check age-verify.js
sh -n entrypoint.sh
node --test tests/*.test.mjs
docker build --tag age-verify:test .
```

## Licence

Ce projet est sous licence [MIT](LICENSE).
