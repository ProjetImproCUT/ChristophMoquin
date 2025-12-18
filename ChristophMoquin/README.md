# 🎭 ImproGO

> **La solution de votation temps réel pour l'improvisation.**

ImproGO est un écosystème complet (Mobile + Web + Cloud) conçu pour moderniser l'expérience des matchs d'improvisation. Il permet aux spectateurs de voter instantanément via leur mobile et affiche les résultats en direct sur grand écran, le tout orchestré par un administrateur.

---

## 🏗 Architecture du Système

Le projet est divisé en **5 micro-services/repositoires** interconnectés :

| Composant | Technologie | Description |
| :--- | :--- | :--- |
| **📱 Mobile (Spectateur)** | **Java (Android)** | Application native permettant l'authentification et le vote sécurisé. |
| **🖥️ Serveur Central** | **Node.js / WebSockets** | Cœur du système. Gère la communication temps réel (bidirectionnelle) entre les votes et l'affichage. |
| **🗄️ Persistance** | **Azure SQL Server** | Base de données relationnelle hébergée dans le cloud pour l'intégrité des matchs et des équipes. |
| **📊 Dashboard Admin** | **HTML / CSS / JS** | Interface de contrôle pour l'arbitre (lancer les votes, gérer les chronos). |
| **📺 Affichage Public** | **Web (JS)** | Interface "Grand Écran" réactive pour le public. |

---

## ☁️ Infrastructure & Données (Mon Focus)

Dans le cadre de ce projet d'équipe, j'ai pris la responsabilité de l'architecture **Backend et Cloud**, un défi critique pour assurer la stabilité lors des pics de trafic (votes simultanés).

### 1. Base de Données (SQL Server sur Azure)
* Conception du modèle relationnel (MCD) pour gérer les ligues, équipes, joueurs et historiques de matchs.
* Déploiement et administration d'une instance **Azure SQL Database**.
* Optimisation des requêtes pour garantir une latence minimale vers le serveur Node.js.

### 2. Gestion des Médias
* Mise en place d'un **Azure Blob Storage** pour l'hébergement et la distribution des logos d'équipes et photos de profil.

### 3. Interface Admin
* Développement de l'interface Front-End (HTML/CSS) permettant à l'administrateur de piloter la base de données sans requêtes SQL manuelles.

---

## 🚀 Accès aux Repositoires

* **Application Android :** [https://github.com/ProjetImproCUT/AppliMobile]
* **Backend + Frontend :** [https://github.com/ProjetImproCUT/WebServices]
* **Base de données :** [https://github.com/ProjetImproCUT/BaseDeDonnees]

---

### 🛠 Stack Technique Globale
![Java](https://img.shields.io/badge/Mobile-Java-orange)
![Azure](https://img.shields.io/badge/Cloud-Azure-blue)
![SQL Server](https://img.shields.io/badge/DB-SQL%20Server-red)
![NodeJS](https://img.shields.io/badge/Backend-Node.js-green)
![WebSockets](https://img.shields.io/badge/Protocol-WebSockets-lightgrey)
