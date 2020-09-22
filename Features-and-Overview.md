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

The following is an example of the user controller. Here is the constructor and an empty action method.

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

Also, in the above constructor, [interceptors](#Interceptor) are registered for the controller actions, and the actions are made [transactional](#Transaction). See the next section for them.

## Getting an HTTP request

In many frameworks, all data (i.e., variables such as $_SERVER, $_GET, $_POST, $_FILES, $_SESSION) that reach the application from the CGI or PHP environment is encapsulated in one class called like `Request`. In addition to these data, the request class also has session variables called Flash, which are saved only once (the variables are saved until the next page transition).

Apricot does not have a class like `Request`. Instead, it has singletons of classes that encapsulate individual variables. There are the following singletons for getting requests:

* Input — Form submission data (GET or POST variable: method dependent)
* QueryString — Query string (GET variable)
* Session — SESSION variable
* Flash —  SESSION variable that exists only until the next request processing
* Cookie — COOKIE variable

Since these are singletons, you can get requests from anywhere in your application. The following is an example of getting requests with the insert action of the user controller.

~~~php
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
~~~

`Input` is a singleton of the class that holds the submitted data (input variables) from the form, and `Input::all()` is a method to get all the input variables. This coding has the same style as the familiar facade in Laravel. All Apricot singletons allow methods to be used with this static access style.

## Generating an HTTP response

The following is an example of an action that displays the edit page in the user controller.

~~~php
/**
 * User edit page.
 *
 * @return \Apricot\Foundation\Response
 */
public function edit(int $id)
{
    // Finds By the primary key
    $user = $this->user->findOne($id);
    if ($user!==false)
    {
        return render("user.edit", ["user"=>$user]);
    }
    else
    {
        return redirect(route("users"))->withOldErrors();
    }
}
~~~

User data is retrieved from the user ID (`$id`) included in the URI using the user model (`$this->user`). `findOne()` is a model method that searches by primary key.

If the user data is successfully retrieved, call the boilerplate `render()` to render the HTML. Pass the HTML template name in the first argument of `render()` and the template variable in the form of `[variable name => value]` in the second argument. If you fail to retrieve user data, the error information is attached ( `withOldErrors()` ) and redirected to `users`.

The return value of the action is the response object. There are two types of responses, a render response and a redirect response, as in this example, and Apricot will generate an appropriate HTTP response depending on which type of response the return value of the action is.

## Interceptor

The user controller constructor has the following code:

~~~php
// Registers interceptors.
$this->intercept('insert', 'UserInterceptor@insert');
$this->intercept('update', 'UserInterceptor@update');
~~~

`intercept()` is a method of `BaseController` class, and registers the interceptor with the action. For example, in the insert action example above, the `insert` method of the `UserInterceptor` class is registered as an interceptor for this action. Interceptors should be located in `app/Controllers/Interceptors` under the project directory (namespace is `\app\Controllers\Interceptors`).

The purpose of the interceptor is to pass reliable input data to the action, and its main uses are:

* Input data Validation
* Filtering unwanted input data
* Input data Conversion

The interceptor returns `void` if there are no errors, but can abort subsequent actions by returning a response object if there is a validation error or the like.

The following is an example of an interceptor (`UserInterceptor@insert`). The first argument of the interceptor is an instance of the controller, followed by the same arguments as the action. In the case of this method, there is no argument in the controller's intser action, so there is only one intser interceptor argument.

**`UserInterceptor.php`**
~~~php
<?php
namespace App\Controllers\Interceptors;

use Apricot\Input;
use App\Foundation\Controller;

/**
 * User Interceptor
 */
class UserInterceptor
{
    /**
     * Interceptor for insert method.
     *
     * @return void|\Apricot\Foundation\Response return Response if failed
     */
    public function insert(Controller $controller)
    {
        $inputs = Input::all();

        // Validation
        // ...

        // Removes unnecessary inputs
        Input::remove('password_confirmation');
    }
}
~~~

In this example, after validation, `Input::remove()` is used to remove the input variables used only for validation. See the [next section](#Validation) for an example of a complete interceptor.

## Validation

Apricot uses [Valitron](https://github.com/vlucas/valitron) for server-side validation. The following is a complete example of the interceptor (`UserInterceptor@insert`) shown in the [previous section](#Interceptor).

**`UserInterceptor.php`**
~~~php
/**
 * Interceptor for insert method.
 *
 * @return void|\Apricot\Foundation\Response return Response if failed
 */
public function insert(Controller $controller)
{
    $inputs = Input::all();

    // Validation
    $v =(new \Valitron\Validator($inputs))
    ->rule('required', ['account','password'])
    ->labels(inputLabels('messages.user.create'));

    if(!$v->validate())
    {
        $errorBag = new ValidatorErrorBag($v->errors());
        return redirect(back())->withInputs()->withErrors($errorBag);
    }

    // Removes unnecessary inputs
    Input::remove('password_confirmation');
}
~~~

In this example, after getting the input variables with `Input::all()`, an instance of 'Validator' is created.

Validator's `rule()` method applies validations rule to the input variables. In this example, the `required` rule, which means required input, is applied to the input variables account and password. In addition, the `labels()` method sets the item names used in the error message.

Validation is performed using the `validate()` method. When validation fails, use `withInputs()` to save the input variables and `withErrors()` to save the validation error bag in the Flash variable. Then, `redirect()` creates a response object that redirects to the previous screen and returns it. When the interceptor returns a response object, Apricot returns the response to the client without invoking the controller action.

See [Valitron's README](https://github.com/vlucas/valitron/blob/master/README.md) for validation details.

## Transaction

The user controller constructor has the following code:

~~~php
// Registers transactional actions.
$this->transactional('insert','update','delete');
~~~

`transactional()` is a method of `Controller` class, and makes an action transactional. In the above example, the insert, update, and delete actions are made transactional.

Apricot starts a transaction before invoking the action, and if the action does not throw an exception, it considers the transaction successful and commits the transaction. On the other hand, if the action throws an `ApplicationException` exception, Apricot catches it, outputs an error log, and generates a redirect response to return to the previous page on behalf of the action.

## Model

Apricot's individual model classes are created by inheriting from `\App\Foundation\Model`, but this class is supposed to be customized. The initially implemented Model class uses [Idiorm](https://github.com/j4mie/idiorm) as the ORM and implements the following methods.

* `findAll()` — Finds all
* `findOne(int $id)` — Searches by primary key
* `create(array $inputs = null)` — Creates a new model
* `insert(array $inputs)` — Inserts record
* `update($id, array $inputs)` — Updates record  (with optimistic locking)
* `delete($id)` — Deletes record

These implementations assume that all tables used in the application have the following columns:

* `created_at` (text) — Created date
* `updated_at` (text) — Updated date
* `version_no` (integer) — Version No (used in optimistic locking)

As you can see, the initially implemented Model class has some assumptions. Therefore, you might want to customize or recreate it for your application. You can also use an ORM other than [Idiorm](https://github.com/j4mie/idiorm).

The following is an example of the user model that inherits from the initially implemented Model class. The individual model classes are located under `\App\Models`.

**`User.php`**
~~~php
<?php
namespace App\Models;

use App\Foundation\Model;
use ORM;

/**
 * User Model
 */
class User extends Model
{
    /**
     * {@inheritDoc}
     * @see \App\Foundation\Model::insert()
     */
    public function insert(array $inputs):ORM
    {
        // Encrypt the password that is required for new registration.
        $inputs['password'] = password_hash($inputs['password'], PASSWORD_DEFAULT);

        return parent::insert($inputs);
    }

    /**
     * {@inheritDoc}
     * @see \App\Foundation\Model::update()
     */
    public function update($id, array $inputs):ORM
    {
        // Updates a password only if entered
        if(empty($inputs['password'])) unset($inputs['password']);

        if(array_key_exists('password', $inputs))
        {
            // Encrypts the entered password
            $inputs['password'] = password_hash($inputs['password'], PASSWORD_DEFAULT);
        }

        return parent::update($id, $inputs);
    }
}
~~~

The user model overrides the `insert()` and `update()` methods. `insert()` encrypts the entered password and saves it in the database. In `update()`, if the entered password is not entered, it is excluded from the input variables, otherwise it is encrypted and saved in the database.

## HTML template

Apricot uses the same Blade as Laravel as its template engine. The actual library used is [BladeOne](https://github.com/EFTEC/BladeOne). BladeOne is a standalone version of Blade.

The following is an example of a index action in the user controller.

~~~php
public function index()
{
    $users = $this->user->findAll();
    return render("user.index", ["users"=>$users]);
}
~~~

Here, the boilerplate `render()` is used to render the HTML and return it as a response. Pass the HTML template name in the first argument of `render()` and the template variable in the second argument in the form of `[variable name ⇒ value]`.

The following is an example template ('user.index').

**`user.index.blade.php`**
~~~php
{{-- Parent layout --}}
@extends('layout')

{{-- title --}}
@section('title', __('messages.user.index.title'))

{{--content --}}
@section('content')
<div class="table-responsive">
    <table class="table table-hover">
        <thead>
            <tr>
                <th>{{__('messages.user.index.id')}}</th>
                <th>{{__('messages.user.index.account')}}</th>
                <th>{{__('messages.user.index.email')}}</th>
                <th>{{__('messages.user.index.created_at')}}</th>
            </tr>
        </thead>
        <tbody>
            @foreach($users as $user)
            <tr data-href="{{route("user/{$user->id}/edit")}}">
                <td>{{ $user->id }}</td>
                <td>{{ $user->account }}</td>
                <td>{{ $user->email }}</td>
                <td>{{ ViewHelper::formatDatetime($user->created_at) }}</td>
            </tr>
            @endforeach
        </tbody>
    </table>
</div>
<button type="button" id="btn_new" class="btn btn-secondary" onclick="location.href='{{route('user/create')}}'">{{__('messages.user.index.btn_new')}}</button>
@endsection
~~~

Place the template file in `assets/views/` under the project directory. Template files are typically saved as `assets/views/{path}/{name}.blade.php`. `{path}` is an option if you want to put it under a subdirectory, and generally may be given a name related to the controller name. The template file in the above example is located in `assets/views/user/index.blade.php`, so the template name will be `user.index`.

The `@extends`, `@section` and `@endsection`, `@foreach` and `@endforeach` found in the example above are Blade directives. And `{{$name}}` is the Blade syntax for displaying `$name`. Refer to the following documents for details.

* https://github.com/EFTEC/BladeOne — BladeOne
* https://readouble.com/laravel/5.8/ja/blade.html — blade of laravel 5.8

`__($key)` is Apricot's boilerplate that calls the translator. For details, refer to the [next section](#Translation).

`ViewHelper` is a class for implementing template helpers, located under `app/Helpers/`. `ViewHelper::formatDatetime()` is a helper function that returns a date in a specified format.

### Class Arias ###

Template helpers and singletons (Input, Session, Flash classes, etc.) have class arias registered so they can be used in templates without using the PHP `use` operator or fully qualified namespaces. Registration of class aliases is done in `config/setup/aliases.setup.php` as follows.

**`aliases.setup.php`**
~~~php
<?php
/**
 * Registers the class alias used in the view template
 */
return function():bool
{
    $aliases =
    [
        /* Apricot */
        'Input' => Apricot\Input::class,
        'QueryString' => Apricot\QueryString::class,
        'Session' => Apricot\Session::class,
        'Flash' => Apricot\Flash::class,
        'Cookie' => Apricot\Cookie::class,
        'Config' => Apricot\Config::class,
        'Log' => Apricot\Log::class,
        'Debug' => Apricot\Debug::class,
        'DebugBar' => Apricot\DebugBar::class,
        'ErrorBag' => Apricot\Foundation\ErrorBag::class,

        /* App */
        'ViewHelper' => App\Helpers\ViewHelper::class,
        'ValidatorErrorBag' => App\Foundation\ValidatorErrorBag::class,
        'AuthUser' => App\Foundation\Security\AuthUser::class,
    ];

    // Creates an alias for a class
    foreach($aliases as $alias_name => $original_class)
    {
        class_alias($original_class, $alias_name);
    }
    return true; // Must return true on success
};
~~~

## Translation
> TODO

Apricot supports multiple languages.

`Lang` Singleton's `Lang::get()` method gets the message for each language from the key specified in dot notation.

Which language Apricot chooses is automatically determined by the language used in your browser and the language files provided.

The default language is specified by the environment variable APP_LANG.

If this variable is not specified, it will be in English.

~~~php
$message = Lang::get('messages.user.index.account');
~~~

>TODO:

`Lang::get()` method can also be written using a boilerplate as follows:

~~~php
$message = __('messages.user.index.account');
~~~

>TODO:

The message for each language is saved in the language file located in `assets/lang/{language code}/` under the project directory, and the file name is the first key in dot notation. That is, messages with keys starting with messages are saved in the following files for each language.

~~~
your-project [Project directory]
 |
 ├── assets
 |   |
 |   ├── lang
 |   |   |
 |   |   ├── ja
 |   |   |   ├── messages.php
 |   |   |
 |   |   ├── en
 |   |   |   ├── messages.php
~~~

Below is an example of `messages.php`.

~~~php
return [
    'user'=>[
        'index'=> [
            'title'=>'List of users',
            'id'=>'ID',
            'account'=>'Account',
            'email'=>'Email',
            'note'=>'Note',
            'created_at'=>'Created at',
            'btn_new'=>'New',
        ],
    ],
];
~~~
