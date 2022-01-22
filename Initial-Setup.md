# Issues

I had to create and delete the pfsense vm a few times in order to get the compatability I needed in order to get it to install.  Until I found the right settings (other os and other 32 bit), the disk would not show up which meant I could not install it.  I also had an issue installing ESXi but that is because I was using the incorrect interface.  I was not using the java interface so the iso file would not mount.

# ESXi Install

make sure to have Java installed 

find the IP Address of the supermicro and log into the IPMI interface

open the java virtual viewer

open the virtual storage menu

from the drop down, select ISO

put in the filepath

hit plugin

restart the supermicro

After install, plug out the ISO file

#pfSense install

When creating a pfSense VM in ESXi, make sure the OS is set to other with other 32bit or other 64bit or the drive will not show up

After booting the installer, default options are perfectly fine

When it comes up, the auto option for BIOS works perfectly

Reboot and go through the setup

use le0 for WAN and le1 for LAN

# Xubuntu Install

Create VM as Ubuntu or Debian 9

When booted, choose install

default options are fine

after reboot, open terminal and run mntui to setup config

# Screenshots

![](https://user-images.githubusercontent.com/54775517/150620354-8a3df5b4-cb2a-4aa1-bcd4-b1aa03553afc.png)

![](https://user-images.githubusercontent.com/54775517/150620371-4cd8e774-0608-4971-b632-77dc190c2722.png)

![](https://user-images.githubusercontent.com/54775517/150620385-ebc665d9-f734-4ed0-b1ff-be11dddb5fb9.png)

![](https://user-images.githubusercontent.com/54775517/150620403-c011b7bd-fa8d-4efb-9ed8-f2f279cf4058.png)

