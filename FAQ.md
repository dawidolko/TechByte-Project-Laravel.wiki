# FAQ

### Which folder should I run?

`backend-clear-laravel/` if you have MySQL; it is also what Docker and the deploy workflow use. `backend/` needs an Oracle database and the PHP OCI8 extension. `frontend/` is only a static prototype.

### The README says DB_SERVICE_NAME. Does the Oracle variant read it?

No. In `backend/config/database.php` the `service_name` line is commented out. The connection uses `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` and `DB_SID`, and `DB_TNS` falls back to a TNS string for `localhost:1521` with SID `orcle`. Set `DB_TNS` or `DB_SID` to match your instance.

### Why is my local Docker database empty again after a restart?

The development entrypoint (`.tools/docker/entrypoint.sh`) runs `php artisan migrate:fresh --seed --force` on every start and deletes `composer.lock` before `composer install`. Use the prod compose file if you need data to survive, or do not restart the container.

### Is the card form on checkout a real payment?

No. Checkout validates the card fields and stock, then saves orders with status `Preparing`. `stripe/stripe-php` is in `composer.json`, but no controller calls it.

### Checkout fails with a foreign key error.

Checkout assigns each new order to a random employee from the fixed IDs 3, 14 and 19 (`CartController::checkout`). Those employee rows must exist, so seed the database first.

### Why does the MySQL start script install the Oracle driver?

`backend-clear-laravel/start.bat` is a copy of the Oracle one and runs `composer require yajra/laravel-oci8`. That edits `composer.json` and needs OCI8. Skip the script and use the manual steps in [[Getting Started|Getting-Started]] for the MySQL variant.

### Which ports are used?

`php artisan serve`: 8000. Docker development stack: app on 8080, MySQL on 3307. Production stack: Nginx on `127.0.0.1:8110`.

### Can customers and employees use the same login?

No. They are separate tables with separate guards (`customer` and `employee` in `config/auth.php`). Customer routes need `auth:customer`, employee routes need `auth:employee`.

### Are there debug routes?

Yes. `backend-clear-laravel/routes/web.php` still defines `/test-orders` (dumps the signed-in user's orders) and `/debug-images` (returns product photo paths as JSON).

### Which PL/SQL routines exist?

`plsql-oracle19c/procedures.sql` defines nine top-level procedures (`add_product`, `update_product_by_id`, `delete_product_by_id`, `search_products_by_name`, `search_customers_by_email`, `update_customer_by_id`, `delete_customer_by_id`, `register_customer`, `sp_get_promotional_products`), four functions (`get_product_opinions`, `fn_get_top_rated_products`, `fn_avg_rating`, `fn_is_available`) and two packages (`pkg_complaints`, `pkg_products`). The README's figure of 27 is higher than this top-level count.
