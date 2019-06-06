In order to make PiPass work properly you need to have you need an SSL cetrificate.

There are two ways to generate the SSL certificate for use on local network:
* creating self-signed certificate
* creating CA and signing certificate with it

Creating self-signed SSL certificate is much simpler and faster than creating and using CA. However, if you choose to you self-signed certificate, you will need to accept "security risk" due to the self-signed certificate everytime before the blockpage is loaded.

Creating CA and then using it to sign the certificate is more time consuming and a bit harder to perform. It also requires you to install the root certificate on all your devices (laptops, desktops, tablets, ...).