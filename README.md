# MémoNotes

Application de notes de révision installable (PWA).

## Mettre en ligne avec GitHub Pages

1. Crée un dépôt sur GitHub (par exemple `memonotes`), en **public**.
2. Clique sur **Add file → Upload files** et dépose tous les fichiers de ce dossier :
   `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`.
3. Clique sur **Commit changes**.
4. Va dans **Settings → Pages**. Sous « Branch », choisis `main` et `/ (root)`, puis **Save**.
5. Attends une minute : l’adresse s’affiche en haut de la page, du type
   `https://ton-pseudo.github.io/memonotes/`.

## Installer avec Chrome

- **Ordinateur** : ouvre l’adresse, puis clique sur l’icône d’installation à droite de la barre d’adresse (ou menu ⋮ → « Installer MémoNotes »).
- **Android** : menu ⋮ → « Ajouter à l’écran d’accueil » → « Installer ».
- **iPhone / iPad** : dans Safari, bouton Partager → « Sur l’écran d’accueil ».

## Mettre à jour

Remplace `index.html` dans le dépôt, puis change `memonotes-v1` en `memonotes-v2` dans `sw.js` pour forcer la mise à jour.
