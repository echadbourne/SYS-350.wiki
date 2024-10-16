## Two new networks

Create two new switches and two new port groups for the new networks - DMZ and MGMT

![{C33AA8E6-702E-4526-BE5C-5710FF1CFFD2}](https://github.com/user-attachments/assets/cccf356b-dbce-45ab-ad4e-d61d1e4d282d)

![{ED2F8760-7D6A-4AE3-8039-151E86040D1E}](https://github.com/user-attachments/assets/b34b48b9-ca32-48d7-bce0-7772c83b6ca3)

I also had to add two new network adapters to my firewall

![{14379C0C-63F9-4054-858C-AB08043CB8C0}](https://github.com/user-attachments/assets/8838cf1e-d188-4f5c-a048-f3b6aa74aecd)

MGMT Network
 - 10.0.18.0/24

| Host | IP Address |
| --- | --- |
| fw1 | 10.0.18.1 |
| Monitor01 | 10.0.18.10 |
| Backup01 | 10.0.18.20 |

DMZ Network
 - 10.0.19.0/24

| Host | IP Address |
| --- | --- |
| fw1 | 10.0.19.1 |
| Web01 | 10.0.19.10 |
| Web02 | 10.0.19.20 |