---
title: "OrderFlow"
status: "in-development"
featured: true
order: 1
stack:
  - ".NET 10"
  - "CQRS · MediatR"
  - "EF Core"
  - "PostgreSQL"
  - "SQL Server"
  - "React 19"
  - "TypeScript"
  - "Redux Toolkit · RTK Query"
  - "MUI · MUI X"
  - "JWT"
  - "FluentValidation"
  - "xUnit · Testcontainers"
  - "Docker"
github: "https://github.com/JoelJPerez/OrderFlow"
image: "/projects/orderflow.png"
video:
  webm: "/projects/orderflow.webm"
  mp4: "/projects/orderflow.mp4"
en:
  tagline: "B2B multi-tenant order management SaaS with Clean Architecture and CQRS."
  challenge: "B2B distributors need a single platform where multiple companies manage products, inventory, and orders — with hard guarantees that one tenant can never see another tenant's data, stock that never oversells under concurrent orders, and analytics that don't slow down day-to-day operations."
  solution: "A multi-tenant SaaS on .NET 10 with Clean Architecture and CQRS via MediatR. Tenant isolation is enforced at the data layer with EF Core global query filters applied by convention to every tenant-scoped entity. The domain owns the business rules: an order state machine with gapless per-tenant numbering, available-to-promise inventory with reservations and optimistic concurrency on PostgreSQL xmin, and an inventory ledger where every stock change is a recorded movement. Operational data is synced incrementally and idempotently (change watermarks, MERGE and an application lock) into a SQL Server star schema protected by row-level security, which feeds the analytics endpoints for sales, top products, fulfillment lead times and inventory turnover. The React 19 + TypeScript frontend uses Redux Toolkit Query, MUI and MUI X charts, with role-aware navigation, URL-driven filters and RFC 7807 errors mapped onto form fields. The backend is covered by domain tests and integration tests against real PostgreSQL and SQL Server containers. Containerized AWS deployment with CI/CD is the next sprint."
  highlights:
    - "Two-layer tenant isolation: EF Core global query filters plus SQL Server row-level security"
    - "Incremental, idempotent PostgreSQL → SQL Server reporting sync with MERGE and watermarks"
    - "ATP inventory with reservations, an auditable movement ledger and xmin optimistic concurrency"
    - "Order state machine with gapless per-tenant numbering and role-based authorization"
    - "React 19 SPA with RTK Query, MUI X charts and server-side validation mapped to forms"
    - "130+ tests, including integration tests with Testcontainers for PostgreSQL and SQL Server"
es:
  tagline: "SaaS B2B multi-tenant de gestión de pedidos con Clean Architecture y CQRS."
  challenge: "Los distribuidores B2B necesitan una sola plataforma donde múltiples empresas gestionen productos, inventario y pedidos — con garantías estrictas de que un tenant nunca pueda ver los datos de otro, un stock que no se sobrevenda con pedidos concurrentes y analítica que no ralentice la operación diaria."
  solution: "Un SaaS multi-tenant sobre .NET 10 con Clean Architecture y CQRS vía MediatR. El aislamiento de tenants se aplica en la capa de datos con global query filters de EF Core aplicados por convención a cada entidad con alcance de tenant. El dominio concentra las reglas de negocio: una máquina de estados de pedidos con numeración correlativa sin huecos por tenant, inventario available-to-promise con reservas y concurrencia optimista sobre el xmin de PostgreSQL, y un ledger de inventario donde cada cambio de stock queda registrado como movimiento. Los datos operativos se sincronizan de forma incremental e idempotente (watermarks de cambios, MERGE y un lock de aplicación) hacia un esquema en estrella en SQL Server protegido con row-level security, que alimenta los endpoints de analítica de ventas, productos más vendidos, tiempos de entrega y rotación de inventario. El frontend en React 19 + TypeScript usa Redux Toolkit Query, MUI y gráficos de MUI X, con navegación según el rol, filtros en la URL y errores RFC 7807 mapeados a los campos del formulario. El backend está cubierto con tests de dominio y tests de integración contra contenedores reales de PostgreSQL y SQL Server. El siguiente sprint es el despliegue en AWS con contenedores y CI/CD."
  highlights:
    - "Aislamiento de tenants en dos capas: global query filters de EF Core y row-level security en SQL Server"
    - "Sincronización incremental e idempotente de PostgreSQL a SQL Server con MERGE y watermarks"
    - "Inventario ATP con reservas, ledger de movimientos auditable y concurrencia optimista con xmin"
    - "Máquina de estados de pedidos con numeración sin huecos por tenant y autorización por roles"
    - "SPA en React 19 con RTK Query, gráficos de MUI X y validación del servidor mapeada a formularios"
    - "Más de 130 tests, incluidos tests de integración con Testcontainers para PostgreSQL y SQL Server"
---

OrderFlow is the flagship project of this portfolio: an order management SaaS designed the way a real B2B product would be — multi-tenant from the first migration, not as an afterthought.
