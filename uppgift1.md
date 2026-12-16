# Linux lab assignment 1 - NFS server and clients

## VM Creation using Oracle VirtualBox
1. Create a VirtualMachine.  
This can be done in multible ways and VirtualBox has a good guide on it's site: [Virtualbox guide for VM Creation](https://www.virtualbox.org/manual/topics/create-vm.html) 

### Settings/specs  
The suggested specifications for the virtualboxes this assignment is as follows:
OS: Oracle Linux 10
Memory: 1024
CPU: 1
Vram: 16

### Assignment process
As we made an nfs server during class I continues to use that one as the one for this assignment.
To reiterate what we did in class to make this:
- Cloned our primary VM.
- Configured SSH to the new VM.
- Modifying the VM to better fit the needs as a nfs server .
- Modifying the VM to be run without graphics (graphicless).
- Starting up the VM to ssh into and installing the nfs utils and designating it as a nfs server.

## Setup server
I basically just followed the steps outlined by our teacher in the repo, in short:
- cloned my primary VM, renamed, constrained setting.
- found the ip, sent in my key, added it to the ssh config.
- installed the nfs utils and used the system command to enable it to be a server.
- made the shared directory and adjusted permissions.
- Put the share folder and ip in the etc/exports file
        - Optional (DO NOT RECOMMEND): Totally f*ck up this step but not enought so I'm still be able to get it functioning from my primary VM but making a secondary client not viable.... Spend hours trying the troubleshoot the client only to realize the f-up and finally be able to get it working.
-  Export and check. Check and adjust firewall for nfs.
### groups
- added group for nfs users and added my own user as admin
- changed group ownership, permissions and SetGID.


## Setup clients
- cloned, renamed and constrained primary vm. This was my lazy way. Of course a new client can be set up with all that entails ("but ain't nobody have time fo' dat") 
- Fixed ssh settings in host
- (already done) install nfs utils
- created shered directory and mounted it
- added into etc/fstab for permanent mounting.
### Groups
- added group for nfs users and added my own user as admin
-
