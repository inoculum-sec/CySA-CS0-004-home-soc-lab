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
Rename-Computer -NewName DC-01 -Restartamongest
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
Since joining WIN11-01 to the domain, we'll need to redo some of the hardening we made in a previous lab. 

### A. Set the domain password rules, on DC-01
This covers the same hardening I previously placed, but now over a domain level. 
```powershell
Set-ADDefaultDomainPasswordPolicy -Identity lab.local -MinPasswordLength 14 -LockoutThreshold 5 -LockoutDuration 00:15:00 -LockoutObservationWindow 00:15:00
Get-ADDefaultDomainPasswordPolicy
```
Details confirmed once completed.
<img width="1535" height="635" alt="image" src="https://github.com/user-attachments/assets/655694cb-fed2-4901-89f4-b69f2fe8b67e" />


### B. Create folders for accounts and machines, on DC-01
```powershell
New-ADOrganizationalUnit -Name Corp -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name People -Path "OU=Corp,DC=lab,DC=local"
New-ADOrganizationalUnit -Name Admins -Path "OU=Corp,DC=lab,DC=local"
New-ADOrganizationalUnit -Name Workstations -Path "OU=Corp,DC=lab,DC=local"
Get-ADComputer WIN11-01 | Move-ADObject -TargetPath "OU=Workstations,OU=Corp,DC=lab,DC=local"
```

### C. Create the accounts and the admin group, on DC-01
```powershell
New-ADUser -Name aaron -SamAccountName aaron -UserPrincipalName aaron@lab.local -Path "OU=People,OU=Corp,DC=lab,DC=local" -AccountPassword (Read-Host "Password for aaron" -AsSecureString) -Enabled $true
New-ADUser -Name adm-aaron -SamAccountName adm-aaron -UserPrincipalName adm-aaron@lab.local -Path "OU=Admins,OU=Corp,DC=lab,DC=local" -AccountPassword (Read-Host "Password for adm-aaron" -AsSecureString) -Enabled $true
New-ADGroup -Name Workstation-Admins -GroupScope Global -Path "OU=Admins,OU=Corp,DC=lab,DC=local"
Add-ADGroupMember Workstation-Admins adm-aaron
```

### D. Make that group an admin on workstations only, on DC-01
A Group Policy Object (GPO) is a set of rules the DC pushes to machines. In the window that opens:
```powershell
New-GPO -Name "Workstation Admins" | New-GPLink -Target "OU=Workstations,OU=Corp,DC=lab,DC=local"
gpmc.msc
```
Here we are making a Group Policy Object (GPO) where we can push out a set of rules to the machines on the network. 
* Expand Forest → Domains → lab.local → Corp → Workstations, right-click Workstation Admins and choose Edit.
* Go to Computer Configuration → Preferences → Control Panel Settings → Local Users and Groups.
* Right-click it and choose New → Local Group.
* Action: Update. Group name: pick Administrators (built-in) from the list.
* Under Members, click Add, enter LAB\Workstation-Admins, then OK twice.

### E. Apply and test, on WIN11-01
```powershell
gpupdate /force
net localgroup Administrators
net accounts
```
When i tried to login my account kept failing. I had to recheck the DC and the changes around the hardening locked my account because it didn't meet the requirements. Updated my password on the DC, enabled and i was able to login. 
Once i ran the test it returned these details.
<img width="1330" height="959" alt="image" src="https://github.com/user-attachments/assets/2a1cee13-736e-4317-af06-90174c04abb1" />



# Step 5: protect the admin accounts
Now working on settings up automatically change the local admin password, along with additional protection measures to *adm-aaron* 
Next I'll setup *LAPS* to give each PC its own random password to store in AD instead of giving a local admin password on every PC.

### A. Prepare AD, on DC-01.
```powershell
Update-LapsADSchema -Confirm:$false
Set-LapsADComputerSelfPermission -Identity "OU=Workstations,OU=Corp,DC=lab,DC=local"
```

### B. Turn on LAPS, on DC-01
* Open Server Manager → Tools → Group Policy Management.
* Expand Forest → Domains → lab.local → Corp. Right-click Workstations and choose Create a GPO in this domain, and Link it here. Name it LAPS.
* Right-click the new LAPS policy and choose Edit.
* Go to Computer Configuration → Policies → Administrative Templates → System → LAPS.
* Open Configure password backup directory, choose Enabled, set it to Active Directory and save.

### C. Restart WIN11-01 from its Start menu. It picks up the new policy as it starts which could take a few moments.

Once that's completed, I'm switching back to look at DC-01
### D. See the password, on DC-01
* Open Server Manager → Tools → Active Directory Users and Computers.
* Go to lab.local → Corp → Workstations, and double-click WIN11-01.
* Open the LAPS tab and click Show password.
* I can see the password here, and it's expiration date where i cna also choose to cause it to expire now where it will automatically generate a new one if i restart W11-01 again.
<img width="1112" height="931" alt="image" src="https://github.com/user-attachments/assets/66d159ef-ab0f-4812-9738-ff176bf03866" />

### E. Protect adm-aaron account on DC-01
Under the same window for Active Directory user's and groups we'll user to the users folder, select *Protected Users* and under members I added the *adm-aaron* account. 
That built in group blocks NTLM used in credential theft like pass-the-hash attacks. Additionally, it changes the 

### F. See the shorter ticket, on WIN11-01
Restarted WIN11 again, and opened up Powershell as admin using LAB\adm-aaron
```powershell
klist tgt
```
<img width="1612" height="431" alt="image" src="https://github.com/user-attachments/assets/a8774535-9767-4ad1-88e7-82e0d46ee934" />
Here it confirms Protected users is working. Tickets as expiring after 4 hours instead of 10. It also displays a strong encryption method using AES-256. 


# Step 6: see authentication and authorization in the logs

### A. Turn on the right logging, on DC-01
On the DC,
* Open Server Manager → Tools → Group Policy Management.
* Right-click Domain Controllers and choose Create a GPO in this domain, and Link it here. Name it DC Auditing, then right-click it and choose Edit.
* Go to Computer Configuration → Policies → Windows Settings → Security Settings → Advanced Audit Policy Configuration → Audit Policies.
* Turn on Success and Failure for these three:
* Account Logon → Audit Kerberos Authentication Service
* Account Logon → Audit Kerberos Service Ticket Operations
* Object Access → Audit File Share
* Restart DC-01 so it applies, and wait for it to come back.
  And here is where these are now enabled.
  <img width="1059" height="71" alt="image" src="https://github.com/user-attachments/assets/978e146c-3cca-496c-854d-4abbf1f1b456" />
  <img width="1064" height="120" alt="image" src="https://github.com/user-attachments/assets/15ab4083-0547-4dd8-b21e-3aea2af2f306" />

### B. Create the events, on WIN11-01
Now Logging into WIN11-01 with the intention of creating some logs that will show in DC-01
Intentionally failing my login for LAB\aaron, then successfully signing in. From there going into file explorer looking up share file *\\DC-01\SYSVOL* which works.
Then trying *\\DC-01\SYSVOL\C$* which is refused due to it being a hidden admin folder. Then switching back over to DC-01 to review the event logs for this activity
Event	Meaning	Look for
* 4771	Wrong password	Failure code 0x18
* 4768	Login accepted, main ticket (TGT) issued	Account aaron
* 4769	Ticket issued for one service	Service name DC-01$
* 5140	A file share was opened or refused	Success for SYSVOL, Audit Failure for C$
  
Confirms the logs are being picked up and our activity is being audited.
<img width="1601" height="769" alt="image" src="https://github.com/user-attachments/assets/c8dc0256-990f-4f48-a282-4e56064febeb" />

### D. Find the sign-ins in Wazuh
Accessing the dashboard and reviewing Events I am going to filter on what i'm looking for.
```bash
agent.name:"win11-01" and data.win.system.eventID:(4624 or 4625) and data.win.eventdata.targetUserName:aaron
```

Once I narrow the search and get the filter right we can see the data that was picked up.
<img width="3027" height="540" alt="image" src="https://github.com/user-attachments/assets/6d90a45d-9dee-4edd-9e75-cb1d5587e3ac" />


# Step 7: require MFA for SSH
Now I'm going to update UBU-SRV-01 for sign in to require SSH key & a code from my phone using MFA.

### A. Create a key, on WIN11-01.
Opening up powershell, and running the below command to generate a SSH key.
```powershell
ssh-keygen -t ed25519
```
