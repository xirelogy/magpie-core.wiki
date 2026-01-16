# Database in PHP-magpie

Magpie provides a lightweight ORM and schema system built around attributes.
Models declare table and column metadata, and connections are configured through `AppConfig`.


## Connection configuration

Connections are selected per model via `Model::getConnectionName()` and resolved in `AppConfig::getModelConnectionConfig()`:

```php
use Magpie\Models\Configs\ConnectionConfig;

public function getModelConnectionConfig(string $name) : ?ConnectionConfig
{
    return match ($name) {
        'default' => ConnectionConfig::fromEnv(),
        'reporting' => ConnectionConfig::fromEnv('REPORTING'),
        default => null,
    };
}
```

`ConnectionConfig::fromEnv()` expects `DB_*` environment keys.
For a named connection, the prefix is inserted after `DB_` (example: `DB_REPORTING_*`).

MySQL and PostgreSQL common keys:

- `DB_TYPE` (`mysql` or `pgsql`)
- `DB_HOST`
- `DB_PORT`
- `DB_USERNAME`
- `DB_PASSWORD`
- `DB_DATABASE`
- `DB_CHARSET`
- `DB_SCHEMA` (PostgreSQL only)

SQLite keys:

- `DB_TYPE=sqlite`
- `DB_PATH=/absolute/or/relative/path.sqlite`

Example:

```
DB_TYPE=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=app
DB_USERNAME=app
DB_PASSWORD=secret
```


## Schema definitions (attributes)

Models define schema using attributes such as `#[Table]` and `#[Column]`.
Each column declares its name and type definition string:

```php
use Magpie\Models\Annotations\Table;
use Magpie\Models\Annotations\Column;

#[Table('users')]
#[Column('Id', 'id', true, Column::ATTR_PRIMARY_KEY | Column::ATTR_AUTO_INCREMENT)]
#[Column('Email', 'varchar(255)', true, Column::ATTR_UNIQUE)]
class User extends Model
{
    public static function getConnectionName() : string
    {
        return 'default';
    }
}
```

The `def` string is parsed into a `ModelDefinition`, then resolved into a concrete `DataType` (native type, cast class, and optional initializers).

### Supported column types

The built-in type resolver supports these base types:

- `bigint`
- `bool` (alias: `boolean`)
- `char`
- `date`
- `datetime`
- `decimal`
- `double`
- `float`
- `int`
- `json`
- `longtext`
- `smallint`
- `text`
- `timestamp`
- `tinyint`
- `ubigint`
- `uint`
- `usmallint`
- `utinyint`
- `varchar`

### id type and Identifier

`id` is a special aliased type that represents an identifier, and it is meaningful for primary keys and foreign keys.
By default it maps to an `int` base type with a cast to `Identifier`.
This means a column declared as `#[Column('Id', 'id', ...)]` is stored as an integer in the database and surfaced as an `Identifier` value in PHP.
The default cast class is `NaiveIdAttributeCast`, which converts raw values into `Identifier` and back.

You can override this alias in `SchemaPreference` to use snowflake or other formats by providing a different alias definition and cast.

Magpie provides `TwitterSnowflakeInitializer` and `RandomTwitterSnowflakeInitializer` for snowflake IDs.
`TwitterSnowflakeInitializer` defines the snowflake algorithm, and `RandomTwitterSnowflakeInitializer` provides a ready to use random node and sequence implementation.
To customize the epoch or node strategy, create your own subclass and override `getEpochMilliTimestamp()` or the node and sequence methods.

### Date and time types

Magpie supports `date`, `datetime`, and `timestamp` in schema definitions.
These are cast to date and time values in PHP, and the default `datetime` and `timestamp` casts return `CarbonInterface`.
Use these types for any date or time fields you want to persist.

`CreatedAt` and `UpdatedAt` are a special convention for date and time fields.
Use `Column::ATTR_FN_CREATED` and `Column::ATTR_FN_UPDATED` to mark columns that should be set automatically on create and update.
These flags are commonly used with `datetime` or `timestamp` columns.

Example:

```php
#[Column('CreatedAt', 'datetime', false, Column::ATTR_FN_CREATED)]
#[Column('UpdatedAt', 'datetime', false, Column::ATTR_FN_UPDATED)]
```

### Column attributes

`#[Column]` supports attributes that control constraints, defaults, and casting.
Common options include:

- `isNonNull` to mark the column as NOT NULL.
- `attrs` to set flags such as `Column::ATTR_PRIMARY_KEY` and `Column::ATTR_AUTO_INCREMENT` for primary keys.
- `Column::ATTR_UNIQUE` can be used to enforce unique values on the column.
- `defaultValue` to set a default value, either a scalar or an expression payload like `['expr' => 'CURRENT_TIMESTAMP']`.
- `cast` to override the cast class for this column.
- `init` to override the initializer class for this column.
- `foreignModel` and `foreignColumn` to declare a foreign key reference.
- `comments` to attach schema comments for the column.

Example:

```php
#[Column(
    'Id',
    'id',
    true,
    Column::ATTR_PRIMARY_KEY | Column::ATTR_AUTO_INCREMENT,
)]
#[Column(
    'CreatedAt',
    'datetime',
    false,
    Column::ATTR_FN_CREATED,
    defaultValue: ['expr' => 'CURRENT_TIMESTAMP'],
)]
#[Column(
    'Status',
    'varchar(32)',
    defaultValue: 'active',
)]
```

## Schema preferences

`SchemaPreference` lets you customize how column definitions map to native types, casts, and initializers.
It is resolved per connection by `AppConfig::getModelSchemaPreference()` (or via a `ConnectionResolvable`).

Resolution order for a column definition:

1. Parse the definition into `ModelDefinition`.
2. Apply alias definitions from `SchemaPreference::getAliasDefinitions()` until no more alias matches.
3. Apply built-in aliases (for example, `boolean` -> `bool`).
4. Resolve the `DataType` using `SchemaPreference::getOverriddenDefaultDataType()`, or fall back to the built-in defaults.
5. If an alias was used, override the resolved `DataType`'s `nativeType`, `castClass`, `initClass`, and `primaryInitClass`.
6. If the column attribute specifies `cast` or `init`, those override the resolved values.
7. The connection can still override the cast class at runtime via `Connection::getActualCastClass()` (driver-specific behavior).

The default preference adds one alias: `id` maps to `int` with a native type of `Identifier` and a default cast `NaiveIdAttributeCast`.
You can replace this to use snowflake or other domain-specific identifiers.

Example:

```php
use Magpie\Models\Casts\JsonAttributeCast;
use Magpie\Models\Schemas\Configs\SchemaPreference;
use Magpie\Models\Schemas\DataType;
use Magpie\Models\Schemas\ModelDefinition;
use Magpie\Models\Schemas\ModelDefinitionAlias;
use Magpie\Models\Schemas\IdModelDefinitionAlias;

class AppSchemaPreference extends SchemaPreference
{
    protected function getAliasDefinitions() : iterable
    {
        // Make "id" mean snowflake identifiers stored as ubigint, and use a snowflake initializer for primary keys.
        yield new IdModelDefinitionAlias(
            'ubigint',
            null,
            null,
            null,
            \App\Models\Inits\AppSnowflakeInitializer::class,
        );

        // Alias jsonb -> json, with custom native type/cast if desired.
        yield new ModelDefinitionAlias(
            'jsonb',
            'json',
            'mixed',
            JsonAttributeCast::class,
        );
    }

    public function getOverriddenDefaultDataType(ModelDefinition $definition) : ?DataType
    {
        if ($definition->baseType === 'money') {
            return new DataType(
                'decimal',
                'float',
                \App\Models\Casts\MoneyCast::class,
            );
        }

        return null;
    }
}
```

Example initializer for snowflake IDs:

```php
namespace App\Models\Inits;

use Magpie\Models\Inits\RandomTwitterSnowflakeInitializer;

class AppSnowflakeInitializer extends RandomTwitterSnowflakeInitializer
{
    protected static function getEpochMilliTimestamp() : int
    {
        return 1700000000000;
    }
}
```

Wire it in `AppConfig`:

```php
public function getModelSchemaPreference(string $name) : ?SchemaPreference
{
    return match ($name) {
        'default' => new AppSchemaPreference(),
        default => null,
    };
}
```

Notes:
- `primaryInitClass` is used to auto-generate a primary key value for new models (when the column is a primary key and not a foreign key).
- Column-level `cast` and `init` override schema preferences for that column.


## ORM-supported queries

Magpie queries are built around `Model::query()`, which returns a `ModelQuery`.
The query is executed when you call `list()`, `first()`, or an aggregate method.

### Model persistence

Create, update, and delete rows using model instances:

```php
$person = Person::create([
    Person::colName()->name => 'Ada',
    Person::colEmail()->name => 'ada@example.com',
]);

$person->{Person::colEmail()->name} = 'ada.lovelace@example.com';
$person->save();

$person->delete();

Person::truncate();
```

Models can also be created with `new Person()` and then saved.

```php
$person = new Person();
$person->{Person::colName()->name} = 'Ada';
$person->{Person::colEmail()->name} = 'ada@example.com';
$person->save();
```

### Query entry points

`Model::query()` returns a query builder for the model.
`list()` returns an iterable of models, and `first()` returns a single model or null.

```php
$people = Person::query()
    ->where(Person::colName(), 'Ada')
    ->list();

$first = Person::query()
    ->where(Person::colEmail(), 'ada@example.com')
    ->first();
```

### Column name helpers

`db:refresh-comments` generates `@method static ColumnName colX()` helpers for each column.
These helpers return `ColumnName` instances, and they provide good column name hinting in queries.
The default prefix is `col`, and you can change it by overriding `Model::getColumnMethodPrefix()`.

```php
$people = Person::query()
    ->where(Person::colEmail(), 'ada@example.com')
    ->orderBy(Person::colCreatedAt())
    ->list();
```

### Selecting columns

By default, queries select all columns for the model.
Use `select()`, `selectDistinct()`, or `addSelect()` to change the selection.

`select()` and `selectDistinct()` reset the selection.
When selection is reset, use `listUsing()` or `firstUsing()` with a hydrant to avoid partial model hydration.

```php
use Magpie\Models\Concepts\ModelHydratable;

$emails = Person::query()
    ->select(Person::colEmail())
    ->listUsing(new class implements ModelHydratable {
        public function hydrate(array $values) : mixed
        {
            return $values['Email'] ?? null;
        }
    });
```

### Conditions and operators

Use `where`, `orWhere`, `whereNot`, and `orWhereNot` to build conditions.
Operators can be strings or values from `CommonOperator`.
`IN` accepts an array of values or a subquery.
When the value is null, `=` and `<>` are translated into `IS NULL` and `IS NOT NULL`.

```php
use Magpie\Models\Enums\CommonOperator;

$people = Person::query()
    ->where(Person::colName(), 'Ada')
    ->where(Person::colBirthDate(), '<', '2000-01-01')
    ->where(Person::colId(), CommonOperator::IN, [1, 2, 3])
    ->list();

$sub = Person::query()
    ->select(Person::colId())
    ->where(Person::colEmail(), 'like', '%@example.com');

$people = Person::query()
    ->where(Person::colId(), CommonOperator::IN, $sub)
    ->list();
```

Nested conditions can include subqueries:

```php
$people = Person::query()
    ->where(function ($q) use ($sub) {
        $q->where(Person::colId(), CommonOperator::IN, $sub)
            ->orWhere(Person::colEmail(), 'like', '%@example.org');
    })
    ->list();
```

You can also nest conditions with a closure:

```php
$people = Person::query()
    ->where(function ($q) {
        $q->where(Person::colEmail(), 'like', '%@example.com')
            ->orWhere(Person::colName(), 'Ada');
    })
    ->list();
```

For `LIKE` queries, use `BaseQueryConditionable::escapeLikeString()` to escape wildcards:

```php
use Magpie\Models\BaseQueryConditionable;

$pattern = '%' . BaseQueryConditionable::escapeLikeString($keyword) . '%';
$people = Person::query()
    ->where(Person::colEmail(), 'like', $pattern)
    ->list();
```

### Join queries

Join queries are defined with `JointModelDefinition` and return a `JointModel`.
All models in a join must use the same connection.
By default, joint queries select all columns and allow you to access each model using `accessModel()`.

```php
use Magpie\Models\Enums\JointType;
use Magpie\Models\JointModelDefinition;

$joint = JointModelDefinition::from(Person::class);
$joint->join(Company::class, JointType::LEFT)
    ->on(Person::colCompanyId(), Company::colId());

$rows = $joint->query()
    ->where(Company::colName(), 'Acme')
    ->list();

foreach ($rows as $row) {
    $person = $row->accessModel(Person::class);
    $company = $row->accessModel(Company::class);
}
```

Use column helpers like `Person::colCompanyId()` and `Company::colId()` to keep join clauses explicit and avoid ambiguous column names.

### Ordering and grouping

Use `orderBy()` with `OrderType`, and `groupBy()` to group result sets:

```php
use Magpie\Models\Enums\OrderType;

$people = Person::query()
    ->orderBy(Person::colCreatedAt(), OrderType::DESC)
    ->groupBy(Person::colBirthDate())
    ->list();
```

### Filters and pagination

Filters implement `QueryFilterApplicable` and are applied with `filterWith()`.
Use `FragmentFilter` for limit and offset, or `PagedPaginator` for page-based pagination with total counts.

```php
use Magpie\Models\Filters\FragmentFilter;
use Magpie\Models\Filters\PagedPaginator;

$latest = Person::query()
    ->orderBy(Person::colId(), OrderType::DESC)
    ->filterWith(FragmentFilter::limit(20))
    ->list();

$paginator = new PagedPaginator(1, 20);
$page = Person::query()
    ->orderBy(Person::colId(), OrderType::DESC)
    ->filterWith($paginator)
    ->list();

$total = $paginator->getTotalItems();
```

### Aggregates and expressions

Aggregations are available directly on the query:

```php
$total = Person::query()->count();
$maxId = Person::query()->max(Person::colId());
```

For custom expressions, use `ColumnExpression`:

```php
use Magpie\Models\ColumnExpression;
use Magpie\Models\Concepts\ModelHydratable;

$total = Person::query()
    ->select(ColumnExpression::count('*')->select('total'))
    ->listUsing(new class implements ModelHydratable {
        public function hydrate(array $values) : mixed
        {
            return $values['total'] ?? null;
        }
    });
```

### Updates and deletes

Use `update()` and `delete()` on a query to modify matching rows:

```php
Person::query()
    ->where(Person::colEmail(), 'like', '%@example.com')
    ->update([Person::colName()->name => 'Active User']);

Person::query()
    ->where(Person::colEmail(), 'deleted@example.com')
    ->delete();
```

## Raw queries

Use `Connection::from()` to run raw SQL when needed:

```php
use Magpie\Models\Connection;

$connection = Connection::from('default');

$select = $connection->prepare('SELECT Id, Email FROM person WHERE Id = ?');
$select->bind([1]);
$rows = $select->query();

$update = $connection->prepare('UPDATE person SET Status = ? WHERE Id = ?');
$update->bind(['active', 1]);
$update->execute();
```

## Transactions

Transactions are stacked and only commit when all nested transactions are accepted.
If a transaction is released without `accept()`, it will roll back.

```php
use Magpie\Models\Connection;
use Magpie\Models\Transaction;

$connection = Connection::from('default');

Transaction::execute($connection, function () {
    Person::create([
        Person::colName()->name => 'Ada',
        Person::colEmail()->name => 'ada@example.com',
    ]);
    Person::create([
        Person::colName()->name => 'Grace',
        Person::colEmail()->name => 'grace@example.com',
    ]);
});
```

Manual transaction handling:

```php
$transaction = new Transaction($connection);
try {
    Person::create([
        Person::colName()->name => 'Linus',
        Person::colEmail()->name => 'linus@example.com',
    ]);
    $transaction->accept();
} finally {
    $transaction->release();
}
```

## Schema management commands

Magpie provides console commands for schema maintenance:

- `php mp db:sync-schema` ensures tables are created or updated to match the model schema.
- `php mp db:refresh-comments` rewrites model PHPDoc so property access and column helpers have known types.

Both commands scan directories from `getModelSourceDirectories()` or `getModelSourceSyncDirectories()` in `AppConfig`.

Example model in the `App` namespace, and the class PHPDoc is generated by `db:refresh-comments`:

```php
namespace App\Models;

use Carbon\CarbonInterface;
use Magpie\Models\Annotations\Column;
use Magpie\Models\Annotations\Table;
use Magpie\Models\ColumnName;
use Magpie\Models\Identifier;
use Magpie\Models\Model;

/**
 * @property Identifier $Id
 * @property string $Name
 * @property string $Email
 * @property CarbonInterface $BirthDate
 * @property CarbonInterface $CreatedAt
 * @property CarbonInterface $UpdatedAt
 *
 * @method static ColumnName colId()
 * @method static ColumnName colName()
 * @method static ColumnName colEmail()
 * @method static ColumnName colBirthDate()
 * @method static ColumnName colCreatedAt()
 * @method static ColumnName colUpdatedAt()
 */
#[Table('person')]
#[Column('Id', 'id', true, Column::ATTR_PRIMARY_KEY | Column::ATTR_AUTO_INCREMENT)]
#[Column('Name', 'varchar(128)', true)]
#[Column('Email', 'varchar(255)', true, Column::ATTR_UNIQUE)]
#[Column('BirthDate', 'date')]
#[Column('CreatedAt', 'datetime', true, Column::ATTR_FN_CREATED)]
#[Column('UpdatedAt', 'datetime', true, Column::ATTR_FN_UPDATED)]
class Person extends Model
{
    public static function getConnectionName() : string
    {
        return 'default';
    }
}
```

Example `AppConfig` model directories:

```php
public function getModelSourceDirectories() : iterable
{
    yield __DIR__ . '/../Models';
}
```

Run the commands in this order:

```
php mp db:refresh-comments
php mp db:sync-schema
```

`db:refresh-comments` will update the PHPDoc so IDEs and static analyzers know the property and column helper types.
`db:sync-schema` will create the `person` table and update it when the model schema changes.

Use schema sync with care in production, and prefer running it after reviewing model changes.
