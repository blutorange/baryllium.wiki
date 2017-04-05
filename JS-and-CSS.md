See also [our code style](../Code-style).

# CSS


## Directory structure

We use LESS and make our lives a bit easier.

* LESS files are located at `resource/less/` and are compiled to `resource/less-css` either by grunt or by LESS integration of your IDE. Do not edit any files in `resource/less-css` directly.
* CSS libraries and dependencies are located at `resource/css`. You should not have to modify anything in there.
* LESS files that are only imported and not transpiled directly are located in `resource/less-import`.

The Grunt task `build` takes all these files and minifies them into one file in `resource/build/css`.

## Vendor prefixes

As part of the Grunt build task, [autoprefixer](https://css-tricks.com/autoprefixer/) automatically adds all required vendor prefixes, so no should be used in our LESS files.

# JavaScript

JavaScript files reside in `resource/js`. Like CSS/LESS, they are minified by a Grunt task and put in `resource/build/js`.

Our custom JavaScript can be found in `resource/js/2xx-moose-yyyy.js`. Each file contains a JavaScript module. Each module is responsible for a certain part, such as handling forms or persisting data. This way, we do not have to deal with one large JS file, can keep things organized and (hopefully) find bugs faster.