# Installation Directions

PiPass installation consists of running PiPass's setup script, then configuring your webserver to redirect 404 errors to PiPass. 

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
