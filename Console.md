# Console in PHP-magpie

Magpie web applications include a console interface.
The interface can be invoked from the application's root directory using `php mp <command>`.
`mp` is a PHP script that provides console command routing and handling.
Running `php mp` without command shows all possible commands, like the following:

```
Magpie Framework version <x.y.zzz>

Usage:
  command [options] [arguments]

Available commands:
  help                           Show help for given command
 db
  db:refresh-comments            Refresh model source files comments
  db:sync-schema                 Synchronize database schema to database
 example
  example:multi-level:show-demo  -
  example:show-demo              Show a demo
 queue
  queue:flush-failed             Flush all failed jobs
  queue:list-failed              List all failed jobs
  queue:listen                   Run queue's listener
  queue:restart-workers          Restart all running queue workers
  queue:retry-failed             Reset a failed job and put it back on queue
  queue:run-worker               Run queue's worker
 route
  route:delete-caches            Delete route caches
  route:list                     List routes
  route:refresh-caches           Refresh route caches
 schedule
  schedule:list                  List scheduled job
  schedule:listen                Run scheduler in foreground
  schedule:run                   Run scheduled job
 sys
  sys:maintenance                Check system maintenance state or change system maintenance state
  sys:refresh-caches             Refresh and regenerate source cache
  sys:refresh-packages           Refresh and maintain information about installed packages
```


## Console commands

PHP magpie console commands are invoked using their command name, along with optional options and command arguments (according to each command).
An example command maybe like:

```
php mp example:show-demo --highlight --color=red arg1 arg2
```

The first part, `example:show-demo` is the command name.
Convention of the command name is to separate the command namespace and the command using colon (`:`).
In the above example, `example` is the command namespace and `show-demo` is the actual command.
Normally, actual command is a verb, separated by dashes (`-`).

Depending on each command, there might be optional command options, and command arguments that are normally mandatory.

Command options are prefixed by two dashes (`--`) and may take a payload:
- `--highlight` is an option without payload
- `--color=red` is an option (`color`) with payload: `red`.

In the above example, `arg1` and `arg2` are arguments, respectively.
If any arguments contain spaces, they are to be wrapped in quotes, like: `"example with spaces"`.
Arguments also follows escaping rules of the user's command shell (Example for UNIX: `/bin/sh`, `/bin/bash`, for Windows: `cmd.exe`).


### Registering commands

The PHP magpie framework provided default commands and registered them accordingly.
Application and libraries may also register their directories containing commands.
In the project template, this directory is registered in the `AppRegistrar` configuration:

```php
/**
 * @inheritDoc
 */
public static function systemBoot(BootContext $context) : void
{
    CommandRegistry::includeDirectory(__DIR__ . '/../Commands');
    ...
}
```


### Command classes

Each command is declared as a respective command class:

```php
use Magpie\Commands\Attributes\CommandArgumentDescriptionL;
use Magpie\Commands\Attributes\CommandDescriptionL;
use Magpie\Commands\Attributes\CommandOptionDescriptionL;
use Magpie\Commands\Attributes\CommandSignature;
use Magpie\Commands\Command;
use Magpie\Commands\Request;
use Magpie\Facades\Console;

#[CommandSignature('example:show-demo {--highlight} {--color=} {from} {to}')]
#[CommandDescriptionL('Show a demo')]
#[CommandOptionDescriptionL('highlight', 'Enable highlighting')]
#[CommandOptionDescriptionL('color', 'Highlight color')]
#[CommandArgumentDescriptionL('from', 'Demo source')]
#[CommandArgumentDescriptionL('to', 'Demo target')]
class ShowDemoCommand extends Command
{
    /**
     * @inheritDoc
     */
    protected function onRun(Request $request) : void
    {
        $optionHasHighlight = $request->options->has('highlight');
        $optionColor = $request->options->optional('color');
        _used($optionHasHighlight, $optionColor);

        $from = $request->arguments->requires('from');
        $to = $request->arguments->requires('to');

        Console::info('This is a demo');
        Console::info('From: ' . $from);
        Console::info('From: ' . $to);
    }
}
```

When `CommandSignature` attribute is attached to the command class, the command signature is declared and the command registered to the system as available.
The first item in the command will be the command name, followed by options and arguments in braces, with the following rules:

- Options are prefixed with `--`, example: `{--highlight}`.
- If options shall take a payload, add a trailing equal (`=`), example: `{--color=}`.
- Normal arguments are without prefixes and are mandatory, example: `{from}`.
- Optional arguments add a trailing question mark (`?`), example: `{someArg?}`.

The `CommandDescription` attribute is optional, and when provided, contains the text description of the command.
Similarly, `CommandArgumentDescription` and `CommandOptionDescription` contains the text description for respective command arguments and options.

The `CommandDescriptionL`, `CommandArgumentDescriptionL` and `CommandOptionDescriptionL` are the localized versions of their respective attributes, which allow the descriptions to be localizable.

Each command must implement the `onRun()` function, which is how the command is actually handled.
The function takes an argument of the `\Magpie\Commands\Request` type which provides the following essential properties:

- `command` property contains the command name.
- `options` is a collection of options.
- `arguments` is a collection of arguments.

Similar to collections in routing, `options` and `arguments` are also collections and support [common parsing](Parsers).


## Console facade

The `Console` facade provides a unified interface to interact with the console, whenever the console is available.
By using `Console::output()`, texts can be written to the console.
This function takes an optional second argument, which when specified, sets the display style of the output.

Display styles are designed in aligned with PSR-3 log levels.
The following common display styles are currently supported:

| Style                     | Description                              | Shortcut facade        | Alias of (deprecated)   |
|---------------------------|------------------------------------------|------------------------|-------------------------|
| `DisplayStyle::EMERGENCY` | Output represents an emergency error     | `Console::emergency()` |                         |
| `DisplayStyle::ALERT`     | Output represents an alert error         | `Console::alert()`     |                         |
| `DisplayStyle::CRITICAL`  | Output represents a critical error       | `Console::critical()`  |                         |
| `DisplayStyle::ERROR`     | Output represents an error               | `Console::error()`     |                         |
| `DisplayStyle::WARNING`   | Output represents a warning              | `Console::warning()`   |                         |
| `DisplayStyle::NOTICE`    | Output is a notice (highlight)           | `Console::notice()`    | `DisplayStyle::STRONG`  |
| `DisplayStyle::INFO`      | Output is general information (success)  | `Console::info()`      |                         |
| `DisplayStyle::DEBUG`     | Output is debug message                  | `Console::debug()`     | `DisplayStyle::NOTE`    |

