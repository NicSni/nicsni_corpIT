# Assignment 2

![Pic of vagrantfilecode](IMG/imgl2a.png)
Code explanation: 
Config = Configuration.
The Vm box is basically the blueprint we wish to provide to show what we want
This part specifies the os, url of the chosen box, virtual machine provider (virtualbox), memory and cpus.
This blueprint will then be used on the vms later defined.  

Under that we have the synced foolder line: this specifies the synced folder between the host computer and the vagrant vms. the line diabled true means this is disabled in this code.

Then we configure the individual vms.
s stands for server, while c means client.
As we needed 2 clients I added one by copying the first client code and modifying it by giving the second machine a different name and 

## Install
Installed the windows package from hashicorp for vagrant.
## Set up
Made a directory for the vagrant project and added the Vagrantfile. Used the code from the lesson repo sans the last vb.customize line as that was for mac-users.
At first i tried to be lazy and just add a 2 to the second client, but it would not load so I assumed it was letters only for that line. After changeing the naming everything worked just fine.
## Running
Using the vagrant up command starts the vms. I can see them on the virtualbox list, and they show as running when you check vagrant status. SSH also worked without issue.

![up and running](IMG/imgl2b.png)
