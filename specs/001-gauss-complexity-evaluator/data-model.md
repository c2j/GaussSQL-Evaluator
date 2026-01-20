# Data Model: GaussDB Stored Procedure Complexity Evaluator

**Feature**: [spec.md](./spec.md)
**Date**: 2026-01-20

## Entity Overview

This data model defines the domain entities for SQL and stored procedure complexity analysis. All entities follow JSR-303 validation standards and include clear field definitions.

---

## Entity 1: SqlStatement

Represents a single SQL query or DML statement with its complexity metrics.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `sourceCode` | String | @NotBlank, @Size(max=50000) | Original SQL source code |
| `statementType` | String | @NotBlank, @Pattern(regexp="^(SELECT|INSERT|UPDATE|DELETE|MERGE|CREATE|ALTER|DROP)$") | Type of SQL statement |
| `tableCount` | Integer | @Min(0) | Number of distinct physical tables referenced |
| `joinCount` | Integer | @Min(0) | Number of explicit JOIN operations |
| `whereConditionCount` | Integer | @Min(0) | Number of conditions in WHERE clause |
| `subqueryCount` | Integer | @Min(0) | Number of nested SELECT statements |
| `aggregateFunctionCount` | Integer | @Min(0) | Number of COUNT, SUM, AVG, MAX, MIN functions |
| `caseExpressionCount` | Integer | @Min(0) | Number of CASE...WHEN structures |
| `setOperationCount` | Integer | @Min(0) | Number of UNION, INTERSECT, MINUS operations |
| `hasGroupBy` | Boolean | - | True if GROUP BY clause present |
| `hasOrderBy` | Boolean | - | True if ORDER BY clause present |
| `hintCount` | Integer | @Min(0) | Total number of SQL hints found |
| `validHints` | List<String> | - | List of valid hint names (from knowledge base) |
| `invalidHints` | List<InvalidHint> | - | Invalid hints with error details |
| `dmlMultiplier` | BigDecimal | @DecimalMin("1.0"), @DecimalMax("2.0") | DML-specific weight multiplier (1.0-2.0) |
| `complexityScore` | BigDecimal | @DecimalMin("0.0") | Calculated overall complexity score |
| `referencedTables` | List<String> | - | List of table names (deduplicated) |

### Validation Rules

- `dmlMultiplier` must be 1.0 (INSERT), 1.2 (UPDATE), 1.1 (DELETE), or 1.5 (MERGE) when statementType is DML
- `complexityScore` = Σ(metrics × weights) × `dmlMultiplier`

---

## Entity 2: InvalidHint

Represents an invalid SQL hint with error information.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `hintText` | String | @NotBlank | The invalid hint content |
| `position` | Integer | @Min(0) | Character position in statement |
| `errorType` | String | @NotBlank | Error category (UNKNOWN_HINT, MISSPELLED_HINT, SYNTAX_ERROR) |
| `errorMessage` | String | @Size(max=500) | Human-readable error description |

---

## Entity 3: StoredProcedure

Represents a complete stored procedure or function with comprehensive complexity analysis.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `name` | String | @NotBlank, @Size(max=255) | Procedure/function name |
| `parameters` | List<ProcedureParameter> | - | Input/output parameters |
| `bodyCode` | String | @NotBlank | Complete procedure body source |
| `lineCount` | Integer | @Min(1) | Effective lines of code (excluding comments) |
| `loopCount` | Integer | @Min(0) | Total FOR, WHILE, LOOP constructs |
| `maxLoopNestingDepth` | Integer | @Min(0) | Maximum nesting level of loops |
| `procedureCalls` | List<ProcedureCall> | - | All procedure/function calls within body |
| `cursorOperations` | List<CursorOperation> | - | All cursor-related operations |
| `transactionControls` | List<TransactionControl> | - | All transaction control statements |
| `dynamicSqlStatements` | List<DynamicSqlStatement> | - | All EXECUTE IMMEDIATE/OPEN...FOR statements |
| `dmlStatements` | List<SqlStatement> | - | DML statements with full analysis |
| `totalComplexityScore` | BigDecimal | @DecimalMin("0.0") | Overall complexity score including all factors |
| `isAutonomousTransaction` | Boolean | - | True if uses PRAGMA AUTONOMOUS_TRANSACTION |

### Validation Rules

- `maxLoopNestingDepth` ≥ 0, with extra weight = (depth - 1) × 3.0
- `totalComplexityScore` includes all structural, call, transaction, dynamic SQL, cursor complexities

---

## Entity 4: ProcedureParameter

Represents a stored procedure parameter.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `name` | String | @NotBlank, @Size(max=255) | Parameter name |
| `dataType` | String | @NotBlank | SQL data type (e.g., VARCHAR, INTEGER, RECORD) |
| `mode` | String | @Pattern(regexp="^(IN|OUT|INOUT)$") | Parameter mode |
| `defaultValue` | String | @Size(max=500) | Default value if specified |

---

## Entity 5: ProcedureCall

Represents a call to another procedure or function with classification.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `targetName` | String | @NotBlank, @Size(max=255) | Called procedure/function name |
| `callType` | String | @Pattern(regexp="^(EXPLICIT|IMPLICIT)$") | EXPLICIT (CALL/EXECUTE IMMEDIATE) or IMPLICIT (expression) |
| `scope` | String | @Pattern(regexp="^(INTERNAL|EXTERNAL|UNKNOWN)$") | INTERNAL (same package), EXTERNAL (different package/schema), UNKNOWN (cannot determine) |
| `isWithinLoop` | Boolean | - | True if call occurs inside any loop |
| `isBuiltInFunction` | Boolean | - | True if matched in built-in functions database |
| `lineNumber` | Integer | @Min(1) | Source line number where call appears |
| `isDefinedInZip` | Boolean | - | For batch mode: true if target defined elsewhere in ZIP |

### Validation Rules

- `isBuiltInFunction` = true when `targetName` matches entry in gaussdb_functions.json
- Built-in function calls are excluded from custom function call count

---

## Entity 6: CursorOperation

Represents cursor-related activity in a stored procedure.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `cursorName` | String | @Size(max=255) | Name of the cursor (empty if anonymous) |
| `operationType` | String | @Pattern(regexp="^(DECLARATION|OPEN|FETCH|CLOSE|FOR_IN_LOOP)$") | Type of cursor operation |
| `nestingLevel` | Integer | @Min(0) | Nesting depth of this cursor context |
| `lineNumber` | Integer | @Min(1) | Source line number |

### Validation Rules

- Cursor types:
  - `DECLARATION`: CURSOR my_cursor IS SELECT... or my_cursor SYS_REFCURSOR
  - `OPEN`: OPEN my_cursor
  - `FETCH`: FETCH my_cursor INTO...
  - `FOR_IN_LOOP`: FOR rec IN my_cursor LOOP

---

## Entity 7: TransactionControl

Represents transaction management statements.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `controlType` | String | @Pattern(regexp="^(COMMIT|ROLLBACK|SAVEPOINT|START_TRANSACTION)$") | Type of transaction control |
| `nestingLevel` | Integer | @Min(0) | Current transaction nesting depth |
| `isSubtransaction` | Boolean | - | True if SAVEPOINT or EXCEPTION block |
| `savepointName` | String | @Size(max=255) | Name if SAVEPOINT, null otherwise |
| `lineNumber` | Integer | @Min(1) | Source line number |

### Validation Rules

- Weight = 10.0 per statement + 20.0 × nesting level + 15.0 if autonomous
- `START_TRANSACTION` increments nesting, `COMMIT`/`ROLLBACK` decrements

---

## Entity 8: DynamicSqlStatement

Represents dynamically constructed SQL statements.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `sqlText` | String | @NotBlank | The dynamic SQL (partial or complete) |
| `parameterBindingCount` | Integer | @Min(0) | Number of :var or USING clause parameters |
| `nestingLevel` | Integer | @Min(0) | Dynamic SQL nesting depth |
| `lineNumber` | Integer | @Min(1) | Source line number |

### Validation Rules

- Dynamic SQL patterns: EXECUTE IMMEDIATE ... or OPEN cursor FOR '...' USING ...
- Weight = 15.0 per statement + 5.0 × binding count + 25.0 × nesting level

---

## Entity 9: Package

Represents a database package containing multiple procedures/functions.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `packageName` | String | @NotBlank, @Size(max=255) | Package name |
| `members` | List<String> | - | List of procedure/function names in package |
| `procedureCount` | Integer | @Min(0) | Total procedures in package |
| `functionCount` | Integer | @Min(0) | Total functions in package |
| `packageVariableCount` | Integer | @Min(0) | Package-level (global) variables |
| `javaStoredProcedures` | List<JavaProcedure> | - | LANGUAGE JAVA procedures |
| `totalComplexityScore` | BigDecimal | @DecimalMin("0.0") | Combined complexity of all members |

---

## Entity 10: JavaProcedure

Represents a Java-stored procedure.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `procedureName` | String | @NotBlank, @Size(max=255) | Procedure name |
| `javaClassName` | String | @NotBlank | Java class implementing procedure |
| `javaMethodName` | String | @NotBlank | Java method name |
| `typeConversionCount` | Integer | @Min(0) | Number of Java-SQL type conversions |

---

## Entity 11: HighWeightItem

Represents a user-configured high-risk database object.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `itemName` | String | @NotBlank, @Size(max=255) | Table or procedure name |
| `itemType` | String | @Pattern(regexp="^(TABLE|PROCEDURE)$") | Type of high-weight item |
| `customWeight` | BigDecimal | @DecimalMin("0.0") | User-configured weight (default 20.0) |
| `schema` | String | @Size(max=255) | Schema name if applicable |

---

## Entity 12: AnalysisResult

Complete output for a single SQL statement or stored procedure.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `identifier` | String | @NotBlank | Unique identifier (file:procedure or file:line) |
| `objectName` | String | @Size(max=255) | Procedure name or "ANONYMOUS_SQL" |
| `objectType` | String | @Pattern(regexp="^(STORED_PROCEDURE|FUNCTION|SQL_STATEMENT|PACKAGE)$") | Type of analyzed object |
| `baseScore` | BigDecimal | @DecimalMin("0.0") | Base complexity from SQL metrics |
| `loopComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from loops |
| `callComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from procedure calls |
| `transactionComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from transactions |
| `dynamicSqlComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from dynamic SQL |
| `cursorComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from cursors |
| `hintComplexity` | BigDecimal | @DecimalMin("0.0") | Complexity from hints |
| `highWeightPenalty` | BigDecimal | @DecimalMin("0.0") | Penalty for high-weight items |
| `totalScore` | BigDecimal | @DecimalMin("0.0") | Final overall complexity score |
| `highWeightItems` | List<HighWeightItem> | - | Referenced high-weight items |
| `warnings` | List<String> | - | Analysis warnings (e.g., nested loops, deep transactions) |
| `errors` | List<String> | - | Parsing errors encountered |
| `timestamp` | LocalDateTime | @NotNull | Analysis timestamp |

### Validation Rules

- `totalScore` = baseScore + loopComplexity + callComplexity + transactionComplexity + dynamicSqlComplexity + cursorComplexity + hintComplexity + highWeightPenalty
- Score calculation follows requirements document algorithm

---

## Entity 13: BatchReport

Output from processing a ZIP archive.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `archiveName` | String | @NotBlank | ZIP filename |
| `processedFiles` | Integer | @Min(0) | Number of SQL files processed |
| `failedFiles` | Integer | @Min(0) | Number of files with parsing errors |
| `analysisResults` | List<AnalysisResult> | - | All individual analysis results |
| `crossFileReferences` | Map<String, Boolean> | - | Maps procedure name → isDefinedInZip |
| `summaryStatistics` | BatchSummary | - | Overall batch statistics |
| `timestamp` | LocalDateTime | @NotNull | Analysis timestamp |

---

## Entity 14: BatchSummary

Summary statistics for batch processing.

### Fields

| Field | Type | Validation | Description |
|--------|--------|-------------|-------------|
| `totalProcedures` | Integer | @Min(0) | Total procedures analyzed |
| `totalSqlStatements` | Integer | @Min(0) | Total SQL statements analyzed |
| `averageComplexity` | BigDecimal | @DecimalMin("0.0") | Mean complexity score |
| `maxComplexity` | BigDecimal | @DecimalMin("0.0") | Highest complexity score |
| `topComplexProcedures` | List<String> | - | Names of top 10% most complex procedures |
| `totalHighWeightTables` | Integer | @Min(0) | Count of high-weight table references |
| `totalHighWeightProcedures` | Integer | @Min(0) | Count of high-weight procedure calls |
| `builtInFunctionsFiltered` | Integer | @Min(0) | Total built-in function calls filtered out |

---

## Entity Relationships

```
AnalysisResult
├─ SqlStatement (if objectType = SQL_STATEMENT)
│  ├─ InvalidHint (0..*)
│  └─ HighWeightItem (0..*)
├─ StoredProcedure (if objectType = STORED_PROCEDURE or FUNCTION)
│  ├─ ProcedureParameter (0..*)
│  ├─ ProcedureCall (0..*)
│  ├─ CursorOperation (0..*)
│  ├─ TransactionControl (0..*)
│  ├─ DynamicSqlStatement (0..*)
│  ├─ SqlStatement (0..*) [DML statements]
│  └─ HighWeightItem (0..*)
└─ Package (if objectType = PACKAGE)
   ├─ JavaProcedure (0..*)
   └─ HighWeightItem (0..*)

BatchReport
├─ AnalysisResult (1..*)
├─ BatchSummary (1)
└─ CrossFileReferences (Map)
```

## State Transitions

### Analysis Pipeline

1. **Input** → **Parsing** → **Validation** → **Scoring** → **Output**
   - Input: SQL code string
   - Parsing: ogsql library AST extraction
   - Validation: Syntax check, comment removal
   - Scoring: Apply weights, calculate totals
   - Output: AnalysisResult

2. **Batch Processing**
   - ZIP Extraction → File Iteration → Per-File Analysis → Aggregation → Report Generation
   - Parallel processing possible within technical constraints

3. **Error Handling**
   - Parse failure: Record error, continue with next statement/file
   - Validation failure: Include warning in result, continue
   - Critical error: Stop and report

## Indexing and Performance

- **Built-in Functions**: HashSet for O(1) lookup
- **High-Weight Items**: HashMap for O(1) weight retrieval
- **Hint Validation**: HashSet of valid hint names
- **Cross-File References**: Map<String, List<String>> for procedure → file locations
