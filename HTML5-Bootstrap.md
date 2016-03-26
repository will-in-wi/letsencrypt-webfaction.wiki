In your HTML5 Bootstrap `.htaccess` file, you may have a directive like the following:

    # Block access to hidden files and directories.
    # This includes directories used by version control systems such as Git and SVN.

    <IfModule mod_rewrite.c>
        RewriteCond %{SCRIPT_FILENAME} -d [OR]
        RewriteCond %{SCRIPT_FILENAME} -f
        RewriteRule "(^|/)\." - [F]
    <IfModule>

This blocks all folder which start with a dot from being accessed. This breaks the verification as it creates a folder beginning with a dot (`.well-known`). You will want to either make the rule more specific or comment it out entirely.

NOTE: If you come up with a regex that ignores the ACME verification directory but blocks everything else, please add it to this page.