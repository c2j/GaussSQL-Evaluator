# Implementation Plan: GaussDB Stored Procedure Complexity Evaluator

**Branch**: `001-gauss-complexity-evaluator` | **Date**: 2026-01-20 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-gauss-complexity-evaluator/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

This feature implements a comprehensive GaussDB SQL and stored procedure complexity evaluator using the ogsql parsing library. The system analyzes individual SQL statements and stored procedures, calculating multi-dimensional complexity scores based on structural elements, control flow, and database-specific patterns. It supports batch processing of ZIP archives, configuration of high-weight items, built-in function filtering, and exports results in both JSON and Excel formats. The implementation follows Spring Boot CLI application patterns with a single-project structure, JSR-303 validation, and SLF4J logging per the project constitution.

## Technical Context

**Language/Version**: Java 17
**Primary Dependencies**: Spring Boot 3.5.9, ogsql library (0.1.0-SNAPSHOT), Apache POI (for Excel), Jackson (for JSON)
**Storage**: No database - analyzes SQL code in memory with configuration file support
**Testing**: JUnit 5 with spring-boot-starter-test
**Target Platform**: Linux/Windows/macOS (CLI application)
**Project Type**: Single project
**Performance Goals**:
- Individual SQL statement (<1000 lines): <5 seconds
- Stored procedure (<5000 lines): <30 seconds
- Large stored procedure (10,000+ lines): Linear scaling with file size
- Batch processing (200 files ZIP): <2 minutes
- Parsing accuracy: 95% on representative test suite

**Constraints**:
- Handle 10,000+ line stored procedures without memory issues
- Recommended minimum 2GB RAM for large file processing
- Single SQL file maximum: 1MB
- ZIP file maximum: 100MB
- Maximum 500 SQL files per ZIP

**Scale/Scope**:
- Individual SQL statements and stored procedures
- Batch processing up to 200 SQL files
- Package-level analysis for architectural reviews
- Configuration of high-weight items (tables, procedures)
- Built-in function filtering (1300+ GaussDB functions)
- SQL hints validation against knowledge base

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

✅ **I. Project Structure** - PASSED
- Follows com.sdchat.gsevaluator package hierarchy
- Root GsevaluatorApplication.java as only @SpringBootApplication
- Config/, service/, model/, util/, exception/ packages as specified

✅ **II. Naming Conventions** - PASSED
- Classes: UpperCamelCase (e.g., SqlAnalysisService, StoredProcedureAnalyzer)
- Exceptions: XxxxxException (e.g., BizException)
- Constants: UPPER_SNAKE_CASE (e.g., MAX_FILE_SIZE, DEFAULT_DML_WEIGHT)

✅ **III. Dependencies & Build** - PASSED
- Parent: spring-boot-starter-parent (3.5.9)
- Non-web: spring-boot-starter only (exclude web/Tomcat)
- Maven coordinates: groupId=com.sdchat, artifactId=gsevaluator, version=0.0.1-SNAPSHOT
- No arbitrary version overrides

✅ **IV. Logging** - PASSED
- SLF4J API only (org.slf4j.Logger)
- Logback-spring.xml with springProfile for dev/prod
- Standard format: [%d{yyyy-MM-dd HH:mm:ss.SSS}] [%thread] %-5level %logger{50} - %msg%n
- No System.out/System.err/e.printStackTrace

✅ **V. Configuration** - PASSED
- All business values in application.properties
- Environment profiles: spring.profiles.active=dev/test/prod
- No plaintext secrets in JARs
- External configuration files for built-in functions and hints

✅ **VI. Parameter Validation** - PASSED
- All DTOs have JSR-303 annotations (@NotNull, @Size, @Min, @Max)
- Service layer uses @Valid for controller parameters (or manual validation in CLI)
- AnalysisOptions, AnalysisResult entities properly validated

✅ **VII. Exception Handling** - PASSED
- BizException extends RuntimeException with error codes
- @RestControllerAdvice global handler (if REST endpoints added)
- Standard response format: {code, msg, data}
- No silent catch(Exception e) in business logic

✅ **VIII. Database Policy** - PASSED
- No database used (analysis only)

✅ **IX. Code Formatting** - PASSED
- 4 spaces indentation (NO tabs)
- 120 character line width
- LF line endings only
- Braces for all if/for/while (even single statements)
- Switch statements have default cases

✅ **X. Unit Testing** - PASSED
- Test classes suffix with Test (e.g., SqlAnalysisServiceTest)
- Located in src/test/java/com/sdchat/gsevaluator/
- JUnit 5 + spring-boot-starter-test
- @SpringBootTest for integration tests
- CommandLineRunner injection for CLI argument simulation

✅ **XI. Git Workflow** - PASSED
- Commit prefixes: 【新增】, 【修改】, 【删除】, 【修复-#bug号】
- Pre-push: mvn clean package must pass
- Daily git pull before starting work
- No target/, *.iml, .idea/, .vscode/ in commits

✅ **XII. Packaging & Deployment** - PASSED
- Maven build: mvn -U clean package -DskipTests
- Output: target/gsevaluator-app-x.y.z-bin.zip
- Structure: bin/, lib/, conf/, logs/ directories
- Dockerfile provided for container deployment

**All gates PASSED - Ready for Phase 1 design**

## Project Structure

### Documentation (this feature)

```text
specs/001-gauss-complexity-evaluator/
├── plan.md              # This file (/speckit.plan command output)
├── research.md          # Phase 0 output - technical decisions made
├── data-model.md        # Phase 1 output - entity definitions with validation
├── quickstart.md        # Phase 1 output - user guide
└── contracts/           # Phase 1 output - API contracts
    └── analysis-api.md   # Service layer API specifications
```

### Source Code (repository root)

```text
src/main/java/com/sdchat/gsevaluator/
├── GsevaluatorApplication.java          # ONLY @SpringBootApplication
├── config/
│   ├── AnalysisConfiguration.java   # @ConfigurationProperties for analysis settings
│   ├── CommandLineRunner.java       # CLI argument parsing and execution
│   ├── BuiltInFunctionsLoader.java # Loads gaussdb_functions.json
│   └── HintKnowledgeBaseLoader.java  # Loads gaussdb_sql_plan_hints.json
├── service/
│   ├── SqlAnalysisService.java      # Analyzes individual SQL statements
│   ├── StoredProcedureAnalysisService.java  # Analyzes complete stored procedures
│   ├── BatchAnalysisService.java     # Processes ZIP archives
│   ├── ConfigurationService.java      # Manages built-in functions, hints, high-weight items
│   └── ExportService.java            # JSON and Excel export functionality
├── model/
│   ├── dto/
│   │   ├── AnalysisOptions.java      # Input options for analysis
│   │   ├── AnalysisResult.java      # Complete analysis output
│   │   ├── SqlStatement.java        # SQL statement with metrics
│   │   ├── StoredProcedure.java     # Stored procedure with comprehensive metrics
│   │   ├── ProcedureCall.java       # Procedure/function call classification
│   │   ├── CursorOperation.java     # Cursor operation details
│   │   ├── TransactionControl.java  # Transaction control statement
│   │   ├── DynamicSqlStatement.java  # Dynamic SQL details
│   │   ├── Package.java             # Database package metrics
│   │   ├── BatchReport.java         # Batch processing output
│   │   ├── BatchSummary.java        # Batch statistics
│   │   ├── HighWeightItem.java      # High-weight table/procedure
│   │   ├── JavaProcedure.java       # Java-stored procedure info
│   │   ├── InvalidHint.java        # Invalid SQL hint details
│   │   ├── ProcedureParameter.java   # Procedure parameter
│   │   ├── ConfigurationStatus.java  # Config loading status
│   │   └── ErrorResponse.java        # Standard error response
│   ├── entity/
│   │   └── (Optional - if database added in future)
│   └── vo/
│       └── (Optional - view objects for UI if needed)
├── util/
│   ├── CommentStripper.java          # Removes --, /* */, nested comments
│   ├── SqlWeightCalculator.java      # Applies weights and calculates scores
│   ├── KeywordsMatcher.java         # Pattern matching for SQL keywords
│   ├── NestingAnalyzer.java         # Calculates nesting depth
│   └── ExcelUtils.java            # Helper for Apache POI operations
└── exception/
    ├── BizException.java             # Custom business exception with error codes
    └── GlobalExceptionHandler.java # @RestControllerAdvice (if REST added)

src/main/resources/
├── application.properties               # Configuration entry point
├── logback-spring.xml               # Logging with springProfile for dev/prod
├── gaussdb_functions.json            # Built-in functions database (1300+)
├── gaussdb_sql_plan_hints.json     # Valid SQL hints list
└── high-weight-config.json           # Custom high-weight tables/procedures (optional)

src/test/java/com/sdchat/gsevaluator/
├── SqlAnalysisServiceTest.java
├── StoredProcedureAnalysisServiceTest.java
├── BatchAnalysisServiceTest.java
├── ConfigurationServiceTest.java
└── ExportServiceTest.java
```

**Structure Decision**: Single Spring Boot CLI application with standard package layout. Service layer contains all business logic (analysis, batch, configuration, export). Model layer separated into DTOs (data transfer objects) for service boundaries. Utility layer contains pure functions with no side effects. Configuration loaded from resources directory with external file support.

## Complexity Tracking

> **No violations found - Constitution Check passed cleanly**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| N/A | N/A | N/A |

---

## Phase 0: Research Completed ✅

**Status**: COMPLETED
**Output**: [research.md](./research.md)

### Technical Decisions Made

1. **Core Parsing Framework**: ogsql library (explicitly required, integrated in pom.xml)
2. **Excel Export Library**: Apache POI (industry standard, mature, well-documented)
3. **JSON Serialization**: Jackson (already included in Spring Boot, no additional deps)
4. **Project Structure**: Single Spring Boot CLI application (matches existing structure)
5. **Configuration Management**: application.properties with @Value/@ConfigurationProperties (constitution-mandated)
6. **Performance Approach**: Streaming/chunked processing, HashSet for O(1) lookups, sequential ZIP processing

### No Clarifications Required

All technical requirements from spec were clear and actionable. No NEEDS CLARIFICATION markers were present in specification, allowing direct progression to Phase 1 design.

---

## Phase 1: Design Completed ✅

### Data Model Designed ✅

**Output**: [data-model.md](./data-model.md)

**14 Entity Definitions Created**:
1. **SqlStatement** - Individual SQL statement with complexity metrics
2. **InvalidHint** - Invalid SQL hint with error details
3. **StoredProcedure** - Complete stored procedure with comprehensive metrics
4. **ProcedureParameter** - Procedure parameter definition
5. **ProcedureCall** - Procedure/function call with classification
6. **CursorOperation** - Cursor operation with nesting level
7. **TransactionControl** - Transaction management statement
8. **DynamicSqlStatement** - Dynamic SQL with bindings and nesting
9. **Package** - Database package with member metrics
10. **JavaProcedure** - Java-stored procedure details
11. **HighWeightItem** - User-configured high-risk object
12. **AnalysisResult** - Complete output for SQL/procedure/package
13. **BatchReport** - ZIP batch processing output
14. **BatchSummary** - Batch statistics and top 10% procedures

**Validation**: All entities follow JSR-303 standards with @NotNull, @NotBlank, @Size, @Min, @Pattern, @DecimalMin annotations.

### API Contracts Defined ✅

**Output**: [contracts/analysis-api.md](./contracts/analysis-api.md)

**5 Service APIs Designed**:

1. **SqlAnalysisService.analyzeStatement()** - Analyze individual SQL
   - Input: SqlCode + AnalysisOptions
   - Output: AnalysisResult with base metrics
   - Performance: <5s for <1000 lines

2. **StoredProcedureAnalysisService.analyzeProcedure()** - Analyze stored procedures
   - Input: ProcedureName + ProcedureBody + AnalysisOptions
   - Output: AnalysisResult with all complexity factors
   - Performance: <30s for <5000 lines

3. **BatchAnalysisService.analyzeBatch()** - Process ZIP archives
   - Input: ZipFilePath + AnalysisOptions
   - Output: BatchReport with summary and all results
   - Performance: <2min for 200 files

4. **ConfigurationService** - Load and manage configuration
   - Methods: loadBuiltInFunctions(), loadHintKnowledgeBase(), loadHighWeightConfiguration(), getLoadingStatus()
   - Formats: JSON with defined schemas
   - Performance: <1s load time

5. **ExportService** - Export results to JSON/Excel
   - Methods: exportToJson(), exportToExcel(), exportBatchReport()
   - Formats: JSON (structured), Excel (.xlsx with 25+ columns)
   - Performance: <3s for 100 results (Excel)

**Error Handling**: All services throw BizException with standardized {code, msg, data} response.

### Quickstart Guide Created ✅

**Output**: [quickstart.md](./quickstart.md)

**Guide Sections**:
- Quick Start 1: Analyze single SQL statement (with example and output)
- Quick Start 2: Analyze stored procedure (with example and complexity breakdown)
- Quick Start 3: Batch analyze SQL files (ZIP processing)
- Configuration Files: JSON format examples for all three config types
- Understanding Complexity Scores: Score composition and interpretation ranges
- Common Use Cases: Code review, technical debt assessment, performance optimization
- Troubleshooting: Common issues and solutions
- Performance Tips: Best practices for efficient analysis

### Architecture Validation ✅

**Design aligns with all constitution principles**:
- Single project structure with clear package separation
- Service layer contains business logic, model layer has DTOs
- Configuration externalized and validated
- Exceptions handled with BizException pattern
- Logging via SLF4J with Logback configuration
- CLI interface via CommandLineRunner
- Maven build with proper dependency management

---

## Post-Design Constitution Re-Check ✅

All gates re-evaluated after Phase 1 design - **NO VIOLATIONS FOUND**

Phase 1 design artifacts (data model, contracts, quickstart) do not introduce any constitution violations. The design fully complies with:
- Project structure requirements
- Naming conventions (classes, exceptions, constants)
- Configuration externalization
- Parameter validation with JSR-303
- Exception handling with BizException
- No database usage (as per spec)
- Code formatting standards
- Testing guidelines
- Git workflow requirements

---

## Next Phase: Implementation Planning

**Status**: READY FOR `/speckit.tasks`

Phase 1 design is complete with:
- ✅ Research document with all technical decisions
- ✅ Data model with 14 validated entities
- ✅ API contracts for 5 core services
- ✅ Quickstart guide with examples and use cases
- ✅ Constitution gates passed (0 violations)

**Action Required**: Run `/speckit.tasks` to generate task breakdown based on:
- User stories from spec.md (8 stories, prioritized P1-P3)
- Functional requirements (20 requirements)
- Data model entities (14 entities)
- API contracts (5 services)
- Success criteria (10 measurable outcomes)

Tasks will be organized by user story to enable:
- Independent development and testing of each story
- MVP delivery after P1 stories (SQL statement analysis + stored procedure analysis)
- Incremental value addition with P2 and P3 stories
- Parallel implementation within each story where possible

---

**Plan Version**: 1.0.0 | **Created**: 2026-01-20
