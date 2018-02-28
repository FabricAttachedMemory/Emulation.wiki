Assuming you have an HPE-installed Windows system (laptop or desktop) you can run FAME on your box.

1. Create a Debian VM under VMware for Windows
1. Install and build [FAME as normal under Debian](https://github.com/FabricAttachedMemory/Emulation)

## System requirements (over and above base Windows installation)
Space needed for the "host" Debian VM plus the nested VMs (one per "node")
1. CPU: Maximum of 1 "node" VM per CPU
2. RAM: 2 GB for host VM plus 2 GB per "node" VM
3. Free disk: 4 GB for host VM plus 8 GB scratch space plus 2 GB per "node" VM

## Prepare HPE Windows System
### Install software from myIT Software Center
1. VMware Workstation
1. Reflection
### Obtain Debian 9.x (Stretch) network install ISO
1. https://www.debian.org/CD/netinst/ and choose the ["amd64" via http option](https://cdimage.debian.org/debian-cd/current/amd64/iso-cd/debian-9.3.0-amd64-netinst.iso)