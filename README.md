# Page de partage de playlists — Korsair Music

Cette page statique est la cible des liens de partage de playlists
(`https://pierreherbelin.github.io/korsair-share/#v1.<nom>.<videoIds>`).
Elle lit le payload dans le fragment de l'URL (jamais transmis au serveur),
affiche le nom de la playlist et le nombre de morceaux, puis redirige vers
l'application via le deep link `korsair://playlist#<payload>`. Si l'application
n'est pas installée, elle affiche un bouton de secours et une invitation à
installer Korsair Music.

## Déploiement (une seule fois)

1. Créer un dépôt GitHub **public** nommé `korsair-share` sur le compte
   `pierreherbelin` (dépôt séparé pour ne pas exposer le code de l'app).
2. Y pousser le fichier `index.html` de ce dossier à la racine :
   ```bash
   cd share-page
   git init && git add index.html && git commit -m "Page de partage Korsair Music"
   git branch -M main
   git remote add origin https://github.com/pierreherbelin/korsair-share.git
   git push -u origin main
   ```
3. Sur GitHub : **Settings → Pages → Build and deployment** →
   Source « Deploy from a branch » → branche `main`, dossier `/ (root)`.
4. Vérifier que `https://pierreherbelin.github.io/korsair-share/` répond
   (compter ~1 minute après l'activation).

L'URL est déjà renseignée dans `PlaylistShareCodec.SHARE_BASE_URL`
(`composeApp/src/commonMain/kotlin/com/kraker/korsairmusic/share/PlaylistShareCodec.kt`).
Si le nom du dépôt ou du compte change, mettre à jour cette constante.

## Test rapide

Ouvrir dans un navigateur mobile (app installée) :

```
https://pierreherbelin.github.io/korsair-share/#v1.TWEgUGxheWxpc3Q.dQw4w9WgXcQ
```

→ doit afficher « Ma Playlist — 1 morceau » puis ouvrir l'app avec la
proposition d'import.
