**MARKDOWN FILE** (PART 4:Creating a Network Report) 



**NETWORK ASSESSMENT REPORT - Scanned at Thu Jul 2 17:26:36 2026**

&#x20;

**# NETWORK INFORMATION**

\-> Network address: 		192.168.10.0/24

\-> Subnet mask: 		255.255.255.0

\-> Number of hosts discovered:	15 hosts up





**# DEVICES FOUND**

\-> Below is the discovery table generated from the host discovery scan nmap -sn 192.168.100.0/24



&#x09;**S/N	IP ADDRESS(ipv4)	HOSTNAME		STATUS**



&#x09;01	192.168.100.1					Active

&#x09;02	192.168.100.9					Active

&#x09;03	192.168.100.21		DESKTOP-JP9K08M

&#x09;04	192.168.100.22					Active

&#x09;05	192.168.100.40		DESKTOP-O5IJ9SQ		Active

&#x09;06	192.168.100.45		DESKTOP-HMK0RBG

&#x09;07	192.168.100.48					Active

&#x09;08	192.168.100.54					Active

&#x09;09	192.168.100.61					Active

&#x09;10	192.168.100.91					Active

&#x09;11	192.168.100.137					Active	

&#x09;12	192.168.100.147					Active

&#x09;13	192.168.100.153					Active

&#x09;14	192.168.100.169					Active

&#x09;15	192.168.100.193					Active





**# OPEN PORTS FOUND**

\->Results from the Service version scan

&#x09;	     nmap -sV 192.168.100.X



**Target Device IP: 192.168.100.40 (ipv4)**

**-> Hostnames:	     DESKTOP-O5IJ9SQ (PTR)**

\-> The 996 ports scanned but not shown below are in state: (toggle closed \[0] | filtered \[0]). 996 ports replied with: no-response

&#x20;  

&#x09;**IP Address**	**Protocol	State	Service		Reason		Product				Version**

&#x09;21		tcp		open	ftp 		syn-ack	 	 	 

&#x09;135		tcp		open	msrpc 		syn-ack		Microsoft Windows RPC 	 	 

&#x09;139		tcp		open	netbios-ssn 	syn-ack		Microsoft Windows netbios-ssn 	 	 

&#x09;445		tcp		open	microsoft-ds 	syn-ack	

&#x09;

&#x20;

**Target Device IP: 192.168.100.36 (ipv4)**

\-> The 997 ports scanned but not shown below are in state**: closed.** 997 ports replied with: **Reset**

&#x09;**IP Address**	**Protocol	State	Service		Reason		Product				Version**

&#x09;135		tcp		open	msrpc 		syn-ack		Microsoft Windows RPC

&#x09;139		tcp		open	netbios-ssn 	syn-ack		Microsoft Windows netbios-ssn

&#x09;445		tcp		open	microsoft-ds 	syn-ack

&#x09;





**# SECURITY RECOMMENDATIONS**

Based on the network assessment, here are five recommended security actions:



1.Close Unnecessary Open Ports:-> Disable or block ports that are not actively required for business operations (such as unused web or database services) to minimize the attack surface.



2.Implement Strong Authentication:-> Ensure all discovered network devices and services utilize strong, complex passwords and multi-factor authentication (MFA) where supported.



3.Keep Services and Firmware Updated:-> Patch and update all operating systems, software versions, and router firmware regularly to mitigate known vulnerabilities detected during version scanning.



4.Enable and Configure Firewall Protection:->Restrict incoming and outgoing traffic by enforcing strict firewall rules on both the network perimeter router and individual host machines.



5.Monitor and Audit Network Devices:-> Establish continuous or routine network monitoring to quickly identify and alert on any unauthorized or rogue devices connecting to the subnet.

