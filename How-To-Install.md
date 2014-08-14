* Install Apache, MySQL and PHP

* Turn on `mod_rewrite` (e.g. `a2enmod rewrite`)

* Install `php5-imap` module

* Clone the repository:

        git clone https://github.com/cifkao/tct.git
        git submodule init
        git submodule update

* In Apache configuration:
    * set tct/src as `DocumentRoot`
    * set `AllowOverride FileInfo` for the root directory

* `cd tct/src`

* Set permissions for app/tmp:

        chmod 777 app/tmp app/tmp/* app/tmp/cache/*

* Create .htaccess and app/webroot/.htaccess:

        cp .htaccess.default .htaccess
        cp .htaccess.default .htaccess

* Add a `RewriteBase` directive to both .htaccess files if needed

* Create config files and edit them:

        cd tct/src/app/Config
        cp core.local.php.default core.local.php
        cp database.php.default database.php
        cp mail.php.default mail.php
        cp twitter.php.default twitter.php

* Load the database structure:

        ./bin/cake schema create
