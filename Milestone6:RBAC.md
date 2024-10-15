# Part 1: Storage with NFS

## Task 1

### New datastore NFSshare

Go to datastores, right click on SYS-350, Storage > New Datastore > Select NFS
 - NFS 4.1
 - No kerberos
 - Attached to Super5 (none of the nested hosts)

Following configuration:

![image](https://github.com/user-attachments/assets/04d43540-aa2d-4cd8-8fd4-fec91a458239)

I then created a file called "super5.txt" by just echoing some text to a file with that name, like so:
 - `echo "I am super 5" > super5.txt`

Then uploaded the file to the NFS share by clicking "upload" and selecting my file

![image](https://github.com/user-attachments/assets/0e6e3861-05be-46df-a4af-719d003355be)

> This didn't work the first time, I had to open the esxi console and accept the certificate to get it to work. I suspect the certificate had just expired since this management computer basically never turns off

## Task 2

Create a second datastore, similar to the first, with these configurations:

![image](https://github.com/user-attachments/assets/9e80da79-5d63-4944-93dd-7381158fee11)

Go through the process of deploying a new VM from a template, and make sure to select the Super5-NFS-VMs Datastore

![image](https://github.com/user-attachments/assets/e3dc9a0d-03ad-43dc-9283-98bf500c006c)

Make sure to check if the vm is Thin Provisioned by clicking "customize hardware" and dropping down the hard disk

![image](https://github.com/user-attachments/assets/7650f362-ada7-46a3-87ec-69375e0ba768)

![image](https://github.com/user-attachments/assets/0aa92c96-e87f-4a13-bfca-d1226bd0b5cd)

Cloned VM in the datastore:

![image](https://github.com/user-attachments/assets/25be6550-0379-4aad-ae21-7e43d7bfbe4b)

> At first it showed my new VM as orphaned, which was a little startling since I had problems with cloned VMs being orphaned when I created them in the past. That was related to my datastore not having enough room, so I was worried that someone had accidently filled up the space with a thick provisioned vm. This did not turn out to be the case though, as I waited a bit and as I was drafting my email it fixed itself, so I think the VM showed as orphaned while it was being created

> Also, it shows the VM as being in both datastore2 and the NFS datastore, I'm not sure why it does that since I only selected the NFS datastore, but if it's in the shared folder (which it is) than I'm not too worried. I suspect it might have to do with having to select super 5 as the deploying host.

# Part 2

## RBAC

Create new folders and new AD users

![{25CE7619-3185-47FB-96F1-B0B37C9C0B43}](https://github.com/user-attachments/assets/aa620666-4468-455b-9b72-a45d2f01077a)

Make sure to uncheck "User must change password at next login

![{80847226-EAB1-4990-A93A-1F462898F508}](https://github.com/user-attachments/assets/9eb6d928-0599-43e0-89d8-dc9b3d9f3714)

![{261A291B-EFC2-4B0A-BC20-88853065ED0C}](https://github.com/user-attachments/assets/dd6b2555-af5b-457e-8eb5-2580b2ed971e)

Create two new AD groups (in AD Users and Computers, New > Group)
 - sys350-power-user (alice)
 - sys350-restricted-user (bob and charlie)

Adjust the Alice folder so that it has the following permissions:

![image](https://github.com/user-attachments/assets/8b4d5125-e9bd-42d3-a565-edae5ec84aa4)

Drag a VM to the alice folder, then verify that alice can only see that one VM:

![image](https://github.com/user-attachments/assets/24c84c29-fb3b-476a-9e10-fb625e267dbd)

Add another vm to the shared VM's folder, and add permissions so power users are "Virtual Machine Power User" and restricted users are "Virtual Machine Console User." At this point my setup looks like this:

![image](https://github.com/user-attachments/assets/6f84fc66-8317-43b7-a6ef-795d7420a331)

This means that bob will not be able to take a snapshot of the vm, but he can see it

![image](https://github.com/user-attachments/assets/6b2630fe-b3a7-4af0-aeee-5fe1cf1277e1)

> I didn't really have any problems with this section, which is why there isn't much reflection. It all seemed pretty straightforward. Create an AD group, then assign a specific vsphere role to that group for a specific folder.

### Cloning Roles

Go to Administration > Roles > Select the role you want to clone, then press "clone"

![image](https://github.com/user-attachments/assets/6d13ba62-f386-45ed-961c-a98b5969c1ed)

Edit the cloned role to remove power on and off functionality

![image](https://github.com/user-attachments/assets/d647099b-a337-4981-91ca-c28472407ec7)

Edit the restricted user permission to use the new role, and now charlie cannot power on or off a vm in that folder

![image](https://github.com/user-attachments/assets/db5a31e0-69a6-4b43-be0c-86d32b250624)

> This was also pretty simple. clone a role that has most of what you need, but edit one small setting in it, then edit the permissions to reflect the new role

# Security Implications

NFS is vulnerable because it can be easily intercepted or seen. There was no authentication needed for me to put files into the NFS, so if an attacker were to find a vulnerable NFS Server they could easily interfere with the files on there, either just seeing them, editing or changing them, or adding something malicious. Specifically, NFS version 3 provides less security and authentication features, meaning overall it is less secure than NFS version 4 or higher.