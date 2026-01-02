# 🚀 Microservices Architecture avec Spring Cloud & Consul

Ce projet met en œuvre une architecture microservices moderne utilisant **Spring Boot** et **HashiCorp Consul** pour la découverte de services. Il a été migré depuis une architecture basée sur Netflix Eureka.

## 🏗️ Architecture

Le système est composé des éléments suivants :

| Service | Port | Description | Base de données |
|---------|------|-------------|-----------------|
| **Consul** | `8500` | Serveur de découverte et Health Checking | - |
| **Gateway** | `8888` | Point d'entrée unique (Spring Cloud Gateway) | - |
| **Client Service** | `8081` | Gestion des clients | MySQL (`clientservicedb`) |
| **Car Service** | `8082` | Gestion des voitures | MySQL (`carservicedb`) |

## 🛠️ Prérequis

- **Java 17** ou **21**
- **Maven** 3.x
- **MySQL** (doit être accessible sur le port `3306` avec l'utilisateur `root` et sans mot de passe, ou configurez `application.yml`)
- **PowerShell** (pour les scripts d'automatisation sur Windows)

## 🚀 Installation et Démarrage

### 1. Installation de Consul

Si Consul n'est pas encore installé, utilisez le script automatique :

```powershell
.\install_consul.ps1
```

### 2. Démarrage de Consul

Ouvrez un terminal et lancez l'agent Consul en mode développement :

```powershell
consul agent -dev
```
> **Note** : Gardez ce terminal ouvert.

### 3. Démarrage des Microservices

Utilisez le script dédié pour lancer tous les services (Client, Car, Gateway) dans des fenêtres séparées :

```powershell
.\start-consul-services.ps1
```

Ou lancez-les manuellement avec Maven :

```bash
# Terminal 1
cd client
mvn spring-boot:run

# Terminal 2
cd car
mvn spring-boot:run

# Terminal 3
cd gateway
mvn spring-boot:run
```

## 🔍Capture d'ecran
<img width="2449" height="1537" alt="Screenshot 2026-01-02 193650" src="https://github.com/user-attachments/assets/36e3bfa8-07f5-4edd-b150-0fabccb9044f" />
<img width="2485" height="1374" alt="Screenshot 2026-01-02 191811" src="https://github.com/user-attachments/assets/5d0f8c02-17db-4a7d-9489-dd124fa296cb" />



### Interface Consul
Accédez au tableau de bord Consul pour voir l'état de vos services :
👉 **[http://localhost:8500/ui](http://localhost:8500/ui)**

Tous les services (`SERVICE-CLIENT`, `SERVICE-CAR`, `Gateway`) doivent avoir un badge **vert** (Health Check OK).

### Endpoints (via Gateway)
Vous pouvez accéder aux microservices via le Gateway :

- **Client Service** : `http://localhost:8888/SERVICE-CLIENT/...`
- **Car Service** : `http://localhost:8888/SERVICE-CAR/...`

## 🔄 Notes de Migration (Eureka → Consul)

Ce projet a été migré depuis Eureka. Les changements majeurs incluent :
1. **Dépendances** : Remplacement de `spring-cloud-starter-netflix-eureka-client` par `spring-cloud-starter-consul-discovery`.
2. **Actuator** : Ajout de `spring-boot-starter-actuator` pour permettre à Consul de vérifier l'état de santé (`/actuator/health`).
3. **Configuration** : Mise à jour des `application.yml` pour pointer vers `localhost:8500`.
4. **Annotations** : Utilisation standard de `@EnableDiscoveryClient`.

## 👤 Auteur
Projet réalisé dans le cadre du TP Microservices.
