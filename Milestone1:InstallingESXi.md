# Introduction

In this lab we installed ESXi on our in class servers and laid the groundwork for our virtual environments. Below find each of the steps used to complete this lab. Pictures are included where I felt they were needed.

 - [Create a bootable ESXI USB](https://github.com/echadbourne/SYS-350/wiki/Milestone1:InstallingESXi#create-a-bootable-esxi-usb)
 - [Installing EXSi](https://github.com/echadbourne/SYS-350/wiki/Milestone1:InstallingESXi#install-esxi-on-the-super)
 - [Network Setup](https://github.com/echadbourne/SYS-350/wiki/Milestone1:InstallingESXi#network-setup)
 - [Creating Datastores](https://github.com/echadbourne/SYS-350/wiki/Milestone1:InstallingESXi#creating-a-new-datastore)
 - [Creating a VSwitch](https://github.com/echadbourne/SYS-350/wiki/Milestone1:InstallingESXi#create-vswitch)

## Create a bootable ESXi USB
1. Download and install [Rufus](https://rufus.ie/en/)
2. Run Rufus and select your blank USB
3. Select the ISO you want (In this case ESXi)
4. Leave all the defaults
5. Run it and if it asks anything select yes

This is what the download section of the page looks like:

<img width="744" alt="Screenshot 2024-08-28 at 2 02 22 PM" src="https://github.com/user-attachments/assets/3064a2fb-8f60-4a19-a040-c70840ec7201">

*I did not actually do this part myself so I do not have any pictures of the process itself, just the webpage where you download Rufus*

## Install ESXi on the super

1. Plug in the USB and restart the server ("Set Power Reset" in the KVMI/HTML5 interface)
2. Spam F11 to reach the boot menu
3. Select UEFI: USB 2.0 option (I forgot to get a picture of this but I think this is what it is called)
4. Select the smallest disk - **DO NOT Install to the USB, that would definitely cause problems**

![image](https://github.com/user-attachments/assets/85eaa6be-7c10-4ab7-a0e4-a6fe4c37a1eb)

5. Set a root password - *Remember this root password because if you forget you will have to restart the whole class*

After installation is complete it should reboot automatically

## Network Setup

Configure the applicable IP addresses and subnets

![image](https://github.com/user-attachments/assets/0b58ebb7-4bc9-4f2d-82c0-27baa6d35cb2)

Plug in the interface and turn it on in the network management settings

![image](https://github.com/user-attachments/assets/fa4a7239-ba10-4a84-8603-de67a818693d)

## Creating a new Datastore

Go to the "storage" tab and create a new datastore. Use the default options and name the new one "datastore2-super5"

![image](https://github.com/user-attachments/assets/3580c4e4-a8c9-475f-a7cb-78243d04a963)

Browse the new datastore and create a new directory called isos, then upload pfsense and ubuntu isos to the directory

![image](https://github.com/user-attachments/assets/9697b2d2-2e44-4cc2-92cd-71f14ea09112)

## Create VSwitch

Networking > Add a standard virtual switch

![image](https://github.com/user-attachments/assets/db35deea-c806-4aeb-94fa-86a3c7214314)

Internal portgroup

![image](https://github.com/user-attachments/assets/1c742364-59c0-4fee-a19a-9b967bc67fc2)

## pfsense

The pfsense setup was pretty standard, I had to create a new virtual machine with the following settings:

 - EXSi6.5 Compatability
 - Other, FreeBSD (64-bit)
 - Put it in datastore2
 - 2GB RAM
 - THIN Provision on the disk
 - 2 network cards - 1 on VM Network, 2 on 350-Internal (One of these will need to be added)
 - CD points to pfSense ISO file

### Install pfSense

Use all the defaults, and make sure to select the disk by pressing space when it comes up

Before reboot:
 - Power off
 - disconnect cd by changing to "host device"
 - Take a snapshot called base

### Configure the Firewall

Go through the prompts and set the correct IP addresses, then go to 10.0.17.2 to finish setting up the firewall. Default username and password are "admin" and "pfsense"

## mgmt1

### Xubuntu VM

New VM, Linux distro and Ubuntu (x64). Used these settings for it:
 - 5GB RAM
 - 2 CPU
 - 30 GB THIN disk
 - Put it on VMNetwork for installation
 - Point it to the xubuntu ISO

### Installing Xubuntu

Minimal installation, and make the useraccount generic, like Champuser. Then wait for it to install

### Final Check

Ping a couple different things to make sure internet connectivity is working

![image](https://github.com/user-attachments/assets/63d71b9a-02b2-4705-9db6-c37e6e447534)

## Reflection

Most tips and tricks are interwoven into the rest of the entry, but I think most of the learning curve for this milestone was learning how to use the ESXi UI to do everything we needed to do. The VM Creation is very similar to the settings I've seen on the VMs we've used for past classes, so that made sense to me. Most of the installations used the default options, and I didn't run into any problems with installation, firewall setup, or mgmt setup.
