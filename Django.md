*Note: This is a work in progress. The maintainer of this utility is not very familiar with Django, so these instructions are a best guess. If you understand Django and can help improve these docs, please open a ticket!*

## Option 1

*Originally suggested here: https://github.com/will-in-wi/letsencrypt-webfaction/issues/7#issuecomment-204207882*

1. Activate https on the django app website.
2. Add a new static app and create the associated website with the same domain but no ssl
3. Use the command with the static app root dir (--public ~/webapps/new_static_app)
4. After that an email should be sent to support to install the certificate for the specified domain.
5. Finally, use the newly created static app to redirect http traffic to https as described in [the WebFaction documentation](https://docs.webfaction.com/software/static.html#static-redirecting-from-http-to-https). Make sure to exclude `.well-known` and subdirectories from the redirect to allow the automatic renewal to work.

## Option 2

Django does not serve static files directly, so if you have image assets or such with Django, you will have set up a `STATIC_ROOT`.
https://docs.djangoproject.com/en/1.9/howto/static-files/deployment/

You will have also set up a `STATIC_URL` from which the files are served:
https://docs.djangoproject.com/en/1.9/howto/deployment/wsgi/modwsgi/#serving-files

You will need to make sure that this is the same domain you want secured with LE, and you will want to specify that `STATIC_FILES` can be served from the root of the domain.

## Option 3

Alternatively, you can probably create a folder such as `/home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/` and then add something like the following to your `.htaccess`:

    Alias .well-known /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/.well-known

    <Directory /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt>
      Require all granted
    </Directory>

Then you would run the client with `--public /home/myuser/webapps/mydjangoapp/mydjangoapp/letsencrypt/`.