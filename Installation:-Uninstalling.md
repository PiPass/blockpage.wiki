# Uninstalling
While we are sad to see you uninstalling PiPass, we understand that this project may not suit everyone's needs. We would ask that you please take the time to submit [feedback](https://github.com/roenw/PiPass/issues) addressing the issues or limitations that are moving you to uninstall.

In the future the installation will include an uninstall script, but for the time being manually removing the [files added by the installer](https://github.com/roenw/PiPass/wiki/Installation#file-structure) will remove PiPass. A simple way to accomplish this is by changing to your webroot directory and using the command:

```sudo rm -rf index.php config.php README.md setup blockpage .git```

Of course, once this is completed you will most likely want to disable the 404 redirects to PiPass on your webserver.