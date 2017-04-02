## Running Verse locally
Verse is run in production with the help of `dokku`, `gunicorn` and
`whitenoise`, which means it's Heroku/Foreman/Honcho (and Procfile in general)
compatible:

```shell
$ pip3 install -r requirements.txt
$ export SECRET_KEY='...'
$ heroku local web
$ ...
$ foreman start
$ ...
$ honcho start
$ ...
```

It uses environment variables to manage configuration variables and you need
at least `SECRET_KEY` set to run it locally. Redis (for caching and Celery) is
also recommended but should't be required.

You can also run it as a regular Django project:

```shell
$ pip3 install -r requirements.txt
$ export SECRET_KEY='...'
$ python verse/manage.py migrate
$ python verse/manage.py runserver
```

### Configuration
Verse uses `python-decouple` and `dj-database-url` to manage configuration
variables. You can have a look at the settings file to see what values are
configurable, but for reference here are the ones that I use locally:

```shell
$ cat .env
SECRET_KEY='...'
DEBUG=True
DATABASE_URL='postgres://localhost/verse'
REDIS_CACHE_URL='redis://127.0.0.1:6379/0'
CELERY_BROKER_URL='redis://127.0.0.1:6379/1'
GITHUB_TOKEN='...'
```