---
icon: house-signal
---

# Suivre l'activité de son organisation

## Consulter les publications de son organisation

{% embed url="https://youtu.be/00uKOhX42y0?si=vxVVG2qCQ9ukPf4r" %}

* Connectez-vous à votre compte ;
* Cliquez sur <img src="../.gitbook/assets/image (1) (5).png" alt="" data-size="line"> en haut à droite de votre écran ;
* Dans la colonne de gauche, cliquez sur le nom de votre organisation ;

Dans le menu latéral de votre tableau de bord d’administration, vous avez accès à plusieurs sections vous permettant de gérer l’ensemble des contenus de votre organisation.

{% tabs %}
{% tab title="Jeux de données" %}
### Jeux de données

Vous y retrouvez l’ensemble des **jeux de données** publiés par votre organisation.

Dans la colonne **"Actions"** du tableau :

* 👁️ Cliquez sur l’icône **œil** pour consulter le jeu de données sur l’interface publique ;
* ✏️ Cliquez sur l’icône **crayon** pour le modifier dans l’interface d’administration.
{% endtab %}

{% tab title="API" %}
### API

Cette section présente toutes les **API** publiées par votre organisation

Dans la colonne **"Actions"** du tableau :

* 👁️ Cliquez sur l’icône **œil** pour consulter l'API sur l’interface publique ;
* ✏️ Cliquez sur l’icône **crayon** pour la modifier dans l’interface d’administration.
{% endtab %}

{% tab title="Réutilisations" %}
### Réutilisations

Vous pouvez consulter ici toutes les **réutilisations publiées par votre organisation.**

Dans la colonne **"Actions"** du tableau :

* 👁️ Cliquez sur l’icône **œil** pour consulter la réutilisation sur l’interface publique ;
* ✏️ Cliquez sur l’icône **crayon** pour la modifier dans l’interface d’administration.
{% endtab %}

{% tab title="Ressource communautaires" %}
### Ressources communautaire

Vous pouvez consulter ici toutes les **ressources communautaires** publiées par votre organisation.

Dans la colonne **"Actions"** du tableau :

* ✏️ Cliquez sur l’icône **crayon** pour les modifier dans l’interface d’administration.
{% endtab %}
{% endtabs %}

***

## Consulter les discussions sur ses publications

Cette section centralise toutes les **discussions** ouvertes sur vos contenus (jeux de données, API, réutilisations).

* 👁️ Cliquez sur l’icône **œil** pour consulter la discussion sur l’interface publique ;
* 💬 Cliquez sur l’icône **bulle de dialogue** pour y répondre dans l’interface d’administration.

***

## Consulter ses moissonneurs

Cette section vous permet de suivre l’activité de vos **moissonneurs** (mécanismes automatisés de récupération de données). Voir le [guide moissonneur](https://guides.data.gouv.fr/moissonnage/mettre-en-place-un-moissonneur).

***

## Consulter les statistiques de son organisation

{% embed url="https://youtu.be/Y7b66_A1U8Q?si=0ow3mbwFFiN_rMgJ" %}

* Connectez-vous à votre compte ;
* Cliquez sur <img src="../.gitbook/assets/image (1) (5).png" alt="" data-size="line"> en haut à droite de votre écran ;
* Dans la colonne de gauche, cliquez sur le nom de votre organisation ;
* Cliquez sur, <img src="../.gitbook/assets/image (45) (2).png" alt="" data-size="line">dans le menu latéral de votre organisation ;

\
Le tableau de bord statistique d’une organisation se compose de plusieurs onglets vous permettant de suivre l’activité et l’impact de vos publications.

{% tabs %}
{% tab title="Organisation" %}
#### Onglet _Organisation_

Cet onglet présente les **statistiques globales** de votre organisation, calculées à partir de juin 2024.\
Vous y trouverez :

* Des indicateurs agrégés sur l’ensemble des jeux de données, API et réutilisations ;
* Un bouton **« Télécharger l’export des statistiques agrégées »** vous permettant d’obtenir un suivi **mensuel** de l’évolution de ces indicateurs.

<figure><img src="../.gitbook/assets/image (46) (2).png" alt=""><figcaption><p>Exemple pour l'organisation data.gouv.fr</p></figcaption></figure>
{% endtab %}

{% tab title="Jeux de données" %}
#### Onglet _Jeux de données_

Cet onglet présente les métriques associées à **chaque jeu de données** publié par votre organisation :

* 💬 Nombre de **discussions** ouvertes ;
* 👁️ Nombre de **vues** ;
* 📥 Nombre de **téléchargements** de ressources ;
* 🔄 Nombre de **réutilisations associées** ;
* 👤 Nombre de **personnes abonnées** au jeu de données.

Fonctionnalités disponibles :

* **Télécharger le catalogue** : vous obtenez une **vue instantanée** de toutes les statistiques et métadonnées des jeux de données ;
* **Télécharger l'évolution par mois** : pour avoir l'évolution par mois pour chaque jeu de données ;
* **Téléchargement par jeu de données** : dans la colonne de droite du tableau, un bouton permet de télécharger un **détail mensuel** spécifique à chaque jeu de données.
{% endtab %}

{% tab title="API" %}
#### Onglet _API_

Cet onglet regroupe les statistiques de vos **API** publiées :

* 💬 Discussions associées ;
* 👁️ Vues ;
* 👤 Abonnés.

Fonctionnalités disponibles :

* **Télécharger le catalogue** : vue instantanée des API et de leurs métadonnées ;
* **Téléchargement détaillé** : bouton situé à droite du tableau pour suivre l’évolution mensuelle de chaque API.
{% endtab %}

{% tab title="Réutilisations" %}
#### Onglet _Réutilisations_

Cet onglet présente les statistiques liées aux **réutilisations publiées par votre organisation** (et non celles référencées par d'autres utilisateurs sur vos données) :

* 💬 Discussions ;
* 👁️ Vues ;
* 👤 Abonnés.

Fonctionnalités :

* **Télécharger le catalogue** : vue instantanée des statistiques et métadonnées des réutilisations ;
* **Téléchargement détaillé** : bouton dans la dernière colonne du tableau pour obtenir un suivi mensuel pour chaque réutilisation.

{% hint style="info" %}
Seules les **réutilisations publiées par l’organisation** apparaissent ici, pas celles qui auraient été référencées par d'autres utilisateurs sur vos données.
{% endhint %}
{% endtab %}
{% endtabs %}

{% hint style="info" %}
Pour récupérer ces statistiques de manière automatisée, utilisez l'[API Metrics](../api-de-data.gouv.fr/api-metrics.md).
{% endhint %}

{% hint style="info" %}
Pour en savoir plus sur le suivi des usages de vos données, consultez la page dédiée :\
[Connaître et suivre les usages de ses données](https://guides.data.gouv.fr/guides/guide-qualite/ameliorer-la-qualite-dun-jeu-de-donnees-en-continu/connaitre-et-suivre-les-usages-dun-jeu-de-donnees)
{% endhint %}
