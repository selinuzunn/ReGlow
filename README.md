# reglow

Démonstration de reglow : les clientes déposent leurs produits de maquillage finis ou inutilisés dans une borne en boutique. Les marques partenaires les récupèrent avec leurs propres livraisons, pour leur service R&D, qui transforme le résidu en peinture (par exemple pour de nouveaux emballages), pas en nouveau cosmétique.

- **Application téléphone** : `index.html`. Onglets Accueil, Simuler, Déposer, Historique : résidu récupéré (en grammes), Eco Points, dépôts avec une icône par produit.
- **Borne de démonstration sur téléphone** : `index.html#simulation` (QR code de la présentation : `qr-simulation.png`). L’écran de la borne s’affiche sur le téléphone : Bonjour, bienvenue → choix du produit et de ce qu’il en reste → reconnaissance par la caméra (simulée) → pesée → C’est terminé ! Le cas « Rempli d’eau à ras bord » montre un dépôt refusé. Le dépôt s’ajoute au compte.
- **Simulateur** (onglet Simuler) : calculer les Eco Points de plusieurs produits et voir les récompenses.
- **Écran de la borne** : `index.html#borne` (ou `borne.html`). « Bonjour, bienvenue » avec un QR code, pesée, puis produit identifié.

## Démonstration

1. Ouvrez l’écran de la borne sur un ordinateur : `https://<utilisateur>.github.io/reglow/borne`
2. Scannez le QR code avec un téléphone : l’application s’ouvre, affiche la pesée, puis ajoute le produit à l’historique.
3. L’écran de la borne affiche « C’est terminé ! » et le produit identifié.

Pour le public de la présentation, le QR code `qr-simulation.png` ouvre directement le simulateur : `https://selinuzunn.github.io/ReGlow/#simulation`.

Logo : `logo.png` (complet), `logo-mark.png` (symbole), `icon.png` (icône), repris de la présentation Canva.

## Fonctionnement

- Site statique, sans serveur : à publier avec GitHub Pages (branche `main`, dossier racine).
- La liaison en direct entre la borne et le téléphone passe par le relais public [ntfy.sh](https://ntfy.sh). Il ne transporte qu’un code de session aléatoire et l’étape (pesée / terminé), aucune donnée personnelle.
- Les points et l’historique sont enregistrés uniquement dans le navigateur du téléphone.
- Produits, codes-barres et quantités de résidu sont des exemples. Simulateur : formats standards (1 ml ≈ 1 g), barème d’exemple de 10 Eco Points par produit + 1 par gramme (5 au maximum), récompenses d’exemple.
- Règles anti-fraude : les points au gramme restent en attente jusqu’au contrôle par échantillon du laboratoire (bouton de simulation dans Historique) ; un contenu plus lourd que le format d’origine est refusé ; à partir du 3e produit presque plein (80 % ou plus) le même jour, tous les points restent en attente. La borne ne détecte pas l’eau elle-même.
