<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-README.md-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-README__PT.md-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-Actual-C60B1E?style=for-the-badge)](README_ES.md)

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
      Taller de API REST con Spring Boot 3 — Punto de Control Base
```

---

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-Groovy%20DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![REST](https://img.shields.io/badge/API-REST-FF6B35?style=for-the-badge)]()
[![JUnit](https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white)](https://junit.org/junit5/)
[![Status](https://img.shields.io/badge/Estado-Punto%20de%20Control%20Inicial-FCC624?style=for-the-badge)]()

<br/>

> **Un proyecto de taller de API REST con Spring Boot 3, capturado en su punto de control más temprano**
> un único recurso `User` en memoria, antes de que se introdujera JPA, una base de datos, o cualquier tipo de persistencia.

<br/>

![Java Files](https://img.shields.io/badge/Archivos%20Java-4-ED8B00?flat-square)
![Endpoints](https://img.shields.io/badge/Endpoints%20REST-1-6DB33F?style=flat-square)
![Entities](https://img.shields.io/badge/Entidades-1%20(POJO)-FF6B35?style=flat-square)
![Persistence](https://img.shields.io/badge/Persistencia-Aún%20No-B71C1C?style=flat-square)
![Gradle](https://img.shields.io/badge/Build-Gradle%20Wrapper-02303A?style=flat-square)

</div>

---

## 📑 Tabla de Contenidos

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ Sistema**
- [Visión General](#-visión-general)
- [Arquitectura del Sistema](#-arquitectura-del-sistema)
- [Stack Tecnológico](#-stack-tecnológico)
- [Patrones de Diseño Aplicados](#-patrones-de-diseño-aplicados)
- [Estructura del Proyecto](#-estructura-del-proyecto)

**📦 Módulos**
- [CourseApplication — Arranque](#-courseapplication--arranque)
- [User — POJO de Dominio](#-user--pojo-de-dominio)
- [UserResource — Controlador REST](#-userresource--controlador-rest)
- [Configuración de la Aplicación](#-configuración-de-la-aplicación)

</td>
<td valign="top" width="50%">

**💼 Negocio**
- [Reglas de Negocio](#-reglas-de-negocio)
- [Requisitos Funcionales](#-requisitos-funcionales)
- [Requisitos No Funcionales](#-requisitos-no-funcionales)

**📐 Diseño**
- [Modelo de Datos](#-modelo-de-datos)
- [Flujos del Sistema](#-flujos-del-sistema)

**🔐 Seguridad & Operaciones**
- [Seguridad](#-seguridad)
- [Instalación & Ejecución](#-instalación--ejecución)
- [Pruebas Automatizadas](#-pruebas-automatizadas)
- [Métricas & Monitoreo](#-métricas--monitoreo)
- [Limitaciones Conocidas](#-limitaciones-conocidas)

</td>
</tr>
</table>

---

</details>

## 🌟 Visión General

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

**workshop-springboot3-jpa** es el módulo Gradle de un curso de capacitación en Spring Boot 3. A pesar del nombre del repositorio, el punto de control capturado en este árbol de trabajo es el primero de todos: un único `@RestController`, un POJO `User` simple, y ningún JPA, Spring Data, driver de base de datos, ni anotación `@Entity` en ninguna parte del código fuente. Las dependencias `spring-boot-starter-data-jpa` y cualquier driver JDBC/H2 que un punto de control posterior de este curso normalmente añadiría **no están presentes** en `build.gradle`.

Lo que existe hoy es una aplicación Spring Boot 3 mínima y ejecutable, que inicia un servidor Tomcat embebido y expone un único endpoint fijo `GET /users`, devolviendo un único objeto `User` en memoria construido directamente en el controlador. Esta es la etapa de andamiaje del taller, la etapa previa a que el instructor introduzca `@Entity`, `JpaRepository` y una base de datos relacional, razón por la cual este README documenta el proyecto honestamente como un **punto de control pre-persistencia**, en lugar de inventar comportamiento JPA que no está en el código.

### 🎯 Objetivos del Sistema

| Objetivo | Descripción |
|-----------|-------------|
| 🚀 **Aplicación Arrancable** | Iniciar una aplicación Spring Boot 3 mediante `CourseApplication.main` |
| 🌐 **Exposición REST** | Exponer un endpoint HTTP en `/users` que devuelve JSON |
| 🧍 **Modelado de Dominio** | Representar un usuario con campos `id`, `name`, `email`, `phone`, `password` |
| 🧪 **Andamiaje de Pruebas** | Proveer una prueba de humo de carga del contexto Spring |
| 🧱 **Reproducibilidad de Build** | Compilar y ejecutar de forma consistente vía Gradle Wrapper |
| 📚 **Fundamento del Curso** | Servir como el commit inicial sobre el cual se añadirán JPA, Spring Data y una base de datos en pasos posteriores del curso |

---

</details>

## 🏗️ Arquitectura del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Diagrama de Módulos

```mermaid
flowchart TB
    subgraph BOOT["🚀  ARRANQUE"]
        MAIN["CourseApplication.java\n─────────────────────\n@SpringBootApplication\nmain(String[] args)\nSpringApplication.run"]
    end

    subgraph WEB["🌐  CAPA WEB"]
        CTRL["UserResource.java\n─────────────────────\n@RestController\n@RequestMapping /users\nfindAll() : ResponseEntity<User>"]
    end

    subgraph DOMAIN["🧍  CAPA DE DOMINIO"]
        ENTITY["User.java\n─────────────────────\nid, name, email\nphone, password\nSerializable · equals/hashCode(id)"]
    end

    subgraph CONFIG["⚙️  CONFIGURACIÓN"]
        PROPS["application.properties\n─────────────────────\nspring.application.name=course"]
        BUILD["build.gradle\n─────────────────────\nspring-boot-starter-web\ntestImplementation: starter-test"]
    end

    subgraph ABSENT["🚫  AÚN NO PRESENTE"]
        direction LR
        JPA["JPA / Spring Data\n─────────────────────\nSin @Entity\nSin JpaRepository"]
        DB[("Base de Datos\n─────────────────────\nSin H2 / Postgres\nSin config. de datasource")]
    end

    MAIN --> CTRL
    CTRL -->|"instancia inline"| ENTITY
    MAIN -.->|"lee"| PROPS
    BUILD -.->|"declara dependencias para"| MAIN
    CTRL -.->|"dependería de, una vez introducido"| JPA
    JPA -.->|"persistiría en"| DB

    style BOOT fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style WEB fill:#1a3a1a,color:#fff,stroke:#4caf50
    style DOMAIN fill:#3a1a1a,color:#fff,stroke:#e57373
    style CONFIG fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style ABSENT fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Capas de Arquitectura

```mermaid
flowchart LR
    subgraph L1["🌐 Web"]
        A1["UserResource\n@RestController"]
    end
    subgraph L2["🧍 Dominio"]
        B1["User POJO\ncampos simples"]
    end
    subgraph L3["⚙️ Configuración"]
        C1["application.properties\nbuild.gradle"]
    end
    subgraph L4["🚫 Persistencia"]
        D1["No implementada\nen este punto de control"]
    end

    L1 --> L2
    L2 -.-> L4
    C1 --> L1

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#6A1B9A,color:#fff
    style L4 fill:#BF360C,color:#fff
```

La capa de controlador se comunica directamente con un POJO de dominio, sin repositorio, sin capa de servicio y sin capa de persistencia en medio, ya que ninguna de esas capas se ha introducido todavía en este punto de control.

---

</details>

## 🛠️ Stack Tecnológico

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

<table>
<thead>
<tr>
<th>Capa</th>
<th>Tecnología</th>
<th>Versión</th>
<th>Propósito</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="1"><strong>🧠 Lenguaje</strong></td>
<td>Java</td>
<td>17</td>
<td><code>sourceCompatibility = '17'</code> en <code>build.gradle</code></td>
</tr>
<tr>
<td rowspan="2"><strong>🌱 Framework</strong></td>
<td>Spring Boot</td>
<td>3.2.4</td>
<td>Plugin de Gradle <code>org.springframework.boot</code></td>
</tr>
<tr>
<td>Spring Dependency Management</td>
<td>1.1.4</td>
<td>Plugin <code>io.spring.dependency-management</code> — alineación de versiones vía BOM</td>
</tr>
<tr>
<td rowspan="1"><strong>🌐 Web</strong></td>
<td>spring-boot-starter-web</td>
<td>gestionado por el BOM de Boot</td>
<td>Tomcat embebido, Spring MVC, serialización JSON con Jackson</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Pruebas</strong></td>
<td>spring-boot-starter-test</td>
<td>gestionado por el BOM de Boot</td>
<td>JUnit 5, prueba de humo `@SpringBootTest`</td>
</tr>
<tr>
<td rowspan="2"><strong>🔧 Build</strong></td>
<td>Gradle</td>
<td>Groovy DSL (fijado por wrapper)</td>
<td><code>build.gradle</code>, <code>settings.gradle</code></td>
</tr>
<tr>
<td>Gradle Wrapper</td>
<td>JAR + properties incluidos</td>
<td><code>gradlew</code> / <code>gradlew.bat</code> — builds reproducibles sin instalación local de Gradle</td>
</tr>
<tr>
<td rowspan="1"><strong>🚫 Ausente</strong></td>
<td>JPA / Hibernate / H2 / cualquier driver JDBC</td>
<td>—</td>
<td>Ninguna de estas dependencias está declarada en <code>build.gradle</code> en este punto de control</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Patrones de Diseño Aplicados

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

| Patrón | Dónde | Justificación |
|---------|-------|-----------|
| 🧩 **Arranque por Convención** | `@SpringBootApplication` en `CourseApplication` | Una sola anotación conecta component scan, auto-configuración y carga de properties |
| 🌐 **Controlador/Recurso REST** | `@RestController` + `@RequestMapping("/users")` en `UserResource` | Mapeo estándar de Spring MVC de una ruta HTTP a un método Java |
| 📦 **DTO-como-Dominio (transitorio)** | `User` funciona tanto como payload de transporte como (futura) entidad de persistencia | Típico del primer punto de control de un taller, antes de introducir una separación DTO/entidad |
| 🪪 **Igualdad Basada en Identidad** | `User.equals()` / `hashCode()` comparan solo `id` vía `Objects.hash(id)` | Anticipa la semántica de entidad JPA, donde la identidad debe basarse en la clave primaria |
| 📨 **Envoltura con ResponseEntity** | `ResponseEntity.ok().body(u)` en `findAll()` | Control explícito del código de estado HTTP junto con el cuerpo JSON |
| 🔌 **Patrón Wrapper** | `gradlew` / `gradlew.bat` | Fija la versión exacta de Gradle para que cada colaborador compile de forma idéntica |

---

</details>

## 📁 Estructura del Proyecto

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

```
workshop-springboot3-jpa/
│
├── 📄 build.gradle                       # Plugins, dependencias (solo web + test), objetivo Java 17
├── 📄 settings.gradle                    # rootProject.name = 'course'
├── 📄 gradlew / gradlew.bat              # Lanzadores del Gradle wrapper
├── 📄 .gitignore                         # Reglas estándar de ignore para Gradle/IDE
│
├── 📂 gradle/
│   └── 📂 wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties     # Distribución de Gradle fijada
│
├── 📂 src/
│   ├── 📂 main/
│   │   ├── 📂 java/com/course/course/
│   │   │   ├── 📄 CourseApplication.java       # Punto de entrada @SpringBootApplication
│   │   │   ├── 📂 entities/
│   │   │   │   └── 📄 User.java                # POJO simple: id, name, email, phone, password
│   │   │   └── 📂 resources/
│   │   │       └── 📄 UserResource.java        # @RestController — GET /users
│   │   │
│   │   └── 📂 resources/
│   │       └── 📄 application.properties       # spring.application.name=course
│   │
│   └── 📂 test/java/com/course/course/
│       └── 📄 CourseApplicationTests.java      # Prueba de humo @SpringBootTest de carga de contexto
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

> [!NOTE]
> Todavía no existen paquetes `repositories/`, `services/`, `dto/`, ni `application-test.properties`, ni ningún `src/main/resources/data.sql`, porque la persistencia aún no se ha introducido en este punto de control.

---

</details>

## 📦 Módulos del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### 🚀 CourseApplication — Arranque

El único punto de entrada de la aplicación.

| Responsabilidad | Implementación |
|----------------|-----------------|
| Arranque de la aplicación | `@SpringBootApplication` dispara component scan + auto-configuración |
| Punto de entrada del proceso | `public static void main(String[] args)` |
| Lanzamiento en runtime | `SpringApplication.run(CourseApplication.class, args)` |

---

### 🧍 User — POJO de Dominio

`com.course.course.entities.User` es una clase Java simple, agnóstica de framework, **no** anotada con `@Entity`, `@Table` ni ninguna anotación JPA/Jakarta Persistence.

| Campo | Tipo | Notas |
|-------|------|-------|
| `id` | `Long` | Asignado manualmente por el llamador; todavía no existe ninguna estrategia de generación |
| `name` | `String` | Nombre completo |
| `email` | `String` | No validado, sin anotación `@Email` |
| `phone` | `String` | Texto libre, sin restricción de formato |
| `password` | `String` | Almacenado y devuelto como texto plano; ver [Seguridad](#-seguridad) |

| Contrato | Implementación |
|----------|-----------------|
| `Serializable` | Implementa la interfaz marcadora con `serialVersionUID = 1L` |
| Constructor sin argumentos | Necesario para frameworks que instancian vía reflexión |
| Constructor con todos los argumentos | `User(Long, String, String, String, String)` |
| Getters/Setters | Accesores JavaBean estándar para cada campo |
| `equals()` / `hashCode()` | Identidad basada únicamente en `id`, vía `Objects.hash(id)` / `Objects.equals(id, other.id)` |

---

### 🌐 UserResource — Controlador REST

`com.course.course.resources.UserResource` es la única clase orientada a HTTP del proyecto.

| Elemento | Valor |
|---------|-------|
| Anotación de clase | `@RestController` |
| Ruta base | `@RequestMapping(value = "/users")` |
| Método | `findAll()` |
| Verbo HTTP | `@GetMapping` (sin sufijo de ruta → responde a `GET /users`) |
| Tipo de retorno | `ResponseEntity<User>` |
| Comportamiento | Construye `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` en línea y lo devuelve envuelto en `ResponseEntity.ok()` |

> [!NOTE]
> El nombre del método `findAll` sugiere una colección, pero la implementación actual devuelve un único objeto `User`, no una `List<User>`. Esta discrepancia se espera que se resuelva una vez que se introduzca una implementación respaldada por repositorio.

---

### ⚙️ Configuración de la Aplicación

| Archivo | Contenido | Propósito |
|------|---------|---------|
| `application.properties` | `spring.application.name=course` | Nombra el contexto de la aplicación Spring; sin datasource, sin sobreescritura de puerto, sin perfil |
| `build.gradle` | `implementation 'org.springframework.boot:spring-boot-starter-web'` | Única dependencia necesaria para ejecutar el endpoint REST de este punto de control |
| `settings.gradle` | `rootProject.name = 'course'` | Nombra el proyecto raíz de Gradle |

---

</details>

## 💼 Reglas de Negocio

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### 🧍 Reglas de Identidad del Usuario

| # | Regla | Aplicación |
|---|------|-------------|
| RN-01 | Un `User` se identifica únicamente por su campo `id` | `equals()`/`hashCode()` usan solo `id`, ignorando name/email/phone/password |
| RN-02 | Dos instancias de `User` con el mismo `id` (incluyendo ambos `null`) se consideran iguales | Semántica de `Objects.equals(id, other.id)` |
| RN-03 | Un `User` puede construirse con todos los campos sin definir vía el constructor sin argumentos | `public User() {}` |

### 🌐 Reglas de Respuesta de la API

| # | Regla | Aplicación |
|---|------|-------------|
| RN-04 | `GET /users` siempre devuelve HTTP 200 con un cuerpo | `ResponseEntity.ok().body(u)`, no existe ninguna ramificación condicional |
| RN-05 | El usuario devuelto es actualmente un registro fijo y codificado | Literal `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` en `findAll()` |
| RN-06 | El cuerpo de la respuesta se serializa automáticamente a JSON | Convertidor de mensajes Jackson por defecto de `spring-boot-starter-web` |

---

</details>

## ✅ Requisitos Funcionales

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

| ID | Requisito | Prioridad | Estado |
|----|-------------|----------|--------|
| **RF-01** | El sistema debe iniciar una aplicación Spring Boot mediante `CourseApplication.main` | 🔴 Alta | ✅ Implementado |
| **RF-02** | El sistema debe exponer un endpoint HTTP `GET /users` | 🔴 Alta | ✅ Implementado |
| **RF-03** | El endpoint debe devolver un objeto `User` serializado en JSON | 🔴 Alta | ✅ Implementado |
| **RF-04** | El endpoint debe responder con HTTP 200 en caso de éxito | 🟡 Media | ✅ Implementado |
| **RF-05** | El tipo de dominio `User` debe exponer `id`, `name`, `email`, `phone`, `password` | 🔴 Alta | ✅ Implementado |
| **RF-06** | Las instancias de `User` deben soportar comparación de valor vía `equals`/`hashCode` en `id` | 🟡 Media | ✅ Implementado |
| **RF-07** | La aplicación debe cargar su contexto Spring con éxito al iniciar | 🔴 Alta | ✅ Implementado |
| **RF-08** | El endpoint debe devolver una colección de usuarios, no un único registro fijo | 🔴 Alta | ⬜ Planificado |
| **RF-09** | El sistema debe persistir registros `User` en una base de datos relacional | 🔴 Alta | ⬜ Planificado |
| **RF-10** | El sistema debe exponer entidades JPA anotadas con `@Entity` | 🔴 Alta | ⬜ Planificado |
| **RF-11** | El sistema debe proveer un `JpaRepository`/`CrudRepository` para `User` | 🔴 Alta | ⬜ Planificado |
| **RF-12** | El sistema debe soportar `GET /users/{id}` para un único registro | 🟡 Media | ⬜ Planificado |
| **RF-13** | El sistema debe soportar `POST /users` para crear un registro | 🟡 Media | ⬜ Planificado |
| **RF-14** | El sistema debe soportar `PUT /users/{id}` para actualizar un registro | 🟡 Media | ⬜ Planificado |
| **RF-15** | El sistema debe soportar `DELETE /users/{id}` para eliminar un registro | 🟡 Media | ⬜ Planificado |
| **RF-16** | El sistema debe validar los datos de usuario entrantes (ej. formato de correo) | 🟡 Media | ⬜ Planificado |
| **RF-17** | El sistema debe sembrar datos iniciales vía `data.sql`/`import.sql` al iniciar | 🟢 Baja | ⬜ Planificado |
| **RF-18** | El sistema debe externalizar el puerto del servidor y el datasource vía perfiles | 🟢 Baja | ⬜ Planificado |

---

</details>

## ⚡ Requisitos No Funcionales

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

| ID | Categoría | Requisito | Objetivo |
|----|----------|-------------|--------|
| **RNF-01** | ⚡ Rendimiento | Tiempo de arranque de la aplicación en hardware de desarrollador | Típicamente unos pocos segundos para este classpath mínimo |
| **RNF-02** | 📦 Peso | Cantidad de clases compiladas | 4 archivos fuente Java, sin código repetitivo generado |
| **RNF-03** | 🧱 Mantenibilidad | Clases de responsabilidad única (arranque / dominio / web) | Paquete dividido en `entities` y `resources` |
| **RNF-04** | 🔧 Reproducibilidad de Build | Builds idénticos entre máquinas | Gradle Wrapper fija la versión exacta de Gradle |
| **RNF-05** | 🧪 Testabilidad | El contexto de la aplicación debe cargar sin error | `CourseApplicationTests.contextLoads()` |
| **RNF-06** | 📐 Portabilidad | Ninguna ruta específica de SO ni dependencia nativa | Proyecto Gradle/JVM puro |
| **RNF-07** | 🌍 Internacionalización | Ninguna lógica específica de localidad presente | No aplica en este punto de control |
| **RNF-08** | 🔐 Privacidad | Ningún secreto comprometido en el repositorio | `.gitignore` excluye artefactos de IDE/build; ningún `.env` necesario hoy |
| **RNF-09** | 📖 Documentación | Todo endpoint implementado está documentado en este README | `GET /users` completamente descrito en [Módulos del Sistema](#-userresource--controlador-rest) |
| **RNF-10** | 🧩 Extensibilidad | Puntos de inserción claros para futuras capas JPA/repositorio | Las capas de dominio y web ya están separadas por paquete |

---

</details>

## 🗄️ Modelo de Datos

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

No hay base de datos ni mapeo JPA en este punto de control. El "modelo de datos" aquí es la **forma en memoria** del POJO `User` y del único registro codificado que el controlador devuelve actualmente.

### Diagrama Entidad-Relación

```mermaid
erDiagram
    USER {
        Long id "asignado manualmente, ej. 1L"
        string name "ej. Maria"
        string email "ej. maria@gmail.com, sin validar"
        string phone "ej. 999999, texto libre"
        string password "texto plano, sin hashing"
    }
    HTTP_RESPONSE ||--|| USER : "envuelve exactamente una instancia de"
    HTTP_RESPONSE {
        int status "200 OK, fijo vía ResponseEntity.ok()"
        string contentType "application/json"
    }
```

> [!NOTE]
> Este diagrama muestra intencionalmente una única entidad `USER`, sin relaciones, sin tabla y sin contexto de persistencia, porque ninguno de ellos existe todavía. Un punto de control futuro de este taller añadiría `@Entity`, `@Id`, `@GeneratedValue` y probablemente un conjunto de tablas `Order`/`OrderItem`, consistente con el material típico de curso "Spring Boot 3 + JPA" — pero ese código no está presente en este repositorio hoy.

### Especificación del Registro en Memoria

| Campo | Tipo Java | Restricción actual |
|-------|-----------|---------------------|
| `id` | `Long` | Ninguna aplicada; provista por el llamador |
| `name` | `String` | Ninguna aplicada |
| `email` | `String` | Ninguna aplicada (sin `@Email`, sin verificación de unicidad) |
| `phone` | `String` | Ninguna aplicada |
| `password` | `String` | Ninguna aplicada; almacenado y serializado como texto plano |

---

</details>

## 🔄 Flujos del Sistema

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Flujo de Arranque de la Aplicación

```mermaid
flowchart TD
    START([java -jar / gradlew bootRun]) --> MAIN[CourseApplication.main]
    MAIN --> CTX[SpringApplication.run]
    CTX --> SCAN[Component scan: com.course.course.*]
    SCAN --> AUTO[Auto-configura Tomcat embebido + Jackson]
    AUTO --> READY([Aplicación lista en el puerto por defecto 8080])

    style START fill:#1565C0,color:#fff
    style READY fill:#2E7D32,color:#fff
```

### Flujo de la Petición GET /users

```mermaid
sequenceDiagram
    autonumber
    participant C as 👤 Cliente HTTP
    participant T as 🌐 Tomcat Embebido
    participant R as 🎯 UserResource
    participant U as 🧍 User (POJO)

    C->>T: GET /users
    T->>R: despacha a findAll()
    R->>U: new User(1L, "Maria", "maria@gmail.com", "999999", "12345")
    U-->>R: instancia construida
    R->>R: ResponseEntity.ok().body(u)
    R-->>T: 200 OK + cuerpo JSON
    T-->>C: HTTP/1.1 200 OK\n{"id":1,"name":"Maria",...}
```

### Flujo de Ejecución de Pruebas

```mermaid
stateDiagram-v2
    [*] --> ContextLoading: gradlew test
    ContextLoading --> ContextLoaded: @SpringBootTest inicializa ApplicationContext
    ContextLoaded --> TestPassed: contextLoads() retorna sin excepción
    ContextLoaded --> TestFailed: error de wiring de bean o configuración
    TestPassed --> [*]
    TestFailed --> [*]
```

---

</details>

## 🔐 Seguridad

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Controles Implementados

| Control | Implementación | Efecto |
|---------|---------------|--------|
| 🔒 **Ningún secreto en el código fuente** | Ninguna clave de API, credencial de BD o token en `application.properties` ni en ninguna otra parte | Nada sensible que filtrar desde este punto de control |
| 🧾 **`.gitignore` presente** | Excluye salida de build y metadatos de IDE | Mantiene los artefactos generados fuera del control de versiones |
| 📦 **Superficie mínima de dependencias** | Solo `spring-boot-starter-web` y `spring-boot-starter-test` | Superficie de ataque pequeña en esta etapa |

### Limitaciones de Seguridad Conocidas

> [!WARNING]
> Este punto de control no tiene dependencia de Spring Security, ni autenticación, ni hashing de contraseñas. Nunca debe exponerse en una red pública tal cual está.

| Limitación | Riesgo | Ruta de mitigación |
|------------|------|-----------------|
| 🔓 **Sin autenticación ni autorización** | `GET /users` es accesible por cualquiera que pueda alcanzar el puerto | Añadir `spring-boot-starter-security` una vez que se diseñe un modelo de autenticación |
| 🔑 **Contraseña almacenada y devuelta en texto plano** | El campo `password` se serializa literalmente en la respuesta JSON | Nunca devolver campos de contraseña; introducir un DTO que excluya campos sensibles |
| 🚫 **Sin validación de entrada** | Futuros endpoints de escritura (`POST`/`PUT`) aceptarían datos sin validar | Añadir Bean Validation (`spring-boot-starter-validation`) con `@NotBlank`, `@Email` |
| 🌐 **Sin configuración de CORS** | Cualquier origen podría llamar a la API una vez desplegada | Configurar `CorsRegistry` explícitamente antes de exponer la API a un cliente de navegador |
| 🧯 **Sin límite de tasa ni throttling** | Un único endpoint podría ser llamado a frecuencia ilimitada | Añadir una capa de gateway/filtro si la API se vuelve pública |
| 🗄️ **Sin base de datos, por lo que no hay superficie de SQL injection hoy** | N/A en este punto de control | Una vez que se introduzca JPA/JDBC, usar consultas parametrizadas (los métodos de `JpaRepository` ya lo hacen por defecto) |

---

</details>

## 🚀 Instalación & Ejecución

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Prerrequisitos

```bash
# Java Development Kit 17 o más reciente
java -version        # se espera 17+

# No se requiere instalación local de Gradle — el wrapper está comprometido.
```

### Compilación

```bash
# Compilar y empaquetar la aplicación
./gradlew build
# Salida: build/libs/course-0.0.1-SNAPSHOT.jar

# Compilar solamente, omitiendo las pruebas
./gradlew build -x test

# Limpiar todos los artefactos de build
./gradlew clean
```

### Ejecución

```bash
# Ejecutar directamente vía el Gradle wrapper (Tomcat embebido en el puerto 8080)
./gradlew bootRun

# O ejecutar el jar empaquetado
java -jar build/libs/course-0.0.1-SNAPSHOT.jar

# Probar el único endpoint
curl http://localhost:8080/users
# {"id":1,"name":"Maria","email":"maria@gmail.com","phone":"999999","password":"12345"}
```

### Objetivos de Gradle

| Objetivo | Propósito |
|--------|---------|
| `./gradlew tasks` | Lista todas las tareas disponibles |
| `./gradlew build` | Compila, prueba y empaqueta el jar |
| `./gradlew bootRun` | Ejecuta la aplicación con un servidor embebido |
| `./gradlew test` | Ejecuta la suite de pruebas JUnit 5 |
| `./gradlew clean` | Elimina `build/` |

### Configuración de Compilación

| Configuración | Valor | Declarado en |
|---------|-------|-------------|
| `group` | `com.course` | `build.gradle` |
| `version` | `0.0.1-SNAPSHOT` | `build.gradle` |
| `sourceCompatibility` | `17` | `build.gradle` |
| Plugin de Spring Boot | `3.2.4` | `build.gradle` |
| Plugin de gestión de dependencias | `1.1.4` | `build.gradle` |
| `spring.application.name` | `course` | `application.properties` |
| Nombre del proyecto raíz | `course` | `settings.gradle` |

---

</details>

## 🧪 Pruebas Automatizadas

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Arquitectura de Pruebas

```mermaid
flowchart TB
    subgraph TEST["🧪 src/test/java/com/course/course"]
        T1["CourseApplicationTests.java\n─────────────\n@SpringBootTest\ncontextLoads()\nSin aserciones más allá del arranque de contexto"]
    end
    subgraph RUNNER["⚙️ Ejecución"]
        R1["JUnit 5 (Jupiter)"]
        R2["Spring Test Context Framework"]
    end

    T1 --> R1 --> R2

    style TEST fill:#1e3a5f,color:#fff
    style RUNNER fill:#3a2a1a,color:#fff
```

| Archivo de prueba | Ubicación | Qué verifica |
|-----------|----------|-------------------|
| `CourseApplicationTests.java` | `src/test/java/com/course/course/` | El `ApplicationContext` de Spring completo arranca sin lanzar una excepción — una prueba de humo, no una prueba de comportamiento |

Actualmente **no hay pruebas de controlador** (ej. `MockMvc` contra `GET /users`) ni **pruebas unitarias** para `User.equals()`/`hashCode()`.

### Ejecutando las Pruebas

```bash
# Ejecutar la suite completa de pruebas
./gradlew test

# Reporte HTML
# build/reports/tests/test/index.html
```

### Lista de Verificación de Aceptación Manual

| # | Escenario | Resultado esperado |
|---|----------|-----------------|
| 1 | Ejecutar `./gradlew bootRun` | La aplicación arranca, Tomcat embebido escucha en el puerto 8080 |
| 2 | `curl http://localhost:8080/users` | Devuelve HTTP 200 con el payload JSON fijo de Maria |
| 3 | `curl -i http://localhost:8080/users` (headers) | `Content-Type: application/json` |
| 4 | `curl http://localhost:8080/users/1` | Devuelve HTTP 404 — todavía no existe mapeo de path-variable |
| 5 | `curl -X POST http://localhost:8080/users` | Devuelve HTTP 405 Method Not Allowed — no existe `@PostMapping` |
| 6 | Ejecutar `./gradlew test` | `contextLoads()` pasa, confirmando que no hay errores de wiring de beans |
| 7 | Detener y reiniciar la aplicación | Los datos se reinician en cada ejecución, confirmando que no hay persistencia |

---

</details>

## 📊 Métricas & Monitoreo

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

### Métricas del Código

| Métrica | Valor |
|--------|-------|
| Archivos fuente Java (main) | 3 (`CourseApplication`, `User`, `UserResource`) |
| Archivos fuente Java (test) | 1 (`CourseApplicationTests`) |
| Endpoints REST | 1 (`GET /users`) |
| Clases de dominio | 1 (`User`, POJO simple) |
| Dependencias declaradas | 1 de runtime (`spring-boot-starter-web`) + 1 de prueba (`spring-boot-starter-test`) |
| Archivos de configuración | 1 (`application.properties`, clave única) |
| Clases de capa de persistencia | 0 |

### Señales de Runtime

| Señal | Fuente | Dónde observar |
|--------|--------|------------------|
| Éxito en el arranque | Banner de Spring Boot + línea de log "Started CourseApplication" | Consola / salida de `bootRun` |
| Manejo de peticiones | Logs del `DispatcherServlet` de Spring MVC | Consola, en nivel de log `DEBUG` |
| Falla en la carga del contexto | Excepción de creación de bean al arrancar | Stack trace en consola |

### Comandos de Diagnóstico Útiles

```bash
# Confirmar que la aplicación está escuchando
curl -i http://localhost:8080/users

# Inspeccionar el manifest del jar empaquetado
unzip -p build/libs/course-0.0.1-SNAPSHOT.jar META-INF/MANIFEST.MF

# Listar las dependencias declaradas efectivamente resueltas
./gradlew dependencies --configuration runtimeClasspath
```

### Códigos de Respuesta Estandarizados

| Código | Significado | Cuándo se observa |
|------|---------|----------------|
| `200 OK` | `GET /users` tuvo éxito | Siempre, para el único endpoint implementado |
| `404 Not Found` | La ruta no corresponde a ningún `@RequestMapping` | Cualquier otra ruta, ej. `/users/1` |
| `405 Method Not Allowed` | Verbo no soportado en `/users` | `POST`, `PUT`, `DELETE` en `/users` |
| `500 Internal Server Error` | Excepción no manejada | Ocurriría si la lógica del controlador se extendiera sin manejo de errores |

---

</details>

## ⚠️ Limitaciones Conocidas

<details>
<summary>▶️ <strong>Haga clic para expandir / contraer esta sección</strong></summary>

> [!IMPORTANT]
> Este repositorio captura un taller de Spring Boot 3 en su punto de control más temprano, antes de que se introdujeran JPA, Spring Data o una base de datos, a pesar del nombre "jpa" en el repositorio. La documentación a continuación refleja el código exactamente como existe hoy.

| Categoría | Problema | Estado |
|----------|-------|--------|
| 🗄️ **Sin persistencia** | No existe ninguna `@Entity`, `JpaRepository`, driver de base de datos ni configuración de datasource | ⚠️ Abierto — siguiente paso esperado del curso |
| 🔢 **`findAll()` devuelve un objeto, no una lista** | El nombre del método sugiere una colección, pero el tipo de retorno es `ResponseEntity<User>` | ⚠️ Abierto |
| 🔐 **Contraseña expuesta en la respuesta de la API** | `password` se serializa en JSON como texto plano | ⚠️ Abierto |
| 🚫 **Sin validación de entrada** | Ninguna dependencia ni anotación de Bean Validation en `User` | ⚠️ Abierto |
| 🧪 **Cobertura de pruebas mínima** | Solo existe una prueba de humo de carga de contexto; ninguna prueba de controlador ni unitaria | ⚠️ Abierto |
| 🌐 **Sin CRUD más allá de lectura** | No existe ningún mapeo `POST`/`PUT`/`DELETE` | ⬜ Planificado — hoja de ruta del curso |
| 🔓 **Sin Spring Security** | Ninguna dependencia de autenticación/autorización declarada | ➕ Intencional en esta etapa — aún no cubierto en el taller |
| 📄 **Único registro fijo** | El endpoint siempre devuelve el mismo usuario "Maria", independientemente de la entrada | ➕ Intencional — este es el punto de control pre-persistencia |
| 📚 **El README anterior describía un estado más avanzado (JPA)** | La documentación anterior describía entidades/repositorios no presentes en este commit | ✅ Corregido — este README ahora refleja solo el código que existe |

> [!TIP]
> El siguiente paso de mayor valor para este punto de control del taller es añadir `spring-boot-starter-data-jpa` más una dependencia H2 embebida (o Postgres), anotar `User` con `@Entity`/`@Id`/`@GeneratedValue`, y reemplazar el cuerpo codificado de `findAll()` por una llamada `UserRepository.findAll()`, exactamente la progresión hacia la que este curso está avanzando.

</details>

---

<div align="center">

---

### 🌱 workshop-springboot3-jpa

*Un endpoint, un POJO, y el camino hacia JPA aún por delante*

[![Spring Boot](https://img.shields.io/badge/Hecho%20con-Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Escrito%20en-Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Gradle](https://img.shields.io/badge/Compilado%20con-Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)](https://gradle.org/)
[![Checkpoint](https://img.shields.io/badge/Etapa-Pre--Persistencia-FCC624?style=flat-square)]()

<br/>

```
"Todo repositorio comienza con un registro codificado —
 la base de datos llega después, la intención llega primero."
```

</div>
