## Two new networks

Create two new switches and two new port groups for the new networks - DMZ and MGMT

![{C33AA8E6-702E-4526-BE5C-5710FF1CFFD2}](https://github.com/user-attachments/assets/cccf356b-dbce-45ab-ad4e-d61d1e4d282d)

![{ED2F8760-7D6A-4AE3-8039-151E86040D1E}](https://github.com/user-attachments/assets/b34b48b9-ca32-48d7-bce0-7772c83b6ca3)

I also had to add two new network adapters to my firewall

![{14379C0C-63F9-4054-858C-AB08043CB8C0}](https://github.com/user-attachments/assets/8838cf1e-d188-4f5c-a048-f3b6aa74aecd)

### MGMT Network
 - 10.0.18.0/24

| Host | IP Address |
| --- | --- |
| fw1 | 10.0.18.1 |
| Monitor01 | 10.0.18.10 |
| Backup01 | 10.0.18.20 |

### DMZ Network
 - 10.0.19.0/24

| Host | IP Address |
| --- | --- |
| fw1 | 10.0.19.1 |
| Web01 | 10.0.19.10 |
| Web02 | 10.0.19.20 |

I then configured the new network adapters to use the addresses shown above for their respective interfaces, here are some screenshots for how I configured MGMT:

![{0766F60C-C4D8-4BCD-8196-9E7B377D05E8}](https://github.com/user-attachments/assets/703c01d1-d778-4bfe-9a98-544bedb482ce)

![{320F8795-0401-45A4-BE06-C847F580464C}](https://github.com/user-attachments/assets/6432e480-2aa5-4530-baf4-9f0d8e3c0c12)

## Web Servers

I cloned my kali template to two new vms, naming them web01-name and web02-name respectively
> I checked the options to power on the vm once it was created, and to alter the hardware configuration while I was setting it up. Then I connected the network card to the DMZ network so it would be connected to the proper network when it was turned on

Once the vms were created, I went into each and assigned their IP addresses manually
> I could have set up DHCP but there were only gonna be two hosts in each new network, plus some of them are web servers that should have static IPs anyway, so it felt like an unnecessary step. Also, I realized that the DNS server was on a different network, so I left that blank for now since I don't yet know how that is supposed to work.

### Apache

Apache2 is already installed on kali (you can check with `sudo apt install apache2`)
 - Run it with `sudo service apache2 start`
 - Check it's status with `sudo service apache2 status`

The location that html files are read from is `/var/www/html` so I created a new file, "hello.html," It looks like this:

![{179F9DFD-D6CA-4325-8FED-5FFF20D6A3D2}](https://github.com/user-attachments/assets/f84aa980-4017-4ace-b221-f9306ba0fa49)

> Here is the web01 webpage displayed on web02
>
> ![{52CC6C06-CED6-4CBC-93C0-4A675948C44F}](https://github.com/user-attachments/assets/f3b273c8-55aa-433c-b4aa-d98b2eda9fc4)

## MGMT

Next was the management network, which involved cloning two vms from my ubuntu template. I did the same configurations as the kali servers, only changing the network adapter to the MGMT network

![{444E53E8-8737-4283-884D-4C7803BE3FB4}](https://github.com/user-attachments/assets/dc853383-19e6-4d57-b839-04524c90c729)

I then set each ubuntu server up according to [[this|https://github.com/echadbourne/SYS-350/wiki/Milestone7:Review#mgmt-network]] configuration

## Firewall Configuration

Next I had to set up the firewall rules. First I had to allow MGMT and DMZ access to the internet, which I did like so:

![{731EFE28-0588-4ABB-8C15-15D14206E059}](https://github.com/user-attachments/assets/cb01decb-21e5-43f1-a255-61fbbf86bb34)

> Here's what the firewall rules look like for MGMT and DMZ
>
> ![{D9759F60-877C-4E70-908E-F380A6FE64CE}](https://github.com/user-attachments/assets/26da2b96-bfee-4f89-84e0-6378e59f6ce9)
>
> ![{CC8B5874-7619-421E-B8EF-581BBAEB2B7B}](https://github.com/user-attachments/assets/95889c34-ee11-4a21-bf2b-b5584d8c7473)
>
> I had some trouble with these allowing mgmt and dmz to interact with the internet, basically I just needed to edit one of my rules to say DMZ/MGMT to anywhere got a pass