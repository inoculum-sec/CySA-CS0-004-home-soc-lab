This lab contains 5 parts:

* CIS hardening score
* Linux critical files
* Windows critical files and autoruns
* "Known good" process baselines
* File integrity monitoring

Step 1: hardening score with Wazuh SCA (UBU-SRV-01)
In Wazuh, we are checking under endpoint security -> Configuration assessment, and selecting UBU-SRV-01
At first there were no SCA results at all for UBU-SRV-01, just "You don't have SCA scans in this agent." Wazuh 4.14 doesn't ship a CIS policy for Ubuntu 26.04. The newest 4.x policy is for 24.04, and it has a requirements rule (`/etc/os-release` must contain `Ubuntu 24.04`), so it won't run on 26.04. A 26.04 policy only exists on the Wazuh 5.0 branch, in a newer format a 4.14 agent can't read. Security tooling lags behind new OS releases, so compliance scanning can quietly go dark.

Workaround: run the 24.04 policy with its version check changed to 26.04. Results are approximate since some things changed between versions.

Checking the cause on UBU-SRV-01:
```bash
sudo /var/ossec/bin/wazuh-control info | grep VERSION
sudo ls /var/ossec/ruleset/sca/
sudo grep -i sca /var/ossec/logs/ossec.log | tail -5
```
* Agent version (needed for the download), the policies the installer gave this agent (none for Ubuntu), and what SCA logged at startup.

Installing the policy and changing the version check:
```bash
sudo mkdir -p /var/ossec/etc/custom-sca
sudo curl -fsSL -o /var/ossec/etc/custom-sca/cis_ubuntu24-04_on26.yml https://raw.githubusercontent.com/wazuh/wazuh/v4.14.1/ruleset/sca/ubuntu/cis_ubuntu24-04.yml
sudo sed -i 's/r:Ubuntu 24.04/r:Ubuntu 26.04/' /var/ossec/etc/custom-sca/cis_ubuntu24-04_on26.yml
sudo grep -n 'r:Ubuntu' /var/ossec/etc/custom-sca/cis_ubuntu24-04_on26.yml
```
Pointing the agent at it, then restarting:
```bashLecture thumbnail
0:02 / 7:51

sudo sed -i '0,/<sca>/s##<sca>\n    <policies>\n      <policy>etc/custom-sca/cis_ubuntu24-04_on26.yml</policy>\n    </policies>#' /var/ossec/etc/ossec.conf
sudo grep -n -A8 '<sca>' /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-agent
sleep 60; sudo grep -i sca /var/ossec/logs/ossec.log | tail -5
```
* Adds a `<policies>` block under `<sca>` (path is relative to `/var/ossec`). The log should show "Starting evaluation of policy" then "Evaluation finished".

Here we can see the CIS bench mark score. This identifies misconfiguration and vulnerabilities on our endpoints to get a view of our attack surface. Currently we're sitting at a 49%.
<img width="3034" height="839" alt="image" src="https://github.com/user-attachments/assets/27b1ae98-1318-4c65-93bc-89279a03aa54" />

Checking into the details we can see 5 fixes we can make to slightly improve this score.
* 35655 MaxAuthTries ≤ 4
* 35652 LoginGraceTime 1–60
* 35646 ClientAliveInterval / CountMax > 0
* 35659 PermitRootLogin no
* 35694 Password expiry ≤ 365 days

How each one is checked (from the policy file):

| Check | What it tests | Catch |
|---|---|---|
| 35655 MaxAuthTries ≤ 4 | `sshd -T` (sshd's effective config) | none |
| 35652 LoginGraceTime 1–60 | `sshd -T`, and the main file doesn't say > 60 | none |
| 35646 ClientAliveInterval / CountMax > 0 | `sshd -T` | default interval is 0, so it fails |
| 35659 PermitRootLogin no | `sshd -T` **and** the text of `/etc/ssh/sshd_config` | setting it only in a drop-in still fails |
| 35694 Password expiry ≤ 365 days | `/etc/login.defs` **and** every user in `/etc/shadow` | `login.defs` only covers new users, so existing accounts fail until `chage` |

Scanners test specific files, not always what's actually in effect, and a policy default isn't the same as the state of existing accounts.

Kept my current SSH session open the whole time in case a change broke sshd.

Now we can use this command to harden these settings.
```bash
printf 'MaxAuthTries 4\nLoginGraceTime 60\nClientAliveInterval 15\nClientAliveCountMax 3\n' | sudo tee /etc/ssh/sshd_config.d/60-cis.conf
sudo sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl restart ssh
sudo sshd -T | grep -E 'maxauthtries|logingracetime|clientalive|permitrootlogin'
```
This makes multiple changes
* sets MaxAuthTries = 4
* LoginGraceTime set to 60 seconds instead of 120 to give a shorter window to login once connected
* ClientAliveInterval sets to 15 so the server checks to see if the client is still there. After 3 missed replies the session is dropped
* PermitRootLogin set to No so noone can SSH in as root.
* PASS_MAX_DAYS 365+ changed the passwords so they expire after a year.

Password expiry:
```bash
sudo sed -i 's/^PASS_MAX_DAYS.*/PASS_MAX_DAYS\t365/' /etc/login.defs
sudo chage --maxdays 365 aaron
sudo chage -l aaron
```
* `login.defs` sets the default for new accounts, `chage` applies it to my existing account.

What the commands did:
* `printf … | sudo tee` wrote the four settings into a drop-in file. Ubuntu reads `sshd_config.d/*.conf` before the main file, and for sshd the first value read wins.
* `sed` set `PermitRootLogin no` in the main file, since that check reads the file directly.
* `sshd -t && restart` only restarts sshd if the config is valid. `sshd -T` shows the settings actually in effect.
* Opened a second SSH session from WIN11-01 to prove I could still log in before closing the first.
* Restarted the agent (`sudo systemctl restart wazuh-agent`) so SCA rescans.

Why they matter:
* **MaxAuthTries 4:** slows brute force (T1110), since the attacker has to reconnect, and each reconnect lands in `auth.log`.
* **LoginGraceTime 60:** less time for half-open logins that tie up sshd's connection slots.
* **ClientAlive 15 × 3:** dead connections (sleeping laptop, dropped network) get cleaned up after ~45 seconds instead of staying open. It doesn't kick an idle user whose client is still running, because the client answers automatically.
* **PermitRootLogin no:** `root` is a username every attacker knows. Logging in as myself and using `sudo` means `auth.log` records who became root.
* **Password expiry:** limits how long a stolen password stays usable. NIST SP 800-63B now advises against forced periodic changes unless there's a sign of compromise, but CIS still checks for it. Compliance and current best practice don't always agree.

Rechecking after this shows our score went up slightly to 51%. 
<img width="3034" height="839" alt="image" src="https://github.com/user-attachments/assets/ac34effc-714e-4850-b95b-196285ae6e8f" />

Exactly 5 checks flipped (130 → 135 passed, 132 → 127 failed). The score is passed ÷ (passed + failed), not-applicable excluded: 135 ÷ 262 = 51.5%. Hardening is a long list of small wins.

Step 1 (continued): hardening score on WIN11-01
Same place in Wazuh, selecting WIN11-01. This one runs the CIS Microsoft Windows 11  on GitHub.Enterprise Benchmark v3.0.0 (482 checks): 126 passed, 347 failed, 9 not applicable, **26%**. Lower than Ubuntu because the Windows policy is longer and stricter, and Windows ships for convenience.

WIN11-01 CIS score before (26%)

5 changes targeting 7 checks, admin PowerShell on WIN11-01:

Account lockout (26005, 26006, 26007):
```powershell
net accounts /lockoutthreshold:5
net accounts /lockoutduration:15 /lockoutwindow:15
```
* Lock after 5 bad passwords for 15 minutes, reset the counter after 15 minutes. Stops password guessing (T1110). Threshold has to be set first.
* Applies to aaron.adm too, so 5 typos = locked out for 15 minutes. A brute-force from Kali in a later lab should now produce Event 4740 (account locked out).

Minimum password length 14 (26003):
```powershell
net accounts /minpwlen:14
```
* Only applies the next time a password is changed.

Turn off LLMNR (26193):
```powershell
reg add "HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient" /v EnableMulticast /t REG_DWORD /d 0 /f
```
* When DNS fails, Windows asks the whole subnet for the name. An attacker running Responder answers and gets the NTLM hash (T1557.001).

Disable the SMBv1 server (26173):
```powershell
reg add "HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters" /v SMB1 /t REG_DWORD /d 0 /f
```
* SMBv1 is what EternalBlue (WannaCry, NotPetya) exploited.

Screen lock after 15 minutes idle (26025):
```powershell
reg add "HKLM\Software\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs /t REG_DWORD /d 900 /f
```

Then `net accounts` to verify and `Restart-Service WazuhSvc` to rescan.


WIN11-01 CIS score after (27%)

Troubleshooting: going through the targeted checks in the dashboard, 26007 (Reset account lockout counter) was still failing. The most likely cause is the order Windows applied the two values. The reset window can't be longer than the lockout duration, and the Windows 11 default duration is 10 minutes, so a 15 minute window gets rejected if it's applied before the duration changes.

Setting the window again on its own, now that the duration is already 15:
```powershell
net accounts | Select-String "lockout"
net accounts /lockoutwindow:15
net accounts | Select-String "lockout"
Restart-Service WazuhSvc
```
* The "lockout observation window" is what CIS calls "Reset account lockout counter after". It's how long the bad password count lasts before starting over.

After the rescan 26007 shows Passed. Final result for WIN11-01: 131 passed / 342 failed, **27%** (up from 126 / 347).

### Step 2: Linux critical files (UBU-SRV-01)
To keep access or get root, attackers change a small, predictable set of files. Knowing the normal owner, permissions and contents makes a change easy to spot.

Permissions on the core files:
```bash
ls -l /etc/passwd /etc/shadow /etc/group /etc/sudoers /etc/hosts /etc/ssh/sshd_config
```

| File | Normal | Why it matters |
|---|---|---|
| `/etc/passwd` | 644 root:root | Usernames, UIDs and shells. Readable by everyone, no passwords in it |
| `/etc/shadow` | 640 root:shadow | Password hashes. If others can read it, they can be cracked offline |
| `/etc/group` | 644 root:root | Group membership, including who is in `sudo` |
| `/etc/sudoers` | 440 root:root | Who can run what as root. Edited with `visudo`, which checks the syntax |
| `/etc/hosts` | 644 root:root | Overrides DNS |
| `/etc/ssh/sshd_config` | 644 root:root (CIS wants 600) | SSH access settings |

Looking for what an attacker would have changed:
```bash
awk -F: '$3 == 0 {print $1}' /etc/passwd
getent group sudo
sudo grep -rn NOPASSWD /etc/sudoers /etc/sudoers.d/
grep -v '^#' /etc/hosts | grep -v '^$'
```
* `awk` lists every account with UID 0 (root powers). Only `root` should show. A second one is a classic backdoor.
* `getent group sudo` shows who can use sudo.
* `NOPASSWD` rules allow sudo without a password, a common privilege escalation plant.
* A line in `/etc/hosts` pointing a real domain at another IP quietly redirects that traffic.

Persistence locations:
```bash
ls -la ~/.ssh/ /etc/cron.d/ /etc/cron.daily/
sudo ls -la /var/spool/cron/crontabs/
ls -lt /etc/systemd/system/ | head -15
tail -5 ~/.bashrc
```
* `~/.ssh/authorized_keys`: every key here can log in as me without a password (T1098.004).
* Cron directories: scheduled jobs (T1053.003).
* `/etc/systemd/system/`: custom services that can start at boot as root (T1543.002). `-t` puts the newest first.
* `~/.bashrc`: runs every time I open a shell (T1546.004).

Everything looked normal, so this is my known good baseline for UBU-SRV-01.


### Step 3: Windows critical files and autoruns (WIN11-01)
Same idea on Windows. Malware has to survive a reboot, so it registers itself somewhere Windows starts things automatically.

Critical files, admin PowerShell:
```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
Copy-Item C:\Windows\System32\config\SAM C:\Users\Public\
Get-LocalGroupMember Administrators
```
* `hosts` overrides DNS, same as Linux. Every line should start with `#`.
* `SAM` holds the local password hashes, like `/etc/shadow`. The copy failed with "The process cannot access the file because it is being used by another process", which is expected. Windows keeps it locked while running, even from an admin.
* Attackers with admin get around the lock by exporting it from the registry or reading a shadow copy (T1003.002). The things to hunt for are `reg save HKLM\SAM` or unexpected `vssadmin` use.
* `Get-LocalGroupMember` lists who has admin rights.

SAM copy blocked was blocked as expected since the system is using it. 

Persistence locations:
```powershell
Get-ItemProperty HKLM:\Software\Microsoft\Windows\CurrentVersion\Run
Get-ItemProperty HKCU:\Software\Microsoft\Windows\CurrentVersion\Run
Get-ChildItem "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup", "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\Startup" -Force
Get-ScheduledTask | Where-Object TaskPath -notlike '\Microsoft\*' | Select-Object TaskName, TaskPath, State
Get-CimInstance Win32_Service | Where-Object PathName -notlike '*\Windows\*' | Select-Object Name, StartMode, PathName
```
* Run keys start programs at logon (T1547.001). `HKLM` is every user, `HKCU` is only the current one.
* Startup folders do the same with files. Normally just `desktop.ini`.
* Scheduled tasks are the Windows version of cron (T1053.005). The filter hides Microsoft's own folder, but attackers can hide tasks in there too.
* Services run in the background, often as SYSTEM (T1543.003). This lists the ones installed outside `C:\Windows`.

 
Autoruns baseline. Autoruns is a free Sysinternals tool that checks all of these places and more at once:

```powershell
New-Item -ItemType Directory C:\Tools -Force
Invoke-WebRequest https://download.sysinternals.com/files/Autoruns.zip -OutFile C:\Tools\Autoruns.zip
Expand-Archive C:\Tools\Autoruns.zip C:\Tools\Autoruns -Force
C:\Tools\Autoruns\Autoruns64.exe
```
This provides many details on all software setup to autorun. This can give us quick insight on any potentally malicious programs.
![image](https://raw.githubusercontent.com/inoculum-sec/CySA-CS0-004-home-soc-lab/454bc0b742a8fa4b971b7685aaefba7815009dae/labs/domain-1/image.png)


### Step 4: Process baselines
Malicious programs often copies the name of a real process, so we can create baselines to compare against future ones for anything that looks abnormal.

WIN11-01
```powershell
$p = Get-CimInstance Win32_Process
$p | Select-Object Name, ProcessId, ParentProcessId, ExecutablePath, CommandLine | Export-Csv C:\Tools\proc-baseline.csv -NoTypeInformation
$p | Where-Object Name -in 'wininit.exe','services.exe','lsass.exe','svchost.exe','winlogon.exe','explorer.exe' | Select-Object Name, @{n='Parent';e={($p | Where-Object ProcessId -eq $_.ParentProcessId).Name}} | Group-Object Name, Parent | Select-Object Count, Name
```
This captures every running process, saves to a CSV.

Switching to Ubu-SRV-01 to run a baseline of processes parent/child tree, services, listening ports, and then saves them as a .txt file.
```bash
systemctl list-units --type=service --state=running --no-pager > ~/services-baseline.txt
sudo ss -tulpn | tee ~/ports-baseline.txt
```
![image](https://raw.githubusercontent.com/inoculum-sec/CySA-CS0-004-home-soc-lab/454bc0b742a8fa4b971b7685aaefba7815009dae/labs/domain-1/image-1.png)
![image](https://raw.githubusercontent.com/inoculum-sec/CySA-CS0-004-home-soc-lab/454bc0b742a8fa4b971b7685aaefba7815009dae/labs/domain-1/image-2.png)

### Step 5: File integrity monitoring (FIM)
Making a modification to Wazuh so it monitors key files like /etc & /root/.ssh in real time for any files changes based on the hash.

1. Checking to see if the settings are already in place.
```bash
sudo grep -n 'realtime="yes"' /var/ossec/etc/ossec.conf
```
confirms they are already listed.
<img width="1812" height="197" alt="image" src="https://github.com/user-attachments/assets/b312a06c-f441-4879-b487-fdf000923260" />

2. Restarting the agent and waiting for it's scan to complete
```bash
sudo systemctl restart wazuh-agent
sudo tail -f /var/ossec/logs/ossec.log
```

3. Making a change to a watched file by adding a simple comment at the end of /etc/hosts.
```bash
echo "# lab11b-fim-test" | sudo tee -a /etc/hosts
```

4. Reviewing in Wazuh. On the dashboard we can see File Integrity Monitoring.
Here is shows the alert in real time confirming the hash for /etc/host has been modified.
<img width="2597" height="169" alt="image" src="https://github.com/user-attachments/assets/ca8a537d-1bd7-46b3-884d-7f7ae709c44f" />

5. Next we can remove the test line from Ubu-SRV-01
```bash
sudo sed -i '/^# lab11b-fim-test$/d' /etc/hosts
sha256sum /etc/hosts
```

6. Lastly saving new baselines.
On Ubu-srv-01 checking the current ones.
```bash
ls -l ~/*baseline.txt
```
<img width="1702" height="206" alt="image" src="https://github.com/user-attachments/assets/822a9df4-6243-41a7-9beb-b6478ac86c9c" />

On WIN11-01
```powershell
Get-ChildItem C:\Tools\*baseline*
```
<img width="1597" height="226" alt="image" src="https://github.com/user-attachments/assets/1524ee44-a1ea-42b7-b6e9-a08f3fa6573e" />

Shutting down both VM's from my host
```bash
virsh shutdown UBU-SRV-01
virsh shutdown WIN11-01
virsh list --all
```
Replacing the snapshots 
```bash
virsh snapshot-delete UBU-SRV-01 clean-baseline
virsh snapshot-create-as UBU-SRV-01 clean-baseline "Lab 1.1-B: hardened, FIM on, baselines saved"
virsh snapshot-delete WIN11-01 clean-baseline
virsh snapshot-create-as WIN11-01 clean-baseline "Lab 1.1-B: hardened, baselines saved"
```

confirming baseline and restarting devices showing todays date. 
```bash
virsh snapshot-list UBU-SRV-01
virsh snapshot-list WIN11-01
virsh start UBU-SRV-01
virsh start WIN11-01
```
<img width="569" height="370" alt="image" src="https://github.com/user-attachments/assets/644ceab2-e317-4d0a-8029-e1cc30d1f516" />


