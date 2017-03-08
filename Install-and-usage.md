I chose NetBeans for this project as this is the most popular IDE among us. Turning it into an IDE-independent project is too much effort for now. Thus you can find NetBeans specific files in this repository.

So first of all, download and install [NetBeans](https://netbeans.org/).

# PHP

We use PHP 5 for this project, as PHP 7 is not yet that well supported (?).

# Setting up NetBeans

This project uses [Composer](https://getcomposer.org) as a dependency management system. You can download it from [their page](https://getcomposer.org/download/). For Windows, there is an installer you can use. For UNIX, you can find a php-composer package in the repositories. Otherwise, follow the [install instruction](https://getcomposer.org/download/) on the download page to install composer to a directory of your choice.

Once you have installed composer, open NetBeans and navigate to tools->options->php->Frameworks&Tools->Composer and select the composer or composer.phar file you installed.

# Install and usage