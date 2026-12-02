# Configuration finale — assistant Gemini

Ces fichiers sont destinés au backend séparé. Ils ne contiennent aucune clé API.

## Avant tout déploiement

1. Installe Wrangler **4.36.0 ou une version plus récente** :
   `npx wrangler@latest --version`
2. Remplace `REMPLACER_PAR_UN_ENTIER_POSITIF` dans `wrangler.toml` par le `namespace_id` entier positif du binding Cloudflare Rate Limiting de ton compte.
3. Ajoute le secret Gemini au Worker, sans le mettre dans un fichier :
   `npx wrangler secret put GEMINI_API_KEY`

L'origine autorisée est déjà réglée sur `https://guilhermecoscurao-lang.github.io`. Le modèle est configurable avec `GEMINI_MODEL` ; sa valeur par défaut est `gemini-3.5-flash-lite`.

Ne déploie ni secret ni Worker automatiquement : ces opérations restent à réaliser séparément après vérification.

## Rate limiting

Le Worker utilise `env.RATE_LIMITER.limit({ key: "gemini:<adresse-IP>" })`. La configuration est 10 demandes par minute, par localisation Cloudflare.

Ce binding est approximatif : les compteurs sont appliqués séparément dans chaque localisation Cloudflare, se mettent à jour en arrière-plan et peuvent permettre des dépassements temporaires. Il ne constitue pas un quota global strict. Si le binding est absent, indisponible ou lance une exception, le Worker refuse la demande avec une erreur HTTP 503 et n'appelle pas Gemini.

## URL du backend

Après création et déploiement du Worker, mets uniquement son URL HTTPS dans la balise `<meta name="gemini-assistant-endpoint" content="">` du `index.html` du site statique. Ne mets pas la clé dans cette balise, dans le navigateur, dans Wrangler ou dans le dépôt.

## Confidentialité

La question est envoyée à Google Gemini. Le front-end demande à l'élève de ne saisir aucune donnée personnelle. Le contenu d'une fiche de cours est transmis uniquement après un clic sur « Créer une fiche d'exercices ». Pour une question, une fiche n'est transmise que si l'élève coche explicitement « Partager la fiche ouverte ». Aucune autre fiche ni le contenu complet de `localStorage` ne sont envoyés automatiquement.

Les photos des fiches de cours sont enregistrées dans IndexedDB, dans le navigateur de l'appareil. Elles ne sont envoyées à Google Gemini que si l'élève en sélectionne jusqu'à trois et clique sur « Créer une fiche de révision avec le professeur IA ». La fiche générée est enregistrée dans les fiches personnelles de ce navigateur. Les photos peuvent être supprimées depuis la galerie de leur matière ; le stockage du navigateur peut être effacé par l'élève ou le système.
