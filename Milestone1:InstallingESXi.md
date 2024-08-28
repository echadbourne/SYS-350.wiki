# Introduction

In this lab we installed ESXi on our in class servers and laid the groundwork for our virtual environments. Below find each of the steps used to complete this lab. Pictures are included where I felt they were needed.

 - 

## Create a bootable ESXi USB
1. Download and install [Rufus](https://rufus.ie/en/)
2. Run Rufus and select your blank USB
3. Select the ISO you want (In this case ESXi)
4. Leave all the defaults
5. Run it and if it asks anything select yes

## Install ESXi on the super

1. Plug in the USB and restart the server ("Set Power Reset" in the KVMI/HTML5 interface)
2. Spam F11 to reach the boot menu
3. Select UEFI: USB 2.0 option
4. Select the smallest disk 

![image](https://github.com/user-attachments/assets/85eaa6be-7c10-4ab7-a0e4-a6fe4c37a1eb)

5. Set a root password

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