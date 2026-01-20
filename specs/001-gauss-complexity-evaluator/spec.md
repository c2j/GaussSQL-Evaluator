# Feature Specification: GaussDB Stored Procedure Complexity Evaluator

**Feature Branch**: `001-gauss-complexity-evaluator`  
**Created**: 2026-01-20  
**Status**: Draft  
**Input**: User description: "@docs/REQUIREMENTS_GAUSS.md 请基于lib/ogsql所提供的高斯SQL解析库实现需求功能"

## User Scenarios & Testing *(mandatory)*

### User Story 1 - SQL Statement Complexity Analysis (Priority: P1) 🎯 MVP

A database developer wants to understand the complexity of individual SQL statements they've written. They provide a SQL statement and receive a complexity score with detailed metrics indicating which elements contribute most to complexity.

**Why this priority**: This is the fundamental building block for all other analysis. Without basic SQL statement analysis, stored procedure analysis cannot function. It provides immediate value to developers reviewing their code.

**Independent Test**: Can be tested by parsing individual SQL statements and verifying that the calculated complexity scores match expected values for test cases with known table counts, joins, and other metrics. Delivers value by identifying potentially complex queries before they impact database performance.

**Acceptance Scenarios**:

1. **Given** a simple SELECT statement with no joins, **When** the developer submits it for analysis, **Then** the system returns a low complexity score and lists 1 table referenced
2. **Given** a SELECT statement with 3 tables joined and 2 subqueries, **When** the developer submits it for analysis, **Then** the system returns a higher complexity score with table count=3, join count=3, subquery count=2
3. **Given** a DML statement with hints, **When** the developer submits it for analysis, **Then** the system extracts and validates hints, reporting valid hints and identifying any invalid hints with their positions
4. **Given** a SQL statement with CASE expressions and aggregate functions, **When** the developer submits it for analysis, **Then** the system counts these elements and applies appropriate weights to the complexity score
5. **Given** an INSERT/UPDATE/DELETE/MERGE statement, **When** the developer submits it for analysis, **Then** the system applies the DML-specific weight multiplier (1.0, 1.2, 1.1, 1.5 respectively) to the base complexity score

---

### User Story 2 - Stored Procedure Complexity Analysis (Priority: P1) 🎯 MVP

A database administrator wants to evaluate the complexity of entire stored procedures to identify maintenance risks and potential performance issues. They provide a stored procedure definition and receive a comprehensive complexity report covering structural elements, control flow, and data manipulation.

**Why this priority**: Stored procedures are the primary artifacts in database development. Analyzing them as complete units provides the most meaningful complexity assessment for database code review and optimization efforts.

**Independent Test**: Can be tested by parsing stored procedure definitions and verifying that the analysis correctly identifies loops, procedure calls, transactions, and DML statements within the procedure body. Delivers value by flagging complex procedures that may require refactoring.

**Acceptance Scenarios**:

1. **Given** a stored procedure with nested FOR loops, **When** the administrator submits it for analysis, **Then** the system reports the total loop count, maximum nesting depth, and applies extra weight for nested levels
2. **Given** a stored procedure that calls other procedures using CALL statements, **When** the administrator submits it for analysis, **Then** the system identifies and classifies these calls as explicit, noting which calls occur within loops
3. **Given** a stored procedure with cursor operations, **When** the administrator submits it for analysis, **Then** the system counts cursor declarations, OPEN/FETCH/CLOSE operations, and reports maximum cursor nesting depth
4. **Given** a stored procedure with transaction control (COMMIT, ROLLBACK, SAVEPOINT), **When** the administrator submits it for analysis, **Then** the system reports transaction statement counts, nesting levels, and identifies autonomous transactions
5. **Given** a stored procedure containing DML statements, **When** the administrator submits it for analysis, **Then** the system extracts each DML statement, applies SQL statement complexity analysis to each, and returns detailed metrics for all DMLs

---

### User Story 3 - Built-in Function Filtering (Priority: P2)

A developer wants to focus on custom business logic rather than system functions when reviewing complexity. The system automatically filters out GaussDB built-in functions from the procedure call analysis to highlight only custom code complexity.

**Why this priority**: This enhancement significantly improves the accuracy of complexity assessments by distinguishing between system library usage (which is well-optimized) and custom business logic (which may need optimization). It prevents false positives from legitimate use of built-in functions.

**Independent Test**: Can be tested by loading the built-in functions database and analyzing stored procedures that mix built-in function calls (like ABS, TO_CHAR) with custom procedure calls. Delivers value by showing only custom function/procedure calls in complexity metrics.

**Acceptance Scenarios**:

1. **Given** the system has loaded 1300+ built-in functions from configuration, **When** a developer analyzes a stored procedure, **Then** the system automatically excludes built-in function calls from the custom function call count
2. **Given** a stored procedure with both built-in and custom function calls, **When** the developer analyzes it, **Then** the report shows statistics: "filtered: X built-in functions, retained: Y custom functions"
3. **Given** the built-in functions configuration file is updated, **When** the system restarts, **Then** it automatically reloads the new function list without manual intervention

---

### User Story 4 - Enhanced Transaction and Dynamic SQL Analysis (Priority: P2)

A performance engineer needs to identify stored procedures with high-risk patterns like deep transaction nesting or extensive dynamic SQL usage. The system analyzes these patterns and applies significant weight penalties to flag procedures requiring careful review.

**Why this priority**: Deep transaction nesting and dynamic SQL are major sources of database performance issues and maintenance problems. Identifying these patterns helps prevent production issues and guides refactoring efforts toward safer code patterns.

**Independent Test**: Can be tested by analyzing stored procedures with varying levels of transaction nesting and dynamic SQL statements, verifying that complexity penalties are correctly applied. Delivers value by highlighting procedures that may cause deadlocks or SQL injection vulnerabilities.

**Acceptance Scenarios**:

1. **Given** a stored procedure with multiple SAVEPOINT levels, **When** the performance engineer analyzes it, **Then** the system reports the maximum transaction nesting depth and applies the 20.0 weight penalty per nesting level
2. **Given** a stored procedure with EXECUTE IMMEDIATE statements, **When** the performance engineer analyzes it, **Then** the system counts dynamic SQL statements, parameter bindings, and nesting levels, applying the 15.0 weight per dynamic statement
3. **Given** a stored procedure using autonomous transactions (PRAGMA AUTONOMOUS_TRANSACTION), **When** the performance engineer analyzes it, **Then** the system identifies this pattern and applies the 15.0 penalty weight
4. **Given** a stored procedure with nested dynamic SQL statements, **When** the performance engineer analyzes it, **Then** the system calculates the total dynamic SQL complexity including the 25.0 weight per nesting level

---

### User Story 5 - Package-Level Analysis (Priority: P2)

A database architect wants to understand the overall complexity of a database package (collection of related procedures/functions) to assess architectural complexity and identify packages that need restructuring.

**Why this priority**: Package-level analysis provides a higher-level view beyond individual procedures, helping architects understand the interdependencies and overall complexity of database modules. It supports architectural reviews and technical debt assessments.

**Independent Test**: Can be tested by analyzing package definitions and verifying that the system correctly counts procedures, package-level variables, and identifies Java-stored procedures. Delivers value by providing metrics for architectural decision-making.

**Acceptance Scenarios**:

1. **Given** a package with multiple procedures and functions, **When** the architect analyzes it, **Then** the system reports the package name, total procedure count, and identifies all package members
2. **Given** a package with global variables declared at package level, **When** the architect analyzes it, **Then** the system counts and reports the number of package-level variables
3. **Given** a package containing LANGUAGE JAVA procedures, **When** the architect analyzes it, **Then** the system identifies Java-stored procedures and counts Java type conversion operations

---

### User Story 6 - ZIP Batch Processing (Priority: P3)

A database development team needs to analyze hundreds of stored procedures across multiple SQL files as part of a code review initiative. They upload a ZIP archive containing all SQL files and receive a consolidated analysis report.

**Why this priority**: Batch processing enables large-scale code reviews and complexity audits that would be impractical with file-by-file analysis. It's valuable for team-wide quality initiatives but not required for individual developer workflows.

**Independent Test**: Can be tested by uploading a ZIP archive with multiple SQL files and verifying that the system processes all files, creates individual reports, and attempts to resolve cross-file procedure references. Delivers value by enabling bulk analysis of large codebases.

**Acceptance Scenarios**:

1. **Given** a ZIP archive with 50 SQL files, **When** the team uploads it for batch processing, **Then** the system extracts all files, analyzes each stored procedure, and generates individual analysis reports
2. **Given** SQL files in the ZIP that reference procedures defined in other files, **When** the system performs batch analysis, **Then** it marks cross-file references with an "isDefinedInZip" flag indicating whether referenced procedures exist elsewhere in the archive
3. **Given** a ZIP file containing non-SQL files or corrupted SQL, **When** the system processes it, **Then** it skips non-SQL files and gracefully handles corrupted files without failing the entire batch

---

### User Story 7 - Custom Configuration and Weight Adjustment (Priority: P3)

A senior DBA wants to customize complexity weights based on their specific database environment. For example, they want to flag references to large critical business tables and key performance-critical procedures with higher weights.

**Why this priority**: Different databases have different critical paths and hotspots. Custom configuration allows organizations to tailor complexity scoring to their specific environment, making the tool more relevant for production optimization.

**Independent Test**: Can be tested by configuring high-weight tables and procedures, then analyzing SQL that references them to verify the custom weights are applied correctly. Delivers value by aligning complexity scores with business-critical factors.

**Acceptance Scenarios**:

1. **Given** the DBA configures "customer_orders" as a high-weight table, **When** analyzing a SQL statement that references this table, **Then** the system applies the 20.0 weight instead of the default 1.0
2. **Given** the DBA configures "process_payment" as a high-weight procedure, **When** analyzing a stored procedure that calls it, **Then** the system applies the 20.0 weight penalty for this call
3. **Given** the DBA provides a list of custom functions to distinguish from built-ins, **When** the system loads configuration, **Then** it correctly categorizes these functions during analysis

---

### User Story 8 - Excel Report Export with Enhanced Columns (Priority: P2)

A project manager wants to share complexity analysis results with stakeholders who prefer spreadsheet format. The system exports analysis results to Excel with all metrics, including high-weight item statistics and parsing errors.

**Why this priority**: Excel format is widely used in organizations for reporting and data analysis. Enhanced columns make the reports more informative by highlighting high-risk items and tracking parsing issues.

**Independent Test**: Can be tested by analyzing multiple SQL statements and exporting to Excel, then verifying that all expected columns are present, values are correct, and the file opens properly in spreadsheet software. Delivers value by enabling stakeholders to review complexity data in familiar tools.

**Acceptance Scenarios**:

1. **Given** analyzed SQL statements with various complexity metrics, **When** the project manager exports to Excel, **Then** the Excel file includes columns for all base metrics (table count, joins, subqueries, etc.)
2. **Given** analyzed stored procedures with different call types and transaction control, **When** exporting to Excel, **Then** the report includes columns for explicit/implicit calls, internal/external calls, transaction counts, and dynamic SQL counts
3. **Given** analysis that identified high-weight table references, **When** exporting to Excel, **Then** the report includes columns showing high-weight table count and a list of high-weight table names
4. **Given** some SQL statements failed to parse during analysis, **When** exporting to Excel, **Then** the report includes an "errors" column documenting parsing failures for each statement

---

### Edge Cases

- What happens when SQL syntax is invalid or partially malformed? System should attempt partial parsing and report parsing errors without failing completely
- How does system handle extremely large stored procedures (10,000+ lines)? System should optimize processing and avoid memory issues with streaming or chunked parsing
- What happens when configuration files (built-in functions, hints) are missing or malformed? System should load with warnings and default to no filtering, but continue operation
- How does system handle circular procedure references in batch processing? System should detect cycles to prevent infinite recursion, mark as cross-file reference
- What happens when comments contain keywords that might be misinterpreted as code? System must strip all single-line (--), multi-line (/* */), and nested comments before keyword matching
- How does system handle mixed SQL dialects (non-GaussDB statements) in a ZIP file? System should skip or mark unsupported statements while continuing to process valid GaussDB code
- What happens when ZIP archive exceeds memory limits? System should process files sequentially and stream results rather than loading everything into memory

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST parse individual SQL statements and extract table references, join operations, WHERE conditions, subqueries, aggregate functions, CASE expressions, set operations, GROUP BY, and ORDER BY clauses
- **FR-002**: System MUST calculate complexity scores for SQL statements by applying appropriate weights to each identified metric (tables: 1.0, joins: 2.0, subqueries: 3.0, aggregates: 1.5, CASE: 1.5, set operations: 2.0, GROUP BY: 1.5, ORDER BY: 1.0)
- **FR-003**: System MUST apply DML-specific weight multipliers (INSERT: 1.0, UPDATE: 1.2, DELETE: 1.1, MERGE: 1.5) when analyzing INSERT, UPDATE, DELETE, or MERGE statements
- **FR-004**: System MUST identify and extract SQL hints (/*+ ... */) from statements, validate hint names against a knowledge base, and report valid hints vs. invalid hints with error details
- **FR-005**: System MUST analyze stored procedures and identify structural elements: FOR loops, WHILE loops, LOOP constructs, calculate maximum nesting depth, and count effective lines of code
- **FR-006**: System MUST identify and classify procedure/function calls within stored procedures as explicit (CALL, EXECUTE IMMEDIATE), implicit (function calls in expressions), internal (same package), or external (different package/schema), and track whether calls occur within loops
- **FR-007**: System MUST load and use the built-in functions database (1300+ GaussDB functions) to automatically filter out built-in function calls from custom procedure call statistics, reporting filtered count vs. retained count
- **FR-008**: System MUST analyze cursor operations, counting cursor declarations (CURSOR, SYS_REFCURSOR), OPEN/FETCH/CLOSE operations, FOR...IN CURSOR LOOP patterns, and reporting maximum cursor nesting depth
- **FR-009**: System MUST analyze transaction control statements (COMMIT, ROLLBACK, SAVEPOINT, START TRANSACTION), count transaction control statements, identify subtransactions (SAVEPOINT, EXCEPTION blocks), calculate transaction nesting depth, and detect autonomous transactions (PRAGMA AUTONOMOUS_TRANSACTION)
- **FR-010**: System MUST analyze dynamic SQL statements, counting EXECUTE IMMEDIATE and OPEN...FOR dynamic statements, parameter bindings (:var, USING clause), and dynamic SQL nesting levels
- **FR-011**: System MUST extract all DML statements (INSERT, UPDATE, DELETE, MERGE) from stored procedures and apply full SQL statement complexity analysis to each DML, returning detailed metrics for all DMLs in the results
- **FR-012**: System MUST analyze database packages, reporting package name, total procedure/function count, package-level variable count, and identifying LANGUAGE JAVA procedures with Java type conversion counts
- **FR-013**: System MUST support batch processing of ZIP archives containing multiple .sql files, automatically extracting and analyzing all files, attempting to resolve cross-file procedure references, and marking references with "isDefinedInZip" flag
- **FR-014**: System MUST export analysis results in JSON format containing all metrics, scores, and detailed information for each analyzed SQL statement or stored procedure
- **FR-015**: System MUST export analysis results in Excel format with columns for all base metrics, enhanced metrics (call types, transactions, dynamic SQL), high-weight statistics (tables, procedures), and error records for parsing failures
- **FR-016**: System MUST support custom configuration for high-weight tables (weight 20.0), high-weight procedures (weight 20.0), and custom function lists to distinguish from built-in functions
- **FR-017**: System MUST provide APIs to check the loading status of built-in functions database (gaussdb_functions.json) and SQL hints knowledge base (gaussdb_sql_plan_hints.json)
- **FR-018**: System MUST handle parsing failures gracefully, continuing to process other statements or files in a batch while recording error details for failed items
- **FR-019**: System MUST remove all comments (single-line --, multi-line /* */, nested) before performing keyword matching to prevent false positives from commented code
- **FR-020**: System MUST optimize parsing and regular expression matching to handle large files (thousands of lines) efficiently without memory issues

### Key Entities

- **SQL Statement**: Represents a single SQL query or DML statement, containing source code, statement type (SELECT, INSERT, UPDATE, DELETE, MERGE), extracted metrics (tables, joins, subqueries, etc.), hints, and calculated complexity score
- **Stored Procedure**: Represents a complete stored procedure or function, containing name, parameters, body code, structural metrics (loops, nesting depth, line count), list of procedure calls (classified by type and location), cursor operations, transaction control statements, dynamic SQL statements, DML statements with their individual analyses, and total complexity score
- **Procedure Call**: Represents a call to another procedure or function, containing call target name, call type (explicit/implicit, internal/external), whether it occurs within a loop, and reference resolution status (defined/not defined)
- **Cursor Operation**: Represents cursor-related activity in a stored procedure, containing cursor name, operation type (declaration, open, fetch, close, loop), and nesting level
- **Transaction Control**: Represents transaction management statements, containing statement type (COMMIT, ROLLBACK, SAVEPOINT, START TRANSACTION), nesting level, and whether it's an autonomous transaction
- **Dynamic SQL Statement**: Represents dynamically constructed SQL, containing the dynamic SQL text (or partial), parameter binding count, nesting level, and location within the procedure
- **Package**: Represents a database package containing multiple procedures/functions, containing package name, member list, package-level variables count, and Java-stored procedure information
- **High-Weight Item**: Represents a user-configured high-risk database object (table or procedure), containing object name, type (table/procedure), and custom weight (default 20.0)
- **Analysis Result**: Represents the complete output for a single SQL statement or stored procedure, containing all metrics, scores, identified high-weight items, warnings, and errors
- **Batch Report**: Represents the output from processing a ZIP archive, containing a list of analysis results for all processed files, cross-file reference mapping, and summary statistics

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Users can analyze an individual SQL statement and receive a complete complexity score with all contributing metrics in under 5 seconds for statements up to 1000 lines
- **SC-002**: Users can analyze a stored procedure (up to 5000 lines) and receive detailed complexity metrics including structural elements, procedure calls, cursors, transactions, and dynamic SQL in under 30 seconds
- **SC-003**: System correctly identifies and filters 100% of built-in function calls when the built-in functions database is loaded, as verified by test cases with known built-in function calls
- **SC-004**: System handles ZIP archives containing up to 200 SQL files and processes all files successfully, with analysis results exported in under 2 minutes on standard development hardware
- **SC-005**: System achieves 95% accuracy in parsing valid GaussDB SQL syntax and stored procedures, as measured by successful analysis of a test suite of 1000 representative SQL statements
- **SC-006**: Users can export analysis results to Excel and open the file in Microsoft Excel or Google Sheets with all columns properly formatted and values correctly displayed
- **SC-007**: System processes large stored procedures (10,000+ lines) without memory overflow or significant performance degradation, as measured by processing time scaling linearly with file size
- **SC-008**: System applies custom weights for high-weight tables and procedures correctly 100% of the time when configured, as verified by test cases with custom weight configurations
- **SC-009**: System isolates parsing failures so that a single malformed SQL statement does not prevent analysis of other statements in the same file or batch
- **SC-010**: Database administrators can identify the top 10% most complex stored procedures in their codebase within 10 minutes of running a batch analysis on a ZIP archive of 100 SQL files

## Assumptions

- The ogsql library provides parsing capabilities for GaussDB SQL syntax including DDL, DML, and PL/pgSQL constructs
- Configuration files (gaussdb_functions.json, gaussdb_sql_plan_hints.json) are maintained externally and provided to the application
- Users have basic knowledge of SQL and database concepts to interpret complexity scores and metrics
- The system runs on hardware with sufficient memory to process large files (recommended minimum 2GB RAM)
- Users understand that complexity scores are relative and intended as guidance, not absolute measures of code quality
- Custom configuration (high-weight tables/procedures) is optional and the system provides sensible default weights when not configured
