VirtualBox
==========

## IMPORANT: You should not perform these configuration steps manually, they're performed by strap.

VirtualBox requires some specific setup steps. You can use this as a way to compare your settings if you need to troubleshoot anything.

## Setup
In order for your VM's to communicate with the Internet and your host Mac, and for the host to communicate with the VM's, the networking needs to be correctly configured.

### Windows Dev VM
You need 2 network cards attached to your VM.  One is for internet access, and it needs to be attached to VirtualBox's NatNetwork (whatever you may have named it).  The other network card, which must be attached to VirtualBox's host-only network, is used for communication between the guest, the host, and other guests.

#### NatNetwork configuration
Typically, you will create 1 NatNetwork for VirtualBox after it is installed, and you won't need to modify it again.  Steps are:
1. Open VirtualBox preferences (not settings for a specific VM)
2. Select the Network tab and add a new NAT network adapter.
[[/images/virtualbox/nat-network.png]]
3. Edit your network.  Leave the name as the default, "NatNetwork".  Network CIDR should be 10.0.2.0/24, supports DHCP should be checked, and disable IPv6.  No ports need to be forwarded.
[[/images/virtualbox/nat-network-settings.png]]

#### Host-Only configuration
Typically, you will create 1 host-only network for VirtualBox after it is installed, and you won't need to modify it again.  Steps are:
1. Open VirtualBox preferences (not settings for a specific VM)
2. Select the Network tab
3. Select the Host-only Networks sub-tab and add a new Host-only Network adapter.
[[/images/virtualbox/host-only-network.png]]
4. You will need to change the VirtualBox defaults for the Host-only network that we're setting up.
    1. IPv4 Address: 192.168.57.1
    2. IPv6 Address: clear this field
    3. IPv6 Prefix Length: leave at 0
[[/images/virtualbox/host-only-network-adapter.png]]
5. Select the DHCP Server sub-tab.  You can either disable this entirely (which means your VMs will need a static IP address), you set them as defined below:
    1. Server Address: 192.168.57.100
    2. Server Mask: 255.255.255.0
    3. Lower Address Bound: 192.168.57.101
    4. Upper Address Bound: 192.168.57.254
[[/images/virtualbox/host-only-network-dhcp-server.png]]