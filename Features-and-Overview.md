_Currently under construction_

---
# Features

Apricot is a PHP web application framework aimed at quickly building relatively small applications. Apricot is heavily influenced by [Laravel](https://github.com/laravel/framework), but it's not a full-stack framework like Laravel. Apricot is a framework with a lightweight core.

Apricot implements only the main parts of the framework independently, and the other components are developed by incorporating good external libraries. Apricot uses the same Blade as Laravel as its template engine. Also, Phpdotenv in the preferences, Monolog in the log output, and whoops in the error handler use the same components as Laravel. It uses some of the same identifiers and coding styles as Laravel, which makes the code familiar to Laravel users.

A general web application framework consists of libraries and parts with various functions. They include a request router, request classes, response classes, an ORM, a template engine, middleware and a base controller class, a DI container, a logger, an error handler, and more. And full-stack frameworks like Laravel package them as one framework.

The use of these full-stack frameworks can be expected to have a great effect on development efficiency and maintainability in medium-sized and larger application development. However, relatively small application development often spends a lot of time learning, researching, editing files related to the framework, or customizing according to the rules of the framework. To solve these problems, Apricot tried to make the framework core as light as possible and place the customizable parts as outside the framework (ie, the application part) as possible.

By solving this problem, you can expect the effect of suppressing the code bloat of the entire application and improving the interoperability of external libraries in relatively small-scale application development. The choice of framework must depend on the scale and functionality of the application you are developing, and we hope that the presence of Apricot will expand the choice of frameworks.

## Core part of Apricot

Apricot consists of two parts: the core and the app. For the above reasons, the core of Apricot is mainly composed of the following features from request to response, and these features is a central part of a web application.

* Getting an HTTP request
* Generating an HTTP response
* Invoking action upon request
* Invoking middleware

And in addition to these main features, Apricot has implemented the following features uniquely.

* Configuration management
* Multilingual support (Translation)

Other core features use the following external libraries:

* Environment variables --- [phpdotenv](https://github.com/vlucas/phpdotenv)
* Logging --- [monolog](https://github.com/Seldaek/monolog)
* Request router --- [FastRoute](https://github.com/nikic/FastRoute)
* DI container --- [League/Container](https://github.com/thephpleague/container)
* Template engine --- [bladeone](https://github.com/EFTEC/BladeOne)
* Error handler --- [Whoops](https://github.com/filp/whoops)

In addition, the following library is included as a debugging tool in operation.

* Debug output --- [php-debugbar](https://github.com/maximebf/php-debugbar)

## App part of Apricot

The app part is implemented using the core functionality. The main task of implementing the app part is to embody controllers and middleware. That is, to extend those base classes. The main task of implementing the app part is to embody controllers and middleware. That is, to extend those base classes. These base classes are in the core part. A controller is a class that processes a particular request from a client and produces a response. Middleware is generally a class that handles extensively all or limited requests, and is separate from the application layer formed by the controller. Both process a request and eventually either class produces a response.

Apricot places the data model-related components that these classes use in the request processing process. The base class of the data model is implemented independently by Apricot, but the other components use the following external libraries.

* OR Mapper --- [idiorm](https://github.com/j4mie/idiorm)
* Validator --- [Valitron](https://github.com/vlucas/valitron)

These data model-related components are just samples and can be replaced by Apricot users at any time to their liking. Also, if necessary, add the necessary components from other external libraries to configure the optimum application. Once you have your own generic application configuration, you can also library it as a new framework and apply it to similar applications.

# Namespace

The namespace for the app part of Apricot is `\App`. The source code of the app part is placed in `app` under the project directory.

On the other hand, the namespace of the core part is `\Apricot`. If you installed Apricot as a project, it will be located in the `core` under the project directory, and if you installed it as a library, it will be located under `vendor/y2sunlight/apricot/core` according to Composer rules.

# Boilerplate and Singleton

Apricot provides boilerplates and singletons as easy ways to call the framework in controllers, middleware and templates. A Boilerplate is a helper function that allows you to use the code patterns of frequently used the framework as a function. For example:

~~~php
$app_name = env('APP_NAME');
$log_name = config('monolog.name');
~~~

`env ()` is the boilerplate to get the values ​​of the environment variables, and `config ()` is the boilerplate to get the values ​​of the configuration variables specified in dot notation. For information on boilerplate, see the [[Utilities]] chapter in this document.

The following is an example of a singleton that outputs a log.

~~~php
Log::error($message);
~~~

The Log class is a singleton that wraps the Logger class of [monolog](https://github.com/Seldaek/monolog), and `Log::error()` is a method that outputs an error level log. This Coding has the same style as the familiar Facade in Laravel. All Apricot singletons allow methods to be used with this static access style.

There are many other singletons in Apricot, such as Input, Session and Cookie which get requests, or View of the template engine. These singletons can be used from anywhere in the application.

In this way, Apricot allows you to code in a simple and easy style using boilerplates and singletons.

# Overview of Apricot

In order to get an overview of Apricot, we will explain from receiving a client request to returning a response by using a user registration application as an example.

## Request router
The request router determines which action of controllers (Controller@Action) the application endpoint invokes. Apricot uses [FastRoute](https://github.com/nikic/FastRoute) as the request router. Routing settings are made by editing the `config/routes.php` file.

The following is an example of routing for CRUD operations (create, read, update, delete) on the user registration page.

**`routes.php`**
~~~php
<?php
/**
 * This file contains callback for route definitions.
 */
return function (FastRoute\RouteCollector $r)
{
    /** @var string $base route base path */
    $base = Apricot\Application::getInstance()->getRouteBase();

    // Creates a route group with a common prefix.
    $r->addGroup($base, function (FastRoute\RouteCollector $r) use($base)
    {
        // User
        $r->get ('/users', 'UserController@index');
        $r->get ('/user/create', 'UserController@create');
        $r->post('/user/insert', 'UserController@insert');
        $r->get ('/user/{id:\d+}/edit', 'UserController@edit');
        $r->post('/user/{id:\d+}/update', 'UserController@update');
        $r->post('/user/{id:\d+}/delete', 'UserController@delete');
    });
};
</code>
~~~

## Middleware

The middleware can process requests before and after the controller determined by routing, and generate responses as needed. If the middleware generates a response, the controller will not process the request. The following is an example of middleware that authenticates users using sessions (i.e., Session Authentication).

**`SessionAuth.php`**
~~~php
<?php
namespace App\Middleware\Auth;

use Apricot\Foundation\Response;
use Apricot\Foundation\Invoker;
use Apricot\Foundation\Middleware\Middleware;
use App\Foundation\Security\AuthUser;

/**
 * Middleware - Session authentication
 */
class SessionAuth implements Middleware
{
    /**
     * @var array List of controllers to exclude
     */
    private $exclude = [
        'AuthController',
    ];

    /**
     * {@inheritDoc}
     * @see \Apricot\Foundation\Middleware\Middleware::invoke()
     */
    public function process(Invoker $next): Response
    {
        // When excluded controller.
        if (in_array(controllerName(), $this->exclude))
        {
            return $next->invoke();
        }

        // Verifys whether user is authenticated.
        if (AuthUser::verify())
        {
            return $next->invoke();
        }

        // Redirect to login page If not authenticated.
        return redirect(route('login'));
    }
}
~~~

All middleware concrete classes implemented in the app part need to implement the `process()` method.

The middleware intervenes in all controllers, but excludes controllers registered in the `$exclude` variable. `AuthUser` is a singleton of authenticated user class, and `AuthUser::verify()` is a method to check user authentication. Successful user authentication causes the next invoker (i.e., `$next`) to invoke the middleware or controller@action, and if unsuccessful, redirects to the login page (i.e., `route('login')`).

In Apricot's skeleton, the following middleware is initially implemented in `app/Middleware`.

* User Authentication (Basic Authentication and Session Authentication)
* Access Logging
* CSRF Measures

These can be customized directly as needed. You can also add new middleware by editing the application's configuration file `config/app.php`.

**`app.php`**
~~~php
<?php
/**
 * This file contains application settings.
 */
return
[
    'middleware' =>[
        \App\Middleware\AccessLog::class,        /* Access log */
        \App\Middleware\VerifyCsrfToken::class,  /* Verify CSRF Token */
        \App\Middleware\Auth\SessionAuth::class, /* Session authentication */
        \App\Middleware\InputConverter::class,   /* Input Converter */
        \App\Middleware\MyMiddleware::class,    /* New MyMiddleware */
    ],
];
~~~

## Controller

When the endpoint configured by routing is accessed and the middleware does not generate a response, Apricot will invoke the controller@action. All concrete classes of controllers inherit from `App\Foundation\Controller` in the app part of Apricot, and this `Controller` class inherits from `Apricot\Foundation\BaseController` in the core part. All Controllers should be located in `app/Controllers` under the project directory (where the namespace is `\App\Controllers`).

**Controller inheritance relationship**
```
ConcreteController => Controller => BaseController
```

The main function of the `BaseController` class in the core part is to register an interceptor with the controller. And the `Controller` class in the app part has the ability to allow actions to support transactions.

The following is an example of a user controller. Here is the constructor and an empty action method.

```php
<?php
namespace App\Controllers;

use App\Foundation\Controller;
use App\Models\User;

/**
 * User Controller
 */
class UserController extends Controller
{
    /**
     * @var \App\Models\User
     */
    private $user;

    /**
     * Creates a user controller.
     */
    public function __construct(User $user)
    {
        // User Model
        $this->user = $user;

        // Registers interceptors.
        $this->intercept('insert', 'UserInterceptor@insert');
        $this->intercept('update', 'UserInterceptor@update');

        // Registers transactional actions.
        $this->transactional('insert','update','delete');
    }

    public function index(){}         /* Users list page.        */
    public function create(){}        /* User registration page. */
    public function insert(){}        /* Inserts a user record.  */
    public function edit(int $id){}   /* User edit page.         */
    public function update(int $id){} /* Updates a user record.  */
    public function delete(int $id){} /* Deletes a user record.  */
}
```
The controller constructor supports the Auto Wiring feature. This is a feature that recursively and automatically resolves an object and all its dependencies by looking at the type hints in the constructor arguments. However, only object type variables can be injected. Auto Wiring is achieved using the external library [League/Container](https://github.com/thephpleague/container).

The model class and/or service class are generally specified as the arguments used by the Auto Wiring. Here, the user model is specified in the constructor argument and it is stored in the member variable.

Also, in the constructor, [interceptors](#Interceptor) are registered for the controller actions, and the actions are made  [transactional](#Transaction). See the next section for them.

## Getting an HTTP request
In many frameworks, all data (i.e., variables such as $_SERVER, $_GET, $_POST, $_FILES, $_SESSION) that reach the application from the CGI or PHP environment is encapsulated in one class called like `Request`. In addition to these data, the request class also has session variables called Flash, which are saved only once (the variables are saved until the next page transition).

Apricot does not have a class like `Request`. Instead, it has singletons of classes that encapsulate individual variables. There are the following singletons for getting requests:

* Input — Form submission data (GET or POST variable: method dependent)
* QueryString — Query string (GET variable)
* Session — SESSION variable
* Flash —  Last input variable valid only once (saved as SESSION variable)
* Cookie — COOKIE variable

Since these are singletons, you can get requests from anywhere in your application. The following is an example of getting requests with the insert action of the user controller.

'''php
/**
 * Inserts a user record.
 *
 * @return \Apricot\Foundation\Response
 */
public function insert()
{
    $inputs = Input::all();

    // Do something.
    // ...
}
'''

`Input` is a singleton of the class that holds the submitted data (input variables) from the form, and `Input::all()` is a method to get all the input variables. This coding has the same style as the familiar facade in Laravel. All Apricot singletons allow methods to be used with this static access style.

## Generating an HTTP response
> TODO

## Interceptor
> TODO

## Validation
> TODO

## Transaction
> TODO

## Model
> TODO

## HTML template
> TODO

## Translation
> TODO
