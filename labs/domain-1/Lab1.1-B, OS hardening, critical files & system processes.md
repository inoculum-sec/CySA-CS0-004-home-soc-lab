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
```bash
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
Same place in Wazuh, selecting WIN11-01. This one runs the CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0 (482 checks): 126 passed, 347 failed, 9 not applicable, **26%**. Lower than Ubuntu because the Windows policy is longer and stricter, and Windows ships for convenience.

> 📷 Screenshot: WIN11-01 CIS score before (26%)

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

Result: **27%**, 129 passed / 344 failed. Only 3 checks flipped, not the 7 I targeted.

> 📷 Screenshot: WIN11-01 CIS score after (27%)

Troubleshooting (in progress): my guess is the 3 registry fixes passed and the 4 checks that read the policy through `secedit` (lockout ×3, password length) didn't. Checking what the scanner sees:
```powershell
net accounts
secedit /export /cfg $env:TEMP\secpol.cfg
Select-String -Path $env:TEMP\secpol.cfg -Pattern "MinimumPasswordLength|LockoutBadCount|LockoutDuration|ResetLockoutCount"
```
* `secedit /export` is the exact command the SCA check runs. The values need to read `MinimumPasswordLength = 14`, `LockoutBadCount = 5`, `LockoutDuration = 15`, `ResetLockoutCount = 15`.
