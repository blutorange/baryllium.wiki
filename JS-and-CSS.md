# CSS

## Directory structure

We use LESS and make our lives a bit easier.

* LESS files are located at `resource/less/` and are compiled to `resource/less-css` either by grunt or by LESS integration of your IDE. Do not edit any files in `resource/less-css` directly.
* CSS libraries and dependencies are located at `resource/css`. You should not have to modify anything in there.
* LESS files that are only imported and not transpiled directly are located in `resource/less-import`.

The Grunt task `build` takes all these files and minifies them into one file in `resource/build/css`.

## Vendor prefixes

As part of the Grunt build task, [autoprefixer](https://css-tricks.com/autoprefixer/) automatically adds all required vendor prefixes, so no should be used in our LESS files.