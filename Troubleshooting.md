### Can't ping lyrik.ddns.net
Login directly on lyrik and go to http://www.wieistmeineip.de and compare it the IP the dns resolves to:
    
    host lyrik.ddns.net
    lyrik.ddns.net has address 87.133.33.199

In case the IP differs, restart the no-ip DUC by calling:

    sudo /usr/local/bin/noip2

(this is not how you restart it. you gotta kill the process first... `ps aux | grep noip2`)

If this didn't help, login to http://www.noip.com/ and update the dns entry. 

If http://www.wieistmeineip.de doesn't give you an IPv4 ip, wait an hour or two until we got a new IP from Telekom.

### SSH login refused:
Check the router of lacuna by going to http://speedport.ip/ and check the port forwarding settings. Once there was a glitch the two open ports (22 & 8080) have somehow been forward to Nenad's PC. Make sure that the host the ports are forwarded to is 'lyrik'. Restart the route after you adjusted the settings.

### Monitorix doesn't work
Somehow monitorix gets stuck from time to time, just restart it via

    sudo service monitorix restart