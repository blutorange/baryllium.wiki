I chose NetBeans for this project as this is the most popular IDE among us. Turning it into an IDE-independent project is too much effort for now. Thus you can find NetBeans specific files in this repository.

So first of all, download and install [NetBeans](https://netbeans.org/).

# PHP

We use PHP 7.0 for this project for now. When a PHP5 version is needed, there is a [PHP 7 to 5 transpiler](https://github.com/spatie/7to5) we can use (create a new branch), or convert it ourself. We use mostly the type hinting features, but these are too awesome too miss.

# PHP docs

This project uses [phpDox](http://phpdox.de/) for generating documentation from the source files. I also tried ApiGen, but it does not seem to support PHP7 return type hints.

There is a phpdox.xml file in the `baryllium` directory, so just download phpDox, go to that directory and run `phpdox`. Or use the `baryllium/docs.sh` script, but make sure you are in the `baryllium` base directory.

The docs are also uploaded to this repository, see `baryllium/docs`. Or you [can just view them online](http://htmlpreview.github.io/?https://github.com/blutorange/baryllium/blob/master/docs/html/index.xhtml).

# Setting up NetBeans

## Composer

This project uses [Composer](https://getcomposer.org) as a dependency management system. You can download it from [their page](https://getcomposer.org/download/). For Windows, there is an installer you can use. For UNIX, you can find a php-composer package in the repositories. Otherwise, follow the [install instruction](https://getcomposer.org/download/) on the download page to install composer to a directory of your choice.

Once you have installed composer, open NetBeans and navigate to tools->options->php->Frameworks&Tools->Composer and select the composer or composer.phar file you installed.

Now you can do a right click on the project and run composer from there. Do a Composer->Update(dev), wait until it is finished, followed by a Composer->Install(dev) to download all the required libraries.

Composer places downloaded dependencies in the directory `baryllium/vendor`. Later, we are going to need some of these files.

## Doctrine2 ORM

Doctrine2 is used as an ORM framework (object relation mapping). It takes care of writing our entities (users, user groups etc.) to the database and retrieving objects from the database.

NetBeans provides integrated support for Doctrine. Doctrine gets downloaded as a composer dependency. Open NetBeans and navigate to Tools->Options->PHP->Frameworks&Tools->Doctrine2. Here you must select the path to the Doctrine executable (a php script). When downloaded with composer, you can find it in the directory /baryllium/vendor/doctrine/orm/bin/doctrine. Under UNIX, the executable flag (`chmod +x`) should be set already, On Windows machines, you will want to select the `/baryllium/vendor/doctrine/orm/bin/doctrine.bat` file instead.

The database connection settings must be configured first, see below.

Now you can access the development tools for creating, updating and dropping the database. Right click on the project and select Doctrine2->Run Command. Here you can select several database manipulation commands. See NetBeans console log output for possible errors.

Alternatively, these commands can also be run from the command line via php. The two most important ones are

Drop all database tables from the configured database.

(UNIX)

> vendor/bin/doctrine orm:schema-tool:drop --force --dump-sql

(WINDOWS)

> vendor/bin/doctrine.bat orm:schema-tool:drop --force --dump-sql

Update the database schema, creating all tables and columns as necessary.

(UNIX)

> vendor/bin/doctrine orm:schema-tool:update --force --dump-sql

(WINDOWS)

> vendor/bin/doctrine.bat orm:schema-tool:update --force --dump-sql

## LESS

We use the CSS preprocessor LESS for our stylesheets. Follow the [instructions from their page](http://lesscss.org/#using-less) to install LESS. Then open NetBeans and navigate to `Tools->Options->HTML/JS->CSS Preprocessors` and select the path to the LESS compiler.

# Configuring the database

First of all, make sure the appropriate driver for the database is installed on your system.

The configuration file is located under `baryllium/private/config/phinx.yml`. These settings should be self-explanatory, so here is just a short description. You can set up three different database configurations, currently the one marked as `default_database` is used.

Options:
* adapter: The database system or type.
* host: Where the database is hosted.
* name: Name of the database to be used. Should be created exclusively for this project, the application may drop all tables during initialisation.
* user: User for accessing the database.
* pass: Password for the user.
* port: Port on which the database server runs.
* charset: Default charset. Should be `utf8`.

# Installing on the web server

Should be mostly rather straightforward, just copy the entire `baryllium` folder. Paths should be relative, so you can put it in some sub directory. 

For now, you need to run doctrine2 update manually to prepare the database, see above.

## Security concerns

You should configure your web server so that the `private`  and `vendor` folder as well as the `baryllium/cli-config.php` file is not accessibly publicly.

## Setting the context path

Open `private/bootstrap.php` and change the value of the variable `contextPath` so that it points to the base directory on the server where you put the project, ie. the durectory which contains `composer.json`.

## Logging

By default, the log is written to `baryllium/private/logs`, but you can change the path in settings file `baryllium/private/config/phinx.yml`. For each mode (production, development, testing), you can set the key `logfile` to the path of the logfile.

# Running the installer

Make sure you did not block the `private` directory first. Now go to `private/php/setup/setup.php`. Enter the details for your database connection and click submit. The installer script now tries to connect to the database and create the schema. When an error occurs, it will be shown. When the schema was created successfully, the configuration is written to the configuration file `private/config/phinx.yml`. This configuration file may also be edited manually later. You may get an error if you (or rather the user running the web server) lacks the proper permissions.

Afterwards, you can create your first user who is also the site adminstrator with global rights. It is used for managing the application.

# Configuring tasks (Cron / Windows Task Scheduler)

This application makes use of [crunz](https://github.com/lavary/crunz), a task scheduler for PHP. You only ever need to configure one task with Cron or Windows Task Scheduler. This task launches `crunz`, which in turn launches other tasks.

See the [official page](https://github.com/lavary/crunz) for more details. In short, have the command  `baryllium/vendor/bin/crunz schedule:run` be executed **every minute** and you are good to go. For cron, the configuration looks like this:

    * * * * * path/to/installation/baryllium/vendor/bin/crunz schedule:run

The crunz configuration file is found at `baryllium/crunz.yml`. You may change the log settings here if you want. By default, no log files are written.

## Dining hall loader tasks

Eventually, there will be an interface. For now, if you want to update the menu from the Mensa Johannstadt automatically every, add an entry to the table `scheduledevent`:

```sql
insert into scheduledevent values(REPLACE_WITH_UNIQUE_ID, 'Extension\\DiningHall\\MensaJohannstadtLoader', 'Updates the menu for the Mensa Johannstadt', null, 'dhall', 'load', true)
```