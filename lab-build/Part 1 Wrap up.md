Time Sync
For investigations we need the time to allign across all devices as this will make things easier to built timelines. 

Accessing the Firewall to review it's configuration. Services > Network Time > General. Leaving the default time servers alone set to pool.ntp.org. Settings interfaces to ATK & LAN.
<img width="1929" height="965" alt="image" src="https://github.com/user-attachments/assets/f7b7e41a-cb76-4327-8bfe-ec2df844dca9" />

Moving onto my machines
Running the below command on Sensor-01 and Ubu-Srv-01 via SSH

```bash
sudo apt install -y chrony
echo "server 10.10.10.1 iburst prefer" | sudo tee -a /etc/chrony/chrony.conf
sudo systemctl restart chrony && sleep 10 && chronyc sources
```

Next is SIEM-01 via SSH
```bash
echo "server 10.10.10.1 iburst prefer" | sudo tee -a /etc/chrony.conf
sudo systemctl restart chronyd && sleep 10 && chronyc sources
```

WIN11-01 through Powershell as Admin.
```bash
Start-Service w32time
w32tm /config /manualpeerlist:10.10.10.1 /syncfromflags:manual /update
w32tm /resync
w32tm /query /status
```

This returned an error that "No time data was available" when asking 10.10.10.1 for the time, but didn't get an answer. 
Trying a new command to fix windows where a default feature is in place to contact a manually listed server in symmetric mode which the fireall's NTP service ignores.

```bash
w32tm /stripchart /computer:10.10.10.1 /samples:3 /dataonly
w32tm /config /manualpeerlist:"10.10.10.1,0x8" /syncfromflags:manual /update
Restart-Service w32time
w32tm /resync
w32tm /query /status
```
Another error after that but it may simply be due to the restart service delay. Running the below confirmed it's synced. 
```bash
w32tm /stripchart /computer:10.10.10.1 /samples:3 /dataonly
Start-Sleep 30; w32tm /resync
w32tm /query /status
```

Kali is next
```bash
sudo sed -i 's/^#\?NTP=.*/NTP=10.10.99.1/' /etc/systemd/timesyncd.conf
sudo timedatectl set-ntp true && sudo systemctl restart systemd-timesyncd
timedatectl timesync-status | head -3
```

Extra install for Ubu-Srv-01
Installing Apache for web access logs, and Docker container for future labs.  
```bash
sudo apt install -y apache2 docker.io
systemctl is-active apache2 docker
```
