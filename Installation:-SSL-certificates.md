In order to make PiPass work properly for HTTPS redirects you need an SSL cetrificate. Without performing this setup PiPass will not handle redirects for any HTTPS page.

There are two ways to generate the SSL certificate for use on your local network:
* [creating self-signed certificate](https://github.com/roenw/PiPass/wiki/Installation%3A-SSL-certificates/_edit#creating-self-signed-certificate)
* [creating CA and signing certificate the with it](https://github.com/roenw/PiPass/wiki/Installation%3A-SSL-certificates/_edit#creating-ca-and-signing-your-certificate)

Creating a self-signed SSL certificate is much simpler and faster than creating and using a CA. However, if you choose to use a self-signed certificate, you will need to accept the "security risk" warning everytime before the PiPass blockpage is loaded.

Creating a CA and then using it to sign the certificate is more time consuming and a bit harder to perform. It also requires you to install the root certificate on all your devices (laptops, desktops, tablets, ...). But as a result you will get a trusted certificate that won't throw "security risk" alerts.

# Creating self-signed certificate

Following the steps below, you will create a self-signed SSL certificate for your server. Please note that PiPass works well with self-signed certificate. However, you need to accept "security risk" everytime before the PiPass blockpage is loaded.

First, create new folder in which you will store your certificate:

`# mkdir /etc/lighttpd/certs`

Then go to that directory:

`cd /etc/lighttpd/certs`

Now create the certificate:

`# openssl req -new -x509 -keyout lighttpd.pem -out lighttpd.pem -days 365 -nodes`

You will be asked a bunch of questions. The answers to those questions aren’t that important.

Change permissions of the certificate:

`# chmod 400 lighttpd.pem`

Add text below to `/etc/lighttpd/external.conf`:

```
$SERVER["socket"] == ":443" {
  ssl.engine = "enable" 
  ssl.pemfile = "/etc/lighttpd/certs/lighttpd.pem" 
}
```

To make sure that the configuration is OK, run:

`# lighttpd -t -f /etc/lighttpd/external.conf`

If everyting is as it should be, the command above will return `Syntax OK`

Finally, restart lighttpd:

`sudo systemctl restart lighttpd`

Now try visit a blocked page. If everything works well, you should be prompted to accept the "security risk". Afterwards the PiPass blockpage should show up.

# Creating CA and signing your certificate

Following the steps below, you will create a CA which you will then use to sign your SSL certificate. That will result in having a trusted certificate and you will not need to accept "security risk" everytime before the blockpage is shown.

Most of the steps below are copied from [Brad Touesnard's](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/) blog post on this topic.

**Note:** Replace "pihole" in the commands below with whatever you domain name is, if you have one.

## Becoming a CA

**Note:** Steps in this part of the instructions do not need to be done on your server. You can do this on any Linux machine you want.

First, generate the private key:

`openssl genrsa -des3 -out myCA.key 2048`

You will be prompted for a pass phrase, which I recommend not skipping and keeping safe. The pass phrase will prevent anyone who gets your private key from generating a root certificate of their own.

Now generate a root certificate:

`openssl req -x509 -new -nodes -key myCA.key -sha256 -days 1825 -out myCA.pem`

You will be prompted for the pass phrase of your private key (that you just choose) and a bunch of questions. The answers to those questions aren’t that important.

You should now have two files: myCA.key (your private key) and myCA.pem (your root certificate).

## Installing Your Root Certificate

You need to add the root certificate (myCA.pem) to any laptops, desktops, tablets, and phones that will be accessing your HTTPS sites (blockpage in our case). This can be a bit of a pain, but the good news is that you only have to do it once. Once your root certificate is on each device, it will be good until it expires.

[In Firefox](https://wiki.wmtransfer.com/projects/webmoney/wiki/Installing_root_certificate_in_Mozilla_Firefox)

[In Chrome](https://support.securly.com/hc/en-us/articles/206081828-How-to-manually-install-the-Securly-SSL-certificate-in-Chrome)

## Creating CA-Signed Certificates

**Note:** Steps in this part of the instructions do not need to be done on your server. You can do this on any Linux machine you want.

Now that you’re a CA on all of your devices, you can sign certificates for local sites that need HTTPS.

First, create a private key:

`openssl genrsa -out pihole.key 2048`

Then, create CSR:

`openssl req -new -key pihole.key -out pihole.csr`

You’ll get all the same questions as you did above and, again, your answers don’t matter.

Now create the config file for your certificate. Create new file _your_domain.ext_

Copy the text below to the file you just created.

```authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = pihole
```

Replace "pihole" with whatever you've choosen for "Common Name" when creating a CSR.

Now create the certificate:

`openssl x509 -req -in pihole.csr -CA myCA.pem -CAkey myCA.key -CAcreateserial -out pihole.crt -days 1825 -sha256 -extfile pihole.ext`

You should be prompted for your CA private key pass phrase.

You should now have three files: pihole.key (the private key), pihole.csr (the certificate signing request), and pihole.crt (the signed certificate).

Now create pihole.pem file:

`cat pihole.key  pihole.crt > pihole.pem`

## Setting lighttpd to use your new certificate

**Note:** Steps in this part of the instructions need to be done on your server.

First, create directory /etc/lighttpd/certs:

`# mkdir /etc/lighttpd/certs`

Now copy pihole.pem and pihole.crt to /etc/lighttpd/certs:

`# cp pihole.crt pihole.pem /etc/lighttpd/certs`

Change permissions of the files:

`# chmod 400 /etc/lighttpd/certs/pihole.*`

Now add following code to /etc/lighttpd/external.conf:

```
$SERVER["socket"] == "192.168.0.2:443" {
ssl.engine = "enable"
ssl.pemfile = "/etc/lighttpd/certs/pihole.pem"
ssl.ca-file = "/etc/lighttpd/certs/pihole.crt"
}
```
Replace IP above with your server's IP and change filenames to match with yours.

Test external.conf for errors:

`# lighttpd -t -f /etc/lighttpd/external.conf`

If everyting is as it should be, the command above will return `Syntax OK`

Restart lighttpd:

`# systemctl restart lighttpd`

Now try to visit a blocked page. If everything works well, you sould be redirected to PiPass blockpage.
