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

