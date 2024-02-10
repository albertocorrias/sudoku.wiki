This page keeps track on the progresses for use handling

* First step was to add ```path("accounts/", include("django.contrib.auth.urls"))``` to the urls.py file at the **site** level, not the app one. Then enable the ```'django.contrib.auth.middleware.AuthenticationMiddleware'``` under stetings.py.
* The templates are under templates/registration. They have been customized.

# Sending reset emails

The best resource is [this YouTube video](https://www.youtube.com/watch?v=NdE-Lg2A-zw) which specifies the steps

1. Created a gmail account
2. Enables 2-factor authentication
3. Generate an app password

The video links to a gist that specifies the settings.py
```
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_HOST_USER = 'YOUR EMAIL ADDRESS'
EMAIL_HOST_PASSWORD = 'your_app_password_here'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
DEFAULT_FROM_EMAIL = 'SOME MESSAGE <noreply@YOURDOMAIN.COM>'
```
[This other video](https://www.youtube.com/watch?v=-tyBEsHSv7w) has a better solution for how to indicate EMAIL_HOST_USER and EMAIL_HOST_PASSWORD

```
EMAIL_HOST_USER = os.environ.get('EMAIL_USER')
EMAIL_HOST_PASSWORD = os.environ.get('EMAIL_APP_PASSWORD')
```
which is much better because it allows to put the settings.py under git (and public) and then set user and password as environment variables on the development machine as well as the production server.

**Important note on the environment variables**. Use single quotes in /etc/environment file to avoid issue with strange characters.

# Limiting password reset to registered active users

I found out that the default Django [PasswordResetForm](https://github.com/django/django/blob/main/django/contrib/auth/forms.py) does not check (any longer), and provide a useful ```get_user``` method that sorts out who should and who should not receive emails. The [Django docs](https://docs.djangoproject.com/en/4.1/topics/auth/default/#django.contrib.auth.views.PasswordResetView) claim that it is actually unsafe to tell the user whether or not the email is in the database. The **default implementation** will NOT send any email if the user email is not in the database. It appears that the lack of error message for a password reset of a non-existing email is intended and, probably, it is the best-practice.

I decided to follow the safest default implementation and NOT warn the user if the email is not in the database.   

