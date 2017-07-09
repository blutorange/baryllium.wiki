I chose NetBeans for this project as this is the most popular IDE among us. Turning it into an IDE-independent project is too much effort for now. Thus you can find NetBeans specific files in this repository.

So first of all, download and install [NetBeans](https://netbeans.org/).

# PHP

We use PHP 7.0 for this project for now. When a PHP5 version is needed, there is a [PHP 7 to 5 transpiler](https://github.com/spatie/7to5) we can use (create a new branch), or convert it ourselves. We use mostly the type hinting features, but these are too awesome too miss.

## ext-intl

You should enable the [intl extension](http://php.net/manual/en/book.intl.php) for locale aware sorting and more.

# Cache

You need to enable some cache, such as APC, APCU, memcache, memcached or Redis.

# Composer

If you clone the git, you need to run `composer --install` before you can start the application. [Get Composer](https://getcomposer.org). If you haven't got npm installed, you will get an error message after it says `Installing NPM dependencies`. You can ignore this error if you're not a developer.

# First setup

Put all files wherever your server directory is located. Then create an empty file with the name `FIRST_INSTALL` in the that directory.

For this guide, let's assume your server root is `http://example.com` and this project was placed in `http://example.com/baryllium`. 

Open `http://example.com/baryllium` in your browser and you will be redirected to the setup page. In case you are not redirected, navigate to `http://example.com/baryllium/private/php/setup/setup.php`.

Enter the details such as database and mail server settings, then click submit. Now the database is initialized and all necessary tables are created, this may take a while.

Once it finishes, you will get your freshly generated private key for the application. Make sure you keep it somewhere safe. When the application starts, you need to provide this key to unlock it, and is then stored in memory (cache).

To unlock the application, you can:
- Visit any page and specify the URL parameter `pk`. Note that this requires you to access it locally, ie. `localhost` or `172.0.0.1`. For example, `http://localhost:8022/public/unlock.php?pk=my_private_key`.
- Via the command line as either a parameter `php public/unlock.php --private_key=my_private_key` or via an environment variable `MOOSE_PK=my_private_key php public/unlock.php`. Note that this would require the cache to be enabled on the command line and in-sync with the server's. Command line authentication is also useful when you want to use the Doctrine CLI tools.

You could also use a keystore and create a bash script such as

```bash
curl http://127.0.0.1:80/public/unlock.php?pk=`pass Moose/pk`
```

Next, click the link to set up an account for the administrator. Fill in the details and click submit. Now you can sign in with you new admin accout, use the username `sadmin`.

## Security concerns

You should configure your web server so that the `private`  and `vendor` directory as well as the file `/crunz.yml` are not accesible publicly.

@deployers The file `baryllium/cli-config.php` should be deleted. You should also delete the directories `docs`, `nbproject` and `planning`. (@contributors: Do not delete these files on github!)

## Setting the context path

Open `private/bootstrap.php` and change the value of the variable `contextPath` so that it points to the base directory on the server where you put the project, ie. the durectory which contains `composer.json`.

## Logging

By default, the log is written to `baryllium/private/logs`, but you can change the path in settings file `baryllium/private/config/phinx.yml`. For each mode (production, development, testing), you can set the key `logfile` to the path of the logfile.

# Configuration file

The configuration file is located at `private/config/phinx.yml`. This configuration file may also be edited manually later, but note that it is encrypted in production mode. I'll provide a user interface soon.

Also, you may wish to move the configuration file to some location outside the web directory. To do so, first copy the configuration file to the new location, then edit the original configuration file like this:

```yaml
delegate: /path/to/real/file
```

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