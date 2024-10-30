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