# Time sync and Part 1 wrap-up (steps 17–19)

## 17. Time sync

For investigations we need the time to align across all devices, as this makes it much easier to build timelines. If two machines disagree on the time, the order of events in an investigation is wrong. Every VM takes its time from the firewall, and the firewall gets its time from the internet.

Accessing the firewall to review its configuration: **Services > Network Time > General**. Leaving the default time servers alone, set to `pool.ntp.org`. Setting **Interfaces** to **ATK** and **LAN** so it only answers on the networks with clients.
<img width="1929" height="965" alt="OPNsense Network Time settings serving LAN and ATK" src="https://github.com/user-attachments/assets/f7b7e41a-cb76-4327-8bfe-ec2df844dca9" />

### Linux machines

Moving on to my machines. Running the below commands on SENSOR-01 and UBU-SRV-01 via SSH. `iburst` makes the first sync fast and `prefer` makes the firewall the first choice. In `chronyc sources`, the line starting with `^*` is the source in use, and it should be `10.10.10.1`.
```bash
sudo apt install -y chrony
echo "server 10.10.10.1 iburst prefer" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony && sleep 10 && chronyc sources
```

Next is SIEM-01 via SSH. The Wazuh appliance is Amazon Linux, so the config is `/etc/chrony.conf` and the service is `chronyd`.
```bash
echo "server 10.10.10.1 iburst prefer" | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd && sleep 10 && chronyc sources
```
chronyd failed to restart. The journal pointed at a stale link, `/run/chrony.d/ntp-pool.sources`, left behind by the appliance image. Removing it fixed the restart, and `makestep` jumped the clock to the right time instead of slowly drifting it there:
```bash
sudo rm -f /run/chrony.d/ntp-pool.sources
sudo systemctl restart chronyd && sleep 10 && chronyc sources
sudo chronyc makestep && date
```
The log showed **"System clock wrong by 16921 seconds"**, so my SIEM's clock had been about 4.7 hours off this whole time. Every alert it stamped before this had the wrong time. This is exactly why time sync matters for investigations.

### Windows

WIN11-01 through PowerShell as Admin.
```powershell
Start-Service w32time
w32tm /config /manualpeerlist:10.10.10.1 /syncfromflags:manual /update
w32tm /resync
w32tm /query /status
```

This returned an error, "The computer did not resync because no time data was available". Windows asked 10.10.10.1 for the time but didn't get an answer. By default Windows contacts a manually listed server in "symmetric" mode, which the firewall's NTP service ignores. Adding the `,0x8` flag makes it act as a normal client:
```powershell
w32tm /stripchart /computer:10.10.10.1 /samples:3 /dataonly   # is the firewall answering?
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /update
Restart-Service w32time
w32tm /resync
w32tm /query /status
```
Another error after that, but it was simply the delay after restarting the service: Windows hadn't contacted the server yet. Waiting 30 seconds and running the below confirmed it's synced (`Source: 10.10.10.1,0x8`).
```powershell
Start-Sleep 30; w32tm /resync
w32tm /query /status
```

### Kali

Kali is next. It's on the attacker network, so it uses the firewall's ATK address (`10.10.99.1`) with Kali's built-in `systemd-timesyncd`.
```bash
sudo sed -i 's/^#\?NTP=.*/NTP=10.10.99.1/' /etc/systemd/timesyncd.conf
sudo timedatectl set-ntp true && sudo systemctl restart systemd-timesyncd
timedatectl timesync-status | head -3
```

## 18. Extra installs for UBU-SRV-01

Installing Apache for web access logs, and Docker for container labs later on. A target needs services to attack and logs to read.
```bash
sudo apt install -y apache2 docker.io
systemctl is-active apache2 docker
```

## 19. Verify the build and take baseline snapshots

- [x] Wazuh shows sensor-01, ubu-srv-01 and win11-01 as **Active**
- [x] Kali on ATK can reach UBU-SRV-01, and its scan raises Suricata alerts in Wazuh
- [x] The sensor sees traffic between other machines
- [x] The Suricata test alert reaches Wazuh
- [x] Sysmon events from WIN11-01 show in Wazuh
- [x] Every clock syncs to the firewall

Then a `clean-baseline` snapshot of every VM, run on the CachyOS host (fish). Every Part 2 lab starts from these, so I can roll back after each one:
```fish
for vm in FW-01 SIEM-01 SENSOR-01 UBU-SRV-01 KALI-01 WIN11-01
  virsh snapshot-create-as $vm clean-baseline "End of Part 1"
end
```

**Part 1 is done.** Next up are the [Domain 1 labs](../labs/domain-1/README.md), starting with tightening the ATK firewall rules.

---
← [Move Kali to the attacker network (step 16)](11-kali-to-atk.md) · [Build log index](README.md) · [Part 2: Domain 1 labs](../labs/domain-1/README.md) →
