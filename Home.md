# Laravel Auto Tenancy

Laravel Auto Tenancy adds post-authentication, database-per-tenant workflows to Laravel. A user signs in first; the application then resolves that user’s tenant and switches to the tenant database for routes that need tenant context.

- **Package:** [worldesports/laravel-auto-tenancy on Packagist](https://packagist.org/packages/worldesports/laravel-auto-tenancy)
- **Source and full reference:** [Repository README](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/README.md)
- **Design details:** [Architecture guide](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/ARCHITECTURE.md)
- **Security reporting:** [Security policy](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/SECURITY.md)

## Requirements

The package currently requires PHP 8.3 or 8.4 and supports Laravel Illuminate components 11 and 12. See [composer.json](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/composer.json) for the authoritative dependency constraints.

## Install

Install through Composer and run the package installer with migrations:

```sh
composer require worldesports/laravel-auto-tenancy
php artisan tenant:install --force --migrate
```

For manual setup, publish and run the migrations, then optionally publish the configuration:

```sh
php artisan vendor:publish --tag="multi-tenancy-migrations"
php artisan migrate
php artisan vendor:publish --tag="multi-tenancy-config"
```

The configuration is published as `config/multi-tenancy.php`. Review it for your app, especially the user model, main connection, tenant migration path, and security options.

## How tenant selection works

By default, the central database is the source of truth. The authenticated user’s primary key maps to a tenant, and that tenant maps to one or more database records and connection details:

```text
users.id → tenants.user_id → tenant_databases.tenant_id → connection details → runtime connection
```

Create the tenant mapping and database credentials explicitly during provisioning. For example:

```sh
php artisan tenant:create 123 "Acme Store" \
  --db-driver=mysql \
  --db-host=127.0.0.1 \
  --db-name=acme_store \
  --db-username=acme_user \
  --db-password='use-a-secret-from-your-secret-manager' \
  --force
```

The package does not search every database to infer which tenant owns a user. Existing users need tenant mappings provisioned. If a tenant has multiple databases, selection uses an explicitly requested database, then the primary database, then the only database when exactly one exists.

## Enable tenant context on routes

Place the tenant middleware after authentication on routes that should use a tenant database:

```php
Route::middleware(['auth', 'tenant'])->group(function () {
    // Tenant-aware routes
});
```

Add `tenant.required` when a route must reject requests that have no resolved tenant. The login listener can set context for the login request; middleware resolves context on subsequent requests.

Use the package’s model traits where appropriate:

- `BelongsToTenant` uses the active tenant database for a model.
- `TenantScoped` scopes a model by its `tenant_id` column.

## Useful commands

```sh
php artisan tenant:status
php artisan tenant:status --list
php artisan tenant:status --connections
php artisan tenant:migrate
php artisan tenant:seed
```

Tenant migrations should be kept separate from central/package migrations. The default path is `database/migrations/tenant`, so central tenancy tables are not created in tenant databases.

## Operational notes

- Tenant database credentials are used to build runtime connections. Keep them protected and enable connection-detail encryption when appropriate for your deployment.
- Email-domain and subdomain detection are optional and disabled by default. Enable them only when your application has the corresponding authorization and trusted-host controls.
- The package uses one active tenant database per request/context; it does not run a query across multiple tenant databases at once.
- `tenant:cleanup --drop-database` can delete a tenant database. Use it only when you intend to remove that database.

For detailed configuration, commands, examples, and current behavior, see the [README](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/README.md) and [architecture guide](https://github.com/World-eSports-LLC/laravel-auto-tenancy/blob/remote/ARCHITECTURE.md).