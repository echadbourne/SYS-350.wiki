## Setup

Create an Ubuntu bootable media with Rufus, plug in, navigate to the IPMI address (defined in the spreadsheet) and open the HTML5 interface

Remote Control > iKVM/HTML5

![{266E874E-BC8C-4DBB-9E87-1257C3273FC7}](https://github.com/user-attachments/assets/0ed8719e-2b9b-48fc-b14e-71aa944996d3)

Set Power Reset, press f11, and boot to the UEFI USB 

Proceed with Ubuntu Installation, select the largest disk
> I've had problems with Ubuntu installing while connected to the internet on VMs, so just to be safe I told it to install without being connected to the internet so it wouldn't try to get more updates and get hung up

![{A4DF8D50-34F3-43A9-B15F-5D45717CD915}](https://github.com/user-attachments/assets/d44046f1-ac45-4859-9320-8044085b6be3)

I set the hostname to super5, and my username is firstname.lastname

![{9BDFECAF-C5AF-46E7-8F37-5C0061FDB442}](https://github.com/user-attachments/assets/79161824-667b-4091-870b-c308de7dac59)

> Turns out chrome remote desktop doesn't like names with special characters in it so I had to make a new user called [firstletter]lastname

I then set up the ip information like so:

![{F67A9828-F8B4-46A2-8A4E-548DC79A898B}](https://github.com/user-attachments/assets/055c87c8-6542-4cb5-b091-1b36542135e8)

And set up Chrome Remote Desktop on my super by following the "set up via SSH" Instructions and tying it to my school google account

> I had some problems with this because it was opening a special session that did not have all of the customization options or the taskbar. I found that if you select "ubuntu" when choosing the session it opens up normally, whereas the default gives you a limited session. I suspect this is ubuntu trying to be smart but I find it annoying. What's the point?

## Installing OpenStack

Install microstack with the following command:

`sudo snap install microstack --devmode --beta`

When the installation is finished, it will display: `microstack (beta) ussuri from Canonical✓ installed`

Then initialize the installation:

`sudo microstack init --auto --control`
 - This will take 15-20 minutes

How it looked during the process:

<img width="973" alt="Screenshot 2024-10-24 at 12 08 26 PM" src="https://github.com/user-attachments/assets/7edcb279-352d-4f08-a21e-f48cfe4a1f4c">

Once that finishes, the web interface for openstack can be accessed at http://10.20.20.1
 - The password for the admin account can be obtained with `sudo snap get microstack config.credentials.keystone-password`

> I changed this password to be the same as the rest of my admin passwords because I'm not copying that stupid string every time I have to log in. I then I had to change the password in openstack with `sudo snap set microstack config.credentials.keystone-password=[type password here]`

If you navigate to the images tab on the right, you can see that there is an image (called cirros). You can open an instance of that image like so:

 - `microstack launch cirros --name test`

The output of that command, once finished, will tell you how to access it once it is up

> When I tried to ssh into my cirros instance it gave me an error saying the connection was refused. Everything else says it works though so I'm gonna worry about that another time.