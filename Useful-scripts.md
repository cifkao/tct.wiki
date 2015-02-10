* Add a tweet to the database:

    ```sh
    cake twitter addTweet 499935668366503938
    ```

* Submit a post for translation:

    ```sh
    cake post translate 10 cs,en
    ```

* Send an arbitrary Twitter API GET request:

    ```sh
    cake twitter get statuses/show.json?id=210462857140252672 
    ```

* Dump various kinds of data:

    ```sh
    cake dump tweets
    cake dump translations
    cake dump dailyTranslations   # translations from the last 24 hours
    cake dump parallel en cs      # creates a parallel corpus of all human translations
                                  # from en to cs (replace with language codes
                                  # of your choice)
    ```

See [[How to install]] for other important scripts.