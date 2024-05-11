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
More details can be found in details [here](Facades.md#logging)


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

This will be discussed in details in [routing documentation](Routing.md#advanced-usage-and-configuration)


### Console configuration

> TODO: this documentation is pending


### Model configuration

> TODO: this documentation is pending


### Discoveries configuration

> TODO: this documentation is pending


## Environment level configuration

> TODO: this documentation is pending