# Architecture

## Folder structure

```text
TechByte-Project-Laravel/
├── backend/                     # Laravel 11 app on Oracle (yajra/laravel-oci8)
│   ├── app/Http/Controllers/    # Main, Computers, Laptops, Components, Products, Cart, Favorite,
│   │                            # Search, Opinion, Complaint, Newsletter, Customer, Employee, Auth
│   ├── app/Models/              # Products, Categories, Specifications, PhotosProducts, Customers,
│   │                            # Employees, Orders, OrdersProducts, Opinions, Complaints, Sale,
│   │                            # Shipments, Newsletter
│   ├── config/oracle.php        # Oracle connection (default connection: oracle)
│   ├── database/                # migrations and seeders
│   └── scripts/                 # Oracle AQ queue workers (complaints, newsletter)
├── backend-clear-laravel/       # the same app on MySQL, Laravel 12 (production variant)
├── frontend/                    # static HTML/CSS/JS prototype
├── plsql-oracle19c/             # schema, data, procedures, tear-down scripts
├── entity-relationship-diagram/ # ERD images and table screenshots
├── docs/                        # documentation (PDF/DOCX), diagrams
├── .tools/docker/               # Dockerfile, dev and prod compose files, entrypoints, nginx
└── .github/workflows/           # deploy.yml (server), static.yml (GitHub Pages)
```

## Two backends

Both backends share controllers, models, routes and views. The differences:

| | `backend/` | `backend-clear-laravel/` |
| --- | --- | --- |
| Laravel | ^11.0 | ^12.0 |
| Default DB | `oracle` | `mysql` |
| Extra package | yajra/laravel-oci8 | none |
| PL/SQL calls | yes, e.g. `register_customer` in `AuthController`, queue code in `NewsletterController` | no |
| Used by Docker / deploy | no | yes |

## Main modules

- **Catalogue**: `ComputersController`, `LaptopsController`, `ComponentsController`, `ProductsController`, `SearchController`, `MainController` (home, FAQ, contact, sales, privacy).
- **Basket and favourites**: `CartController`, `FavoriteController`. Both live in the session; checkout validates the delivery and card form, checks stock and writes `orders` and `orders_products` rows.
- **Customer area** (`auth:customer`): `CustomerController`, `OpinionController`, `ComplaintController`, `NewsletterController`.
- **Employee area** (`auth:employee`): `EmployeeController` for orders, order status, products, customers and complaints.
- **Auth**: `AuthController`. `config/auth.php` defines the `customer` and `employee` session guards with their own providers.

## Data model

Tables: `products`, `categories`, `products_categories`, `specifications`, `photos_products`, `customers`, `employees`, `orders`, `orders_products`, `shipments`, `opinions`, `complaints`, `sale`, `newsletter`. Diagrams are in [`entity-relationship-diagram/`](https://github.com/dawidolko/TechByte-Project-Laravel/tree/main/entity-relationship-diagram).

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    EMPLOYEES ||--o{ ORDERS : handles
    ORDERS ||--o{ ORDERS_PRODUCTS : contains
    PRODUCTS ||--o{ ORDERS_PRODUCTS : "ordered as"
    PRODUCTS ||--o{ PRODUCTS_CATEGORIES : in
    CATEGORIES ||--o{ PRODUCTS_CATEGORIES : groups
    PRODUCTS ||--o{ SPECIFICATIONS : has
    PRODUCTS ||--o{ PHOTOS_PRODUCTS : has
    PRODUCTS ||--o{ OPINIONS : rated
    CUSTOMERS ||--o{ OPINIONS : writes
    ORDERS ||--o{ COMPLAINTS : "complained about"
    ORDERS ||--o{ SHIPMENTS : "shipped as"
    SALE ||--o{ PRODUCTS : discounts
    CUSTOMERS ||--o{ NEWSLETTER : subscribes
```

![Entity relationship diagram of the store with products, orders, customers and the related tables](https://raw.githubusercontent.com/dawidolko/TechByte-Project-Laravel/main/entity-relationship-diagram/ERD%20diagram.png)

## Request flow

```mermaid
flowchart LR
    B[Browser] --> N[Nginx]
    N --> P[PHP-FPM: Laravel]
    P -->|backend-clear-laravel| M[(MySQL)]
    P -->|backend| O[(Oracle 19c)]
    O --> Q[PL/SQL procedures and AQ queues]
    Q --> W[backend/scripts workers]
```
