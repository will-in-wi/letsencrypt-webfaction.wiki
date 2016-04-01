*Note: This is in progress. The maintainer of this utility is not very familiar with Django, so these instructions are a best guess. If you understand Django and can help improve these docs, please open a ticket!*

*Note 2: Another (known working) solution is available here: https://github.com/will-in-wi/letsencrypt-webfaction/issues/7#issuecomment-204207882*

Django does not serve static files directly, so if you have image assets or such with Django, you will have set up a `STATIC_ROOT`.
https://docs.djangoproject.com/en/1.9/howto/static-files/deployment/

You will have also set up a `STATIC_URL` from which the files are served:
https://docs.djangoproject.com/en/1.9/howto/deployment/wsgi/modwsgi/#serving-files

You will need to make sure that this is the same domain you want secured with LE, and you will want to specify that `STATIC_FILES` can be served from the root of the domain.

Alternatively, you can probably create a folder such as `/home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/` and then add something like the following to your `.htaccess`:

    Alias .well-known /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/.well-known

    <Directory /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt>
      Require all granted
    </Directory>

Then you would run the client with `--public /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/`.