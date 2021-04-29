## Introduction
Greetings weary traveler. Before we dive deep into Empress's features, let's just dip our toes first. As you probably already know, Empress is a fully async microframework for PHP 8. We will not discuss how it works under the hood because its internals are really just a layer on top of [amphp/http-server](https://github.com/amphp/http-server). You can refer to its documentation for more details. In this short guide we'll learn how to install Empress and we'll write our first hello world app. To make things a little bit more interesting, we'll stream our response in intervals.

## Installing Empress
First of all, create a Composer project and then add Empress as a dependency:

```sh
composer init
composer require empress/empress-php
```
This will install the latest version of Empress and that's the only thing you need for now.

## Entry Point
Next, we need to create an entry point for our application that we'll use to run it. Go ahead and create an `bin/app.php` file with the following contents:

```php
<?php

use Amp\Loop;
use Empress\Application;
use Empress\Empress;

require_once __DIR__ . '/../vendor/autoload.php';

$app = Application::create(9000);

$empress = new Empress($app);

Loop::run([$empress, 'boot']);
```

## Code layout
Empress is unopinionated when it comes to code layout. Basically the only thing you need is the bootstrapping code. In theory, you could put all of your code in one file, should you so wish. Make sure you set up autoloading for your Composer project. Otherwise loading `vendor/autoload.php` fill fail.

## Running the app
Now, open up your terminal and run the app using this command:

```sh
php bin/app.php
```

You will be greeted with this error:

```
PHP Fatal error:  Uncaught Error: Router start failure: no routes registered
```

An app that cannot respond to any requests is a pretty useless one. Now let's see how we can add some routes to it to fix this.

## Collecting Routes
### Basics
In Empress, we register routes using the `routes()` method on the application object:

```php
$app->routes(function (Routes $routes) {
    $routes->get('/', fn (Context $ctx) => $ctx->html('<h1>Hello, Empress!</h1>'));
});
```

Let's try running the app again to see if that works:

```php
<?php

use Amp\Loop;
use Empress\Application;
use Empress\Context;
use Empress\Empress;
use Empress\Routing\Routes;

require_once __DIR__ . '/../vendor/autoload.php';

$app = Application::create(9000);

$app->routes(function (Routes $routes) {
    $routes->get('/', fn (Context $ctx) => $ctx->html('<h1>Hello, Empress!</h1>'));
});

$empress = new Empress($app);

Loop::run([$empress, 'boot']);
```

```sh
php bin/app.php

[2021-04-29 18:38:02] Empress.info: Listening on http://0.0.0.0:9000/ [] []
[2021-04-29 18:38:02] Empress.info: Listening on http://[::]:9000/ [] []
```

Yay, we're up and running our first app! Go ahead and open up your browser at `http://localhost:9000`:

![](https://i.imgur.com/YD82t6k.png)


In fact, this method accepts any callable as its parameter as long as it can be passed a `Routes` object. If we look at its method signature it becomes clear that it also accepts an instance of `RouteCollectorInterface`.

```php
public function routes(RouteCollectorInterface|callable $collector): void;
```

Armed with this knowledge we can create our own collector objects. They only need to implement the magic __invoke method.

```php
class MyCollector implements RouteCollectorInterface
{
    public function __invoke(Routes $routes): void
    {
        $routes->get('/', [$this, 'index']);
    }
    
    public function index(Context $ctx): void
    {
        $ctx->html('<h1>Cheese</h1>');
    }
}
```
The reason for the existence of this interface is a purely semantic one as from the point of view of typing it doesn't create any strong contract.

### Collecting routes with attributes
Since PHP 8 supports native attributes, Empress also provides a trait that you can use to have route collectors that look like plain old controllers in more conventional PHP frameworks.

```php
class MyController implements RouteCollectorInterface
{
    use AnnotatedRouteCollectorTrait;

    #[Route('GET', '/')]
    public function index(Context $ctx): void
    {
        $ctx->html('<h1>Cheese</h1>');
    }
}
```

You're not forced to extend any class to create a route collector, they are plain old PHP objects. This also makes it very easy to use a dependency injection solution of your choice. One of Empress's design principles is to not get in your way of doing things.

### Route types
Empress supports handlers for all HTTP verbs. All attribute routes are compatible with corresponding `Routes` methods:

```php
$routes->get('/', /* ... */); // corresponds to #[Route('GET', '/')
$routes->post('/form', /* ... */); // #[Route('POST', '/form')
```

For more information about handlers, check out [Basic Handlers](), [Handler Groups]() and [Filters](). In this guide we're going to focus on the most basic `GET` verb.

## The Context Object
Accessing request and response is done by calling methods on the Context object. Some of them are setters and some of them are getters.

```php
$ctx->response($stringOrStream); // sets the response body
$ctx->html($stringOrSteam); // sets the response body and the content type to html
$ctx->json($value); // sets the response body to $value by converting it to JSON

$ctx->cookie($name); // gets a request cookie
$ctx->method(); // gets the request method
$ctx->userAgent(); // gets the user agent
```

The setters form a fluent interface:

```php
$ctx
    ->html('<h1>Not found</h1>')
    ->status(Status::NOT_FOUND);
```

## Handling Routes
## Hello, Async World!
## Further Reading