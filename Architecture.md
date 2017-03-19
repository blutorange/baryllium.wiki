This page should provide you with a quick overview of the individual components (and classes) and how they work together. 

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

## Localization

I18n is supported via *.po files for each language. See [Localization](https://github.com/blutorange/baryllium/wiki/Localization).

# Domain Model

The domain model consists of several entity classes. We use [Doctrine2 ORM](http://www.doctrine-project.org/projects/orm.html) for storing these entities in a database.

All entity classes should extend `AbstractEntity` and use the namespace `Entity`. `AbstractEntity` provides common functionality and also contains the `id` attribute every entity should have.

[![Entity relationship model illustrating the relationship between the entities user, forum, thread, post, mail, document, tag.](https://github.com/blutorange/baryllium/raw/master/planning/ERM.png)](https://github.com/blutorange/baryllium/raw/master/planning/ERM.png)

# View Model

TO BE WRITTEN

# Controller

A controller is a publicly available php file residing in `public/controller` responsible for handling HTTP requests, fetching or storing data and delivering a view as the reponse to the request.

All controllers should extend `AbstractController` and use the namespace `Controller`.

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