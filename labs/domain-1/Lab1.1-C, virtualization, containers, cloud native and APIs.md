<img width="1183" height="277" alt="image" src="https://github.com/user-attachments/assets/f6a9f0cf-a546-4784-82c6-982859761ae8" />Goals: view how VMs and containers are kept separate, how that can fail, and how to call security tool's API safely.

### Step 1: virtualization and VM isolation

A. Confirming which network each VM is plugged into
* Kali is only on lab-atk
* Ubu-Srv is only on lab-lan
* FW-01 is on all of them

<img width="940" height="525" alt="image" src="https://github.com/user-attachments/assets/5746395a-fcb8-465a-991b-f369a5c1d4d7" />

B. Is my desktop reachable from the lab networks?
No.
<img width="771" height="193" alt="image" src="https://github.com/user-attachments/assets/25f4aec7-2071-46e8-8ec4-63ccfcc67eb6" />



C. Anything shared between my desktop and the VM's
Yes, it does currently show my USB pass through. Something to fix at some point, but not worried about that at the moment.  
<img width="1183" height="277" alt="image" src="https://github.com/user-attachments/assets/fcbd6f84-8afc-42ae-a1ae-72591b1edb5b" />

D. What is the VM from the desktops point of view? Here we are checking to see the qemu process for each VM. We don't want root to be listed here anywhere in the event that if someone breaks out of the VM
it would contain limited access on my host device.
<img width="1183" height="227" alt="image" src="https://github.com/user-attachments/assets/2f57d36a-b8a9-48b4-b8aa-94071d326833" />

### Step 2: containers, and how their isolation fails

