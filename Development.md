# PHP docs

This project uses [phpDox](http://phpdox.de/) for generating documentation from the source files. I also tried ApiGen, but it does not seem to support PHP7 return type hints.

There is a phpdox.xml file in the `baryllium` directory, so just download phpDox, go to that directory and run `phpdox`. Or use the `baryllium/docs.sh` script, but make sure you are in the `baryllium` base directory.

The docs are also uploaded to this repository, see `baryllium/docs`. Or you [can just view them online](http://htmlpreview.github.io/?https://github.com/blutorange/baryllium/blob/master/docs/html/index.xhtml).

# Setting up NetBeans

## Composer

This project uses [Composer](https://getcomposer.org) as a dependency management system. You can download it from [their page](https://getcomposer.org/download/). For Windows, there is an installer you can use. For UNIX, you can find a php-composer package in the repositories. Otherwise, follow the [install instruction](https://getcomposer.org/download/) on the download page to install composer to a directory of your choice.

Once you have installed composer, open NetBeans and navigate to tools->options->php->Frameworks&Tools->Composer and select the composer or composer.phar file you installed.

Now you can do a right click on the project and run composer from there. Do a Composer->Update(dev) and wait until it is finished. This will download all the required libraries. Do not run `update` unless necessary, as `install` ensures you get the library versions we actually tested and developed with.

Composer places downloaded dependencies in the directory `baryllium/vendor`. Later, we are going to need some of these files.

## Doctrine2 ORM

Only needed for development. The database is setup automatically during setup.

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

Only needed for development. The CSS files are included.

We use the CSS preprocessor LESS for our stylesheets. Follow the [instructions from their page](http://lesscss.org/#using-less) to install LESS. Then open NetBeans and navigate to `Tools->Options->HTML/JS->CSS Preprocessors` and select the path to the LESS compiler.

# Configuring the system

First of all, make sure the appropriate driver for the database is installed on your system.

The configuration file is located at `baryllium/private/config/phinx.yml`. These settings should be self-explanatory, so here is just a short description. You can set up three different database configurations, currently the one marked as `default_database` is used.

Please note that you can change most of these settings during setup and from the administration page.

Mail options:
* system_mail_address: The mail address (FROM header) used for sending system mails.
* mail: May be either `php` or `smtp`, for the default PHP mailer or an external SMTP server. When you select the later, you can enter the SMTP settings.
* smtp: SMTP options
  * host
  * port
  * user
  * pass
  * secure: true for SSL, false for TLS
  * persistent: Whether the connection should be persistent (?)
  * timeout: Connection timeout in seconds.
  * bindto: [Used to specify the IP address (either IPv4 or IPv6) and/or the port number that PHP will use to access the network. The syntax is ip:port for IPv4 addresses, and [ip]:port for IPv6 addresses. Setting the IP or the port to 0 will let the system choose the IP and/or port.](http://php.net/manual/en/context.socket.php)

Database options:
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

