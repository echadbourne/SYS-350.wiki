> Reflection sections are highlighted like this in this lab

## Step 1: Upload WinServer and VCSA ISOs

Located in the X: drive

![image](https://github.com/user-attachments/assets/c5a39878-e247-47ee-b572-4cf97d34437f)

## Step 2: DC1-350

Set up the VM with 2 CPUs and 8GB of RAM, make sure its pointing to the Windows server ISO, set it up on the VMNetwork rather than the SYS350 internal.

When installing, make sure to select the desktop experience

use `sconfig` in powershell to install updates and configure other things

Run this [script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) to sysprep the box

Install vmware tools, in ESXi, Action > Guest OS > Install VMWare tools. Then in the vm run setup 64 from the mounted dvd drive

Power off and change some settings on the Windows Server 2019 box:
 - Network to 350 internal
 - CDROM to host device

*Take a snapshot called base*

Configure the networking with the following:
 - IP: 10.0.17.4/24
 - GW: 10.0.17.2
 - Initial DNS: 10.0.17.2
 - Hostname: DC1-*name*

> I did not do the domain name yet because the domain has not been created. At this point I also needed to create a password for the Administrator account because that was causing problems when creating the domain and promoting the server to a domain controller.
>  - I was also running into and issue with the windows installation borking itself at this step if I was not very careful about doing the domain creation and promotion carefully. I ended up reverting to the base snapshot, and redoing the whole process very carefully with lots of restarts to make sure it accepted the Administrator password and worked properly.

Add ADDS/DNS with Management tools - this doesn't need much explaining and can be found in other labs
 - Created named admin *[name]-adm*, added them to the Domain Admins and Enterprise Admins group
 - Created records for all of the active devices on the network at the moment - fw1, mgmt1, dc1, super5, and vcenter (the ip information for all devices can be found [[here|IP Information]]
 - Verified that all of the pointer records were correct

> Later I actually went back and redid the records for super5 and vcenter because I had capitalized them by accident and I didn't want it to cause any problems or frustration in the future. This basically just involved deleting the old records and making new ones, because if I tried to make the new ones first it would throw errors

## Step 3: VCenter Installation

Next I changed the DNS settings on the mgmt server to point towards 10.0.17.4, my AD server
