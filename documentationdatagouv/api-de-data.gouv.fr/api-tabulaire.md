---
icon: table
---

# Interroger le contenu d'un fichier avec l'API tabulaire

L'API tabulaire permet d'interroger le contenu d'un fichier (CSV, Excel, Parquet…) référencé sur [data.gouv.fr](https://www.data.gouv.fr/), sans avoir à le télécharger. Vous pouvez lire ses lignes, les filtrer, les trier et exporter le résultat en CSV ou en JSON.

L'API est en version bêta. Elle est ouverte à tous et fonctionne en lecture seule.

{% hint style="info" %}
Pour rechercher des jeux de données ou consulter leurs métadonnées, utilisez plutôt l'[API du catalogue](reference/README.md).
{% endhint %}

## Quels fichiers sont concernés ?

Les fichiers aux formats csv, csv.gz, xls, xlsx, parquet et zip sont intégrés automatiquement à l'API après leur publication, dans la limite d'une [taille maximale par format](https://www.data.gouv.fr/dataservices/api-tabulaire-data-gouv-fr-beta).

## Faire une première requête

Chaque fichier, appelé « ressource » sur data.gouv.fr, possède un identifiant. Pour le trouver, ouvrez la page du jeu de données, dépliez le fichier qui vous intéresse, puis consultez l'onglet **Métadonnées**.

Les exemples ci-dessous utilisent la [liste des films sortis en salle](https://www.data.gouv.fr/datasets/liste-des-visas-dexploitations-cinematographiques-delivres-de-1945-a-2025?resource_id=1c5075ec-7ce1-49cb-ab89-94f507812daf) publiée par le CNC, dont l'identifiant est `1c5075ec-7ce1-49cb-ab89-94f507812daf`.

Pour lire les cinq premières lignes du fichier :

```shell
curl "https://tabular-api.data.gouv.fr/api/resources/1c5075ec-7ce1-49cb-ab89-94f507812daf/data/?page_size=5"
```

Pour exporter en CSV tous les films produits par 20th Century Fox :

```shell
curl "https://tabular-api.data.gouv.fr/api/resources/1c5075ec-7ce1-49cb-ab89-94f507812daf/data/csv/?Production__exact=20th%20Century%20Fox"
```

## Aller plus loin

* [Documentation de l'API tabulaire](https://www.data.gouv.fr/dataservices/api-tabulaire-data-gouv-fr-beta) : filtres, tris, pagination, exports et limites d'utilisation, avec des exemples ;
* [Référence technique (Swagger)](https://tabular-api.data.gouv.fr/api/doc) : liste des routes et de leurs paramètres ;
* [Code source](https://github.com/datagouv/tabular-api) : dépôt GitHub du projet.
