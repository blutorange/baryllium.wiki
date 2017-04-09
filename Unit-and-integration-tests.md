For testing the specs, we peform unit tests using phpUnit and integration tests using Selenium. Usually, requirements or new features are written on story cards, which are then turned into unit and integration tests. We then write code necessary to implement these features, but not more.

# Unit tests

These test use phpUnit. The goal of unit tests is to use single classes (and sometimes files without classes). When classes depend on other classes (via dependency injection etc.), these should be mocked and replaced with mock implementations.

There are some limits are some classes need a HTTP context enviroment.

# Integration tests

First of all, `cd git/baryllium` to the project's directory.

## Web browser drivers

Download [Chromedriver](https://sites.google.com/a/chromium.org/chromedriver/), [Geckodriver](https://github.com/mozilla/geckodriver/releases), and [PhantomJS](http://phantomjs.org/download.html) and make sure they are in your path, ie. you can run them on the command line via `chromedriver`, `geckodriver`, and `phantomjs`, respectively.

## NodeJS and NPM

Install [NodeJS](https://nodejs.org/en/). This should also install NPM. Open a terminal / command line and make sure you can run the command `node` and `npm`. Run a `composer install-dev` to install all NPM dependencies.

## Vagrant

Vagrant creates a virtual machine and sets it up, so that it can be used as a test server. We use [puphpet](https://puphpet.com/) for configuration. Configuration files are stored in `baryllium/puphet`. See their website for more information.

If you haven't done so yet, initialize the VM by issuing

    vagrant up

Now you can test the VM via

    vagrant ssh
 
Exit from the shell via `exit` and halt the VM with

    vagrant halt

- The directory `/vagrant` on the VM points to the projects directory `baryllium/` on the local machine.
- Custom scripts to be run on startup of the VM are found at `baryllium/puphped/files/startup-always`.

## Grunt

Grunt now takes care of starting up the VM automatically. Just run the `testIntegration` Grunt task.

## Additional URL parameters

- `dbg-db-md` defines the mode to use during setup. By default, a configuration file for `production` mode is created. To force testing, goto `http://192.168.56.101:8066/private/php/setup/setup.php?dbg-db-md=testing`
- `skp-reg-ck` skips the Campus Dual check during registration. For this to work, mode must be set to `testing`: `http://192.168.56.101:8066/public/controller/register.php?skp-reg-ck=true`.

## Webdriver IO

Tests are written with [Webdriver IO](http://webdriver.io).

# OUTDATED, NOT USED ANYMORE

These tests use Selenium, a web browser automation tool. Basically, the test starts a server, opens a web browser, navigates to the page and tests it. Hence integration test, as all classes and files are working together for the final web service.

Uses [facebook/webdriver](https://packagist.org/packages/facebook/webdriver), see there for how to get started. You need to download the [selenium-server-standalone-x.x.x.jar](http://selenium-release.storage.googleapis.com/index.html) and run it first before you start the tests with

> java -jar selenium-server-standalone-x.x.x.jar

Also, you need to open the file `baryllium/test/src/integration/AbstractSeleniumTest.php` and edit the `$BASE_URL` and `$SELENIUM_HOST` to match your setup.

Make sure you the server can find the web driver for Chrome. Either set the `webdriver.chrome.driver` system property, or place `chromedriver` in the same directory you are at when you start the server.

You also need to install `php-curl` and `php-zip` for these tests to work.