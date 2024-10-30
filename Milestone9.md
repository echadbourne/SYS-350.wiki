Replace `openstack` with `microstack.openstack`

Run through the openstack ubuntu tutorials: https://ubuntu.com/openstack/tutorials

# Tutorial 3: Services

List all active openstack services with `sudo microstack.openstack catalog list`

List all active users with `sudo microstack.openstack user list`

List all images on the server with `sudo microstack.openstack image list`

List all the virtual networks on the server with `sudo microstack.openstack network list`

List the hypervisors with `sudo microstack.openstack hypervisor list`

# Tutorial 4: Dashboard

This tutorial just goes over how to navigate the dashboard. I want to be able to reference it later, but I don't feel like taking notes on everything at this moment

https://ubuntu.com/tutorials/navigate-through-the-openstack-dashboard-menu#1-overview

You can create a new user with `sudo microstack.openstack create user --project [project name - I used admin] --password [new user password] [new user username]`

I don't have a screenshot of my output since it would show my password but this is how it should look

![{177F3EDD-EA0D-4A33-83F6-FACDFE0CA72D}](https://github.com/user-attachments/assets/c8777db2-acac-41d1-86d3-c374652ca005)


# Tutorial 5: Templates

Download the image from this page: https://ubuntu.com/tutorials/manage-instance-templates-including-images-and-flavors#2-manage-images

Upload it to the openstack server with:

 - `openstack image create --disk-format qcow2 --min-disk 8 --min-ram 512 --file ~/Downloads/focal-server-cloudimg-amd64-disk-kvm.img --private ubuntu-focal`

This allows for 8gb minimum disk size and 512gb minimum RAM

Then list the images

![{75002D17-A478-4FD9-9245-70C5ACEF8E34}](https://github.com/user-attachments/assets/680b2cc4-9f67-4593-a7a2-d5f121c63435)

You can do the same thing with the web ui

Go to project > compute > images, and create a new image

![{E9F9DCBF-A045-4ADC-8D1D-57FCE69B759A}](https://github.com/user-attachments/assets/98e985a9-a987-47e1-ad9e-9f6989bd02e7)

![{7ADBE661-794E-4F2C-8B6C-5880D3BCC890}](https://github.com/user-attachments/assets/a4ebaae8-d451-4490-bc1f-b48293e9ed91)

You can also create new flavors with open stack, you can run this command to make a new flavor with 1GB ram, 10 gb disk space, and 1 cpu
 - `microstack.openstack flavor create --ram 1024 --disk 10 --vcpus 1 myflavor`

![{B6AF7E08-3BCA-47FC-B127-1899126DDCA3}](https://github.com/user-attachments/assets/9bd4595b-c06c-4e56-95d6-2b4420424cce)

List all the flavors with `microstack.openstack flavor list`

![{122BF201-518F-466A-A8C8-AA337E048B2C}](https://github.com/user-attachments/assets/3bbff7c8-e054-491f-a90c-c6d01114fe23)

Through the web ui you can manage images by going to admin > compute > flavors