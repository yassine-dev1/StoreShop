# StoreShop - E-Commerce Spring Boot Application

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen.svg)
![Java](https://img.shields.io/badge/Java-17-orange.svg)
![MySQL](https://img.shields.io/badge/MySQL-Database-blue.svg)
![Thymeleaf](https://img.shields.io/badge/Thymeleaf-Template-lightgrey.svg)
![Security](https://img.shields.io/badge/Spring%20Security-Enabled-green.svg)

## 📖 Description
**StoreShop** est une application web e-commerce robuste développée avec le framework **Spring Boot**. Elle offre une architecture MVC classique et sécurisée, utilisant **Thymeleaf** pour le rendu des vues, **Spring Data JPA** pour la persistance des données et **Spring Security** pour la gestion des authentifications et des autorisations. 

Ce projet est également configuré pour assurer une haute qualité de code avec **SonarQube** et **JaCoCo** pour l'analyse de couverture des tests unitaires (JUnit).

---

## 🏗️ Architecture et Organisation des Packages

L'application suit une architecture en couches standard (Contrôleurs, Services, Repositories, Entités).
Voici un aperçu de l'organisation des classes et interfaces :

![Diagramme de Packages et Classes](docs/diagrammes/packageDiag.png)

---

## 🛠️ Technologies Utilisées

### Backend
- **Java 17** : Langage de programmation principal.
- **Spring Boot** : Framework principal pour l'application.
- **Spring MVC** : Architecture Modèle-Vue-Contrôleur.
- **Spring Data JPA & Hibernate** : ORM et accès aux données.
- **Spring Security** : Authentification et contrôle d'accès.
- **MySQL** : Base de données relationnelle.
- **Lombok** : Réduction du code boilerplate (getters, setters, etc.).

### Frontend
- **Thymeleaf** : Moteur de templates côté serveur.
- **Thymeleaf Layout Dialect** : Gestion des layouts réutilisables.
- **Bootstrap 5.3.8** : Framework CSS pour le design responsive.

### Qualité de Code & Tests
- **JUnit / Spring Boot Test** : Tests unitaires et d'intégration.
- **JaCoCo** : Couverture de code.
- **SonarQube** : Analyse de la qualité et sécurité du code.
- **FMT Maven Plugin (Google Style)** : Formatage automatique du code.

---

## 🚀 Prérequis et Installation

### Prérequis
- **Java Development Kit (JDK) 17** installé.
- **Maven** installé (ou utilisation du wrapper `mvnw` inclus).
- **MySQL** installé et en cours d'exécution.
- (Optionnel) **SonarQube** pour l'analyse locale (sur `http://localhost:9000`).

### Étapes d'installation

1. **Cloner le projet :**
   ```bash
   git clone https://github.com/yassine-dev1/StoreShop.git
   cd StoreShop
   ```

2. **Configurer la base de données :**
   Assurez-vous que votre instance MySQL est active et mettez à jour le fichier `src/main/resources/application.properties` (ou `application.yml`) avec vos identifiants de base de données.

3. **Compiler et exécuter avec Maven :**
   ```bash
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```

4. **Accéder à l'application :**
   Ouvrez votre navigateur web et allez à l'adresse `http://localhost:8080`.

---

## 🧪 Tests et Analyse de Code

Pour lancer les tests unitaires et générer le rapport de couverture JaCoCo :
```bash
./mvnw clean test jacoco:report
```

Pour lancer l'analyse SonarQube (nécessite une instance SonarQube active) :
```bash
./mvnw sonar:sonar
```

---

## 👥 Auteurs
- **Yassine EL BARNI**
- **Yassine EL JARJINI**
- **Ayyoub EL KOURI**
- **Hafsa OUAZRHOU**
- **Abdourahman SOUKARRI**
- **Taha HAMMADATE**

