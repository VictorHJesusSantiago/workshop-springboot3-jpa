<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-Current-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-README__PT.md-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-README__ES.md-C60B1E?style=for-the-badge)](README_ES.md)

</div>

---

<div align="center">

```
██╗    ██╗ ██████╗ ██████╗ ██╗  ██╗███████╗██╗  ██╗ ██████╗ ██████╗
██║    ██║██╔═══██╗██╔══██╗██║ ██╔╝██╔════╝██║  ██║██╔═══██╗██╔══██╗
██║ █╗ ██║██║   ██║██████╔╝█████╔╝ ███████╗███████║██║   ██║██████╔╝
██║███╗██║██║   ██║██╔══██╗██╔═██╗ ╚════██║██╔══██║██║   ██║██╔═══╝
╚███╔███╔╝╚██████╔╝██║  ██║██║  ██╗███████║██║  ██║╚██████╔╝██║
 ╚══╝╚══╝  ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝ ╚═════╝ ╚═╝
        Spring Boot 3 REST API Workshop — Foundational Checkpoint
```

---

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-Groovy%20DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![REST](https://img.shields.io/badge/API-REST-FF6B35?style=for-the-badge)]()
[![JUnit](https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white)](https://junit.org/junit5/)
[![Status](https://img.shields.io/badge/Status-Early%20Checkpoint-FCC624?style=for-the-badge)]()

<br/>

> **A Spring Boot 3 REST API workshop project, captured at its earliest scaffolding checkpoint**
> a single in-memory `User` resource, before JPA, a database, or persistence of any kind was introduced.

<br/>

![Java Files](https://img.shields.io/badge/Java%20Files-4-ED8B00?flat-square)
![Endpoints](https://img.shields.io/badge/REST%20Endpoints-1-6DB33F?style=flat-square)
![Entities](https://img.shields.io/badge/Entities-1%20(POJO)-FF6B35?style=flat-square)
![Persistence](https://img.shields.io/badge/Persistence-None%20Yet-B71C1C?style=flat-square)
![Gradle](https://img.shields.io/badge/Build-Gradle%20Wrapper-02303A?style=flat-square)

</div>

---

## 📑 Table of Contents

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ System**
- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Technology Stack](#-technology-stack)
- [Design Patterns](#-design-patterns-applied)
- [Project Structure](#-project-structure)

**📦 Modules**
- [CourseApplication — Bootstrap](#-courseapplication--bootstrap)
- [User — Domain POJO](#-user--domain-pojo)
- [UserResource — REST Controller](#-userresource--rest-controller)
- [Application Configuration](#-application-configuration)

</td>
<td valign="top" width="50%">

**💼 Business**
- [Business Rules](#-business-rules)
- [Functional Requirements](#-functional-requirements)
- [Non-Functional Requirements](#-non-functional-requirements)

**📐 Design**
- [Data Model](#-data-model)
- [System Flows](#-system-flows)

**🔐 Security & Ops**
- [Security](#-security)
- [Installation & Execution](#-installation--execution)
- [Automated Tests](#-automated-tests)
- [Metrics & Monitoring](#-metrics--monitoring)
- [Known Limitations](#-known-limitations)

</td>
</tr>
</table>

---

</details>

## 🌟 Overview

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

**workshop-springboot3-jpa** is the Gradle module of a Spring Boot 3 training course. Despite the repository name, the checkpoint captured in this working tree is the very first one: a single `@RestController`, one plain `User` POJO, and no JPA, no Spring Data, no database driver, and no `@Entity` annotation anywhere in the source tree. The `spring-boot-starter-data-jpa` and any JDBC/H2 dependency that a later checkpoint of this course would normally add are **not present** in `build.gradle`.

What exists today is a minimal, runnable Spring Boot 3 application that starts an embedded Tomcat server and exposes one hardcoded `GET /users` endpoint returning a single, in-memory `User` object constructed inline in the controller. This is the scaffolding stage of the workshop, the stage before the instructor introduces `@Entity`, `JpaRepository`, and a relational database, which is why this README documents the project honestly as a **pre-persistence checkpoint** rather than inventing JPA behavior that is not in the code.

### 🎯 System Objectives

| Objective | Description |
|-----------|-------------|
| 🚀 **Bootable Application** | Start a Spring Boot 3 application via `CourseApplication.main` |
| 🌐 **REST Exposure** | Expose an HTTP endpoint at `/users` returning JSON |
| 🧍 **Domain Modeling** | Represent a user with `id`, `name`, `email`, `phone`, `password` fields |
| 🧪 **Test Scaffolding** | Provide a Spring context-load smoke test |
| 🧱 **Build Reproducibility** | Build and run consistently via the Gradle Wrapper |
| 📚 **Course Foundation** | Serve as the starting commit onto which JPA, Spring Data, and a database will be layered in later course steps |

---

</details>

## 🏗️ System Architecture

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Module Diagram

```mermaid
flowchart TB
    subgraph BOOT["🚀  BOOTSTRAP"]
        MAIN["CourseApplication.java\n─────────────────────\n@SpringBootApplication\nmain(String[] args)\nSpringApplication.run"]
    end

    subgraph WEB["🌐  WEB LAYER"]
        CTRL["UserResource.java\n─────────────────────\n@RestController\n@RequestMapping /users\nfindAll() : ResponseEntity<User>"]
    end

    subgraph DOMAIN["🧍  DOMAIN LAYER"]
        ENTITY["User.java\n─────────────────────\nid, name, email\nphone, password\nSerializable · equals/hashCode(id)"]
    end

    subgraph CONFIG["⚙️  CONFIGURATION"]
        PROPS["application.properties\n─────────────────────\nspring.application.name=course"]
        BUILD["build.gradle\n─────────────────────\nspring-boot-starter-web\ntestImplementation: starter-test"]
    end

    subgraph ABSENT["🚫  NOT YET PRESENT"]
        direction LR
        JPA["JPA / Spring Data\n─────────────────────\nNo @Entity\nNo JpaRepository"]
        DB[("Database\n─────────────────────\nNo H2 / Postgres\nNo datasource config")]
    end

    MAIN --> CTRL
    CTRL -->|"instantiates inline"| ENTITY
    MAIN -.->|"reads"| PROPS
    BUILD -.->|"declares dependencies for"| MAIN
    CTRL -.->|"would depend on, once introduced"| JPA
    JPA -.->|"would persist to"| DB

    style BOOT fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style WEB fill:#1a3a1a,color:#fff,stroke:#4caf50
    style DOMAIN fill:#3a1a1a,color:#fff,stroke:#e57373
    style CONFIG fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style ABSENT fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Architecture Layers

```mermaid
flowchart LR
    subgraph L1["🌐 Web"]
        A1["UserResource\n@RestController"]
    end
    subgraph L2["🧍 Domain"]
        B1["User POJO\nplain fields"]
    end
    subgraph L3["⚙️ Config"]
        C1["application.properties\nbuild.gradle"]
    end
    subgraph L4["🚫 Persistence"]
        D1["Not implemented\nin this checkpoint"]
    end

    L1 --> L2
    L2 -.-> L4
    C1 --> L1

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#6A1B9A,color:#fff
    style L4 fill:#BF360C,color:#fff
```

The controller layer talks directly to a domain POJO with no repository, no service layer, and no persistence layer in between, since none of those layers have been introduced at this checkpoint yet.

---

</details>

## 🛠️ Technology Stack

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

<table>
<thead>
<tr>
<th>Layer</th>
<th>Technology</th>
<th>Version</th>
<th>Purpose</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="1"><strong>🧠 Language</strong></td>
<td>Java</td>
<td>17</td>
<td><code>sourceCompatibility = '17'</code> in <code>build.gradle</code></td>
</tr>
<tr>
<td rowspan="2"><strong>🌱 Framework</strong></td>
<td>Spring Boot</td>
<td>3.2.4</td>
<td><code>org.springframework.boot</code> Gradle plugin</td>
</tr>
<tr>
<td>Spring Dependency Management</td>
<td>1.1.4</td>
<td><code>io.spring.dependency-management</code> plugin — BOM version alignment</td>
</tr>
<tr>
<td rowspan="1"><strong>🌐 Web</strong></td>
<td>spring-boot-starter-web</td>
<td>managed by Boot BOM</td>
<td>Embedded Tomcat, Spring MVC, Jackson JSON serialization</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Testing</strong></td>
<td>spring-boot-starter-test</td>
<td>managed by Boot BOM</td>
<td>JUnit 5, `@SpringBootTest` context-load smoke test</td>
</tr>
<tr>
<td rowspan="2"><strong>🔧 Build</strong></td>
<td>Gradle</td>
<td>Groovy DSL (wrapper-pinned)</td>
<td><code>build.gradle</code>, <code>settings.gradle</code></td>
</tr>
<tr>
<td>Gradle Wrapper</td>
<td>bundled JAR + properties</td>
<td><code>gradlew</code> / <code>gradlew.bat</code> — reproducible builds without a local Gradle install</td>
</tr>
<tr>
<td rowspan="1"><strong>🚫 Not Present</strong></td>
<td>JPA / Hibernate / H2 / any JDBC driver</td>
<td>—</td>
<td>No such dependency is declared in <code>build.gradle</code> at this checkpoint</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Design Patterns Applied

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

| Pattern | Where | Rationale |
|---------|-------|-----------|
| 🧩 **Convention-over-Configuration Bootstrap** | `@SpringBootApplication` on `CourseApplication` | One annotation wires component scan, auto-configuration, and property loading |
| 🌐 **REST Controller / Resource** | `@RestController` + `@RequestMapping("/users")` on `UserResource` | Standard Spring MVC mapping of an HTTP path to a Java method |
| 📦 **DTO-as-Domain (transitional)** | `User` doubles as both the wire-format payload and the (future) persistence entity | Typical of a workshop's first checkpoint, before a DTO/entity split is introduced |
| 🪪 **Identity-based Equality** | `User.equals()` / `hashCode()` compare only `id` via `Objects.hash(id)` | Anticipates JPA entity semantics, where identity should be based on the primary key |
| 📨 **ResponseEntity Wrapping** | `ResponseEntity.ok().body(u)` in `findAll()` | Explicit control of the HTTP status code alongside the JSON body |
| 🔌 **Wrapper Script (Wrapper pattern)** | `gradlew` / `gradlew.bat` | Pins the exact Gradle version so every contributor builds identically |

---

</details>

## 📁 Project Structure

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

```
workshop-springboot3-jpa/
│
├── 📄 build.gradle                       # Plugins, dependencies (web + test only), Java 17 target
├── 📄 settings.gradle                    # rootProject.name = 'course'
├── 📄 gradlew / gradlew.bat              # Gradle wrapper launchers
├── 📄 .gitignore                         # Standard Gradle/IDE ignore rules
│
├── 📂 gradle/
│   └── 📂 wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties     # Pinned Gradle distribution
│
├── 📂 src/
│   ├── 📂 main/
│   │   ├── 📂 java/com/course/course/
│   │   │   ├── 📄 CourseApplication.java       # @SpringBootApplication entry point
│   │   │   ├── 📂 entities/
│   │   │   │   └── 📄 User.java                # Plain POJO: id, name, email, phone, password
│   │   │   └── 📂 resources/
│   │   │       └── 📄 UserResource.java        # @RestController — GET /users
│   │   │
│   │   └── 📂 resources/
│   │       └── 📄 application.properties       # spring.application.name=course
│   │
│   └── 📂 test/java/com/course/course/
│       └── 📄 CourseApplicationTests.java      # @SpringBootTest context-load smoke test
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

> [!NOTE]
> There is no `repositories/`, `services/`, `dto/`, or `application-test.properties` package yet, and no `src/main/resources/data.sql`, because persistence has not been introduced at this checkpoint.

---

</details>

## 📦 System Modules

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### 🚀 CourseApplication — Bootstrap

The single entry point of the application.

| Responsibility | Implementation |
|----------------|-----------------|
| Application bootstrap | `@SpringBootApplication` triggers component scan + auto-configuration |
| Process entry point | `public static void main(String[] args)` |
| Runtime launch | `SpringApplication.run(CourseApplication.class, args)` |

---

### 🧍 User — Domain POJO

`com.course.course.entities.User` is a plain, framework-agnostic Java class, **not** annotated with `@Entity`, `@Table`, or any JPA/Jakarta Persistence annotation.

| Field | Type | Notes |
|-------|------|-------|
| `id` | `Long` | Set manually by the caller; no generation strategy exists yet |
| `name` | `String` | Full name |
| `email` | `String` | Not validated, no `@Email` annotation |
| `phone` | `String` | Free-text, no format constraint |
| `password` | `String` | Stored and returned as plain text; see [Security](#-security) |

| Contract | Implementation |
|----------|-----------------|
| `Serializable` | Implements the marker interface with `serialVersionUID = 1L` |
| No-args constructor | Required for frameworks that instantiate via reflection |
| All-args constructor | `User(Long, String, String, String, String)` |
| Getters/Setters | Standard JavaBean accessors for every field |
| `equals()` / `hashCode()` | Identity based solely on `id`, via `Objects.hash(id)` / `Objects.equals(id, other.id)` |

---

### 🌐 UserResource — REST Controller

`com.course.course.resources.UserResource` is the only HTTP-facing class in the project.

| Element | Value |
|---------|-------|
| Class annotation | `@RestController` |
| Base path | `@RequestMapping(value = "/users")` |
| Method | `findAll()` |
| HTTP verb | `@GetMapping` (no path suffix → responds to `GET /users`) |
| Return type | `ResponseEntity<User>` |
| Behavior | Constructs `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` inline and returns it wrapped in `ResponseEntity.ok()` |

> [!NOTE]
> The method name `findAll` suggests a collection, but the current implementation returns a single `User` object, not a `List<User>`. This mismatch is expected to be resolved once a repository-backed implementation is introduced.

---

### ⚙️ Application Configuration

| File | Content | Purpose |
|------|---------|---------|
| `application.properties` | `spring.application.name=course` | Names the Spring application context; no datasource, no port override, no profile |
| `build.gradle` | `implementation 'org.springframework.boot:spring-boot-starter-web'` | Only dependency needed to run this checkpoint's REST endpoint |
| `settings.gradle` | `rootProject.name = 'course'` | Names the Gradle root project |

---

</details>

## 💼 Business Rules

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### 🧍 User Identity Rules

| # | Rule | Enforcement |
|---|------|-------------|
| BR-01 | A `User` is uniquely identified by its `id` field alone | `equals()`/`hashCode()` use only `id`, ignoring name/email/phone/password |
| BR-02 | Two `User` instances with the same `id` (including both `null`) are considered equal | `Objects.equals(id, other.id)` semantics |
| BR-03 | A `User` may be constructed with all fields unset via the no-args constructor | `public User() {}` |

### 🌐 API Response Rules

| # | Rule | Enforcement |
|---|------|-------------|
| BR-04 | `GET /users` always returns HTTP 200 with a body | `ResponseEntity.ok().body(u)`, no conditional branching exists |
| BR-05 | The returned user is currently a fixed, hardcoded record | `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` literal in `findAll()` |
| BR-06 | The response body is serialized to JSON automatically | Default Jackson message converter from `spring-boot-starter-web` |

---

</details>

## ✅ Functional Requirements

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| **RF-01** | The system shall start a Spring Boot application via `CourseApplication.main` | 🔴 High | ✅ Implemented |
| **RF-02** | The system shall expose a `GET /users` HTTP endpoint | 🔴 High | ✅ Implemented |
| **RF-03** | The endpoint shall return a JSON-serialized `User` object | 🔴 High | ✅ Implemented |
| **RF-04** | The endpoint shall respond with HTTP 200 on success | 🟡 Medium | ✅ Implemented |
| **RF-05** | The `User` domain type shall expose `id`, `name`, `email`, `phone`, `password` | 🔴 High | ✅ Implemented |
| **RF-06** | `User` instances shall support value comparison via `equals`/`hashCode` on `id` | 🟡 Medium | ✅ Implemented |
| **RF-07** | The application shall load its Spring context successfully at startup | 🔴 High | ✅ Implemented |
| **RF-08** | The endpoint shall return a collection of users, not a single fixed record | 🔴 High | ⬜ Planned |
| **RF-09** | The system shall persist `User` records to a relational database | 🔴 High | ⬜ Planned |
| **RF-10** | The system shall expose `@Entity`-annotated JPA entities | 🔴 High | ⬜ Planned |
| **RF-11** | The system shall provide a `JpaRepository`/`CrudRepository` for `User` | 🔴 High | ⬜ Planned |
| **RF-12** | The system shall support `GET /users/{id}` for a single record | 🟡 Medium | ⬜ Planned |
| **RF-13** | The system shall support `POST /users` to create a record | 🟡 Medium | ⬜ Planned |
| **RF-14** | The system shall support `PUT /users/{id}` to update a record | 🟡 Medium | ⬜ Planned |
| **RF-15** | The system shall support `DELETE /users/{id}` to remove a record | 🟡 Medium | ⬜ Planned |
| **RF-16** | The system shall validate incoming user data (e.g. e-mail format) | 🟡 Medium | ⬜ Planned |
| **RF-17** | The system shall seed initial data via `data.sql`/`import.sql` on startup | 🟢 Low | ⬜ Planned |
| **RF-18** | The system shall externalize the server port and datasource via profiles | 🟢 Low | ⬜ Planned |

---

</details>

## ⚡ Non-Functional Requirements

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| **RNF-01** | ⚡ Performance | Application startup time on developer hardware | Typically a few seconds for this minimal classpath |
| **RNF-02** | 📦 Footprint | Compiled classes count | 4 Java source files, no generated boilerplate |
| **RNF-03** | 🧱 Maintainability | Single-responsibility classes (bootstrap / domain / web) | Package split into `entities` and `resources` |
| **RNF-04** | 🔧 Build Reproducibility | Identical builds across machines | Gradle Wrapper pins the exact Gradle version |
| **RNF-05** | 🧪 Testability | Application context must load without error | `CourseApplicationTests.contextLoads()` |
| **RNF-06** | 📐 Portability | No OS-specific paths or native dependencies | Pure JVM/Gradle project |
| **RNF-07** | 🌍 Internationalization | No locale-specific logic present | Not applicable at this checkpoint |
| **RNF-08** | 🔐 Privacy | No secrets committed to the repository | `.gitignore` excludes IDE/build artifacts; no `.env` needed today |
| **RNF-09** | 📖 Documentation | Every implemented endpoint is documented in this README | `GET /users` fully described in [System Modules](#-userresource--rest-controller) |
| **RNF-10** | 🧩 Extensibility | Clear insertion points for future JPA/repository layers | Domain and web layers are already separated by package |

---

</details>

## 🗄️ Data Model

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

There is no database or JPA mapping in this checkpoint. The "data model" here is the **in-memory shape** of the `User` POJO and the single hardcoded record the controller currently returns.

### Entity-Relationship Diagram

```mermaid
erDiagram
    USER {
        Long id "manually assigned, e.g. 1L"
        string name "e.g. Maria"
        string email "e.g. maria@gmail.com, unvalidated"
        string phone "e.g. 999999, free text"
        string password "plain text, no hashing"
    }
    HTTP_RESPONSE ||--|| USER : "wraps exactly one instance of"
    HTTP_RESPONSE {
        int status "200 OK, hardcoded via ResponseEntity.ok()"
        string contentType "application/json"
    }
```

> [!NOTE]
> This diagram intentionally shows a single `USER` entity with no relationships, no table, and no persistence context, because none exist yet. A future checkpoint of this workshop would add `@Entity`, `@Id`, `@GeneratedValue`, and likely an `Order`/`OrderItem` set of related tables, consistent with typical "Spring Boot 3 + JPA" course material — but that code is not present in this repository today.

### In-Memory Record Specification

| Field | Java type | Current constraint |
|-------|-----------|---------------------|
| `id` | `Long` | None enforced; caller-supplied |
| `name` | `String` | None enforced |
| `email` | `String` | None enforced (no `@Email`, no uniqueness check) |
| `phone` | `String` | None enforced |
| `password` | `String` | None enforced; stored and serialized as plain text |

---

</details>

## 🔄 System Flows

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Application Startup Flow

```mermaid
flowchart TD
    START([java -jar / gradlew bootRun]) --> MAIN[CourseApplication.main]
    MAIN --> CTX[SpringApplication.run]
    CTX --> SCAN[Component scan: com.course.course.*]
    SCAN --> AUTO[Auto-configure embedded Tomcat + Jackson]
    AUTO --> READY([Application ready on default port 8080])

    style START fill:#1565C0,color:#fff
    style READY fill:#2E7D32,color:#fff
```

### GET /users Request Flow

```mermaid
sequenceDiagram
    autonumber
    participant C as 👤 HTTP Client
    participant T as 🌐 Embedded Tomcat
    participant R as 🎯 UserResource
    participant U as 🧍 User (POJO)

    C->>T: GET /users
    T->>R: dispatch to findAll()
    R->>U: new User(1L, "Maria", "maria@gmail.com", "999999", "12345")
    U-->>R: constructed instance
    R->>R: ResponseEntity.ok().body(u)
    R-->>T: 200 OK + JSON body
    T-->>C: HTTP/1.1 200 OK\n{"id":1,"name":"Maria",...}
```

### Test Execution Flow

```mermaid
stateDiagram-v2
    [*] --> ContextLoading: gradlew test
    ContextLoading --> ContextLoaded: @SpringBootTest bootstraps ApplicationContext
    ContextLoaded --> TestPassed: contextLoads() returns without exception
    ContextLoaded --> TestFailed: bean wiring or configuration error
    TestPassed --> [*]
    TestFailed --> [*]
```

---

</details>

## 🔐 Security

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Implemented Controls

| Control | Implementation | Effect |
|---------|---------------|--------|
| 🔒 **No secrets in source** | No API keys, DB credentials, or tokens in `application.properties` or elsewhere | Nothing sensitive to leak from this checkpoint |
| 🧾 **`.gitignore` present** | Excludes build output and IDE metadata | Keeps generated artifacts out of version control |
| 📦 **Minimal dependency surface** | Only `spring-boot-starter-web` and `spring-boot-starter-test` | Small attack surface at this stage |

### Known Security Limitations

> [!WARNING]
> This checkpoint has no Spring Security dependency, no authentication, and no password hashing. It should never be exposed on a public network as-is.

| Limitation | Risk | Mitigation path |
|------------|------|-----------------|
| 🔓 **No authentication or authorization** | `GET /users` is reachable by anyone who can reach the port | Add `spring-boot-starter-security` once an auth model is designed |
| 🔑 **Password stored and returned as plain text** | The `password` field is serialized verbatim in the JSON response | Never return password fields; introduce a DTO that excludes sensitive fields |
| 🚫 **No input validation** | Future write endpoints (`POST`/`PUT`) would accept unvalidated data | Add Bean Validation (`spring-boot-starter-validation`) with `@NotBlank`, `@Email` |
| 🌐 **No CORS configuration** | Any origin could call the API once deployed | Configure `CorsRegistry` explicitly before exposing the API to a browser client |
| 🧯 **No rate limiting or request throttling** | A single endpoint could be hit at unlimited frequency | Add a gateway/filter layer if the API becomes public |
| 🗄️ **No database, so no SQL injection surface today** | N/A at this checkpoint | Once JPA/JDBC is introduced, use parameterized queries (`JpaRepository` methods already do this by default) |

---

</details>

## 🚀 Installation & Execution

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Prerequisites

```bash
# Java Development Kit 17 or newer
java -version        # expect 17+

# No local Gradle install required — the wrapper is committed.
```

### Build

```bash
# Compile and package the application
./gradlew build
# Output: build/libs/course-0.0.1-SNAPSHOT.jar

# Compile only, skipping tests
./gradlew build -x test

# Clean all build artifacts
./gradlew clean
```

### Execution

```bash
# Run directly via the Gradle wrapper (embedded Tomcat on port 8080)
./gradlew bootRun

# Or run the packaged jar
java -jar build/libs/course-0.0.1-SNAPSHOT.jar

# Exercise the only endpoint
curl http://localhost:8080/users
# {"id":1,"name":"Maria","email":"maria@gmail.com","phone":"999999","password":"12345"}
```

### Gradle Targets

| Target | Purpose |
|--------|---------|
| `./gradlew tasks` | List every available task |
| `./gradlew build` | Compile, test, and package the jar |
| `./gradlew bootRun` | Run the application with an embedded server |
| `./gradlew test` | Run the JUnit 5 test suite |
| `./gradlew clean` | Delete `build/` |

### Build Configuration

| Setting | Value | Declared in |
|---------|-------|-------------|
| `group` | `com.course` | `build.gradle` |
| `version` | `0.0.1-SNAPSHOT` | `build.gradle` |
| `sourceCompatibility` | `17` | `build.gradle` |
| Spring Boot plugin | `3.2.4` | `build.gradle` |
| Dependency management plugin | `1.1.4` | `build.gradle` |
| `spring.application.name` | `course` | `application.properties` |
| Root project name | `course` | `settings.gradle` |

---

</details>

## 🧪 Automated Tests

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Test Architecture

```mermaid
flowchart TB
    subgraph TEST["🧪 src/test/java/com/course/course"]
        T1["CourseApplicationTests.java\n─────────────\n@SpringBootTest\ncontextLoads()\nNo assertions beyond context bootstrap"]
    end
    subgraph RUNNER["⚙️ Execution"]
        R1["JUnit 5 (Jupiter)"]
        R2["Spring Test Context Framework"]
    end

    T1 --> R1 --> R2

    style TEST fill:#1e3a5f,color:#fff
    style RUNNER fill:#3a2a1a,color:#fff
```

| Test file | Location | What it verifies |
|-----------|----------|-------------------|
| `CourseApplicationTests.java` | `src/test/java/com/course/course/` | The full Spring `ApplicationContext` bootstraps without throwing — a smoke test, not a behavioral test |

There are currently **no controller tests** (e.g. `MockMvc` against `GET /users`) and **no unit tests** for `User.equals()`/`hashCode()`.

### Running the Tests

```bash
# Run the full test suite
./gradlew test

# HTML report
# build/reports/tests/test/index.html
```

### Manual Acceptance Checklist

| # | Scenario | Expected result |
|---|----------|-----------------|
| 1 | Run `./gradlew bootRun` | Application starts, embedded Tomcat listens on port 8080 |
| 2 | `curl http://localhost:8080/users` | Returns HTTP 200 with the hardcoded Maria JSON payload |
| 3 | `curl -i http://localhost:8080/users` (headers) | `Content-Type: application/json` |
| 4 | `curl http://localhost:8080/users/1` | Returns HTTP 404 — no path-variable mapping exists yet |
| 5 | `curl -X POST http://localhost:8080/users` | Returns HTTP 405 Method Not Allowed — no `@PostMapping` exists |
| 6 | Run `./gradlew test` | `contextLoads()` passes, confirming no bean-wiring errors |
| 7 | Stop and restart the application | Data resets each run, confirming there is no persistence |

---

</details>

## 📊 Metrics & Monitoring

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

### Codebase Metrics

| Metric | Value |
|--------|-------|
| Java source files (main) | 3 (`CourseApplication`, `User`, `UserResource`) |
| Java source files (test) | 1 (`CourseApplicationTests`) |
| REST endpoints | 1 (`GET /users`) |
| Domain classes | 1 (`User`, plain POJO) |
| Declared dependencies | 1 runtime (`spring-boot-starter-web`) + 1 test (`spring-boot-starter-test`) |
| Configuration files | 1 (`application.properties`, single key) |
| Persistence layer classes | 0 |

### Runtime Signals

| Signal | Source | Where to observe |
|--------|--------|------------------|
| Startup success | Spring Boot banner + "Started CourseApplication" log line | Console / `bootRun` output |
| Request handling | Spring MVC `DispatcherServlet` logs | Console, at `DEBUG` logging level |
| Context load failure | Bean creation exception at startup | Console stack trace |

### Useful Diagnostic Commands

```bash
# Confirm the app is listening
curl -i http://localhost:8080/users

# Inspect the packaged jar's manifest
unzip -p build/libs/course-0.0.1-SNAPSHOT.jar META-INF/MANIFEST.MF

# List declared dependencies actually resolved
./gradlew dependencies --configuration runtimeClasspath
```

### Standardized Response Codes

| Code | Meaning | When observed |
|------|---------|----------------|
| `200 OK` | `GET /users` succeeded | Always, for the only implemented endpoint |
| `404 Not Found` | Path does not match any `@RequestMapping` | Any other path, e.g. `/users/1` |
| `405 Method Not Allowed` | Verb not supported on `/users` | `POST`, `PUT`, `DELETE` on `/users` |
| `500 Internal Server Error` | Unhandled exception | Would occur if the controller logic were extended without error handling |

---

</details>

## ⚠️ Known Limitations

<details>
<summary>▶️ <strong>Click to expand / collapse this section</strong></summary>

> [!IMPORTANT]
> This repository captures a Spring Boot 3 workshop at its earliest checkpoint, before JPA, Spring Data, or a database were introduced, despite the "jpa" name in the repository. Documentation below reflects the code exactly as it exists today.

| Category | Issue | Status |
|----------|-------|--------|
| 🗄️ **No persistence** | No `@Entity`, `JpaRepository`, database driver, or datasource configuration exists | ⚠️ Open — expected next step of the course |
| 🔢 **`findAll()` returns one object, not a list** | Method name implies a collection, but the return type is `ResponseEntity<User>` | ⚠️ Open |
| 🔐 **Password exposed in the API response** | `password` is serialized to JSON in plain text | ⚠️ Open |
| 🚫 **No input validation** | No Bean Validation dependency or annotations on `User` | ⚠️ Open |
| 🧪 **Minimal test coverage** | Only a context-load smoke test exists; no controller or unit tests | ⚠️ Open |
| 🌐 **No CRUD beyond read** | No `POST`/`PUT`/`DELETE` mappings exist | ⬜ Planned — course roadmap |
| 🔓 **No Spring Security** | No authentication/authorization dependency declared | ➕ Intentional at this stage — not yet covered in the workshop |
| 📄 **Single hardcoded record** | The endpoint always returns the same "Maria" user regardless of input | ➕ Intentional — this is the pre-persistence checkpoint |
| 📚 **README previously described a more advanced (JPA) state** | Earlier documentation described entities/repositories not present in this commit | ✅ Fixed — this README now reflects only the code that exists |

> [!TIP]
> The single highest-value next step for this workshop checkpoint is adding `spring-boot-starter-data-jpa` plus an embedded H2 (or Postgres) dependency, annotating `User` with `@Entity`/`@Id`/`@GeneratedValue`, and replacing the hardcoded `findAll()` body with a `UserRepository.findAll()` call, exactly the progression this course is building toward.

</details>

---

<div align="center">

---

### 🌱 workshop-springboot3-jpa

*One endpoint, one POJO, and the road to JPA still ahead*

[![Spring Boot](https://img.shields.io/badge/Built%20with-Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Written%20in-Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Gradle](https://img.shields.io/badge/Built%20by-Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)](https://gradle.org/)
[![Checkpoint](https://img.shields.io/badge/Stage-Pre--Persistence-FCC624?style=flat-square)]()

<br/>

```
"Every repository starts with a hardcoded record —
 the database comes later, the intent comes first."
```

</div>
