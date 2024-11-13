Enable ip forwarding:
 - Update the value `sudo sysctl -w net.ipv4.ip_forward=1`
 - Make this persistent upon restart
   - Go to `sudo nano /etc/sysctl.conf`
   - Uncomment `net.ipv4.ip_forward = 1`

Install kvm
 - `sudo apt install qemu-kvm libvirt-daemon-system bridge-utils virtinst virt-manager`
> Originally this command also had `libvert-clients` in it but that package was not found so I had to remove that
 - check if the service is active with `sudo systemctl is-active.` It is okay if it returns inactive, we just want to check if the command works
> It returned active for me

Add your ubuntu user to the libvirt group
 - `sudo usermod –a –G libvirt [user_name]`

Relog, then open the virtual machine manager with `sudo virt-manager`

![{4E1EFFAB-CAB1-44B0-B1C1-FE8F4F845FF6}](https://github.com/user-attachments/assets/95b75142-f3d3-41ca-8c39-cd2b23746345)

Download the VirtIO drivers and windows iso, and move them to `/var/lib/libvirt/images`

Make sure virt-manager is open, and go to file > new vm
 - Select the ISO option, and browse to the windows ISO. Make sure to change the operating system to Microsoft Windows Server 2019, not 2022
> I had to delete the autodetected one and retype the name and click the right one to get it to stay

![{8A90C2D7-514C-48C5-8582-CCEDF04C7B01}](https://github.com/user-attachments/assets/93c3759e-271a-4cf1-add5-002e9232e507)

Set the memory and CPU

![{546D5695-F07A-4823-B04D-85E3945E5CBB}](https://github.com/user-attachments/assets/c67455e4-9ba9-49a0-8877-90c14e1ba701)

Create a new storage volume in the `/var/lib/libvirt/images` directory with the following settings

![{DC5D2FDD-EEE5-42A3-A857-8AC9BCA6EE57}](https://github.com/user-attachments/assets/427f4b2a-84e1-4b8c-a4a9-d6be4ce1bd6e)

![{4C8E35A4-2006-4460-AEF9-FA8DC38D7DDF}](https://github.com/user-attachments/assets/42716bb1-5e71-472a-bb50-4f360030cf07)

Change the SCSI disk to VirtIO

![{8F121335-195E-4F3B-90FC-6DEA93D4A6F5}](https://github.com/user-attachments/assets/af8203d2-ce77-44a4-b472-2c71e66cfb5b)

> Make sure to click apply, this button was originally off the screen for me

I also decided to make a new disk with the "add hardware" button. I made it 10 GB, as per the tutorial

![{F0F9883D-D7AB-4C38-8516-1666EF443A29}](https://github.com/user-attachments/assets/2d690838-34a3-46e3-af9d-89497e644113)

Make sure the SATA cdrom 1 device points to the windows iso

![{0989994E-C35A-4BFD-8135-B32DD65DF541}](https://github.com/user-attachments/assets/df9dd795-b939-492e-8dcc-8a0992b94e19)

Create a new sata cdrom that points to the virtio driver

![{6C2DBC90-2AFA-48D5-8E61-20A90542FAF5}](https://github.com/user-attachments/assets/199d1372-e4a9-4b81-9924-e63b29e91170)

Set the NIC device model to virtio

![{FA165048-2BC3-4C75-9697-1373EAE57914}](https://github.com/user-attachments/assets/492c48bf-f797-4468-86dd-063145dbd763)

**Begin the Installation**

## Windows Installation

Go through the setup, select standard desktop experience, when it asks for a disk click load drivers > ok, make sure to select "2k19" on the drivers window

![{22AF624D-C939-4EF9-BF6C-C31E657C7ECE}](https://github.com/user-attachments/assets/002801c6-0802-4ce6-a88b-93f3b30837da)

Select the 25GB drive, and finish the install.

Let the computer reboot, use `sconfig` to do the following
 - Set the time zone to eastern
 - Update the os (optional)
 - Set updates to manual

Allow remote desktop in the firewall with the powershell command: `Enable-NetFirewallRule -name RemoteDesktop-UserMode-In-TCP`
 - `Set-ExecutionPolicy Unrestricted`

![{E7B41D75-E8F9-4AFE-B69D-CB050B5E6179}](https://github.com/user-attachments/assets/e19d397c-44e9-4ae3-8a2e-ac86f4d46dad)

### Install drivers

Navigate to the virtio-win CDROM and run "virtio-win-gt-x64" to install the drivers, and "virtio-win-guest-tools" for the guest tools

![{06155985-9C3D-47D0-9E68-4CFF90584FEB}](https://github.com/user-attachments/assets/18086fe3-185a-4761-9a64-e24960b39436)

> It asked for a restart here so I restarted it

Install chrome, I had to download the chromesetup.exe from the class file server and run it

I then downloaded and ran the cloudbase setup file. I kept everything default, and used these options in the configuration options

![{E1F42299-52F9-4B6A-8E51-0DFA6D4E759C}](https://github.com/user-attachments/assets/bcb740a9-73b7-4898-b5de-455091c87bbb)

I then clicked the two checkboxes at the end of the installer, clicked finish, and let the sysprep do its thing.

## Image Import

Start by creating a network and corresponding subnet called sys350. I created a 10.0.17.0/24 network, with a gateway of 10.0.17.1.

<img width="716" alt="Screenshot 2024-11-07 at 11 31 58 AM" src="https://github.com/user-attachments/assets/25cfb612-7448-415c-88e2-4a44cf1d81d9">

The ip allocation is 10.0.17.100,10.0.17.254

Create a new interface on the router for the sys350 subnet

<img width="712" alt="Screenshot 2024-11-07 at 11 39 01 AM" src="https://github.com/user-attachments/assets/ffd6c7ea-b0b7-4f68-9700-a78d3d6eed31">

<img width="722" alt="Screenshot 2024-11-07 at 11 40 20 AM" src="https://github.com/user-attachments/assets/ea1dbdbd-43e8-433d-8f58-81168eceb38f">

Create new keypair

<img width="734" alt="Screenshot 2024-11-12 at 10 08 07 AM" src="https://github.com/user-attachments/assets/427bba4c-ea1e-4fbe-84ba-5ad45bedd796">

New floating IPs

<img width="912" alt="Screenshot 2024-11-12 at 10 09 46 AM" src="https://github.com/user-attachments/assets/db914892-ee7f-496f-b5c4-8a16f424304e">

Change ownership of the file

<img width="597" alt="Screenshot 2024-11-12 at 10 33 20 AM" src="https://github.com/user-attachments/assets/96b17b54-5449-4d16-b8d3-3e5a46559cff">

Import it to openstack

<img width="843" alt="Screenshot 2024-11-12 at 10 40 58 AM" src="https://github.com/user-attachments/assets/7315b6ce-8044-4614-814c-1e9d6a18f02f">

Success!

<img width="1339" alt="Screenshot 2024-11-12 at 10 59 29 AM" src="https://github.com/user-attachments/assets/7836b059-290e-44f4-bdaf-6519b26a5a44">

Flavor created for the new instance

<img width="989" alt="Screenshot 2024-11-12 at 11 03 40 AM" src="https://github.com/user-attachments/assets/5be8510b-a00a-4b7b-b566-0488128a088c">

Instance created

<img width="1383" alt="Screenshot 2024-11-12 at 11 18 26 AM" src="https://github.com/user-attachments/assets/db930270-98f4-4d71-8a3d-674382aa06e7">

Security group applied

<img width="1070" alt="Screenshot 2024-11-12 at 11 18 53 AM" src="https://github.com/user-attachments/assets/134ba55f-0439-4bf0-8b7d-2b5fa5e83f90">

Security group rules

<img width="1226" alt="Screenshot 2024-11-12 at 11 19 07 AM" src="https://github.com/user-attachments/assets/30befd07-2622-4237-9d5f-276bccd5419c">

Floating IP allocation

<img width="982" alt="Screenshot 2024-11-12 at 11 25 38 AM" src="https://github.com/user-attachments/assets/caabf743-bda1-473b-8002-d54baa8e2a4b">

> As I understand it, this allocates an IP that can be accessed from outside of the SYS350 network, aka via our super, which is acting as a router for the sys350 internal network. the sys350 network is being hosted "inside" the super via openstack, and we need floating ips like the 20.20.20.1 to access things inside. This is separate from the WAN the super is also on alongside other supers.

Next I had to ping the floating IP for the VM. This didn't work initially, because the windows firewall automatically had pings to the computer disabled, so I had to go and enable "File and Printer Sharing (Echo Request - ICMP)" For both outbound and inbound on the windows firewall, then it worked.

![{6C962C48-D857-44F8-99AC-3A03FDF5FF51}](https://github.com/user-attachments/assets/29456f6c-447e-464b-98a3-b845b346cbe5)

![{FE16D9A1-E042-4A22-B3AE-092B75FECBF8}](https://github.com/user-attachments/assets/34e4871b-64cf-41bb-86be-68fb0d56bb60)

I then installed remmina with `sudo apt install remmina` and set up a new connection with the following settings:
 - Name: Windows2019
 - Server: 10.20.20.175:3389
 - Username: Administrator
 - Password: [password for the administrator account]

![image](https://github.com/user-attachments/assets/0efc4188-7be6-4972-b34a-e408798b371a)

I then hit "Save and connect" and had a working vm with remote desktop

![image](https://github.com/user-attachments/assets/716bed82-dcce-4d44-88a4-40391e4d0575)

> In order to get RDP to work, I had to enable remote desktop via the settings. Once I hit this button, it was fine.
> ![image](https://github.com/user-attachments/assets/1e9d7913-fb41-41a5-88aa-4174facca9ff)

## Reflection

This deployment was definitely different form vsphere, but I actually think it went smoother for me than vsphere did. There was a good amount of documentation on openstack, and while it was definitely finicky, it worked pretty much as expected with little issue. I feel like the only problems I had with it were a lack of understanding of the tool on my part, since it is completely new to me, and I already had prior experience with vsphere from other classes. I think this was a pretty good and informative part of the course.