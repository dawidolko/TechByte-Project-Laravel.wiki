# TechByte

![TechByte: a picture of the project above a band with its logo, its name and techbyte.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/TechByte-Project-Laravel/images/banner.jpg)

TechByte is an online computer store built with Laravel: computers, laptops and components with a basket, favourites, opinions, complaints and a newsletter. Customers and employees sign in through two separate guards (`auth:customer` and `auth:employee`), each with its own area.

The repository holds two variants of the same application. `backend/` runs on **Oracle 19c** through `yajra/laravel-oci8`, with schema and PL/SQL procedures, functions and packages in `plsql-oracle19c/`. `backend-clear-laravel/` is the same app on **MySQL**, and this is the variant the production stack runs. `frontend/` is a static HTML/CSS/JS prototype of the shop.

Co-authors: Dawid Olko and Piotr Smoła (named in the [LICENSE](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/LICENSE)).

**Live demo:** [techbyte.dawidolko.pl](https://techbyte.dawidolko.pl/)

## Features

- Catalogue split into computers, laptops and components, each with a listing and product page; specifications in their own table
- Search across products
- Session basket and favourites, with a button that moves all favourites into the basket
- Checkout form that creates an order per basket item with status "Preparing"
- Opinions (ratings) and complaints as their own records; employees update complaint status
- Newsletter sign-up management
- Customer area: dashboard, profile, settings, password change
- Employee area: orders and order status, products (add, edit, delete), customers, complaints, yearly order data (`/api/orders/{year}`)
- Oracle variant: PL/SQL procedures, functions and packages in `plsql-oracle19c/procedures.sql`, plus PHP workers that read Oracle AQ queues (`backend/scripts/`)
- An accessibility panel on every page (text size, contrast, font, motion)

![Laptops listing on the live site](https://raw.githubusercontent.com/dawidolko/TechByte-Project-Laravel/main/docs/readme/laptops.webp)

![Page of a desktop computer with its photo gallery](https://raw.githubusercontent.com/dawidolko/TechByte-Project-Laravel/main/docs/readme/product.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| `backend/` (Oracle) | PHP ^8.2, Laravel ^11.0, yajra/laravel-oci8 ^11.2, Blade |
| `backend-clear-laravel/` (MySQL) | PHP ^8.2, Laravel ^12.0, Blade |
| Shared PHP packages | laravel/tinker, stripe/stripe-php; dev: laravel-debugbar, laravel-ide-helper, pint, PHPUnit |
| Asset build | Vite (`npm run dev`, `npm run build`) |
| Database | Oracle 19c (`backend/`), MySQL 8 (`backend-clear-laravel/`, Docker) |
| Prototype | Static HTML, CSS, JavaScript in `frontend/` |
| Deploy | GitHub Actions, Docker Compose (PHP-FPM, Nginx, MySQL), GitHub Pages for the prototype |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

## Documentation

- Project documentation and diagrams: [`docs/`](https://github.com/dawidolko/TechByte-Project-Laravel/tree/main/docs)
- Entity-relationship diagrams: [`entity-relationship-diagram/`](https://github.com/dawidolko/TechByte-Project-Laravel/tree/main/entity-relationship-diagram)
- Oracle scripts: [`plsql-oracle19c/`](https://github.com/dawidolko/TechByte-Project-Laravel/tree/main/plsql-oracle19c)
- Contribution guide: [CONTRIBUTING.md](https://github.com/dawidolko/TechByte-Project-Laravel/blob/main/CONTRIBUTING.md)

License: MIT.
