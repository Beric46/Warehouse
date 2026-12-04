# C4 — Components

Inside the application the work is split into four parts.

The User Interface is the React screens. Problem Domain holds the warehouse rules, in six modules: Master Data (Features 1–7), Inbound (8, 10, and 11), Inventory (9, 13, 14, and 16), Outbound (12, 15, 17, and 18), Stock Control (19–22), and Reporting (23, which only reads). Data Management saves a change and its audit entry in one transaction, and one module does not write another module's tables. The database is PostgreSQL.

Problem Domain checks the role on every request. Hiding a button on a screen is not enough, because the API rejects a role that is not allowed. Problem Domain also builds the supplier-order PDF and gives it to the email server. The office screen can still print or download that file.

![Component diagram](./c4-component.png)

**Related:** [ADR-001](../adr/0001-modular-monolith.md) · [ADR-005](../adr/0005-inventory-service.md) · [ADR-006](../adr/0006-role-based-access-control.md)
