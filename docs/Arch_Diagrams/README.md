# Architecture diagrams (C4)

These four views describe the Warehouse system as it is built: one web application, one PostgreSQL database, and an email server for supplier orders.

Five roles share that application. The manager and the inventory clerk use an office computer, the shipping clerk uses a tablet, the warehouse worker uses a handheld, and the driver uses a phone. See [ADR-001](../adr/0001-modular-monolith.md) and [ADR-002](../adr/0002-technology-stack.md).

| Level | File |
|-------|------|
| Context | [c4-context.md](./c4-context.md) |
| Container | [c4-container.md](./c4-container.md) |
| Component | [c4-component.md](./c4-component.md) — User Interface, Problem Domain, Data Management, Database |
| Deployment | [c4-deployment.md](./c4-deployment.md) |

**Related:** [ADR index](../adr/README.md)
