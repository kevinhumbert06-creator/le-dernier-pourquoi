# Site « Le Dernier Pourquoi » — Kevin Humbert

Site statique (HTML + CSS + JavaScript, sans dépendance à installer).

## Fichiers
- `index.html` — tout le site (pages : Accueil, Le livre, L'auteur, Série vidéo, Commander)
- `cover.jpg`, `cover_sm.jpg` — couverture du livre
- `intro.mp4`, `poster.jpg` — vidéo de présentation de la chaîne

## Mettre le livre en vente
Dans `index.html`, en bas, remplir :
```js
const SHOP={price:"14,90 €", amazon:"https://...", kindle:"https://..."};
```
Les boutons d'achat apparaissent automatiquement.

## Mettre en ligne avec GitHub Pages
1. Crée un dépôt (ex. `le-dernier-pourquoi`) et dépose tous ces fichiers à la racine.
2. Settings → Pages → Source : « Deploy from a branch », branche `main`, dossier `/ (root)`.
3. Le site sera sur `https://<ton-pseudo>.github.io/le-dernier-pourquoi/`.
4. Optionnel : un nom de domaine (ex. kevinhumbert.ch) dans Settings → Pages → Custom domain.
