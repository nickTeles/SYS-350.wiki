# SSH

Starting ssh was not as hard as it seemed

Under host in ESXi, go to namage

search for SSH and start it

# Active Directory

Install Windows Server

Run sconfig to install updates and set them to manual

using the server manager, install ADDS

Create a Domain Controller from that

create a new forest with name.local

open domain users and computers and go to the users folder

create a named domain admin

go to properties and member of and add them to the domain admins

# Windows Server SSH

Add-WindowsCapability -Online -Name OpenSSHClient~~~~0.0.1.0

Add-WindowsCapability -Online -Name OpenSSHServer~~~~0.0.1.0

Start-Service sshd

# Install vSphere

using mgmt01, mount the iso for vSphere

open the file location in terminal and navigate to the lin64 install folder

run ./installer

Put in the information that is required 

name server is pool.ntp.org

# Updating vSphere

open the management portal on port 5048

go to update and check for updates

select stage and update

# Join vSphere to AD

Go to Administration > Configuration > Active Directory

put the domain name and username and password in

Reboot

