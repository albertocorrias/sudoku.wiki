Steps to deploy on a Digital Ocean Droplet

The key online tutorial that was followed is [at this link](https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-ubuntu-20-04).

Some important differences
* Databases. Here, the `settings.py` file examines the "DEBUG" environmental variable. If True, then the DATABASES setting suggested in the tutorial is used. If not (as in the production server), then the solution proposed in Django official documentation is used (see [here](https://docs.djangoproject.com/en/4.0/ref/databases/#postgresql-notes))

* The virtual environment where django and the dependencies are installed is within the sudoku_site directory (upon creation, the virtualenv facility  kindly and smartly automatically placed a .gitignore file to ignore the whole thing for git purposes).

* [This guide](https://levelup.gitconnected.com/how-to-deploy-a-django-web-app-on-digitalocean-ubuntu-20-04-server-a3c082d5294d) was also used, particularly the SSL certificates obtained vis cert-bot
```
sudo apt-get install python-certbot-nginx
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com
```

## Development workflow

* Develop on machine where the environment variable DEBUG is defined and set to True (e.g., put it in .bashrc)
* Develop and test locally via `python manage.py runserver` and navigate with the browser to `http://127.0.0.1:8000/`


