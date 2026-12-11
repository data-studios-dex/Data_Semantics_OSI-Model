# Overall Validation Summary

| Metric | Score (%) |
|---------|-----------|
| Overall Validation Score | 91.67 |
| Accuracy Score | 95.00 |
| Efficiency Score | 85.00 |
| Completeness Score | 95.00 |
| Overall Status | PASS WITH WARNINGS |

**Scoring Methodology:**
- PASS threshold: ≥90% overall score with no High-severity issues
- PASS WITH WARNINGS threshold: ≥80% overall score with no High-severity issues
- FAIL threshold: <80% overall score or any High-severity issue present
- Overall score calculated as simple average of three category scores

---

# Completeness Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|-----------------|
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for audit_event.audit_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for baseline_record.baseline_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for completion_gate.gate_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for impact_record.impact_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for mod_record.mod_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for product.product_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for subtask.subtask_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | PRIMARY KEY constraint not explicitly documented in glossary for task_record.task_id | Add explicit PRIMARY KEY constraint documentation in glossary to match semantic model declaration |
| Low | Constraint Documentation | FOREIGN KEY constraint not explicitly documented in glossary for completion_gate.task_id | Add explicit FOREIGN KEY constraint documentation in glossary to match semantic model relationship declaration |
| Low | Constraint Documentation | FOREIGN KEY constraint not explicitly documented in glossary for impact_record.mod_id | Add explicit FOREIGN KEY constraint documentation in glossary to match semantic model relationship declaration |
| Low | Constraint Documentation | FOREIGN KEY constraint not explicitly documented in glossary for subtask.task_id | Add explicit FOREIGN KEY constraint documentation in glossary to match semantic model relationship declaration |
| Low | Constraint Documentation | FOREIGN KEY constraint not explicitly documented in glossary for task_record.mod_id | Add explicit FOREIGN KEY constraint documentation in glossary to match semantic model relationship declaration |

---

# Accuracy Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|-----------------|
| Medium | Type Consistency | Type mismatch for product.product_id: glossary declares NVARCHAR(2147483647) but semantic model declares NVARCHAR(MAX) | Standardize type declaration to use consistent notation (prefer NVARCHAR(MAX) for clarity) |
| Medium | Type Consistency | Type mismatch for product.name: glossary declares NVARCHAR(2147483647) but semantic model declares NVARCHAR(MAX) | Standardize type declaration to use consistent notation (prefer NVARCHAR(MAX) for clarity) |
| Medium | Type Consistency | Type mismatch for product.category: glossary declares NVARCHAR(2147483647) but semantic model declares NVARCHAR(MAX) | Standardize type declaration to use consistent notation (prefer NVARCHAR(MAX) for clarity) |
| Medium | Type Consistency | Type mismatch for product.origin: glossary declares NVARCHAR(2147483647) but semantic model declares NVARCHAR(MAX) | Standardize type declaration to use consistent notation (prefer NVARCHAR(MAX) for clarity) |
| Medium | Type Consistency | Type mismatch for product.supplier_id: glossary declares NVARCHAR(2147483647) but semantic model declares NVARCHAR(MAX) | Standardize type declaration to use consistent notation (prefer NVARCHAR(MAX) for clarity) |
| Low | Type Precision | Type precision mismatch for audit_event.event_ts: glossary declares DATETIME(23,3) but semantic model declares DATETIME without precision | Add explicit precision specification to semantic model DATETIME declarations for consistency |
| Low | Type Precision | Type precision mismatch for mod_record.created_date: glossary declares DATETIME(23,3) but semantic model declares DATETIME without precision | Add explicit precision specification to semantic model DATETIME declarations for consistency |
| Low | Type Precision | Type precision mismatch for mod_record.updated_date: glossary declares DATETIME(23,3) but semantic model declares DATETIME without precision | Add explicit precision specification to semantic model DATETIME declarations for consistency |
| Low | Type Precision | Type precision mismatch for task_record.created_date: glossary declares DATETIME(23,3) but semantic model declares DATETIME without precision | Add explicit precision specification to semantic model DATETIME declarations for consistency |
| Low | Type Precision | Type precision mismatch for task_record.updated_date: glossary declares DATETIME(23,3) but semantic model declares DATETIME without precision | Add explicit precision specification to semantic model DATETIME declarations for consistency |

---

# Efficiency Assessment

| Severity | Area | Issue | Recommendation |
|----------|------|-------|-----------------|
| Low | Redundant Metadata | Repeated "Identifier for" pattern in descriptions across multiple primary key fields | Consider creating a standard description template or reference for primary key fields to reduce verbatim repetition |
| Low | Redundant Metadata | Repeated "Identifier of the related" pattern in descriptions across multiple foreign key fields | Consider creating a standard description template or reference for foreign key fields to reduce verbatim repetition |
| Medium | Structural Efficiency | Multiple similar count metrics (total_products, total_modifications, total_tasks, etc.) follow identical pattern | Consider creating a reusable metric template or parameterized function for simple count metrics to improve maintainability |
| Medium | Structural Efficiency | Multiple similar percentage metrics (organic_product_percentage, completion_gate_check_rate, impact_selection_rate) use identical CASE/SUM pattern | Consider creating a reusable metric template for boolean percentage calculations to reduce code duplication |
| Low | Structural Efficiency | Multiple "by category/status/type" metrics follow identical GROUP BY pattern | Consider documenting a standard pattern or creating a metric generation framework for dimensional aggregations |
| Low | Optimization Opportunity | Several metrics use NULLIF(COUNT(...), 0) for division safety which could be standardized | Document or implement a standard safe division function to ensure consistent null handling across all metrics |