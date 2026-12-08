Doing a review of the FW here to ensure least privilege is in place. First looking into OPNsense to download a copy of the configuration 
This is listed under System -> Configuration -> Backups -> Download configuration as a XML file.

Now performing a Nmap scan from Kali to record the current state before i make any changes.
```nmap
nmap -Pn -p 22,443,1514,1515,55000 -oN lab0-before.txt 10.10.10.10 10.10.10.20 10.10.10.1 10.10.99.1
```
* Using -Pn to skip the ping check to avoid the package being dropped by the host to look like it's in a "down" state.
* Ports 22 for SSH, 443 for Web GUI, 1514/1515 for Wazuh agent & 55000 for Wazuh API
* ```nmap-oN``` used to save the output to a file to compare before & after.

Now a quick check to ping my home router from kali which confirms it responds so there should be a LAN leak to correct.
<img width="899" height="203" alt="image" src="https://github.com/user-attachments/assets/b49df7a3-9499-4b15-9078-12c3e9143722" />

Moving on to check the current FW rules for ATK
<img width="2024" height="571" alt="image" src="https://github.com/user-attachments/assets/cab99ba1-0e14-4f2e-859d-4e6a3bbf3ab8" />
Rule 2 shows ATK -> * for destination which should be the cause for the LAN being reachable. 

Settings a reserved IP for Win11-01.
Checking VM's network cards to get the MAC from my host.
```bash
virsh domiflist WIN11-01
```
Now back to the FW and looking into services -> Dnsmasq DNS & DHCP -> Host.
Adding a host for win11-01, domain lab.local, and IP 10.10.10.60, then adding the MAC from the last step for the hardware address. 
performing a release & renew was not generating me IP i added. Reviewing the dashboard & services we can see a option to restart the service.
<img width="848" height="437" alt="image" src="https://github.com/user-attachments/assets/699940dd-2ca3-4c73-ae46-94c17aebcbbe" />
Did this and now the renew generated the IP we entered on WIN11. 
<img width="1586" height="1064" alt="image" src="https://github.com/user-attachments/assets/bf7acedb-1d87-48fa-8394-869d7f44b6a1" />


### Firewall Aliases
This is where i can create a named list for firewall rules.
Creating one labed RFC1918 for all private IP ranges
<img width="1583" height="821" alt="image" src="https://github.com/user-attachments/assets/a77302a5-f31b-472e-88b0-e23a02c59521" />

Now a second list for machines Kali can attack settings it to the ubu machine & WIN11 IP's
<img width="1588" height="821" alt="image" src="https://github.com/user-attachments/assets/1b028ebe-f24f-4a9d-8ce4-694d2088d68f" />

Another rule for Kali allowed services
This allows DNS, DHCP, & NTP.
<img width="1588" height="821" alt="image" src="https://github.com/user-attachments/assets/1c12b402-3825-4577-b309-356c4dc7c8db" />

Now to the interface FW rules. Making multiple adjustments here to tighten traffic.
<img width="2177" height="614" alt="image" src="https://github.com/user-attachments/assets/ed2a5fe2-e47e-4889-83a7-99eab57f9f0c" />

Once saved on the kali machine we run a test Nmap scan
```nmap
nmap -Pn -p 22,443,1514,1515,55000 -oN lab0-after.txt 10.10.10.10 10.10.10.20 10.10.10.1 10.10.99.1 10.10.30.1
```

That works, now a few more tests to confirm nothing is broke.
```nmap
nmap -Pn -p 22,80 10.10.10.50
```
* results are open to hit Ubuntu machine

```nmap
nmap -Pn -p 3389 10.10.10.60
```
* Not filtered, but results show it is. This is due to the firwall on WIN11 dropping it which i'll address. Confimred it's passing through FW logs.

```nmap
ping -c 3 <home router>
```
No replies so home network leak is resolved.

```nmap
dig +short example.com
```
IP results return so DNS is functioning

```nmap
ping -c 3 1.1.1.1
```
*confirms internet works
follow up with sudo apt update confirms.

Lastely making a snapshot since everything is working.
```bash
virsh snapshot-delete FW-01 clean-baseline
virsh snapshot-create-as FW-01 clean-baseline "Lab 0: ATK rules tightened"
```
