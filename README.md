# Natural Area Database — DB Design Project

A complete database design exercise for managing information about a protected natural area, starting from a plain-text description and ending with a full SQL implementation.

## Process followed

1. **Requirements analysis** — extracted entities, attributes, and business rules from the description
2. **Conceptual design** — Entity/Relationship (E/R) schema
3. **Logical design** — restructuring and relational schema derivation
4. **Physical implementation** — full MySQL script: `CREATE TABLE`, `INSERT`, referential integrity checks via `DELETE`/`UPDATE` operations

## Stack

- SQL / MySQL
- E/R Modelling

## Contents

```
docs/
├── requirements.pdf       # Original text and analysis
├── er-schema.png          # Conceptual E/R diagram
└── relational-schema.pdf  # Logical schema

sql/
├── schema.sql             # CREATE TABLE statements
├── data.sql               # INSERT statements
└── constraints-test.sql   # DELETE/UPDATE constraint verification
```

---
