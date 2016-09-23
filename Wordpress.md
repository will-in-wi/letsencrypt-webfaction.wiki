*Thanks to @ElectricFeet for contributing this guide!*

This is a step-by-step guide for:

- installing a Let's Encrypt certificate ...
- ... using *LetsEncrypt WebFaction* ...
- ... for a simple WebFaction WordPress site ...
- ... using a Mac.

This guide is written with (relative) newbies in mind. If you managed to set up a WordPress website with WebFaction, you should be able to complete these steps.

## <a name="before"></a>Before you start

***IMPORTANT:*** you should read the [LetsEncrypt WebFaction readme](https://github.com/will-in-wi/letsencrypt-webfaction/blob/master/README.md) before starting these steps. Don't worry too much if you don't understand it all; it will become clearer as you go through these steps.

You will need to know, or have, the following:

- Your WebFaction username (referred to here as `username` &mdash; the WebFaction user name that you use to sign on to the WebFaction control panel), together with its password.

- Your WebFaction servername (referred to here as `web123.webfaction.com`) &mdash; your server's name, as shown in the "Web Server" widget on the dashboard of your WebFaction control panel).

- An email address associated with your WebFaction account (referred to here as `you@youremail.com`). Note that if you have a Gmail account you will have to go through a few extra steps. You may find it easier to create a WebFaction email address just for this process and forward its emails to Gmail (the [WebFaction Email documentation](https://docs.webfaction.com/user-guide/email.html) explains how). Make sure that any new email that you create for this purpose is associated with your WebFaction account (in the WebFaction control panel, see "Contacts" under the "ACCOUNT" tab).

- The domain(s) for which you would like to create certificates. This guide assumes you have 2 domains (referred to as `yourdomain.com` and `www.yourdomain.com`); that they are both associated with an unencrypted (http) WebFaction website (called `yoursite`), and they are served from a WebFaction app (called `yourapp`).

	To see the names of your WebFaction websites or apps, sign in to the WebFaction control panel and select "Websites" or "Applications" under the "DOMAINS / WEBSITES" tab.

- The folder of the WebFaction app that serves your WordPress website. If you installed WordPress using a standard WebFaction installation then the folder that serves your site will be called `webapps/yourapp`. If you installed WordPress yourself, rather than through the standard WebFaction installation, you may have chosen to install in a folder such as `webapps/yourapp/wordpress`. In either case, the folder you need is the one that contains the file `index.php`.

	In this guide, this folder is referred to as `yourappsfolder`. Substitute it with the correct folder name (for example, `yourapp` or `yourapp/wordpress`), depending on your setup.

	***IMPORTANT:*** Your WebFaction website name is not the same thing as your WebFaction app name. You need to refer to your app folder name here, not your website name.

- An FTP client that supports Secure FTP (see the WebFaction guide on [connecting with FTP](https://docs.webfaction.com/user-guide/access.html#connecting-with-ftp) for more information). Alternatively, you can skip using SFTP if you are comfortable navigating and manipulating/editing files through an SSH session to your server.

## Login to your WebFaction server using SSH
(See the [WebFaction guide on SSH](https://docs.webfaction.com/user-guide/access.html#ssh) if you have problems.)

1. Open the Terminal app (you should find this in Finder > Applications > Utilities).

2. At the command line, enter `ssh username@web123.webfaction.com` (substituting `username` with your WebFaction username and `web123` with your WebFaction servername) and press `Enter`.

3. Enter your WebFaction password and press `Enter`.

Note that the first time you do this, you will probably get an error like this:

	The authenticity of host 'web123.webfaction.com 11.22.33.444' can't be established.
	ECDSA key fingerprint is SHA256: ... (hash)...
	Are you sure you want to continue connecting (yes/no)?

This is normal the first time you connect to a server, because your Mac cannot know whether the key that is being sent to it really belongs to the server you're trying to connect to. Respond `yes` to the question, so that your Mac will allow you to connect. Subsequent connections will work fine, as your Mac stores the server details for next time.

## Install *LetsEncrypt WebFaction* and set some variables

***IMPORTANT:*** You only need to follow the steps in this section **once** per WebFaction account. If you have previously installed *LetsEncrypt WebFaction* for this WebFaction user, then you don't need to do it again. However, it's always a good idea to upgrade to the latest version of *LetsEncrypt WebFaction* before using it (see the [readme on how to upgrade](https://github.com/will-in-wi/letsencrypt-webfaction/blob/master/README.md#upgrading)).

This section uses the "System Ruby" (simpler) installation.

1. Enter the command:

		GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib gem2.2 install letsencrypt_webfaction

	After a few moments, a series of messages should appear. Give the process time to complete, at which point the final messages should look something like this:

		Done installing documentation for thread_safe, tzinfo, i18n, activesupport, securecompare, bindata, url_safe_base64, multi_json, json-jwt, mime-types-data, mime-types, mail, pony, multipart-post, faraday, acme-client, letsencrypt_webfaction after 32 seconds
		17 gems installed

2. Logon to FTP via Secure FTP (alternatively, if you can find your way around and edit files via SSH, do it that way).

3. Locate the file `.bash_profile` in your home folder (your home folder is where your `webapps` folder is). If you cannot see it, make sure that your FTP client is displaying hidden files (a dot/period at the beginning of the file name makes it a "hidden" file).

4. Edit the `.bash_profile` file, either via the command line/SSH, or through your FTP client.

	*[Note that if you use Apple's TextEdit to edit the file, then you need to make sure that the text is saved in Plain text format. To do this, go to File > Preferences and:*

	- *in the "New Document" tab, check "Plain text" and uncheck "Smart quotes" and "Smart dashes"*

	- *in the "Open and Save" tab, check "Display HTML files as HTML code..." and "Display RTF files as RTF code...".*

	*You can switch these settings back later.]*

5. Add the following to the `.bash_profile` file:

		function letsencrypt_webfaction {
			PATH=$PATH:$GEM_HOME/bin GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib ruby2.2 $HOME/.letsencrypt_webfaction/gems/bin/letsencrypt_webfaction $*
		}

6. Save the file.

7. To make these settings active, switch back to your SSH session and run the command:

		source $HOME/.bash_profile

	(If your session has timed out or become unresponsive, you may need to open another Terminal window (with cmd-n) and login again).

## Check your email settings

If you use a WebFaction email address, the LetsEncrypt utility should be able to send emails to WebFaction Support just fine. If you are using a non-WebFaction emails then in some cases &mdash; particularly in the case of Gmail &mdash; you may need to override the default usage of Sendmail and use SMTP instead.

Details on how to configure this are set out in the [LetsEncrypt WebFaction readme](https://github.com/will-in-wi/letsencrypt-webfaction/blob/master/README.md#custom-email-configuration).

Alternatively, you may prefer to set up a WebFaction email just for this process (you can easily forward the resulting emails to your main email address). Make sure that any new email that you create for this purpose is associated with your WebFaction account (in the WebFaction control panel, see "Contacts" under the "ACCOUNT" tab).

## Test getting a certificate

Now that you've installed *LetsEncrypt WebFaction* and you've set up the variables, you need to check that everything is working as expected before you can request your real-life certificates.

Let's Encrypt has a limit on how many times you can get things wrong (per week) on the real certificate server, so it's best to try everything out first on a test server, which doesn't have the same limits (nor does it issue real certificates). To do this, you can issue the command with parameters that tell it (a) to use a test server rather than the real thing and (b) to send the emails that normally go to WebFaction Support to you instead.

1. Enter the following command in your SSH session (if your session has timed out or become unresponsive, you may need to open another Terminal window (with cmd-n) and login again):

		letsencrypt_webfaction --account_email you@youremail.com --domains yourdomain.com,www.yourdomain.com --public ~/webapps/yourappsfolder/ --endpoint https://acme-staging.api.letsencrypt.org/ --support_email you@youremail.com

	substituting:

	- `you@youremail.com` (in ***both*** instances) with an email associated with your WebFaction account;

	- `yourdomain.com` and `www.yourdomain.com` with the domain(s) you want certificates for (if you want to get certificates for more domains *that are linked to the same WebFaction app*, then add them here, separated by commas with no spaces);

	- `yourappsfolder` with either something like `yourapp` or something like `yourapp/wordpress`, depending on your setup.

2. Go check your email! At this point (or shortly after), you should receive 2 emails. The first is a request to WebFaction Support asking them to install your certificates. In this test scenario, the email has been sent to you instead. The second is a confirmation that everything went OK.

3. Switch to your SFTP session and look for a folder called `le_certs`, which should have been created in your home folder (you may need to refresh the folder listing in your FTP client to see the changes). The `le_certs` folder should contain a folder called `yourdomain.com`, which in turn contains another folder called `[timestamp]` (where `[timestamp]` is something like "20160710180204"). This last folder contains your certificates (they are not real ones in this test scenario).

	If things didn't work, check carefully that you correctly assigned the folders and emails in the command above. Read the section [Before you start](#before), above, to make sure that you have correctly interpreted the things you need to substitute. As long as you are using the test environment, you should be able to re-try to get things right.

	Check out the [Troubleshooting section of the LetsEncrypt WebFaction wiki](https://github.com/will-in-wi/letsencrypt-webfaction/wiki/Troubleshooting) if you need help.

4. Once you have confirmed that your test-run worked fine, remove the dummy certificate folder that the test scenario created. To do this, in your SFTP session, delete the folder `[timestamp]/` under the folder `le_certs/yourdomain.com`. (You could leave it there, but it will cause more work for the WebFaction Support staff (and you) to figure out which is your real certificate later)

## Set up a secure WebFaction website

You've tested that the certificate-issuing process works in principle. But before you can get your real certificate, you need to set up a new website for your secure domains. This is because when you get a certificate for a WebFaction-hosted site, you cannot install it yourself &mdash; WebFaction Support will need to do it for you. In order to install it, they will need a secure (https) WebFaction website with which to associate the certificate.

Setting up a secure WebFaction website is a simple action in the WebFaction control panel and doesn't require any modification of your existing (http) site, which will remain unaffected. To do it:

1. Sign in to the WebFaction control panel.

2. Under the "DOMAINS / WEBSITES" tab, select "Websites" and add a new website as follows:

	- Name: `yoursite_ssl`

		A good name for your new website would be the same name as your existing website, with a suffix of `_ssl` or `_secure`. This will make it clearer for you (and WebFaction Support) to understand. Note that WebFaction Support will link the certificates to this website name, so you won't be able to make changes to the name later.

	- Security: *Encrypted website (https)*

	- Status: *Enabled*

	- Domains: Add `yourdomain.com` and `www.yourdomain.com`

	- Contents: Select *Reuse an existing application* and choose the same app (`yourapp`) that serves your current unencrypted (http) sites.

	When you select your current app, you will get a warning:

		Warning: Adding the "yourapp - Web123" Wordpress app to this site will configure its Wordpress options to use "https://yourdomain.com/" for generated URLs.

	This is good news: WebFaction is re-configuring your WordPress site for https. It will save you some time later. However, users of your http site may have certificate problems, as you have not yet installed your certificates.

	More info on creating websites is available in the Webfaction guide to [creating a new website](https://docs.webfaction.com/user-guide/websites.html#create-a-website-with-the-control-panel):

3. Save the app information.

4. Save the website information.


## Get a real certificate

Now that you've installed *LetsEncrypt WebFaction*, tested getting certificates, and setup a secure WebFaction website, you can finally get a real certificate.

1. Enter the following command in your SSH session (if your session has timed out or become unresponsive, you may need to open another Terminal window (with cmd-n) and login again):

		letsencrypt_webfaction --account_email you@youremail.com --domains yourdomain.com,www.yourdomain.com --public ~/webapps/yourappsfolder/

	substituting:

	- `you@youremail.com` with an email associated with your WebFaction account;

	- `yourdomain.com` and `www.yourdomain.com` with the domain(s) you want certificates for (if you want to get certificates for more domains *that are linked to the same WebFaction app*, then add them here, separated by commas with no spaces);

	- `yourappsfolder` with either `yourapp` or something like `yourapp/wordpress`, depending on your setup.

2. If everything went OK, you should be returned to the command prompt with no message. To double-check that things went OK, switch to your SFTP session (remember to refresh the folder listing) and look for the folder `le_certs/yourdomain.com/[timestamp]/`. If it's there, then things are looking good.

3. You will receive an email indicating that WebFaction Support have been sent an email asking them to install the certificate. They should install it for you within the next few hours. Check your email for the confirmation that the certificate has been installed.

4. Once they have installed the certificate for you, visit [https://yourdomain.com](https://yourdomain.com) and check that your browser connects OK. If you cannot connect, check that your website is enabled in the WebFaction control panel.

## Access your https site and check things are OK

Even though your site certificates are now installed and you can connect to your site over https, it's likely that browsers will still give errors when accessing your site. This is because some elements may still be being served across http. For a web page to be secure, *all* elements on the page need to be served securely.

For example, if you have added an image to a page using `<img src="http://yourdomain.com ... >` or added a link with `<a href="http://yourdomain.com ... >`, then accessing that page will give a browser warning.

You can use a WordPress plugin such as [Search Regex](https://wordpress.org/plugins/search-regex/) to replace all occurrences of `http://yourdomain.com` or `http://www.yourdomain.com` with `https://yourdomain.com`.

While running a find/replace will solve the majority of the problems, you may find some other things that need changing, such as custom PHP code.


## Redirect all traffic to your secure site

This section shows you how to redirect URLs for your domain to the single URL `https://yourdomain.com`.

While you *could* keep your unencrypted http sites active, it's better to redirect all your traffic via https. Not only does it simplify your site-management and keep it more secure, your site will also be more likely to be viewed favourably by search engines &mdash; Google, for example, up-ranks sites that use https. Forcing https will also make your site [much faster](https://www.troyhunt.com/i-wanna-go-fast-https-massive-speed-advantage/).

If you wish, and in addition, you can configure the `yourapp` app so that it redirects the URL `https://www.yourdomain.com` (www) to `https://yourdomain.com` (non-www). While this isn't strictly necessary, (a) it's simpler to serve users only one version of your site; and (b) some search engines see the www version of your site as a duplicate of your non-www version, unless you tell them otherwise (see [Google's take on this](https://support.google.com/webmasters/answer/139066)), so it's best to choose one or the other and stick to it.

***IMPORTANT:*** Don't continue with the following steps until you have an email from WebFaction Support confirming that they have installed the certificates (if you do, access to your sites will be blocked by the majority of browsers, with a message to your users that your site is not secure &mdash; not a good message to give).

So next day ... or several hours later ... pick up from here:

### What you've done so far

Let's first summarise where you've got to.

You've installed *LetsEncrypt WebFaction*, created a new WebFaction website for https traffic, and got some certificates. WebFaction Support have installed them for you by linking them to your new `yoursite_ssl` website. At this point in the process, URLs flow through your server as follows:

- The https URLs `https://yourdomain.com` and `https://www.yourdomain.com` are handled by the WebFaction website called `yoursite_ssl` (https), which is served by `yourapp`.

- The http URLs `http://yourdomain.com` and `http://www.yourdomain.com` are handled by the WebFaction website called `yoursite` (http), which is served by `yourapp`.

To direct all traffic *only* to your secure site, you need to change your setup so that the http URLs get rewritten as https URLs. When they become https URLs, they will then by handled by `yoursite_ssl` and served by `yourapp`.  If you do the redirection in a generic way, you can redirect *all* your http domains this way &mdash; not only `http://yourdomain.com` and `http://www.yourdomain.com`. This simplifies things significantly if you have many WebFaction domains.

To rewrite the http domains as https domains, you need to:

a. Create a new redirection app (called `redirect_to_https`) that will redirect any http URL to the equivalent https URL.

b. Remove the http domains from their current (`yoursite`) WebFaction website.

c. Add the http domains to a new (http) WebFaction website (called `http_sites_to_redirect`), which is served by the new redirection app that you just created;

d. (Optional) Modify your WordPress app so that it directs any www-prefixed URL to the equivalent non-www URL.

The detailed steps are below. *(Note: While you could create the app in (a) and the website in (c) in one step, creating the app first and configuring it for redirection will result in your site being offline for less time.)*

### <a name="redirectapp"></a>Create a new redirection app

1. Sign in to the WebFaction control panel.

2. Under the "DOMAINS / WEBSITES" tab, select "Applications".

3. In the "Add new application" panel enter:

	- Name: `redirect_to_https`

	- App category: *Static*

	- App type: *Static/CGI/PHP-7.0*

4. Save the app information.

5. To make `redirect_to_https` redirect all http traffic to the equivalent https URL, you need to edit the `.htaccess` file in the app's folder.

	To do this, logon to FTP via Secure FTP (alternatively, if you can find your way around and edit files via SSH, do it that way).

6. Locate the folder `webapps/redirect_to_https`. If you have set up the app as shown above, it should have only one file in it (`index.html`). If for some reason it already contains a file called `.htaccess`, then you will need to edit that existing file, rather than create it (as shown in the next step).

7. Open a new file in your favourite text editor *(using the correct settings for Apple's TextEdit (as above) if you use it)*.

8. Add the following lines to it:

		RewriteEngine On
		RewriteCond %{HTTP:X-Forwarded-SSL} !on
		RewriteRule ^(.*)$ https://%{HTTP_HOST}%{REQUEST_URI} [R=301,L]

	These are instructions to the server to redirect http URLs to the equivalent https URL.

	More info is available in the Webfaction guide to [redirecting http sites](https://docs.webfaction.com/software/static.html#static-redirecting-from-http-to-https).

	*You may wish to use a 302 response while testing (by using* `[R=302,L]` *instead of* `[R=301,L]` *&mdash; which indicates a temporary move, rather than a permanent one). If you do this, your browser will keep trying to get to the old http URL (rather than caching the new one), allowing you to test the redirection fully. Change it back to* `[R=301,L]` *after you have finished testing.*

9. Save the file on your desktop, giving it a name of `temp_htaccess`.

	*Giving it a "normal" name (without a dot/period as the first letter) will make sure that it doesn't disappear as an hidden file on your Mac. You will rename it correctly once you have transferred it to the server.*

10. Switch to your SFTP session and copy the `temp_htaccess` file on your desktop to the `webapps/redirect_to_https` folder.

11. Rename the file on the server from `temp_htaccess` to `.htaccess`.

### Remove the http domains from their current WebFaction website

***WARNING:*** The step in this section will de-link your http domains from their app and briefly take your http sites offline until you link them to the redirection app (in the next section below). This should only take you a few minutes.

1. In the WebFaction control panel, under the "DOMAINS / WEBSITES" tab, select "Websites".

2. Select `yoursite` &mdash; the unencrypted (http) website that serves `http://yourdomain.com` and `http://www.yourdomain.com`.

3. In "Domains", delete `http://yourdomain.com` and `http://www.yourdomain.com` (using the "x" on the right), which will also de-link the websites from `yourapp`.

4. Save the website information.

***Note:*** If this WebFaction website serves *only* these two domains, you could instead simply delete the WebFaction website `yoursite` altogether.


### Add the http domains to a new WebFaction website

1. In the WebFaction control panel, under the "DOMAINS / WEBSITES" tab, select "Websites".

2. Add a new website as follows:

	- Name: `http_sites_to_redirect`

	- Security: *Normal website (http)*

	- Status: *Enabled*

	- Domains: Add `yourdomain.com` and `www.yourdomain.com`

	- Contents: Select *Reuse an existing application* and choose the `redirect_to_https` app that you created above.

3. Save the app information.

4. Save the website information.

After a few minutes (perhaps more, depending on DNS propagation time), your http sites should be back online and redirecting to https.

### (Optional) Redirect www-prefixed URLs to non-www

At this point, all traffic to your domains is going through the `yoursite_ssl` website and is being served by `yourapp`. To additionally redirect www URLs to non-www URLs, you need to modify the `.htaccess` file in `yourapp`. To do this:

1. Switch to your SFTP session and locate the `.htaccess` file in the folder `webapps/yourapp`.

	*(If `yourapp` is not a WordPress application, then the `.htaccess` file may not exist and you will need to create it, as shown in the section [Create a new redirection app](#redirectapp).)*

2. Edit the file, either via the command line/SSH, or through your FTP client *(using the correct settings for Apple's TextEdit (as above) if you use it)*.

3. Add the following at the top of of the `.htaccess` file:

		RewriteEngine On
		RewriteCond %{HTTP_HOST} ^www\.(.*)$ [NC]
		RewriteRule ^(.*)$ https://%1/$1 [R=301,L]

	This will redirect any https/www URL to its equivalent https/non-www URL.

4. Save the file.

## Test your setup to make sure everything works

Things you might like to check:

- That all http URLs redirect to https;
- That all www URLs redirect to non-www URLs;
- That your site contains only https and non-www URLs internal links;
- That no pages on your site give browser errors.

## Set up a recurring renewal task

Let's Encrypt certificates expire after 90 days, so you will need to renew them before then. A good rule of thumb is to renew them every 2 calendar months. Choose a start date a couple of months from when you created the certificate.

To automate the process, you can set up a "Cron" task ("job") to renew the certificates at set times, using *LetsEncrypt WebFaction*. [Cron](https://en.wikipedia.org/wiki/Cron) is a time-based job-scheduler that will do this without you needing to worry about it.

To set up a Cron job:

1. Let's assume you decide to renew the certificate at 4am on the 10th day of every 2nd month. That is, at 04:00 on the 10th of months Jan, Mar, May, Jul, Sep and Nov. In Cron terms, this is written as `0 4 10 */2 *`.  To help you get the right syntax for the dates and times that you have chosen, use [this site](http://crontab.guru/#0_4_10_*/2_*).

2. Open a new file in your favourite text editor *(using the correct settings for Apple's TextEdit (as above) if you use it)*.

3. Paste the command:

		0 4 10 */2 *     PATH=$PATH:$GEM_HOME/bin:/usr/local/bin GEM_HOME=$HOME/.letsencrypt_webfaction/gems RUBYLIB=$GEM_HOME/lib ruby2.2 $HOME/.letsencrypt_webfaction/gems/bin/letsencrypt_webfaction --account_email you@youremail.com --domains yourdomain.com,www.yourdomain.com --public ~/webapps/yourappsfolder/

	and substitute:

	- `0 4 10 */2 *` with the expression for your chosen schedule;

	- `you@youremail.com` with an email associated with your WebFaction account;

	- `yourdomain.com` and `www.yourdomain.com` with the domain(s) you want certificates for (if you got certificates for more than 2 domains that are linked to the same WebFaction app, then add them here separated by commas with no spaces);

	- `yourappsfolder` with either `yourapp` or something like `yourapp/wordpress`, depending on your setup.

	It's advisable to do this in an editor of your choice because it may be easier than wrestling with an editor on the server later. If you're comfortable using editors on the server, then you can of course edit this command directly on the server.

4. If you have more than one domain's certificates to renew, paste another command on the next line and substitute it with your second domain's information.

5. Copy this the text (with all your substitutions) onto the clipboard.

6. Switch to your SSH session. Type `crontab -l` and press `Enter` (if your session has timed out or become unresponsive, you may need to open another Terminal window (with cmd-n) and login again). This command is for information only -- it shows you the tasks you currently have set up in Cron. You might wish to take a copy of these current tasks, so you can restore them if you accidentally delete some lines while editing.

7. Type `EDITOR=nano crontab -e` and press `Enter`. This takes you into the Nano editor (the uppercase `EDITOR` in the command is important, otherwise you will be thrown into the `vi` editor, which is harder to understand). Here you can edit your Cron jobs (your Cron jobs are not stored in your own server folders, so you cannot edit them via an FTP client).

	(If you find your screen filled with `~` characters down the left hand side, then you have accidentally entered the `vi` editor. Press Esc, then type `:q!` and press `Enter` to exit.)

8. Paste the command that you saved to the clipboard on a new line. When you paste it, some of the command may seem to disappear. Don't worry, it's still there; the Nano editor has just wrapped the lines. Press `Enter` and you will see it all again.

	If this is not the first time that you are modifying your Cron jobs for *LetsEncrypt WebFaction*, then you will see your previous *LetsEncrypt WebFaction* Cron jobs in the editor. Make sure you leave them intact, adding the new Cron jobs on the lines below.

9. Press `ctrl-x` (note: not `cmd-x`) and answer `y` to save the changes. Press `Enter` again to fully exit.

10. Type `crontab -l` and press `Enter` to check that Cron contains the item you just added, together with any items that were previously there.

11. Set a reminder in your calendar a few days before the renewals will run, so you can first upgrade to the latest version of *LetsEncrypt WebFaction* (see the [readme on how to upgrade](https://github.com/will-in-wi/letsencrypt-webfaction/blob/master/README.md)). After the renewals, check everything worked OK. You should get an email confirmation each time and WebFaction should contact you to let you know that they have installed the renewed certificate.

All done! :-)