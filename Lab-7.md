Server Core / Remote Administrator


First Step is to set up the requirements for FS01, these requirements are hostname, domain, IP, gateway, DNS, and to join the server to your AD Domain.

On boot you will be asked to login, the username and password should be the local administrator for the server.

next you will be given the opportunity to set up the requirements mentioned above by running the config command and continuing from there.

the final part of this step is to connect to the AD domain by logging in with you -adm account when prompted.




**RSAT**

Go to the roles and features section of your AD server and add the Remote Server Administration Tools (RSAT) feature.

Add FS01 to All servers



Create a new global security group titled Sales-Users in the groups OU of SYS-255

Add the Alice user to the group

Use RSAT to add to FS01 and greater a Sales User Share.

First add the file server resource manager role to FS01

next go back to FS01 and run the command netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes

**Creating a new Share**

Go to the server manager and create a new share and choose the fs01 server when asked.

name the share whatever you want but in this example we name it Sales. (make sure to take not of the paths to the share)

Make sure you give full control permissions to the Sales-Users group and remove permissions that give everyone access to the share.




https://activedirectorypro.com/map-network-drives-with-group-policy/   (Remember to put Group Policy in Users but Target to Security Group)
