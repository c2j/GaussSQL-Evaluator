# Analysis API Contracts

**Feature**: GaussDB Stored Procedure Complexity Evaluator
**Date**: 2026-01-20

## Overview

These contracts define the internal service APIs for SQL and stored procedure complexity analysis. All APIs follow JSR-303 validation patterns and return standardized result objects.

---

## API: SqlAnalysisService

Analyzes individual SQL statements for complexity metrics.

### Method: analyzeStatement

```java
/**
 * Analyzes a single SQL statement and returns complexity metrics.
 * 
 * @param sqlCode The SQL source code to analyze
 * @param options Analysis options (built-in functions filter, high-weight items)
 * @return AnalysisResult containing all metrics, scores, and error information
 * @throws BizException if parsing fails catastrophically
 */
AnalysisResult analyzeStatement(String sqlCode, AnalysisOptions options) throws BizException;
```

**Input: AnalysisOptions**

| Field | Type | Required | Description |
|--------|--------|-----------|-------------|
| `builtinFunctions` | Set<String> | No | Set of built-in function names to filter (null = no filtering) |
| `highWeightTables` | Map<String, BigDecimal> | No | Table name → custom weight mapping |
| `highWeightProcedures` | Map<String, BigDecimal> | No | Procedure name → custom weight mapping |
| `validateHints` | Boolean | No | Whether to validate hints against knowledge base (default: true) |
| `hintKnowledgeBase` | Set<String> | No | Set of valid hint names (required if validateHints=true) |

**Output: AnalysisResult**

See [data-model.md](../data-model.md) for AnalysisResult entity definition.

**Error Scenarios**

| Error Code | Description | HTTP Status |
|------------|-------------|--------------|
| `50001` | SQL syntax is completely malformed and cannot be parsed | 500 |
| `50002` | Hint knowledge base not loaded but validation requested | 500 |

**Constraints**

- `sqlCode` maximum length: 50,000 characters
- Analysis timeout: 10 seconds for single statement
- Maximum complexity score: Must fit in Java BigDecimal

---

## API: StoredProcedureAnalysisService

Analyzes complete stored procedures for comprehensive complexity metrics.

### Method: analyzeProcedure

```java
/**
 * Analyzes a stored procedure or function and returns comprehensive complexity metrics.
 * 
 * @param procedureName Name of the procedure/function
 * @param procedureBody Complete PL/pgSQL body code
 * @param options Analysis options
 * @return AnalysisResult with full procedure analysis
 * @throws BizException if parsing fails catastrophically
 */
AnalysisResult analyzeProcedure(String procedureName, String procedureBody, AnalysisOptions options) throws BizException;
```

**Input Parameters**

- `procedureBody` maximum length: 1,000,000 characters (~10,000 lines)
- `options`: Same as SqlAnalysisService

**Output: AnalysisResult**

Enhanced AnalysisResult with populated:
- `loopCount`, `maxLoopNestingDepth`
- `procedureCalls` (with classification and filtering)
- `cursorOperations`
- `transactionControls`
- `dynamicSqlStatements`
- `dmlStatements` (each with full SqlStatement analysis)
- `isAutonomousTransaction`

**Error Scenarios**

| Error Code | Description | HTTP Status |
|------------|-------------|--------------|
| `50003` | Stored procedure body is too large (>1M characters) | 400 |
| `50004` | Circular procedure dependency detected | 500 |
| `50005` | Maximum nesting depth exceeded (>50 levels) | 500 |

**Performance Targets**

- Procedures < 5,000 lines: <30 seconds
- Procedures 5,000-10,000 lines: <60 seconds
- Procedures >10,000 lines: Linear scaling based on line count

---

## API: BatchAnalysisService

Processes multiple SQL files from ZIP archives.

### Method: analyzeBatch

```java
/**
 * Analyzes all SQL files in a ZIP archive and generates batch report.
 * 
 * @param zipFilePath Path to ZIP file containing SQL files
 * @param options Analysis options
 * @return BatchReport with all analysis results and summary statistics
 * @throws BizException if ZIP processing fails catastrophically
 */
BatchReport analyzeBatch(String zipFilePath, AnalysisOptions options) throws BizException;
```

**Input Constraints**

- `zipFilePath` must exist and be readable
- Maximum ZIP file size: 100MB
- Maximum files in ZIP: 500 SQL files
- Non-SQL files are ignored
- Corrupted SQL files: Logged but do not halt batch

**Output: BatchReport**

See [data-model.md](../data-model.md) for BatchReport entity definition.

**Error Scenarios**

| Error Code | Description | HTTP Status |
|------------|-------------|--------------|
| `50006` | ZIP file is corrupted or invalid format | 400 |
| `50007` | ZIP file exceeds size limit (100MB) | 413 |
| `50008` | No valid SQL files found in ZIP | 400 |

**Performance Targets**

- ZIP with 200 files: <2 minutes on standard hardware
- Memory usage: <2GB for 200-file ZIP
- Parallel processing: Up to 4 concurrent files if CPU available

---

## API: ConfigurationService

Manages built-in functions, hints, and custom configuration.

### Method: loadBuiltInFunctions

```java
/**
 * Loads built-in functions from JSON configuration file.
 * 
 * @param filePath Path to gaussdb_functions.json
 * @return Set of function names
 * @throws BizException if file is malformed or unreadable
 */
Set<String> loadBuiltInFunctions(String filePath) throws BizException;
```

**Input File Format: gaussdb_functions.json**

```json
{
  "functions": [
    {
      "name": "ABS",
      "category": "Mathematical",
      "description": "Absolute value"
    },
    {
      "name": "TO_CHAR",
      "category": "Conversion",
      "description": "Convert to character string"
    },
    {
      "name": "GS_INDEX_ADVISE",
      "category": "Database",
      "description": "Index advisory function"
    }
  ]
}
```

### Method: loadHintKnowledgeBase

```java
/**
 * Loads valid SQL hints from JSON configuration file.
 * 
 * @param filePath Path to gaussdb_sql_plan_hints.json
 * @return Set of valid hint names
 * @throws BizException if file is malformed or unreadable
 */
Set<String> loadHintKnowledgeBase(String filePath) throws BizException;
```

**Input File Format: gaussdb_sql_plan_hints.json**

```json
{
  "hints": [
    {
      "name": "HASH_JOIN",
      "category": "Join Method",
      "description": "Use hash join"
    },
    {
      "name": "PARALLEL",
      "category": "Execution",
      "description": "Enable parallel execution"
    },
    {
      "name": "TABLESCAN",
      "category": "Scan Method",
      "description": "Use table scan"
    }
  ]
}
```

### Method: loadHighWeightConfiguration

```java
/**
 * Loads user configuration for high-weight tables and procedures.
 * 
 * @param filePath Path to configuration file
 * @return Map of item name → weight
 * @throws BizException if file is malformed
 */
Map<String, BigDecimal> loadHighWeightConfiguration(String filePath) throws BizException;
```

**Input File Format: high-weight-config.json**

```json
{
  "highWeightTables": [
    {
      "tableName": "customer_orders",
      "weight": 20.0,
      "schema": "public"
    },
    {
      "tableName": "transaction_history",
      "weight": 20.0,
      "schema": "public"
    }
  ],
  "highWeightProcedures": [
    {
      "procedureName": "process_payment",
      "weight": 20.0,
      "schema": "public"
    },
    {
      "procedureName": "calculate_interest",
      "weight": 20.0,
      "schema": "public"
    }
  ]
}
```

### Method: getLoadingStatus

```java
/**
 * Returns loading status of configuration files.
 * 
 * @return ConfigurationStatus with flags and error messages
 */
ConfigurationStatus getLoadingStatus();
```

**Output: ConfigurationStatus**

```java
{
  "builtinFunctionsLoaded": true,
  "builtinFunctionsCount": 1350,
  "builtinFunctionsError": null,
  "hintKnowledgeBaseLoaded": true,
  "hintKnowledgeBaseCount": 87,
  "hintKnowledgeBaseError": null,
  "highWeightConfigurationLoaded": false,
  "highWeightConfigurationError": "File not found: /config/high-weight-config.json (using defaults)"
}
```

---

## API: ExportService

Exports analysis results to JSON and Excel formats.

### Method: exportToJson

```java
/**
 * Exports analysis results to JSON file.
 * 
 * @param results Analysis results to export
 * @param outputPath Output file path (.json)
 * @param prettyPrint Whether to format JSON with indentation
 * @throws BizException if file write fails
 */
void exportToJson(List<AnalysisResult> results, String outputPath, boolean prettyPrint) throws BizException;
```

**Output Format**

```json
[
  {
    "identifier": "my_package:process_order",
    "objectName": "process_order",
    "objectType": "STORED_PROCEDURE",
    "baseScore": 45.5,
    "loopComplexity": 30.0,
    "callComplexity": 15.0,
    "transactionComplexity": 10.0,
    "dynamicSqlComplexity": 0.0,
    "cursorComplexity": 10.0,
    "hintComplexity": 6.0,
    "highWeightPenalty": 40.0,
    "totalScore": 156.5,
    "highWeightItems": [
      {
        "itemName": "customer_orders",
        "itemType": "TABLE",
        "customWeight": 20.0,
        "schema": "public"
      }
    ],
    "warnings": [
      "Deep loop nesting detected (4 levels)",
      "Multiple autonomous transactions found"
    ],
    "errors": [],
    "timestamp": "2026-01-20T15:30:00"
  }
]
```

### Method: exportToExcel

```java
/**
 * Exports analysis results to Excel file with enhanced columns.
 * 
 * @param results Analysis results to export
 * @param outputPath Output file path (.xlsx)
 * @throws BizException if file generation fails
 */
void exportToExcel(List<AnalysisResult> results, String outputPath) throws BizException;
```

**Output Columns**

| Column | Description | Example |
|---------|-------------|---------|
| Identifier | Unique identifier (file:procedure) | my_package:process_order |
| Object Name | Procedure/SQL statement name | process_order |
| Object Type | STORED_PROCEDURE / FUNCTION / SQL_STATEMENT | STORED_PROCEDURE |
| Base Score | SQL metrics complexity | 45.5 |
| Loop Complexity | Loop structure complexity | 30.0 |
| Call Complexity | Procedure call complexity | 15.0 |
| Transaction Complexity | Transaction control complexity | 10.0 |
| Dynamic SQL Complexity | Dynamic SQL complexity | 0.0 |
| Cursor Complexity | Cursor operation complexity | 10.0 |
| Hint Complexity | SQL hint complexity | 6.0 |
| High-Weight Penalty | Penalty for critical items | 40.0 |
| Total Score | Overall complexity | 156.5 |
| Table Count | Number of tables referenced | 8 |
| Join Count | Number of JOIN operations | 5 |
| Subquery Count | Number of subqueries | 3 |
| Loop Count | Number of loops | 6 |
| Max Loop Nesting | Maximum loop nesting depth | 4 |
| Explicit Calls | Number of explicit CALL statements | 3 |
| Implicit Calls | Number of implicit function calls | 8 |
| Internal Calls | Calls to same package procedures | 2 |
| External Calls | Calls to other packages/schemas | 6 |
| Transaction Count | Number of transaction controls | 4 |
| Dynamic SQL Count | Number of dynamic SQL statements | 0 |
| Cursor Count | Number of cursor operations | 3 |
| High-Weight Tables | Comma-separated high-weight table names | customer_orders |
| High-Weight Procedures | Comma-separated high-weight procedure names | process_payment |
| Built-In Functions Filtered | Count of filtered built-in functions | 12 |
| Warnings | Semicolon-separated warnings | Deep loop nesting;Multiple autonomous transactions |
| Errors | Semicolon-separated errors | (empty if none) |

### Method: exportBatchReport

```java
/**
 * Exports batch analysis report to Excel.
 * 
 * @param batchReport Complete batch report
 * @param outputPath Output file path (.xlsx)
 * @throws BizException if file generation fails
 */
void exportBatchReport(BatchReport batchReport, String outputPath) throws BizException;
```

**Output Columns**

All columns from `exportToExcel` plus:

| Column | Description | Example |
|---------|-------------|---------|
| Archive Name | ZIP filename | codebase_audit.zip |
| Files Processed | Number of SQL files analyzed | 87 |
| Files Failed | Number of files with parsing errors | 3 |
| Total Procedures | Total procedures in batch | 45 |
| Average Complexity | Mean complexity score | 125.4 |
| Max Complexity | Highest complexity score | 567.8 |
| Top 10% Procedures | Names of most complex procedures | process_large_order, calculate_monthly_report, ... |

---

## Common Error Response Format

All services throw `BizException` with standardized response:

```json
{
  "code": 50001,
  "msg": "SQL statement is malformed and cannot be parsed",
  "data": {
    "sqlCode": "SELECT * FROM",
    "errorPosition": 14,
    "errorType": "INCOMPLETE_CLAUSE"
  }
}
```

---

## Validation Rules

All input DTOs use JSR-303 annotations:

```java
public class AnalysisOptions {
    @Size(max=255, message="Built-in function name too long")
    private Set<String> builtinFunctions;
    
    @Size(max=100, message="Too many high-weight tables configured")
    private Map<String, BigDecimal> highWeightTables;
    
    @NotNull(message="Options cannot be null")
    private Boolean validateHints = true;
}
```

---

## Performance SLA

| Operation | Target | Maximum Tolerance |
|-----------|--------|------------------|
| Single SQL analysis | <5s | <10s |
| Stored procedure (<5K lines) | <30s | <60s |
| Batch (200 files, ZIP) | <2m | <5m |
| Configuration file load | <1s | <5s |
| JSON export | <1s for 100 results | <5s |
| Excel export | <3s for 100 results | <10s |

---

## Security Considerations

- All file paths validated to prevent directory traversal
- Maximum file size limits enforced (ZIP: 100MB, SQL: 1MB)
- No SQL injection: Tool analyzes SQL but does not execute it
- Input sanitization: Remove comments and escape special characters before processing

---

## Versioning

- API version: 1.0.0
- Breaking changes: Increment major version
- Non-breaking additions: Increment minor version
- Bug fixes: Increment patch version
