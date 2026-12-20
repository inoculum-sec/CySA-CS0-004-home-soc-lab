# Lab 1.1-A: Build a trustworthy logging pipeline

## Objective

CySA+ 1.1, logging concepts: log ingestion, configuration, integrity and security, time synchronization, and retention.

A SIEM is only as good as the logs going into it. For logs to be trusted, four things have to be true: the event actually gets to the SIEM, its timestamp is right, nobody can change or delete it without it being noticed, and it's kept long enough to be useful. This lab tests each one.

Machines: UBU-SRV-01, SIEM-01, WIN11-01. All started from `clean-baseline`. Kali wasn't needed.

## What I did

### Step 1: Follow one event from source to SIEM

On UBU-SRV-01 I wrote a test event into syslog:
```bash
logger -p auth.warning "LAB-1.1A test event"
```
* `logger` writes a line into the system log the same way a program would.
* `-p auth.warning` sets the **facility** (`auth`) and **severity** (`warning`). Severity order: emerg > alert > crit > err > warning > notice > info > debug.

It showed up locally in `/var/log/auth.log`, but searching `LAB-1.1A` in Wazuh found nothing.

To find out why, I SSH'd to SIEM-01 from WIN11-01 (Kali can't reach the SIEM anymore after Lab 0) and ran the line through Wazuh's rule tester:
```bash
sudo /var/ossec/bin/wazuh-logtest
```
It pre-decoded the line (timestamp, hostname, program name), but no decoder or rule matched, so no alert.

To prove the event did arrive, I turned on `logall` so the manager writes every event it receives to the archive, whether a rule matches or not:
```bash
sudo sed -i 's#<logall>no</logall>#<logall>yes</logall>#' /var/ossec/etc/ossec.conf && sudo systemctl restart wazuh-manager
sudo grep "LAB-1.1A" /var/ossec/logs/archives/archives.log
```
The event was in the archive. Then I sent a line that looks like a real sshd failure so a rule would fire:
```bash
logger -t sshd -p auth.info "Failed password for invalid user lab11a from 10.10.10.99 port 4444 ssh2"
```
* `-t sshd` sets the program name, so Wazuh's sshd decoder picks it up.

That one alerted in Wazuh (rule 5710, "Attempt to login using a non-existent user").

### Step 2: Where logs go and how long they're kept

On UBU-SRV-01:
```bash
grep -v '^#' /etc/rsyslog.d/50-default.conf | grep -v '^$'
grep -E '^#?(Storage|SystemMaxUse)=' /etc/systemd/journald.conf
```
> 📷 Screenshot: UBU-SRV-01 rsyslog rules and journald settings

* `auth,authpriv.*  /var/log/auth.log`: all auth messages go to `auth.log`. No `-` in front of the path, so every line is written to disk right away. The `-` on the other files means buffered writes, which are faster but can lose the last lines in a crash.
* `*.*;auth,authpriv.none  /var/log/syslog`: everything except auth goes to `syslog`, so login details stay out of the general log.
* `*.emerg  :omusrmsg:*`: emergencies get broadcast to every logged-in user.
* `#Storage=persistent`: the journal is kept on disk and survives reboots. `#SystemMaxUse=` is the default, 10% of the filesystem with a 4 GB cap.

I accidentally ran the same commands on SIEM-01 first, which turned out to be useful:

> 📷 Screenshot: SIEM-01 has no rsyslog, journald defaults

* Amazon Linux 2023 doesn't install rsyslog at all. Logs only go to journald, so there's no `/var/log/auth.log`.
* `Storage=auto` means the journal is only kept on disk if `/var/log/journal` exists. Otherwise it's in RAM and lost on reboot.

On WIN11-01, Event Viewer → Windows Logs → Security → Properties (`wevtutil gl Security` shows the same settings):

> 📷 Screenshot: WIN11-01 Security log is 20 MB and overwrites as needed

20 MB max, overwrite oldest events as needed (the default). An attacker can generate enough noise to roll the log over and push out the early evidence, and nothing looks like tampering. Shipping logs to the SIEM as they happen is the defense.

### Step 3: Same event, two ways (agent vs raw syslog)

Wazuh only accepts syslog from IPs in `<allowed-ips>`, which only had FW-01:

> 📷 Screenshot: Wazuh syslog remote block before the change

On SIEM-01, I added UBU-SRV-01 under the existing line and restarted the manager:
```bash
sudo sed -i '/<allowed-ips>10.10.10.1<\/allowed-ips>/a\    <allowed-ips>10.10.10.50</allowed-ips>' /var/ossec/etc/ossec.conf
sudo grep -n -A6 '<connection>syslog' /var/ossec/etc/ossec.conf
sudo systemctl restart wazuh-manager && sudo systemctl is-active wazuh-manager
```
On UBU-SRV-01, I forwarded auth logs straight to the SIEM over UDP 514:
```bash
echo 'auth,authpriv.* @10.10.10.10:514' | sudo tee /etc/rsyslog.d/90-siem.conf
sudo rsyslogd -N1
sudo systemctl restart rsyslog
```
* `@` = UDP, `@@` = TCP. Has to match `<protocol>udp</protocol>` on the SIEM.
* `rsyslogd -N1` checks the config before restarting.

Then the test:
```bash
logger -t sshd -p auth.info "Failed password for invalid user lab11a-dual from 10.10.10.99 port 4444 ssh2"
```
> 📷 Screenshot: Two alerts for one event: one from the ubu-srv-01 agent, one from wazuh-server via syslog

One event, two alerts: one from the `ubu-srv-01` agent (location `/var/log/auth.log`) and one from `wazuh-server` itself (location `10.10.10.50`, the syslog copy).

| | Agent | Raw syslog (UDP) |
|---|---|---|
| Delivery | TCP, queues if the SIEM is down | UDP, lost if dropped |
| Security | Encrypted, only enrolled agents | Cleartext, can be spoofed by IP |
| Coverage | Files, FIM, inventory, commands | Only what syslog sends |
| Use for | Servers and endpoints I control | Firewalls and network gear |

### Step 4: Break time sync

Checked it was healthy first with `timedatectl` and `chronyc sources`, then broke it:
```bash
sudo systemctl stop chrony
sudo date -s "-2 hours"
logger -t sshd -p auth.info "Failed password for invalid user lab11a-skew from 10.10.10.99 port 4444 ssh2"
```
* Stopping chrony first, otherwise it would pull the clock straight back.

The alert in Wazuh (syslog copy), trimmed:
```json
"predecoder": { "hostname": "ubu-srv-01", "program_name": "sshd", "timestamp": "Dec 10 22:42:47" },
"location": "10.10.10.50",
"full_log": "Dec 10 22:42:47 ubu-srv-01 sshd: Failed password for invalid user lab11a-skew from 10.10.10.99 port 4444 ssh2",
"timestamp": "2026-12-11T00:42:47.770+0000"
```
* `timestamp` is the SIEM's clock when the event arrived. Correct.
* `full_log` / `predecoder.timestamp` is UBU-SRV-01's clock when it wrote the line. Exactly 2 hours behind.

Fixing it took two tries. Running start, makestep and tracking back to back did nothing, because chrony hadn't heard from FW-01 yet, so there was nothing to step to:

> 📷 Screenshot: chronyc tracking right after start: not synchronised

```bash
sudo chronyc burst 4/4
sleep 20
chronyc sources
sudo chronyc makestep
chronyc tracking
```
* `burst 4/4` makes chrony poll its servers right away instead of waiting.
* `makestep` jumps the clock instead of slowly correcting it.

> 📷 Screenshot: chronyc sources: fw-01 selected, also syncing from Canonical NTP servers

`^*` on fw-01.lab.local means it's the selected source, and `Reach 377` means the last 8 polls all answered. This also showed UBU-SRV-01 was syncing from five Canonical internet NTP servers too, which doesn't match my design of everything syncing to FW-01.

### Step 5: Integrity

**Append-only** on UBU-SRV-01, then **hashing**:
```bash
sudo touch /var/log/lab-app.log
sudo chattr +a /var/log/lab-app.log
lsattr /var/log/lab-app.log
sudo sh -c 'echo overwrite > /var/log/lab-app.log'
sudo sh -c 'echo appended >> /var/log/lab-app.log'

sudo cp /var/log/auth.log /tmp/auth-copy.log
sudo sha256sum /var/log/auth.log /tmp/auth-copy.log
sudo sed -i 's/lab11a-skew/innocent/' /tmp/auth-copy.log
sudo sha256sum /tmp/auth-copy.log
```
> 📷 Screenshot: Append-only blocks overwrite even as root; hashes of auth.log and the copy

* `lsattr` shows the `a` flag. Overwriting failed with "Operation not permitted" even as root, and appending worked.
* The first two hashes didn't match, even though I'd just copied the file. Every `sudo` command writes a line to `auth.log`, so my `sudo sha256sum` changed the live file between the copy and the hash.
* After changing one word in the copy, its hash went from `eb0d…` to `b8a3…`.

**Clearing the Security log** on WIN11-01 (admin PowerShell):
```powershell
wevtutil cl Security
```
Wazuh alerted on **Event ID 1102** (audit log cleared) and showed it was cleared by **aaron.adm**. The local log was empty, but the SIEM already had everything from before plus a record of who cleared it.

### Step 6: Retention

Reviewing our setup to make sure retention is long enough for investigations or audits. For example, PCI DSS requires 12 months or audit logs, with at least 3 months available immediately. 
Logging into the Wazuh dashboard to make a new policy.
menu → Indexer management → Index Management → State management policies → Create policy → JSON editor
This policy writes a new alert index ever day, once a log is 30 days old it deletes it.
```json
{
  "policy": {
    "description": "Lab retention: delete wazuh-alerts indices older than 30 days",
    "default_state": "hot",
    "states": [
      {
        "name": "hot",
        "actions": [],
        "transitions": [
          { "state_name": "delete", "conditions": { "min_index_age": "30d" } }
        ]
      },
      {
        "name": "delete",
        "actions": [ { "delete": {} } ],
        "transitions": []
      }
    ],
    "ism_template": [
      { "index_patterns": ["wazuh-alerts-*"], "priority": 100 }
    ]
  }
}
```
Once created let's apply this to the indices that already exist. In Index Management -> Indexes. Select all -> actions -> apply policy and applying the one just created. 
Now navigating into one of the indexes we can confirm it shows the policy it's managed by.

<img width="2326" height="1023" alt="image" src="https://github.com/user-attachments/assets/828e981b-aca1-48ec-8a63-bfb4c0a314e6" />





### Cleanup

(To do, update once finished.) Revert UBU-SRV-01, WIN11-01 and SIEM-01 to `clean-baseline`. Then fix two things the baselines have wrong and retake those snapshots:
* WIN11-01's baseline was from before the DHCP reservation, so it comes back on .160. `ipconfig /release; ipconfig /renew` to get .60.
* UBU-SRV-01: remove the Canonical NTP pool so FW-01 is the only time source.

## What I found

* "Not in the SIEM" can mean the event never arrived **or** it arrived and no rule matched. The archive (`logall`) tells you which.
* The program name in a log line decides which decoder runs. Anyone who can write to syslog can forge a line that looks like sshd.
* Collecting the same source by agent and by syslog doubles the alerts.
* When a source's clock is wrong, Wazuh's `timestamp` still looks right, because it's the SIEM's arrival time. The skew only shows up in `full_log`. If I pulled `auth.log` off the box during an incident and lined it up with another host, its events would be two hours off and an attack chain across both would fall apart.
* Old BSD syslog timestamps (`Dec 10 22:42:47`, RFC 3164) have no year or time zone. My lab has UBU-SRV-01 logging in UTC, the Wazuh dashboard showing a different zone, and me in Eastern. That's why SOCs standardize on UTC.
* Append-only stops casual tampering but not root (`chattr -a`). The real control is the copy off the box.
* You can't hash a log that's still being written. Hash a closed copy or rotated file at collection time and record it.
* Clearing a Windows log leaves Event 1102 with the account that did it.

## Mapping

* **CySA+ 1.1:** logging (ingestion, configuration, time synchronization, integrity and security, retention).
* **CySA+ 1.3:** SIEM log analysis, reading raw logs vs parsed fields.
* **MITRE ATT&CK:** T1070.001 Indicator Removal: Clear Windows Event Logs (Event 1102). T1070.002 Clear Linux or Mac System Logs (what append-only and off-box logging defend against). Test alerts mapped to T1110.001 Password Guessing.


---
← [Lab 0: Tighten the ATK firewall rule](Lab0-tighten%20the%20ATK%20FW.md) · [Domain 1 index](README.md)
