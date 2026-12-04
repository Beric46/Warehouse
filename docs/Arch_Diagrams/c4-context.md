# C4 Level 1 — System context

The Warehouse system is one web application for the whole warehouse. Five people use it, and each employee has one role.

The manager and the inventory clerk sit at an office computer. The manager looks after companies, warehouses, and employees. The inventory clerk looks after items, suppliers, stores, inventory, and both kinds of orders. The shipping clerk uses a tablet for routes and for shipping store orders. The warehouse worker uses a handheld on the floor: receiving, put away, finding an item or an empty slot, picking, moving stock, counting, and removing expired goods. The driver uses a phone at the store and confirms what was delivered.

When the inventory clerk sends a supplier order, the application emails that order to the address kept on the supplier. The Supplier Order Details screen can also print or download the same order as a PDF.

![System context diagram](./c4-context.png)

## Notes

- The five roles come from Feature 6. The server reads the role on every request.
- Office work is Features 1–6, 9, 11, 12, and 19–23.
- Tablet work is Features 7 and 17.
- Handheld work is Features 8, 10, 13–16, 20, and 22.
- Phone work is Feature 18.
- The supplier email is stored in Feature 4. Sending the order is Feature 11.

**Related:** [ADR-001](../adr/0001-modular-monolith.md) · [ADR-006](../adr/0006-role-based-access-control.md) · [Feature 4](../../features/feature-04-maintain-suppliers.md) · [Feature 11](../../features/feature-11-create-supplier-orders.md)
