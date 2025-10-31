# 📸 Guide Visuel Rapide - API Banque

> Référence visuelle rapide pour l'API REST de gestion de comptes bancaires

## 🎯 Navigation Rapide

| Section | Description |
|---------|-------------|
| [Documentation](#-documentation-interactive) | Swagger UI et Console H2 |
| [Opérations CRUD](#-opérations-crud) | Toutes les captures d'écran des endpoints |
| [Résumé](#-résumé-technique) | Tableau récapitulatif |

---

## 📚 Documentation Interactive

### Swagger UI
![Swagger UI](images/swagger.png)

**URL:** http://localhost:8082/swagger-ui.html

**Fonctionnalités:**
- Test interactif de tous les endpoints
- Documentation automatique de l'API
- Support JSON et XML

### Console H2 - Connexion
![H2 Login](images/1.png)

**URL:** http://localhost:8082/h2-console

**Identifiants:**
- JDBC URL: `jdbc:h2:mem:banque`
- User: `sa`
- Password: *(vide)*

### Console H2 - Visualisation
![H2 Data](images/2.png)

**Fonctionnalités:**
- Visualisation de la table COMPTE
- Exécution de requêtes SQL
- Inspection des données en temps réel

---

## ✨ Opérations CRUD

### 1️⃣ CREATE - Créer un Compte (JSON)
![Create JSON](images/create.png)

```
POST /banque/comptes
Content-Type: application/json

{
    "solde": 5000.00,
    "dateCreation": "2024-10-31",
    "type": "COURANT"
}
```

✅ **Résultat:** Compte créé avec ID auto-généré

---

### 2️⃣ CREATE - Créer un Compte (XML)
![Create XML](images/createXML.png)

```
POST /banque/comptes
Content-Type: application/xml

<Compte>
    <solde>5000.00</solde>
    <dateCreation>2024-10-31</dateCreation>
    <type>COURANT</type>
</Compte>
```

✅ **Résultat:** Support multi-format validé

---

### 3️⃣ READ - Liste Complète
![Get All](images/getAll.png)

```
GET /banque/comptes
Accept: application/json
```

✅ **Résultat:** Tableau de tous les comptes

---

### 4️⃣ READ - Compte Spécifique
![Get One](images/getOne.png)

```
GET /banque/comptes/1
Accept: application/json
```

✅ **Résultat:** Détails du compte ID 1

---

### 5️⃣ UPDATE - Modifier un Compte
![Update](images/update.png)

```
PUT /banque/comptes/1
Content-Type: application/json

{
    "solde": 7500.00,
    "dateCreation": "2024-10-31",
    "type": "EPARGNE"
}
```

✅ **Résultat:** Compte mis à jour (COURANT → EPARGNE)

---

### 6️⃣ DELETE - Supprimer un Compte
![Delete](images/delete.png)

```
DELETE /banque/comptes/1
```

✅ **Résultat:** Compte supprimé (200 OK)

---

## 📊 Résumé Technique

### Endpoints Disponibles

| HTTP | Endpoint | Action | Formats |
|------|----------|--------|---------|
| POST | `/banque/comptes` | Créer | JSON, XML |
| GET | `/banque/comptes` | Liste complète | JSON, XML |
| GET | `/banque/comptes/{id}` | Un compte | JSON, XML |
| PUT | `/banque/comptes/{id}` | Modifier | JSON, XML |
| DELETE | `/banque/comptes/{id}` | Supprimer | - |

### Codes HTTP

| Code | Signification |
|------|---------------|
| 200 OK | Opération réussie |
| 404 Not Found | Compte introuvable |
| 400 Bad Request | Données invalides |

### Types de Compte

- `COURANT` - Compte courant
- `EPARGNE` - Compte épargne

### Structure d'un Compte

```json
{
    "id": 1,                    // Généré automatiquement
    "solde": 5000.00,          // Double
    "dateCreation": "2024-10-31", // Format: yyyy-MM-dd
    "type": "COURANT"          // COURANT ou EPARGNE
}
```

---

## 🚀 Démarrage Rapide

```powershell
# Windows
cd "c:\Users\ROG\Desktop\tp sgar\spring"
.\mvnw.cmd spring-boot:run

# L'application démarre sur http://localhost:8082
```

### Accès Rapide

- **API Base URL:** http://localhost:8082/banque
- **Swagger UI:** http://localhost:8082/swagger-ui.html
- **H2 Console:** http://localhost:8082/h2-console
- **API Docs JSON:** http://localhost:8082/v3/api-docs

---

## 🔧 Configuration Postman

### Headers pour JSON
```
Content-Type: application/json
Accept: application/json
```

### Headers pour XML
```
Content-Type: application/xml
Accept: application/xml
```

### Variables d'environnement recommandées
```
BASE_URL = http://localhost:8082/banque
```

---

## 📝 Notes Importantes

- ⚠️ **Base de données en mémoire** - Les données sont perdues au redémarrage
- ✅ **Support multi-format** - JSON et XML acceptés
- 🔄 **Auto-increment** - Les IDs sont générés automatiquement
- 📅 **Format de date** - Toujours utiliser `yyyy-MM-dd`

---

## 🎓 Technologies

- Spring Boot 3.5.7
- Spring Data JPA
- H2 Database (mémoire)
- Lombok
- SpringDoc OpenAPI
- Jackson XML

---

**📖 Pour plus de détails, consultez le [README complet](README.md)**
