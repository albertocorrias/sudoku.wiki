Steps to deploy on a Digital Ocean Droplet

The key online tutorial that was followed is [at this link](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04).

Some important differences
* Databases. Here, in the `settings.py`, the solution proposed in Django official documentation for PostgreSQL is used (see [here](https://docs.djangoproject.com/en/4.0/ref/databases/#postgresql-notes))

* The virtual environment where django and the dependencies are installed is within the sudoku_site directory (upon creation, the virtualenv facility  kindly and smartly automatically placed a .gitignore file to ignore the whole thing for git purposes).

* [This guide](https://levelup.gitconnected.com/how-to-deploy-a-django-web-app-on-digitalocean-ubuntu-20-04-server-a3c082d5294d) was also used, particularly the SSL certificates obtained via cert-bot
```
sudo apt-get install python-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

## Development workflow

* Develop on machine where the environment variable DEBUG is defined and set to True (e.g., put it in .bashrc)
* Develop and test locally via `python manage.py runserver` and navigate with the browser to `http://127.0.0.1:8000/`
* Once OK, commit and push to the github repository
* On the Digital Ocean droplet, login via ssh (or using the fancy online console), navigate to the correct directory `cd sudoku`,  and then `git pull` to pull the changes
* If the changes involve the database: ```python ./manage.py migrate```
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

## Note on environmental variables

It turns out that, on the production server, the environmental variables were not read correctly. The settings.py file has lines like
```
SECRET_KEY = os.getenv("DJANGO_SECRET_KEY", get_random_secret_key())
```
and
```
EMAIL_HOST_USER = os.environ.get('EMAIL_USER')
```

The SECRET_KEY is used by the Django sessions (among other things), which affects login, and also starting a timed session. In theory, not finding the environmental variable would trigger the ```get_random_secret_key``` method. However, according to [this post](https://stackoverflow.com/questions/24036831/django-login-session-not-sticking), generating the key within the settings file does not work in production. The naive approach of putting the environmental variables in the ```~/.bashrc``` file does not work as those are only relevant to that shell and the app may be run by something else. This also explains why everything works in development, where those variables are set in ```~/.bashrc```. 

The issue was confirmed to be about environmental variables because I tried (for a short while) to hardcode one in the settings.py file and everything worked. Hardcoding everything in the settings.py file is not ideal for security reasons though, especially the secret key and email passwords. It also creates a mess with the git version control (if I want a different copy on the server). 

Steps tried:

 * Following [this page](https://help.ubuntu.com/community/EnvironmentVariables#Setting_values_to_environment_variables), edited the /etc/environment on the server to define the variables. That did not work, using double quotes for the variables. My shell does see the variables (note that I had to remove a '#' from the secret key because it was truncating the string there), but the app doesn't.

 * I tried dealing with the "sudo caveat" also mentioned at [this page](https://help.ubuntu.com/community/EnvironmentVariables#Setting_values_to_environment_variables), in case the app is run as "sudo". Adding the line ```Defaults env_keep += "EMAIL_USER EMAIL_APP_PASSWORD DJANGO_SECRET_KEY DEBUG"``` to /etc/sudoers did not work

 * Tried [python-dotenv](https://stackoverflow.com/questions/62925571/how-do-i-use-env-in-django). Steps:
    * Activate virtual environment  ```source path_to /bin/activate```
    * install with ```pip install python-dotenv```
    * Created a ```.env``` file with the variables. 
    * Modified the settings.py file as per
    * Added ```.env``` to .gitignore as this must not go public.

 