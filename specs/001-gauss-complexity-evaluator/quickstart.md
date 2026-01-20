# Quickstart Guide: GaussDB Stored Procedure Complexity Evaluator

**Feature**: [spec.md](./spec.md)
**Date**: 2026-01-20

## Overview

The GaussDB Complexity Evaluator analyzes SQL statements and stored procedures to calculate complexity scores based on various metrics including structure, control flow, and database-specific patterns. This guide demonstrates core functionality for users.

## Prerequisites

- Java 17 or higher installed
- Application built and packaged: `mvn clean package`
- Configuration files prepared (optional but recommended):
  - `gaussdb_functions.json`: Built-in function definitions
  - `gaussdb_sql_plan_hints.json`: Valid SQL hints
  - `high-weight-config.json`: Custom high-weight tables/procedures

---

## Quick Start 1: Analyze a Single SQL Statement

### Step 1: Create SQL Input File

Create a file `my_query.sql`:

```sql
/*+ HASH_JOIN(customer_orders) */
SELECT 
    c.customer_id,
    c.customer_name,
    COUNT(o.order_id) as order_count
FROM 
    customers c
    LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE 
    o.order_date >= '2026-01-01'
GROUP BY 
    c.customer_id, c.customer_name
ORDER BY 
    order_count DESC
LIMIT 100;
```

### Step 2: Analyze the SQL Statement

Run the application with SQL file:

```bash
java -jar target/gsevaluator-0.0.1-SNAPSHOT-bin.jar analyze \
  --input my_query.sql \
  --output result.json \
  --format json
```

### Step 3: View Results

The result.json file contains:

```json
{
  "identifier": "my_query.sql:1",
  "objectName": "ANONYMOUS_SQL",
  "objectType": "SQL_STATEMENT",
  "baseScore": 9.5,
  "tableCount": 2,
  "joinCount": 1,
  "subqueryCount": 0,
  "aggregateFunctionCount": 1,
  "hasGroupBy": true,
  "hasOrderBy": true,
  "hintCount": 1,
  "validHints": ["HASH_JOIN"],
  "invalidHints": [],
  "complexityScore": 9.5,
  "warnings": [],
  "errors": [],
  "timestamp": "2026-01-20T15:30:00"
}
```

---

## Quick Start 2: Analyze a Stored Procedure

### Step 1: Create Stored Procedure File

Create a file `process_order.sql`:

```sql
CREATE OR REPLACE PROCEDURE process_order(p_order_id IN INTEGER)
LANGUAGE plpgsql
AS $$
DECLARE
    v_total DECIMAL(10,2);
    v_status VARCHAR(50);
    CURSOR order_cursor IS SELECT * FROM orders WHERE order_id = p_order_id;
BEGIN
    -- Process order items in a loop
    FOR item_record IN SELECT * FROM order_items WHERE order_id = p_order_id LOOP
        -- Nested cursor operation
        OPEN order_cursor;
        FETCH order_cursor INTO v_total, v_status;
        
        -- Call another procedure
        CALL update_inventory(item_record.product_id);
        
        -- Commit transaction
        COMMIT;
    END LOOP;
    
    -- Close cursor
    CLOSE order_cursor;
END;
$$;
```

### Step 2: Analyze the Procedure

```bash
java -jar target/gsevaluator-0.0.1-SNAPSHOT-bin.jar analyze \
  --input process_order.sql \
  --output result.json \
  --format json \
  --config ./config/
```

### Step 3: View Complexity Metrics

Result highlights key complexity factors:

```json
{
  "identifier": "process_order.sql:1",
  "objectName": "process_order",
  "objectType": "STORED_PROCEDURE",
  "baseScore": 0.0,
  "loopCount": 1,
  "maxLoopNestingDepth": 1,
  "loopComplexity": 15.0,
  "procedureCalls": [
    {
      "targetName": "update_inventory",
      "callType": "EXPLICIT",
      "scope": "EXTERNAL",
      "isWithinLoop": true,
      "isBuiltInFunction": false
    }
  ],
  "callComplexity": 10.0,
  "cursorOperations": [
    {
      "cursorName": "order_cursor",
      "operationType": "DECLARATION",
      "nestingLevel": 0
    },
    {
      "cursorName": "order_cursor",
      "operationType": "OPEN",
      "nestingLevel": 1
    },
    {
      "cursorName": "order_cursor",
      "operationType": "FETCH",
      "nestingLevel": 1
    },
    {
      "cursorName": "order_cursor",
      "operationType": "CLOSE",
      "nestingLevel": 1
    }
  ],
  "cursorComplexity": 50.0,
  "transactionControls": [
    {
      "controlType": "COMMIT",
      "nestingLevel": 1,
      "lineNumber": 15
    }
  ],
  "transactionComplexity": 10.0,
  "totalScore": 85.0,
  "warnings": [
    "Commit inside loop detected (potential issue)",
    "Cursor opened but not explicitly closed in all paths"
  ]
}
```

---

## Quick Start 3: Batch Analyze SQL Files

### Step 1: Prepare ZIP Archive

Create a ZIP file with multiple SQL files:

```bash
# Create directory structure
mkdir -p sql_files
echo "SELECT * FROM customers;" > sql_files/customers.sql
echo "SELECT * FROM orders;" > sql_files/orders.sql
echo "CREATE PROCEDURE test_proc() AS BEGIN END;" > sql_files/test_proc.sql

# Create ZIP
zip -r codebase.zip sql_files/
```

### Step 2: Run Batch Analysis

```bash
java -jar target/gsevaluator-0.0.1-SNAPSHOT-bin.jar batch \
  --input codebase.zip \
  --output batch_report.xlsx \
  --format excel
```

### Step 3: Review Excel Report

Open `batch_report.xlsx` in Microsoft Excel or Google Sheets to see:

- **Summary sheet**: Overall statistics (total procedures, average complexity, top 10% complex)
- **Details sheet**: Per-procedure complexity with all metrics
- **High-Weight items sheet**: Tables and procedures with custom weights applied
- **Errors sheet**: Any parsing failures with details

---

## Configuration Files

### Built-in Functions (gaussdb_functions.json)

Define GaussDB built-in functions to filter from custom function counts:

```json
{
  "functions": [
    {
      "name": "ABS",
      "category": "Mathematical"
    },
    {
      "name": "TO_CHAR",
      "category": "Conversion"
    },
    {
      "name": "GS_INDEX_ADVISE",
      "category": "Database"
    }
  ]
}
```

### SQL Hints (gaussdb_sql_plan_hints.json)

Define valid SQL hints for validation:

```json
{
  "hints": [
    {
      "name": "HASH_JOIN",
      "category": "Join Method"
    },
    {
      "name": "PARALLEL",
      "category": "Execution"
    }
  ]
}
```

### High-Weight Configuration (high-weight-config.json)

Mark critical tables and procedures with higher weights:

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
    }
  ]
}
```

Place configuration files in a directory (e.g., `./config/`) and use `--config ./config/` when running the application.

---

## Understanding Complexity Scores

### Score Composition

The total complexity score is calculated from multiple components:

| Component | Description | Weight Example |
|-----------|-------------|----------------|
| Base Score | SQL statement metrics (tables, joins, subqueries, etc.) | 5-50 points |
| Loop Complexity | Loop structures and nesting depth | 15-100 points |
| Call Complexity | Procedure/function calls (excludes built-ins) | 10-50 points |
| Transaction Complexity | Transaction control statements | 10-100 points |
| Dynamic SQL Complexity | EXECUTE IMMEDIATE statements | 15-150 points |
| Cursor Complexity | Cursor operations and nesting | 10-80 points |
| Hint Complexity | SQL hints | 3-30 points |
| High-Weight Penalty | Custom weights for critical items | +20 per item |

### Interpreting Scores

| Score Range | Complexity Level | Recommendation |
|------------|----------------|----------------|
| 0-30 | LOW | Well-structured, minimal complexity |
| 31-80 | MEDIUM | Acceptable complexity, consider review for critical paths |
| 81-150 | HIGH | Complex, review recommended before production |
| 151+ | VERY HIGH | Requires refactoring, high maintenance risk |

---

## Common Use Cases

### Use Case 1: Code Review

Identify complex procedures during pull request review:

```bash
# Analyze modified files
java -jar gsevaluator.jar analyze --input new_procs.sql --format json

# Review complexity scores and warnings
# Flag procedures with HIGH or VERY HIGH scores
```

### Use Case 2: Technical Debt Assessment

Audit entire codebase for complexity trends:

```bash
# Batch analyze all SQL files
java -jar gsevaluator.jar batch --input codebase.zip --output report.xlsx

# Review top 10% most complex procedures
# Plan refactoring efforts for high-complexity items
```

### Use Case 3: Performance Optimization

Identify procedures with anti-patterns:

```bash
# Look for warnings in results:
# - Commit inside loops
# - Deep transaction nesting
# - Excessive dynamic SQL
# - Nested cursors

# Optimize flagged procedures
```

---

## Troubleshooting

### Issue: "Built-in functions not loaded"

**Solution**: Ensure `gaussdb_functions.json` exists in the config directory and is valid JSON.

```bash
# Validate JSON file
python -m json.tool gaussdb_functions.json

# If invalid, fix syntax errors
```

### Issue: "High complexity but no warnings"

**Explanation**: High complexity can come from legitimate complexity (many tables, joins). Use warnings to identify anti-patterns, but high score alone is not necessarily a problem.

### Issue: "Parsing failed for large file"

**Solution**: Check file is less than 1MB and has proper SQL syntax. Enable verbose logging for details:

```bash
java -jar gsevaluator.jar --verbose analyze --input large_proc.sql
```

---

## Performance Tips

1. **Use built-in function filtering**: Reduces false positives for legitimate complexity
2. **Configure high-weight items**: Tailor scores to your specific database environment
3. **Batch analyze during off-peak times**: Large ZIP processing uses significant CPU
4. **Cache built-in functions**: Application loads them once at startup
5. **Use Excel format for large batches**: Easier to review and sort by complexity

---

## Next Steps

- Read the [specification](./spec.md) for detailed requirements
- Review the [data model](./data-model.md) for entity definitions
- See the [API contracts](./contracts/analysis-api.md) for service interfaces
- Configure high-weight tables/procedures specific to your environment
- Run batch analysis on your codebase to establish complexity baseline

---

## Support

For questions or issues, refer to:
- Project documentation: `docs/`
- Configuration examples: `.specify/templates/`
- Error codes: [contracts/analysis-api.md](./contracts/analysis-api.md) error sections
