# Architecture Decisions — BreatheESG

## Decision 1: SQLite for Development, PostgreSQL for Production

**Decision:** Use SQLite in development and PostgreSQL in production.

**Reasoning:**
- SQLite requires zero configuration and makes local development instant.
- The Django ORM abstracts the database entirely — switching is one setting change.
- For an internship prototype, SQLite is industry-standard for local testing.
- Production on Render easily provides PostgreSQL.

---

## Decision 2: Pandas for CSV Processing

**Decision:** Use Pandas to parse and validate incoming CSVs.

**Reasoning:**
- Pandas handles malformed CSVs, type coercion, and missing values gracefully.
- It provides a clean DataFrame abstraction that makes normalization logic readable.
- Enterprise CSV exports often have inconsistent whitespace, encoding issues — Pandas handles these.
- Alternatives like the built-in `csv` module would require significantly more boilerplate.

---

## Decision 3: Separate Normalizer Module

**Decision:** All normalization logic lives in `emissions/normalizer.py`.

**Reasoning:**
- Separates concerns: views handle HTTP, normalizer handles data transformation.
- Easy to unit test independently.
- New data sources can be added without touching existing code.
- In an interview, this demonstrates clean architecture thinking.

---

## Decision 4: Status-Based Workflow (not approval-step table)

**Decision:** Track record status as a field on EmissionRecord, not as a separate workflow step table.

**Reasoning:**
- For a prototype, a simple status enum (`pending → approved/rejected`) is sufficient.
- A full workflow engine (with step objects, transitions, guards) would be over-engineered for this use case.
- The AuditLog table captures history separately, so we don't lose information.

---

## Decision 5: Auto-Flagging Suspicious Records on Upload

**Decision:** Automatically flag records during ingestion if they fail sanity checks.

**Reasoning:**
- Analysts shouldn't have to manually find bad data.
- Auto-flagging brings suspicious records to the top of the review queue.
- Rules are simple and explainable: zero values, extreme values, unknown units.
- This is how enterprise ESG platforms actually work.

---

## Decision 6: Store Raw Row as JSON

**Decision:** Store the original CSV row as a JSON blob on EmissionRecord.

**Reasoning:**
- Provides complete source-of-truth traceability.
- Allows analysts to see exactly what came in from the source system.
- Enables debugging without re-uploading the original file.
- This is a standard data engineering pattern called "bronze layer" (raw) + "gold layer" (normalized).

---

## Decision 7: Multi-Tenancy via Company FK

**Decision:** Scope all records to a Company foreign key rather than a separate database per tenant.

**Reasoning:**
- Shared database with row-level isolation is simpler to operate.
- Django's ORM makes it easy to filter all queries by company_id.
- A separate DB per tenant would require dynamic database routing — unnecessary complexity for a prototype.
