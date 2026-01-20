# Agent Guidelines for GaussSQL Evaluator

## Build & Test Commands

### Core Commands
```bash
# Build project (skip tests for speed during development)
mvn clean package -DskipTests

# Full build with tests (REQUIRED before commits)
mvn clean package

# Run all tests
mvn test

# Run a single test class
mvn test -Dtest=GsevaluatorApplicationTests

# Run a single test method
mvn test -Dtest=GsevaluatorApplicationTests#contextLoads

# Run tests with coverage
mvn clean verify
```

### Maven Wrapper
Always use `./mvnw` if available (check project root). Otherwise use `mvn`.

## Code Style Guidelines

### Formatting Standards
- **Indentation**: 4 spaces (NEVER tabs)
- **Line width**: 120 characters max
- **Line endings**: LF only (Unix-style)
- **Braces**: Always use braces for if/for/while, even for single statements
- **Switch cases**: Every switch MUST include a default case
- **Complexity**: Refactor if/else exceeding 3 nesting levels (use guard clauses or state pattern)

### Naming Conventions
- **Packages**: All lowercase, reverse domain (e.g., `com.sdchat.gsevaluator`)
- **Classes**: UpperCamelCase (e.g., `UserValidator`, `OrderService`)
- **Abstract classes**: Prefix with `Abstract` (e.g., `AbstractProcessor`)
- **Exceptions**: Suffix with `Exception` (e.g., `BizException`, `ValidationException`)
- **Methods/Variables**: lowerCamelCase (e.g., `calculateTotal`, `userName`)
- **Constants**: UPPER_SNAKE_CASE (e.g., `MAX_RETRY_COUNT`, `DEFAULT_TIMEOUT_MS`)

### Import Ordering
1. `java.*` and `javax.*` imports
2. Third-party imports (org.springframework.*, org.junit.*, etc.)
3. Project imports (`com.sdchat.*`)
4. Static imports last

Separate each group with blank line. No wildcard imports (`import java.util.*`).

### Type Safety & Code Style
- Use **specific types** (e.g., `List<String>`, not `List` or raw types)
- Prefer **final** for variables that don't need reassignment
- Use **@NonNull** / `@Nullable` annotations for API clarity
- Use **JSR-303 validation** annotations on all DTOs (`@NotNull`, `@Size`, `@Min`, `@Max`)
- **@Valid** annotation on Controller parameters to trigger validation

### Error Handling
```java
// Create custom BizException for business logic errors
public class BizException extends RuntimeException {
    private final int code;
    public BizException(int code, String msg) { super(msg); this.code = code; }
    public int getCode() { return code; }
}

// Global exception handler
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(BizException.class)
    public ResponseEntity<ErrorResponse> handleBiz(BizException e) {
        return ResponseEntity.status(500).body(
            new ErrorResponse(e.getCode(), e.getMessage(), null)
        );
    }
}

// NEVER silently catch and swallow exceptions
// BAD:
try { ... } catch (Exception e) { }

// GOOD:
try { ... } catch (Exception e) { 
    log.error("Operation failed", e);
    throw new BizException(50001, "Operation failed", e);
}
```

### Logging Rules
- **ONLY SLF4J API**: `import org.slf4j.Logger;`
- **NEVER** use `System.out`, `System.err`, or `e.printStackTrace()`
- Log format: `[%d{yyyy-MM-dd HH:mm:ss.SSS}] [%thread] %-5level %logger{50} - %msg%n`
- Configure via `logback-spring.xml` with `<springProfile>` for dev/prod

Example:
```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

private static final Logger log = LoggerFactory.getLogger(MyService.class);

log.info("Processing order: {}", orderId);
log.error("Failed to process order: {}", orderId, exception);
```

### Configuration Management
- All business values in `application.properties` (NO hardcoding)
- Use `@Value` or `@ConfigurationProperties` for injection
- Environment separation: `spring.profiles.active=dev/test/prod`
- NO plaintext secrets in JARs

Example:
```java
@Value("${app.max.retry:3}")
private int maxRetryCount;

@ConfigurationProperties(prefix = "app")
public class AppConfig {
    private int timeout;
    private String endpoint;
    // getters/setters
}
```

## Project Structure
```
com.sdchat.gsevaluator
├─ GsevaluatorApplication.java  // ONLY @SpringBootApplication
├─ config/       // Config classes, CommandLineRunner
├─ service/      // Business logic
├─ model/        // DTO / VO / BO
├─ util/         // Pure utilities (no side effects)
└─ exception/    // Custom exceptions, global handlers
```

## Testing Guidelines
- **Test classes**: Suffix with `Test` (e.g., `UserServiceTest`)
- **Location**: `src/test/java/com/sdchat/gsevaluator/` (same package)
- **Framework**: JUnit 5 + `spring-boot-starter-test`
- **Spring tests**: `@SpringBootTest` for full context, `@DataJpaTest` for DAO
- **CLI tests**: Inject `ApplicationArguments` to simulate main args

Example:
```java
@SpringBootTest
class OrderServiceTest {
    @Autowired
    private OrderService orderService;
    
    @Test
    void shouldProcessValidOrder() {
        Order order = new Order("product-123");
        orderService.process(order);
        assertNotNull(order.getId());
    }
}
```

## Git Workflow
- **Commit prefixes**: 【新增】, 【修改】, 【删除】, 【修复-#bug号】
- **Pre-push**: `mvn clean package` MUST pass
- **Daily**: `git pull` before starting work
- **Prohibited**: Don't commit `target/`, `*.iml`, `.idea/`, `.vscode/`

## Dependencies
- **Parent**: `spring-boot-starter-parent` (don't override versions arbitrarily)
- **Starter**: `spring-boot-starter` for non-web apps (exclude web/Tomcat if unused)
- **Version**: groupId=com.sdchat, artifactId=gsevaluator, version=0.0.1-SNAPSHOT

## Important Notes
- This is a **CLI application** (non-web), but may have REST endpoints for monitoring
- **ogsql** dependency is a custom library in the organization
- Always validate parameters at service boundaries using JSR-303
- Use Spring's `CommandLineRunner` for CLI argument parsing and execution

## Active Technologies
- Java 17 + Spring Boot 3.5.9, ogsql library (0.1.0-SNAPSHOT), Apache POI (for Excel), Jackson (for JSON) (001-gauss-complexity-evaluator)
- No database - analyzes SQL code in memory with configuration file suppor (001-gauss-complexity-evaluator)

## Recent Changes
- 001-gauss-complexity-evaluator: Added Java 17 + Spring Boot 3.5.9, ogsql library (0.1.0-SNAPSHOT), Apache POI (for Excel), Jackson (for JSON)
