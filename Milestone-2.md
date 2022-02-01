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

Most default options are fine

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

Go to that same section and select the domain that was just added

hit set as default

Go to groups and add name-adm to the administrators group

# Screenshots

![](https://user-images.githubusercontent.com/54775517/151206773-38e7a08d-adf1-47e5-8e4b-61576435d68d.png)

![](https://user-images.githubusercontent.com/54775517/151684445-79abe657-7bc2-4cd5-819c-8cc336982db9.png)

![](https://user-images.githubusercontent.com/54775517/151912482-3b6201a6-5c33-4e2e-aaab-964bbfb401ef.png)

![](https://user-images.githubusercontent.com/54775517/151912532-8d1eac63-653e-4d91-84b9-de6c15ddbaff.png)

![](https://user-images.githubusercontent.com/54775517/151913138-5115de9c-db34-47d6-b9dd-60f86858a7d8.png)

![](https://user-images.githubusercontent.com/54775517/151914779-079cdbe7-9369-4663-ab1c-cdfdbd5da4f6.png)