<div align="center">

**🌐 Choose Language / Selecione o Idioma / Elija el Idioma**

[![🇺🇸 English](https://img.shields.io/badge/🇺🇸%20English-README.md-005CA5?style=for-the-badge)](README.md)&nbsp;&nbsp;&nbsp;[![🇧🇷 Português](https://img.shields.io/badge/🇧🇷%20Português-Atual-009C3B?style=for-the-badge)](README_PT.md)&nbsp;&nbsp;&nbsp;[![🇪🇸 Español](https://img.shields.io/badge/🇪🇸%20Español-README__ES.md-C60B1E?style=for-the-badge)](README_ES.md)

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
       Workshop de API REST Spring Boot 3 — Checkpoint Fundacional
```

---

[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Gradle](https://img.shields.io/badge/Gradle-Groovy%20DSL-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org/)
[![REST](https://img.shields.io/badge/API-REST-FF6B35?style=for-the-badge)]()
[![JUnit](https://img.shields.io/badge/JUnit-5-25A162?style=for-the-badge&logo=junit5&logoColor=white)](https://junit.org/junit5/)
[![Status](https://img.shields.io/badge/Status-Checkpoint%20Inicial-FCC624?style=for-the-badge)]()

<br/>

> **Um projeto de workshop de API REST com Spring Boot 3, capturado em seu checkpoint inicial**
> um único recurso `User` em memória, antes de JPA, banco de dados ou qualquer tipo de persistência ser introduzido.

<br/>

![Java Files](https://img.shields.io/badge/Arquivos%20Java-4-ED8B00?flat-square)
![Endpoints](https://img.shields.io/badge/Endpoints%20REST-1-6DB33F?style=flat-square)
![Entities](https://img.shields.io/badge/Entidades-1%20(POJO)-FF6B35?style=flat-square)
![Persistence](https://img.shields.io/badge/Persistência-Ainda%20Não-B71C1C?style=flat-square)
![Gradle](https://img.shields.io/badge/Build-Gradle%20Wrapper-02303A?style=flat-square)

</div>

---

## 📑 Índice

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

<table>
<tr>
<td valign="top" width="50%">

**🏗️ Sistema**
- [Visão Geral](#-visão-geral)
- [Arquitetura do Sistema](#-arquitetura-do-sistema)
- [Stack Tecnológica](#-stack-tecnológica)
- [Padrões de Projeto Aplicados](#-padrões-de-projeto-aplicados)
- [Estrutura do Projeto](#-estrutura-do-projeto)

**📦 Módulos**
- [CourseApplication — Bootstrap](#-courseapplication--bootstrap)
- [User — POJO de Domínio](#-user--pojo-de-domínio)
- [UserResource — Controlador REST](#-userresource--controlador-rest)
- [Configuração da Aplicação](#-configuração-da-aplicação)

</td>
<td valign="top" width="50%">

**💼 Negócio**
- [Regras de Negócio](#-regras-de-negócio)
- [Requisitos Funcionais](#-requisitos-funcionais)
- [Requisitos Não Funcionais](#-requisitos-não-funcionais)

**📐 Design**
- [Modelo de Dados](#-modelo-de-dados)
- [Fluxos do Sistema](#-fluxos-do-sistema)

**🔐 Segurança & Operações**
- [Segurança](#-segurança)
- [Instalação & Execução](#-instalação--execução)
- [Testes Automatizados](#-testes-automatizados)
- [Métricas & Monitoramento](#-métricas--monitoramento)
- [Limitações Conhecidas](#-limitações-conhecidas)

</td>
</tr>
</table>

---

</details>

## 🌟 Visão Geral

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

**workshop-springboot3-jpa** é o módulo Gradle de um curso de treinamento em Spring Boot 3. Apesar do nome do repositório, o checkpoint capturado neste diretório de trabalho é o primeiríssimo: um único `@RestController`, um POJO `User` simples, e nenhum JPA, Spring Data, driver de banco de dados ou anotação `@Entity` em nenhum lugar do código-fonte. As dependências `spring-boot-starter-data-jpa` e qualquer driver JDBC/H2 que um checkpoint posterior deste curso normalmente adicionaria **não estão presentes** em `build.gradle`.

O que existe hoje é uma aplicação Spring Boot 3 mínima e executável, que inicia um servidor Tomcat embarcado e expõe um único endpoint `GET /users` fixo, retornando um único objeto `User` em memória construído diretamente no controlador. Este é o estágio de scaffolding do workshop, o estágio anterior à introdução de `@Entity`, `JpaRepository` e um banco de dados relacional pelo instrutor, motivo pelo qual este README documenta o projeto honestamente como um **checkpoint pré-persistência**, em vez de inventar comportamento JPA que não está no código.

### 🎯 Objetivos do Sistema

| Objetivo | Descrição |
|-----------|-------------|
| 🚀 **Aplicação Inicializável** | Iniciar uma aplicação Spring Boot 3 via `CourseApplication.main` |
| 🌐 **Exposição REST** | Expor um endpoint HTTP em `/users` retornando JSON |
| 🧍 **Modelagem de Domínio** | Representar um usuário com campos `id`, `name`, `email`, `phone`, `password` |
| 🧪 **Scaffolding de Testes** | Fornecer um teste de fumaça de carregamento do contexto Spring |
| 🧱 **Reprodutibilidade de Build** | Compilar e executar de forma consistente via Gradle Wrapper |
| 📚 **Fundação do Curso** | Servir como o commit inicial sobre o qual JPA, Spring Data e banco de dados serão adicionados em etapas posteriores do curso |

---

</details>

## 🏗️ Arquitetura do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Diagrama de Módulos

```mermaid
flowchart TB
    subgraph BOOT["🚀  BOOTSTRAP"]
        MAIN["CourseApplication.java\n─────────────────────\n@SpringBootApplication\nmain(String[] args)\nSpringApplication.run"]
    end

    subgraph WEB["🌐  CAMADA WEB"]
        CTRL["UserResource.java\n─────────────────────\n@RestController\n@RequestMapping /users\nfindAll() : ResponseEntity<User>"]
    end

    subgraph DOMAIN["🧍  CAMADA DE DOMÍNIO"]
        ENTITY["User.java\n─────────────────────\nid, name, email\nphone, password\nSerializable · equals/hashCode(id)"]
    end

    subgraph CONFIG["⚙️  CONFIGURAÇÃO"]
        PROPS["application.properties\n─────────────────────\nspring.application.name=course"]
        BUILD["build.gradle\n─────────────────────\nspring-boot-starter-web\ntestImplementation: starter-test"]
    end

    subgraph ABSENT["🚫  AINDA NÃO PRESENTE"]
        direction LR
        JPA["JPA / Spring Data\n─────────────────────\nSem @Entity\nSem JpaRepository"]
        DB[("Banco de Dados\n─────────────────────\nSem H2 / Postgres\nSem config. de datasource")]
    end

    MAIN --> CTRL
    CTRL -->|"instancia inline"| ENTITY
    MAIN -.->|"lê"| PROPS
    BUILD -.->|"declara dependências para"| MAIN
    CTRL -.->|"dependeria de, quando introduzido"| JPA
    JPA -.->|"persistiria em"| DB

    style BOOT fill:#1e3a5f,color:#fff,stroke:#4a90d9
    style WEB fill:#1a3a1a,color:#fff,stroke:#4caf50
    style DOMAIN fill:#3a1a1a,color:#fff,stroke:#e57373
    style CONFIG fill:#3a2a1a,color:#fff,stroke:#ffb74d
    style ABSENT fill:#2a1a3a,color:#fff,stroke:#ce93d8
```

### Camadas de Arquitetura

```mermaid
flowchart LR
    subgraph L1["🌐 Web"]
        A1["UserResource\n@RestController"]
    end
    subgraph L2["🧍 Domínio"]
        B1["User POJO\ncampos simples"]
    end
    subgraph L3["⚙️ Configuração"]
        C1["application.properties\nbuild.gradle"]
    end
    subgraph L4["🚫 Persistência"]
        D1["Não implementada\nneste checkpoint"]
    end

    L1 --> L2
    L2 -.-> L4
    C1 --> L1

    style L1 fill:#1565C0,color:#fff
    style L2 fill:#2E7D32,color:#fff
    style L3 fill:#6A1B9A,color:#fff
    style L4 fill:#BF360C,color:#fff
```

A camada de controlador fala diretamente com um POJO de domínio, sem repositório, sem camada de serviço e sem camada de persistência no meio, já que nenhuma dessas camadas foi introduzida ainda neste checkpoint.

---

</details>

## 🛠️ Stack Tecnológica

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

<table>
<thead>
<tr>
<th>Camada</th>
<th>Tecnologia</th>
<th>Versão</th>
<th>Propósito</th>
</tr>
</thead>
<tbody>
<tr>
<td rowspan="1"><strong>🧠 Linguagem</strong></td>
<td>Java</td>
<td>17</td>
<td><code>sourceCompatibility = '17'</code> em <code>build.gradle</code></td>
</tr>
<tr>
<td rowspan="2"><strong>🌱 Framework</strong></td>
<td>Spring Boot</td>
<td>3.2.4</td>
<td>Plugin Gradle <code>org.springframework.boot</code></td>
</tr>
<tr>
<td>Spring Dependency Management</td>
<td>1.1.4</td>
<td>Plugin <code>io.spring.dependency-management</code> — alinhamento de versões via BOM</td>
</tr>
<tr>
<td rowspan="1"><strong>🌐 Web</strong></td>
<td>spring-boot-starter-web</td>
<td>gerenciado pelo BOM do Boot</td>
<td>Tomcat embarcado, Spring MVC, serialização JSON via Jackson</td>
</tr>
<tr>
<td rowspan="1"><strong>🧪 Testes</strong></td>
<td>spring-boot-starter-test</td>
<td>gerenciado pelo BOM do Boot</td>
<td>JUnit 5, teste de fumaça `@SpringBootTest`</td>
</tr>
<tr>
<td rowspan="2"><strong>🔧 Build</strong></td>
<td>Gradle</td>
<td>Groovy DSL (fixado via wrapper)</td>
<td><code>build.gradle</code>, <code>settings.gradle</code></td>
</tr>
<tr>
<td>Gradle Wrapper</td>
<td>JAR + properties incluídos</td>
<td><code>gradlew</code> / <code>gradlew.bat</code> — builds reprodutíveis sem instalação local do Gradle</td>
</tr>
<tr>
<td rowspan="1"><strong>🚫 Ausente</strong></td>
<td>JPA / Hibernate / H2 / qualquer driver JDBC</td>
<td>—</td>
<td>Nenhuma dessas dependências está declarada em <code>build.gradle</code> neste checkpoint</td>
</tr>
</tbody>
</table>

---

</details>

## 🎨 Padrões de Projeto Aplicados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

| Padrão | Onde | Justificativa |
|---------|-------|-----------|
| 🧩 **Bootstrap por Convenção** | `@SpringBootApplication` em `CourseApplication` | Uma única anotação conecta component scan, auto-configuração e carregamento de properties |
| 🌐 **Controlador/Recurso REST** | `@RestController` + `@RequestMapping("/users")` em `UserResource` | Mapeamento padrão do Spring MVC de um caminho HTTP para um método Java |
| 📦 **DTO-como-Domínio (transitório)** | `User` funciona tanto como payload de transporte quanto como (futura) entidade de persistência | Típico do primeiro checkpoint de um workshop, antes de uma separação DTO/entidade ser introduzida |
| 🪪 **Igualdade Baseada em Identidade** | `User.equals()` / `hashCode()` comparam apenas `id` via `Objects.hash(id)` | Antecipa a semântica de entidade JPA, onde a identidade deve se basear na chave primária |
| 📨 **Envolvimento com ResponseEntity** | `ResponseEntity.ok().body(u)` em `findAll()` | Controle explícito do código de status HTTP junto com o corpo JSON |
| 🔌 **Padrão Wrapper** | `gradlew` / `gradlew.bat` | Fixa a versão exata do Gradle para que todo colaborador compile de forma idêntica |

---

</details>

## 📁 Estrutura do Projeto

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

```
workshop-springboot3-jpa/
│
├── 📄 build.gradle                       # Plugins, dependências (apenas web + test), alvo Java 17
├── 📄 settings.gradle                    # rootProject.name = 'course'
├── 📄 gradlew / gradlew.bat              # Launchers do Gradle wrapper
├── 📄 .gitignore                         # Regras padrão de ignore para Gradle/IDE
│
├── 📂 gradle/
│   └── 📂 wrapper/
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties     # Distribuição Gradle fixada
│
├── 📂 src/
│   ├── 📂 main/
│   │   ├── 📂 java/com/course/course/
│   │   │   ├── 📄 CourseApplication.java       # Ponto de entrada @SpringBootApplication
│   │   │   ├── 📂 entities/
│   │   │   │   └── 📄 User.java                # POJO simples: id, name, email, phone, password
│   │   │   └── 📂 resources/
│   │   │       └── 📄 UserResource.java        # @RestController — GET /users
│   │   │
│   │   └── 📂 resources/
│   │       └── 📄 application.properties       # spring.application.name=course
│   │
│   └── 📂 test/java/com/course/course/
│       └── 📄 CourseApplicationTests.java      # Teste de fumaça @SpringBootTest de carregamento de contexto
│
├── 📄 README.md                          # 🇺🇸 English (primary)
├── 📄 README_PT.md                       # 🇧🇷 Português
└── 📄 README_ES.md                       # 🇪🇸 Español
```

> [!NOTE]
> Ainda não há pacotes `repositories/`, `services/`, `dto/`, nem `application-test.properties`, e nenhum `src/main/resources/data.sql`, porque a persistência ainda não foi introduzida neste checkpoint.

---

</details>

## 📦 Módulos do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### 🚀 CourseApplication — Bootstrap

O único ponto de entrada da aplicação.

| Responsabilidade | Implementação |
|----------------|-----------------|
| Bootstrap da aplicação | `@SpringBootApplication` dispara component scan + auto-configuração |
| Ponto de entrada do processo | `public static void main(String[] args)` |
| Inicialização em runtime | `SpringApplication.run(CourseApplication.class, args)` |

---

### 🧍 User — POJO de Domínio

`com.course.course.entities.User` é uma classe Java simples, agnóstica de framework, **não** anotada com `@Entity`, `@Table` ou qualquer anotação JPA/Jakarta Persistence.

| Campo | Tipo | Notas |
|-------|------|-------|
| `id` | `Long` | Definido manualmente pelo chamador; nenhuma estratégia de geração existe ainda |
| `name` | `String` | Nome completo |
| `email` | `String` | Não validado, sem anotação `@Email` |
| `phone` | `String` | Texto livre, sem restrição de formato |
| `password` | `String` | Armazenado e retornado como texto puro; ver [Segurança](#-segurança) |

| Contrato | Implementação |
|----------|-----------------|
| `Serializable` | Implementa a interface marcadora com `serialVersionUID = 1L` |
| Construtor sem argumentos | Necessário para frameworks que instanciam via reflexão |
| Construtor com todos os argumentos | `User(Long, String, String, String, String)` |
| Getters/Setters | Acessores JavaBean padrão para cada campo |
| `equals()` / `hashCode()` | Identidade baseada apenas em `id`, via `Objects.hash(id)` / `Objects.equals(id, other.id)` |

---

### 🌐 UserResource — Controlador REST

`com.course.course.resources.UserResource` é a única classe voltada para HTTP do projeto.

| Elemento | Valor |
|---------|-------|
| Anotação de classe | `@RestController` |
| Caminho base | `@RequestMapping(value = "/users")` |
| Método | `findAll()` |
| Verbo HTTP | `@GetMapping` (sem sufixo de caminho → responde a `GET /users`) |
| Tipo de retorno | `ResponseEntity<User>` |
| Comportamento | Constrói `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` inline e a retorna envolvida em `ResponseEntity.ok()` |

> [!NOTE]
> O nome do método `findAll` sugere uma coleção, mas a implementação atual retorna um único objeto `User`, não uma `List<User>`. Essa discrepância deve ser resolvida quando uma implementação baseada em repositório for introduzida.

---

### ⚙️ Configuração da Aplicação

| Arquivo | Conteúdo | Propósito |
|------|---------|---------|
| `application.properties` | `spring.application.name=course` | Nomeia o contexto da aplicação Spring; sem datasource, sem override de porta, sem profile |
| `build.gradle` | `implementation 'org.springframework.boot:spring-boot-starter-web'` | Única dependência necessária para rodar o endpoint REST deste checkpoint |
| `settings.gradle` | `rootProject.name = 'course'` | Nomeia o projeto raiz do Gradle |

---

</details>

## 💼 Regras de Negócio

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### 🧍 Regras de Identidade do Usuário

| # | Regra | Aplicação |
|---|------|-------------|
| RN-01 | Um `User` é identificado unicamente pelo seu campo `id` | `equals()`/`hashCode()` usam apenas `id`, ignorando name/email/phone/password |
| RN-02 | Duas instâncias de `User` com o mesmo `id` (incluindo ambos `null`) são consideradas iguais | Semântica de `Objects.equals(id, other.id)` |
| RN-03 | Um `User` pode ser construído com todos os campos não definidos via construtor sem argumentos | `public User() {}` |

### 🌐 Regras de Resposta da API

| # | Regra | Aplicação |
|---|------|-------------|
| RN-04 | `GET /users` sempre retorna HTTP 200 com um corpo | `ResponseEntity.ok().body(u)`, nenhuma ramificação condicional existe |
| RN-05 | O usuário retornado é atualmente um registro fixo e hardcoded | Literal `new User(1L, "Maria", "maria@gmail.com", "999999", "12345")` em `findAll()` |
| RN-06 | O corpo da resposta é serializado automaticamente para JSON | Conversor de mensagens Jackson padrão de `spring-boot-starter-web` |

---

</details>

## ✅ Requisitos Funcionais

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

| ID | Requisito | Prioridade | Status |
|----|-------------|----------|--------|
| **RF-01** | O sistema deve iniciar uma aplicação Spring Boot via `CourseApplication.main` | 🔴 Alta | ✅ Implementado |
| **RF-02** | O sistema deve expor um endpoint HTTP `GET /users` | 🔴 Alta | ✅ Implementado |
| **RF-03** | O endpoint deve retornar um objeto `User` serializado em JSON | 🔴 Alta | ✅ Implementado |
| **RF-04** | O endpoint deve responder com HTTP 200 em caso de sucesso | 🟡 Média | ✅ Implementado |
| **RF-05** | O tipo de domínio `User` deve expor `id`, `name`, `email`, `phone`, `password` | 🔴 Alta | ✅ Implementado |
| **RF-06** | Instâncias de `User` devem suportar comparação de valor via `equals`/`hashCode` em `id` | 🟡 Média | ✅ Implementado |
| **RF-07** | A aplicação deve carregar seu contexto Spring com sucesso na inicialização | 🔴 Alta | ✅ Implementado |
| **RF-08** | O endpoint deve retornar uma coleção de usuários, não um único registro fixo | 🔴 Alta | ⬜ Planejado |
| **RF-09** | O sistema deve persistir registros `User` em um banco de dados relacional | 🔴 Alta | ⬜ Planejado |
| **RF-10** | O sistema deve expor entidades JPA anotadas com `@Entity` | 🔴 Alta | ⬜ Planejado |
| **RF-11** | O sistema deve fornecer um `JpaRepository`/`CrudRepository` para `User` | 🔴 Alta | ⬜ Planejado |
| **RF-12** | O sistema deve suportar `GET /users/{id}` para um único registro | 🟡 Média | ⬜ Planejado |
| **RF-13** | O sistema deve suportar `POST /users` para criar um registro | 🟡 Média | ⬜ Planejado |
| **RF-14** | O sistema deve suportar `PUT /users/{id}` para atualizar um registro | 🟡 Média | ⬜ Planejado |
| **RF-15** | O sistema deve suportar `DELETE /users/{id}` para remover um registro | 🟡 Média | ⬜ Planejado |
| **RF-16** | O sistema deve validar dados de usuário recebidos (ex.: formato de e-mail) | 🟡 Média | ⬜ Planejado |
| **RF-17** | O sistema deve popular dados iniciais via `data.sql`/`import.sql` na inicialização | 🟢 Baixa | ⬜ Planejado |
| **RF-18** | O sistema deve externalizar porta do servidor e datasource via profiles | 🟢 Baixa | ⬜ Planejado |

---

</details>

## ⚡ Requisitos Não Funcionais

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

| ID | Categoria | Requisito | Alvo |
|----|----------|-------------|--------|
| **RNF-01** | ⚡ Performance | Tempo de inicialização da aplicação em hardware de desenvolvedor | Tipicamente alguns segundos para este classpath mínimo |
| **RNF-02** | 📦 Footprint | Contagem de classes compiladas | 4 arquivos-fonte Java, sem boilerplate gerado |
| **RNF-03** | 🧱 Manutenibilidade | Classes de responsabilidade única (bootstrap / domínio / web) | Pacote dividido em `entities` e `resources` |
| **RNF-04** | 🔧 Reprodutibilidade de Build | Builds idênticos entre máquinas | Gradle Wrapper fixa a versão exata do Gradle |
| **RNF-05** | 🧪 Testabilidade | O contexto da aplicação deve carregar sem erro | `CourseApplicationTests.contextLoads()` |
| **RNF-06** | 📐 Portabilidade | Nenhum caminho específico de SO ou dependência nativa | Projeto Gradle/JVM puro |
| **RNF-07** | 🌍 Internacionalização | Nenhuma lógica específica de localidade presente | Não aplicável neste checkpoint |
| **RNF-08** | 🔐 Privacidade | Nenhum segredo commitado no repositório | `.gitignore` exclui artefatos de IDE/build; nenhum `.env` necessário hoje |
| **RNF-09** | 📖 Documentação | Todo endpoint implementado é documentado neste README | `GET /users` totalmente descrito em [Módulos do Sistema](#-userresource--controlador-rest) |
| **RNF-10** | 🧩 Extensibilidade | Pontos de inserção claros para futuras camadas JPA/repositório | Camadas de domínio e web já separadas por pacote |

---

</details>

## 🗄️ Modelo de Dados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

Não há banco de dados nem mapeamento JPA neste checkpoint. O "modelo de dados" aqui é a **forma em memória** do POJO `User` e do único registro hardcoded que o controlador retorna atualmente.

### Diagrama Entidade-Relacionamento

```mermaid
erDiagram
    USER {
        Long id "atribuído manualmente, ex. 1L"
        string name "ex. Maria"
        string email "ex. maria@gmail.com, sem validação"
        string phone "ex. 999999, texto livre"
        string password "texto puro, sem hashing"
    }
    HTTP_RESPONSE ||--|| USER : "envolve exatamente uma instância de"
    HTTP_RESPONSE {
        int status "200 OK, fixo via ResponseEntity.ok()"
        string contentType "application/json"
    }
```

> [!NOTE]
> Este diagrama intencionalmente mostra uma única entidade `USER`, sem relacionamentos, sem tabela e sem contexto de persistência, porque nenhum deles existe ainda. Um checkpoint futuro deste workshop adicionaria `@Entity`, `@Id`, `@GeneratedValue` e provavelmente um conjunto de tabelas `Order`/`OrderItem`, consistente com o material típico de curso "Spring Boot 3 + JPA" — mas esse código não está presente neste repositório hoje.

### Especificação do Registro em Memória

| Campo | Tipo Java | Restrição atual |
|-------|-----------|---------------------|
| `id` | `Long` | Nenhuma aplicada; fornecido pelo chamador |
| `name` | `String` | Nenhuma aplicada |
| `email` | `String` | Nenhuma aplicada (sem `@Email`, sem checagem de unicidade) |
| `phone` | `String` | Nenhuma aplicada |
| `password` | `String` | Nenhuma aplicada; armazenado e serializado como texto puro |

---

</details>

## 🔄 Fluxos do Sistema

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Fluxo de Inicialização da Aplicação

```mermaid
flowchart TD
    START([java -jar / gradlew bootRun]) --> MAIN[CourseApplication.main]
    MAIN --> CTX[SpringApplication.run]
    CTX --> SCAN[Component scan: com.course.course.*]
    SCAN --> AUTO[Auto-configura Tomcat embarcado + Jackson]
    AUTO --> READY([Aplicação pronta na porta padrão 8080])

    style START fill:#1565C0,color:#fff
    style READY fill:#2E7D32,color:#fff
```

### Fluxo da Requisição GET /users

```mermaid
sequenceDiagram
    autonumber
    participant C as 👤 Cliente HTTP
    participant T as 🌐 Tomcat Embarcado
    participant R as 🎯 UserResource
    participant U as 🧍 User (POJO)

    C->>T: GET /users
    T->>R: despacha para findAll()
    R->>U: new User(1L, "Maria", "maria@gmail.com", "999999", "12345")
    U-->>R: instância construída
    R->>R: ResponseEntity.ok().body(u)
    R-->>T: 200 OK + corpo JSON
    T-->>C: HTTP/1.1 200 OK\n{"id":1,"name":"Maria",...}
```

### Fluxo de Execução de Testes

```mermaid
stateDiagram-v2
    [*] --> ContextLoading: gradlew test
    ContextLoading --> ContextLoaded: @SpringBootTest inicializa ApplicationContext
    ContextLoaded --> TestPassed: contextLoads() retorna sem exceção
    ContextLoaded --> TestFailed: erro de wiring de bean ou configuração
    TestPassed --> [*]
    TestFailed --> [*]
```

---

</details>

## 🔐 Segurança

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Controles Implementados

| Controle | Implementação | Efeito |
|---------|---------------|--------|
| 🔒 **Nenhum segredo no código-fonte** | Nenhuma chave de API, credencial de BD ou token em `application.properties` ou em qualquer lugar | Nada sensível a vazar deste checkpoint |
| 🧾 **`.gitignore` presente** | Exclui saída de build e metadados de IDE | Mantém artefatos gerados fora do versionamento |
| 📦 **Superfície mínima de dependências** | Apenas `spring-boot-starter-web` e `spring-boot-starter-test` | Superfície de ataque pequena nesta etapa |

### Limitações de Segurança Conhecidas

> [!WARNING]
> Este checkpoint não possui dependência do Spring Security, nem autenticação, nem hashing de senha. Nunca deve ser exposto em rede pública como está.

| Limitação | Risco | Caminho de mitigação |
|------------|------|-----------------|
| 🔓 **Sem autenticação ou autorização** | `GET /users` é acessível por qualquer um que alcance a porta | Adicionar `spring-boot-starter-security` uma vez que um modelo de autenticação seja projetado |
| 🔑 **Senha armazenada e retornada em texto puro** | O campo `password` é serializado literalmente na resposta JSON | Nunca retornar campos de senha; introduzir um DTO que exclua campos sensíveis |
| 🚫 **Sem validação de entrada** | Futuros endpoints de escrita (`POST`/`PUT`) aceitariam dados não validados | Adicionar Bean Validation (`spring-boot-starter-validation`) com `@NotBlank`, `@Email` |
| 🌐 **Sem configuração de CORS** | Qualquer origem poderia chamar a API uma vez implantada | Configurar `CorsRegistry` explicitamente antes de expor a API a um cliente de navegador |
| 🧯 **Sem limitação de taxa ou throttling** | Um único endpoint poderia ser chamado em frequência ilimitada | Adicionar uma camada de gateway/filtro se a API se tornar pública |
| 🗄️ **Sem banco de dados, logo sem superfície de SQL injection hoje** | N/A neste checkpoint | Uma vez que JPA/JDBC seja introduzido, usar consultas parametrizadas (métodos de `JpaRepository` já fazem isso por padrão) |

---

</details>

## 🚀 Instalação & Execução

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Pré-requisitos

```bash
# Java Development Kit 17 ou mais recente
java -version        # espera-se 17+

# Nenhuma instalação local do Gradle é necessária — o wrapper está commitado.
```

### Build

```bash
# Compilar e empacotar a aplicação
./gradlew build
# Saída: build/libs/course-0.0.1-SNAPSHOT.jar

# Compilar apenas, pulando os testes
./gradlew build -x test

# Limpar todos os artefatos de build
./gradlew clean
```

### Execução

```bash
# Executar diretamente via Gradle wrapper (Tomcat embarcado na porta 8080)
./gradlew bootRun

# Ou executar o jar empacotado
java -jar build/libs/course-0.0.1-SNAPSHOT.jar

# Exercitar o único endpoint
curl http://localhost:8080/users
# {"id":1,"name":"Maria","email":"maria@gmail.com","phone":"999999","password":"12345"}
```

### Alvos Gradle

| Alvo | Propósito |
|--------|---------|
| `./gradlew tasks` | Lista todas as tarefas disponíveis |
| `./gradlew build` | Compila, testa e empacota o jar |
| `./gradlew bootRun` | Executa a aplicação com um servidor embarcado |
| `./gradlew test` | Executa a suíte de testes JUnit 5 |
| `./gradlew clean` | Apaga `build/` |

### Configuração de Build

| Configuração | Valor | Declarado em |
|---------|-------|-------------|
| `group` | `com.course` | `build.gradle` |
| `version` | `0.0.1-SNAPSHOT` | `build.gradle` |
| `sourceCompatibility` | `17` | `build.gradle` |
| Plugin Spring Boot | `3.2.4` | `build.gradle` |
| Plugin de gerenciamento de dependências | `1.1.4` | `build.gradle` |
| `spring.application.name` | `course` | `application.properties` |
| Nome do projeto raiz | `course` | `settings.gradle` |

---

</details>

## 🧪 Testes Automatizados

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Arquitetura de Testes

```mermaid
flowchart TB
    subgraph TEST["🧪 src/test/java/com/course/course"]
        T1["CourseApplicationTests.java\n─────────────\n@SpringBootTest\ncontextLoads()\nSem asserções além do bootstrap de contexto"]
    end
    subgraph RUNNER["⚙️ Execução"]
        R1["JUnit 5 (Jupiter)"]
        R2["Spring Test Context Framework"]
    end

    T1 --> R1 --> R2

    style TEST fill:#1e3a5f,color:#fff
    style RUNNER fill:#3a2a1a,color:#fff
```

| Arquivo de teste | Localização | O que verifica |
|-----------|----------|-------------------|
| `CourseApplicationTests.java` | `src/test/java/com/course/course/` | O `ApplicationContext` Spring completo inicializa sem lançar exceção — um teste de fumaça, não um teste de comportamento |

Atualmente **não há testes de controlador** (ex.: `MockMvc` contra `GET /users`) e **não há testes unitários** para `User.equals()`/`hashCode()`.

### Executando os Testes

```bash
# Executar a suíte completa de testes
./gradlew test

# Relatório HTML
# build/reports/tests/test/index.html
```

### Checklist de Aceitação Manual

| # | Cenário | Resultado esperado |
|---|----------|-----------------|
| 1 | Executar `./gradlew bootRun` | Aplicação inicia, Tomcat embarcado escuta na porta 8080 |
| 2 | `curl http://localhost:8080/users` | Retorna HTTP 200 com o payload JSON fixo da Maria |
| 3 | `curl -i http://localhost:8080/users` (headers) | `Content-Type: application/json` |
| 4 | `curl http://localhost:8080/users/1` | Retorna HTTP 404 — nenhum mapeamento de path-variable existe ainda |
| 5 | `curl -X POST http://localhost:8080/users` | Retorna HTTP 405 Method Not Allowed — nenhum `@PostMapping` existe |
| 6 | Executar `./gradlew test` | `contextLoads()` passa, confirmando ausência de erros de wiring de bean |
| 7 | Parar e reiniciar a aplicação | Os dados são reiniciados a cada execução, confirmando que não há persistência |

---

</details>

## 📊 Métricas & Monitoramento

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

### Métricas de Código

| Métrica | Valor |
|--------|-------|
| Arquivos-fonte Java (main) | 3 (`CourseApplication`, `User`, `UserResource`) |
| Arquivos-fonte Java (test) | 1 (`CourseApplicationTests`) |
| Endpoints REST | 1 (`GET /users`) |
| Classes de domínio | 1 (`User`, POJO simples) |
| Dependências declaradas | 1 de runtime (`spring-boot-starter-web`) + 1 de teste (`spring-boot-starter-test`) |
| Arquivos de configuração | 1 (`application.properties`, chave única) |
| Classes de camada de persistência | 0 |

### Sinais de Runtime

| Sinal | Fonte | Onde observar |
|--------|--------|------------------|
| Sucesso na inicialização | Banner do Spring Boot + linha de log "Started CourseApplication" | Console / saída do `bootRun` |
| Tratamento de requisições | Logs do `DispatcherServlet` do Spring MVC | Console, em nível de log `DEBUG` |
| Falha no carregamento do contexto | Exceção de criação de bean na inicialização | Stack trace no console |

### Comandos de Diagnóstico Úteis

```bash
# Confirmar que a aplicação está escutando
curl -i http://localhost:8080/users

# Inspecionar o manifest do jar empacotado
unzip -p build/libs/course-0.0.1-SNAPSHOT.jar META-INF/MANIFEST.MF

# Listar dependências declaradas efetivamente resolvidas
./gradlew dependencies --configuration runtimeClasspath
```

### Códigos de Resposta Padronizados

| Código | Significado | Quando observado |
|------|---------|----------------|
| `200 OK` | `GET /users` teve sucesso | Sempre, para o único endpoint implementado |
| `404 Not Found` | O caminho não corresponde a nenhum `@RequestMapping` | Qualquer outro caminho, ex. `/users/1` |
| `405 Method Not Allowed` | Verbo não suportado em `/users` | `POST`, `PUT`, `DELETE` em `/users` |
| `500 Internal Server Error` | Exceção não tratada | Ocorreria se a lógica do controlador fosse estendida sem tratamento de erro |

---

</details>

## ⚠️ Limitações Conhecidas

<details>
<summary>▶️ <strong>Clique para expandir / recolher esta seção</strong></summary>

> [!IMPORTANT]
> Este repositório captura um workshop de Spring Boot 3 em seu checkpoint mais inicial, antes de JPA, Spring Data ou banco de dados serem introduzidos, apesar do nome "jpa" no repositório. A documentação abaixo reflete o código exatamente como ele existe hoje.

| Categoria | Problema | Status |
|----------|-------|--------|
| 🗄️ **Sem persistência** | Nenhuma `@Entity`, `JpaRepository`, driver de banco de dados ou configuração de datasource existe | ⚠️ Aberto — próximo passo esperado do curso |
| 🔢 **`findAll()` retorna um objeto, não uma lista** | O nome do método sugere uma coleção, mas o tipo de retorno é `ResponseEntity<User>` | ⚠️ Aberto |
| 🔐 **Senha exposta na resposta da API** | `password` é serializado em JSON como texto puro | ⚠️ Aberto |
| 🚫 **Sem validação de entrada** | Nenhuma dependência ou anotação de Bean Validation em `User` | ⚠️ Aberto |
| 🧪 **Cobertura de testes mínima** | Apenas um teste de fumaça de carregamento de contexto existe; nenhum teste de controlador ou unitário | ⚠️ Aberto |
| 🌐 **Sem CRUD além de leitura** | Nenhum mapeamento `POST`/`PUT`/`DELETE` existe | ⬜ Planejado — roteiro do curso |
| 🔓 **Sem Spring Security** | Nenhuma dependência de autenticação/autorização declarada | ➕ Intencional nesta etapa — ainda não coberto no workshop |
| 📄 **Único registro fixo** | O endpoint sempre retorna o mesmo usuário "Maria", independentemente da entrada | ➕ Intencional — este é o checkpoint pré-persistência |
| 📚 **README anterior descrevia um estado mais avançado (JPA)** | Documentação anterior descrevia entidades/repositórios não presentes neste commit | ✅ Corrigido — este README agora reflete apenas o código que existe |

> [!TIP]
> O próximo passo de maior valor para este checkpoint do workshop é adicionar `spring-boot-starter-data-jpa` mais uma dependência H2 embarcado (ou Postgres), anotar `User` com `@Entity`/`@Id`/`@GeneratedValue`, e substituir o corpo hardcoded de `findAll()` por uma chamada `UserRepository.findAll()`, exatamente a progressão para a qual este curso está caminhando.

</details>

---

<div align="center">

---

### 🌱 workshop-springboot3-jpa

*Um endpoint, um POJO, e o caminho até o JPA ainda pela frente*

[![Spring Boot](https://img.shields.io/badge/Feito%20com-Spring%20Boot%203-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Escrito%20em-Java%2017-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org/)
[![Gradle](https://img.shields.io/badge/Compilado%20com-Gradle-02303A?style=flat-square&logo=gradle&logoColor=white)](https://gradle.org/)
[![Checkpoint](https://img.shields.io/badge/Estágio-Pré--Persistência-FCC624?style=flat-square)]()

<br/>

```
"Todo repositório começa com um registro hardcoded —
 o banco de dados vem depois, a intenção vem primeiro."
```

</div>
