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

## List OpenStack Services

`openstack --insecure catalog list`

![image](https://user-images.githubusercontent.com/54775517/158257622-cc2310cf-47c3-49a3-81ef-224f2b9c05c5.png)

## Explore Keystone Service

`openstack --insecure user list`

![image](https://user-images.githubusercontent.com/54775517/158257771-a27980b9-6de5-432a-97bd-f1bb38bd8d7a.png)

## Glance Service

`openstack --insecure image list`

![image](https://user-images.githubusercontent.com/54775517/158257903-7db7ed9d-d157-481b-81e1-e84295c64034.png)

## Neutron Service

`openstack --insecure network list`

![image](https://user-images.githubusercontent.com/54775517/158258028-b71262e4-9e5b-4102-90ad-8c42c9d3aac7.png)

## Nova Service

`openstack --insecure hypervisor list`

![image](https://user-images.githubusercontent.com/54775517/158258471-0650910f-6988-40ca-bce5-c1697ea46c0a.png)

## Cinder Service

`openstack --insecure volume list`

The output for this command was empty

