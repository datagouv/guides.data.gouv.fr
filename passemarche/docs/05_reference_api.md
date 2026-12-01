# Référence API - Passe Marché

### Vue d'ensemble

Cette référence technique détaille tous les endpoints disponibles dans l'API Passe Marché pour l'intégration des plateformes de marchés publics. L'API suit les standards REST avec authentification OAuth2.

### Base URL et Versioning

```
Version API: v1
```

| Environnement | Base URL                                   |
| ------------- | ------------------------------------------ |
| Sandbox       | `https://sandbox.passemarche.data.gouv.fr` |
| Staging       | `https://staging.passemarche.data.gouv.fr` |
| Preprod       | `https://preprod.passemarche.data.gouv.fr` |
| Production    | `https://passemarche.data.gouv.fr`         |

Tous les endpoints API sont préfixés par `/api/v1/`.

[**Documentation complète des environnements**](08_environnements.md)

### Authentification

Tous les endpoints API (sauf OAuth) requièrent un token d'accès valide dans l'en-tête `Authorization`.

```http
Authorization: Bearer {access_token}
```

Consultez la [Documentation OAuth](02_authentification_oauth.md) pour l'obtention du token.

### Format des Réponses

#### Réponses de Succès

* **Content-Type** : `application/json`
* **Encoding** : UTF-8
* **Format** : JSON structuré

#### Réponses d'Erreur

```json
{
  "error": "Description de l'erreur",
  "errors": ["Détail erreur 1", "Détail erreur 2"]
}
```

### Codes de Statut HTTP

| Code | Signification         | Description                       |
| ---- | --------------------- | --------------------------------- |
| 200  | OK                    | Requête réussie                   |
| 201  | Created               | Ressource créée avec succès       |
| 400  | Bad Request           | Paramètres de requête invalides   |
| 401  | Unauthorized          | Token manquant ou invalide        |
| 403  | Forbidden             | Accès refusé pour cette ressource |
| 404  | Not Found             | Ressource non trouvée             |
| 422  | Unprocessable Content | Erreurs de validation             |
| 429  | Too Many Requests     | Limite de taux dépassée           |
| 500  | Internal Server Error | Erreur serveur interne            |

***

## Endpoints OAuth

### Obtenir un Token d'Accès

Authentification via le flux OAuth2 Client Credentials.

#### `POST /oauth/token`

**Paramètres de Requête**

**En-têtes** :

```http
Content-Type: application/x-www-form-urlencoded
```

**Corps** (form-encoded) :

```
grant_type=client_credentials
client_id={votre_client_id}
client_secret={votre_client_secret}
scope=api_access
```

**Réponse de Succès (200)**

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 86400,
  "scope": "api_access"
}
```

**Réponses d'Erreur**

**401 - Client invalide** :

```json
{
  "error": "invalid_client",
  "error_description": "Client authentication failed"
}
```

**401 - Éditeur non autorisé** :

```json
{
  "error": "invalid_client",
  "error_description": "Editor is not authorized or active"
}
```

**400 - Grant type invalide** :

```json
{
  "error": "unsupported_grant_type",
  "error_description": "The authorization grant type is not supported"
}
```

***

## Endpoints API Métier

### Gestion des Marchés Publics

#### Créer un Marché Public

Création d'un nouveau marché public par une plateforme de marchés publics autorisée.

**`POST /api/v1/public_markets`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Corps de Requête** :

```json
{
  "public_market": {
    "name": "Fourniture de matériel informatique",
    "lots": [
      {"name": "Lot 1 - Ordinateurs portables", "cpv_code": "30213100-6", "lot_type_code": "supplies"},
      {"name": "Lot 2 - Serveurs et infrastructure", "lot_type_code": "services"}
    ],
    "deadline": "2024-12-31T23:59:59Z",
    "siret": "13002526500013",
    "market_type_codes": ["supplies", "services"],
    "provider_user_id": "user-acheteur-42"
  }
}
```

**Paramètres**

| Champ               | Type     | Requis | Description                                                     | Contraintes                       |
| ------------------- | -------- | ------ | --------------------------------------------------------------- | --------------------------------- |
| `name`              | string   | Oui    | Nom du marché public                                            | Max 255 caractères                |
| `deadline`          | datetime | Oui    | Date limite candidature                                         | Format ISO 8601, futur            |
| `siret`             | string   | Oui    | SIRET de l'organisation publique (14 chiffres, validation Luhn) | Exactement 14 chiffres numériques |
| `market_type_codes` | array    | Oui    | Types de marché                                                 | Au moins 1 élément                |
| `lots`              | array    | Non    | Liste des lots du marché                                        | Chaque lot requiert un `name`     |
| `provider_user_id`  | string   | Non    | Identifiant de l'utilisateur côté éditeur (acheteur)            | Max 255 caractères                |

**Propriétés d'un lot**

| Champ           | Type   | Requis | Description           | Contraintes                                                                                                                                          |
| --------------- | ------ | ------ | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`          | string | Oui    | Nom du lot            | Max 255 caractères                                                                                                                                   |
| `cpv_code`      | string | Non    | Code CPV du lot       | Format `XXXXXXXX-X` (8 chiffres, tiret, 1 chiffre)                                                                                                   |
| `lot_type_code` | string | Non    | Type de marché du lot | `supplies`, `services` ou `works` (toute autre valeur, y compris `defense`, renvoie une 422). Si absent, le lot prend le premier `market_type_codes` |

> **Types transmis pour tous les lots** : quand chaque lot est envoyé avec un `lot_type_code`, la plateforme est considérée comme la source de vérité. L'acheteur ne voit pas l'écran de configuration des lots et ne peut pas modifier leur type dans Passe Marché. Si au moins un lot n'a pas de `lot_type_code`, l'acheteur garde la main sur la configuration des lots.

**Types de Marché Valides**

| Code       | Description                     |
| ---------- | ------------------------------- |
| `supplies` | Fournitures                     |
| `services` | Services                        |
| `works`    | Travaux                         |
| `defense`  | Défense (ne peut pas être seul) |

**Réponse de Succès (201)**

```json
{
  "identifier": "VR-2024-A1B2C3D4E5F6",
  "configuration_url": "${BASE_URL}/buyer/public_markets/VR-2024-A1B2C3D4E5F6/setup"
}
```

**Réponses d'Erreur**

**422 - Erreurs de validation** :

```json
{
  "errors": {
    "name": ["Le nom du marché ne peut pas être vide"],
    "deadline": ["La date limite ne peut pas être vide"],
    "market_type_codes": ["Les types de marché ne peuvent pas être vides"]
  }
}
```

**422 - Type de lot inconnu** :

```json
{
  "errors": {
    "lots": ["Lot 2 : le type « travaux » n'est pas reconnu (valeurs acceptées : works, services, supplies)"]
  }
}
```

**422 - Type défense seul** :

```json
{
  "errors": {
    "market_type_codes": ["Le marché de défense ne peut pas être le seul type sélectionné"]
  }
}
```

**422 - SIRET invalide** :

```json
{
  "errors": {
    "siret": ["n'est pas valide"]
  }
}
```

#### Mettre à jour la DLRO d'un Marché

Mise à jour de la date limite de remise des offres (DLRO) d'un marché existant. Chaque modification est historisée (ancienne valeur, nouvelle valeur, horodatage).

> **Disponible avant et après publication.** C'est le seul champ modifiable une fois le marché publié — la configuration wizard (lots, types, etc.) reste verrouillée.

**`PATCH /api/v1/public_markets/{identifier}`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Paramètres de chemin**

| Paramètre    | Type   | Description                                   |
| ------------ | ------ | --------------------------------------------- |
| `identifier` | string | Identifiant du marché (format VR-YYYY-XXXXXX) |

**Corps de Requête** :

```json
{
  "public_market": {
    "deadline": "2025-03-31T17:00:00Z"
  }
}
```

**Paramètres**

| Champ      | Type     | Requis | Description          | Contraintes     |
| ---------- | -------- | ------ | -------------------- | --------------- |
| `deadline` | datetime | Oui    | Nouvelle date limite | Format ISO 8601 |

**Réponse de Succès (200)**

```json
{
  "identifier": "VR-2024-A1B2C3D4E5F6",
  "deadline": "2025-03-31T17:00:00Z"
}
```

**Réponses d'Erreur**

**404 - Marché non trouvé ou n'appartient pas à l'éditeur** :

```json
{
  "error": "Resource not found"
}
```

**422 - Deadline manquante** :

```json
{
  "errors": {
    "deadline": ["doit être rempli(e)"]
  }
}
```

#### **Auteur des modifications**

Pour que l'historique des modifications identifie l'auteur (plutôt qu'un auteur vide), transmettez le paramètre `provider_user_id` (identifiant de l'acheteur côté éditeur) lors de la création du marché. Sans ce paramètre, les modifications restent historisées mais sans auteur identifié.

#### **Publier un Marché**

Publication d'un marché configuré, verrouillant définitivement sa configuration. La DLRO reste modifiable après publication via `PATCH /api/v1/public_markets/{identifier}`.

**`POST /api/v1/public_markets/{identifier}/publish`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Paramètres de chemin**

| Paramètre    | Type   | Description                                   |
| ------------ | ------ | --------------------------------------------- |
| `identifier` | string | Identifiant du marché (format VR-YYYY-XXXXXX) |

**Pré-conditions**

* Le marché doit avoir été configuré par l'acheteur (statut `completed`)
* Le marché ne doit pas déjà être publié

**Réponse de Succès (200)**

```json
{
  "identifier": "VR-2024-A1B2C3D4E5F6",
  "published_at": "2024-06-20T09:00:00Z"
}
```

**Réponses d'Erreur**

**404 - Marché non trouvé ou n'appartient pas à l'éditeur** :

```json
{
  "error": "Resource not found"
}
```

**422 - Configuration non finalisée** :

```json
{
  "errors": {
    "base": ["Le marché n'a pas encore été configuré."]
  }
}
```

**422 - Marché déjà publié** :

```json
{
  "errors": {
    "base": ["Le marché a déjà été publié."]
  }
}
```

#### Télécharger la Synthèse de Configuration

Téléchargement du PDF récapitulant la configuration du marché, généré lors de la finalisation par l'acheteur (étape `summary` du wizard).

**`GET /api/v1/public_markets/{identifier}/configuration_summary`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
```

**Réponse de Succès (200)**

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="configuration_summary_VR-2024-A1B2C3D4E5F6.pdf"

[Binary PDF content]
```

**Réponses d'Erreur**

**404 - Marché non trouvé ou n'appartient pas à l'éditeur** :

```json
{
  "error": "Resource not found"
}
```

**404 - Synthèse non disponible** :

```json
{
  "error": "Configuration summary not available"
}
```

***

### Gestion des Candidatures

#### Créer une Candidature

Création d'une nouvelle candidature pour un marché public existant.

**`POST /api/v1/public_markets/{market_identifier}/market_applications`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
Content-Type: application/json
```

**Corps de Requête** :

```json
{
  "market_application": {
    "siret": "12345678901234",
    "provider_user_id": "user-candidat-7",
    "application_mode": "solo",
    "lot_ids": [101, 103]
  }
}
```

**Paramètres**

| Paramètre                       | Type   | Requis       | Description                                          | Contraintes                                                                  |
| ------------------------------- | ------ | ------------ | ---------------------------------------------------- | ---------------------------------------------------------------------------- |
| `market_identifier`             | string | Oui          | Identifiant du marché                                | Format VR-YYYY-XXXXXXXXXXXX                                                  |
| `siret`                         | string | Non          | SIRET de l'entreprise                                | 14 chiffres exactement                                                       |
| `provider_user_id`              | string | Non          | Identifiant de l'utilisateur côté éditeur (candidat) | Max 255 caractères                                                           |
| <p><br>l<code>ot_ids</code></p> | array  | Non          | Lots choisis par le candidat sur la plateforme       | Tableau non vide d'entiers : les `id` des lots du webhook `market.completed` |
| `application_mode`              | string | Si `lot_ids` | Type de candidature choisi sur la plateforme         | `"solo"` ou `"groupement"`                                                   |

**Note** : Le SIRET peut être omis à la création et fourni lors de l'étape d'identification.

**Lots choisis sur la plateforme** : avec `"application_mode": "solo"`, les `lot_ids` transmis sont repris en lecture seule et le candidat reste en candidature individuelle. Avec `"groupement"`, `lot_ids` n'est pas pris en compte : la répartition des lots entre le mandataire et les co-traitants se fait dans Passe Marché. Un nouvel appel en `"solo"` pour le même SIRET remplace la sélection. Le détail est dans « Flux candidat », section « Transmettre les lots choisis sur la plateforme ».

Un appel sans `lot_ids` rend la sélection à nouveau modifiable par le candidat dans Passe Marché : les lots déjà choisis sont conservés. Après la date limite de dépôt, envoyer des lots différents de ceux de la candidature déposée renvoie une erreur `422` (`errors.lot_ids`) ; renvoyer les mêmes lots renvoie la candidature normalement.

**Réponse de Succès (201)**

```json
{
  "identifier": "FT20240615A1B2C3D4",
  "application_url": "${BASE_URL}/candidate/market_applications/FT20240615A1B2C3D4/company_identification"
}
```

**Réponses d'Erreur**

**404 - Marché non trouvé** :

```json
{
  "error": "Public market not found"
}
```

**403 - Marché non accessible** :

```json
{
  "error": "Forbidden"
}
```

**422 - SIRET invalide** :

````json
{
  "errors": [
    "Siret is invalid"
  ]
**422 - Lots invalides** : la candidature n'est ni créée ni modifiée.

```json
{
  "errors": {
    "lot_ids": [
      "Un ou plusieurs lots sélectionnés n'appartiennent pas à ce marché"
    ]
  }
}
```

Messages possibles dans `errors.lot_ids` :

* « Vous devez sélectionner au moins un lot » : tableau vide, `null`, nombre seul ou objet
* « Un ou plusieurs identifiants de lot ne sont pas valides » : valeur qui n'est pas un entier positif
* « Un ou plusieurs lots sélectionnés n'appartiennent pas à ce marché » : lot inconnu ou d'un autre marché
}
````

**422 - Lots ou type de candidature invalides** : la candidature n'est ni créée ni modifiée.

```json
{
  "errors": {
    "lot_ids": [
      "Un ou plusieurs lots sélectionnés n'appartiennent pas à ce marché"
    ]
  }
}
```

Messages possibles :

* `errors.application_mode` : « Le type de candidature (application\_mode) est obligatoire quand des lots sont transmis : « solo » ou « groupement » »
* `errors.lot_ids` : « Vous devez sélectionner au moins un lot » (tableau vide, `null`, nombre seul ou objet)
* `errors.lot_ids` : « Un ou plusieurs identifiants de lot ne sont pas valides » (valeur qui n'est pas un entier positif)
* `errors.lot_ids` : « Un ou plusieurs lots sélectionnés n'appartiennent pas à ce marché » (lot inconnu ou d'un autre marché)

#### Télécharger l'Attestation

Téléchargement de l'attestation PDF d'une candidature finalisée.

**`GET /api/v1/market_applications/{identifier}/attestation`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
```

**Paramètres**

| Paramètre    | Type   | Description                   |
| ------------ | ------ | ----------------------------- |
| `identifier` | string | Identifiant de la candidature |

**Conditions**

* Candidature en statut `completed`
* Attestation générée et disponible
* Éditeur autorisé pour cette candidature

**Réponse de Succès (200)**

```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="attestation_FT20240615A1B2C3D4.pdf"
Content-Length: 245760

[Binary PDF content]
```

**Réponses d'Erreur**

**404 - Candidature non trouvée** :

```json
{
  "error": "Market application not found"
}
```

**422 - Candidature non finalisée** :

```json
{
  "error": "Application not completed"
}
```

**404 - Attestation non disponible** :

```json
{
  "error": "Attestation not available"
}
```

#### Télécharger le Dossier Complet

Téléchargement de l'archive ZIP contenant tous les documents de candidature.

**`GET /api/v1/market_applications/{identifier}/documents_package`**

**En-têtes** :

```http
Authorization: Bearer {access_token}
```

**Paramètres**

| Paramètre    | Type   | Description                   |
| ------------ | ------ | ----------------------------- |
| `identifier` | string | Identifiant de la candidature |

**Conditions**

* Candidature en statut `completed`
* Archive générée et disponible
* Éditeur autorisé pour cette candidature

**Réponse de Succès (200)**

```http
HTTP/1.1 200 OK
Content-Type: application/zip
Content-Disposition: attachment; filename="documents_package_FT20240615A1B2C3D4.zip"
Content-Length: 1048576

[Binary ZIP content]
```

**Réponses d'Erreur**

**404 - Candidature non trouvée** :

```json
{
  "error": "Market application not found"
}
```

**422 - Candidature non finalisée** :

```json
{
  "error": "Application not completed"
}
```

**404 - Dossier non disponible** :

```json
{
  "error": "Documents package not available"
}
```

***

## Gestion des Erreurs Avancées

### Types d'Erreur par Endpoint

#### Erreurs d'Authentification

**Token manquant** :

```json
{
  "error": "Not authorized"
}
```

**Token expiré** :

```json
{
  "error": "Not authorized"
}
```

**Scope insuffisant** :

```json
{
  "error": "Forbidden"
}
```

#### Erreurs de Validation

Toutes les erreurs de validation prennent la forme `{"errors": {"champ": ["message"]}}`.

**Valeur trop longue** :

```json
{
  "errors": {
    "provider_user_id": ["est trop long (255 caractères maximum)"]
  }
}
```

**Valeur manquante** :

```json
{
  "errors": {
    "name": ["Le nom du marché ne peut pas être vide"]
  }
}
```

**Note** : `deadline` n'est validé que sur sa présence (`presence: true`) ; il n'existe pas de contrainte "doit être dans le futur" côté API.

#### Re-candidature

Il n'y a pas d'erreur "candidature déjà existante" : si une candidature complétée existe déjà pour le même SIRET sur un marché dont la deadline n'est pas dépassée, l'appel `POST .../market_applications` la remet à zéro plutôt que de la refuser. Voir [Flux Candidat](04_flux_candidat.md#comportement-en-cas-de-re-candidature).

### Gestion des Timeouts

#### Timeouts par Défaut

* **Connexion** : 30 secondes
* **Lecture** : 60 secondes
* **Téléchargement** : 300 secondes (5 minutes)

#### Recommandations Clients

**Recommandations techniques** :

* Utiliser des timeouts adaptés (30s standard, 300s téléchargements)
* Implémenter une stratégie de retry avec backoff exponentiel
* Gérer les codes d'erreur non récupérables (400, 401, 403)
* Logger les erreurs pour débogage

**🔗 Configuration avancée** : [Scripts de Référence - Client curl avec retry](99_scripts_reference.md#client-curl-avec-retry)

### Limitation de Taux (Rate Limiting)

#### Limites par Platforme de marchés publics

* **Authentification** : 60 requêtes/heure
* **API générale** : 1000 requêtes/heure
* **Téléchargements** : 100 requêtes/heure

#### En-têtes de Réponse

```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1640995200
```

#### Réponse Limite Dépassée (429)

```json
{
  "error": "Rate limit exceeded",
  "retry_after": 3600
}
```

***

## Exemples d'Utilisation Complète

### Scripts d'Intégration

**Fonctionnalités disponibles** :

* **Workflow complet** : Création marché → configuration → candidature → téléchargement
* **Gestion d'erreurs robuste** : Analyse automatique des codes HTTP avec actions suggérées
* **Retry intelligent** : Backoff exponentiel avec gestion des erreurs non-récupérables
* **Logging structuré** : Traçabilité complète des appels API

**🔗 Scripts complets** : [Scripts de Référence - Workflows et gestion d'erreurs](99_scripts_reference.md#workflows-api)

Cette référence API fournit tous les détails techniques nécessaires pour une intégration complète et robuste avec l'API Passe Marché.
