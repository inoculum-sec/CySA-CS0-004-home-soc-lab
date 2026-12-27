# Lab 1.1-C: Virtualization, containers, cloud native and APIs

**Goals:** see how VMs and containers are kept separate, how that can fail, and how to call a security tool's API safely.

**Machines:** CachyOS host, UBU-SRV-01, SIEM-01

## Step 1: Virtualization and VM isolation

### A. Confirming which network each VM is plugged into
```bash
virsh domiflist KALI-01
virsh domiflist UBU-SRV-01
virsh domiflist FW-01
```
* KALI-01 is only on `lab-atk`
* UBU-SRV-01 is only on `lab-lan`
* FW-01 is on all of them

<img width="940" height="525" alt="virsh domiflist output for each VM" src="https://github.com/user-attachments/assets/5746395a-fcb8-465a-991b-f369a5c1d4d7" />

### B. Is my desktop reachable from the lab networks?
```bash
ip -br addr show type bridge
```
No. The lab bridges have no IP address on my desktop.

<img width="771" height="193" alt="Bridges on the host, with no IP on the lab ones" src="https://github.com/user-attachments/assets/25f4aec7-2071-46e8-8ec4-63ccfcc67eb6" />

### C. Is anything shared between my desktop and the VMs?
```bash
virsh dumpxml KALI-01 | grep -E '<filesystem|<hostdev|<redirdev|spicevmc'
virsh dumpxml WIN11-01 | grep -E '<filesystem|<hostdev|<redirdev|spicevmc'
```
Yes, it does currently show USB redirection (`redirdev`). Something to fix at some point, but I'm not worried about that at the moment.

<img width="1183" height="277" alt="VM settings showing USB redirection" src="https://github.com/user-attachments/assets/fcbd6f84-8afc-42ae-a1ae-72591b1edb5b" />

### D. What is a VM from the desktop's point of view?
```bash
ps -eo user:20,pid,comm | grep qemu
```
Each running VM is one `qemu` process. We don't want `root` listed here anywhere, so that if someone breaks out of a VM they only have limited access on my host.

<img width="1183" height="227" alt="qemu processes on the host and the user they run as" src="https://github.com/user-attachments/assets/2f57d36a-b8a9-48b4-b8aa-94071d326833" />

## Step 2: Containers, and how their isolation fails

Everything here runs on UBU-SRV-01.

### A. Starting a web server in a container
```bash
sudo docker run -d --name web --memory 128m nginx:alpine
```

### B. Comparing the view inside and outside the container
```bash
sudo docker exec web ps
ps -eo pid,user,cmd | grep '[n]ginx'
sudo docker exec web uname -r
uname -r
```

<img width="1405" height="549" alt="nginx processes seen from inside the container and from the server" src="https://github.com/user-attachments/assets/b0b9fe40-ea84-4c49-a5b4-a544f2fb66a5" />

### C. Checking its limits and settings
```bash
sudo docker stats --no-stream web
sudo docker inspect -f '{{.HostConfig.Privileged}}' web
sudo docker history nginx:alpine
```
First, we can see it shows the 128 MiB memory limit.

<img width="2215" height="151" alt="docker stats showing the memory limit" src="https://github.com/user-attachments/assets/89ac63cc-91c6-4413-aa0f-3b605fb2e71e" />

Now checking privileged access, which confirms `false`.

<img width="1683" height="82" alt="docker inspect showing privileged is false" src="https://github.com/user-attachments/assets/d25fbf4d-a5e5-4d3c-9617-38361e844447" />

This displays the layers that make up the `nginx:alpine` image.

<img width="2434" height="1039" alt="docker history for nginx:alpine" src="https://github.com/user-attachments/assets/ba1f35b3-06f4-4683-aef5-2cd4e0e817bf" />

### D. Breaking the isolation on purpose
This removes most restrictions, mounts the server's whole disk inside the container, and makes that disk the root folder.
```bash
sudo docker run --rm --privileged -v /:/host alpine chroot /host sh -c 'id; cat /etc/hostname; wc -l /etc/shadow'
```
We can see that this shows `uid=0(root)`, `ubu-srv-01` and `/etc/shadow`, meaning the container read the server's password file as root.

<img width="874" height="189" alt="image" src="https://github.com/user-attachments/assets/bad648f9-0448-42ee-ab47-64dd703f19dc" />

### E. Viewing who else can do this, and cleaning up
```bash
getent group docker
sudo docker rm -f web
```
Anyone in the `docker` group can perform the previous activity in D without sudo. No one is listed after the last colon, so the group is empty.

<img width="874" height="189" alt="docker group with no members, and the web container removed" src="https://github.com/user-attachments/assets/a5b790fe-3ebf-4072-8921-cd91e2df1fa2" />

## Step 4: Calling a security API

Part A runs on SIEM-01, the rest on UBU-SRV-01.

### A. Finding the API password
```bash
sudo grep -A 6 '^hosts' /usr/share/wazuh-dashboard/data/wazuh/config/wazuh.yml
```
This displays the file the dashboard uses to log in to the API. It contains the username and password in plaintext.

### B. Trying without logging in
Here we are making a request without a token, and it returned error `401`, refused.
```bash
curl -sk -o /dev/null -w '%{http_code}\n' https://10.10.10.10:55000/agents
```

### C. Logging in and getting a token
We log in with the username, then enter the password found in A, and it grants us a valid token.
```bash
TOKEN=$(curl -sk -u wazuh-wui -X POST 'https://10.10.10.10:55000/security/user/authenticate?raw=true')
echo "$TOKEN" | cut -c1-3
```

### D. Using the token
Trying the same request again, this time using the token. It works and lists the machines Wazuh is monitoring.
```bash
curl -sk -H "Authorization: Bearer $TOKEN" 'https://10.10.10.10:55000/agents?select=id,name,ip,status&pretty=true'
```

### E. Looking inside the token, then clearing it
Essentially decoding the token to see more details about it.
```bash
echo "$TOKEN" | cut -d. -f2 | base64 -d 2>/dev/null; echo
unset TOKEN
```
