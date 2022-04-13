# Reflection

Installing WAC was as easy as downloading the installer and going through it and installing it.  I did use the default port of 443 for it.  The first big issue that I ran into was that in Windows Admin Center, no matter what I tried, I could not get the virtual machines tab to show up.  Turns out that I had missed that I needed to install Hyper V.  When I configured VyOS, I used the `install image` command to install it and set the WAN to dhcp and LAN to 10.0.5.1.  I did also setup a nat source rule for the 10.0.5.0/24 network using masquerade translation.  When setting up windows 11, I downloaded the Hyper V file and unzipped it.  Configured it mostly default but changed it to 8GB of ram and added a network adapter for the LAN network.  Since I did not setup DHCP, I set a static ip address of 10.0.5.20 and I put the dns address of 8.8.8.8.

# Screenshots

![image](https://user-images.githubusercontent.com/54775517/163232356-e61a1d9e-fd1b-4933-9d08-4c72acd48be4.png)

![image](https://user-images.githubusercontent.com/54775517/163243355-6691e998-1ea5-4246-a3af-698110ce3977.png)

![image](https://user-images.githubusercontent.com/54775517/163254998-5ccff607-afe0-4770-bd66-d58eba66359e.png)
