# PXE_server
## [!] ~~ Project in progress ~~ [!]
### What is done - steps
1. Install Fedora Server
2. Install `isc-dhcp-server`
 * `yum install dhcp`
 * Edit `dhcpd.conf` file in `/etc/dhcp/` - available in the repository as `dhcpd.conf.new`
3. Install `tftp-server`
 * `yum install tftp-server`
4. Install `syslinux`
 * `yum install syslinux`
5. Copy all syslinux files from `/usr/bin/syslinux` to `/var/lib/tftpboot` directory
 * Edit or create `default` file in `/var/lib/tftpboot/pxelinux.cfg` directory - available in the repository as `default.new`


