---
description: Demander un DOI et comprendre les conséquences pour un jeu de données.
icon: fingerprint
---

# Associer un DOI à un jeu de données

## Associer un DOI à un jeu de données

Cette page explique comment demander un DOI pour un jeu de données publié sur data.gouv.fr. Elle présente aussi les conséquences de son attribution.

{% hint style="info" %}
Un DOI (_Digital Object Identifier_) est un identifiant unique et pérenne. Il permet de citer une ressource et de la retrouver durablement.
{% endhint %}

### Qui peut demander un DOI ?

L’équipe data.gouv.fr crée les DOI sur demande. Un producteur, un réutilisateur ou un chercheur peut faire cette demande, avec ou sans compte.

La création exige toujours l’accord du producteur.

Le jeu de données doit remplir ces conditions :

* être publié par une organisation ;
* être public, sans être brouillon ni archivé ;
* ne pas déjà disposer d’un DOI.

### Demander un DOI

1. Ouvrez la page du jeu de données.
2. Sélectionnez l’onglet **Informations**.
3. À la ligne **DOI**, cliquez sur **Demander un DOI**.
4. Indiquez votre adresse e-mail et le motif de la demande.
5. Cliquez sur **Envoyer la demande**.

Un message confirme l’envoi. L’équipe du support étudie la demande et répond à l’adresse indiquée.

Si la demande vient d’une autre personne, l’équipe contacte le producteur. Le DOI est créé seulement après son accord.

### Vérifier le DOI

Le DOI apparaît dans l’onglet **Informations** une fois créé. Vous pouvez le copier depuis cette page.

Il prend la forme d’un lien `https://doi.org/...`. Ce lien renvoie vers la page du jeu de données.

Les membres de l’organisation retrouvent aussi le DOI dans l’onglet **Métadonnées** de l’espace d’administration.

Pour savoir comment utiliser cet identifiant dans une référence, consultez [citer-un-jeu-de-donnees.md](../reutilisations/citer-un-jeu-de-donnees.md "mention").

### Ce qu’implique un DOI

Un DOI est définitif. Il doit toujours mener à une page accessible.

#### Actions impossibles

Après l’attribution d’un DOI, vous ne pouvez plus :

* supprimer le jeu de données ;
* le repasser en brouillon ;
* retirer ou remplacer son DOI.

Vous pouvez l’archiver pour ne plus le mettre en avant. Il reste alors accessible par lien direct et son DOI continue de fonctionner.

#### Actions possibles

Vous pouvez toujours modifier les métadonnées et les fichiers. Vous pouvez aussi archiver, désarchiver ou transférer le jeu de données.

Consultez [modifier-un-jeu-de-donnees.md](modifier-un-jeu-de-donnees.md "mention") pour la gestion courante, le transfert et la suppression des jeux sans DOI.

### Informations enregistrées avec le DOI

Le DOI est enregistré auprès de DataCite. Il associe le jeu de données à son titre, son organisation, son année de création et sa page data.gouv.fr.

Le titre et le nom de l’organisation sont mis à jour chez DataCite lorsqu’ils changent. Le DOI suit aussi le jeu de données en cas de transfert.

### Jeux de données moissonnés

Un DOI déclaré par une plateforme source est repris lors du moissonnage. Il s’affiche dans l’onglet **Informations** avec la mention **Moissonné** dans l’administration.

Ce DOI reste géré par la plateforme d’origine. data.gouv.fr ne crée pas de second DOI pour ce jeu de données.

Lorsqu’une source est supprimé, un jeu moissonné avec un DOI créé par data.gouv.fr est archivé. Il n’est pas supprimé.

Pour comprendre le fonctionnement du moissonnage, consultez [comprendre-le-moissonnage](../moissonnage/comprendre-le-moissonnage/ "mention").
