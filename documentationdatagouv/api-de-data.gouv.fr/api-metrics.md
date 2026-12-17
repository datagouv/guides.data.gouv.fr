---
icon: chart-line
---

# Consulter les statistiques de fréquentation avec l'API Metrics

L'API Metrics est une API REST qui donne accès aux statistiques de fréquentation de [data.gouv.fr](https://www.data.gouv.fr/) : visites et téléchargements, mois par mois, depuis juillet 2023.

Elle couvre le site dans son ensemble, ainsi que chaque jeu de données, ressource, organisation, réutilisation et API référencée. Les résultats sont renvoyés en JSON paginé ou en export CSV.

L'API permet uniquement la lecture et seule la méthode `GET` est supportée. Aucune authentification n'est nécessaire.

{% hint style="info" %}
Le mois en cours est mis à jour au fil de l'eau : ses valeurs sont partielles jusqu'à la fin du mois.
{% endhint %}

## Accès

L'URL de base de l'API Metrics est [https://metric-api.data.gouv.fr/api](https://metric-api.data.gouv.fr/api). Sa documentation technique (Swagger) est [https://metric-api.data.gouv.fr/api/doc](https://metric-api.data.gouv.fr/api/doc).

Chaque jeu de métriques est appelé un **modèle** et s'interroge via deux routes :

* `/api/<model>/data/` : les métriques au format JSON, paginées, avec filtres et tris ;
* `/api/<model>/data/csv/` : l'export complet au format CSV, avec les mêmes filtres et tris, sans pagination.

La réponse JSON contient 3 clés :

* `data` : la liste des lignes, chacune sous la forme `nom_de_la_colonne : valeur` ;
* `links` : les liens `next` et `prev` vers la page suivante et précédente ;
* `meta` : `page` (1 par défaut), `page_size` (20 par défaut, 50 au maximum) et `total` (nombre de lignes correspondant à la requête).

Chaque ligne porte aussi une colonne technique `__id`, qui sert d'ordre par défaut.

## Modèles disponibles

Onze modèles sont disponibles : six donnent les métriques mois par mois, cinq les totaux cumulés par objet.

### Métriques mensuelles

Chaque ligne correspond à un objet pour un mois donné, indiqué dans `metric_month` au format `AAAA-MM`.

| Modèle          | Identifiants                     | Métriques                                                                                            |
| --------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `site`          | —                                | `monthly_visit_dataset`, `monthly_download_resource`, `monthly_visit_reuse`                          |
| `datasets`      | `dataset_id`, `organization_id`  | `monthly_visit`, `monthly_download_resource`                                                         |
| `resources`     | `resource_id`, `dataset_id`      | `monthly_download_resource`                                                                          |
| `organizations` | `organization_id`                | `monthly_visit_dataset`, `monthly_download_resource`, `monthly_visit_reuse`, `monthly_visit_dataservice` |
| `reuses`        | `reuse_id`                       | `monthly_visit`                                                                                      |
| `dataservices`  | `dataservice_id`                 | `monthly_visit`                                                                                      |

### Totaux cumulés

Chaque ligne correspond à un objet, avec le cumul de ses métriques sur toute la période.

| Modèle                | Identifiants                | Métriques                                                                      |
| --------------------- | --------------------------- | ------------------------------------------------------------------------------ |
| `datasets_total`      | `dataset_id`                | `visit`, `download_resource`, `outlink`                                        |
| `resources_total`     | `resource_id`, `dataset_id` | `download_resource`                                                            |
| `organizations_total` | `organization_id`           | `visit_dataset`, `download_resource`, `visit_reuse`, `visit_dataservice`, `outlink` |
| `reuses_total`        | `reuse_id`                  | `visit`, `outlink`                                                             |
| `dataservices_total`  | `dataservice_id`            | `visit`                                                                        |

* `visit` : nombre de visites de la page de l'objet sur data.gouv.fr ;
* `download_resource` : nombre de téléchargements des fichiers (ressources) ;
* `outlink` : nombre de clics vers des liens sortants depuis la page de l'objet.

{% hint style="info" %}
Les identifiants sont ceux de data.gouv.fr. Celui d'un jeu de données ou d'une ressource figure dans l'onglet **Métadonnées** de sa page, ou dans l'[API data.gouv.fr](https://www.data.gouv.fr/api/1/datasets/).
{% endhint %}

## Filtres, tris et pagination

Les routes `/data/` et `/data/csv/` acceptent les opérateurs suivants en paramètre de la requête (remplacer `column_name` par le nom de la colonne) :

```
# trier par colonne (ascendant ou descendant)
column_name__sort=asc
column_name__sort=desc

# valeur exacte
column_name__exact=value

# diffère
column_name__differs=value

# est `null`
column_name__isnull

# n'est pas `null`
column_name__isnotnull

# contient / ne contient pas (pour les chaînes de caractère)
column_name__contains=value
column_name__notcontains=value

# dans / pas dans (valeur dans une liste)
column_name__in=value1,value2,value3
column_name__notin=value1,value2,value3

# inférieur ou égal à / supérieur ou égal à
column_name__less=value
column_name__greater=value

# strictement inférieur à / strictement supérieur à
column_name__strictly_less=value
column_name__strictly_greater=value
```

Tous les paramètres de premier niveau sont combinés avec un ET logique. Pour exprimer des conditions OU, on utilise `or=(...)`, où l'opérateur et la valeur sont séparés par un `.` :

```
or=(dataset_id__exact.6311c164ebfb165ddc828ded,dataset_id__exact.5e8ee97c16601da4ee24ffb7)
```

Le paramètre `columns` permet de ne récupérer que certaines colonnes, par exemple `columns=dataset_id,metric_month,monthly_visit`.

La pagination se fait avec `page` et `page_size` (50 au maximum). Les liens `next` et `prev` de la réponse facilitent le parcours des pages.

{% hint style="info" %}
Les opérateurs d'agrégation de l'[API tabulaire](api-tabulaire.md) (`__groupby`, `__sum`, etc.) ne sont pas disponibles sur l'API Metrics.
{% endhint %}

## Exemples

Les exemples suivants portent sur le [jeu de données des films sortis en salle](https://www.data.gouv.fr/datasets/liste-des-visas-dexploitations-cinematographiques-delivres-de-1945-a-2025) publié par le CNC, d'identifiant `6311c164ebfb165ddc828ded`.

### Fréquentation mensuelle d'un jeu de données

Les trois derniers mois, du plus récent au plus ancien :

```shell
curl -X GET "https://metric-api.data.gouv.fr/api/datasets/data/?dataset_id__exact=6311c164ebfb165ddc828ded&metric_month__sort=desc&page_size=3"
```

```json
{
  "data": [
    {
      "__id": 142637468,
      "dataset_id": "6311c164ebfb165ddc828ded",
      "organization_id": "534fff5fa3a7292c64a77d49",
      "metric_month": "2026-12",
      "monthly_visit": 1223,
      "monthly_download_resource": 984
    },
    ...
  ],
  "links": {
    "next": "https://metric-api.data.gouv.fr/api/datasets/data/?dataset_id__exact=6311c164ebfb165ddc828ded&metric_month__sort=desc&page=2&page_size=3",
    "prev": null
  },
  "meta": {
    "page": 1,
    "page_size": 3,
    "total": 52
  }
}
```

### Total cumulé d'un jeu de données

```shell
curl -X GET "https://metric-api.data.gouv.fr/api/datasets_total/data/?dataset_id__exact=6311c164ebfb165ddc828ded"
```

```json
{
  "data": [
    {
      "__id": 1970,
      "dataset_id": "6311c164ebfb165ddc828ded",
      "visit": 34000,
      "outlink": null,
      "download_resource": 9378
    }
  ],
  "links": {"next": null, "prev": null},
  "meta": {"page": 1, "page_size": 20, "total": 1}
}
```

### Téléchargements d'une ressource sur une période

Les téléchargements mensuels de la ressource csv depuis janvier 2026 (`metric_month__greater` inclut le mois indiqué) :

[https://metric-api.data.gouv.fr/api/resources/data/?resource\_id\_\_exact=1c5075ec-7ce1-49cb-ab89-94f507812daf\&metric\_month\_\_greater=2026-01\&metric\_month\_\_sort=asc](https://metric-api.data.gouv.fr/api/resources/data/?resource_id__exact=1c5075ec-7ce1-49cb-ab89-94f507812daf&metric_month__greater=2026-01&metric_month__sort=asc)

### Export CSV de la fréquentation du site

Toutes les métriques mensuelles de data.gouv.fr en un seul fichier :

[https://metric-api.data.gouv.fr/api/site/data/csv/](https://metric-api.data.gouv.fr/api/site/data/csv/)

### Jeux de données les plus visités d'une organisation

Les 10 jeux de données du CNC les plus visités en novembre 2026 :

[https://metric-api.data.gouv.fr/api/datasets/data/?organization\_id\_\_exact=534fff5fa3a7292c64a77d49\&metric\_month\_\_exact=2026-11\&monthly\_visit\_\_sort=desc\&page\_size=10](https://metric-api.data.gouv.fr/api/datasets/data/?organization_id__exact=534fff5fa3a7292c64a77d49&metric_month__exact=2026-11&monthly_visit__sort=desc&page_size=10)

## Limites d'utilisation

L'API Metrics est limitée à 100 appels par seconde. Si vous pensez en avoir un usage massif, tenez compte de cette limite.

Pour récupérer un volume important de métriques, privilégiez l'export CSV plutôt que de parcourir toutes les pages de `/data/`, limitées à 50 lignes. Le modèle `resources` compte par exemple plus de 16 millions de lignes : filtrez-le par identifiant ou par mois avant de l'exporter.

## Liens utiles et contact

| Lien                    | Valeur                                                                                                       |
| ----------------------- | ------------------------------------------------------------------------------------------------------------ |
| URL de base             | [https://metric-api.data.gouv.fr/api/](https://metric-api.data.gouv.fr/api/)                                 |
| Spécification OpenAPI   | [https://metric-api.data.gouv.fr/api/doc/swagger.json](https://metric-api.data.gouv.fr/api/doc/swagger.json) |
| Documentation technique | [https://metric-api.data.gouv.fr/api/doc/](https://metric-api.data.gouv.fr/api/doc/)                         |
| Code source             | [https://github.com/datagouv/tabular-api](https://github.com/datagouv/tabular-api)                           |
| Contact                 | data.gouv@data.gouv.fr                                                                                       |
