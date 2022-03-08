# Screenshots

![image](https://user-images.githubusercontent.com/54775517/157208423-7bf7d2dd-e409-4316-a2bf-3c53a30d1feb.png)

![image](https://user-images.githubusercontent.com/54775517/157267338-a0f45a15-a1fb-4822-96ec-ee9f8693974f.png)

![image](https://user-images.githubusercontent.com/54775517/157275979-2540de8b-66b6-4a8e-a5c9-7f4f8a0d5b2f.png)

![image](https://user-images.githubusercontent.com/54775517/157286314-2a99c010-229c-4d94-b50c-ece45360fb48.png)

![image](https://user-images.githubusercontent.com/54775517/157284952-e4330db0-e6d5-4f17-afe2-68f328075dd8.png)

![image](https://user-images.githubusercontent.com/54775517/157285970-ff808b89-dfc1-45ee-a429-7bc7db1dc5a9.png)

# Reflection

I had issues with the NFS file share since I forgot at the beginning of the semester to change my ESXi IP Address which messed with that along with having some strange issues when trying to get the OVA working but unzipping it and using the OVF worked just fine.  Creating users went perfectly smoothly along with creating the groups.  It did take me a bit to figure out exactly where to put the permissions in order to get the users to log in along with accessing their folder.  I eventually found out that it was in the folder permissions.

# NFS Datastore Creation

In vSphere, open the prompt to add a new datastore

Click NFS File Share then next

Put in a name, the volume and folder, and the IP Address of the share

Choose the ESXi host to connect it to

Hit finish