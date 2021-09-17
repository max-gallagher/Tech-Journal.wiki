**Connecting Server**
 
-Use Server Manager app to configure the server or go to Ethernet adapter options and click on IPv4 properties.

(IP Address:  10.0.5.5
Netmask: 255.255.255.0
Gateway 10.0.5.2
DNS 10.0.5.2)

You can check to make sure you have external connectivity by running a ping command in command line or powershell


**ADDS Role**

1. Open Server Manager.

2. Open Manage menu and select Add Roles and Features.

3.Use default settings other than adding Active Directory Domain Services under Add Features.

**Promotion**

- time to configure our server to be the primary domain controller for our domain

1. Create a new forest that uses the root domain name (in this case max.local)

2. Set a password that will be used to recover the directory if needed.

**DNS**

After reboot DNS server should point back to its self

Open DNS Manager through the Server Manager

1. Find the forward lookup zone in the DNS Manager

2. create a new host (A  or AAAA name) for the entry under max.local


**Hpw to Create Named Domain Users**

In the Active Directory Users and Computers windows go to users and create a new user

From here put in the wanted information for the user

If you want to add this user to a group right click the user and click add to a group (this can be used to make someone an admin account by adding them to the "Domain Admins" group

