## Introduction
Empress provides handlers for all of the most common HTTP verbs:
- `DELETE`
- `GET`
- `HEAD`
- `OPTIONS`
- `POST`
- `PATCH`
- `PUT`

Apart from that, Empress also supports [before and after filters](), [status mappers]() and [exception mappers]().

## Registering routes
Given an application object you can register new routes using the `routes()` method. This method accepts any callable that takes a `Routes` object as its argument. All routes must be registered before the app is started.

```php
$app = Application::create(8001);

$app->routes(function (Routes $routes) {
    $routes->delete('/', fn (Context $ctx) => /* ... */);
    $routes->get('/', fn (Context $ctx) => /* ... */);
    $routes->head('/', fn (Context $ctx) => /* ... */);
    $routes->options('/', fn (Context $ctx) => /* ... */);
    $routes->post('/', fn (Context $ctx) => /* ... */);
    $routes->patch('/', fn (Context $ctx) => /* ... */);
    $routes->put('/', fn (Context $ctx) => /* ... */);
});
```

Handler functions themselves are callables that accept a `Context` object. They are automatically run as coroutines which means that you can `yield` promises from them.

## Further reading
Check out [Handler Groups](https://github.com/empress-php/empress/wiki/Handler-Groups) for more information.