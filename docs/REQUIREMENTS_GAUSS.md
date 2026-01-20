# GaussDB 存储过程复杂度评估需求规格说明书

## 1. 引言

### 1.1 目的
本文档旨在详细定义针对 GaussDB 数据库方言的存储过程复杂度评估功能需求。该功能作为“存储过程复杂度评估器”的核心模块，通过静态代码分析技术，对 GaussDB 的 SQL 语句和存储过程进行多维度的复杂度量化，帮助开发人员和 DBA 识别高风险代码、优化系统性能。

### 1.2 范围
本需求覆盖 GaussDB 特有的 SQL 语法、存储过程结构（PL/pgSQL 兼容）、事务控制、游标操作、动态 SQL 以及内置函数的识别与过滤。

---

## 2. 功能需求

### 2.1 SQL 语句复杂度分析
系统需支持对单个 SQL 语句进行解析和复杂度评分。

#### 2.1.1 基础指标
| 指标名称 | 描述 | 权重 (Gauss) |
| :--- | :--- | :--- |
| **表数量 (Table Count)** | 语句中引用的物理表数量（去重）。 | 1.0 |
| **连接数量 (Join Count)** | 显式 JOIN 操作的数量。 | 2.0 |
| **WHERE 条件数** | WHERE 子句中的条件表达式数量。 | 1.0 |
| **子查询数量** | 嵌套 SELECT 语句的数量。 | 3.0 |
| **聚合函数数量** | 使用 COUNT, SUM, AVG, MAX, MIN 等函数的次数。 | 1.5 |
| **CASE 表达式数量** | CASE...WHEN...THEN 结构的次数。 | 1.5 |
| **集合操作数量** | UNION, UNION ALL, INTERSECT, MINUS/EXCEPT 的次数。 | 2.0 |
| **GROUP BY 子句** | 存在 GROUP BY 分组操作。 | 1.5 |
| **ORDER BY 子句** | 存在 ORDER BY 排序操作。 | 1.0 |

#### 2.1.2 特殊语句处理
*   **CREATE TABLE**: 分析包含的列定义、约束（CHECK）、计算列（GENERATED ALWAYS AS）中的函数调用。
*   **DML (INSERT/UPDATE/DELETE/MERGE)**: 针对不同类型的 DML 语句应用特定的基础权重乘数（INSERT: 1.0, UPDATE: 1.2, DELETE: 1.1, MERGE: 1.5）。
*   **动态 SQL**: 对于无法完全解析的动态 SQL 字符串，基于长度和表引用估算复杂度。

#### 2.1.3 SQL Hint (提示) 分析
系统需识别并评估 SQL 语句中的 Hint (`/*+ ... */`)，用于衡量人工干预执行计划的程度。

| 指标名称 | 描述 | 权重 |
| :--- | :--- | :--- |
| **Hint 数量** | SQL 语句中包含的 Hint 总数。 | 3.0 |
| **有效性验证** | 验证 Hint 名称是否存在于 `gaussdb_sql_plan_hints.json` 知识库中。 | - |
| **无效 Hint 统计** | 统计拼写错误或未知的 Hint 数量。 | - |
| **Hint 详情** | 记录所有 Hint 内容及无效 Hint 的错误详情（位置、错误类型）。 | - |

---

## 2.2 存储过程复杂度分析 (核心)
系统需对完整的存储过程（CREATE PROCEDURE/FUNCTION）进行深度分析。

#### 2.2.1 结构化指标
| 指标名称 | 描述 | 权重 |
| :--- | :--- | :--- |
| **循环数量 (Loop Count)** | FOR, WHILE, LOOP 结构的计数。 | 2.0 |
| **最大循环嵌套深度** | 循环嵌套的最大层级。 | 额外权重 (层级-1) * 3.0 |
| **代码行数 (Line Count)** | 存储过程的有效代码行数。 | - |

#### 2.2.2 过程调用分析 (增强特性)
系统需精确识别存储过程内部对其他过程或函数的调用，并进行分类统计。

*   **调用分类**:
    *   **显式调用 (Explicit)**: 使用 `CALL` 或 `EXECUTE IMMEDIATE` 关键字发起的调用。
    *   **隐式调用 (Implicit)**: 直接在表达式或 PL/SQL 块中使用的函数/过程调用。
    *   **内部调用 (Internal)**: 调用同一包（Package）内的其他过程（兄弟过程）。
    *   **外部调用 (External)**: 调用其他包或 Schema 下的过程。
*   **循环内调用**: 标记该调用是否发生在循环体内部（显著增加性能风险）。
*   **内置函数过滤**:
    *   加载 `gaussdb_functions.json` 配置文件（包含 1300+ GaussDB 内置函数）。
    *   在统计“自定义函数调用”和“过程调用”时，**自动剔除**匹配到的内置函数（如 `ABS`, `TO_CHAR`, `GS_INDEX_ADVISE` 等）。
    *   提供过滤结果统计：过滤掉的函数数量、保留的自定义函数数量。

#### 2.2.3 游标 (Cursor) 复杂度
针对 GaussDB 的游标操作进行专门评估。

| 指标名称 | 描述 | 权重 |
| :--- | :--- | :--- |
| **游标声明数** | 显式声明的 CURSOR 及 SYS_REFCURSOR 数量。 | 2.0 |
| **游标操作数** | OPEN, FETCH, CLOSE 及 FOR...IN CURSOR LOOP 操作次数。 | 2.0 |
| **最大游标嵌套层级** | 游标循环或打开操作的嵌套深度。 | - |

#### 2.2.4 事务 (Transaction) 复杂度
分析存储过程中的事务控制逻辑。

| 指标名称 | 描述 | 权重 |
| :--- | :--- | :--- |
| **事务控制语句数** | COMMIT, ROLLBACK, SAVEPOINT, START TRANSACTION 的总数。 | 10.0 |
| **子事务 (Subtransactions)** | 识别显式 SAVEPOINT/ROLLBACK TO 和隐式异常处理块（EXCEPTION Block）。 | - |
| **最大事务嵌套层级** | 事务或保存点的嵌套深度。 | 20.0 (每层) |
| **自治事务** | 是否使用 `PRAGMA AUTONOMOUS_TRANSACTION`。 | 15.0 |

#### 2.2.5 动态 SQL (Dynamic SQL) 复杂度
评估动态构建和执行 SQL 的风险。

| 指标名称 | 描述 | 权重 |
| :--- | :--- | :--- |
| **动态 SQL 语句数** | `EXECUTE IMMEDIATE` 和 `OPEN ... FOR` (动态) 的数量。 | 15.0 |
| **参数绑定数** | 动态 SQL 中使用绑定变量（`:var` 或 `USING` 子句）的数量。 | 5.0 |
| **动态 SQL 嵌套** | 动态 SQL 语句的嵌套层级。 | 25.0 |

#### 2.2.6 DML 语句深度分析
*   提取存储过程内部的所有 DML 语句（INSERT, UPDATE, DELETE, MERGE）。
*   对每一条 DML 语句独立进行 2.1 节所述的 SQL 复杂度评估。
*   在结果中返回 DML 语句列表及其详细指标。

---

## 2.3 包 (Package) 复杂度分析
针对 GaussDB/Oracle 风格的包结构（Package Body）进行整体评估。

*   **包概览**: 包名、包含的过程/函数总数。
*   **包级变量**: 统计包级别的全局变量数量。
*   **Java 存储过程**: 识别 `LANGUAGE JAVA` 定义的过程，统计 Java 类型转换次数。

---

## 2.4 批量处理与报告

### 2.4.1 ZIP 批量上传
*   支持上传包含多个 `.sql` 文件的 ZIP 包。
*   自动解压并遍历所有文件，识别其中的存储过程和 SQL 语句。
*   **跨文件引用检查**: 在批量处理模式下，尝试解析跨文件的过程调用关系（标记 `isDefinedInZip`）。

### 2.4.2 结果导出
支持导出为 JSON 和 Excel 格式。

*   **Excel 报告增强**:
    *   包含所有基础指标列。
    *   **新增列**: 显式/隐式调用计数、内部/外部调用计数、事务控制计数、动态 SQL 计数。
    *   **高权重统计**: 高权重表引用计数及列表、高权重过程调用计数及列表。
    *   **异常记录**: 标记解析失败的语句。

---

## 3. 配置与扩展性

### 3.1 自定义配置
系统应支持用户通过 API 或配置文件指定以下列表，以调整评估权重：
*   **高权重表 (High Weight Tables)**: 核心业务表或大表，引用时权重加倍（权重 20.0）。
*   **高权重过程 (High Weight Procedures)**: 关键路径过程，调用时权重加倍（权重 20.0）。
*   **自定义函数 (Custom Functions)**: 用户定义的函数列表，用于区分系统函数。

### 3.2 内置函数与 Hint 库
*   **内置函数库**: 维护 `gaussdb_functions.json` 文件，按类别管理 GaussDB 内置函数。
*   **Hint 知识库**: 维护 `gaussdb_sql_plan_hints.json` 文件，包含合法的 GaussDB SQL Hint 列表。
*   支持系统启动时自动加载这两个配置文件，并提供 API 查询加载状态。

---

## 4. 性能与容错

*   **异常隔离**: 单个 SQL 语句的解析失败不应中断整个存储过程或 ZIP 包的评估。系统应记录失败语句并继续处理。
*   **大文件处理**: 优化正则匹配和解析逻辑，支持处理数千行的大型存储过程。
*   **注释处理**: 在进行关键词匹配（如 CALL, COMMIT）前，必须剔除代码中的单行（`--`）和多行（`/* */`）注释，防止误判。

---

## 5. 附录：评分算法摘要

总体评分 (Overall Score) 计算公式摘要：

```
Base Score = Σ (SQL Statement Scores)
Loop Complexity = Loop Count * 15 + (Max Nesting - 1) * 20
Call Complexity = (Explicit + Implicit Calls) * 10 + (Nested Procedures * 15)
Transaction Complexity = Control Stmts * 10 + Nesting Level * 20 + Autonomous * 15
Dynamic SQL Complexity = Dynamic Stmts * 15 + Bindings * 5 + Nesting * 25
Cursor Complexity = Declarations * 10 + Operations * 5 + Nesting * 15

Total Score = Base Score * (1 + 0.1 * Statement Count) 
              + Loop Complexity 
              + Call Complexity 
              + Transaction Complexity 
              + Dynamic SQL Complexity 
              + Cursor Complexity
              + Hint Complexity
              + High Weight Penalties
```
