Network Ports Lab
**Filled-in table from Exercise 1**

<pre>
 Connection-specific DNS Suffix  . : champlain.edu
Description . . . . . . . . . . . : Intel(R) Ethernet Connection (10) I219-V
**Physical Address. . . . . . . . . : 54-05-DB-31-AB-72
DHCP Enabled. . . . . . . . . . . : Yes
Autoconfiguration Enabled . . . . : Yes
Link-local IPv6 Address . . . . . : fe80::855a:63c3:2cc5:92bb%6(Preferred)
**IPv4 Address. . . . . . . . . . . : 184.171.154.26(Preferred)
** Subnet Mask . . . . . . . . . . . : 255.255.255.0
Lease Obtained. . . . . . . . . . : Sunday, November 8, 2020 5:08:40 PM
Lease Expires . . . . . . . . . . : Sunday, November 8, 2020 9:08:27 PM
**Default Gateway . . . . . . . . . : 184.171.154.250
DHCP Server . . . . . . . . . . . : 216.93.150.162
DHCPv6 IAID . . . . . . . . . . . : 106169819
DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-27-28-97-55-54-05-DB-31-AB-72
DNS Servers . . . . . . . . . . . : 216.93.145.253
                                       216.93.145.247
NetBIOS over Tcpip. . . . . . . . : Enabled
</pre>


**Scope questions from Exercise 1**

If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

<pre>192.168.1.33 - 192.168.1.62</pre>

If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

<pre>192.168.4.1 - 192.168.4.254</pre>




**Ping Scan questions**

What is the nmap command displayed in the Command window?

<pre>-nmap -sn 184.171.0.1-254</pre>

Look at the Nmap Options Summary Page. What does the option –sn specify?

<pre>-sn specifies a ping scan</pre>

**Ping Scan synopsis**
<pre>
1) the number of hosts scanned:
 65024

2) the number that are up:
 7350

3) how long the scan took:
 5193.94 seconds
</pre>
**Quick Scan questions**

What is the nmap command displayed in the Command window?

<pre>nmap -T4 -F 184.171.0-255.1-254</pre>

Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?

<pre>-F means fast mode and -T4 means it is using an aggressive timing template</pre> 

Explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?

<pre>The difference in results was there were 6 less hosts that were up and it took about 2000 more seconds which is a bit more than 30 minutes.</pre>


**Quick Scan synopsis**
<pre>
1) the number of hosts scanned:
 65024

2) the number that are up:
 7344

3) how long the scan took:
 7207.85 seconds
</pre>

**Regular Scan question**

What is the nmap command displayed in the Command window? 
<pre>nmap 184.171.0-255.1-254</pre>


**Regular Scan synopsis**
<pre>
1) the number of hosts scanned
65024
2) the number that are up
7350
3) how long the scan took
13201
</pre>

**Intense Scan Table**

<pre>
Command: nmap -T4 -A -v 184.171.0.1-254

-A option: Enable OS detection, version detection, script scanning, and traceroute

-v option: Increase verbosity level
</pre>

**Quick Scan Plus Table**

<pre>
Command: nmap -sV -T4 -O -F --version-light 184.171.0.1-254

-sV option: Probe open ports to determine service/version info

-O option: Enable OS detection

--version-light: Limit to most likely probes (intensity 2)
</pre>

