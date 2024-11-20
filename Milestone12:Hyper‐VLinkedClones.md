## Prep

I started by making a new vm with the ubuntu iso from the class web server, with the following things:
 - Gen 2
 - 4096 MB (4GB)
 - Network Hyper-V-WAN
 - Ubuntu iso
 - Secure boot off

I installed ubuntu on the vm (which took forever) and then ran the script provided [here](https://github.com/gmcyber/480share/blob/master/hyperv-ubuntu-sealer.sh) which also took forever. I then shut down the vm, and made a snapshot of it. (Called checkpoint, under start)

![image](https://github.com/user-attachments/assets/b2d0e58f-8701-47c4-a558-63c7bddd13cc)

I then located the vhd file for the vm, which I got from copying the file path for the hard drive in the settings of the vm, and set it to read only to protect it and all of its other potential children.

![image](https://github.com/user-attachments/assets/4315fa50-e9f2-4f3c-abf0-c5e332ff7196)

![image](https://github.com/user-attachments/assets/f3a23566-34fc-4ee8-a919-ea43e3a69588)

I then created a new virtual hard disk, and in the disk type chose "disk differencing" for use in a parent-child relationship

![image](https://github.com/user-attachments/assets/d290f0e9-260e-47b4-b8f6-2dd909682b7b)

![image](https://github.com/user-attachments/assets/b4263f02-7348-42e1-b537-e02d1be24196)

Specify the parent vhd as the parent vhd

![image](https://github.com/user-attachments/assets/8e709610-5cbe-4fd7-9968-d01b36f60aad)

I then made another ubuntu vm with the child disk, keeping all the same specs

![image](https://github.com/user-attachments/assets/e81017af-d0d6-40c9-b0ce-286181c26ebf)

I then turned it on, and it was originally 4mb, and is now 100 mb

![image](https://github.com/user-attachments/assets/061fdfa3-c45c-40c3-9837-0fe22c56a4dc)
