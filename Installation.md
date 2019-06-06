# Installation Directions

PiPass installation consists of running PiPass's setup script, then configuring your webserver to redirect 404 errors to PiPass. 

## Pre-Requisites
Mandatory:
* Pi-Hole server
  * Includes webserver and PHP already installed & configured (confirmed working on PHP version 7.3)
  * Pi-Hole's installation /*should/* have installed git. If it did not, use ``sudo apt-get install git-core``
* SSH or direct terminal access
* wget - If this is not installed yet, use ``sudo apt-get install wget``)
* PHP-CURL to check for new versions (``sudo apt update && sudo apt install php7.0-curl``)
* Root (or sudo) access to Pi-Hole
* Knowledge of webroot location (normally this can be found under /var/www/html/)
* Webroot folder without any index files (e.g. no index.php/index.html/etc. - PiPass must be the root index.php in your webroot folder)

Optional:
* SSL certificate for your Pi-Hole (self signed is ok) 
* Domain or subdomain linked to your Pi-Hole

## Installation:
**NOTE:** Versions 1.2/1.2b and below are now deprecated due to not having automatic update checking functionality. Please update immediately by removing your current installation and following this much simpler setup guide.

1. Make your webserver redirect all 404 errors to the webroot. 

2. PiHole uses lighttpd as a webserver by default. As such, this installer will configure 404 redirects for it by default. Other web servers will need to configure this manually.

    <details><summary>nginx</summary>

    Edit your nginx configuration for your pi's webserver to include:

    ```
    location / {
        try_files $uri $uri/ =404;
        error_page 404 =200 http://$host;
    }
    ```

   </details>

3. Execute ``cd ~/ && wget -O setup.php https://apps.roen.us/pipass/setup && sudo php setup.php`` to download the setup script and rename it.

4. Fill out the ``config.php`` configuration file.

## File Structure
Once setup is complete, the following file structure will be added to your webroot directory:

```
.
├── .git
│   ├── (git data)
├── blockpage
│   ├── index.php
│   └── unblock-exec
│       └── index.php
├── config.php
├── index.php
├── README.md
└── setup
    ├── getuser.php
    ├── setup.php
    └── update.php
```
