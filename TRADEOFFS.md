# Tradeoffs — BreatheESG

## 1. Simplicity vs. Enterprise Features

**Chosen:** Simplicity

We do not implement JWT authentication, rate limiting, or role-based access control in this prototype.

**Why:** The assignment asks for a working prototype, not a production security system. Adding auth would require significant boilerplate (token refresh, user management) that obscures the core ESG logic. Authentication can be layered on using django-rest-framework-simplejwt in a production version.

**Cost:** Anyone with the API URL can access all data.

---

## 2. SQLite vs. PostgreSQL

**Chosen:** SQLite for dev

SQLite is a single file — no server to manage. PostgreSQL offers better concurrency, advanced types (JSONB), and full-text search.

**Cost:** SQLite doesn't support concurrent writes well. Fine for a prototype with one analyst; not for 50+ concurrent users.

---

## 3. Flat Emission Factors vs. External API

**Chosen:** Hardcoded emission factors in code

A production ESG platform would connect to live emission factor databases (UK DEFRA, EPA eGRID, IEA) which are updated annually.

**Cost:** Our factors may be slightly outdated. This is acceptable for a prototype where the architecture matters more than the exact numbers.

---

## 4. Page-Level Polling vs. WebSockets

**Chosen:** No real-time updates

The React frontend fetches data on page load and after actions. A production system might use WebSockets to push updates to multiple analysts simultaneously.

**Cost:** Two analysts reviewing simultaneously could see stale data briefly. Acceptable for a single-analyst prototype.

---

## 5. Bulk Create vs. Streaming Insert

**Chosen:** `bulk_create` after processing the full CSV

We load the entire CSV into memory via Pandas, process it, then bulk-insert into the database.

**Cost:** Very large files (100k+ rows) could cause memory issues. A production system would stream-process in chunks. For typical enterprise monthly CSVs (100-10,000 rows), bulk create is fine.

---

## 6. React SPA vs. Django Templates

**Chosen:** React SPA frontend

We chose React + Vite over Django templates for a cleaner API/UI separation and a more professional analyst dashboard experience.

**Cost:** Requires CORS configuration and separate deployment. A simpler Django templates approach would be a single deployment but would limit interactivity.
