# Issues I met, what I found about them and how I handled them
## 1. isc-dhcp-server failover configuration not working [UNHANDLED]
 I installed two Fedora servers as virtual machines. One of them was meant to be primary dhcp server, second was configured to be secondary dhcp server. They were connected with below load-balancing configs:
#### Primary dhcp server `/etc/dhcp/dhcpd.conf` file
```
To be added
``` 
#### Secondary dhcp server `/etc/dhcp/dhcpd.conf` file
```
To be added
```
After launching them 

## 2. `tftpd: read(ack): No route to host` error [UNHANDLED]
 First thing to know - **this is not error on the server side** it is all about the client!
Error `tftpd: read(ack): No route to host` is visible on the server side, so the requests to the tftp server are received and processed. Im my case this problem exists only when I try to download the file from the tftpd server to another Fedora server. Other distros work just fine. What I tried to do on the client side:
1. Enabling `tftpd` service in the firewall - **didn't help**
 - `firewall-cmd --permanent --add-service=tftp --permanent`
 - `firewall-cmd --reload`

2. Changing `SELinux` mode to `permissive` in the `/etc/selinux/config` - **didn't help**