# Eventra Backend 🎉

The backend service for **Eventra** 
---

## 📋 Table of Contents

- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Overview](#api-overview)
- [Database](#database)
- [Contributing](#contributing)
- [License](#license)

---

## 🛠 Tech Stack

| Layer | Technology |
|---|---|
| Language | Java |
| Framework | Spring Boot |
| Build Tool | Maven (Maven Wrapper included) |
| Database | H2 (in-memory, for development) |
| ORM | Hibernate / Spring Data JPA |
| Auth | Google OAuth2 |

---

## 📁 Project Structure

```
Eventra-Backend/
├── src/
│   ├── main/
│   │   ├── java/               # Application source code
│   │   └── resources/
│   │       └── application.yml # App configuration
│   └── test/                   # Unit and integration tests
├── .github/                    # GitHub Actions / workflows
├── .mvn/                       # Maven wrapper config
├── pom.xml                     # Project dependencies
├── mvnw / mvnw.cmd             # Maven wrapper scripts
└── README.md
```

---

## ✅ Prerequisites

- Java 17+ (or whichever version is specified in `pom.xml`)
- Maven 3.8+ (or use the included `./mvnw` wrapper — no installation needed)
- A Google Cloud project with OAuth2 credentials (for authentication features)

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-org/Eventra-Backend.git
cd Eventra-Backend
```

### 2. Set up environment variables / configuration

Copy or edit `src/main/resources/application.yml` and fill in the required values:

```yaml
google:
  client:
    id: <Your Google Client ID>
```

> See the [Configuration](#configuration) section for a full list of settings.

### 3. Run the application

```bash
# Using the Maven wrapper (recommended)
./mvnw spring-boot:run

# On Windows
mvnw.cmd spring-boot:run
```

The server starts on `http://localhost:8080` by default.

### 4. Run tests

```bash
./mvnw test
```

---

## ⚙️ Configuration

All configuration lives in `src/main/resources/application.yml`. Key settings:

```yaml
google:
  client:
    id: <Your Google Client ID>        # Required for OAuth2 login

spring:
  datasource:
    url: jdbc:h2:mem:testdb            # In-memory H2 DB (dev only)
    driverClassName: org.h2.Driver
    username: sa
    password:
  jpa:
    hibernate:
      ddl-auto: update                 # Auto-creates/updates schema
    database-platform: org.hibernate.dialect.H2Dialect

management:
  endpoints:
    web:
      exposure:
        include: health                # Exposes /actuator/health
```

> **Note:** The H2 in-memory database resets on every restart. For production, replace the datasource config with a persistent database (e.g., PostgreSQL or MySQL).

---

## 🔌 API Overview

Base URL: `http://localhost:8080`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/actuator/health` | Health check |
| *(more endpoints to be documented)* | | |

> Full API documentation coming soon. Contributions to document endpoints are welcome!

---

## 🗄 Database

In development, the project uses an **H2 in-memory database** that is automatically configured by Spring Boot. The schema is auto-managed by Hibernate (`ddl-auto: update`).

To access the H2 console (if enabled), visit:

```
http://localhost:8080/h2-console
```

Use the following credentials:
- **JDBC URL:** `jdbc:h2:mem:testdb`
- **Username:** `sa`
- **Password:** *(leave blank)*

---

## 🤝 Contributing



1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push to your branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

Please follow standard Java/Spring Boot conventions and ensure all tests pass before submitting.

---

## 📄 License

This project is open-source. See the [LICENSE](LICENSE) file for details.

---

> Part of the **Eventra** full-stack project. For the frontend repository, see [Eventra-Frontend](#).
