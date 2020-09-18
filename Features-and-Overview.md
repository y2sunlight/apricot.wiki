_Currently under construction_

---
# Features

Apricot is a PHP web application framework aimed at quickly building relatively small applications. Apricot is heavily influenced by [Laravel](https://github.com/laravel/framework), but it's not a full-stack framework like Laravel. Apricot is a framework with a lightweight core.

Apricot implements only the main parts of the framework independently, and the other components are developed by incorporating good external libraries. Apricot uses the same Blade as Laravel as its template engine. Also, Phpdotenv in the preferences, Monolog in the log output, and whoops in the error handler use the same components as Laravel. It uses some of the same identifiers and coding styles as Laravel, which makes the code familiar to Laravel users.

A general web application framework consists of libraries and parts with various functions. They include a request router, request classes, response classes, an ORM, a template engine, middleware and a base controller class, a DI container, a logger, an error handler, and more. And full-stack frameworks like Laravel package them as one framework.

The use of these full-stack frameworks can be expected to have a great effect on development efficiency and maintainability in medium-sized and larger application development. However, relatively small application development often spends a lot of time learning, researching, editing files related to the framework, or customizing according to the rules of the framework. To solve these problems, Apricot tried to make the framework core as light as possible and place the customizable parts as outside the framework (ie, the application part) as possible.

By solving this problem, you can expect the effect of suppressing the code bloat of the entire application and improving the interoperability of external libraries in relatively small-scale application development. The choice of framework must depend on the scale and functionality of the application you are developing, and we hope that the presence of Apricot will expand the choice of frameworks.

## Core part of Apricot

Apricot consists of two parts: the core and the app. For the above reasons, the core of Apricot is mainly composed of the following features from request to response, and is a central part of a web application.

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



# Namespace

TODO

# Boilerplate and Singleton

TODO

# Overview of Apricot
