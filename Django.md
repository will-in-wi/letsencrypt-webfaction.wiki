*In the below instructions, replace ```example_com``` with the domain in question.*

1. In the WebFaction control panel, add a new static application titled something like ```example_com_redirect_to_https```.
2. Create an .htaccess file at ```~/webapps/example_com_redirect_to_https/.htaccess``` with the following contents:

    ```
    RewriteEngine on
    RewriteRule !^.well-known($|/) https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]
    ```
    This will redirect http traffic to https as per [the WebFaction documentation](https://docs.webfaction.com/software/static.html#static-redirecting-from-http-to-https) and [this StackOverflow post](http://stackoverflow.com/a/3414030).
3. In the WebFaction control panel, change your domain and subdomains to HTTPS in the panel to edit the website properties. 
4. In the WebFaction control panel, create a new website for the new static application you created in step #1.
    * Normal website (http)
    * Domains - Add your domain and every subdomain that you would like redirected from http to https.
    * Contents - Add the new application you created in step #1.
5. Use the command with the static app root dir (```--public ~/webapps/example_com_redirect_to_https```)
6. After that an email should be sent to support to install the certificate for the specified domain (and subdomains).
7. Go to your webfaction console and under Domains/Websites verify the SSL cert has been added on the SSL panel
8. Associate this with the SSL application you created above. Note that you will need to switch from the shared certificate set in step 3, to the certificate created in step 5 in the security dropdown list for the website.

## Alternatives

Alias your apache config to point at a different folder: https://github.com/will-in-wi/letsencrypt-webfaction/issues/85