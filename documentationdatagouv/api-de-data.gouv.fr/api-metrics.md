---
icon: chart-line
---

# Suivre les statistiques d'usage avec l'API Metrics

L'API Metrics permet de récupérer les statistiques d'usage de [data.gouv.fr](https://www.data.gouv.fr/), mois par mois : visites des pages et téléchargements de fichiers. Vous pouvez par exemple suivre l'audience d'un jeu de données ou alimenter le tableau de bord de votre organisation.

Elle est ouverte à tous, sans clé d'API, et fonctionne en lecture seule.

{% hint style="info" %}
Pour consulter ces statistiques sans passer par une API, utilisez le [tableau de bord de votre organisation](../organisations/suivre-lactivite-de-son-organisation.md).
{% endhint %}

## Quelles statistiques sont disponibles ?

L'URL de base de l'API est `https://metric-api.data.gouv.fr/api`. Chaque route renvoie une ligne par mois et par objet (jeu de données, fichier, organisation…).

| Route | Contenu | Colonnes de statistiques |
| --- | --- | --- |
| `/datasets/data/` | Jeux de données | `monthly_visit`, `monthly_download_resource` |
| `/resources/data/` | Fichiers (ressources) | `monthly_download_resource` |
| `/organizations/data/` | Organisations | `monthly_visit_dataset`, `monthly_download_resource`, `monthly_visit_reuse`, `monthly_visit_dataservice` |
| `/reuses/data/` | Réutilisations | `monthly_visit` |
| `/dataservices/data/` | API | `monthly_visit` |
| `/site/data/` | Ensemble de la plateforme | `monthly_visit_dataset`, `monthly_download_resource`, `monthly_visit_reuse` |

Les colonnes `monthly_visit…` comptent les visites et `monthly_download_resource` les téléchargements de fichiers. Le mois est indiqué dans la colonne `metric_month`, au format `AAAA-MM`. Les chiffres du mois en cours sont provisoires.

Les statistiques remontent au plus tôt à juillet 2022. Celles des API commencent en février 2025.

## Faire une première requête

Pour cibler un jeu de données ou une organisation, il vous faut son identifiant. Vous le trouverez dans le champ `id` renvoyé par l'[API du catalogue](reference/README.md), par exemple à l'adresse `https://www.data.gouv.fr/api/1/datasets/<nom-du-jeu-de-donnees>/`, où le nom est celui qui figure dans l'URL de la page.

### Suivre l'évolution d'un jeu de données

Cette requête renvoie les trois derniers mois de la [liste des films sortis en salle](https://www.data.gouv.fr/datasets/6311c164ebfb165ddc828ded), publiée par le CNC :

```shell
curl "https://metric-api.data.gouv.fr/api/datasets/data/?dataset_id__exact=6311c164ebfb165ddc828ded&metric_month__sort=desc&page_size=3"
```

Extrait de la réponse :

```json
{
  "data": [
    {
      "dataset_id": "6311c164ebfb165ddc828ded",
      "organization_id": "534fff5fa3a7292c64a77d49",
      "metric_month": "2026-11",
      "monthly_visit": 1566,
      "monthly_download_resource": 1112
    }
  ]
}
```

### Exporter les statistiques d'une organisation en CSV

Ajoutez `csv/` à la fin de la route pour obtenir tous les résultats dans un seul fichier, sans pagination :

```shell
curl "https://metric-api.data.gouv.fr/api/organizations/data/csv/?organization_id__exact=534fff5fa3a7292c64a77d49&metric_month__sort=desc"
```

Pour obtenir le détail de chaque jeu de données de l'organisation sur un mois donné :

```shell
curl "https://metric-api.data.gouv.fr/api/datasets/data/csv/?organization_id__exact=534fff5fa3a7292c64a77d49&metric_month__exact=2026-11"
```

## Filtrer, trier et paginer

Ajoutez ces paramètres à l'URL, en remplaçant `colonne` par le nom d'une colonne :

* `colonne__exact=valeur` : garder les lignes égales à une valeur ;
* `colonne__greater=valeur` : garder les lignes supérieures ou égales à une valeur, par exemple `metric_month__greater=2026-01` ;
* `colonne__sort=asc` ou `colonne__sort=desc` : trier les résultats ;
* `page` et `page_size` : parcourir les résultats, avec 50 lignes par page au maximum.

## Aller plus loin

* [Référence technique (Swagger)](https://metric-api.data.gouv.fr/api/doc), en anglais ;
* [Statistiques générales de data.gouv.fr](https://stats.data.gouv.fr/) ;
* [Code source](https://github.com/datagouv/tabular-api), partagé avec l'[API tabulaire](api-tabulaire.md).
