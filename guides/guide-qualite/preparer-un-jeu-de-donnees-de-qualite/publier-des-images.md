---
description: Recommandations pour publier et décrire des images sur data.gouv.fr.
---

# Publier des images

Les ressources aux formats PNG, JPG, JPEG, JPE, GIF et WebP sont prévisualisables sur data.gouv.fr.

### Publier un ensemble d’images

data.gouv.fr ne convient pas à l’hébergement ou à la consultation d’une collection d’images. Pour publier des photographies, scans ou autres séries d’images, hébergez-les sur un service adapté.

Publiez ensuite sur data.gouv.fr un fichier tabulaire, au format CSV ou Parquet. Ce fichier décrit votre collection avec une ligne par image.

### Décrire chaque image

Prévoyez au minimum les colonnes suivantes :

* un identifiant ;
* l’URL directe de l’image ;
* une légende.

Ajoutez, selon le besoin, la licence, l’auteur, la date de prise de vue, la localisation et l’URL d’une version réduite.

### Choisir des URL pérennes

Pour que les images restent accessibles :

* utilisez des URL en HTTPS ;
* pointez directement vers le fichier image, par exemple `.jpg`, `.png` ou `.webp`, et non vers une page web ;
* utilisez des URL stables et actualisez le fichier tabulaire lorsqu’elles changent.

{% hint style="info" %}
Le fichier tabulaire facilite la recherche, le filtrage et la réutilisation de la collection d’images.
{% endhint %}
