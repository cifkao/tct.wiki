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

* Set permissions for src/app/tmp and its subdirectories so that the web server can create and modify files.

* Create src/.htaccess and src/app/webroot/.htaccess run(in src folder):

    ```sh
    cp .htaccess.default .htaccess
    cp app/webroot/.htaccess.default app/webroot/.htaccess
    ```

* Add a `RewriteBase` directive to both .htaccess files if needed

* Create config files in app/Config, then edit them:

    ```sh
    cp core.local.php.default core.local.php
    cp database.php.default database.php
    cp mail.php.default mail.php
    cp twitter.php.default twitter.php
    ```

* Create a database with name you used in database.php config file, if needed

* Load the database structure:

    ```sh
    ./bin/cake schema create
    ```

* Load database data from the data directory

* Important scripts:
  * For fetching new Tweets _and_ submitting them for translation. Replace 'cs' with a comma-separated list of target languages. Note that due to Twitter rate limits, no more than 15 requests can be made per 15 minute window.

      ```sh
      cake twitter pull cs
      ```

  * For fetching translations via e-mail.

      ```sh
      cake mail pullTranslations
      ```

  * For cleaning up expired data.

      ```sh
      cake cleanup
      ```

    You will probably want to run these periodically. Make sure that they can create and modify files in the src/app/tmp directory.

* Other useful scripts:
  * For dumping various kinds of data:

      ```sh          
      cake dump tweets
      cake dump translations
      cake dump dailyTranslations   # translations from the last 24 hours
      cake dump parallel en cs      # creates a parallel corpus of all human translations
                                    # from en to cs
                                    # (replace with language codes of your choice)
      ```