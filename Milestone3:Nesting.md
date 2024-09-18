> Before even starting I had to install chrome remote desktop on my management server. I achieved this by downloading the .deb file, running `sudo dpkg -i [name]` on that file, fixing the broke install/installing dependencies with `sudo apt --fix broken install` and running the original install command again to make sure the install worked. Then there was a configuration I needed to do, and it worked!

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

To begin with I had to download the .ova file because the link version was not working (403 Forbidden) so I downloaded the .zip file, and unziped it with `unzip [name]

I then started the deployment of the ova file by right clicking SYS350 under the first tab in vcenter, and clicking "Deploy OVA," Uploaded the file, named it, and finished the wizard.

![Screenshot 2024-09-12 at 11 06 11 AM](https://github.com/user-attachments/assets/0d22d0d6-c4a4-4758-bff7-25e19d55ee30)

Config all 3 nested devices, similar to the screenshot shown

![Screenshot 2024-09-12 at 11 26 53 AM](https://github.com/user-attachments/assets/a9013bde-c1e4-432b-8715-7227ce2c6342)

Tweak the settings in super5 to allow the nested hosts to work: *ESXI Host Site > Networking > 350-Internal > Edit Settings > Security*

![Screenshot 2024-09-12 at 11 29 16 AM](https://github.com/user-attachments/assets/8c649cc0-2bf1-4d25-8c46-7e88bf83f79c)

I then added all 3 of the nested hosts to SYS350. I did have to ping each of them by hostname to make sure they were on and connected properly, and after a bit of time they were. Like Super5, I left most things at the defaults, entered information where needed, and assigned the license at that step of the setup wizard.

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

## Kali Template

For kali I used the same specs as the Ubuntu install, seen below, then ran through the installer with the same username and password (deployer account) as the Ubuntu vm. During the installation I left everything at the defaults.

![image](https://github.com/user-attachments/assets/84e9d368-3b7c-4e22-8a12-c7c581197403)

> I chose kali for the second template because I didn't feel like using Rocky, I like it, and it has tools I can use for troubleshooting any potential network issues if they arise. I won't need to download anything to another vm. Plus it is an extremely versatile flavor of linux.