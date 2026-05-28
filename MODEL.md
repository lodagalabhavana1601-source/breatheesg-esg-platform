# Data Model Documentation — BreatheESG

## Overview

BreatheESG uses a relational data model designed to track ESG emissions from ingestion to analyst-approved records. The model supports multi-tenancy, full audit trails, and GHG Protocol scope classification.

---

## Entities

### 1. Company
Represents a tenant in the system. All data is scoped per company.

| Field      | Type     | Description                    |
|------------|----------|-------------------------------|
| id         | Integer  | Primary key                    |
| name       | String   | Display name (e.g., Acme Corp) |
| slug       | String   | URL-safe unique identifier     |
| created_at | DateTime | Timestamp of registration      |

---

### 2. DataSource
Tracks each CSV file upload as a distinct data source event.

| Field       | Type     | Description                          |
|-------------|----------|--------------------------------------|
| id          | Integer  | Primary key                          |
| company     | FK       | Belongs to a Company                 |
| source_type | Enum     | sap / utility / travel               |
| filename    | String   | Original file name                   |
| uploaded_at | DateTime | Upload timestamp                     |
| row_count   | Integer  | Number of rows processed             |

---

### 3. EmissionRecord
The core normalized record. One row per emission activity.

| Field            | Type     | Description                          |
|------------------|----------|--------------------------------------|
| id               | Integer  | Primary key                          |
| company          | FK       | Owner company                        |
| data_source      | FK       | Source CSV this came from            |
| scope            | Enum     | scope1 / scope2 / scope3             |
| category         | String   | Fuel type, energy type, travel mode  |
| original_value   | Float    | Raw value from CSV                   |
| original_unit    | String   | Original unit (gallons, miles, etc.) |
| normalized_value | Float    | Converted to standard unit           |
| normalized_unit  | String   | liters / kWh / km                    |
| emission_factor  | Float    | kgCO2e per normalized unit           |
| co2e_kg          | Float    | Total kg CO2 equivalent              |
| source_date      | Date     | Activity date from source            |
| source_reference | String   | Plant code / Meter ID / Employee     |
| raw_data         | JSON     | Original CSV row stored verbatim     |
| status           | Enum     | pending / approved / rejected / flagged |
| flag_reason      | String   | Auto-detected anomaly reason         |
| analyst_note     | Text     | Reviewer comments                    |
| reviewed_at      | DateTime | When analyst acted                   |
| reviewed_by      | String   | Analyst identifier                   |
| created_at       | DateTime | Record creation timestamp            |
| updated_at       | DateTime | Last modification                    |

---

### 4. AuditLog
Immutable log of every action taken on a record.

| Field        | Type     | Description                    |
|--------------|----------|-------------------------------|
| id           | Integer  | Primary key                    |
| record       | FK       | The EmissionRecord acted upon  |
| action       | Enum     | approved/rejected/flagged/uploaded |
| performed_by | String   | Analyst or system identifier   |
| note         | Text     | Optional comment               |
| timestamp    | DateTime | When the action occurred       |

---

## Scope Classification (GHG Protocol)

| Scope   | Description                          | Sources in this app    |
|---------|--------------------------------------|------------------------|
| Scope 1 | Direct emissions from owned sources  | SAP fuel/combustion    |
| Scope 2 | Indirect from purchased electricity  | Utility CSV            |
| Scope 3 | Value chain (upstream/downstream)    | Corporate travel CSV   |

---

## ER Diagram (text)

```
Company (1) ──────< DataSource (many)
Company (1) ──────< EmissionRecord (many)
DataSource (1) ───< EmissionRecord (many)
EmissionRecord (1) < AuditLog (many)
```
