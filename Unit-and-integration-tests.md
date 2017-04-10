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

Make sure there is an [SSH client](https://git-scm.com/download/win) on your path. Also, you may have to install the guest additions manually if the above fails:

    vagrant plugin install vagrant-vbguest

Now you can test the VM via

    vagrant ssh

The web server is available at [http://192.168.56.101:8066](http://192.168.56.101:8066) from the host machine. When installing for the first, go to the initial setup at [http://192.168.56.101:8066/private/php/setup/setup.php](http://192.168.56.101:8066/private/php/setup/setup.php).
 
Exit from the shell via `exit` and halt the VM with

    vagrant halt

- The directory `/vagrant` on the VM points to the projects directory `baryllium/` on the local machine.
- Custom scripts to be run on startup of the VM are found at `baryllium/puphped/files/startup-always`.

## Grunt

Grunt now takes care of starting up the VM automatically. Just run the `testIntegration` Grunt task. Make sure Grunt is installed globally:

    npm install -g grunt-cli

Now run the integration tests:

    grunt testIntegration

## Allure

Allure visualizes our test results and reports. You can use the standalon command line. First install allure globally:

    npm install -g allure-commandline --save-dev

Now you can view the test results:

    mkdir -p  private/test/wdio/allure-report/ && allure generate private/test/wdio/report/ -o private/test/wdio/allure-report && allure report open -o private/test/wdio/allure-report/

(This takes the report from `private/test/wdio/report` and generates HTML to `private/test/wdio/allure-report`.)

## Additional URL parameters

- `dbg-db-md` defines the mode to use during setup. By default, a configuration file for `production` mode is created. To force testing, goto `http://192.168.56.101:8066/private/php/setup/setup.php?dbg-db-md=testing`
- `skp-reg-ck` skips the Campus Dual check during registration. For this to work, mode must be set to `testing`: `http://192.168.56.101:8066/public/controller/register.php?skp-reg-ck=true`.

## Webdriver IO

Tests are written with [Webdriver IO](http://webdriver.io).