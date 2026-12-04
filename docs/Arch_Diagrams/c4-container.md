# C4 Level 2 — Containers

There is one React application. What a person sees depends on the device in their hand.

The office screens are for the manager and the inventory clerk: master data, orders, inventory, the monthly tasks, and the reports. The tablet screens are for the shipping clerk: routes and shipments. The handheld screens are for the warehouse worker, from receiving through removal of expired stock. The phone screens are for the driver: My Deliveries and Confirm Delivery.

All four views call one Spring Boot API. That API checks the signed-in employee's role before it does anything, and it is the only program that reads and writes PostgreSQL. When a supplier order is sent, the API passes the order PDF to the email server, which uses the address on the supplier record. The office screen can still print or download that PDF.

![Container diagram](./c4-container.png)

## Notes

- Office covers Features 1–6, 9, 11, 12, and 19–23.
- Tablet covers Maintain Routes and Ship Store Orders.
- Handheld covers Features 8, 10, 13–16, 20, and 22.
- Phone covers Feature 18.

**Related:** [ADR-001](../adr/0001-modular-monolith.md) · [ADR-002](../adr/0002-technology-stack.md) · [ADR-003](../adr/0003-rest-api-conventions.md) · [UI screens](../UI/README.md)
