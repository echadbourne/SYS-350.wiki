## Step 1: Upload WinServer and VCSA ISOs

Located in the X: drive

![image](https://github.com/user-attachments/assets/c5a39878-e247-47ee-b572-4cf97d34437f)

## Step 2: DC1-350

Set up the VM with 2 CPUs and 8GB of RAM, make sure its pointing to the Windows server ISO, set it up on the VMNetwork rather than the SYS350 internal.

When installing, make sure to select the desktop experience

use `sconfig` in powershell to install updates and configure other things

Run this [script](https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1) to sysprep the box

Install vmware tools, in ESXi, Action > Guest OS > Install VMWare tools. Then in the vm run setup 64 from the mounted dvd drive

https://helpdeskgeek.com/windows-11/how-to-fix-windows-could-not-complete-the-installation/