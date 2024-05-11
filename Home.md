# The PHP-magpie framework

[![Latest 'Stable' Version](https://poser.pugx.org/xirelogy/magpie-core/v)](https://packagist.org/packages/xirelogy/magpie-core)
[![Latest Unstable Version](https://poser.pugx.org/xirelogy/magpie-core/v/unstable)](https://packagist.org/packages/xirelogy/magpie-core)
[![License](https://poser.pugx.org/xirelogy/magpie-core/license)](https://packagist.org/packages/xirelogy/magpie-core)
[![PHP Version Require](https://poser.pugx.org/xirelogy/magpie-core/require/php)](https://packagist.org/packages/xirelogy/magpie-core)


## About the framework

The PHP-magpie framework is a web application framework designed for easy development use and strongly extendable.
The framework is equipped with comprehensive and necessary features for developing and running a robust web application.

The framework is designed with extensive use of attributes (supported since PHP 8) such that various registrations can be done at individual target level,
therefore avoid the need to maintain a central code block just for registration purpose.
For example, routes are registered in each of their corresponding controller. 

Notable features include:

- [Flexible configuration](full/Configuration.md)
- [Powerful routing](full/Routing.md)
- [ORM supported database model](full/Database.md)
- [High performance caching](full/Caches.md)
- [Internationalization support](full/i18n.md)

The framework is under active development.
While it is being used in commercial production project developed by the author, the framework is still in a relatively early stage and minor breaking changes might happen when the framework is further refined.
Stable interface is expected when version 1.0 is released.


## Getting started

To create a project using the PHP-magpie framework, you will need at least PHP 8.1 and [composer](https://getcomposer.org/) installed.
A new project can be created using composer's `create-project`: 

```
composer create-project xirelogy/magpie-project {name}
```

- Whereby `{name}` should be your desired project name.
- Project skeleton (`xirelogy/magpie-project`) latest version: [![Latest Project Skeleton's Stable Version](https://poser.pugx.org/xirelogy/magpie-project/v)](https://packagist.org/packages/xirelogy/magpie-project)
- The newly created project will be in the `{name}` folder.

Upon setup, the project can be served from `public/index.php`.
The default route will serve an example page like follow:

```html
Hello, world
```


### Project structure

The newly created project assumes that the project is under the `App` namespace.
Corresponding source code resides in the `src/App` folder and aliased in `composer.json`:

```json
{
  ...

  "autoload": {
    "psr-4": {
      "App\\": "src/App"
    }
  },

  ...
}
```


### Customizing the project

While the created project provides a simple running skeleton, the project can be further customized to become the specific project of your development.

First step is to start from `composer.json`, the following fields quoted within `{{ }}` is to be replaced according to your situation and needs:

```json
{
  "name": "{{your_project_name}}",
  "description": "{{your_project_description}}",
  "type": "project",
  "license": "{{your_license}}",
  "authors": [
    {
      "name": "{{your_name}}",
      "email": "{{your_email}}"
    }
  ],
  "require": {
    "php": ">=8.1",
    "xirelogy/magpie-core": "^0.1"
  },
  "autoload": {
    "psr-4": {
      "{{your_namespace}}": "src/{{your_dir_name}}"
    }
  },
  "scripts": {
    "post-autoload-dump": [
      "Magpie\\System\\HardCore\\ComposerScriptEventHandler::onPostAutoloadDump",
      "@php mp sys:refresh-packages"
    ]
  }
}
```

Most of the above fields are to be replaced with simple string values of your desire.
For the project's root namespace, suggestion is to rename it to something more meaningful.
For example: `\Org\Example\Demo` can be configured like:

```json
{
  ...

  "autoload": {
    "psr-4": {
      "Org\\Example\\Demo\\": "src/Demo"
    }
  },

  ...
}
```

Upon `composer.json` modified, you may proceed to modified the related project files:

- Rename `src/App` into `src/Demo`.
- For all the PHP files in the target folder, rename the namespace declaration from something like:
  ```php
  namespace App\Configurations;
  ```
  into something like:
  ```php
  namespace Org\Example\Demo\Configurations;
  ```
- Edit `boot/config.php` to reflect the name change, from something like:
  ```php
  <?php
  
  use App\Configurations\AppConfig;

  return new AppConfig();
  ```
  into something like:
  ```php
  <?php
  
  use Org\Example\Demo\Configurations\AppConfig;

  return new AppConfig();
  ```


## Next steps

The above is just a simple first step.
The following are topics in details.


### Important features

- [Configuration](full/Configuration.md)
- [Routing (web server interface)](full/Routing.md)
- [Console](full/Console.md)
- [Internationalization (i18n)](full/i18n.md)
- [Database](full/Database.md)
- [Caches](full/Caches.md)

### Other features

- [Facades](full/Facades.md)
  - [File system facade](full/Facades.md#file-system)
  - [Logging](full/Facades.md#logging)
  - [Console](full/Facades.md#console)
  - [Random](full/Facades.md#random)
  - [HTTP client](full/Facades.md#http-client)
  - [MIME detection and resolution](full/Facades.md#mime-detection-and-resolution)
- [Parsing inputs](full/Parsers.md)