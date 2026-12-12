# spring-boot

A guide to **Spring Boot**: what it is, how it works internally (starters, auto-configuration, embedded servers), how to configure, monitor, test and package applications, with Java examples.

## Table of Contents

1. [What is Spring Boot?](#1-what-is-spring-boot)
2. [Spring vs Spring Boot](#2-spring-vs-spring-boot)
3. [Creating a project](#3-creating-a-project)
4. [Project structure](#4-project-structure)
5. [`@SpringBootApplication` and how startup works](#5-springbootapplication-and-how-startup-works)
6. [Starters](#6-starters)
7. [Auto-configuration](#7-auto-configuration)
8. [Externalized configuration](#8-externalized-configuration)
9. [`@ConfigurationProperties`](#9-configurationproperties)
10. [Profiles](#10-profiles)
11. [Logging](#11-logging)
12. [Embedded web server](#12-embedded-web-server)
13. [Building a REST API quickly](#13-building-a-rest-api-quickly)
14. [Working with databases](#14-working-with-databases)
15. [Running code at startup](#15-running-code-at-startup)
16. [Scheduling, async and caching](#16-scheduling-async-and-caching)
17. [Actuator (monitoring)](#17-actuator-monitoring)
18. [DevTools](#18-devtools)
19. [Testing](#19-testing)
20. [Packaging and deployment](#20-packaging-and-deployment)
21. [Creating your own starter / auto-configuration](#21-creating-your-own-auto-configuration)
22. [Best practices](#22-best-practices)
23. [Annotation quick reference](#23-annotation-quick-reference)
24. [Conclusion](#24-conclusion)

---

## 1. What is Spring Boot?

**Spring Boot** is an opinionated layer on top of the Spring Framework that lets you create **stand-alone, production-ready** Spring applications with minimal setup. It does not replace Spring. It removes the repetitive configuration around it.

Its main features:

| Feature | What it gives you |
|---|---|
| **Starters** | One dependency pulls in a compatible set of libraries (e.g. `spring-boot-starter-web`). |
| **Auto-configuration** | Spring Boot configures beans for you based on what is on the classpath and in your properties. |
| **Embedded server** | Tomcat (default), Jetty or Undertow runs inside your app. No separate server installation. |
| **Executable JAR** | Package everything into one file and run it with `java -jar`. |
| **Externalized configuration** | Properties/YAML files, environment variables, command-line args, profiles. |
| **Actuator** | Built-in health checks, metrics and management endpoints. |
| **Opinionated defaults** | Sensible defaults (connection pool, JSON, logging) that you can override. |

> Spring Boot 3.x requires **Java 17 or later** and is built on **Spring Framework 6** (Jakarta EE namespace: `jakarta.*`).

---

## 2. Spring vs Spring Boot

| | Spring Framework (without Boot) | Spring Boot |
|---|---|---|
| Dependencies | You pick every library and version, and keep them compatible | Starters and a managed set of compatible versions (BOM) |
| Configuration | XML or extensive Java config (`DispatcherServlet`, view resolvers, data sources...) | Auto-configured; override only what you need |
| Server | Build a WAR, deploy to an external Tomcat | Embedded server, run a JAR |
| Setup time | Hours | Minutes |
| Production features | Add and wire yourself | Actuator included |

Before (classic Spring MVC) you wrote a servlet initializer, `@EnableWebMvc`, a view resolver, a data source bean, a transaction manager, and so on. With Boot, adding `spring-boot-starter-web` and writing a controller is enough.

---

## 3. Creating a project

### Spring Initializr (recommended)

1. Open **https://start.spring.io**.
2. Choose **Maven** or **Gradle**, **Java**, the latest stable **Spring Boot 3.x**.
3. Fill in Group (`com.example`) and Artifact (`demo`), pick packaging **Jar** and Java **17+**.
4. Add dependencies (e.g. *Spring Web*, *Spring Data JPA*, *Validation*, *Spring Boot Actuator*, *PostgreSQL Driver*).
5. Generate, unzip and open in your IDE (IntelliJ IDEA, Eclipse, VS Code).

IDEs such as IntelliJ IDEA Ultimate and Spring Tools for Eclipse/VS Code also embed Initializr.

### A minimal `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <!-- The parent manages versions of ~hundreds of dependencies -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.x.x</version>   <!-- use the current stable 3.x release -->
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>demo</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>17</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

Notice that the starters have **no `<version>`**: the parent POM manages them.

### Your first application

```java
package com.example.demo;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
public class DemoApplication {

    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}

@RestController
class HelloController {

    @GetMapping("/hello")
    public String hello() {
        return "Hello, Spring Boot!";
    }
}
```

Run it with `./mvnw spring-boot:run` (or run `main` from the IDE), then open `http://localhost:8080/hello`.

---

## 4. Project structure

```
demo/
├── pom.xml
├── mvnw, mvnw.cmd                       # Maven wrapper
└── src
    ├── main
    │   ├── java
    │   │   └── com/example/demo
    │   │       ├── DemoApplication.java         # main class (root package)
    │   │       ├── controller/
    │   │       ├── service/
    │   │       ├── repository/
    │   │       ├── model/
    │   │       └── config/
    │   └── resources
    │       ├── application.properties           # configuration
    │       ├── application-dev.properties       # profile-specific
    │       ├── static/                          # CSS, JS, images (served as-is)
    │       └── templates/                       # Thymeleaf/FreeMarker templates
    └── test
        └── java/com/example/demo
            └── DemoApplicationTests.java
```

> **Place the main class in the root package.** `@SpringBootApplication` scans its own package and all sub-packages. Classes in sibling or parent packages will not be found.

---

## 5. `@SpringBootApplication` and how startup works

`@SpringBootApplication` is a convenience annotation combining three:

| Annotation | Role |
|---|---|
| `@SpringBootConfiguration` | Marks the class as a configuration class (a specialized `@Configuration`) |
| `@EnableAutoConfiguration` | Turns on Spring Boot's auto-configuration mechanism |
| `@ComponentScan` | Scans the package (and sub-packages) for `@Component`, `@Service`, `@Repository`, `@Controller`, ... |

```java
@SpringBootApplication
// is equivalent to:
// @SpringBootConfiguration
// @EnableAutoConfiguration
// @ComponentScan
```

### What `SpringApplication.run()` does

```
1. Create a SpringApplication and detect the application type (servlet / reactive / none)
2. Load ApplicationContextInitializers and ApplicationListeners
3. Prepare the Environment (read properties, profiles, command-line args)
4. Print the banner
5. Create the ApplicationContext
6. Load bean definitions (component scan + auto-configuration)
7. Refresh the context: instantiate singleton beans, inject dependencies
8. Start the embedded web server (for web apps)
9. Call CommandLineRunner and ApplicationRunner beans
10. Application is ready (ApplicationReadyEvent)
```

### Customizing startup

```java
public static void main(String[] args) {
    SpringApplication app = new SpringApplication(DemoApplication.class);
    app.setBannerMode(Banner.Mode.OFF);
    app.setAdditionalProfiles("dev");
    app.run(args);

    // or the fluent builder:
    // new SpringApplicationBuilder(DemoApplication.class).profiles("dev").run(args);
}
```

---

## 6. Starters

A **starter** is a dependency descriptor that bundles everything needed for a feature. Naming pattern: `spring-boot-starter-*`.

| Starter | Provides |
|---|---|
| `spring-boot-starter` | Core: auto-configuration, logging, YAML support |
| `spring-boot-starter-web` | Spring MVC, Jackson, embedded Tomcat |
| `spring-boot-starter-webflux` | Reactive web stack |
| `spring-boot-starter-data-jpa` | Spring Data JPA, Hibernate, HikariCP |
| `spring-boot-starter-data-jdbc` | Spring Data JDBC |
| `spring-boot-starter-data-mongodb` | MongoDB support |
| `spring-boot-starter-data-redis` | Redis support |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-validation` | Bean Validation (Hibernate Validator) |
| `spring-boot-starter-thymeleaf` | Thymeleaf template engine |
| `spring-boot-starter-actuator` | Production monitoring and management |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, MockMvc, ... |
| `spring-boot-starter-cache` | Caching abstraction |
| `spring-boot-starter-mail` | Sending email |
| `spring-boot-starter-amqp` | RabbitMQ |
| `spring-boot-starter-oauth2-resource-server` | OAuth2 / JWT resource server |

To use Jetty instead of Tomcat, exclude Tomcat from the web starter and add Jetty:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

---

## 7. Auto-configuration

Auto-configuration is Spring Boot's core idea: **"If it's on the classpath and you haven't defined it, configure it for me."**

### How it works

1. `@EnableAutoConfiguration` loads a list of auto-configuration classes. In Spring Boot 3 they are listed in
   `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` inside the `spring-boot-autoconfigure` JAR.
2. Each auto-configuration class is a normal `@Configuration` guarded by **conditions**.
3. If the conditions pass, its beans are registered. User-defined beans always win.

### Example (simplified from what Boot does for `DataSource`)

```java
@AutoConfiguration
@ConditionalOnClass({ DataSource.class, EmbeddedDatabaseType.class })
@EnableConfigurationProperties(DataSourceProperties.class)
public class DataSourceAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean            // back off if the user defined their own DataSource
    public DataSource dataSource(DataSourceProperties properties) {
        return properties.initializeDataSourceBuilder().build();
    }
}
```

### Conditional annotations

| Annotation | Bean/config is created only if... |
|---|---|
| `@ConditionalOnClass` | A class is on the classpath |
| `@ConditionalOnMissingClass` | A class is **not** on the classpath |
| `@ConditionalOnBean` | A bean already exists in the context |
| `@ConditionalOnMissingBean` | No bean of that type exists (lets you override defaults) |
| `@ConditionalOnProperty` | A property has a given value |
| `@ConditionalOnResource` | A resource exists |
| `@ConditionalOnWebApplication` | The app is a web application |
| `@ConditionalOnExpression` | A SpEL expression evaluates to true |

### Seeing what was auto-configured

```properties
debug=true
```

or run with `--debug`. Boot prints a **conditions evaluation report** listing *positive matches* (applied) and *negative matches* (skipped, with the reason).

### Overriding or excluding auto-configuration

```java
// Override: just define your own bean. The auto-configured one backs off.
@Bean
public ObjectMapper objectMapper() {
    return new ObjectMapper().findAndRegisterModules();
}

// Exclude entirely
@SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
public class DemoApplication { ... }
```

```properties
spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
```

---

## 8. Externalized configuration

Configuration lives **outside** your code so the same JAR runs in dev, test and production.

### `application.properties` or `application.yml`

```properties
# application.properties
server.port=8081
spring.application.name=demo
app.greeting=Hello
```

```yaml
# application.yml (equivalent)
server:
  port: 8081
spring:
  application:
    name: demo
app:
  greeting: Hello
```

### Injecting values

```java
@Component
public class GreetingService {

    private final String greeting;

    public GreetingService(@Value("${app.greeting:Hi}") String greeting) {   // default after ':'
        this.greeting = greeting;
    }
}
```

### Property sources (highest priority first, simplified)

1. Command-line arguments: `java -jar app.jar --server.port=9090`
2. `SPRING_APPLICATION_JSON` environment variable
3. Java system properties: `-Dserver.port=9090`
4. OS environment variables: `SERVER_PORT=9090`
5. Profile-specific files outside the JAR (`application-prod.properties`)
6. Profile-specific files inside the JAR
7. `application.properties` / `.yml` outside the JAR
8. `application.properties` / `.yml` inside the JAR
9. `@PropertySource` annotations
10. Default properties

Higher-priority sources override lower ones. Environment variables use "relaxed binding": `spring.datasource.url` can be set as `SPRING_DATASOURCE_URL`.

### Commonly used properties

```properties
server.port=8080
server.servlet.context-path=/api

spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=app
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false

spring.jackson.default-property-inclusion=non_null
spring.servlet.multipart.max-file-size=5MB
```

> **Never commit secrets** (passwords, API keys). Use environment variables, a secrets manager, or Spring Cloud Config / Vault.

---

## 9. `@ConfigurationProperties`

For groups of related settings, `@ConfigurationProperties` gives **type-safe binding** instead of many `@Value` fields.

`application.yml`:

```yaml
app:
  mail:
    host: smtp.example.com
    port: 587
    from: no-reply@example.com
    retries: 3
```

```java
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.validation.annotation.Validated;
import jakarta.validation.constraints.*;

@ConfigurationProperties(prefix = "app.mail")
@Validated
public record MailProperties(
        @NotBlank String host,
        @Min(1) @Max(65535) int port,
        @Email String from,
        int retries) { }
```

Enable it:

```java
@SpringBootApplication
@ConfigurationPropertiesScan          // or @EnableConfigurationProperties(MailProperties.class)
public class DemoApplication { ... }
```

Use it like any bean:

```java
@Service
public class MailService {

    private final MailProperties properties;

    public MailService(MailProperties properties) {
        this.properties = properties;
    }

    public void send(String to) {
        System.out.println("Sending via " + properties.host() + ":" + properties.port());
    }
}
```

| `@Value` | `@ConfigurationProperties` |
|---|---|
| Single values | Groups of related values |
| Limited type conversion | Rich binding (lists, maps, nested objects, durations, data sizes) |
| No validation by default | Supports `@Validated` |
| SpEL supported | No SpEL, but relaxed binding |
| Good for one-off values | Preferred for real configuration |

---

## 10. Profiles

Profiles let you switch configuration and beans per environment.

### Profile-specific files

```
application.properties          # always loaded (defaults)
application-dev.properties      # loaded when profile "dev" is active
application-prod.properties     # loaded when profile "prod" is active
```

`application-dev.properties`:

```properties
spring.datasource.url=jdbc:h2:mem:devdb
spring.jpa.show-sql=true
logging.level.com.example=DEBUG
```

`application-prod.properties`:

```properties
spring.datasource.url=jdbc:postgresql://db.internal:5432/shop
spring.jpa.show-sql=false
logging.level.com.example=INFO
```

### Activating a profile

```properties
# application.properties
spring.profiles.active=dev
```

```bash
java -jar app.jar --spring.profiles.active=prod
# or
SPRING_PROFILES_ACTIVE=prod java -jar app.jar
```

### Profile-specific beans

```java
@Configuration
public class StorageConfig {

    @Bean
    @Profile("dev")
    public FileStorage localStorage() {
        return new LocalFileStorage();
    }

    @Bean
    @Profile("prod")
    public FileStorage s3Storage() {
        return new S3FileStorage();
    }
}
```

### Multi-document YAML

```yaml
spring:
  application:
    name: demo
---
spring:
  config:
    activate:
      on-profile: dev
server:
  port: 8081
---
spring:
  config:
    activate:
      on-profile: prod
server:
  port: 80
```

---

## 11. Logging

Spring Boot uses **SLF4J** with **Logback** by default. No setup is needed.

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class OrderService {

    private static final Logger log = LoggerFactory.getLogger(OrderService.class);

    public void place(Long id) {
        log.info("Placing order {}", id);            // use {} placeholders, not string concatenation
        try {
            // ...
        } catch (Exception e) {
            log.error("Failed to place order {}", id, e);   // the exception goes last
        }
    }
}
```

### Configuration

```properties
logging.level.root=INFO
logging.level.com.example.demo=DEBUG
logging.level.org.hibernate.SQL=DEBUG
logging.level.org.springframework.web=WARN

logging.file.name=logs/app.log
logging.logback.rollingpolicy.max-file-size=10MB
logging.logback.rollingpolicy.max-history=14

logging.pattern.console=%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n
```

| Level | Use for |
|---|---|
| `TRACE` | Very detailed diagnostics |
| `DEBUG` | Developer diagnostics |
| `INFO` | Normal business events |
| `WARN` | Something unexpected but recoverable |
| `ERROR` | A failure that needs attention |

For advanced control, add `logback-spring.xml` to `src/main/resources`. Never log secrets or personal data.

---

## 12. Embedded web server

Spring Boot starts the server inside your application. There is nothing to install.

```properties
server.port=8080
server.address=0.0.0.0
server.servlet.context-path=/api
server.compression.enabled=true
server.shutdown=graceful
spring.lifecycle.timeout-per-shutdown-phase=30s

# Tomcat tuning
server.tomcat.threads.max=200
server.tomcat.max-connections=8192
```

### HTTPS

```properties
server.port=8443
server.ssl.key-store=classpath:keystore.p12
server.ssl.key-store-password=${KEYSTORE_PASSWORD}
server.ssl.key-store-type=PKCS12
```

### Virtual threads (Java 21+, Spring Boot 3.2+)

```properties
spring.threads.virtual.enabled=true
```

This makes request handling use lightweight virtual threads, improving throughput for blocking I/O workloads.

### Random port (useful in tests)

```properties
server.port=0
```

---

## 13. Building a REST API quickly

Spring Boot auto-configures Spring MVC, Jackson and error handling. A complete example (see the **Spring MVC guide** for full detail):

```java
public record BookDto(Long id, String title, String author) { }

public record CreateBookRequest(@NotBlank String title, @NotBlank String author) { }

@RestController
@RequestMapping("/api/books")
class BookController {

    private final Map<Long, BookDto> books = new ConcurrentHashMap<>();
    private final AtomicLong ids = new AtomicLong();

    @GetMapping
    public Collection<BookDto> all() {
        return books.values();
    }

    @GetMapping("/{id}")
    public BookDto one(@PathVariable Long id) {
        BookDto book = books.get(id);
        if (book == null) {
            throw new ResponseStatusException(HttpStatus.NOT_FOUND, "Book not found");
        }
        return book;
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public BookDto create(@Valid @RequestBody CreateBookRequest request) {
        BookDto book = new BookDto(ids.incrementAndGet(), request.title(), request.author());
        books.put(book.id(), book);
        return book;
    }
}
```

What Boot configured for you: embedded Tomcat, `DispatcherServlet`, JSON conversion, validation, a `/error` fallback, and static resource serving from `src/main/resources/static`.

By default, errors return JSON like:

```json
{
  "timestamp": "2026-12-12T13:19:00.000+00:00",
  "status": 404,
  "error": "Not Found",
  "path": "/api/books/99"
}
```

You can enable RFC 9457 Problem Details with `spring.mvc.problemdetails.enabled=true`.

---

## 14. Working with databases

### Dependencies and configuration

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
```

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/shop
spring.datasource.username=app
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=validate
spring.jpa.open-in-view=false
```

Boot auto-configures:

- a **`DataSource`** backed by **HikariCP** (connection pool),
- a **`EntityManagerFactory`** (Hibernate) and **`JpaTransactionManager`**,
- **Spring Data repositories** (it scans for interfaces extending `JpaRepository`).

```java
@Entity
public class Book {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String title;
    private String author;
    // constructors, getters, setters
}

public interface BookRepository extends JpaRepository<Book, Long> {
    List<Book> findByAuthor(String author);
}
```

### Embedded database for development

Add H2 (`com.h2database:h2`, runtime scope) and omit `spring.datasource.url`: Boot starts an in-memory database automatically. Enable the console with `spring.h2.console.enabled=true`.

### Schema migrations

Use **Flyway** or **Liquibase** instead of `ddl-auto=update`. Add `spring-boot-starter` plus `org.flywaydb:flyway-core`, and put scripts in `src/main/resources/db/migration`:

```
V1__create_book_table.sql
V2__add_isbn_column.sql
```

Boot runs pending migrations at startup.

(See the **Spring Data / JDBC / Hibernate guide** for details.)

---

## 15. Running code at startup

### `CommandLineRunner` / `ApplicationRunner`

```java
@Component
@Order(1)
public class DataInitializer implements CommandLineRunner {

    private final BookRepository repository;

    public DataInitializer(BookRepository repository) {
        this.repository = repository;
    }

    @Override
    public void run(String... args) {
        if (repository.count() == 0) {
            repository.save(new Book("Clean Code", "Robert C. Martin"));
        }
    }
}
```

`ApplicationRunner` is the same, but receives parsed arguments (`ApplicationArguments`).

### Application events

```java
@Component
class StartupListener {

    @EventListener(ApplicationReadyEvent.class)
    public void onReady() {
        System.out.println("Application is ready to serve requests");
    }
}
```

Other useful events: `ApplicationStartingEvent`, `ApplicationEnvironmentPreparedEvent`, `ContextRefreshedEvent`, `ApplicationFailedEvent`, `ContextClosedEvent`.

### Graceful shutdown

With `server.shutdown=graceful`, Boot stops accepting new requests and lets in-flight requests finish (up to the configured timeout) before closing the context and running `@PreDestroy` callbacks.

---

## 16. Scheduling, async and caching

### Scheduled tasks

```java
@SpringBootApplication
@EnableScheduling
public class DemoApplication { ... }

@Component
class CleanupJob {

    @Scheduled(fixedRate = 60_000)                 // every 60 s
    public void everyMinute() { ... }

    @Scheduled(cron = "0 0 2 * * *")               // every day at 02:00
    public void nightly() { ... }

    @Scheduled(fixedDelayString = "${app.cleanup.delay:5000}")   // configurable
    public void delayed() { ... }
}
```

For multiple application instances, use a distributed lock (e.g. ShedLock) so a job runs only once.

### Asynchronous methods

```java
@EnableAsync   // on a configuration class

@Service
class ReportService {

    @Async
    public CompletableFuture<String> generateReport() {
        // runs on a separate thread
        return CompletableFuture.completedFuture("done");
    }
}
```

### Caching

```java
@EnableCaching   // on a configuration class (and add spring-boot-starter-cache)

@Service
class ProductService {

    @Cacheable(value = "products", key = "#id")
    public Product find(Long id) { ... }           // result cached

    @CachePut(value = "products", key = "#product.id")
    public Product update(Product product) { ... } // updates the cache

    @CacheEvict(value = "products", key = "#id")
    public void delete(Long id) { ... }            // removes from the cache
}
```

The default cache is a simple in-memory map. Use Caffeine, Redis or Hazelcast for production by adding the dependency and a few properties.

---

## 17. Actuator (monitoring)

**Spring Boot Actuator** adds production-ready endpoints for monitoring and management.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

### Common endpoints

| Endpoint | Purpose |
|---|---|
| `/actuator/health` | Application health (UP/DOWN), including DB, disk and more |
| `/actuator/info` | Custom application info (version, build, git) |
| `/actuator/metrics` | Metrics (JVM memory, CPU, HTTP requests, DB pool) |
| `/actuator/env` | Environment and configuration properties |
| `/actuator/beans` | All beans in the context |
| `/actuator/mappings` | All request mappings |
| `/actuator/loggers` | View and change log levels at runtime |
| `/actuator/prometheus` | Metrics in Prometheus format (needs Micrometer Prometheus registry) |
| `/actuator/threaddump`, `/actuator/heapdump` | Diagnostics |

### Configuration

By default only `health` is exposed over HTTP. Expose more deliberately:

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.endpoint.health.show-details=when-authorized
management.endpoint.health.probes.enabled=true      # liveness/readiness for Kubernetes
management.server.port=9090                          # optional separate management port
info.app.name=Demo
info.app.version=1.0.0
```

### Custom health indicator

```java
@Component
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentClient client;

    public PaymentGatewayHealthIndicator(PaymentClient client) {
        this.client = client;
    }

    @Override
    public Health health() {
        try {
            client.ping();
            return Health.up().withDetail("gateway", "reachable").build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

### Custom metrics (Micrometer)

```java
@Service
class OrderService {

    private final Counter ordersPlaced;

    OrderService(MeterRegistry registry) {
        this.ordersPlaced = Counter.builder("orders.placed")
                .description("Number of orders placed")
                .register(registry);
    }

    public void place() {
        ordersPlaced.increment();
    }
}
```

> **Security:** actuator endpoints can reveal sensitive information (`env`, `heapdump`, `beans`). Expose only what you need and protect them with Spring Security or a separate, non-public management port.

---

## 18. DevTools

`spring-boot-devtools` improves the development experience.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-devtools</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

| Feature | Description |
|---|---|
| **Automatic restart** | Restarts the app when classes on the classpath change (fast, uses a restart classloader) |
| **LiveReload** | Refreshes the browser when resources change |
| **Sensible dev defaults** | Disables template caching, enables more logging |
| **Remote debugging support** | Optional remote restart |

DevTools is automatically disabled when the app runs as a packaged JAR in production.

---

## 19. Testing

`spring-boot-starter-test` includes JUnit 5, Mockito, AssertJ, Hamcrest, JSONassert, JsonPath and Spring Test.

### Full-context test

```java
@SpringBootTest
class DemoApplicationTests {

    @Autowired
    BookService service;

    @Test
    void contextLoads() {
        assertNotNull(service);
    }
}
```

### Test with a random port and real HTTP

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class BookApiIntegrationTest {

    @Autowired
    TestRestTemplate restTemplate;

    @Test
    void createsABook() {
        var request = new CreateBookRequest("Clean Code", "Robert C. Martin");

        ResponseEntity<BookDto> response =
                restTemplate.postForEntity("/api/books", request, BookDto.class);

        assertEquals(HttpStatus.CREATED, response.getStatusCode());
        assertEquals("Clean Code", response.getBody().title());
    }
}
```

### Test slices (faster, load only part of the context)

| Annotation | Loads |
|---|---|
| `@WebMvcTest` | MVC controllers, converters, advice (mock the services) |
| `@DataJpaTest` | JPA repositories + embedded DB, rolled back after each test |
| `@JsonTest` | Jackson serialization/deserialization |
| `@RestClientTest` | `RestClient` / `RestTemplate` calls |
| `@DataJdbcTest`, `@DataMongoTest`, `@DataRedisTest` | Corresponding data layers |

```java
@WebMvcTest(BookController.class)
class BookControllerTest {

    @Autowired
    MockMvc mockMvc;

    @MockitoBean                       // @MockBean on Spring Boot versions before 3.4
    BookService service;

    @Test
    void returnsBooks() throws Exception {
        when(service.findAll()).thenReturn(List.of(new BookDto(1L, "Clean Code", "Robert C. Martin")));

        mockMvc.perform(get("/api/books"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$[0].title").value("Clean Code"));
    }
}
```

### Real databases with Testcontainers

```java
@SpringBootTest
@Testcontainers
class BookRepositoryIT {

    @Container
    @ServiceConnection                          // Boot 3.1+: wires the datasource automatically
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16");

    @Autowired
    BookRepository repository;

    @Test
    void savesAndFinds() {
        repository.save(new Book("Clean Code", "Robert C. Martin"));
        assertEquals(1, repository.findByAuthor("Robert C. Martin").size());
    }
}
```

### Useful test annotations

| Annotation | Purpose |
|---|---|
| `@SpringBootTest` | Loads the full application context |
| `@ActiveProfiles("test")` | Activates a profile for the test |
| `@TestPropertySource` / `@DynamicPropertySource` | Overrides properties for a test |
| `@MockitoBean` / `@MockBean` | Replaces a bean with a Mockito mock |
| `@SpyBean` / `@MockitoSpyBean` | Wraps a real bean in a spy |
| `@TestConfiguration` | Extra beans only for tests |
| `@Sql` | Runs SQL scripts before or after a test |

---

## 20. Packaging and deployment

### Executable JAR (the default)

```bash
./mvnw clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
java -jar target/demo-0.0.1-SNAPSHOT.jar --spring.profiles.active=prod --server.port=9000
```

The Spring Boot Maven/Gradle plugin repackages your app into a **fat JAR** containing your classes, all dependencies and the embedded server.

### WAR for an external server (rarely needed)

Extend `SpringBootServletInitializer`, set `<packaging>war</packaging>`, and mark the embedded server as `provided`.

### Docker

**Option 1: Buildpacks (no Dockerfile)**

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=myorg/demo:1.0
docker run -p 8080:8080 -e SPRING_PROFILES_ACTIVE=prod myorg/demo:1.0
```

**Option 2: Dockerfile**

```dockerfile
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY target/demo-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
docker build -t myorg/demo:1.0 .
docker run -p 8080:8080 myorg/demo:1.0
```

For smaller, faster-starting images, use Boot's **layered JARs** (`java -Djarmode=tools -jar app.jar extract --layers`) so dependency layers are cached between builds.

### Docker Compose

```yaml
services:
  app:
    image: myorg/demo:1.0
    ports: ["8080:8080"]
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/shop
      SPRING_DATASOURCE_USERNAME: app
      SPRING_DATASOURCE_PASSWORD: secret
    depends_on: [db]
  db:
    image: postgres:16
    environment:
      POSTGRES_DB: shop
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
```

Spring Boot 3.1+ also supports `spring-boot-docker-compose`, which starts services from a `compose.yaml` automatically during development.

### GraalVM native images

Spring Boot 3 supports compiling to a **native executable** (`./mvnw -Pnative native:compile`): very fast startup and low memory, at the cost of longer build times and some restrictions on reflection and dynamic features.

### Production checklist

- Externalize configuration and secrets (environment variables, secret manager).
- Set `spring.jpa.hibernate.ddl-auto=validate` (or `none`) and use Flyway/Liquibase.
- Enable `server.shutdown=graceful`.
- Expose Actuator health/readiness probes and metrics, and secure them.
- Configure logging to stdout (container) or rolling files.
- Set appropriate JVM memory options (`-XX:MaxRAMPercentage=75`).

---

## 21. Creating your own auto-configuration

This is how libraries provide their own starters (e.g. `my-library-spring-boot-starter`).

### 1. A configuration properties class

```java
@ConfigurationProperties(prefix = "greeter")
public class GreeterProperties {
    private String message = "Hello";
    public String getMessage() { return message; }
    public void setMessage(String message) { this.message = message; }
}
```

### 2. A service the library offers

```java
public class Greeter {
    private final String message;
    public Greeter(String message) { this.message = message; }
    public String greet(String name) { return message + ", " + name + "!"; }
}
```

### 3. An auto-configuration class

```java
@AutoConfiguration
@EnableConfigurationProperties(GreeterProperties.class)
@ConditionalOnProperty(prefix = "greeter", name = "enabled", havingValue = "true", matchIfMissing = true)
public class GreeterAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean                      // users can override with their own bean
    public Greeter greeter(GreeterProperties properties) {
        return new Greeter(properties.getMessage());
    }
}
```

### 4. Register it

Create `src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`:

```
com.example.greeter.GreeterAutoConfiguration
```

Now any application that includes the JAR can inject `Greeter` and configure it with `greeter.message=Welcome`.

> Convention: the starter module (`my-lib-spring-boot-starter`) is an empty POM that depends on the auto-configure module (`my-lib-spring-boot-autoconfigure`) and the library itself.

---

## 22. Best practices

- **Use the Spring Initializr and the Boot parent/BOM.** Let Boot manage dependency versions. Avoid overriding them without a reason.
- **Keep the main class in the root package** so component scanning works.
- **Prefer constructor injection** and keep controllers thin.
- **Use `@ConfigurationProperties`** (with validation) for grouped settings instead of scattered `@Value`.
- **Externalize configuration.** Use profiles and environment variables. Never commit secrets.
- **Do not rely on `spring.jpa.hibernate.ddl-auto=update`** in production. Use Flyway or Liquibase.
- **Set `spring.jpa.open-in-view=false`** and fetch data deliberately in the service layer.
- **Secure Actuator.** Expose only the endpoints you need.
- **Use graceful shutdown** and health/readiness probes in containers and Kubernetes.
- **Use test slices** (`@WebMvcTest`, `@DataJpaTest`) for fast tests, and Testcontainers for realistic integration tests.
- **Use `@ConditionalOnMissingBean`** in your own auto-configurations so users can override your defaults.
- **Check the conditions report** (`debug=true`) when something is not auto-configured as expected.
- **Keep dependencies lean.** Every starter adds auto-configuration and startup time.
- **Upgrade regularly** and read the release notes and migration guides when moving between major versions (for example 2.x to 3.x: `javax.*` to `jakarta.*`, Java 17 minimum).

---

## 23. Annotation quick reference

| Annotation | Purpose |
|---|---|
| `@SpringBootApplication` | `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan` |
| `@EnableAutoConfiguration` | Enables auto-configuration |
| `@AutoConfiguration` | Marks a class as a Boot auto-configuration (Boot 3) |
| `@ConfigurationProperties` | Binds external properties to a class |
| `@ConfigurationPropertiesScan` / `@EnableConfigurationProperties` | Registers properties classes |
| `@Value` | Injects a single property value |
| `@Profile` | Registers a bean only for certain profiles |
| `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`, ... | Conditional bean registration |
| `@SpringBootTest` | Full-context integration test |
| `@WebMvcTest`, `@DataJpaTest`, `@JsonTest` | Sliced tests |
| `@MockitoBean` (`@MockBean` before 3.4) | Replace a bean with a mock in tests |
| `@ServiceConnection` | Auto-wire a test container to Boot's connection details |
| `@EnableScheduling` / `@Scheduled` | Scheduled tasks |
| `@EnableAsync` / `@Async` | Asynchronous methods |
| `@EnableCaching` / `@Cacheable` | Caching |
| `@EventListener` | Listen to application events |
| `@RestController`, `@Service`, `@Repository`, `@Component` | Stereotype beans (see the Spring Core and MVC guides) |

---

## 24. Conclusion

Spring Boot turns Spring from a powerful but configuration-heavy framework into a productive platform. Its three main ideas work together:

- **Starters** give you consistent, compatible dependencies with one line.
- **Auto-configuration** creates sensible beans from your classpath and properties, and always backs off when you define your own.
- **Embedded servers and executable JARs** make applications self-contained, so building, running and deploying them is simple.

Around that core, Boot adds everything a real application needs: externalized configuration and profiles, structured logging, Actuator for health and metrics, DevTools for fast feedback, strong testing support and flexible packaging (JAR, Docker image or native executable).

A good learning path is:

1. **Spring Core:** IoC and dependency injection.
2. **Spring Boot:** starters, auto-configuration, configuration.
3. **Spring MVC / REST:** controllers, validation, error handling.
4. **Spring Data JPA:** repositories and persistence.
5. **Spring Security:** authentication and authorization.
6. **Production topics:** Actuator, Docker, CI/CD, observability, and cloud deployment.

Once you understand how auto-configuration and externalized configuration work, Spring Boot stops being "magic" and becomes a tool you can customize and debug with confidence.

---

## Further reading

- [Spring Boot Reference Documentation](https://docs.spring.io/spring-boot/reference/)
- [Spring Initializr](https://start.spring.io)
- [Spring Boot Actuator Documentation](https://docs.spring.io/spring-boot/reference/actuator/)
- [Spring Boot Testing](https://docs.spring.io/spring-boot/reference/testing/)
- [Testcontainers for Java](https://java.testcontainers.org/)
