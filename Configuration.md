# Configuration in PHP-magpie

PHP magpie is an extensible framework with very flexible and open customization.
The core of the customization starts from application configuration:

- [Application level configuration](#application-level-configuration) is how the application is configured to use the framework.
- [Environment level configuration](#environment-level-configuration) is where running environment is configured, correspond to common practice of separating development, test and production environment.



## Application level configuration

PHP magpie web application expects an application level configuration (a class extending `Magpie\Configurations\AppConfig`) to be declared and returned from the file `boot/config.php`, something as simple as:

```php
<?php

use App\Configurations\AppConfig;

return new AppConfig();
```


### Application boot-up

PHP magpie application has multiple entrances in a simple wrapper, 
that will create the web application configuration and boot up the magpie kernel.

During boot up, registered bootables will be automatically executed.
Bootables are registered from a few places:

- As defined implicitly in the framework.
- As defined in application's configuration: `AppConfig::getBootRegistrableClasses()`
- As discovered in composer discoveries: (via `sys:refresh-packages` console command)
- As defined in application's boot registries: `boot/registered_classes.php`

In the project template `getBootRegistrableClasses()`, `AppRegistrar` is provided.
This will be the main entrance to all registration of [discoveries](#discoveries-configuration):

```php
/**
 * @inheritDoc
 */
public function getBootRegistrableClasses() : iterable
{
    yield from parent::getBootRegistrableClasses();

    yield AppRegistrar::class;
}
```


### Boot lifecycle hooks

Bootables are classes implementing `Magpie\System\Concepts\SystemBootable`.
Each bootable supplies:

- `systemBootRegister(BootRegistrar $registrar)` to declare dependencies (`depends`), provided services (`provides`), and included bootables (`includes`).
- `systemBoot(BootContext $context)` to execute registrations (routes, commands, providers, caches, etc).

Boot ordering is resolved by the declared dependencies and provided services.
Bootables run after environment initialization and before `AppConfig::initialize()`.

Example:

```php
use Magpie\System\Kernel\BootRegistrar;
use Magpie\System\Kernel\BootContext;

public static function systemBootRegister(BootRegistrar $registrar) : bool
{
    $registrar
        ->depends(OtherBootable::class)
        ->provides(MyFeature::class)
        ->includes(ExtraBootable::class);

    return true;
}

public static function systemBoot(BootContext $context) : void
{
    // Register routes, commands, or providers here
}
```


### Application initialization

The first step upon kernel successfully boot up is to initialize the kernel in the application's configuration level: `onInitialize()` will be called.
An example is available in the default project template: 

```php
/**
 * @inheritDoc
 */
protected function onInitialize(Kernel $kernel) : void
{
    parent::onInitialize($kernel);

    (new RandomQueueIdentityProvider())->registerAsDefaultProvider();

    ApacheOrgMimeResolver::instance()->registerAsDefaultProvider();
}
```

This is where customizable default providers (classes implementing `DefaultProviderRegistrable`) specific to the web application are registered.
Each corresponding implementation of `registerAsDefaultProvider()` will register the target instance to the kernel under corresponding interface class (the interface describing service provided).


### Log configuration

The framework provides unified, powerful and extensible support of logging.

A `Log` facade is provided with relay to the default logging interface.
Global level functions are aliases to their corresponding levels in the `Log` facade:

- `log_emergency()`
- `log_alert()`
- `log_critical()`
- `log_error()`
- `log_warning()`
- `log_notice()`
- `log_info()`
- `log_debug()`

The `Log` facade will be handled by the kernel's logger interface, which is supposed to be supported by a `Loggable` (extends PSR-3 specification's `LoggerInterface`).
By default, this is `DefaultLogger` that defers to the default relay (implements `LogRelayable`).
This default relay can be customized in `AppConfig` using:

- `createDefaultLogRelay()` to customize how logs are being handled and stored.
- `createDefaultLogConfig()` to customize log related format (timezone, time string format, default source).

The log relay may be overridden by environment variable, which provides more flexible configuration according to deployed environment.
More details can be found in details [here](Facades#logging)


### Routing configuration

Routing is configured in two part: domain registration in `AppRegistrar` and routing strategy in `AppConfig`.

In `AppRegistrar`, instances of all routing domain is registered (included) to the `RouteRegistry`, something like:

```php
/**
 * @inheritDoc
 */
public static function systemBoot(BootContext $context) : void
{
    ...
    RouteRegistry::includeDomain(DefaultDomain::instance());
}
```

In `AppConfig`, route handling can be further customized to include:

- Top level fallback route handling
- Response rendering (renderer matching, exceptions rendering)
- Client's address resolution

This will be discussed in details in [routing documentation](Routing#advanced-usage-and-configuration)


### Console configuration

Console output and input are provided by the `Consolable` interface.
The default console provider is created by `AppConfig::createDefaultConsolable()`,
which in turn calls:

- `getDefaultConsoleCustomization()` to supply styles and formatting.
- `onCreateDefaultConsolable(ConsoleCustomization $custom)` to create the concrete console instance (default: `SymfonyConsole`).

You can override these to customize colors, styles, or replace the console provider entirely (for example, in tests):

```php
use Magpie\Consoles\ConsoleCustomization;
use Magpie\System\Impls\Consoles\SymfonyConsole;

protected function getDefaultConsoleCustomization() : ConsoleCustomization
{
    return new class extends ConsoleCustomization {
        protected function onGetConsoleStyles() : iterable
        {
            yield 'success' => 'fg=green;options=bold';
        }
    };
}

protected function onCreateDefaultConsolable(ConsoleCustomization $custom)
{
    return new SymfonyConsole($custom);
}
```

### Model configuration

Model configuration is resolved through the application configuration:

- `getModelConnectionConfig(string $name)` returns a `ConnectionConfig` for a given connection name.
- `getModelSchemaPreference(string $name)` returns a `SchemaPreference` to customize schema mapping.
- `getModelSourceDirectories()` and `getModelSourceSyncDirectories()` define where model classes live for schema sync and comment refresh commands.

The connection name is determined by each model class via `Model::getConnectionName()` and then mapped in `AppConfig`:

```php
use Magpie\Models\Configs\ConnectionConfig;
use Magpie\Models\Schemas\Configs\SchemaPreference;

public function getModelConnectionConfig(string $name) : ?ConnectionConfig
{
    return match ($name) {
        'default' => ConnectionConfig::fromEnv(),
        'reporting' => ConnectionConfig::fromEnv('REPORTING'),
        default => null,
    };
}

public function getModelSchemaPreference(string $name) : ?SchemaPreference
{
    return SchemaPreference::default();
}

public function getModelSourceDirectories() : iterable
{
    yield __DIR__ . '/../Models';
}
```

The default `ConnectionConfig::fromEnv()` expects `DB_*` environment keys.
For example, use the following:

```
DB_TYPE=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD=secret
```

#### SchemaPreference (schema mapping overview)

`SchemaPreference` controls how column definitions are translated into database types, casts, and initializers (including ID rules).
See [schema preference details](Database#schema-preferences) for alias chains, custom types, casts, and primary key initialization rules.

### Discoveries configuration

Magpie uses discovery to include bootable classes and attribute-driven caches.
There are three discovery entry points:

- Composer package discovery: `extra.magpie.classes` inside a package `composer.json`.
  The command `php mp sys:refresh-packages` writes discovered classes to `boot/cache/discovered_classes.php`.
- Explicit registration: list classes in `boot/registered_classes.php`.
- Application registrar: a project-level registrar (for example `AppRegistrar`) that includes domains, commands, and directories during `systemBoot()`.

For source caches, `AppConfig::getSourceCacheableClasses()` returns classes implementing `SourceCacheable`.
Run `php mp sys:refresh-caches` to rebuild.

Example package discovery entry follows:

```json
{
  "extra": {
    "magpie": {
      "classes": [
        "Vendor\\Package\\PackageRegistrar"
      ]
    }
  }
}
```

## Environment level configuration

Environment configuration is loaded through `Magpie\Configurations\Env` during kernel boot:

- `.env` is loaded when present; otherwise `.env.example` is used.
- You can force a specific env file before boot by calling `Env::usingEnv('.env.testing')`.
- `env('KEY', $default)` is the helper to read translated values. Strings like `true`, `false`, `null`, or `empty` are converted to their native types.

### Environment-driven configuration (layering and overrides)

Most configurable objects implement `Configurable` and `EnvConfigurable`.
The `EnvConfigProvider` + `EnvConfigSelection` pair maps config keys into environment variables by prefix and uppercase snake case.

For example, use the following:

```php
ConnectionConfig::fromEnv('PRIMARY');
```

This will read:

```
DB_PRIMARY_TYPE
DB_PRIMARY_HOST
DB_PRIMARY_PORT
...
```

Environment overrides are also used to replace defaults.
For logging, if `LOG_TYPE` is present, `AppConfig::initialize()` will construct a specific `ConfigurableLogRelay` and use it instead of the default relay.

Example configuration follows:

```
LOG_TYPE=specific-file
LOG_FILENAME=app.log
```

In this case, `LOG_FILENAME` is resolved relative to `AppConfig::getProjectRelativeLogPath()` (default: `/storage/logs`).
