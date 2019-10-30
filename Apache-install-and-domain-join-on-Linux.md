**APACHE INSTALL**
Step one: sudo yum install httpd
Step two: systemctl enable httpd
Step three: systemctl start httpd
**FIREWALL WALL**
To be able to use Apache we need to allow it through our local firewall
Step one: firewall-cmd --permanent --add-port=80/tcp
Step two: firewall-cmd --permanent --add-port=443/tcp
At this point, I chose to reboot the system to make sure that the settings were set permanently but this can not always be done if there are key services running on the system so if you can not restart you will need to stop and then start the firewall to do this 
Step one: systemctl stop firewalld
Step two: systemctl start firewalld
**DOMAIN JOIN**

command=realm join --user@domain domain

user= a domain admin account
domain= the domain you want to join