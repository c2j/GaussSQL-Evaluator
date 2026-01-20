# Tasks: GaussDB Stored Procedure Complexity Evaluator

**Input**: Design documents from `/specs/001-gauss-complexity-evaluator/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), data-model.md (14 entities), contracts/ (5 service APIs)
**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **Single project**: `src/`, `tests/` at repository root

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create package structure for com.sdchat.gsevaluator
- [ ] T002 Add Maven dependencies to pom.xml (Apache POI for Excel)
- [ ] T003 [P] Create exception package with BizException.java
- [ ] T004 [P] Create exception/GlobalExceptionHandler.java
- [ ] T005 [P] Create logback-spring.xml with springProfile for dev/prod
- [ ] T006 Create application.properties with basic configuration

**Checkpoint**: Project structure ready with core infrastructure

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**⚠️ CRITICAL**: No user story work can begin until this phase is complete

- [ ] T007 Create model/dto/AnalysisOptions.java with JSR-303 annotations
- [ ] T008 Create model/dto/ErrorResponse.java with code/msg/data structure
- [ ] T009 [P] Create util/CommentStripper.java (remove --, /* */, nested comments)
- [ ] T010 [P] Create util/SqlWeightCalculator.java (weight calculation formulas)
- [ ] T011 Create config/AnalysisConfiguration.java (@ConfigurationProperties)
- [ ] T012 Create config/CommandLineRunner.java (CLI argument parsing)
- [ ] T013 [P] Create util/KeywordsMatcher.java (SQL keyword pattern matching)
- [ ] T014 [P] Create util/NestingAnalyzer.java (calculate nesting depth)
- [ ] T015 Create service/ConfigurationService.java (load built-in functions, hints, high-weight config)
- [ ] T016 Create service/ExportService.java with exportToJson() and exportToExcel() methods
- [ ] T017 Add Apache POI dependency to pom.xml

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - SQL Statement Complexity Analysis (Priority: P1) 🎯 MVP

**Goal**: Parse and analyze individual SQL statements, calculating complexity scores based on tables, joins, subqueries, aggregates, hints, and DML type.

**Independent Test**: Can be tested by parsing individual SQL statements and verifying that calculated complexity scores match expected values for test cases with known table counts, joins, and other metrics.

### Tests for User Story 1 (OPTIONAL - only if tests requested) ⚠️

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T018 [P] [US1] Contract test for SqlAnalysisService.analyzeStatement() in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java
- [ ] T019 [P] [US1] Integration test for SELECT statement analysis in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java
- [ ] T020 [P] [US1] Integration test for INSERT/UPDATE/DELETE/MERGE analysis in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java
- [ ] T021 [P] [US1] Integration test for SQL hint extraction and validation in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java

### Implementation for User Story 1

- [ ] T022 [P] [US1] Create model/dto/SqlStatement.java in src/main/java/com/sdchat/gsevaluator/model/dto/
- [ ] T023 [P] [US1] Create model/dto/InvalidHint.java in src/main/java/com/sdchat/gsevaluator/model/dto/
- [ ] T024 [US1] Create service/SqlAnalysisService.java in src/main/java/com/sdchat/gsevaluator/service/ (depends on T007, T009, T010)
- [ ] T025 [US1] Implement table reference extraction in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T026 [US1] Implement join operation detection in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T027 [US1] Implement subquery counting in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T028 [US1] Implement aggregate function and CASE expression detection in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T029 [US1] Implement set operation and GROUP BY/ORDER BY detection in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T030 [US1] Implement SQL hint extraction and validation in service/SqlAnalysisService.java (depends on T013, T015, T024)
- [ ] T031 [US1] Implement DML type detection and weight multiplier application in service/SqlAnalysisService.java (depends on T013, T024)
- [ ] T032 [US1] Implement complexity score calculation in service/SqlAnalysisService.java using util/SqlWeightCalculator.java (depends on T010, T024)
- [ ] T033 [US1] Add validation and error handling for SQL statement analysis in service/SqlAnalysisService.java (depends on T003, T008)
- [ ] T034 [US1] Add SLF4J logging for SQL statement analysis operations in service/SqlAnalysisService.java (depends on T005)

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - Stored Procedure Complexity Analysis (Priority: P1) 🎯 MVP

**Goal**: Analyze complete stored procedures, calculating complexity from structural elements (loops, nesting), procedure calls, cursors, transactions, dynamic SQL, and DML statements.

**Independent Test**: Can be tested by parsing stored procedure definitions and verifying that analysis correctly identifies loops, procedure calls, transactions, and DML statements within the procedure body.

### Tests for User Story 2 (OPTIONAL - only if tests requested) ⚠️

- [ ] T035 [P] [US2] Contract test for StoredProcedureAnalysisService.analyzeProcedure() in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T036 [P] [US2] Integration test for loop detection and nesting in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T037 [P] [US2] Integration test for procedure call classification in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T038 [P] [US2] Integration test for cursor operation analysis in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T039 [P] [US2] Integration test for transaction control analysis in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T040 [P] [US2] Integration test for DML statement extraction and analysis in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T041 [P] [US2] Integration test for nested stored procedure complexity calculation in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java

### Implementation for User Story 2

- [ ] T042 [P] [US2] Create model/dto/StoredProcedure.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T043 [P] [US2] Create model/dto/ProcedureParameter.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T044 [US2] Create model/dto/ProcedureCall.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T045 [US2] Create model/dto/CursorOperation.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T046 [US2] Create model/dto/TransactionControl.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T047 [US2] Create model/dto/DynamicSqlStatement.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T048 [US2] Create service/StoredProcedureAnalysisService.java in src/main/java/com/sdchat/gsevaluator/service/ (depends on T007, T014)
- [ ] T049 [US2] Implement loop detection (FOR, WHILE, LOOP) and nesting calculation in service/StoredProcedureAnalysisService.java (depends on T013, T014, T048)
- [ ] T050 [US2] Implement procedure call extraction and classification (explicit/implicit, internal/external) in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T051 [US2] Implement cursor operation detection (declaration, OPEN, FETCH, CLOSE, FOR...IN LOOP) in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T052 [US2] Implement transaction control statement detection (COMMIT, ROLLBACK, SAVEPOINT) in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T053 [US2] Implement autonomous transaction detection (PRAGMA AUTONOMOUS_TRANSACTION) in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T054 [US2] Implement dynamic SQL statement detection (EXECUTE IMMEDIATE, OPEN...FOR dynamic) in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T055 [US2] Implement DML statement extraction from stored procedure body in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T056 [US2] Delegate DML statement analysis to SqlAnalysisService.analyzeStatement() for each DML in service/StoredProcedureAnalysisService.java (depends on T024)
- [ ] T057 [US2] Calculate comprehensive complexity score including all factors in service/StoredProcedureAnalysisService.java (depends on T010, T048)
- [ ] T058 [US2] Add validation and error handling for stored procedure analysis in service/StoredProcedureAnalysisService.java (depends on T003, T008)
- [ ] T059 [US2] Add SLF4J logging for stored procedure analysis operations in service/StoredProcedureAnalysisService.java (depends on T005)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - Built-in Function Filtering (Priority: P2)

**Goal**: Automatically filter out GaussDB built-in functions from procedure call analysis to highlight only custom code complexity.

**Independent Test**: Can be tested by loading built-in functions database and analyzing stored procedures that mix built-in function calls with custom procedure calls, verifying that built-in functions are correctly filtered.

### Tests for User Story 3 (OPTIONAL - only if tests requested) ⚠️

- [ ] T060 [P] [US3] Contract test for ConfigurationService.loadBuiltInFunctions() in src/test/java/com/sdchat/gsevaluator/ConfigurationServiceTest.java
- [ ] T061 [P] [US3] Integration test for built-in function filtering in procedure calls in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T062 [P] [US3] Integration test for filtering statistics reporting in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java

### Implementation for User Story 3

- [ ] T063 [US3] Implement ConfigurationService.loadBuiltInFunctions() method to parse gaussdb_functions.json in src/main/java/com/sdchat/gsevaluator/service/ (depends on T015)
- [ ] T064 [US3] Cache built-in functions in HashSet for O(1) lookup performance in service/ConfigurationService.java (depends on T015)
- [ ] T065 [US3] Implement procedure call filtering logic (isBuiltInFunction field) in service/StoredProcedureAnalysisService.java (depends on T015, T050)
- [ ] T066 [US3] Add built-in function count statistics to AnalysisResult in model/dto/AnalysisResult.java (depends on T007)
- [ ] T067 [US3] Update service/StoredProcedureAnalysisService to use built-in function filtering when calculating call complexity in src/main/java/com/sdchat/gsevaluator/service/ (depends on T065)
- [ ] T068 [US3] Add configuration validation and error handling for built-in functions loading in service/ConfigurationService.java (depends on T003, T008)
- [ ] T069 [US3] Add SLF4J logging for configuration loading and filtering operations in service/ConfigurationService.java (depends on T005)
- [ ] T070 [US3] Create sample gaussdb_functions.json in src/main/resources/ with 1300+ functions (depends on T015)

**Checkpoint**: At this point, User Stories 1, 2, AND 3 should all work independently

---

## Phase 6: User Story 4 - Enhanced Transaction and Dynamic SQL Analysis (Priority: P2)

**Goal**: Identify high-risk patterns like deep transaction nesting and extensive dynamic SQL usage, applying significant weight penalties to flag procedures requiring careful review.

**Independent Test**: Can be tested by analyzing stored procedures with varying levels of transaction nesting and dynamic SQL statements, verifying that complexity penalties are correctly applied.

### Tests for User Story 4 (OPTIONAL - only if tests requested) ⚠️

- [ ] T071 [P] [US4] Integration test for transaction nesting depth calculation in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T072 [P] [US4] Integration test for autonomous transaction detection in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T073 [P] [US4] Integration test for dynamic SQL complexity calculation in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T074 [P] [US4] Integration test for high-weight penalty application in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java

### Implementation for User Story 4

- [ ] T075 [US4] Implement transaction nesting level tracking in util/NestingAnalyzer.java (depends on T014)
- [ ] T076 [US4] Implement subtransaction detection (SAVEPOINT, EXCEPTION blocks) in service/StoredProcedureAnalysisService.java (depends on T048)
- [ ] T077 [US4] Implement dynamic SQL parameter binding counting (:var, USING clause) in service/StoredProcedureAnalysisService.java (depends on T013, T054)
- [ ] T078 [US4] Implement dynamic SQL nesting level calculation in util/NestingAnalyzer.java (depends on T014, T054)
- [ ] T079 [US4] Update util/SqlWeightCalculator.java to include transaction and dynamic SQL complexity formulas in src/main/java/com/sdchat/gsevaluator/util/ (depends on T010, T075, T078)
- [ ] T080 [US4] Add warnings for high-risk patterns (deep nesting, excessive dynamic SQL) in service/StoredProcedureAnalysisService.java (depends on T048)
- [ ] T081 [US4] Add validation and error handling for enhanced transaction and dynamic SQL analysis in service/StoredProcedureAnalysisService.java (depends on T003, T008)
- [ ] T082 [US4] Add SLF4J logging for transaction and dynamic SQL analysis in service/StoredProcedureAnalysisService.java (depends on T005)

**Checkpoint**: At this point, User Stories 1, 2, 3, AND 4 should all work independently

---

## Phase 7: User Story 5 - Package-Level Analysis (Priority: P2)

**Goal**: Analyze database packages as architectural units, reporting package metrics, package-level variables, and Java-stored procedures.

**Independent Test**: Can be tested by analyzing package definitions and verifying that system correctly counts procedures, package-level variables, and identifies Java-stored procedures.

### Tests for User Story 5 (OPTIONAL - only if tests requested) ⚠️

- [ ] T083 [P] [US5] Contract test for package analysis in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T084 [P] [US5] Integration test for package member counting in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T085 [P] [US5] Integration test for Java-stored procedure detection in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java

### Implementation for User Story 5

- [ ] T086 [P] [US5] Create model/dto/Package.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T087 [P] [US5] Create model/dto/JavaProcedure.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T088 [US5] Implement package detection and member counting in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T089 [US5] Implement package-level variable counting in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T090 [US5] Implement LANGUAGE JAVA procedure detection and type conversion counting in service/StoredProcedureAnalysisService.java (depends on T013, T048)
- [ ] T091 [US5] Add validation and error handling for package-level analysis in service/StoredProcedureAnalysisService.java (depends on T003, T008)
- [ ] T092 [US5] Add SLF4J logging for package analysis operations in service/StoredProcedureAnalysisService.java (depends on T005)

**Checkpoint**: At this point, User Stories 1, 2, 3, 4, AND 5 should all work independently

---

## Phase 8: User Story 6 - ZIP Batch Processing (Priority: P3)

**Goal**: Process multiple SQL files from ZIP archives, analyzing all stored procedures and attempting to resolve cross-file procedure references.

**Independent Test**: Can be tested by uploading a ZIP archive with multiple SQL files and verifying that system processes all files, creates individual reports, and attempts to resolve cross-file procedure references.

### Tests for User Story 6 (OPTIONAL - only if tests requested) ⚠️

- [ ] T093 [P] [US6] Contract test for BatchAnalysisService.analyzeBatch() in src/test/java/com/sdchat/gsevaluator/BatchAnalysisServiceTest.java
- [ ] T094 [P] [US6] Integration test for ZIP file extraction and processing in src/test/java/com/sdchat/gsevaluator/BatchAnalysisServiceTest.java
- [ ] T095 [P] [US6] Integration test for cross-file reference resolution in src/test/java/com/sdchat/gsevaluator/BatchAnalysisServiceTest.java
- [ ] T096 [P] [US6] Integration test for error isolation in batch processing in src/test/java/com/sdchat/gsevaluator/BatchAnalysisServiceTest.java
- [ ] T097 [P] [US6] Integration test for large ZIP handling (200 files) in src/test/java/com/sdchat/gsevaluator/BatchAnalysisServiceTest.java

### Implementation for User Story 6

- [ ] T098 [P] [US6] Create model/dto/BatchReport.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T099 [P] [US6] Create model/dto/BatchSummary.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T100 [P] [US6] Create model/dto/HighWeightItem.java in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T101 [P] [US6] Create service/BatchAnalysisService.java in src/main/java/com/sdchat/gsevaluator/service/ (depends on T007)
- [ ] T102 [US6] Implement ZIP file extraction and validation in service/BatchAnalysisService.java (depends on T101)
- [ ] T103 [US6] Implement sequential SQL file processing in service/BatchAnalysisService.java (depends on T024, T048, T101)
- [ ] T104 [US6] Implement cross-file procedure reference tracking (Map<String, List<String>>) in service/BatchAnalysisService.java (depends on T101)
- [ ] T105 [US6] Implement isDefinedInZip flag assignment for procedure calls in service/BatchAnalysisService.java (depends on T101, T104)
- [ ] T106 [US6] Implement batch summary statistics calculation (average, max, top 10%) in service/BatchAnalysisService.java (depends on T101)
- [ ] T107 [US6] Implement circular reference detection to prevent infinite recursion in service/BatchAnalysisService.java (depends on T101)
- [ ] T108 [US6] Implement error isolation (single file failure doesn't stop batch) in service/BatchAnalysisService.java (depends on T003, T101)
- [ ] T109 [US6] Add validation and error handling for batch processing in service/BatchAnalysisService.java (depends on T003, T008)
- [ ] T110 [US6] Add SLF4J logging for batch processing operations in service/BatchAnalysisService.java (depends on T005)

**Checkpoint**: At this point, User Stories 1, 2, 3, 4, 5, AND 6 should all work independently

---

## Phase 9: User Story 7 - Custom Configuration and Weight Adjustment (Priority: P3)

**Goal**: Enable users to configure high-weight tables and procedures with custom weights, tailoring complexity scores to their specific database environment.

**Independent Test**: Can be tested by configuring high-weight tables and procedures, then analyzing SQL that references them to verify that custom weights are applied correctly.

### Tests for User Story 7 (OPTIONAL - only if tests requested) ⚠️

- [ ] T111 [P] [US7] Contract test for ConfigurationService.loadHighWeightConfiguration() in src/test/java/com/sdchat/gsevaluator/ConfigurationServiceTest.java
- [ ] T112 [P] [US7] Integration test for high-weight table weight application in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java
- [ ] T113 [P] [US7] Integration test for high-weight procedure call weight application in src/test/java/com/sdchat/gsevaluator/StoredProcedureAnalysisServiceTest.java
- [ ] T114 [P] [US7] Integration test for default weight fallback when configuration missing in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java

### Implementation for User Story 7

- [ ] T115 [US7] Implement ConfigurationService.loadHighWeightConfiguration() method to parse high-weight-config.json in src/main/java/com/sdchat/gsevaluator/service/ (depends on T015)
- [ ] T116 [US7] Cache high-weight items in HashMap for O(1) weight retrieval in service/ConfigurationService.java (depends on T015)
- [ ] T117 [US7] Apply high-weight table penalty (20.0 default weight) in service/SqlAnalysisService.java (depends on T015, T116)
- [ ] T118 [US7] Apply high-weight procedure call penalty (20.0 default weight) in service/StoredProcedureAnalysisService.java (depends on T015, T116)
- [ ] T119 [US7] Update AnalysisResult.highWeightPenalty calculation in util/SqlWeightCalculator.java to include high-weight penalties (depends on T010, T117, T118)
- [ ] T120 [US7] Add ConfigurationService.getLoadingStatus() method with error details in src/main/java/com/sdchat/gsevaluator/service/ (depends on T015)
- [ ] T121 [US7] Add validation and error handling for custom configuration loading in service/ConfigurationService.java (depends on T003, T008)
- [ ] T122 [US7] Add SLF4J logging for configuration loading and weight application in service/ConfigurationService.java (depends on T005)
- [ ] T123 [US7] Create sample high-weight-config.json in src/main/resources/ with example entries (depends on T015)

**Checkpoint**: At this point, User Stories 1, 2, 3, 4, 5, 6, AND 7 should all work independently

---

## Phase 10: User Story 8 - Excel Report Export with Enhanced Columns (Priority: P2)

**Goal**: Export analysis results to Excel format with all metrics, enhanced columns for high-weight items, and error records.

**Independent Test**: Can be tested by analyzing multiple SQL statements and exporting to Excel, then verifying that all expected columns are present, values are correct, and file opens properly in spreadsheet software.

### Tests for User Story 8 (OPTIONAL - only if tests requested) ⚠️

- [ ] T124 [P] [US8] Contract test for ExportService.exportToExcel() in src/test/java/com/sdchat/gsevaluator/ExportServiceTest.java
- [ ] T125 [P] [US8] Integration test for Excel column generation with all metrics in src/test/java/com/sdchat/gsevaluator/ExportServiceTest.java
- [ ] T126 [P] [US8] Integration test for enhanced columns (high-weight items, errors) in src/test/java/com/sdchat/gsevaluator/ExportServiceTest.java
- [ ] T127 [P] [US8] Integration test for batch report Excel export in src/test/java/com/sdchat/gsevaluator/ExportServiceTest.java
- [ ] T128 [P] [US8] Integration test for Excel file opening in Microsoft Excel/Google Sheets in src/test/java/com/sdchat/gsevaluator/ExportServiceTest.java

### Implementation for User Story 8

- [ ] T129 [US8] Implement ExportService.exportToExcel() method with column creation in src/main/java/com/sdchat/gsevaluator/service/ (depends on T016)
- [ ] T130 [US8] Implement Excel column mapping for all base metrics (table count, joins, subqueries, etc.) in service/ExportService.java (depends on T016)
- [ ] T131 [US8] Implement Excel column mapping for enhanced metrics (call types, transactions, dynamic SQL, cursors) in service/ExportService.java (depends on T016)
- [ ] T132 [US8] Implement Excel column for high-weight items (tables, procedures) with custom weight application in service/ExportService.java (depends on T016)
- [ ] T133 [US8] Implement Excel error column for parsing failures in service/ExportService.java (depends on T016)
- [ ] T134 [US8] Implement ExportService.exportBatchReport() method with summary statistics in src/main/java/com/sdchat/gsevaluator/service/ (depends on T016)
- [ ] T135 [P] [US8] Create util/ExcelUtils.java helper for Apache POI operations in src/main/java/com/sdchat/gsevaluator/util/ (depends on T016)
- [ ] T136 [US8] Add validation and error handling for Excel export in service/ExportService.java (depends on T003, T008)
- [ ] T137 [US8] Add SLF4J logging for Excel export operations in service/ExportService.java (depends on T005)

**Checkpoint**: At this point, all user stories should now be independently functional

---

## Phase 11: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T138 [P] Complete model/dto/AnalysisResult.java with all fields and JSR-303 validation in src/main/java/com/sdchat/gsevaluator/model/dto/ (depends on T007)
- [ ] T139 [P] Update service/SqlAnalysisService.java to integrate with ExportService for JSON export in src/main/java/com/sdchat/gsevaluator/service/ (depends on T016, T024)
- [ ] T140 [P] Update service/StoredProcedureAnalysisService.java to integrate with ExportService for JSON export in src/main/java/com/sdchat/gsevaluator/service/ (depends on T016, T048)
- [ ] T141 [P] Update service/BatchAnalysisService.java to integrate with ExportService for Excel batch report export in src/main/java/com/sdchat/gsevaluator/service/ (depends on T016, T101)
- [ ] T142 [P] Create sample gaussdb_sql_plan_hints.json in src/main/resources/ with valid hint names (depends on T015)
- [ ] T143 [P] Code cleanup and refactoring to reduce code complexity and improve maintainability
- [ ] T144 [P] Performance optimization for large file processing (10,000+ lines) using streaming/chunked approach in src/main/java/com/sdchat/gsevaluator/service/
- [ ] T145 [P] Security hardening (validate file paths, enforce size limits, prevent SQL injection) in service/ConfigurationService.java and service/BatchAnalysisService.java (depends on T015, T101)
- [ ] T146 [P] [P] Additional JUnit tests for edge cases in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java, StoredProcedureAnalysisServiceTest.java, BatchAnalysisServiceTest.java
- [ ] T147 [P] Run quickstart.md validation against implemented features in src/main/java/com/sdchat/gsevaluator/

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3-10)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 → P2 → P3)
- **Polish (Phase 11)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P1)**: Can start after Foundational (Phase 2) - Depends on US1 for DML statement analysis
- **User Story 3 (P2)**: Can start after Foundational (Phase 2) - Depends on US1/US2 for built-in function filtering
- **User Story 4 (P2)**: Can start after Foundational (Phase 2) - Depends on US1/US2 for enhanced analysis
- **User Story 5 (P2)**: Can start after Foundational (Phase 2) - Depends on US2 for package-level extensions
- **User Story 6 (P3)**: Can start after Foundational (Phase 2) - Depends on US1/US2 for batch processing
- **User Story 7 (P3)**: Can start after Foundational (Phase 2) - Depends on US1/US2/US4/US5/US6 for custom configuration
- **User Story 8 (P2)**: Can start after Foundational (Phase 2) - Depends on US1-US7 for Excel export

### Within Each User Story

- Tests (if included) MUST be written and FAIL before implementation
- Models before services
- Services before endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Models within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together (if tests requested):
Task: "Contract test for SqlAnalysisService.analyzeStatement() in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java"
Task: "Integration test for SELECT statement analysis in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java"
Task: "Integration test for INSERT/UPDATE/DELETE/MERGE analysis in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java"
Task: "Integration test for SQL hint extraction and validation in src/test/java/com/sdchat/gsevaluator/SqlAnalysisServiceTest.java"

# Launch all models for User Story 1 together:
Task: "Create model/dto/SqlStatement.java in src/main/java/com/sdchat/gsevaluator/model/dto/"
Task: "Create model/dto/InvalidHint.java in src/main/java/com/sdchat/gsevaluator/model/dto/"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational → Foundation ready
2. Add User Story 1 → Test independently → Deploy/Demo (MVP!)
3. Add User Story 2 → Test independently → Deploy/Demo
4. Add User Story 3 → Test independently → Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1 (SQL Statement Complexity Analysis)
   - Developer B: User Story 2 (Stored Procedure Complexity Analysis)
   - Developer C: User Story 3 (Built-in Function Filtering)
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
