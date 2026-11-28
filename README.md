<div align="center">

# 🚚 FleetFlow API
### Smart Logistics, Fleet Tracking & Multi-Tier Delivery Dispatch Engine

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Security](https://img.shields.io/badge/Spring_Security-JWT-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)](https://spring.io/projects/spring-security)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Flyway](https://img.shields.io/badge/Flyway-Migrations-CC0200?style=for-the-badge&logo=flyway&logoColor=white)](https://flywaydb.org/)
[![MapStruct](https://img.shields.io/badge/MapStruct-1.5.5-E04E39?style=for-the-badge&logo=mapstruct&logoColor=white)](https://mapstruct.org/)
[![Swagger](https://img.shields.io/badge/OpenAPI-Swagger_3.0-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)](https://swagger.io/)

<p align="center">
  A high-scale logistics dispatch engine containerized with Docker, featuring automated fleet assignment, role-based JWT security, Flyway database versioning, and end-to-end shipment lifecycle tracking.
</p>

[System Architecture](#-system-architecture) • [Domain Model](#-domain-model) • [API Documentation](#-api-documentation) • [Docker Deployment](#-docker--quickstart) • [Author](#-author)

</div>

---

## 📌 Overview

Last-mile and regional delivery companies need precise synchronization between three moving parts: **orders to fulfill**, **available vehicular capacity**, and **certified drivers**.

**FleetFlow API** is an enterprise-grade backend developed with **Spring Boot 3.2** and **Java 17**. It models real-world transportation logistics with granular status state-machines, automated fleet assignment algorithms, and role-based permissions (`ADMIN`, `MANAGER`, `CHAUFFEUR`).

---

## ✨ Core Engineering Capabilities

- 🚛 **Fleet & Vehicle Capacity Optimization:** Vehicle classification (Trucks, Vans) with dynamic weight thresholding (`findByCapaciteGreaterThan`) and status cycles (`AVAILABLE`, `IN_DELIVERY`, `MAINTENANCE`).
- 👨‍✈️ **Driver Dispatch Automation:** Driver licensing compliance (`TypePermis`: B, C, D) and real-time availability tracking (`/disponibles`).
- 📦 **End-to-End Shipment Lifecycle:** Transactional delivery scheduling, multi-criteria filtering (by client, city, date range), and assignment linking (`assigner`).
- 🔒 **Stateless JWT Security & RBAC:** Complete token-based authentication with role-gated routes (`/api/livraisons/me` personalized for drivers).
- ⚡ **Zero-Overhead Object Mapping:** Compile-time type-safe DTO transformations powered by **MapStruct 1.5.5**.
- 🐳 **Dockerized Infrastructure:** Multi-stage `Dockerfile` and automated `docker-compose` orchestration for local and cloud environments.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    Client["Mobile Apps / Web Portal / Dispatchers"]

    subgraph Security ["Security & Gateway Layer"]
        JWTFilter["JwtAuthenticationFilter"]
        RBAC["Role-Based Access Control (Admin / Manager / Driver)"]
    end

    subgraph Dispatcher ["FleetFlow Core Dispatcher"]
        DeliveryCtrl["LivraisonController"]
        FleetCtrl["VehiculeController"]
        DriverCtrl["ChauffeurController"]
        ClientCtrl["ClientController"]
    end

    subgraph ServiceLayer ["Business Logic & Mapping"]
        Services["Domain Services (MapStruct DTOs)"]
    end

    subgraph Infrastructure ["Persistence & Storage"]
        Flyway["Flyway Migration Engine"]
        JPA["Spring Data JPA"]
        MySQL[("MySQL Database Container")]
    end

    Client -->|Bearer JWT| JWTFilter
    JWTFilter --> RBAC
    RBAC --> Dispatcher
    Dispatcher --> ServiceLayer
    ServiceLayer --> JPA
    Flyway --> MySQL
    JPA --> MySQL
```

---

## 🗄️ Domain Model

```mermaid
erDiagram
    USER {
        Long id PK
        string username
        string email
        string password
        string role "ADMIN | MANAGER | CHAUFFEUR"
    }

    CLIENT {
        Long id PK
        string nom
        string email
        string telephone
        string ville
    }

    CHAUFFEUR {
        Long id PK
        string nom
        string telephone
        string typePermis "B | C | D"
        boolean disponible
    }

    VEHICULE {
        Long id PK
        string matricule UK
        string type "CAMION | FOURGONNETTE"
        double capacite
        string statut "AVAILABLE | IN_DELIVERY | MAINTENANCE"
    }

    LIVRAISON {
        Long id PK
        date dateLivraison
        string adresseDepart
        string adresseArrivee
        string statut "PENDING | IN_PROGRESS | DELIVERED | CANCELLED"
        Long clientId FK
        Long chauffeurId FK
        Long vehiculeId FK
    }

    CLIENT ||--o{ LIVRAISON : "requests"
    CHAUFFEUR ||--o{ LIVRAISON : "dispatched for"
    VEHICULE ||--o{ LIVRAISON : "assigned to"
```

---

## 📡 API Reference

Base URL: `http://localhost:8080`  
Interactive Docs: `http://localhost:8080/swagger-ui.html`

### 🔑 Authentication (`/auth`)

| Method | Endpoint | Description | Role |
|:---|:---|:---|:---:|
| `POST` | `/auth/register` | Register new user / driver | Public |
| `POST` | `/auth/login` | Authenticate and obtain JWT token | Public |

### 🚛 Vehicle Management (`/api/vehicules`)

| Method | Endpoint | Description | Role |
|:---|:---|:---|:---:|
| `POST` | `/api/vehicules` | Register a new vehicle to fleet | Admin |
| `GET` | `/api/vehicules` | List all vehicles | Manager, Admin |
| `GET` | `/api/vehicules/statut/{statut}` | Filter vehicles by operational status | Manager, Admin |
| `GET` | `/api/vehicules/capacite/{capacite}` | Find vehicles exceeding required capacity | Manager, Admin |
| `PUT` | `/api/vehicules/{id}` | Update vehicle specifications/status | Manager, Admin |
| `DELETE` | `/api/vehicules/{id}` | Decommission vehicle | Admin |

### 👨‍✈️ Driver Management (`/api/chauffeurs`)

| Method | Endpoint | Description | Role |
|:---|:---|:---|:---:|
| `GET` | `/api/chauffeurs` | Retrieve all registered drivers | Manager, Admin |
| `GET` | `/api/chauffeurs/{id}` | Get driver profile by ID | Manager, Admin |
| `GET` | `/api/chauffeurs/disponibles` | **Real-time:** List all available drivers | Manager, Admin |
| `POST` | `/api/chauffeurs` | Create driver profile | Admin |
| `PUT` | `/api/chauffeurs/{id}` | Update driver details/availability | Manager, Admin |
| `DELETE` | `/api/chauffeurs/{id}` | Remove driver profile | Admin |

### 📦 Delivery & Dispatch (`/api/livraisons`)

| Method | Endpoint | Description | Role |
|:---|:---|:---|:---:|
| `POST` | `/api/livraisons` | Create a new delivery request | Manager, Admin |
| `PUT` | `/api/livraisons/{id}/assigner` | **Dispatch:** Assign vehicle & driver | Manager, Admin |
| `PATCH` | `/api/livraisons/{id}/statut` | Update progress status (`DELIVERED`, etc.) | Driver, Manager |
| `GET` | `/api/livraisons/me` | **Driver Portal:** Get current driver's assignments | Driver |
| `GET` | `/api/livraisons/statut/{statut}` | Filter deliveries by status | Manager, Admin |
| `GET` | `/api/livraisons/client/{clientId}` | Get delivery history for a client | Manager, Admin |
| `GET` | `/api/livraisons/ville?ville=` | Filter shipments by destination city | Manager, Admin |
| `GET` | `/api/livraisons/dates?debut=&fin=` | Deliveries within date window | Manager, Admin |

---

## 🐳 Docker & Quickstart

### Method 1: Instant Launch with Docker Compose (Recommended)

Run the entire stack (Spring Boot API + MySQL database) with a single command:

```bash
git clone https://github.com/Rida1019-taki/fleetflow-api.git
cd fleetflow-api
docker-compose up --build -d
```

The database migrations will execute automatically via Flyway, and the API will be accessible on `http://localhost:8080`.

### Method 2: Local Development Setup

1. **Configure MySQL:**
   Create a database named `fleetflow`:
   ```sql
   CREATE DATABASE fleetflow CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

2. **Configure `application.properties`:**
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/fleetflow?createDatabaseIfNotExist=true
   spring.datasource.username=root
   spring.datasource.password=your_password

   # Flyway Database Migration
   spring.flyway.enabled=true

   # JWT Secret Key
   jwt.secret.key=404E635266556A586E3272357538782F413F4428472B4B6250645367566B5970
   jwt.expiration=86400000
   ```

3. **Build and Run:**
   ```bash
   ./mvnw clean install
   ./mvnw spring-boot:run
   ```

---

## 👨‍💻 Author

**Rida Taki**  
*Full Stack & Mobile Developer | Java, Spring Boot, React, Flutter*

- 🌐 **Portfolio:** [www.ridataki.dev](https://www.ridataki.dev/)
- 💼 **LinkedIn:** [linkedin.com/in/rida-taki-bb44a8350](https://www.linkedin.com/in/rida-taki-bb44a8350)
- 🐙 **GitHub:** [@Rida1019-taki](https://github.com/Rida1019-taki)
- ✉️ **Email:** [takirida72@gmail.com](mailto:takirida72@gmail.com)

---

<div align="center">
  <sub>Built with ❤️ by Rida Taki. If you found this repository useful, consider giving it a ⭐!</sub>
</div>
