# Routing in PHP-magpie

Routing is the mechanism to process a HTTP request made to the web application, assigning a proper
handler and 'route' the request to the handler.


## Domain level handling

A 'domain' (class extending `Magpie\Routes\RouteDomain`) define a handler at domain level.
The specific domain of interest is provided in the constructor, and if not provided (defaults to `null`), the domain serves as a fallback domain.

The domain of interest can be also specified using variable capturing.
For example, `{sub}.example.org` will match any third level domains like `demo.example.org` and capture the value `demo` into domain argument `sub`.

Domain class shall properly implement `getControllerDirectories()` by providing all directories containing controller classes that may handle route request.
Each controller classes will then register the routes that they might handle, further discussed [here](#controller-classes).

Example:

```php
use Magpie\General\Traits\SingletonInstance;
use Magpie\Routes\RouteDomain;

/**
 * Demo domain 
 */
class DemoDomain extends RouteDomain
{
    use SingletonInstance;

    /**
     * Constructor
     */
    protected function __construct()
    {
        parent::__construct('demo.example.org');
    }

    /**
     * @inheritDoc
     */
    protected function getControllerDirectories() : iterable
    {
        yield __DIR__ . '/../Controllers/Demo';
    }
}
```

Domains shall be then registered to the web application. This can be done in `AppRegistrar` (as mentioned [here](Configuration.md#discoveries-configuration)) or any class implementing `Magpie\System\Concepts\SystemBootable`, something like:

```php
/**
 * @inheritDoc
 */
public static function systemBoot(BootContext $context) : void
{
    ...
    RouteRegistry::includeDomain(DemoDomain::instance());
}
```

This is normally done in application's registrar, mentioned [here](Configuration.md#routing-configuration).


## Controller classes

Controllers, extending from `Magpie\Controllers\Controller` are collection of route handlers normally belonging to same kind or route prefix.
The default project template provides an example:

```php
<?php

namespace App\Controllers\Default;

use Magpie\Controllers\Controller;
use Magpie\HttpServer\Request;
use Magpie\Routes\Annotations\RouteEntry;

/**
 * Default controller
 */
class DefaultController extends Controller
{
    /**
     * Default route
     * @param Request $request
     * @return mixed
     */
    #[RouteEntry('/')]
    public function getRoot(Request $request) : mixed
    {
        _used($request);

        return 'Hello, world';
    }
}
```

Controllers in each domain's declared directory (as defined in `getControllerDirectories()`) will be discovered automatically for routes.
This is done with help of routing related attributes.

Two main attributes are:

- `RoutePrefix` at controller's class level: prefix path to be applied to all routes within current controller.
- `RouteEntry` at controller's each public function that can handle request: The route path and HTTP method (default to `GET` if not specified).


### Routing target in details

Routing target must be a public function, and the first argument supplied to this function must be a request object (of type `Magpie\HttpServer\Request`).
The request object contains everything related to the actual request made, explained in details [here](#route-request)

The full path of a routing target is always combination of routing prefix paths with the final path.
The return value of the routing target will be the response.
The response can be a simple string, or sophisticated `Renderable` object to fine tune the response.
This is discussed in details in the [route response](#route-response) section;


### Route variables

Variables in routing path can be also specified by enclosing the variable name in braces, for example:

```php
#[RouteEntry('/products/{productId}/items/{itemId}')]
public function getProductItem(Request $request) : mixed
{
    ...
}
```

For the above route, a request like `/products/3/items/2` will be routed to the function `getProductItem()`, with the following `routeArguments` in the request object:
```php
[
    "productId" => "3",
    "itemId" => "2",
]
```

Routing arguments can be also passed through function arguments in the order that they are declared:

```php
#[RouteEntry('/products/{productId}/items/{itemId}')]
public function getProductItem(Request $request, string $productId, string $itemId) : mixed
{
    ...
}
```

Domain arguments, if present, are prepended when provided through function arguments.
For example, for domain `{sub}.example.org`, the function should look like:

```php
#[RouteEntry('/products/{productId}/items/{itemId}')]
public function getProductItem(Request $request, string $sub, string $productId, string $itemId) : mixed
{
    ...
}
```

In this case, the corresponding domain argument (for example request to `demo.example.org`) will be captured in `domainArguments` of the request object, having:
```php
[
    "sub" => "demo",
]
```


### Attribute variables and conditional routing

Variables can be also used in routing related attributes to support conditional routing.
This feature supports controller class inheritance whereby routes are declared and defined in the base class, and included based on the condition of the sub class.
The relevant attributes are:

- `RouteIf`: Function level attribute. Only include current `RouteEntry` if the given variable evaluates to be true.
- `RouteVariable`: Function level attribute. The function shall be executed and its return value (result) will be assigned as the value of the variable.
- `RouteVariableDefault`: Class level attribute. Sets the default value of variable (when not further evaluated or set).
- `RouteVariableSet`: Class level attribute. Sets the value of variable.

For example, if there is a base class `BaseController`:

```php
use Magpie\Controllers\Controller;
use Magpie\HttpServer\Request;
use Magpie\Routes\Annotations\RouteEntry;
use Magpie\Routes\Annotations\RouteIf;
use Magpie\Routes\Annotations\RouteVariableDefault;

#[RouteVariableDefault('enableFeature2', false)]
abstract class BaseController extends Controller
{
    #[RouteEntry('/feature1')]
    #[RouteIf('enableFeature1')]
    public function getFeatureOne(Request $request) : mixed
    {
        ...
    }
    
    
    #[RouteEntry('/feature2')]
    #[RouteIf('enableFeature2')]
    public function getFeatureTwo(Request $request) : mixed
    {
        ...
    }
}
```

And then a subclass `DemoController`:

```php
use Magpie\Routes\Annotations\RoutePrefix;
use Magpie\Routes\Annotations\RouteVariable;
use Magpie\Routes\Annotations\RouteVariableSet;

#[RoutePrefix('/demo')]
#[RouteVariableSet('enableFeature2', true)]
class DemoController extends BaseController
{
    #[RouteVariable('enableFeature1')]
    public function isEnableFeatureOne() : bool
    {
        // Returns true to enable '/demo/feature1' 
        return some_way_to_check();
    }
}
```

For the above example:
- `/demo/feature1` will be available only if `isEnableFeatureOne()` returns `true`.
- `/demo/feature2` will be available.

At the same time, route variable name in route path may be expanded from route variable.
For example if the route path is defined like `#[RouteEntry('/products/{@id}')]`, the value in the route variable `id` will replace `@id` as the actual route variable name.
For instance, if we have something like `#[RouteVariableSet('id', 'productId')]`, the effective route path becomes `/products/{productId}`.


## Middlewares

Middleware allows filtering and patching of HTTP request handling.
This can be useful for pre-processing of request, example: throttle, authentication and authorization.
This can be also useful for post-processing of request, example: adding of CORS response headers.


### Defining middlewares

A middleware can be defined by a class extending the `RouteMiddleware` class, like:

```php
<?php

namespace App\Controllers\Middlewares;

use Magpie\Routes\Constants\RouteMiddlewarePriority;
use Magpie\Routes\RouteMiddleware;

class DemoMiddleware extends RouteMiddleware
{
    /**
     * @inheritDoc
     */
    public function handle(Request $request, RouteHandleable $next) : mixed
    {
        $response = $next->route($request);
        $response = static::tryCastResponseAsHeaderSpecifiable($response);
        
        if ($response instanceof WithHeaderSpecifiable) {
            $response->withHeader('x-demo', 'value');
        }
        
        return $response;
    }

    /**
     * @inheritDoc
     */
    public static function getPriorityWeight() : int
    {
        return RouteMiddlewarePriority::HIGH + 8;
    }
}
```

Middlewares are executed in chain on the order of execution according to the middlewares' priority weights.
Each middleware defines its weight in the `getPriorityWeight()` function.
Lower weight value has higher priority.
The magpie framework has the following predefined constants for easier visualization of the priorities:

| Priority                                       | Equivalent value |
|------------------------------------------------|------------------|
| `RouteMiddlewarePriority::TOP`                 | 0                |
| `RouteMiddlewarePurposePriority::CORS`         | 2                |
| `RouteMiddlewarePriority::URGENT`              | 10               |
| `RouteMiddlewarePurposePriority::THROTTLE`     | 11               |
| `RouteMiddlewarePriority::HIGH`                | 50               |
| `RouteMiddlewarePurposePriority::AUTHENTICATE` | 52               |
| `RouteMiddlewarePurposePriority::AUTHORIZE`    | 60               |
| `RouteMiddlewarePriority::NORMAL`              | 1000             |
| `RouteMiddlewarePriority::DEFAULT`             | 10000            |
| `RouteMiddlewarePriority::LOWEST`              | 99999            |

Each middleware implements the handling in the `handle()` function.
There are two important arguments to the function: the request object `$request` (the same with the route handler method), and the next level handler `$next`.
Next level handler represent the next in chain in relation to current middleware.
Normally, a middleware preprocess the request, pass over to next level handler, and postprocess the request, visualized in the following example:

```php
public function handle(Request $request, RouteHandleable $next) : mixed
{
    // Preprocessing happens here
    ...

    // Pass over to next level
    $response = $next->route($request);
    
    // Postprocessing happens here
    ...
    
    // Return to the previous level
    return $response;
}
```

In many situation, postprocessing involves adding headers to the response.
This will need a response object that can allow modifying of response headers (`WithHeaderSpecifiable`).
`RouteMiddleware` provides a convenient helper to try casting the response to this kind, if possible:

```php
$response = static::tryCastResponseAsHeaderSpecifiable($response);
```

### Using middlewares

Middlewares must be 'registered' before it can be used.
There are two places to register middlewares:

- Specified in `RouteDomain`'s `getUseMiddlewares()` for domain level middlewares:
  ```php
  protected function getUseMiddlewares() : iterable
  {
      yield from parent::getUseMiddlewares();
  
      yield ExampleMiddleware::class;
      yield AnotherExampleMiddleware::class;  
  }
  ```
- Declared using `RouteUseMiddleware` attribute in controller class and function:
  ```php
  #[RouteUseMiddleware(ExampleMiddleware::class)]
  ```
  At the controller class level: applicable for all the functions in the controller class.
  At the function level: applicable for the function only.


## Routing groups

A routing group is a class that extends `RouteGroup` to provide a convenient way to group multiple controllers together with specific:
- Optional group level prefix defined in `getRoutePrefix()`
- Group level directory for controller classes defined in `getControllerDirectories()`
- Optional group level middlewares defined in `getUseMiddlewares()`

Routing group instances are registered to applicable `RouteDomain` via `getGroups()`:

```php
protected function getGroups() : iterable
{
    yield from parent::getGroups();
    
    yield ExampleGroup::create();
    yield new AnotherExampleGroup('/another-prefix');
}
```


## Advanced usage and configuration


### Route request

The route request object is of type `Magpie\HttpServer\Request`, that provides everything relevant to the incoming client request.

The following properties are available:

- `routeDomain` contains the associated routing domain (if available).
- `routeContext` with the routing related context associated to this request.
- `hostname` to contain the resolved hostname expected on the server end.
- `requestUri` is the captured request as an `Uri`.
- `fullUri` is the full URI (includes schema and host) as an `Uri`.
- Multiple collections of arguments and request data:
  - `domainArguments` for captured domain level arguments (variables).
  - `routeArguments` for captured route path arguments (variables).
  - `queries` for URL query arguments (Example: `/path?arg1=value1&arg2=value2`).
  - `posts` for HTTP form post arguments (posted content with type `multipart/form-data` or `application/x-www-form-urlencoded`).
  - `headers` for request headers.
  - `serverVars` for server variables (alias of PHP's `$_SERVER`).

Collections are extensions of `ParserHost` interface, and therefore support [common parsing](Parsers.md).

The following functions are available:

- `getMethod()` returns the HTTP request method.
- `getBody()` returns the request body (if any).
- `getClientAddress()` returns the most relevant (probable) client address.
- `getClientAddresses()` returns the list of client addresses (end client and forwarding clients), from far-end (furthest from server) to near-end.


### Route response

The response from route targets are further handled before served to the requesting client.
Ultimately, a `Renderable` is expected whereby actual rendering happens.

The framework provides a `Response` class as a basis for providing responses, which covers:

- HTTP status code
- Response headers
- Response content

The framework also provides `JsonResponse` and `XmlResponse`.
They will properly format their corresponding payload into JSON and XML, and setting the correct `Content-type` header.

To support for serving binary content, the `BinaryContentResponse` is provided.
The `Content-type` header will be set according to the content's MIME type.
If the content served supports streaming, then streaming will be used as well.
If the binary content shall be served as attachment (a.k.a `Content-disposition`), use `withAttachmentFilename()` to turn it on.
The attachment filename appearing to the client is optional and can be provided.

As a convenience, `AppConfig` provides `getResponseRenderer()` that will try to handle responses that are not `Renderable`.
The default implementation of `getResponseRenderer()` handles responses in the following order:

- If the response is `null`, convert it into an empty HTTP/204 (No content) response.
- If the response is a `BinaryDataProvidable`, cast it into a `BinaryContentResponse`.
- If the response is a `string` or `Stringable`, convert it into a string and cast it into a simple 'string as HTML response' (`StringRenderer`).

Responses that are not any of the above will cause an exception.


### Configuring how responses are handled

The `AppConfig` provides the following functions that can be overridden to customize how responses are handled at the application level:

- `getResponseRenderer()` to try to cast and handle non-`Renderable` responses into a `Renderable`.
- `getHttpResponseExceptionRenderer()` to render `HttpResponseException`.
  `DefaultHttpResponseExceptionRenderer` is the default that sets the correct HTTP status code and provides a simple content.
- `getDefaultRouteHandler()` when none of the defined routing domain can handle the incoming client request.
  By default, a `HttpServiceUnavailableException` (HTTP/503 Service unavailable) will be thrown.


### Request state

Request state (the `state` property in request object) supports passing of information between middlewares and routing targets.
This is a simple key value storage that support:

- Setting value for a given key
- Getting value according to given key
- Check if key exist

This will be useful for cases such as:

- Authentication middleware to store the authenticated user's information.
- Customization middleware to change routing target behaviour dynamically by setting some 'flag'.

An example for such usage may be something like:

- A middleware pre-processed the request and save the result in a particular key.
- Another middleware may obtain the saved result using the particular key.
- Routing target may check of key existence or get saved result for proper processing.


