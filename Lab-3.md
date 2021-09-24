

-Linux VM is titled dhcp01 in the sphere environment

-Like all VMs configure them to use LAN

-This link shows great instructions on how to set the hostname and IP address for your VM
 
https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration


-Next add a privileged user, this shown in this video https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view?usp=sharing

-Make sure you can login as your new user and then ping google, there should be a DNS issue preventing this

**DNS**

-Go into your server and A records for dhcp to your DNS configuration settings

-You should now be able to ping google properly


**Remote Access**

-You can remote access your Linux VM from your server by running the ssh command in powershell

EX) ssh max@dhcp01-max


-You can use the man heir command to get descriptions of first-level directories

-You do not currently have access to root commands so you need to gain that, a temporary work around is use the sudo command for a single command.

-You can become root for an extended time by using sudo -i which will make you root for the rest of your session.


**History** 

-The history | head -n x command shows you your most recent commands in the history vile (replace x with how many spots back yo uwant to check)

- view .back_history, this shows you your hidden history as well
