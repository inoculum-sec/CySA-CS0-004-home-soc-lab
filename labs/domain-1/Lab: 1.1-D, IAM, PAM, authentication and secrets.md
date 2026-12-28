Goal of the lab: build a small company network with central logins, then practice least privilege, admin password control, MFA and storing secrets safely. It's the longest lab so far, with six main steps.

# Step 1: build the domain controller VM (DC-01)

### A. Confirm i have the install listed in my Lab/iso 
```bash
ls ~/lab/iso/*SERVER*
```

### B. Create the VM, on the CachyOS host
```bash
virt-install --name DC-01 --memory 4096 --vcpus 2 --osinfo win2k25 --cdrom ~/lab/iso/*SERVER*.iso --disk size=60,bus=sata --network network=lab-lan,model=e1000e --graphics spice
```
### C. Install Windows
Previous command prompts the install of Windows and it's pretty straight forward here. Installing on the empty 60GB disk using Windows Server 2025 standard Evaluation Desktop Experience Version. 

### D. Set the address, clock and name, on DC-01
```powershell
netsh interface ipv4 set address name="Ethernet" static 10.10.10.5 255.255.255.0 10.10.10.1
netsh interface ipv4 set dnsservers name="Ethernet" static 10.10.10.1 primary
Start-Service w32time
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /update
w32tm /resync
Rename-Computer -NewName DC-01 -Restart
```

### E. Check it after the restart, on DC-01.
```powershell
hostname
ipconfig
w32tm /query /source
Test-NetConnection 10.10.10.10 -Port 1514
```
Everything here from the command in step D is correct. 
<img width="2108" height="1437" alt="image" src="https://github.com/user-attachments/assets/84176e1f-075b-415e-93bf-2033a451cb00" />

# Step 2: create the domain
Now turning the DC-01 into a Domain Controller for a domain called *lab.local*

### A. Take a snapshot first, on the CachyOS host
Taking a snapshot first after shutting down the DC.
```powershell
virsh snapshot-create-as DC-01 configured "Server 2025, static IP, NTP, before AD"
virsh start DC-01
```

### B. Install the AD software, on DC-01 (PowerShell as Administrator)
```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### C. Create the domain, on DC-01
* Forest is the top-level container for one or more domains. You're creating both at once.
* -DomainNetbiosName LAB is the short name, so logins look like LAB\username.
* -InstallDns makes DC-01 a DNS server too. Machines use DNS to find their domain controller.
```powershell
Install-ADDSForest -DomainName lab.local -DomainNetbiosName LAB -InstallDns
```

### D. Check it, on DC-01 (PowerShell as Administrator)
Once it restarts, we login using LAB\Administrator and run the below command.

```powershell
Get-ADDomain | Select-Object DNSRoot, NetBIOSName, PDCEmulator
Get-Service NTDS, KDC, DNS, Netlogon | Select-Object Name, Status
Get-DnsServerForwarder | Select-Object IPAddress
Resolve-DnsName microsoft.com -Type A
w32tm /query /source
```

Here's the full results from this command.
Confirms domain details, Services, forwarder to the FW for any question it can't answer, and the time source is also from the FW.
<img width="2064" height="1455" alt="image" src="https://github.com/user-attachments/assets/6a532fda-c81e-4221-b181-86e73b8ca638" />

# Step 3: join WIN11-01 and monitor DC-01
Here we are looking to add WIN11-01 to the domain and install Wazuh on DC-01.

### A. Point WIN11-01 at the domain's DNS (PowerShell as Administrator)
With this change, WIN11-01 will need DC-01 to be running to performer lookups. 
```powershell
netsh interface ipv4 set dnsservers name="Ethernet" static 10.10.10.5 primary
Resolve-DnsName lab.local
```

### B. Join the domain, on WIN11-01
```powershell
Add-Computer -DomainName lab.local -Credential LAB\Administrator -Restart
```

### C. Log back in and check, on WIN11-01
```powershell
(Get-CimInstance Win32_ComputerSystem).Domain
Test-ComputerSecureChannel
```
This command confirms the trust between WIN11-01 & the DC.
<img width="1384" height="236" alt="image" src="https://github.com/user-attachments/assets/9310b130-6bdb-4289-920a-3bca87e19710" />

### D. Install the Wazuh agent, on DC-01 (PowerShell as Administrator)
```powershell
New-Item -ItemType Directory C:\Tools -Force
Invoke-WebRequest https://packages.wazuh.com/4.x/windows/wazuh-agent-4.14.11-1.msi -OutFile C:\Tools\wazuh-agent.msi
Start-Process msiexec.exe -ArgumentList '/i C:\Tools\wazuh-agent.msi /q WAZUH_MANAGER="10.10.10.10" WAZUH_AGENT_NAME="dc-01"' -Wait
Start-Service WazuhSvc
Get-Service WazuhSvc
Get-ADComputer -Filter * | Select-Object Name, DistinguishedName
```

### E. Check Wazuh
Logging in and reviewing our active agent list confirms this was successful. 
<img width="2573" height="500" alt="image" src="https://github.com/user-attachments/assets/f63d92b1-436d-47e9-ac1a-c2f49df22f36" />

# Step 4: least privilege with separate accounts
