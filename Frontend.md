The backend uses php. Client side wise we make use HTML/JS/CSS (duh!), but with several frameworks and libraries shortly described below.

# Frameworks / Libraries

## Bootstrap

[bootstrap](http://getbootstrap.com/) is the most popular HTML, CSS, and JS framework for developing responsive, mobile first projects on the web. Used for the layout and design.

## Parsley

[Parsley](http://parsleyjs.org/), the ultimate JavaScript form validation library takes care of our form validation needs. There are no complex forms requiring complex logic and custom solutions. It is also not too hard to integrate with bootstrap, some default classes need to be changed.

If you want to create a form with parsley, you will need to add some attributes. This is a simple registration form, start from here:

```php
<!-- A form validated by parsley. -->
<form novalidate method="post" data-bootstrap-parsley action="<?= $this->e($action) ?>">

    <!-- A field for the username with AJAX validation whether it is taken already. -->
    <?php $this->insert('partials/form/input', ['label' => 'User name',
        'name' => 'username', 'required' => true,
        'remote' => '../servlet/CheckUsername.php?username={value}',
        'remoteMessage' => "User name already taken.",
        'placeholder' => 'Any name you like, may include special characters.']) ?>

    <!-- A masked password field. -->
    <?php $this->insert('partials/form/input', ['label' => 'Password',
        'name' => 'password', 'required' => true, 'mask' => true,
        'minlength' => 5, 'placeholder' => 'At least 5 characters.']) ?>

    <!-- A simple submit button -->
    <div class="">
        <input id="password" class="btn btn-primary" name="submit" type="submit" />
    </div>    

</form>
```

The form needs the attributes `novalidate` and `data-bootstrap-parsley`. Integration with bootstrap requires setting several options, form validation is therefore setup via JavaScript in the `master.php`. Do not add Parsley's `data-parsley-validate` attribute.

The form elements use predefined templates so that they all look and feel the same. You also don't have to worry about setting classes this way.

## jQuery

[jQuery](http://api.jquery.com/) is useful for custom JavaScript, DOM manipulations, ajax requests, and also makes some utility functions available.

## Bootstrap Markdown

[Bootstrap markdown](http://www.codingdrama.com/bootstrap-markdown/) is a markdown editor for editing posts that integrates well with bootstrap and looks nice on mobile devices as well, not to mention it also *works* well on mobile devices.

## Font awesome

[http://fontawesome.io/](http://fontawesome.io/) is a set of icons we use.

# Navigation and Layout

[![An illustration of the UI layout and how the user navigates between pages](https://github.com/blutorange/baryllium/raw/master/planning/Mockups.png)](https://github.com/blutorange/baryllium/raw/master/planning/Mockups.png)

## Pages

* Main Layout (Menu bar, header, footer, logo)
* Registration, login, delete account
* Dashboard (News, Forum, Mensa, Schedule, Grades)
* Settings (User settings, campus dual etc.)
* Forum, Forum list, thread list, posts: Message posted by User on date, deleting posts
* User list
* Private messaging