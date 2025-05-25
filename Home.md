Welcome to the amcloud-iam wiki!
# Documentation Complète — amcloud-iam

Ce document présente l’architecture, la structure des fichiers, la configuration, le lancement, la sécurité et les bonnes pratiques pour le service **amcloud-iam** (authentification et gestion des utilisateurs) ainsi que la prise en compte d’un **frontend** à venir.

---

## 1. Présentation générale

`amcloud-iam` est un microservice Java Spring Boot dédié à l’authentification, à la gestion des utilisateurs et des rôles, ainsi qu’à la délivrance de tokens JWT pour la sécurisation des autres services de la plateforme.

Le dépôt est prévu pour accueillir également un **frontend** (ex : React, Angular, Vue…) dans un dossier dédié, facilitant la gestion des interfaces web pour les opérations IAM.

---

## 2. Structure du projet

```
amcloud-iam/
├── backend/
│   ├── .mvn/wrapper/
│   │   └── maven-wrapper.properties
│   ├── src/
│   │   ├── main/java/cm/amcloud/platform/iam/
│   │   │   ├── config/
│   │   │   │   ├── IamConfig.java
│   │   │   │   └── SecurityConfig.java
│   │   │   ├── controller/
│   │   │   │   ├── AuthController.java
│   │   │   │   └── UserController.java
│   │   │   ├── dto/
│   │   │   │   ├── UserDTO.java
│   │   │   │   └── AuthRequest.java
│   │   │   ├── model/
│   │   │   │   ├── User.java
│   │   │   │   ├── Role.java
│   │   │   ├── repository/
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── RoleRepository.java
│   │   │   ├── security/
│   │   │   │   ├── JwtAuthenticationFilter.java
│   │   │   │   ├── JwtUtil.java
│   │   │   │   └── CustomUserDetailsService.java
│   │   │   ├── service/
│   │   │   │   ├── AuthService.java
│   │   │   │   └── UserService.java
│   │   │   └── IamApplication.java
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application.yml
│   │       ├── data.sql
│   │       └── schema.sql
│   └── test/
│       └── java/cm/amcloud/platform/iam/
│           └── IamApplicationTests.java
├── frontend/   # <--- Frontend (ex. React/Angular) à venir
│   ├── (à créer : package.json, src/, public/, etc.)
└── README.md
```

---

## 3. Description des principaux dossiers/fichiers

- **backend/** : Service Spring Boot de gestion IAM (API REST, sécurité, logique métier).
- **frontend/** : Dossier prévu pour l’application web IAM (gestion utilisateurs, rôles, login, etc.).
- **config/** : Configurations globales et sécurité backend.
- **controller/** : Endpoints REST pour authentification et gestion des utilisateurs.
- **dto/** : Objets de transfert de données (UserDTO, AuthRequest…).
- **model/** : Entités de persistance (User, Role…).
- **repository/** : Interfaces Spring Data JPA.
- **security/** : Gestion JWT, sécurité, UserDetails, filtres.
- **service/** : Logique métier (utilisateur, authentification).
- **resources/** : Configurations Spring Boot, schéma et données SQL.
- **IamApplication.java** : Point d’entrée du backend.

---

## 4. Lancement local du Backend

1. **Base de données**
   ```bash
   docker run --name amcloud-iam-postgres -e POSTGRES_DB=amcloud-iam -e POSTGRES_USER=admin -e POSTGRES_PASSWORD=admin -p 5433:5432 -d postgres:15
   ```

2. **Configurer le backend**
   - Modifier `application.properties` ou `application.yml` selon l’environnement.

3. **Compiler et démarrer**
   ```bash
   cd backend
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```
   - L’API est accessible sur [http://localhost:8082](http://localhost:8082) par défaut.

---

## 5. Points clés de sécurité

- Authentification JWT (délivrance via `/api/auth/login`).
- Filtres et contrôles dans `security/` et `SecurityConfig.java`.
- Stockage sécurisé des secrets (env vars recommandées).

---

## 6. Exemples d’API

**Authentification**
```http
POST /api/auth/login
Content-Type: application/json

{
  "username": "admin",
  "password": "admin"
}
```
Réponse :
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": 1,
    "username": "admin",
    "roles": ["ADMIN"]
  }
}
```

**Création d’utilisateur**
```http
POST /api/users
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "username": "demo",
  "password": "123456",
  "roles": ["USER"]
}
```

---

## 7. Lancement des tests backend

```bash
./mvnw test
```

---

## 8. Construction Docker du backend (optionnel)

```bash
./mvnw clean package
docker build -t amcloud-iam-backend .
```

---

## 9. Pour le frontend (à venir)

- Le dossier `frontend/` est prévu pour accueillir une application web (React, Angular, Vue…).  
- À terme, ce frontend permettra :
  - La gestion des utilisateurs et des rôles via une interface graphique
  - Le login/logout, la gestion des droits, etc.
- Voir le README du frontend dès qu’il sera créé pour les instructions spécifiques.

---

## 10. Bonnes pratiques

- Séparer DTO/entités pour la sécurité et l’évolutivité
- Documenter tout changement du schéma ou des endpoints
- Versionner le schéma SQL
- Tester toute nouvelle fonctionnalité
- Ne jamais exposer de secrets dans le code ou le dépôt

---

## 11. Ressources complémentaires

- [Guide de Démarrage Rapide](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Guide-de-D%C3%A9marrage-Rapide)
- [Architecture générale plateforme](https://github.com/Project-In3-Uds/amcloud-platform/wiki/Architecture-G%C3%A9n%C3%A9rale)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT Introduction](https://jwt.io/introduction)

---

_N’hésitez pas à enrichir cette documentation ou à ajouter des instructions spécifiques dès la création du frontend._
