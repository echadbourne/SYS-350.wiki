> Before even starting I had to install chrome remote desktop on my management server. I achieved this by downloading the .deb file, running `sudo dpkg -i [name]` on that file, fixing the broken install/installing dependencies with `sudo apt --fix-broken install` and running the original install command again to make sure the install worked. Then there was a configuration I needed to do, and it worked!

# Part 1: Nested Virtualization

To start with I had to make sure that my new nested boxes had DNS and PTR records according to the [[IP Resource|A:IPInformation]]

<img width="701" alt="Screenshot 2024-09-11 at 3 17 20 PM" src="https://github.com/user-attachments/assets/2803ef40-8929-44ee-a90e-5a225b332fd4">

## Step 2: ESXi Autostart

In the ESXi Web console (not vcenter, for some reason this is not possible in vcenter) under "Actions" > Enable autostart, in this order:
1. FW
2. MGMT
3. DC
4. Vcenter

Then go to Host > Manage > System > Autostart to verify that it is in the right order.

<img width="698" alt="Screenshot 2024-09-11 at 3 28 00 PM" src="https://github.com/user-attachments/assets/c71414b6-61d5-4af1-9028-0c738c863650">

<img width="1144" alt="Screenshot 2024-09-11 at 3 28 26 PM" src="https://github.com/user-attachments/assets/2f50fa76-f9b4-4759-9da0-86e983084d7a">

## Step 3: ESXi Virtual Appliances

> To begin with I had to download the .ova file because the link version was not working (403 Forbidden) so I downloaded the .zip file, and unziped it with `unzip [name]`

I then started the deployment of the ova file by right clicking SYS350 under the first tab in vcenter, and clicking "Deploy OVA," Uploaded the file, named it, and finished the wizard.

![Screenshot 2024-09-12 at 11 06 11 AM](https://github.com/user-attachments/assets/0d22d0d6-c4a4-4758-bff7-25e19d55ee30)

Config all 3 nested devices, similar to the screenshot shown

![Screenshot 2024-09-12 at 11 26 53 AM](https://github.com/user-attachments/assets/a9013bde-c1e4-432b-8715-7227ce2c6342)

Tweak the settings in super5 to allow the nested hosts to work: *ESXI Host Site > Networking > 350-Internal > Edit Settings > Security*

![Screenshot 2024-09-12 at 11 29 16 AM](https://github.com/user-attachments/assets/8c649cc0-2bf1-4d25-8c46-7e88bf83f79c)

I then added all 3 of the nested hosts to SYS350. I did have to ping each of them by hostname to make sure they were on and connected properly, and after a bit of time they were. Like Super5, I left most things at the defaults, entered information where needed, and assigned the license at that step of the setup wizard. 

> In order for this to work I needed to make sure all of the nested hosts were on, because they could not be added if they were off

![Screenshot 2024-09-12 at 11 46 54 AM](https://github.com/user-attachments/assets/135ba5a6-e75c-490c-8477-7adc159a0264)

# Part 2: Templates

## DHCP

I used DHCP on pfSense. To do this entered the LAN configuration and set the IP again, and enabled DHCP on the LAN. I then went to the online management portal and configured the DHCP with all of the pertinent information. All I set was the DNS server, Default Gateway, and domain name. Everything else was default

>  I realize that I could have done this entirely with the GUI, but my brain is tired of networking today so this is what I did.

## Ubuntu Template

Next I downloaded the ubuntu iso from the class server and set it up as a vm in vcenter with the following configurations:

 - Thin Provision hard disk
 - CD point to iso

I turned on the new vm, and proceeded with the ubuntu installation, using this as my default setup:

![image](https://github.com/user-attachments/assets/42fe025b-6f06-4f61-9562-4a428f22ee3a)

> I had a ton of problems with getting ubuntu to install properly, I even tried a few other distros (mint and xubuntu) and had very little luck. Turns out I needed to install ubtuntu in offline mode. If it was installing in online mode it would get stuck on "Get 85," but if it was installing in offline mode it got past "Get 85" just fine. Once I got a working Ubuntu install, things seemed to work as intended.

### Install VmWare tools

In vSphere, click on the notification that says vmtools is not installed, and mount the drive to the vm. 

> In the vm, move the compressed file to another folder (eg Downloads) and extract it, then via command line run the vmtools installer .pl document. I left everything at the defaults in the script, then checked the version with `vmware-toolbox-cmd -v` command:
>
> ![{38D2B6ED-E71B-41E4-818E-DC0196152258}](https://github.com/user-attachments/assets/850bf9bb-57c6-4295-8513-0c19f4524ca2)
>
> If you tried to extract the compressed folder from the drive to another location it would give a "no space" error, which is why copying the zipped folder to somewhere else first was necessary. Of note, if you need to check drive space on linux you can use the command `df -h`

Install perl, it was already installed and the latest version

![{AEF2BFA2-430A-4B72-898B-DBDD3DD02B9F}](https://github.com/user-attachments/assets/64f4596e-2ce9-424f-aaae-57371432e086)

**Power down, snapshot called base**

### Convert to Template

Right click the vm > Templates > Convert to template

![{03719CA0-5E86-4899-BEAA-A60DF7A3CB6B}](https://github.com/user-attachments/assets/5a297b68-67bf-415e-8147-366f8f9e0ddb)

Hamburger Menu > Policies and Profiles > VM Customization Specifications. Create a new one with the following settings:

![{A5E23E92-BB7F-4321-A3D6-C0E3EACCC616}](https://github.com/user-attachments/assets/5c7be959-e9ee-42b0-867e-e51bcafd0f45)

> I ended up making both of the templates simultaneously because there was a lot of waiting for both to install and do things, so while I was waiting on one task I would swap to the other, eg. Kali installing, so go work on Ubuntu Template things

## Kali Template

For Kali I used the same specs as the Ubuntu install, seen below, then ran through the installer with the same username and password (deployer account) as the Ubuntu vm. During the installation I left everything at the defaults.

![image](https://github.com/user-attachments/assets/84e9d368-3b7c-4e22-8a12-c7c581197403)

> I chose kali for the second template because I didn't feel like using Rocky, I like it, and it has tools I can use for troubleshooting any potential network issues if they arise. I won't need to download anything to another vm. Plus it is an extremely versatile flavor of linux.

vmtools was already installed on the kali box, heres the version:

![{D0FC3412-DB1E-41EB-9EF7-28876B994075}](https://github.com/user-attachments/assets/0945dfc6-15eb-4253-a357-3a23569ad2c6)

Install perl, it was already installed on the vm

![{3C848442-3009-4A0D-A240-6D54F9448D26}](https://github.com/user-attachments/assets/0d216343-1e71-43d2-b39b-778dc8c08ca8)

**Power down, snapshot called based, convert to template**

### Kali Specification

Same process as the Ubuntu Specification

![{D4FDB547-922D-463C-BEBE-9CE615F35C0E}](https://github.com/user-attachments/assets/6865da04-5c02-4bfa-a86a-6a5e722e1041)

## Deploy VM from template

Create a new VM > Deploy from template

### Ubuntu

Named it ubuntu1-elizabeth, set the ip address to 10.0.17.110, selected Customize Guest OS to select your specification to be able to do the hostname and ip address

![{9CC3373E-C6AD-4753-B502-56F6AD711CD3}](https://github.com/user-attachments/assets/212a73ca-544a-44ff-850f-5cbf8b6c48e5)

![{32DDB085-A359-4A35-8791-F7AA88A1A9F5}](https://github.com/user-attachments/assets/27e3f017-021e-45d6-8ba7-21ddb3cd9bf5)

> The template did not set the ip like it was supposed to but it should get DHCP

### Kali

![{792A7BA4-10B6-4F52-A92B-3DF3329142DF}](https://github.com/user-attachments/assets/afe450bf-1c00-4355-8a21-ad0ed0ac9be6)

<img width="947" alt="Screenshot 2024-09-18 at 1 23 28 PM" src="https://github.com/user-attachments/assets/b083bbc5-b536-485e-a769-59edb042835a">

> I think this is the right screenshot, in all the craziness there was lots of cloning happening. But this shows a vm cloned from a template, which is the goal here

> Another note, I had problems with my Kali template not working correctly after it's conversion. I ended up having to make a whole new Kali vm on Datastore 1 rather than Datastore 2, cloning it for safekeeping, and then converting it to a template, which then worked. I think Datastore 2 might be a bit broken, but the point is I have a working Kali template. 

> The kali specification didn't do what it was supposed to but we checked it in class and it should have been fine.
