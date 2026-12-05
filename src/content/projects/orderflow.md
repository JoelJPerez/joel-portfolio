---
title: "OrderFlow"
status: "shipped"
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
  - "Docker · nginx"
  - "GitHub Actions"
  - "Terraform"
  - "AWS"
github: "https://github.com/JoelJPerez/OrderFlow"
demo: "https://github.com/user-attachments/assets/d1f94197-03b0-40e8-89f2-4f6f5b2d9e65"
image: "/projects/orderflow.png"
video:
  webm: "/projects/orderflow.webm"
  mp4: "/projects/orderflow.mp4"
en:
  tagline: "B2B multi-tenant order management SaaS with Clean Architecture and CQRS, containerized with Docker and deployment-ready for AWS."
  challenge: "B2B distributors need a single platform where multiple companies manage products, inventory, and orders — with hard guarantees that one tenant can never see another tenant's data, stock that never oversells under concurrent orders, analytics that don't slow down day-to-day operations, and a delivery pipeline that proves every change before it ships."
  solution: "A multi-tenant SaaS on .NET 10 with Clean Architecture and CQRS via MediatR. Tenant isolation is enforced at the data layer with EF Core global query filters applied by convention to every tenant-scoped entity. The domain owns the business rules: an order state machine with gapless per-tenant numbering, available-to-promise inventory with reservations and optimistic concurrency on PostgreSQL xmin, and an inventory ledger where every stock change is a recorded movement. Operational data is synced incrementally and idempotently (change watermarks, MERGE and an application lock) into a SQL Server star schema protected by row-level security, which feeds the analytics endpoints for sales, top products, fulfillment lead times and inventory turnover. The React 19 + TypeScript frontend uses Redux Toolkit Query, MUI and MUI X charts, with role-aware navigation, URL-driven filters and RFC 7807 errors mapped onto form fields. Everything runs in Docker: a hardened, non-root chiseled .NET image, an nginx image that serves the SPA and proxies the API on a single origin, and a Compose stack where migrations run as a separate deployment step. GitHub Actions CI builds and tests the backend (including integration tests with Testcontainers against real PostgreSQL and SQL Server), lints and builds the frontend, smoke-tests the full Compose stack and validates the Terraform. The AWS infrastructure is defined as code with Terraform — ECR, ECS Fargate behind an ALB, RDS for PostgreSQL and SQL Server, S3 + CloudFront and Secrets Manager — validated with terraform validate, with a manual deploy workflow that authenticates through GitHub OIDC."
  highlights:
    - "Two-layer tenant isolation: EF Core global query filters plus SQL Server row-level security"
    - "Incremental, idempotent PostgreSQL → SQL Server reporting sync with MERGE and watermarks"
    - "ATP inventory with reservations, an auditable movement ledger and xmin optimistic concurrency"
    - "Order state machine with gapless per-tenant numbering and role-based authorization"
    - "React 19 SPA with RTK Query, MUI X charts and server-side validation mapped to forms"
    - "135 tests, including integration tests with Testcontainers for PostgreSQL and SQL Server"
    - "Docker images (non-root chiseled .NET, unprivileged nginx) and a Compose stack with migrations as a deployment step"
    - "GitHub Actions CI: build, tests with Testcontainers, lint, Docker smoke test and Terraform validation"
    - "AWS infrastructure as code with Terraform: ECR, ECS Fargate, RDS, S3 + CloudFront, Secrets Manager"
es:
  tagline: "SaaS B2B multi-tenant de gestión de pedidos con Clean Architecture y CQRS, en contenedores Docker y listo para desplegar en AWS."
  challenge: "Los distribuidores B2B necesitan una sola plataforma donde múltiples empresas gestionen productos, inventario y pedidos — con garantías estrictas de que un tenant nunca pueda ver los datos de otro, un stock que no se sobrevenda con pedidos concurrentes, analítica que no ralentice la operación diaria y un pipeline de entrega que valide cada cambio antes de publicarlo."
  solution: "Un SaaS multi-tenant sobre .NET 10 con Clean Architecture y CQRS vía MediatR. El aislamiento de tenants se aplica en la capa de datos con global query filters de EF Core aplicados por convención a cada entidad con alcance de tenant. El dominio concentra las reglas de negocio: una máquina de estados de pedidos con numeración correlativa sin huecos por tenant, inventario available-to-promise con reservas y concurrencia optimista sobre el xmin de PostgreSQL, y un ledger de inventario donde cada cambio de stock queda registrado como movimiento. Los datos operativos se sincronizan de forma incremental e idempotente (watermarks de cambios, MERGE y un lock de aplicación) hacia un esquema en estrella en SQL Server protegido con row-level security, que alimenta los endpoints de analítica de ventas, productos más vendidos, tiempos de entrega y rotación de inventario. El frontend en React 19 + TypeScript usa Redux Toolkit Query, MUI y gráficos de MUI X, con navegación según el rol, filtros en la URL y errores RFC 7807 mapeados a los campos del formulario. Todo corre en Docker: una imagen .NET chiseled endurecida y sin root, una imagen nginx que sirve la SPA y hace de proxy de la API en un solo origen, y un stack de Compose donde las migraciones se ejecutan como un paso de despliegue aparte. El CI con GitHub Actions compila y prueba el backend (incluidos tests de integración con Testcontainers contra PostgreSQL y SQL Server reales), ejecuta el lint y el build del frontend, hace un smoke test del stack completo en Compose y valida el Terraform. La infraestructura de AWS está definida como código con Terraform — ECR, ECS Fargate detrás de un ALB, RDS para PostgreSQL y SQL Server, S3 + CloudFront y Secrets Manager — validada con terraform validate, con un workflow de despliegue manual que se autentica mediante GitHub OIDC."
  highlights:
    - "Aislamiento de tenants en dos capas: global query filters de EF Core y row-level security en SQL Server"
    - "Sincronización incremental e idempotente de PostgreSQL a SQL Server con MERGE y watermarks"
    - "Inventario ATP con reservas, ledger de movimientos auditable y concurrencia optimista con xmin"
    - "Máquina de estados de pedidos con numeración sin huecos por tenant y autorización por roles"
    - "SPA en React 19 con RTK Query, gráficos de MUI X y validación del servidor mapeada a formularios"
    - "135 tests, incluidos tests de integración con Testcontainers para PostgreSQL y SQL Server"
    - "Imágenes Docker (.NET chiseled sin root, nginx sin privilegios) y un stack de Compose con las migraciones como paso de despliegue"
    - "CI con GitHub Actions: build, tests con Testcontainers, lint, smoke test en Docker y validación de Terraform"
    - "Infraestructura de AWS como código con Terraform: ECR, ECS Fargate, RDS, S3 + CloudFront, Secrets Manager"
---

OrderFlow is the flagship project of this portfolio: an order management SaaS designed the way a real B2B product would be — multi-tenant from the first migration, not as an afterthought.
