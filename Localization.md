I suppose we shall concentrate of the German language version for now, but at the same time we should prepare for localization and externalize all localizable strings.

## Language files

The main language files are located at `resource/locale/languageTag/LC_MESSAGES/i18n.po`. Language files use the [PO format](http://www.gnu.org/software/gettext/manual/html_node/PO-Files.html)

There is also a file for Parsley, the form validation we use engine, at `resource/locale/020-parsley-languageTag.js`. This contains some common error messages for Parsley. Parsley also allows you to define custom error messages, these are stored in the PO files.

You can also download this [handy PO editor](https://poedit.net) and make your life easier. With debian, you can install it via `apt-get install poedit`. 


## Using localizable strings

For templates, the `MainExtension` adds a method `gettext` to templates you can use to localize strings. For this to work, the template variables `translator` must be set to a `Gettext\Translator` instance. When rendering templates via `AbstractController::renderTemplate`, the variable is set automatically, using the current language from the session or URL parameters.

If you need to access localizable strings from within a controller, use `$this->getTranslator()->gettext()`.

## Variables

Sometimes you need to to include values in a localizable string, eg. `Username %name% already taken`. The `Gettext\Translator::gettext` method accepts an associative array of values as the second parameter. Localizable strings can access these variables with percent signs: `Value of variable is %value%`. 

Likewise, you can also pass an array of values to the `$this->gettext` method in templates.