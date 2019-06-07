Below is a basic list of frequently encountered problems and how to fix them. If you're unable to find your issue on this list, please feel free to [submit an issue](https://github.com/roenw/PiPass/issues/new) and our maintainers and community members will be glad to assist you.


### When I go to a blocked page, I get ``ERR_CONNECTION_REFUSED`` or "...server stopped responding"

This problem can be caused by one, or both, of two reasons. The first, and most common reason is that your server does not have an **SSL Certificate** installed. An SSL Certificate is required to use PiPass correctly. See [Installation of SSL Certificate for PiPass](https://github.com/roenw/PiPass/wiki/Installation:-SSL-certificates) for a step-by-step guide.

The second, and less likely reason that this is happening is because you Pi-Hole's IP address has changed since you _first_ set it up. To fix this, use your favorite text editor and update ``/etc/pihole/setupVars.conf`` with your new IP address.