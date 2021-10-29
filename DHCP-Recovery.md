Open AD01 and add the DHCP Role to fs01

Add the DHCP Server Tools feature to AD01 under remote server administration tools

In the server manager click on the dhcp menu and right click FS01, next you will go to the dhcp manager

Once you are in the dhcp manager open the drop down for FS01 and then right click IPv4 and add a New Scope with the range of 10.0.5.150 - 10.0.5.175, a subnet of 255.255.255.0, and the default gateway is 10.0.5.2.

Lastly click activate.

Now the dhcp should be set up properly and you can check by doing ipconfig /all on your workstation (you might need to release and renew the ip)
