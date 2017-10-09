VirtualBox
==========
VirtualBox requires some specific setup steps.  You may or may not need to perform these manually, but you can always compare your settings if you need to troubleshoot anything.

## Setup
In order for your VM's to communicate with the Internet and your host Mac, and for the host to communicate with the VM's, the networking needs to be correctly configured.

### Windows Dev VM
You need 2 network cards attached to your VM.  One is for internet access, and it needs to be attached to VirtualBox's NatNetwork (whatever you may have named it).  The other network card, which must be attached to VirtualBox's host-only network, is used for communication between the guest, the host, and other guests.

#### NatNetwork configuration
[[https://github.com/daptiv/strap.wiki/blob/master/images/virtualbox/nat-network.png]]

![test](https://github.com/daptiv/strap.wiki/blob/master/images/virtualbox/nat-network.png)