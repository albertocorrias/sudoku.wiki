Steps to deploy on a Digital Ocean Droplet

The key online tutorial that was followed is [at this link](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04).

Some important differences
* Databases. Here, in the `settings.py`, the solution proposed in Django official documentation for PostgreSQL is used (see [here](https://docs.djangoproject.com/en/4.0/ref/databases/#postgresql-notes))

* The virtual environment where django and the dependencies are installed is within the sudoku_site directory (upon creation, the virtualenv facility  kindly and smartly automatically placed a .gitignore file to ignore the whole thing for git purposes).

* Within the virtual environment, one needs to run ```pip install python-dotenv``` to install [Python-dotenv](https://pypi.org/project/python-dotenv/). See issue #10. The .env file is in the productions server and ignored by git.

* [This guide](https://levelup.gitconnected.com/how-to-deploy-a-django-web-app-on-digitalocean-ubuntu-20-04-server-a3c082d5294d) was also used, particularly the SSL certificates obtained via cert-bot
```
sudo apt-get install python-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

## Development workflow

* Develop on machine where all dependencies are installed the same way as in the server guide linked above (i.e., including using a virtual environment). On the development machine only, you must add ```export DEBUG=True``` at the bottom of the file ```sudoku_env/bin/activate``` (and maybe restart the environment). One may also have to install [Python-dotenv](https://pypi.org/project/python-dotenv/) (see above and issue #10), if necessary. The ".env" file (see issue #10), the .pgpass and pg_service.conf files (see below on this page) also need to be there.
* Develop and test locally via `python manage.py runserver` and navigate with the browser to `http://127.0.0.1:8000/`
* Once OK, commit and push to the github repository
* On the Digital Ocean droplet, login via ssh (or using the fancy online console), navigate to the correct directory `cd sudoku`,  and then `git pull` to pull the changes
* If the changes involve the database: ```python ./manage.py migrate``` (on a new development machine this is needed)
* If the changes involve CSS, Javascript or other static resources. First activate the virtual environment from the sudoku_site/sudoku_env directory
```
source sudoku_env/bin/activate
```
Then, from within the environment run `./manage.py collectstatic` which will prompt a 'are you sure?' question. Then you can deactivate the environment with `deactivate`.
* the next steps are to restart gunicorn
```
sudo systemctl daemon-reload
sudo systemctl restart gunicorn
```
## Note on database connection

This project uses PostgreSQL. The connection parameters were set following [the official Django documentation](https://docs.djangoproject.com/en/4.1/ref/databases/#postgresql-notes). A few notes while debugging

* What follows works only with Django 4.1 (I had to upgrade within the virtual environment with `pip install django --upgrade`). As mentioned [here](https://stackoverflow.com/questions/71389479/cant-connect-to-postgres-from-django-using-a-connection-service-file-on-window), it doesn't quite work the same with Django 4.0.X

* The .pg_service.conf file is placed in the ~/ directory (both in development machine and on the production server) and looks like this
```
[sudoku_service]  <-- NOTE: this must match the name in the settings.py
host=localhost
user=USER SET AS DB USER
dbname= NAME OF DATABASE
port=5432
```
* One of the key issues (which is not very clear in the Django docs) is that the passfile (.pgpass) MUST be placed in the BASE_DIR directory in the settings.py file (this is normally the main directory of the project). See [here](https://stackoverflow.com/questions/71337173/django-4-connection-to-postgresql-using-passfile-fe-sendauth-no-password-supp) for more details. The `chmod 0600 .pgpass` command must also be run. The .pgpass file is NOT under version control. A copy is in the production server and should be copied in all development machines (it is ignored by git using .gitignore)

* If any of the steps above is not correct (e.g., wrong file locations, wrong permissions, etc), the server simply throws a "Server Error (5000)" message and you would find an SSL handshake error in the nginx error log.


## Environment variables
As of bc25b9f070cf9a4f616508f929688dd31cbe2c01 and 99e0e2a7e9588aedf10a089411153a28638dd212, we use the django-environ package (```pip install django-environ```). This requires a .env file to be placed in the same directory as the settings.py file. It must contain (no spaces!!!) 
```
DEBUG=False
DJANGO_SECRET_KEY=*********
EMAIL_USER=lisudoku.org@gmail.com
EMAIL_APP_PASSWORD=**********
```
Note the debug=False for production. The app password is obtained from gmail (see video linked above)

 