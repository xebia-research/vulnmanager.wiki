For HTTPS support, which is a must if it is run outside a LAN, our choice has been a reverse proxy. By using a reverse proxy, all the hassle of creating self-signed certificates for each of your services is over!

For a reverse proxy to work on the outside of your lan, forward both port `80` and `443` to the instance of the reverse proxy. 

Using configuration files, you can specify __which__ URL(path) goes to __which__ host. 

Below, you will find an example of a configuration we used to run Vulnmanager on a domain for the product-demo. 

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
What we essentially do is map a front-end subdomain (vulnmanager.domain.com) to an internal IP address. We do the same for the back-end, by mapping a subdomain of the aforementioned domain to the same IP-address but a different port 