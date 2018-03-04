To stop your web server, you can type:
`sudo systemctl stop apache2`

To start the web server when it is stopped, type:
`sudo systemctl start apache2`

To stop and then start the service again, type:
`sudo systemctl restart apache2`

If you are simply making configuration changes, Apache can often reload without dropping connections. To do this, you can use this command:
`sudo systemctl reload apache2`

Status:
`sudo systemctl reload apache2` or `service apache2 status`

The root index page is: under `/var/www/html/index.html`

To add you application which runs under a certain port (9876) 2 lines (ProxyPass & ProxyPassReverse with url visible url path and local port) to the following file:

`/etc/apache2/sites-available/000-default.conf `

```
# Example
<VirtualHost *:80>
ProxyPreserveHost On
ProxyPass        /ra http://127.0.0.1:9876/
ProxyPassReverse /ra http://127.0.0.1:9876/
# ProxyPass        /myCoolNewApp http://127.0.0.1:19000/
# ProxyPassReverse /myCoolNewApp http://127.0.0.1:19000/
ServerName localhost
</VirtualHost>
```
If we have multiple apps running at the same time we should consider load balancing.
