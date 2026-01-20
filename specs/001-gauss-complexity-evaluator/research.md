# Research: GaussDB Stored Procedure Complexity Evaluator

**Feature**: [spec.md](./spec.md)
**Date**: 2026-01-20

## Overview

This feature implements a comprehensive GaussDB SQL and stored procedure complexity evaluator. No significant technical unknowns were identified during specification phase, allowing for direct progression to design. All requirements are clearly defined with measurable success criteria.

## Technical Decisions

### Decision 1: Core Parsing Framework

**Choice**: Use ogsql library (com.sdchat:ogsql:0.1.0-SNAPSHOT)

**Rationale**: 
- Explicitly required by the user and already integrated in pom.xml
- Presumably provides GaussDB-specific SQL parsing capabilities
- Avoids need for custom SQL parser development

**Alternatives Considered**:
- ANTLR-based custom parser: Would require significant development time and ongoing maintenance
- JSQLParser: Limited GaussDB/PL-pgSQL support
- Regular expression only: Insufficient for complex SQL syntax and nested structures

### Decision 2: Excel Export Library

**Choice**: Apache POI

**Rationale**:
- Industry-standard library for Office document generation
- Mature, well-documented, and actively maintained
- Supports both .xls and .xlsx formats
- Compatible with Java ecosystem

**Alternatives Considered**:
- EasyExcel: Newer but may have fewer features
- CSV-only format: Insufficient for complex reporting requirements

### Decision 3: JSON Serialization

**Choice**: Jackson (included via Spring Boot)

**Rationale**:
- Already included in Spring Boot dependencies
- Standard JSON handling in Java ecosystem
- Supports custom object mapping and pretty printing
- No additional dependencies needed

### Decision 4: Project Structure

**Choice**: Single Spring Boot CLI application

**Rationale**:
- Matches existing project structure from AGENTS.md
- Constitution mandates CLI application type
- Supports future REST endpoints for monitoring if needed
- Aligns with com.sdchat.gsevaluator package layout

**Alternatives Considered**:
- Web application: Overkill for core complexity evaluation needs
- Multiple projects: Not justified for single-purpose tool

### Decision 5: Configuration Management

**Choice**: application.properties with @Value/@ConfigurationProperties

**Rationale**:
- Mandated by constitution Principle V
- Supports environment profiles (dev/test/prod)
- Allows external configuration without code changes
- Standard Spring Boot pattern

**Alternatives Considered**:
- YAML: More complex syntax, constitution prefers properties
- Environment variables only: Less explicit, harder to document defaults

## Performance Considerations

From success criteria requirements:
- Individual SQL (<1000 lines): <5 seconds
- Stored procedures (<5000 lines): <30 seconds
- Large procedures (10,000+ lines): Linear scaling with file size
- Batch processing (200 files ZIP): <2 minutes
- Parsing accuracy: 95% on representative test suite

**Implementation Approach**:
- Use streaming/chunked processing for large files to avoid memory issues
- Optimize regular expression matching for keyword detection
- Pre-load built-in functions and hints into memory structures (HashMap/Set) for O(1) lookup
- Process ZIP files sequentially to minimize memory footprint
- Parallel processing within technical feasibility for batch analysis

## Integration Points

1. **ogsql Library Integration**: Primary dependency for SQL parsing
   - Research needed: API documentation and usage patterns
   - Configuration: gaussdb_functions.json, gaussdb_sql_plan_hints.json file formats

2. **Configuration File Formats**:
   - gaussdb_functions.json: 1300+ built-in functions
   - gaussdb_sql_plan_hints.json: Valid SQL hints list
   - User configuration: High-weight tables/procedures lists

3. **Export Formats**:
   - JSON: Structured output for API integration
   - Excel (.xlsx): Multi-column report with enhanced metrics

## Known Constraints

- Memory: Recommended minimum 2GB RAM for large file processing
- Hardware: Standard development hardware performance for timing targets
- Comments: Must strip all comment types before keyword matching (single-line --, multi-line /* */, nested)
- Error isolation: Single parsing failure must not interrupt batch processing

## Research Gaps (None)

All technical decisions are straightforward based on:
- Clear requirements from specification
- Existing project structure and dependencies
- Constitution guidelines
- Industry-standard Java/Spring practices

**Ready for Phase 1: Design & Contracts**
