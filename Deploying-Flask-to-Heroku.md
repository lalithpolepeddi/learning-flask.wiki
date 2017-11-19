1. Install the Gunicorn web server.
    
    ```bash
    $ pip install gunicorn
    ```

2. Create a requirements file listing the app's dependencies.

    ```bash
    $ pip freeze > requirements.txt
    ```

3. Add a text file named **Procfile** with this line. This will tell Heroku to run the Flask app using Gunicorn.

    ```
    web: gunicorn routes:app
    ```

    The project folder ends up looking like this.
    ![Project folder](https://www.dropbox.com/s/furfszhwt8cst2a/learning-flask.png?raw=1)

4. Add a text file named **runtime.txt** with this line. This will tell Heroku what Python version to use.
    
    ````
    python-2.7.14
    ````

4. Use Git to commit all changes 

    ```bash
    $ git add .
    $ git commit -m "Heroku config"
    ```

5. Create a new subdomain on Heroku for the app:

    ```bash
    $ heroku create --buildpack heroku/python
    ```

6. Add a Postgres database to your production app

    ```bash
    $ heroku addons:create heroku-postgresql
    ```

7. Log in to your new Postgres database, and create a `users` table in it

    ```bash
    $ heroku pg:psql
    ```

    ```sql
    => CREATE TABLE users (
      uid serial PRIMARY KEY,
      firstname VARCHAR(100) not null,
      lastname VARCHAR(100) not null,
      email VARCHAR(120) not null unique,
      pwdhash VARCHAR(100) not null
    );
    ```

8. Update **routes.py** with URL for your new Postgres database. To do this, first type:
    
    ```bash
    $ heroku config
    === tranquil-ridge-5048 Config Vars
    DATABASE_URL: postgres://user3123:passkja83kd8@ec2-117-21-174-214.compute-1.amazonaws.com:6212/db982398
    ```

    Copy value of `DATABASE_URL` and [update line 7 in **routes.py**](https://github.com/lpolepeddi/learning-flask/blob/master/section-7/routes.py#L7).

9. Finally use Git to deploy the app to Heroku:

    ```bash
    $ git push heroku master
    ```

10. That's it! The app is live. Open it up by typing

    ```bash
    $ heroku open
    ```

    This will open up your app in the browser.

11. Visit your app and create a new account. After signing up for the app, log back into your production database and make sure that the `users` table has stored your data:
    
    ```bash
    $ heroku pg:psql
    ```

    ```sql
    => SELECT * from users;
    ```