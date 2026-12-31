# Brûlerie des Quais — site vitrine

Site vitrine statique pour un artisan torréfacteur à Lyon.
HTML, CSS et JavaScript sans dépendance.

## Lancer le site en local

```bash
python3 -m http.server 3001
```

Puis ouvrir http://localhost:3001

## Publier sur GitHub Pages

1. Créer un dépôt sur GitHub et pousser ce dossier.
2. Dans le dépôt : Settings → Pages.
3. Source : « Deploy from a branch ».
4. Branche : `main`, dossier `/ (root)`. Enregistrer.

Le site est ensuite disponible sur `https://<utilisateur>.github.io/<depot>/`.

## Structure

- `index.html` : la page (accueil, histoire, cafés, atelier, contact)
- `styles.css` : les styles
- `script.js` : menu mobile, défilement, animations
- `assets/` : les images (WebP)
