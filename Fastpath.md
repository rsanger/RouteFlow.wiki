# Using Fastpath

Fastpath refers to a faster way to get packets to and from the controller compared to OpenFlow packet-ins and packet-outs (slowpath). Instead of packet-ins and outs we tag and then forward packets on the hardware over a link connected to the controller. Fastpath is not intended to replace hardware forwarding, rather it will speed up the slowpath traffic both in terms of latency and capacity.

Currently all unmatched IP traffic is sent to RouteFlow LXC via fastpath. This is so we can resolve ARP for unseen IP addresses, we can then use the Linux kernel to appropriately buffer and forward packets until rules are pushed to hardware. Once RouteFlow installs this rule this traffic will no longer transit the fastpath link. However if something was to go wrong this will allow a network to continue to function in a degraded software routed state.

## Hardware Requirements

### The Fastpath Link
A link between the controller and an OpenFlow switch is used to carry fastpath and must physically exist. Only a single fastpath link is needed, interswitch links (ISL) can be used to carried fastpath traffic for indirectly connected switches. In more advanced configurations fastpath can be used with an in-band control allowing both OpenFlow and fastpath to be carried over the same link.

### OpenFlow Switch Requirements
The default implementation of fastpath requires the addition of single VLAN support on all OpenFlow switches. Switches must be able to Match, Pop and Push a single VLAN. This has been implemented in a manner allowing another method of encapsulation to be used if required in the future.

## Vandervecken Configuration

Two new configuration files, RFFASTPATH and DP0LINKS, have been added that control fastpath. The locations of these files are set by the corresponding options in projectw.cfg. RFFASTPATH defines the mapping of fastpath links to physical network ports whereas DP0LINKS defines this mapping on the controller. Between these files the dp0\_port column link these two together, as such it is important to ensure any changes to dp0\_port are updated in both files.

### RFFASTPATH
RFFASTPATH is a comma separated list of mappings that defines where on the physical network fastpath links terminate. It has the following format.
```
ct_id,dp_id,dp_port,dp0_port
```
Like other configuration files the first row of this file is skipped as it is expected to be these headings.

>ct\_id - The controller id, typically 0. (Fastpath is untested with multiple controllers)

>dp\_id - The OpenFlow Datapath ID of the switch on which the fastpath link is connected

>dp\_port - The port to which the fastpath link in connected

>dp0\_port - This must match to that in the DP0LINKS configuration.

### DP0LINKS
DP0LINKS is a comma separated list of mappings, that defines where on the controller fastpath links terminate. It has the following format.
```
fastpath_interface,dp0_port
```
Like other configuration files the first row of this file is skipped as it is expected to be these headings.

> fastpath\_interface - The interface name on the controller such as eth0

> dp0\_port - The OpenFlow port number used on the controller's OVS bridge (this is primarily used internally). If multiple fastpath links are in use this must be unique for each. This should typically be set to a large number greater than the combined number of controller ports on the network so that it does not collide however must also be less than OFPP\_MAX(65280 for OF1.3). A suggested safe value to use would be 60000 to allow for growth. If an incorrect value is given RouteFlow will fail to start.

## Advanced Configurations

### Inband control channel
The inband control channel (ICC) settings are located in projectw.cfg. These are used to allow the control channel and fastpath to share the same physical link. To achieve this a veth pair will be created from inside the OVS on the controller to outside over which control traffic will be forwarded. Note the MAC address of this veth pair will be random (and will cause issues if your network binds IP to MAC address) however can be easily set using the ip tool in projectw.sh.

> ICC\_INT - The name to give the veth pair (one will be named {ICC\_INT} the other {ICC\_INT}ovs)

> ICC\_NETWORK - The address/netmask on which this machine's will be listening for the control channel. I.e. the address is the one the switches are configured to connect to, this is typically the address previously on ICC\_FASTPATH\_INT. Be sure to manually remove this address off any other interface on the machine such as ICC\_FASTPATH\_INT.

> ICC\_REQUEST\_PORT - The OpenFlow port to request on the controller's OVS bridge (useful for debugging). This will fallback to the next available port if the one requested fails.

> ICC\_FASTPATH\_INT - The name of the interface that the fastpath/control channel link comes in on. This should match with an entry in DP0LINKS.

### Multitables
Fastpath will benefit from multitable support by requiring fewer OpenFlow rules. If switches are listed as multitable fastpath will make use of them on a per switch basis.

### Interswitch links
Fastpath will traverse interswitch links no extra configuration is needed.

### Multiple Fastpath Links
If multiple fastpath links exist the shortest path will be chosen. Multiple fastpath links from the same switch serve no purpose as only one will be used.

### Implementation of Fastpath and Coexisting with other SDN applications

Fastpath is implemented using VLANS, a unique VLAN is given to each physical port on the network. A high priority rule is installed to match packet-outs based on this VLAN which will be popped and forwarded out the correct port. High priority rules are also installed to match packet-ins if the must traverse an ISL. In this case the ingress port is used to determine if the packet in incoming or outgoing. Send to controller rules remain at the same priority but have their actions replaced with pushing a VLAN corresponding to the port and forwarding towards the controller.

In the singletable case a send to controller rule is split one per port on the switch, so the correct VLAN will be pushed. With multitables however we can delegate the port match and corresponding VLAN ID to the final table resulting in fewer rules.

By default the VLAN id's used by fastpath start from 2 and count up. If this range is in use by other applications this starting offset can easily be changed in rfserver/rffastpath.py (see class MetaVLAN->label).

If VLANs are not suitable for your network an alternative implementation of the class/interface MetaLabel could be provided.
