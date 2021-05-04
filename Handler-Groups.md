## Introduction
Sometimes you want to group some handlers under a specific prefix. The `group()` method does exactly that:

```php
$app->routes(function (Routes $routes) {
    $routes->group('/hello', function (Routes $routes) {
        $routes->get('/', /* */);

        $routes->group('/nested', function (Routes $routes) {
            $routes->post('/', /* */);
        });
    });
});
```

Groups can be arbitrarily nested.