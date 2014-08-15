## Prerequisities
* Apache
* MySQL
* PHP 5
* php5-curl
* php5-imap

## Installation
* Turn on `mod_rewrite` (e.g. `a2enmod rewrite`)

* Clone the repository:

        git clone https://github.com/cifkao/tct.git
        git submodule init
        git submodule update

* In Apache configuration:
    * set tct/src as `DocumentRoot`
    * set `AllowOverride FileInfo` for the root directory (this is needed for mod_rewrite to work)

* Set permissions for app/tmp by running the following in tct/src:

        chmod 777 app/tmp app/tmp/* app/tmp/cache/*

* Create .htaccess and app/webroot/.htaccess:

        cp .htaccess.default .htaccess
        cp .htaccess.default .htaccess

* Add a `RewriteBase` directive to both .htaccess files if needed

* Create config files in app/Config, then edit them:

        cp core.local.php.default core.local.php
        cp database.php.default database.php
        cp mail.php.default mail.php
        cp twitter.php.default twitter.php

* Load the database structure:

        ./bin/cake schema create

* Load database data from the data directory
