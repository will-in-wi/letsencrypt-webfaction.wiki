You will probably need to modify your htaccess file to change a line to:

```
RewriteCond %{REQUEST_URI} !^/.well-known/acme-challenge/.*
```

OwnCloud >=9 has fixed this.