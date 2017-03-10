This page should provide you with a quick overview of the individual components (and classes) and how they work together. 

# MVC

This project is loosely based upon the MVC (model-view-controller) principle. The controller (php) receives HTTP requests and processes them. The view, HTML templates with embedded PHP, takes care of presenting data to the user. Finally, the model (entity classes) represents the abstract data structure.

![Diagram illustrating how the browser interacts with the server via HTTP requests, model-view-controller architecture on the server](https://github.com/blutorange/baryllium/raw/master/planning/RequestMVCArchitecture.png)

# View

The view consists of templates powered by the [PLATES engine](http://platesphp.com/). It contains static html mostly, interspersed with some occasional PHP for inserting data and looping arrays.

The PLATES engine allows us to create templates and base new pages upon these templates.

* master.php Master template containing the main html, head, bodz structure, meta data and all the JavaScript and CSS.
* portal.php Template for the main portal layout (sidebar, header, footer). Should be used by most other pages.

Additional, there are some pre-defined elements (snippets) in `partials/` that can be included in other pages. They help you keep [DRY](http://programmer.97things.oreilly.com/wiki/index.php/Don't_Repeat_Yourself) and makes our design consistent.

* partials/messages.php Element that renders the array of messages given via bootstraps `alert alert-success alert-info alert-warning alert-danger`.
* partials/input.php A simple input field using parsley for validation.

# Model

# Controller

# DAO

# Servlets