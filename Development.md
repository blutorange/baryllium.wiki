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

# Configuration file

The configuration file is located at `baryllium/private/config/phinx.yml`. Most of these settings should be self-explanatory, but see below for a description. You can set up three different database configurations, and the option `default_database` controls which is used.

Please note that the configuration file is created automatically for you by the setup guide. Soon you will also be able to change these settings as an administrator via the web interface.

* system_mail_address: The mail address (FROM header) used for sending system mails.
* is_encrypted: Either `true` or `false`. When `true`, you need to provide a private key, either via this configuration file itself (development only) or via one of the methods described in `Setup and install`.
* private_key: The master key. Only when in development or testing mode.
* security
  * remember_me_timeout: In seconds. When user sessions authenticated via a remember me cookie are timed out.
  * same_site: For the remember me cookie. Either `lax` or `strict`
  * http_only: For the remember me cookie. Whether the cookie is not available to JavaScript. Either `true` or `false`
  * session_secure: For the remember me cookie. Whether the cookie is sent only via HTTPS. Either `true` or `false`
  * session_timeout: Obsolete.
the later, you can enter the SMTP settings.
* paths
  * doctrine_proxy
  * public_server
  * local_server
  * migrations
  * seeds
  * context
* environments All defined environments, such as for production and testing.
  * default_migration_table
  * default_database The currently active environment. Should be one of 'production`, `development`, or `testing`.
    * [environment-name] 
      * logfile: Path to the logfile where, well guess, logging messages are written to.
      * mail: How to send mails. Either `php` for PHP's built-in `send` or `smtp` for an external mail server. When you select smtp, the options below.
      * smtp: SMTP options. Applies only when `mail` is set to `smtp`.
        * host SMTP host, eg. `smtp.gmail.com`
        * port SMTP port, eg. 443.
        * user Username
        * pass Password for the username.
        * secure: true for SSL, false for TLS
        * persistent: Whether the connection should be persistent (?)
        * timeout: Connection timeout in seconds.
        * bindto: [Used to specify the IP address (either IPv4 or IPv6) and/or the port number that PHP will use to access the network. The syntax is ip:port for IPv4 addresses, and [ip]:port for IPv6 addresses. Setting the IP or the port to 0 will let the system choose the IP and/or port.](http://php.net/manual/en/context.socket.php)
      * database Database options.
        * adapter: Used by Phinx, such as `mysql`.
        * driver: Used by Doctrine, such as `pdo_mysql`.
        * host: Where the database is hosted.
        * name: Name of the database to be used. Should be created exclusively for this project, the application 
may drop all tables during initialisation.
        * user: User for accessing the database.
        * pass: Password for the user.
        * port: Port on which the database server runs.
        * charset: Default charset. Should be `utf8`.
        * collation Such as `utf8_general_ci`.

# Installing on the web server

Should be mostly rather straightforward, just copy the entire `baryllium` folder. Paths should be relative, so you can put it in some sub directory. 

For now, you need to run doctrine2 update manually to prepare the database, see above.

