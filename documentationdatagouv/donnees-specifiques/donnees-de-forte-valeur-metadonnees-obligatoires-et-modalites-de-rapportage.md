---
description: >-
  Métadonnées attendues, modalités de remontée et articulation avec INSPIRE pour
  les données de forte valeur.
icon: earth-europe
---

# Données de forte valeur : métadonnées obligatoires et modalités de rapportage

{% hint style="info" %}
**Rappel juridique**

La "Directive Open Data" ([Directive 2019/1024](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32019L1024)) définit les données de forte valeur comme les "_documents détenus par un organisme du secteur public, dont la réutilisation est associée à des bénéfices importants pour la société, l'environnement et l'économie_". Il s'agit alors de les mettre à disposition avec un minimum de restrictions légales et techniques afin d'augmenter leur potentiel de réutilisation et leur impact.

[Un règlement d'exécution (2023/138)](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R0138) établit la liste des ensembles de données de forte valeur.

Les données de forte valeur doivent être mises à disposition gratuitement en vue de leur réutilisation depuis le **9 juin 2024**.

Les données de forte valeur (HVD) ont vocation à remonter sur la plateforme data.gouv.fr dans le cadre des obligations de rapportage établies dans [le règlement d'exécution](https://eur-lex.europa.eu/legal-content/FR/TXT/HTML/?uri=CELEX:32023R0138). Les modalités techniques définies ici font l'objet d'un travail concerté et itératif avec plusieurs parties prenantes, notamment dans le cadre de groupes de travail portés par le CNIG. Des discussions sont en cours sur ces modalités techniques et de nouvelles précisions sont à venir.

Ce guide présente :

* [Le processus global de remontée des données sur data.gouv.fr ;](donnees-de-forte-valeur-metadonnees-obligatoires-et-modalites-de-rapportage.md#processus-global-de-remontee-des-fiches-de-donnees-sur-data.gouv.fr)
* [Les métadonnées obligatoires à renseigner pour les données de forte valeur ;](donnees-de-forte-valeur-metadonnees-obligatoires-et-modalites-de-rapportage.md#metadonnees-obligatoires-pour-les-donnees-de-forte-valeur)
* [Les modalités de rapportage à la Commission européenne ;](donnees-de-forte-valeur-metadonnees-obligatoires-et-modalites-de-rapportage.md#les-modalites-de-rapportage-a-la-commission-europeenne-depuis-data.gouv.fr)
* [L'articulation entre la directive INSPIRE et le règlement d'exécution relatif aux données de forte valeur.](donnees-de-forte-valeur-metadonnees-obligatoires-et-modalites-de-rapportage.md#larticulation-entre-la-directive-inspire-et-le-reglement-dexecution-relatif-aux-donnees-de-forte-valeur)

Il a vocation à être enrichi au gré des nouvelles précisions. Une foire aux questions sera également alimentée.
{% endhint %}

### Processus global de remontée des fiches de données sur data.gouv.fr

Pour les producteurs concernés (cf. [le suivi des publications](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur)), la remontée des données de forte valeur sur data.gouv.fr se déroule selon les étapes suivantes :

{% stepper %}
{% step %}
#### Identification et classification

Les données sont identifiées comme étant de forte valeur et sont classées dans l’une des 6 grandes catégories précisées dans les 6 annexes du règlement d'exécution (géospatiales, météorologiques, etc.). Selon la catégorie associée, les conditions de mise à disposition et les métadonnées obligatoires diffèrent.
{% endstep %}

{% step %}
#### Remontée au niveau national

Les données ainsi identifiées remontent au niveau national en étant :

* soit moissonnées sur [data.gouv.fr](http://data.gouv.fr/) (cf. Moissonnage) ;
* soit publiées directement sur [data.gouv.fr](https://www.data.gouv.fr/) ;
* soit publiées de manière automatisée via API sur [data.gouv.fr](https://www.data.gouv.fr/).
{% endstep %}

{% step %}
#### Remontée au niveau européen

Les données sont moissonnées par [data.europa.eu](https://data.europa.eu/en) pour proposer un catalogue européen des données de forte valeur.
{% endstep %}
{% endstepper %}

***

### Métadonnées obligatoires pour les données de forte valeur

Plusieurs métadonnées sont obligatoires dans le cadre des données de forte valeur.

{% hint style="info" %}
**Titre et description** : le titre et la description des fiches sont obligatoires et à renseigner en français. La traduction automatique dans les autres langues de l'Union européenne est assurée côté [data.europa.eu](https://data.europa.eu/).
{% endhint %}

#### Pour les jeux de données

1. **Une métadonnée identifiant le jeu de données comme étant un HVD** via l'utilisation d'un mot clé "**hvd**".
2. **[Optionnel] Une métadonnée identifiant la catégorie HVD à laquelle la donnée appartient** via les mots clés suivants :

* _Météorologiques_
* _Entreprises et propriété d'entreprises_
* _Géospatiales_
* _Mobilité_
* _Observation de la terre et environnement_
* _Statistiques_

Les mots clés sur data.gouv.fr sont automatiquement normalisés (mis en minuscule, etc.).

3. **Une métadonnée identifiant la sous-catégorie HVD la plus précise** via un thème, obligatoire pour le rapportage 2027. Le vocabulaire est issu du [référentiel européen des catégories de données de forte valeur](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category). Deux cas sont à distinguer :
   * _Les jeux de données moissonnés_ : **l'ajout d'un thème à la source est nécessaire**, en référençant l'URI [du vocabulaire européen](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category) (ou à défaut le vocabulaire GEMET INSPIRE le cas échéant) sur la fiche d'origine. En DCAT-AP HVD, la sous-catégorie se renseigne via la propriété dédiée `dcatap:hvdCategory` ou le thème générique `dcat:theme`, interprété par data.gouv.fr. Pour les métadonnées géospatiales (ISO 19139), voir la [documentation dédiée d'annotation des HVD](https://dataeuropa.gitlab.io/data-provider-manual/hvd/annotation_in_geometadata/). Pour un jeu de données déjà taggé HVD, le thème INSPIRE associé suffit à déduire la sous-catégorie (exemple : _Occupation des terres_ avec l'URI `http://inspire.ec.europa.eu/theme/lc`, qui correspond au concept `http://data.europa.eu/bna/c_b21e1296`) ;
   * _Les jeux de données publiés manuellement_ : l'ajout du thème se fera **par l'équipe data.gouv.fr** pour le rapportage 2027. La sous-catégorie renseignée sera celle indiquée sur [le suivi des publications HVD](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur).

{% hint style="info" %}
Si vous avez un souci sur la sous-catégorie à renseigner, appuyez-vous sur [le suivi des publications HVD](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur). Nous vous invitons à [nous contacter](https://www.data.gouv.fr/support/help/datagouv/autre/#support-tree) si vous constatez une **incohérence ou un manquement dans le suivi**, ou si vous n'avez pas la possibilité d'ajouter un thème à la source sur vos jeux de données moissonnés.
{% endhint %}

{% hint style="info" %}
**Cas du moissonnage de données avec thèmes renseignés** : si vous publiez via un moissonnage supportant les thèmes de vocabulaires contrôlés (ex. : GeoNetwork), un thème portant l'URI d'un concept du [référentiel européen](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category) est automatiquement reconnu par data.gouv.fr : il permet de déduire le mot clé "hvd" (point 1), les mots clés de la catégorie (point 2) ou la sous-catégorie (point 3) ([exemple pour la sous-catégorie Alertes météorologiques](http://data.europa.eu/bna/c_be47b010)). Il n'est donc pas nécessaire de rajouter explicitement les mots clés.
{% endhint %}

4. **La licence des données**. Celle-ci doit être équivalente ou moins restrictive que la [CC BY 4.0 DEED](https://creativecommons.org/licenses/by/4.0/). Nous recommandons la [licence ouverte 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf). En savoir plus sur les [licences utilisables par les administrations](https://www.data.gouv.fr/fr/pages/legal/licences/) ou sur les [conditions de réutilisation qui s'appliquent si aucune licence n'est indiquée](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032255220). Dans l'export DCAT de la fiche sur [data.gouv.fr](https://www.data.gouv.fr/), la [Licence Ouverte 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf) est indiquée équivalente à la [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
5. **Un point de contact** : adresse mail ou formulaire de contact. Il est nécessaire au niveau du jeu de données lorsque l'API est une ressource directement au sein du jeu de données, par exemple un flux OGC référencé dans les distributions (le point de contact de l'API ne peut alors pas être renseigné via un service de données distinct).

{% hint style="info" %}
Si vous publiez par moissonnage, il est préconisé de suivre les bonnes pratiques DCAT-AP, [précisées ici dans le contexte des données de forte valeur](https://semiceu.github.io/DCAT-AP/releases/3.0.1-hvd/#c2), pour disposer d'un **identifiant stable dans le temps**.
{% endhint %}

#### Pour les API

Les API sont modélisées sur [data.gouv.fr](https://www.data.gouv.fr/) sous forme de services de données ("dataservices") et peuvent être publiées ou moissonnées comme les jeux de données.

1. **Une métadonnée identifiant le jeu de données comme étant un HVD** via l'utilisation d'un mot clé "**hvd**".
2. **[Optionnel] Une métadonnée identifiant la catégorie HVD à laquelle la donnée appartient** via les mots clés suivants :

* _Météorologiques_
* _Entreprises et propriété d'entreprises_
* _Géospatiales_
* _Mobilité_
* _Observation de la terre et environnement_
* _Statistiques_

Les mots clés sur data.gouv.fr sont automatiquement normalisés (mis en minuscule, etc.).

3. **Une métadonnée identifiant la sous-catégorie HVD la plus précise** via un thème ajouté à la fiche du service de données, obligatoire pour le rapportage 2027. Le vocabulaire est issu du [référentiel européen des catégories de données de forte valeur](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category). Deux cas sont à distinguer :
   * _Les API moissonnées_ : **l'ajout d'un thème à la source est nécessaire**, en référençant l'URI [du vocabulaire européen](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category) (ou à défaut le vocabulaire GEMET INSPIRE le cas échéant) sur la fiche d'origine. En DCAT-AP HVD, la sous-catégorie se renseigne via la propriété dédiée `dcatap:hvdCategory` ou le thème générique `dcat:theme`, interprété par data.gouv.fr. Pour les métadonnées géospatiales (ISO 19139), voir la [documentation dédiée d'annotation des HVD](https://dataeuropa.gitlab.io/data-provider-manual/hvd/annotation_in_geometadata/). Pour un service de données déjà taggé HVD, le thème INSPIRE associé suffit à déduire la sous-catégorie (exemple : _Occupation des terres_ avec l'URI `http://inspire.ec.europa.eu/theme/lc`, qui correspond au concept `http://data.europa.eu/bna/c_b21e1296`) ;
   * _Les API publiées manuellement_ : l'ajout du thème se fera **par l'équipe data.gouv.fr** pour le rapportage 2027. La sous-catégorie renseignée sera celle indiquée sur [le suivi des publications HVD](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur).

{% hint style="info" %}
Si vous avez un souci sur la sous-catégorie à renseigner, appuyez-vous sur [le suivi des publications HVD](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur). Nous vous invitons à [nous contacter](https://www.data.gouv.fr/support/help/datagouv/autre/#support-tree) si vous constatez une **incohérence ou un manquement dans le suivi**, ou si vous n'avez pas la possibilité d'ajouter un thème à la source sur vos API moissonnées.
{% endhint %}

{% hint style="info" %}
**Cas du moissonnage de données avec thèmes renseignés** : si vous publiez via un moissonnage supportant les thèmes de vocabulaires contrôlés (ex. : GeoNetwork), un thème portant l'URI d'un concept du [référentiel européen](https://op.europa.eu/en/web/eu-vocabularies/dataset/-/resource?uri=http://publications.europa.eu/resource/dataset/high-value-dataset-category) est automatiquement reconnu par data.gouv.fr : il permet de déduire le mot clé "hvd" (point 1), les mots clés de la catégorie (point 2) ou la sous-catégorie (point 3) ([exemple pour la sous-catégorie Alertes météorologiques](http://data.europa.eu/bna/c_be47b010)). Il n'est donc pas nécessaire de rajouter explicitement les mots clés.
{% endhint %}

4. **Un point de contact de l'API** : adresse mail ou formulaire de contact.
5. **La licence des données**. Celle-ci doit être équivalente ou moins restrictive que la [CC BY 4.0 DEED](https://creativecommons.org/licenses/by/4.0/). Nous recommandons la [licence ouverte 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf). En savoir plus sur les [licences utilisables par les administrations](https://www.data.gouv.fr/fr/pages/legal/licences/) ou sur les [conditions de réutilisation qui s'appliquent si aucune licence n'est indiquée](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032255220). Dans l'export DCAT de la fiche sur [data.gouv.fr](https://www.data.gouv.fr/), la [Licence Ouverte 2.0](https://www.etalab.gouv.fr/wp-content/uploads/2017/04/ETALAB-Licence-Ouverte-v2.0.pdf) est indiquée équivalente à la [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
6. **L'URL d'accès à l'API** : l'adresse du point d'accès (endpoint) à appeler pour utiliser l'API.
7. **Un lien vers une page web de description de la qualité de service de cette API**. Par exemple, un lien vers un SLA (service-level agreement). Cette page doit être renseignée dans les métadonnées, via la documentation technique ou fonctionnelle sur [data.gouv.fr](https://www.data.gouv.fr/).
8. **Un lien vers la documentation dans un format standard** pour les machines ou les utilisateurs humains. Par exemple, au format OpenAPI.

{% hint style="info" %}
Si vous publiez par moissonnage, il est préconisé de suivre les bonnes pratiques DCAT-AP, [précisées ici dans le contexte des données de forte valeur](https://semiceu.github.io/DCAT-AP/releases/3.0.1-hvd/#c2), pour disposer d'un **identifiant stable dans le temps**.
{% endhint %}

{% hint style="info" %}
**Bon à savoir** : pour les services géographiques moissonnés (ex. OGC services), le document de capacités sert de documentation technique du service si l'URL pointe vers le `request=GetCapabilities`.
{% endhint %}

***

### Les modalités de rapportage à la Commission européenne depuis data.gouv.fr

Les États membres de l'Union européenne sont soumis à une obligation de rapportage tous les deux ans auprès de la Commission européenne, dans le cadre du [règlement d'exécution](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=PI_COM:C\(2022\)9562) (article 5).

**Les producteurs de données ne sont pas responsables de ce rapportage. Celui-ci se base sur le catalogue** [**data.europa.eu**](https://data.europa.eu/) **qui moissonne les informations depuis** [**data.gouv.fr**](http://data.gouv.fr/) **via un vocabulaire spécifique** [**Data Catalogue Vocabulary**](https://w3c.github.io/dxwg/dcat/) **(DCAT) HVD**.

Avec les données correctement remontées au niveau européen, [data.europa.eu](https://data.europa.eu/) a une vision générale des HVD par État membre ([exemple pour la France](https://data.europa.eu/data/datasets?locale=en\&minScoring=0\&is_hvd=true\&page=1\&dataScope=countryData\&country=fr)). Afin de faciliter la création du rapport, la Commission européenne met à disposition un [outil de rapportage HVD (HVD reporting tool)](https://data.europa.eu/apps/hvd-reporting-tool/) basé sur des [requêtes SPARQL](https://dataeuropa.gitlab.io/data-provider-manual/hvd/sparql_queries/) qui construisent l'ensemble des métadonnées attendues (les ensembles de données, les licences, les liens API, etc.) à partir des informations disponibles sur [data.europa.eu](https://data.europa.eu/).

[Voir plus d'information sur ces outils de rapportage via data.europa.eu](https://dataeuropa.gitlab.io/data-provider-manual/hvd/Reporting_guidelines_for_HVDs/).

L'équipe data.gouv.fr met à disposition un [suivi de l'ouverture des données de forte valeur](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur), qui donne un aperçu, par producteur, de l'avancement de la publication des ensembles de données de forte valeur identifiés par la Commission européenne. Pour chaque ensemble concerné, ce suivi sélectionne automatiquement l'API (service de données) la plus pertinente associée à la donnée, afin d'évaluer sa mise à disposition.

***

#### Chronologie

* **Avant le 10 janvier 2027,** les organisations et ministères doivent s’assurer que leurs jeux de données HVD sont :
  * accessibles via API ;
  * accompagnés des métadonnées attendues ;
  * directement consultables depuis la fiche associée ;
  * correctement renseignés sur le [suivi de l'ouverture des données de forte valeur](https://www.data.gouv.fr/suivi-de-publication/donnees-de-forte-valeur).

{% hint style="info" %}
Les producteurs sont également tenus de justifier la non-disponibilité des données, que ce soit en téléchargement ou via une API, en détaillant : **les raisons** de cette non-disponibilité, les **actions en cours** pour y remédier, et le **calendrier prévisionnel** détaillant les étapes de mise à disposition. Ces informations peuvent être transmises sous forme d’un tableau à data.gouv.fr (voir exemple ci-dessous) :

* API/Téléchargement
* Nom du HVD
* URL du jeu de données
* Producteur
* Raisons
* Actions en cours
* Calendrier prévisionnel

_Ex. : API_

_Ex. : Domaine de l'eau_
{% endhint %}

***

### L'articulation entre la directive INSPIRE et le règlement d'exécution relatif aux données de forte valeur

{% hint style="info" %}
**INSPIRE** est une directive qui vise à établir une infrastructure d'information géographique pour l'environnement, à l'échelle européenne.

**"Données de forte valeur"** découle de la directive Open Data et est un label attribué à des données dont la mise en open data peut générer un impact économique, social et environnemental significatif.

La remontée des données INSPIRE se fait via le [géocatalogue](https://www.geocatalogue.fr/), portail national géré par le Bureau de recherches géologiques et minières (BRGM) et dédié aux données géographiques.

La remontée des données de forte valeur, quant à elle, se fait via [data.gouv.fr](https://www.data.gouv.fr/fr/), la plateforme nationale des données publiques françaises, gérée par la Direction interministérielle du numérique (DINUM).
{% endhint %}

Cependant, pour 3 catégories d'ensembles de données de forte valeur, [la directive INSPIRE](https://eur-lex.europa.eu/legal-content/FR/ALL/?uri=celex%3A32007L0002) et le règlement d'exécution se rapportant aux données de forte valeur se recoupent et se renforcent :

* **Les données géospatiales**
* **Les données sur l’observation de la Terre et l’environnement**
* **Les données de mobilité**

**Dans ce cas, les métadonnées doivent également respecter le cadre défini par** [**la directive INSPIRE**](https://eur-lex.europa.eu/legal-content/FR/ALL/?uri=celex%3A32007L0002) **.**

Pour éviter une double saisie, les producteurs de données ne produisent et ne maintiennent qu'une seule fiche, répondant aux deux législations. La remontée se fait ensuite de manière automatique au niveau européen pour répondre à ces deux obligations.

Voici **une proposition de schéma de rapportage** dans le cas de jeux de données concernés à la fois par la directive INSPIRE et le règlement d'exécution se rapportant aux données de forte valeur :

![](<../.gitbook/assets/image (21)>)

Schéma de remontée d'une fiche de données HVD et INSPIRE à l'Europe

Pour qu’une même fiche de données soit doublement moissonnée mais ne soit pas créée de manière dupliquée au niveau européen, il est important que **l’identifiant de la fiche de données soit stable dans le temps et correctement préservé au cours des différents moissonnages**.

Les producteurs de données doivent donc être particulièrement vigilants lors de la mise en place des différents moissonnages.

La question des identifiants fait l’objet d’[un point et d'une recommandation](https://github.com/cnigfr/metadonnee/issues/28) lors du [groupe de travail métadonnées du CNIG](https://cnig.gouv.fr/gt-metadonnees-a958.html).
