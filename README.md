# Laravel Modules Manager

[![tests](https://github.com/OzanKurt/laravel-modules-manager/actions/workflows/tests.yml/badge.svg)](https://github.com/OzanKurt/laravel-modules-manager/actions/workflows/tests.yml)

Runtime module state, feature and setting management for KurtModules. Headless
by default.

A KurtModules package declares what it *can* do in config; this package records
what is *actually* turned on right now, in the database, optionally per scope
(tenant, team, whatever the host app resolves). Config stays the default, the
database stays the override.

## Requirements

- PHP `^8.4`
- Laravel `^13.0`

## Installation

```bash
composer require ozankurt/laravel-modules-manager
```

```bash
php artisan vendor:publish --tag=modules-manager-migrations
php artisan migrate
```

Publish the config if you want to change the HTTP mode or cache behaviour:

```bash
php artisan vendor:publish --tag=modules-manager-config
```

## Usage

```php
use Kurt\Modules\Manager\Facades\Modules;

Modules::enabled('blog');                       // is the module on?
Modules::feature('blog', 'comments');           // is a feature within it on?
Modules::setting('blog', 'per_page');           // an arbitrary stored value

Modules::setEnabled('blog', false);
Modules::setFeature('blog', 'comments', true);
Modules::setSetting('blog', 'per_page', 25);
```

Every read falls back to config when the database holds no override, so a fresh
install behaves exactly as the package's own defaults describe.

### Scopes

Pass a `Scope` to read or write an override for one tenant/team/etc. instead of
globally:

```php
use Kurt\Modules\Manager\Support\Scope;

$tenant = new Scope('tenant', 5);

Modules::setFeature('blog', 'comments', false, $tenant);
Modules::feature('blog', 'comments', $tenant);  // false, while everyone else keeps the global value
```

Resolution order is **scope row → global row → config default**. Everything
lives in one `module_states` table, uniquely keyed by
`(scope_type, scope_id, module, kind, key)`.

## Caching

Enabled by default. Each cache entry maps 1:1 onto a single row identity, so a
write forgets exactly the identity it touched and the cache cannot go stale
against the database. A "known absent" marker is stored in place of `null` so a
missing row skips the query instead of re-reading on every call.

```php
'cache' => [
    'enabled' => true,
    'store' => null,   // null = the app's default store
    'prefix' => 'modules-manager',
    'ttl' => 3600,
],
```

## Optional REST API (`http.mode`)

Headless by default: no routes are registered and the package has no HTTP
surface at all. Set `http.mode` to `api` to expose the management endpoints.

| Method | Route | Action |
| --- | --- | --- |
| `GET` | `api/modules` | list modules |
| `GET` | `api/modules/{slug}` | show one module |
| `PATCH` | `api/modules/{slug}` | enable/disable |
| `PATCH` | `api/modules/{slug}/features/{key}` | toggle a feature |
| `PATCH` | `api/modules/{slug}/settings/{key}` | write a setting |

> This is a **management** surface: reads expose, and writes alter, every
> module's state. The `auth_middleware` therefore gates every route, reads
> included, not just the writes. Point it at whatever admin guard the host app
> uses before switching the mode on.

## Testing

```bash
composer install
vendor/bin/pint --test
vendor/bin/phpstan analyse --memory-limit=2G
vendor/bin/pest
```

CI runs the same checks on every push and pull request
(`.github/workflows/tests.yml`), against PHP 8.4 / Laravel 13. Static analysis
is held at **PHPStan level 8**; the suite runs on **Pest 5**.

## License

MIT.
