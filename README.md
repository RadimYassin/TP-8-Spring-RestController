# API REST - Gestion de Comptes Bancaires

## 📋 Description

Application Spring Boot REST API pour la gestion de comptes bancaires avec support JSON et XML.

## 📑 Table des Matières

- [Technologies Utilisées](#️-technologies-utilisées)
- [Aperçu Visuel du Projet](#-aperçu-visuel-du-projet)
- [Structure du Projet](#-structure-du-projet)
- [Démarrage de l'Application](#-démarrage-de-lapplication)
- [Console H2](#-accès-à-la-console-h2)
- [Documentation Swagger](#-documentation-swagger)
- [Tests avec Postman](#-tests-avec-postman)
  - [Créer un Compte (POST)](#1--créer-un-compte-post)
  - [Récupérer Tous les Comptes (GET)](#2--récupérer-tous-les-comptes-get)
  - [Récupérer un Compte par ID (GET)](#3--récupérer-un-compte-par-id-get)
  - [Mettre à Jour un Compte (PUT)](#4-️-mettre-à-jour-un-compte-put)
  - [Supprimer un Compte (DELETE)](#5--supprimer-un-compte-delete)
- [Collection Postman](#️-collection-postman)
- [Notes Importantes](#-notes-importantes)
- [Dépannage](#-dépannage)
- [Guide Visuel Complet](#-guide-visuel-complet-des-opérations)
- [Récapitulatif des Endpoints](#-récapitulatif-des-endpoints)

## 🛠️ Technologies Utilisées

- **Spring Boot** 3.5.7
- **Spring Data JPA** - Persistence des données
- **H2 Database** - Base de données en mémoire
- **Lombok** - Réduction du code boilerplate
- **SpringDoc OpenAPI** - Documentation API (Swagger)
- **Jackson XML** - Support du format XML
- **Java** 17

## 🎨 Aperçu Visuel du Projet

Cette application démontre les fonctionnalités CRUD complètes (Create, Read, Update, Delete) pour la gestion de comptes bancaires:

### ✨ Fonctionnalités Principales

- ✅ **API REST complète** - CRUD avec support JSON et XML
- ✅ **Documentation interactive** - Interface Swagger UI
- ✅ **Base de données H2** - Console web intégrée
- ✅ **Validation des données** - Types de compte (COURANT/EPARGNE)
- ✅ **Architecture moderne** - Spring Boot 3.5.7 + JPA + Lombok

### 🖼️ Captures d'Écran des Fonctionnalités

Les sections suivantes de ce document incluent des captures d'écran détaillées pour:
- 📱 **Interface Swagger UI** - Documentation et test interactif des endpoints
- 💾 **Console H2** - Visualisation de la base de données
- 🔧 **Tests Postman** - Démonstrations complètes de toutes les opérations CRUD

## 📦 Structure du Projet

```
spring/
├── src/
│   ├── main/
│   │   ├── java/ma/rest/spring/
│   │   │   ├── Application.java          # Point d'entrée de l'application
│   │   │   ├── controllers/
│   │   │   │   └── CompteController.java # Endpoints REST
│   │   │   ├── entities/
│   │   │   │   ├── Compte.java          # Entité Compte
│   │   │   │   └── TypeCompte.java      # Enum Type de compte
│   │   │   └── repositories/
│   │   │       └── CompteRepository.java # Repository JPA
│   │   └── resources/
│   │       └── application.properties    # Configuration
│   └── test/
├── pom.xml
└── README.md
```

## 🚀 Démarrage de l'Application

### Prérequis
- Java 17+
- Maven

### Commandes de Lancement

**Windows (PowerShell):**
```powershell
cd "c:\Users\ROG\Desktop\tp sgar\spring"
.\mvnw.cmd spring-boot:run
```

**Linux/Mac:**
```bash
cd "c:/Users/ROG/Desktop/tp sgar/spring"
./mvnw spring-boot:run
```

L'application démarre sur le port **8082**.

## 📊 Accès à la Console H2

- URL: http://localhost:8082/h2-console
- JDBC URL: `jdbc:h2:mem:banque`
- Username: `sa`
- Password: *(laisser vide)*

## 📖 Documentation Swagger

Accéder à la documentation interactive de l'API:
- Swagger UI: http://localhost:8082/swagger-ui.html
- OpenAPI JSON: http://localhost:8082/v3/api-docs

### Interface Swagger UI

![Swagger UI](images/swagger.png)

L'interface Swagger offre une documentation interactive de tous les endpoints disponibles:
- **GET** `/banque/comptes/{id}` - Récupérer un compte spécifique
- **PUT** `/banque/comptes/{id}` - Mettre à jour un compte
- **DELETE** `/banque/comptes/{id}` - Supprimer un compte
- **GET** `/banque/comptes` - Récupérer tous les comptes
- **POST** `/banque/comptes` - Créer un nouveau compte

### Console H2 - Base de Données

#### Connexion à la Console H2
![H2 Console Login](images/1.png)

Interface de connexion à la console H2 avec les paramètres:
- **Driver Class**: `org.h2.Driver`
- **JDBC URL**: `jdbc:h2:mem:banque`
- **User Name**: `sa`
- **Password**: *(vide)*

#### Visualisation des Données
![H2 Database View](images/2.png)

Console H2 montrant la table `COMPTE` avec les données persistées:
- Structure de la table avec les colonnes: `ID`, `DATE_CREATION`, `SOLDE`, `TYPE`
- Aperçu des données stockées en mémoire
- Interface SQL pour exécuter des requêtes personnalisées

---

# 🧪 Tests avec Postman

## Configuration Postman

### Base URL
```
http://localhost:8082/banque
```

### Headers Communs
Pour les requêtes **JSON**:
```
Content-Type: application/json
Accept: application/json
```

Pour les requêtes **XML**:
```
Content-Type: application/xml
Accept: application/xml
```

---

## 📌 Endpoints Disponibles

### 1. ➕ Créer un Compte (POST)

**Endpoint:** `POST /banque/comptes`

#### Format JSON

**URL:** `http://localhost:8082/banque/comptes`

**Headers:**
```
Content-Type: application/json
Accept: application/json
```

**Body (JSON):**
```json
{
    "solde": 5000.00,
    "dateCreation": "2024-10-31",
    "type": "COURANT"
}
```

**Exemple avec compte EPARGNE:**
```json
{
    "solde": 15000.00,
    "dateCreation": "2024-10-31",
    "type": "EPARGNE"
}
```

**Réponse attendue (Status: 200 OK):**
```json
{
    "id": 1,
    "solde": 5000.00,
    "dateCreation": "2024-10-31",
    "type": "COURANT"
}
```

#### Démonstration Postman - Création en JSON
![Create Compte JSON](images/create.png)

Capture d'écran montrant:
- Méthode **POST** vers `/banque/comptes`
- Headers configurés pour JSON
- Body avec les données du nouveau compte (solde: 5000, type: COURANT)
- Réponse **200 OK** avec le compte créé incluant l'ID généré automatiquement

#### Format XML

**Headers:**
```
Content-Type: application/xml
Accept: application/xml
```

**Body (XML):**
```xml
<Compte>
    <solde>5000.00</solde>
    <dateCreation>2024-10-31</dateCreation>
    <type>COURANT</type>
</Compte>
```

#### Démonstration Postman - Création en XML
![Create Compte XML](images/createXML.png)

Capture d'écran montrant:
- Méthode **POST** vers `/banque/comptes`
- Headers configurés pour XML
- Body au format XML avec les données du compte
- Réponse **200 OK** retournant le compte créé en JSON

---

### 2. 📋 Récupérer Tous les Comptes (GET)

**Endpoint:** `GET /banque/comptes`

**URL:** `http://localhost:8082/banque/comptes`

#### Format JSON

**Headers:**
```
Accept: application/json
```

**Réponse attendue (Status: 200 OK):**
```json
[
    {
        "id": 1,
        "solde": 5000.00,
        "dateCreation": "2024-10-31",
        "type": "COURANT"
    },
    {
        "id": 2,
        "solde": 15000.00,
        "dateCreation": "2024-10-31",
        "type": "EPARGNE"
    }
]
```

#### Démonstration Postman - Récupérer Tous les Comptes
![Get All Comptes](images/getAll.png)

Capture d'écran montrant:
- Méthode **GET** vers `/banque/comptes`
- Aucun body requis pour cette requête
- Réponse **200 OK** avec la liste complète des comptes au format JSON
- Affichage de tous les comptes avec leurs détails (id, solde, dateCreation, type)

#### Format XML

**Headers:**
```
Accept: application/xml
```

**Réponse attendue:**
```xml
<List>
    <item>
        <id>1</id>
        <solde>5000.00</solde>
        <dateCreation>2024-10-31</dateCreation>
        <type>COURANT</type>
    </item>
    <item>
        <id>2</id>
        <solde>15000.00</solde>
        <dateCreation>2024-10-31</dateCreation>
        <type>EPARGNE</type>
    </item>
</List>
```

---

### 3. 🔍 Récupérer un Compte par ID (GET)

**Endpoint:** `GET /banque/comptes/{id}`

**URL:** `http://localhost:8082/banque/comptes/1`

#### Format JSON

**Headers:**
```
Accept: application/json
```

**Réponse attendue (Status: 200 OK):**
```json
{
    "id": 1,
    "solde": 5000.00,
    "dateCreation": "2024-10-31",
    "type": "COURANT"
}
```

#### Démonstration Postman - Récupérer un Compte par ID
![Get One Compte](images/getOne.png)

Capture d'écran montrant:
- Méthode **GET** vers `/banque/comptes/1`
- L'ID du compte est spécifié dans l'URL (ici: 1)
- Réponse **200 OK** avec les détails du compte demandé
- Informations complètes du compte: id, solde, dateCreation, type

**Si le compte n'existe pas (Status: 404 Not Found):**
```
(corps de réponse vide)
```

---

### 4. ✏️ Mettre à Jour un Compte (PUT)

**Endpoint:** `PUT /banque/comptes/{id}`

**URL:** `http://localhost:8082/banque/comptes/1`

#### Format JSON

**Headers:**
```
Content-Type: application/json
Accept: application/json
```

**Body (JSON):**
```json
{
    "solde": 7500.00,
    "dateCreation": "2024-10-31",
    "type": "EPARGNE"
}
```

**Réponse attendue (Status: 200 OK):**
```json
{
    "id": 1,
    "solde": 7500.00,
    "dateCreation": "2024-10-31",
    "type": "EPARGNE"
}
```

#### Démonstration Postman - Mettre à Jour un Compte
![Update Compte](images/update.png)

Capture d'écran montrant:
- Méthode **PUT** vers `/banque/comptes/1`
- Headers configurés pour JSON
- Body avec les nouvelles données (solde: 7500, type: EPARGNE)
- Réponse **200 OK** avec le compte mis à jour
- Le type du compte a été changé de COURANT à EPARGNE

#### Format XML

**Headers:**
```
Content-Type: application/xml
Accept: application/xml
```

**Body (XML):**
```xml
<Compte>
    <solde>7500.00</solde>
    <dateCreation>2024-10-31</dateCreation>
    <type>EPARGNE</type>
</Compte>
```

---

### 5. ❌ Supprimer un Compte (DELETE)

**Endpoint:** `DELETE /banque/comptes/{id}`

**URL:** `http://localhost:8082/banque/comptes/1`

**Headers:** *(Aucun header spécifique requis)*

**Réponse attendue (Status: 200 OK):**
```
(corps de réponse vide)
```

#### Démonstration Postman - Supprimer un Compte
![Delete Compte](images/delete.png)

Capture d'écran montrant:
- Méthode **DELETE** vers `/banque/comptes/1`
- Aucun body ni header spécifique requis
- Réponse **200 OK** avec un corps vide
- Le compte avec l'ID spécifié est définitivement supprimé de la base de données

**Si le compte n'existe pas (Status: 404 Not Found):**
```
(corps de réponse vide)
```

---

## 🎯 Scénario de Test Complet dans Postman

### Étape 1: Créer des Comptes
1. **POST** `/banque/comptes` - Créer un compte COURANT avec solde 5000
2. **POST** `/banque/comptes` - Créer un compte EPARGNE avec solde 15000
3. **POST** `/banque/comptes` - Créer un autre compte COURANT avec solde 3000

### Étape 2: Consulter les Comptes
4. **GET** `/banque/comptes` - Récupérer tous les comptes (doit retourner 3 comptes)
5. **GET** `/banque/comptes/1` - Récupérer le premier compte

### Étape 3: Modifier un Compte
6. **PUT** `/banque/comptes/2` - Modifier le solde du compte 2 à 20000

### Étape 4: Vérifier la Modification
7. **GET** `/banque/comptes/2` - Vérifier que le solde a bien été modifié

### Étape 5: Supprimer un Compte
8. **DELETE** `/banque/comptes/3` - Supprimer le compte 3

### Étape 6: Vérifier la Suppression
9. **GET** `/banque/comptes` - Vérifier qu'il ne reste que 2 comptes
10. **GET** `/banque/comptes/3` - Doit retourner 404 Not Found

---

## 🗂️ Collection Postman

### Importer dans Postman

Créez un fichier `Banque_API.postman_collection.json` avec le contenu suivant:

```json
{
  "info": {
    "name": "Banque API",
    "description": "Collection pour tester l'API de gestion des comptes bancaires",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Créer Compte (JSON)",
      "request": {
        "method": "POST",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          },
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "body": {
          "mode": "raw",
          "raw": "{\n    \"solde\": 5000.00,\n    \"dateCreation\": \"2024-10-31\",\n    \"type\": \"COURANT\"\n}"
        },
        "url": {
          "raw": "http://localhost:8082/banque/comptes",
          "protocol": "http",
          "host": ["localhost"],
          "port": "8082",
          "path": ["banque", "comptes"]
        }
      }
    },
    {
      "name": "Récupérer Tous les Comptes (JSON)",
      "request": {
        "method": "GET",
        "header": [
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "url": {
          "raw": "http://localhost:8082/banque/comptes",
          "protocol": "http",
          "host": ["localhost"],
          "port": "8082",
          "path": ["banque", "comptes"]
        }
      }
    },
    {
      "name": "Récupérer Compte par ID",
      "request": {
        "method": "GET",
        "header": [
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "url": {
          "raw": "http://localhost:8082/banque/comptes/1",
          "protocol": "http",
          "host": ["localhost"],
          "port": "8082",
          "path": ["banque", "comptes", "1"]
        }
      }
    },
    {
      "name": "Mettre à Jour Compte",
      "request": {
        "method": "PUT",
        "header": [
          {
            "key": "Content-Type",
            "value": "application/json"
          },
          {
            "key": "Accept",
            "value": "application/json"
          }
        ],
        "body": {
          "mode": "raw",
          "raw": "{\n    \"solde\": 7500.00,\n    \"dateCreation\": \"2024-10-31\",\n    \"type\": \"EPARGNE\"\n}"
        },
        "url": {
          "raw": "http://localhost:8082/banque/comptes/1",
          "protocol": "http",
          "host": ["localhost"],
          "port": "8082",
          "path": ["banque", "comptes", "1"]
        }
      }
    },
    {
      "name": "Supprimer Compte",
      "request": {
        "method": "DELETE",
        "header": [],
        "url": {
          "raw": "http://localhost:8082/banque/comptes/1",
          "protocol": "http",
          "host": ["localhost"],
          "port": "8082",
          "path": ["banque", "comptes", "1"]
        }
      }
    }
  ]
}
```

**Pour importer:**
1. Ouvrez Postman
2. Cliquez sur **Import**
3. Collez le JSON ci-dessus ou importez le fichier
4. La collection "Banque API" apparaîtra dans votre sidebar

---

## 📝 Notes Importantes

### Types de Compte
L'enum `TypeCompte` accepte uniquement deux valeurs:
- `COURANT`
- `EPARGNE`

### Format de Date
Les dates doivent être au format: `yyyy-MM-dd` (exemple: `2024-10-31`)

### Codes de Statut HTTP
- **200 OK** - Opération réussie
- **201 Created** - Ressource créée (pour POST)
- **404 Not Found** - Ressource non trouvée
- **400 Bad Request** - Données invalides

### Base de Données
- La base de données H2 est **en mémoire**
- Les données sont **perdues** au redémarrage de l'application
- Pour persister les données, modifier la configuration dans `application.properties`

---

## 🐛 Dépannage

### L'application ne démarre pas
- Vérifiez que le port 8082 n'est pas déjà utilisé
- Vérifiez que Java 17+ est installé: `java -version`

### Erreur 404 sur les endpoints
- Vérifiez que l'application est démarrée
- Vérifiez l'URL de base: `http://localhost:8082/banque`

### Erreur de format JSON/XML
- Vérifiez les headers `Content-Type` et `Accept`
- Vérifiez la syntaxe du body

---

## 📸 Guide Visuel Complet des Opérations

Cette section présente un récapitulatif visuel de toutes les opérations disponibles dans l'API.

### 🔧 Documentation et Base de Données

#### Swagger UI - Documentation Interactive
![Swagger UI](images/swagger.png)

**Description:** Interface Swagger UI permettant de tester tous les endpoints REST de manière interactive. Idéal pour explorer et comprendre l'API sans avoir besoin d'un client HTTP externe.

#### Console H2 - Connexion
![H2 Console Login](images/1.png)

**Description:** Page de connexion à la console H2, permettant d'accéder à la base de données en mémoire pour visualiser et manipuler directement les données.

#### Console H2 - Données Persistées
![H2 Database View](images/2.png)

**Description:** Vue de la table COMPTE dans la console H2, montrant les enregistrements stockés avec toutes leurs propriétés (ID, DATE_CREATION, SOLDE, TYPE).

### 📬 Opérations CRUD avec Postman

#### 1. CREATE - Créer un Compte (JSON)
![Create JSON](images/create.png)

**Opération:** `POST /banque/comptes`
- Création d'un nouveau compte avec un solde de 5000€ de type COURANT
- Format JSON pour l'envoi et la réception des données
- Génération automatique de l'ID par la base de données

#### 2. CREATE - Créer un Compte (XML)
![Create XML](images/createXML.png)

**Opération:** `POST /banque/comptes`
- Même opération de création mais avec format XML
- Démontre la capacité de l'API à accepter plusieurs formats de contenu
- Réponse retournée au format JSON

#### 3. READ - Récupérer Tous les Comptes
![Get All](images/getAll.png)

**Opération:** `GET /banque/comptes`
- Récupération de la liste complète des comptes bancaires
- Retourne un tableau JSON contenant tous les comptes
- Affiche les détails complets de chaque compte

#### 4. READ - Récupérer un Compte Spécifique
![Get One](images/getOne.png)

**Opération:** `GET /banque/comptes/{id}`
- Récupération d'un compte spécifique par son identifiant
- L'ID est passé en paramètre de l'URL
- Retourne les détails du compte demandé

#### 5. UPDATE - Mettre à Jour un Compte
![Update](images/update.png)

**Opération:** `PUT /banque/comptes/{id}`
- Modification des informations d'un compte existant
- Changement du solde à 7500€ et du type à EPARGNE
- L'ID reste inchangé, seules les données modifiables sont mises à jour

#### 6. DELETE - Supprimer un Compte
![Delete](images/delete.png)

**Opération:** `DELETE /banque/comptes/{id}`
- Suppression définitive d'un compte de la base de données
- Aucun corps de réponse retourné (status 200 OK)
- Le compte n'est plus accessible après cette opération

---

## 🎓 Récapitulatif des Endpoints

| Méthode | Endpoint | Action | Formats |
|---------|----------|--------|---------|
| POST | `/banque/comptes` | Créer un nouveau compte | JSON, XML |
| GET | `/banque/comptes` | Récupérer tous les comptes | JSON, XML |
| GET | `/banque/comptes/{id}` | Récupérer un compte par ID | JSON, XML |
| PUT | `/banque/comptes/{id}` | Mettre à jour un compte | JSON, XML |
| DELETE | `/banque/comptes/{id}` | Supprimer un compte | - |

---

## 📚 Ressources Additionnelles

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data JPA](https://spring.io/projects/spring-data-jpa)
- [H2 Database](https://www.h2database.com/)
- [Postman Learning Center](https://learning.postman.com/)
- [SpringDoc OpenAPI](https://springdoc.org/)

---

## 👨‍💻 Auteur

Projet d'apprentissage Spring Boot REST API

## 📄 Licence

Ce projet est à des fins éducatives.
