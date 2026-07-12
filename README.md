# Malhi Sweets — site des 30 ans / 30th-anniversary website

Site vitrine bilingue (FR / EN) pour **Malhi Sweets Restaurant et Sucreries**, 880, rue Jarry Ouest, Montréal (Parc-Extension) — restaurant punjabi et comptoir de mithai depuis 1996.

Un seul fichier, aucune dépendance à installer : `index.html` contient les cinq pages (accueil · menu · sucreries & boîtes-cadeaux · nos 30 ans · contact), le routeur par ancres, le sélecteur de langue, et tout le CSS/JS.

## Mise en ligne / Deploy (GitHub Pages)

1. Créer un dépôt et y verser le contenu de ce dossier (`index.html` à la racine).
2. **Settings → Pages → Source : Deploy from a branch → `main` / root → Save.**
3. Le site est servi à `https://<compte>.github.io/<dépôt>/`. Aucune étape de build.

Fonctionne aussi tel quel sur Netlify, Vercel, Cloudflare Pages ou n'importe quel hébergement statique.

## Sources des données

- **Coordonnées, note Google (4,3 ★ · 1 094 avis), heures (fermé le mardi)** : fiche Google & brief client, juillet 2026.
- **Menu, noms bilingues et prix** : la carte de livraison SkipTheDishes du restaurant, relevée en **juillet 2026** (français corrigé ; les prix en salle peuvent différer légèrement — la note l'indique sur la page menu). « Pakoras au poisson » est affiché *selon arrivage* (présent sur DoorDash sans prix public relevé).
- **Citation « Thirty years ago, a seed was planted in Parc-Extension… »** : premier vers de la publication d'anniversaire de la page Facebook du restaurant (2026), citée courtement avec attribution.
- **Avis du bandeau défilant** : Tripadvisor, avis Google (via Sirved), Yellow Pages, statistique « 94 % recommandent » de la page Facebook — un court extrait par source.

## Crédits photos

| Emplacement | Fichier / source | Licence |
|---|---|---|
| Héros (bannière) + 7 vignettes de plats (poulet au beurre, seekh kabab d'agneau, tandoori entier, saag, channa, aubergine, naan à l'ail) | Fiche SkipTheDishes du restaurant (`menu-images-static.skipthedishes.com`) | Photos du restaurant via sa fiche marchande |
| 9 vignettes de plats + photos d'ambiance (porte, intérieur, thali, currys, plats de la maison, aloo tikki, channa samosa, pakoras, tikka masala, cari d'agneau, kulcha, riz, salade) | Ancien site du restaurant (`malhisweets.ca/images/`) | Photos du restaurant |
| Vitrine — laddu besan | [Besan laddu photo.JPG](https://commons.wikimedia.org/wiki/File:Besan_laddu_photo.JPG) — Sonia Goyal | CC BY-SA 2.0 |
| Vitrine — gulab jamun | [Bowl of Gulab Jamun.JPG](https://commons.wikimedia.org/wiki/File:Bowl_of_Gulab_Jamun.JPG) — Alifazal | CC BY-SA 3.0 |
| Vitrine — barfi nature | [Khoya Barfi.JPG](https://commons.wikimedia.org/wiki/File:Khoya_Barfi.JPG) | CC BY-SA 4.0 |
| Vitrine — jalebi | [Jalebi - Closeup View of Jalebis.JPG](https://commons.wikimedia.org/wiki/File:Jalebi_-_Closeup_View_of_Jalebis.JPG) | CC BY-SA 4.0 |
| Vitrine — rasmalai | [Ras Malai 2.JPG](https://commons.wikimedia.org/wiki/File:Ras_Malai_2.JPG) — Shaharbano | CC BY-SA 4.0 |
| Vitrine — kaju barfi | [Kaju katli, photographed in West Bengal, India, February 10, 2024.jpg](https://commons.wikimedia.org/wiki/File:Kaju_katli,_photographed_in_West_Bengal,_India,_February_10,_2024.jpg) | Licence libre Wikimedia Commons (voir page du fichier) |
| Vitrine — barfi à la rose | [Rose Coconut Burfi… by Sonia Goyal.jpg](https://commons.wikimedia.org/wiki/File:Rose_Coconut_Burfi_Recipe_An_Easy_Dessert_Recipe_By_Sonia_Goyal.jpg) — Sonia Goyal | Licence libre Wikimedia Commons (voir page du fichier) |
| Vitrine — milk cake (kalakand) | [Kalakand of Salem.jpg](https://commons.wikimedia.org/wiki/File:Kalakand_of_Salem.jpg) | Licence libre Wikimedia Commons (voir page du fichier) |
| Vitrine — barfi à la noix de coco | [Coconut Burfi Sweet.jpg](https://commons.wikimedia.org/wiki/File:Coconut_Burfi_Sweet.jpg) | Licence libre Wikimedia Commons (voir page du fichier) |

Les images Wikimedia sont servies via `Special:FilePath` (redimensionnées à 640 px) et chaque vignette conserve un fond stylisé si une image ne se charge pas. **Recommandation avant la version définitive :** remplacer les neuf photos de la vitrine par des photos maison du comptoir (mêmes sucreries, vos plateaux) — un après-midi de téléphone suffit.

## Notes techniques

- Palette tirée des sucreries : pistache, kesar (safran), rose, crème ; typographies Fraunces + Archivo (Google Fonts).
- FR par défaut ; le bouton EN traduit l'interface et les descriptions (attributs `data-fr` / `data-en`).
- Balisage `schema.org/Restaurant` (note, heures, réseaux) dans `<head>`.
- Aucun héritage de l'ancien site : pas de `Music.mp3`, pas de `Welcome.gif`, pas de boutons `.bmp`.

© 2026 Malhi Sweets Restaurant et Sucreries. Code du gabarit : usage réservé au restaurant.
