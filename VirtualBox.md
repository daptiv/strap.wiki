VirtualBox
==========
VirtualBox requires some specific setup steps.  You may or may not need to perform these manually, but you can always compare your settings if you need to troubleshoot anything.

## Setup
In order for your VM's to communicate with the Internet and your host Mac, and for the host to communicate with the VM's, the networking needs to be correctly configured.

### Windows Dev VM
You need 2 network cards attached to your VM.  One is for internet access, and it needs to be attached to VirtualBox's NatNetwork (whatever you may have named it).  The other network card, which must be attached to VirtualBox's host-only network, is used for communication between the guest, the host, and other guests.

#### NatNetwork configuration
Typically, you will create 1 NatNetwork for VirtualBox after it is installed, and you won't need to modify it again.  Steps are:
1. Open VirtualBox preferences (not settings for a specific VM)
2. Select the Network tab and add a new NAT network.
[[/images/virtualbox/nat-network.png]]
3. Edit your network.  Leave the name as the default, "NatNetwork".  Network CIDR should be 10.0.2.0/24, supports DHCP should be checked, and disable IPv6.  No ports need to be forwarded.
[[/images/virtualbox/nat-network-settings.png]]

![NatNetwork](/images/virtualbox/nat-network.png)
