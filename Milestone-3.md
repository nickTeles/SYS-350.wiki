# Installing Nested ESXi

Do not download the file

Use the URL for the ova file instead

Make sure storage is done using thin provisioning

enable VMFS and Follow Hardware MAC Address

# Add nested ESXi to datacenter

right click on the datacenter and click add new host

type in the dns name and hit next

put in the username and password

if something about certificates comes up, click yes

# Creating a template

Install Ubuntu using all defaults

shutdown and snapshot

go to shortcuts in vSphere

click VM Customization Specifications

create a new one and name it

target OS should be Linux

computer name ask user

timezone US/Eastern

network type custom

IPv4 prompt user

IPv6 not used

# Use Template

right click on the host you want and click new VM

then clone VM

go through the screens and when it gets to select clone options, check customize the operating system

then choose the template and fill in the information needed

# Screenshots

![](https://user-images.githubusercontent.com/54775517/151995520-a2dc8035-0767-46cf-8847-75a9d8fb8c85.png)

![](https://user-images.githubusercontent.com/54775517/152001621-80c7118f-0a5f-461e-897a-2a8d9a4f43b9.png)

![](https://user-images.githubusercontent.com/54775517/152010500-07347383-262b-450f-a269-1a22f13a7223.png)

![](https://user-images.githubusercontent.com/54775517/152859542-83bfca7a-25ab-4ce1-9f41-f1dc7eef818c.png)

![](https://user-images.githubusercontent.com/54775517/152859612-70662dad-b4a0-4263-9853-4e2bbc5b4565.png)