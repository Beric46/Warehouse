# C4 — Deployment

People open the Warehouse application in a browser. That browser may be on the office computer, the tablet, the handheld, or the phone, and each of those devices loads the same site.

One server runs the three server programs together with Docker Compose: the built site, the Spring Boot API, and PostgreSQL. The site is what the browser downloads. The browser then talks to the API, and the API talks to the database.

The email server is separate. When a supplier order is sent, the API hands the order PDF to that server, and the server delivers it to the email address stored on the supplier. A daily backup of the database is kept off the server.

![Deployment diagram](./c4-deployment.png)

**Related:** [ADR-002](../adr/0002-technology-stack.md) · [ADR-013](../adr/0013-docker-and-ci.md) · [Feature 4](../../features/feature-04-maintain-suppliers.md) · [Feature 11](../../features/feature-11-create-supplier-orders.md)
