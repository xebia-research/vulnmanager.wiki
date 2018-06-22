For HTTPS support, which is a must if it is run outside a LAN, our choice has been a reverse proxy. By using a reverse proxy, all the hassle of creating self-signed certificates for each of your services is over!

For a reverse proxy to work on the outside of your lan, forward both port `80` and `443` to the instance of the reverse proxy. 

Using configuration files, you can specify __which__ URL(path) goes to __which__ host. 

Below, you will find an example of a configuration we used to run Vulnmanager on a domain for the product-demo. 

Front-end reverse-proxy config:
```
<VirtualHost *:80>
        __ServerName vulnmanager.domain.com__
        ProxyRequests Off
        ProxyPreserveHost Off
        <Proxy *>
                Order deny,allow
                Allow from all
        </Proxy>

        <Location />
                __ProxyPass        http://<IP-ADRESS>:4242/ connectiontimeout=5 timeout=300__
                __ProxyPassReverse http://<IP-ADRESS>:4242/__
        </Location>
RewriteEngine on
__RewriteCond %{SERVER_NAME} =vulnmanager.domain.com__
RewriteRule ^ https://%{SERVER_NAME}%{REQUEST_URI} [END,NE,R=permanent]
</VirtualHost>

```