# RevisIA – Projet Ingénierie Web

- **Nom :** Kassab
- **Prénom :** Assia
- **Groupe :** 03
- **Module :** Ingénierie Web 

RevisIA génère automatiquement des quiz à partir d'un cours PDF grâce à l'IA (Gemini).
L'enseignant vérifie et publie le quiz, les étudiants le passent, puis consultent leur résultat
et une explication IA de leurs erreurs.

## Technologies
- **Backend :** Java 21, Spring Boot 4, Spring Cloud (Eureka, Config Server, Gateway), PostgreSQL, gRPC, GraphQL
- **Frontend :** Angular 22, Chart.js
- **IA :** API Google Gemini

## Architecture
| Service | Port | Rôle |
|---|---|---|
| discovery-service | 8761 | Annuaire Eureka |
| config-service | 8888 | Configuration centralisée |
| gateway-service | 8080 | Point d'entrée unique (`/api/**`, `/graphql`) |
| auth-service | 8081 | Inscription / connexion (JWT) |
| quiz-service | 8082 (+ gRPC 9091) | Upload PDF, quiz, questions, publication |
| ai-service | 8083 | Génération de questions et explications (Gemini) |
| attempt-service | 8084 | Tentatives, notes, statistiques GraphQL |
| frontend | 4200 | Application Angular |

## Prérequis
- JDK 21, Maven (ou le `mvnw` fourni)
- Node.js et npm
- PostgreSQL (utilisateur `postgres`, mot de passe `123456789`)
- Une clé API Gemini

## Lancer l'application

### 1. Créer les bases de données
```sql
CREATE DATABASE revisia_auth;
CREATE DATABASE revisia_quiz;
CREATE DATABASE revisia_attempt;
```

### 2. Définir la clé Gemini
```bash
# Windows (PowerShell)
$env:GEMINI_API_KEY="votre_cle"
# Linux / macOS
export GEMINI_API_KEY=votre_cle
```

### 3. Démarrer les services dans cet ordre (un terminal par service)
```bash
cd backend/discovery-service && ./mvnw spring-boot:run
cd backend/config-service    && ./mvnw spring-boot:run
cd backend/auth-service      && ./mvnw spring-boot:run
cd backend/quiz-service      && ./mvnw spring-boot:run
cd backend/ai-service        && ./mvnw spring-boot:run
cd backend/attempt-service   && ./mvnw spring-boot:run
cd backend/gateway-service   && ./mvnw spring-boot:run
```
(Sous Windows : `mvnw.cmd spring-boot:run`)

Vérifier sur http://localhost:8761 que tous les services sont enregistrés.

### 4. Démarrer le frontend
```bash
cd frontend
npm install
ng serve
```
Ouvrir http://localhost:4200

## Comptes de test
- Des étudiants de test sont créés au démarrage (`...@student.test`, mot de passe `1234`).
- Un compte enseignant se crée depuis la page d'inscription.