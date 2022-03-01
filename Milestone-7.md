# Install Xubuntu

Xubuntu did not like the graphics cards in the systems very much so I had to boot with safe graphics after hitting F8 in order to select the boot device

The rest of the install was the same as any other Xubuntu install just using defaults

Use nmtui to set the static ip once everything is installed

for the system I used, it was:

IP Address: 192.168.1.247/24

Default Gateway: 192.168.1.250

DNS: 8.8.8.8

run `sudo apt update` to check for updates and `sudo apt upgrade` to install them

# Install Chrome Remote Desktop

`get https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb`

`sudo apt install ./chrome-remote-desktop_current_amd64.deb`

navigate to https://remotedesktop.google.com/access and click turn on

create a pin and hit done

# Install Openstack

`sudo snap install microstack --devmode --beta`

`snap list microstack`

output should look like:

 `Name      Version  Rev  Tracking     Publisher   Notes`

`microstack  ussuri   241  latest/beta  canonical✓  devmode`

`sudo microstack init --auto --control`

`microstack.openstack image list`

`sudo snap get microstack config.credentials.keystone-password`

navigate to https://10.20.20.1

login with admin and the password generated

After navigating to there, to to settings and change the password so it is memorable

# Screenshots

![image](https://user-images.githubusercontent.com/54775517/156214045-35f84b5c-f8cb-4827-be18-ac9e3a0d711d.png)

![image](https://user-images.githubusercontent.com/54775517/156214093-6bcb8772-fc85-4e54-9fe2-dabba218a968.png)

