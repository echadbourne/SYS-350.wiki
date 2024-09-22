## Prerequisites

Start by installing PivMomi, vscode, and git:
 - `sudo apt update`
 - `sudo apt install python3-pip`
 - `sudo apt install git`


Install as logged in user:
 - `pip3 install wheel`
 - `pip3 install pyvmomi`
 - `pip3 install pyvim`

Visual Studio:
 - `sudo snap install code --classic`

## Set up git

### SSH Connection

> These instructions are taken from the Ubuntu Git Repo Connection wiki entry in my SYS-320 class repo. In that class we did this as a super user, in this one this is done as just the logged in user to ensure visual studio worked as intended

Generate SSH keys: `ssh-keygen -t ed25519 -C "[email"`
 - It will ask for a passphrase, enter and remember this

> Make note of where the keys are going, the path might be different than the root used below

Check is the SSH client is running with `eval "$(ssh-agent) -s)"`

Add your ssh private key to the aah-agent (if you used a different name insert that instead of "id_ed35529"
 - `ssh-add /root/.ssh/id_ed25519` > enter passphrase

> Check that the path is correctly set for the logged in user

`cat /root/.ssh/id_ed25519` and copy the output

Log into github > settings > SSH or GPG key > Add a new one, paste the output from above

Test the connection with `ssh -T git@github.com`

### Git Stuff

Clone the repo with `git clone [repo ssh link]`

Set up email and username with:
 - `git config --global user.email "[email]"`
 - `git config --global user.name "[name]"`

Add, commit, push as needed!

## Coding
> Because all the code is already in this repo, this will just be a reflection section

### VConnect

For this section I needed to figure out how to use a json file, which I had never done before. I started with `import json` to be able to use the information contained in my json file, then opened it and loaded the information to python usable variables:

![{3C25CC16-8635-44E2-8850-0919A876AFD8}](https://github.com/user-attachments/assets/b61433e4-531a-47da-a4ba-832fcc914c10)

Because I was also using `passw = getpass.getpass()` to securely get the password as a variable, I then was able to just use this for the SmartConnect function:
 - `SmartConnect(host=vhost, user=vadmin, pwd=passw, sslContent=s)`

> the `s` variable specifies the SSL protocol, which was earlier defined as `s = ssl.SSLContext(ssl.PROTOCOL_TLSv1_2)`

From there I was able to get all of the applicable information by using `si.[thing]`, which was even used later in other parts of this lab. I actually had done enough foundational work in this document that I ended up importing it to the other as well to be able to use their variables.

**References**

For this section my only references are in class resources (the demonstration video) and help from the professor

### VSession

**References**

https://www.geeksforgeeks.org/display-hostname-ip-address-python/

### VDetail

**References**

https://vthinkbeyondvm.com/pyvmomi-tutorial-how-to-get-all-the-core-vcenter-server-inventory-objects-and-play-around/
https://github.com/vmware/pyvmomi-community-samples/blob/master/samples/getvnicinfo.py

## pfSense VMtools

https://forum.netgate.com/topic/166815/pfsense-unable-to-check-for-update-n-unable-to-retrieve-package-information/11

https://docs.netgate.com/pfsense/en/latest/config/general.html

