This page should provide you with a quick overview of the individual components (and classes) and how they work together. 

# Classes

[![UML class diagram illustrating the interaction between the different classes](https://github.com/blutorange/baryllium/raw/master/planning/Class.png)](https://github.com/blutorange/baryllium/raw/master/planning/Class.png)

# MVC

This project is loosely based upon the MVC (model-view-controller) principle. The controller (php) receives HTTP requests and processes them. The view, HTML templates with embedded PHP, takes care of presenting data to the user. Finally, the model (entity classes) represents the abstract data structure.

[![Activity diagram illustrating how the browser interacts with the server via HTTP requests, model-view-controller architecture on the server](https://github.com/blutorange/baryllium/raw/master/planning/RequestMVCArchitecture.png)](https://github.com/blutorange/baryllium/raw/master/planning/RequestMVCArchitecture.png)

# View

The view consists of templates powered by the [PLATES engine](http://platesphp.com/). It contains static html mostly, interspersed with some occasional PHP for inserting data and looping arrays.

The PLATES engine allows us to create templates and base new pages upon these templates.

* master.php Master template containing the main html, head, bodz structure, meta data and all the JavaScript and CSS.
* portal.php Template for the main portal layout (sidebar, header, footer). Should be used by most other pages.

Additional, there are some pre-defined elements (snippets) in `partials/` that can be included in other pages. They help you keep [DRY](http://programmer.97things.oreilly.com/wiki/index.php/Don't_Repeat_Yourself) and makes our design consistent.

* partials/messages.php Element that renders the array of messages given via bootstraps `alert alert-success alert-info alert-warning alert-danger`.
* partials/input.php A simple input field using parsley for validation.

[![A structure diagram showing the relationship between different Plates templates](https://github.com/blutorange/baryllium/raw/master/planning/Templating.png)](https://github.com/blutorange/baryllium/raw/master/planning/Templating.png)

## Localisation

I18n is supported via *.po files for each language. See [Localization](https://github.com/blutorange/baryllium/wiki/Localization).

# Domain Model

The domain model consists of several entity classes. We use [Doctrine2 ORM](http://www.doctrine-project.org/projects/orm.html) for storing these entities in a database.

All entity classes should extend `AbstractEntity` and use the namespace `Entity`. `AbstractEntity` provides common functionality and also contains the `id` attribute every entity should have.

[![Entity relationship model illustrating the relationship between the entities user, forum, thread, post, mail, document, tag.](https://github.com/blutorange/baryllium/raw/master/planning/ERM.png)](https://github.com/blutorange/baryllium/raw/master/planning/ERM.png)

## Validation

Validation makes use of [Symfony's validators](http://symfony.com/doc/current/validation.html). First of all, the use statement `use Symfony\Component\Validator\Constraints as Assert;` at the top of the file. For each property, you can then add one or more validation annotations. A [list of all all available validators can be found on the Symfony help pages](http://symfony.com/doc/current/validation.html). I18n is done by providing the i18n key as the message, for example `user.username.empty`. All these keys are prefixed with `validation`, so you should use `validation.user.username.empty` in the `i18n.po` files.

For example, to validate that a username is not empty, consists only of letters, digits, and underscores, and is at most 32 characters, you can add the following three annotations:

```php
    <?php
    /**
      * @Entity
      * @Table(name="user")
      */
    class User {
        /**
          * @Column(name="username", type="string", length=32, nullable=false, unique=true)
          * @Assert\NotBlank(message="user.username.empty")
          * @Assert\Length(max=32, maxMessage="user.username.maxlength")
          * @Assert\Regex(pattern="/^[a-zA-Z0-9_]+$/", message="user.username.pattern")
          */
        protected $username;
    }
```

And in your `i18n.po` file:

    msgid "validation.user.username.empty"
    msgstr "Username must not be empty."

    msgid "validation.user.username.maxlength"
    msgstr "Username must not be longer than {limit} characters."

    msgid "validation.user.username.pattern"
    msgstr "Username must contain only letter, digits, and underscores."

# View Model

TO BE WRITTEN

# Controller

A controller is a publicly available php file residing in `public/controller` responsible for handling HTTP requests, fetching or storing data and delivering a view as the response to the request.

All controllers should extend `AbstractController` and use the namespace `Controller`.

Each controller must implement the `doGet` and `doPost` method. It also gets passed an object of type `HttpResponseInterface`. This response object should be used to build the response. **Do not use echo or var_dump yourself.** As a replacement for `var_dump` for debugging purposes, you may use `DebugUtil::dump`.

## Authorization

By default, every page requires the user to be signed in. When he is not, he is redirected to the login page. You may allow a page to be accessible publicly by override the method `AbstractController::getRequiresLogin()`.

Some pages may be accessible only to some users. When a controller finds that a user is not authorised to access the requested content, the controller may throw a `PermissionsException`. The superclass takes care of displaying an appropriate error message.

Also note that all `assert*` methods from `PermissionsUtil` already throw this exception.

# DAO

Data access object. For now mainly a set of helper classes for abstracting the EntityManager, containing methods for retrieving entities by certain criteria, eg. by their username. 

All controllers should extend `AbstractDao` and use the namespace `Dao`.

A Dao is instantiated with the constructor defined by `AbstractDao` and is passed a reference to the current context. Subclasses usually do not need to define a constructor, but if they do, they must call `parent::__construct`.

Subclasses must at least implement the method `getEntityName` which should return the fully qualified class name of the corresponding entity. For example, the `UserDao` returns `Entity\User`.

# Servlets

Servlets are similar to controllers, but come without a session and are a simple REST API.

All controllers should extend `AbstractServlet` and use the namespace `Servlet`.

`AbstractServlet` provides one abstract method that needs to be implemented: `rest` that is called both for GET as well as for POST requests. For now we do not need anything complex, so the API does not make a distinction between GET/POST/... The `rest` method must return the HTTP status code.

`AbstractServlet` also defines `getData` for accessing GET/POST data, `setError` for responding with an error message.

Authorization is not implemented currently, but when it becomes necessary, it should be handled by `AbstractServlet` which would check for a `user` and `pass` parameter and when present, fetch the corresponding user entity.