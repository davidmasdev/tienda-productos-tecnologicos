# Online Tech Store

An online shop for technology products, built by a team of 7 students for a university web development course
(April–May 2024). Customers browse products by category, rate them, fill a shopping cart and place orders;
administrators manage products, orders and users and see sales statistics.

**C# · ASP.NET Web Forms (.NET Framework 4.7.2) · SQL Server · ADO.NET**

## Architecture

The solution (`hada-grupo.sln`) has two projects:

- `Library/`: business entities (`EN*` classes) and their data-access classes (`CAD*`), which talk to SQL Server
  through ADO.NET with parameterised queries.
- `FrontEnd/`: the Web Forms site: a master page plus 17 pages (shop, product detail, categories, cart, orders,
  login and sign-up, testimonials, contact, statistics and the admin pages).

The database has 17 tables. `crear_db.sql` creates them and `Esquema_ERR.pdf` shows the entity-relationship diagram.

## Features

- Public area: product catalogue with stock, categories, ratings and testimonials, sign-up and login.
- Customers: a shopping cart that persists between sessions, orders and order history, product reviews (1 to 5).
- Administrators: add and edit products, manage orders and users, sales statistics (top products, top customers,
  orders per province).
- Popularity ranking to sort products, and a support form for customers.

## Running it

You need Windows, Visual Studio with the ASP.NET workload and SQL Server LocalDB.

1. Open `hada-grupo.sln` in Visual Studio.
2. Create the database by running `crear_db.sql` against `(LocalDB)\MSSQLLocalDB` (the connection string is in
   `FrontEnd/Web.config`).
3. Set `FrontEnd` as the startup project and run it.

Test accounts:

| Role | Email | Password |
|---|---|---|
| Administrator | admin@ua.es | 1234 |
| Customer | user@ua.es | 1234 |

## Team and contributions

| Member | Main work |
|---|---|
| David Mas Almendros | Site layout and style guide (`Estilos_web.pdf`); cart entities and data access (`Carrito`, `LinCarr`, `CarritoDe`); cart page (add, remove, change quantities); purchase confirmation; syncing the session cart with the database so it survives between sessions |
| Emiliano Dovao Marcovich | Master page and user session handling, shop home page, statistics, promotions and reports |
| Saúl Conejo Mínguez | Product, category and rating entities, contact page, order administration, database design and seed data |
| Lucas Alberola Pastor | User and testimonial entities, user administration, user profile page, database configuration |
| Elías Iborra Pérez | Address and locker entities, login and sign-up, add-product page, product reviews |
| Daniel Alarcón Mena | Order and order-line entities, testimonials page, product listing pages |
| Abdelatif Boussaid | Rating entities, orders page, categories page |

Each member worked on a feature branch that was merged into `develop`.

## What we learned

- The cart for visitors who are not logged in took the longest to get right.
- New features halfway through forced us to change the data model, and the data-access code with it.
- Working in parallel on separate branches and merging into `develop` was the biggest lesson of the project.
