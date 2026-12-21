This lab contains 5 parts:

* CIS hardening score
* Linux critical files
* Windows critical files and autoruns
* "Known good" process baselines
* File integrity monitoring

Step 1: hardening score with Wazuh SCA (UBU-SRV-01)
In Wazuh, we are checking under endpoint security -> Configuration assessment, and selecting UBU-SRV-01
Here we can see the CIS bench mark score. This identifies misconfiguration and vulnerabilities on our endpoints to get a view of our attack surface. Currently we're sitting at a 49%.
<img width="3034" height="839" alt="image" src="https://github.com/user-attachments/assets/27b1ae98-1318-4c65-93bc-89279a03aa54" />

Checking into the details we can see 5 fixes we can make to slightly improve this score.
* 35655 MaxAuthTries ≤ 4
* 35652 LoginGraceTime 1–60
* 35646 ClientAliveInterval / CountMax > 0
* 35659 PermitRootLogin no
* 35694 Password expiry ≤ 365 days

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

Rechecking after this shows our score went up slightly to 51%. 
<img width="3034" height="839" alt="image" src="https://github.com/user-attachments/assets/ac34effc-714e-4850-b95b-196285ae6e8f" />
