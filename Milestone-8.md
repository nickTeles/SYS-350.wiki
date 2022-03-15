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

![image](https://user-images.githubusercontent.com/54775517/158260712-7d13f2d5-ce66-416d-a400-c28ffd0d4e2f.png)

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

# Tutorial 4

## Navigate Project Menu

![image](https://user-images.githubusercontent.com/54775517/158262607-ae29459e-d408-40de-95b8-c03a0cbb27bb.png)

## Navigate Admin Menu

![image](https://user-images.githubusercontent.com/54775517/158262812-d555b83a-348c-469d-83d8-cd7d49f317b0.png)

## Navigate Identity Menu

![image](https://user-images.githubusercontent.com/54775517/158263430-1b07f9d5-712e-411e-a69d-5c3933248538.png)

# Tutorial 5

## Manage Images

Download the images locally first before running the next command and change the file name and directory to whatever the image location and name is

`openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --public 20.04`

![image](https://user-images.githubusercontent.com/54775517/158265304-64017dfd-76c9-4749-a899-da58224a9bb3.png)

`openstack --insecure image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/bionic-server-cloudimg-amd64.img --private 18.04`

![image](https://user-images.githubusercontent.com/54775517/158265503-002d9064-73f6-42d5-b052-c267f437b612.png)

`openstack --insecure image list`

![image](https://user-images.githubusercontent.com/54775517/158266579-f87f19d5-a544-4873-928b-354c856df7cd.png)

![image](https://user-images.githubusercontent.com/54775517/158267318-570fc094-2e8f-456d-9449-f19a01ab43c5.png)

## Manage Flavors

`openstack --insecure flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`

![image](https://user-images.githubusercontent.com/54775517/158267510-378681d1-1744-471f-8934-d0c18381abcb.png)

`openstack --insecure flavor list`

![image](https://user-images.githubusercontent.com/54775517/158267691-89f8d54b-cc1f-4b59-9277-eecb585cc9bc.png)

![image](https://user-images.githubusercontent.com/54775517/158267884-02fbf774-5e90-4b28-b233-9f8ce90e749d.png)

# Tutorial 6

## Managing Domains

`openstack --insecure domain create --description "My domain" mydomain`

`openstack --insecure domain list`

![image](https://user-images.githubusercontent.com/54775517/158269765-0504da78-9841-4e49-beeb-1f717840a7a4.png)

`openstack --insecure user create --domain mydomain --password admin admin`

`openstack --insecure role add --domain mydomain --user-domain mydomain --user admin admin`

![image](https://user-images.githubusercontent.com/54775517/158270571-e1447493-b1e7-4e42-8b1a-24fea67f1922.png)

`sudo bash -c 'cat > /var/snap/microstack/common/etc/horizon/local_settings.d/_10_enable_multidomain_support.py' << EOF`

`OPENSTACK_KEYSTONE_MULTIDOMAIN_SUPPORT = True`

`EOF`

`sudo snap restart microstack.horizon-uwsgi`

## Manage Roles

`openstack --insecure role create _member_`

`openstack --insecure role list`

![image](https://user-images.githubusercontent.com/54775517/158272076-6cc48b9f-7e58-4adb-8bad-1573fc4a0d82.png)

## Manage Projects

`openstack --insecure project create --domain mydomain myproject`

`openstack --insecure project list --domain mydomain`

![image](https://user-images.githubusercontent.com/54775517/158279774-1ccf6d2b-ef06-4135-8d50-1fbf6e5bfded.png)

## Manage Users and Groups

`openstack --insecure user create --domain mydomain --password mypassword myuser`

`openstack --insecure user list --domain mydomain`

![image](https://user-images.githubusercontent.com/54775517/158280598-ae5fdeda-f2ba-4877-9177-5185e7aff800.png)

`openstack --insecure group create --domain mydomain mygroup`

`openstack --insecure group list --domain mydomain`

![image](https://user-images.githubusercontent.com/54775517/158280725-d7f9e6c1-8726-49bb-8b52-0eecea82bbec.png)

## Manage Membership and Assignments

`openstack --insecure group add user --group-domain mydomain --user-domain mydomain mygroup myuser`

`openstack --insecure role add --project myproject --project-domain mydomain --group mygroup member`

Neither of these commands have any output to show in a screenshot

## Finish Setting up Admin User

`openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain member`

`openstack --insecure role add --project myproject --project-domain mydomain --user admin --user-domain mydomain admin`

Neither of these commands have any output to show in a screenshot

# Tutorial 7

## Enable Multi-tenacy

Enabled by default

## Switch to the User Account

![image](https://user-images.githubusercontent.com/54775517/158287075-49f6d18e-ae99-4b8f-b54c-7d13e4c34a9e.png)


## Manage Global Resources

`openstack --insecure image list`

![image](https://user-images.githubusercontent.com/54775517/158287165-01d856e1-ef38-472d-a897-2bbf6ed0d4e1.png)

## Manage Tenant Resources

`openstack --insecure keypair create --private-key ~/Downloads/mykeypair.pem --type ssh mykeypair`

`openstack --insecure keypair list`

![image](https://user-images.githubusercontent.com/54775517/158287319-82abbb04-198c-4015-992d-7b8141cbd9cf.png)

# Tutorial 8

## Credentials

`source ~/Downloads/myproject-openrc.sh`

Type the user's password in when prompted

Nothing to screenshot

## Display Network Topology

![image](https://user-images.githubusercontent.com/54775517/158289391-40576bd7-e1e1-4598-8dd1-33a1343e03cc.png)

## Manage Networks and Subnets

`openstack --insecure network create mynetwork`

`openstack --insecure network list`

![image](https://user-images.githubusercontent.com/54775517/158289512-92515715-fcce-4a96-93ba-45b6de20a03f.png)

`openstack --insecure subnet create --network mynetwork --subnet-range 192.168.0.0/24 --allocation-pool start=192.168.0.101,end=192.168.0.200 --dns-nameserver 8.8.8.8 mysubnet`

`openstack --insecure subnet list`

![image](https://user-images.githubusercontent.com/54775517/158289618-18eff2fd-b77f-4d83-8de4-75e9028ea134.png)

## Manage Routers

`openstack --insecure router create myrouter`

`openstack --insecure router list`

![image](https://user-images.githubusercontent.com/54775517/158289846-7f437905-1da2-4be0-948e-ba107c8b415f.png)

`openstack --insecure router set --external-gateway external myrouter`

`openstack --insecure router add subnet myrouter mysubnet`

## Manage Floating IPs

`openstack --insecure floating ip create external`

`openstack --insecure floating ip list`

![image](https://user-images.githubusercontent.com/54775517/158290153-18d8cf7e-26d1-4e60-ba4a-bb11bdb4b9ff.png)

## Manage Security Groups

`openstack --insecure security group create mysecuritygroup`

`openstack --insecure security group list`

![image](https://user-images.githubusercontent.com/54775517/158290411-4931140b-c3b6-45f7-b2f7-f01a07a5d569.png)

`openstack --insecure security group rule create --remote-ip 0.0.0.0/0 --dst-port 22:22 --protocol tcp --ingress mysecuritygroup`

`openstack --insecure security group rule list mysecuritygroup`

![image](https://user-images.githubusercontent.com/54775517/158290549-b2ecb6f4-9363-487c-83cd-e6968e947cd2.png)

# Tutorial 9

## Launch Instances

`openstack --insecure server create --flavor myflavor --image 20.04 --network mynetwork --key-name mykeypair --min 2 --max 2 myinstance`

CLI was throwing error codes so I did this through the web client

![image](https://user-images.githubusercontent.com/54775517/158291395-b10b4d7a-9bdf-4c53-b129-464e15f4b0ee.png)

![image](https://user-images.githubusercontent.com/54775517/158291447-3c6bb288-5dff-4f14-9bf1-287a980a1570.png)

![image](https://user-images.githubusercontent.com/54775517/158291493-2c393c1d-406f-4cfe-a129-29fb9c628062.png)

![image](https://user-images.githubusercontent.com/54775517/158291603-0a38f917-9539-459c-a1de-4bcbcadb4bba.png)

![image](https://user-images.githubusercontent.com/54775517/158291663-343ec2c2-1bdb-46af-acb2-3dcde565baeb.png)

![image](https://user-images.githubusercontent.com/54775517/158291780-e0165ccf-68a1-412b-95f5-cacafa854870.png)

## Associate Floating IP

![image](https://user-images.githubusercontent.com/54775517/158292890-6a0b635c-9cb7-46c0-98bc-32d4233765e6.png)

## Attatch Security Group

`chmod 0400 /home/USER/Downloads/mykeypair.pem`

`IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`

`ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP`

`openstack --insecure server add security group myinstance-1 mysecuritygroup`

![image](https://user-images.githubusercontent.com/54775517/158293355-93f64f8d-8730-4e7c-a81b-dd1749f9a791.png)

## Access Instances

`IP=$(openstack --insecure floating ip list | tail -n 2 | head -n 1 | awk '{print $4}')`

`ssh -i ~/Downloads/mykeypair.pem -o StrictHostKeyChecking=no ubuntu@$IP`

![image](https://user-images.githubusercontent.com/54775517/158302452-e6077012-1d44-4ea6-9adb-5ee75d437333.png)

## Delete Instances

`openstack --insecure server delete myinstance-2`

There is no output for this command

# Tutorial 12

## Uninstall MicroStack

`sudo snap stop microstack`
`sudo snap remove --purge microstack`
`sudo snap remove --purge openstackclients`
`rm -rf ~/snap/microstack/`
`rm -rf ~/snap/openstackclients/`
`sudo reboot`

![image](https://user-images.githubusercontent.com/54775517/158303528-854d6ef1-77f1-4b5c-939c-d42e369247e8.png)

# Video

[Video](https://drive.google.com/file/d/1UP2UhYcoqlQVKkRj3Xbc3gg141howW1l/view?usp=sharing)