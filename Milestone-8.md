# Tutorial 2

## Use the CLI

`microstack.openstack server list --all-projects`

![image](https://user-images.githubusercontent.com/54775517/158223288-7b6f9434-da5d-4d73-8958-b54d47382465.png)

`sudo snap alias microstack.openstack openstack`

`openstack server list --all-projects`

![image](https://user-images.githubusercontent.com/54775517/158223904-0d375027-97ed-4f6b-97b0-ca11aba31f2f.png)

## Interact with SQL Database

`sudo snap get microstack config.credentials.mysql-root-password`

`sudo microstack.mysql -u root -p`

`mysql> show databases;`

![image](https://user-images.githubusercontent.com/54775517/158225728-46938f41-14c3-4fe2-a4e6-0d89a03996d4.png)

## Interact with Message Que Service

`sudo microstack.rabbitmqctl list_queues`

![image](https://user-images.githubusercontent.com/54775517/158226041-0ba80348-8cf9-48cb-999e-9ae578f150f0.png)

## OpenStack Dashboard

`sudo snap get microstack config.credentials.keystone-password`

No screenshot for this.  Prints out the password and I already did this in the past so not running it again

![image](https://user-images.githubusercontent.com/54775517/158230608-ea05cee8-6f50-4e4e-be83-0d5bc170a199.png)

## Setup OpenStack Client

`sudo snap unalias openstack`

`sudo snap install openstackclients`

`source ~/Downloads/admin-openrc.sh`

`openstack --insecure server list`

# Tutorial 3

