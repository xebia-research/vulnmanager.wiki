#### NOTE: The way the back-end and front-end communicate, has lead us to prepend a static (sub)subdomain to the domain that it is hosted on for the back-end. Please take this into account when implementing vulnmanager on your domain. 
This static value is `vulnapi.`, so if vulnmanager is hosted on `vulnmanager.domain.com` , you'd have to map an extra (sub)subdomain to the same host as follows: `vulnapi.vulnmanager.domain.com`.

## Reverse proxy
For HTTPS support, which is a must if it is run outside a LAN, a reverse proxy is a good (and manageable) option. By using a reverse proxy, all the hassle of creating self-signed certificates for each of your services is over!

For a reverse proxy to work on the outside of your lan, forward both port `80` and `443` to the instance of the reverse proxy. Any service that is configured to work over HTTP (front-ends, REST API's) can be put behind those two ports.

 

Using configuration files, you can specify __which__ URL(path) goes to __which__ host. 

Below, you will find an of Apache2 example configurations we used to run Vulnmanager on a domain for a product demo. 

Front-end reverse-proxy config:
```
<VirtualHost *:80>
        ServerName vulnmanager.domain.com
        ProxyRequests Off
        ProxyPreserveHost Off
        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>

        <Location />
                ProxyPass        http://<IP-ADRESS>:4242/ connectiontimeout=5 timeout=300
                ProxyPassReverse http://<IP-ADRESS>:4242/
        </Location>
RewriteEngine on
RewriteCond %{SERVER_NAME} =vulnmanager.domain.com
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```
Back-end reverse proxy config:
```
<VirtualHost *:80>
        ServerName vulnapi.vulnmanager.domain.com
        ProxyRequests Off
        ProxyPreserveHost Off
        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>

        <Location />
                ProxyPass        http://<IP-ADRESS>:4343/ connectiontimeout=5 timeout=300
                ProxyPassReverse http://<IP-ADRESS>:4343/
        </Location>
RewriteEngine on
RewriteCond %{SERVER_NAME} =vulnapi.vulnmanager.domain.com
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>
```

As you might see, this is quite simple and only requires 4 lines per config to be changed.
What we essentially do is map a front-end subdomain (vulnmanager.domain.com) to an internal IP address. 

We do the same for the back-end, by mapping a subdomain of the aforementioned domain to the same IP-address but on a different port. 

The last few lines redirect your traffic to https (port 443), as these configuration files are for port 80 (HTTP). The tool we use to create HTTPS certificates will automatically add these, but i included them for explanation purposes.

## Enabling configs

After customising the above configurations, or figuring out your own on NginX, place them in `/etc/apache2/sites-available`. 

Then run `sudo a2ensite <CONFIGNAME>.conf` for both the back-end and front-end configuration files. 

After they've been enabled, run `sudo systemctl reload apache2` to reload Apache and apply the new configs.

## Enabling HTTPS

To make your reverse proxy HTTPS-enabled, we need a certificate. Let's Encrypt is nice enough to hand them out for free. If you can afford a proper one, it saves the hassle of renewing your certificate every 90 days.

The steps below explain how to get a free Let's Encrypt certificate using "certbot".
1. To get certbot, go [here](https://certbot.eff.org) and enter the software that applies to your system
2. Test that vulnmanager works on HTTP, to rule out any issues there
3. run `certbot --<WEBSERVER>`, in our case `certbot --apache`
4. Follow certbot's instructions, and choose which domains you want to enable HTTPS on
5. Press 2 (yes) on the next prompt, which enables force-redirection to HTTPS if this has not already been done
6. Enjoy your Let's Encrypt HTTPS-enabled communication in its full glory!