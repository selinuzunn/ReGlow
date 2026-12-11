# reglow

Démonstration de reglow : le résidu des produits de maquillage finis ou inutilisés est récupéré et transformé en peinture pour de nouveaux emballages.

- **Application téléphone** : `index.html`. Onglets Accueil, Déposer, Historique : résidu récupéré (en grammes), points, dépôts avec une icône par produit.
- **Écran de la borne** : `index.html#borne` (ou `borne.html`). « Bonjour, bienvenue » avec un QR code, pesée, puis produit identifié.

## Démonstration

1. Ouvrez l’écran de la borne sur un ordinateur : `https://<utilisateur>.github.io/reglow/borne`
2. Scannez le QR code avec un téléphone : l’application s’ouvre, affiche la pesée, puis ajoute le produit à l’historique.
3. L’écran de la borne affiche « C’est terminé ! » et le produit identifié.

La barre d’évaluation sous l’écran de la borne permet de choisir le produit déposé et de simuler le scan du téléphone.

## Fonctionnement

- Site statique, sans serveur : à publier avec GitHub Pages (branche `main`, dossier racine).
- La liaison en direct entre la borne et le téléphone passe par le relais public [ntfy.sh](https://ntfy.sh). Il ne transporte qu’un code de session aléatoire et l’étape (pesée / terminé), aucune donnée personnelle.
- Les points et l’historique sont enregistrés uniquement dans le navigateur du téléphone.
- Produits, codes-barres et quantités de résidu sont des exemples.
