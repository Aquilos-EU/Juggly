# Juggly

Site public de Juggly, un jeu de jonglage édité par AQUILOS, publié avec GitHub Pages :
<https://jugg.ly/> en cinq langues : français, anglais, espagnol, italien, allemand (`?lang=fr`, `es`, `it`, `de` ;
sinon le dernier choix du visiteur, puis la langue du navigateur, puis l'anglais).

- `index.html` : page de présentation ; chaque texte existe en cinq `<span lang="…">`, une seule langue est affichée.
- `_includes/` : sélecteur de langue avec drapeaux (le Royaume-Uni pour l'anglais), son style et son script,
  communs à toutes les pages.
- `confidentialite.md` : politique de confidentialité, <https://jugg.ly/confidentialite/>. Copie telle quelle de
  `docs/confidentialite.md` du dépôt du jeu ; sa mise en page vient de `_layouts/legal.html` (même charte que
  `index.html`, une langue affichée à la fois, coupée sur les `---` entre les langues, dans l'ordre fr, en, es, it, de).
- `d/index.html` : page des liens de partage du jeu, <https://jugg.ly/d/> (`?c=` un duel, `?j=` le défi du jour). Le jeu
  installé ouvre ces adresses lui-même ; la page montre le défi aux autres et mène aux stores.
- `.well-known/` : `assetlinks.json` (Android) et `apple-app-site-association` (iOS) confient ces adresses au jeu.
- `assets/img/` : icône, captures (générées par `tools/captures/` dans le dépôt du jeu) et balles.
- `assets/img/trophees/` : six médaillons de trophées, sans les secrets (icônes de `tools/trophees/icones/` du dépôt du
  jeu, détourées et réduites à 184 px) ; leurs noms sont ceux du jeu.
- `assets/fonts/` : Luckiest Guy (Apache 2.0) et Fredoka (SIL OFL), avec leurs licences.
