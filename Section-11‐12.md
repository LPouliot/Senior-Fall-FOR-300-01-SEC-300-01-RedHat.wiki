# Chapter 11.  Manage Networking

## TCP/IP Network Model

The TCP/IP network model is a four-layered set of communication protocols that describes how data communications are packetized, addressed, transmitted, routed, and received between computers over a network.

Following are the four layers of the TCP/IP network model:

### Application

Each application has specifications for communication so that clients and servers can communicate across platforms. Common protocols include SSH, HTTPS (secure web), FTP (file sharing), and SMTP (electronic mail delivery).


### Transport

TCP and UDP are transport protocols. TCP is a reliable connection-oriented communication, whereas UDP is a connectionless datagram protocol. Application protocols can use either TCP or UDP ports. A list of well-known and registered ports is in the /etc/services file.

When a packet is sent on the network, the combination of the service port and IP address forms a socket. Each packet has a source socket and a destination socket. This information can be used when monitoring and filtering network traffic.


### Internet

The internet layer, or network layer, carries data from the source host to the destination host. The IPv4 and IPv6 protocols are internet layer protocols. Each host has an IP address and a prefix to determine network addresses. Routers are used to connect networks.


### Link

The link layer, or media access layer, provides the connection to physical media. The most common types of networks are wired Ethernet (802.3) and wireless Wi-Fi (802.11). Each physical device has a Media Access Control (MAC) address, which is also known as a hardware address, to identify the destination of packets on the local network segment.

OSI Model 

<img width="847" height="560" alt="image" src="https://github.com/user-attachments/assets/d5865e39-8cf3-4eaa-aaf3-69d9ec6320e5" />

## Describe Network Interface Names

Network interface names start with the type of interface:

* Ethernet interfaces begin with en

* WLAN interfaces begin with wl

* WWAN interfaces begin with ww

The rest of the interface name after the type is based on information from the server's firmware, or is determined by the location of the device in the PCI topology.

* oN indicates an on-board device with unique index N from the server's firmware. The eno1 name is on-board Ethernet device 1.

* sN indicates a device in PCI hotplug slot N. For example, ens3 is an Ethernet card in PCI hotplug slot 3.

* pMsN indicates a PCI device on bus M in slot N. A wlp4s0 interface is a WLAN card on PCI bus 4 in slot 0. If the card is a multi-function device (such as an Ethernet card with multiple ports, or a device with both Ethernet and another function), then you might see fN in the device name. An enp0s1f0 interface is function 0 of the Ethernet card on bus 0 in slot 1. A second card interface would be named enp0s1f1, which is function 1 of that same device.

The rest of the interface name after the type is based on information from the server's firmware, or is determined by the location of the device in the PCI topology.

oN indicates an on-board device with unique index N from the server's firmware. The eno1 name is on-board Ethernet device 1.

sN indicates a device in PCI hotplug slot N. For example, ens3 is an Ethernet card in PCI hotplug slot 3.

pMsN indicates a PCI device on bus M in slot N. A wlp4s0 interface is a WLAN card on PCI bus 4 in slot 0. If the card is a multi-function device (such as an Ethernet card with multiple ports, or a device with both Ethernet and another function), then you might see fN in the device name. An enp0s1f0 interface is function 0 of the Ethernet card on bus 0 in slot 1. A second card interface would be named enp0s1f1, which is function 1 of that same device.


## IPv4 Networks / Addresses

Although IPv4 remains the most common addressing scheme in enterprise networks today, IPv6 has surpassed IPv4 usage in cellular networks.

An IPv4 address is a 32-bit number, which is expressed as four 8-bit octets in a decimal format that ranges in value from 0 to 255, separated by single dots.

The address is divided into two parts: the network prefix and the host number. The network prefix identifies a unique physical or virtual subnet. 

The host number identifies a specific host on the subnet. 

All hosts on the same subnet have the same network prefix and can talk to each other directly without a router. A network gateway connects different networks, and a network router commonly operates as the gateway for a subnet.

In the original IPv4 specification, the allowed network prefixes were one of three fixed sizes for unicast packets that have a single source and destination. The network prefix might be 8 bits (class A), 16 bits (class B), or 24 bits (class C). Today, the number of bits in the network prefix is variable, which means that the prefix can be any number in the supported range, and this later specification is called Classless Inter-Domain Routing (CIDR). Although fixed-address classes are no longer in use, many network professionals still refer to networks with 8-bit, 16-bit, or 24-bit network prefixes by using the original class A, B, or C designation.


A network mask (netmask) is a binary mask whose length indicates how many bits belong to the network prefix that identifies the subnet. Because an IPv4 address is always 32 bits long, a subnet with a longer network mask has fewer available bits to identify hosts, which means fewer possible hosts.

Network masks are expressed in one of two forms, which are both used routinely. The first form, which is known as CIDR notation, appends a forward slash (/) and an integer up to 32 that indicates the number of bits in the binary mask. The second notation displays the number of bits in the binary mask as four 8-bit octets in decimal format.

## Note - Subnetting

A subnet is a segment of a larger network, and the use of the term depends on the context. An IP network is partitioned into multiple, smaller network segments. Typically, segment refers to the physical or virtual link layer, whereas subnet refers to the logical, network-layer addressing for the corresponding segment.

## IPv4 Subnets and Netmasks

The number of available host addresses in a subnet depends on the network prefix size. For example, a network prefix of /24 leaves 8 bits, or 255 possible host addresses in the subnet. A network prefix of /16 leaves 16 bits, or 65536 possible host addresses in the subnet.

* The network address for a subnet is the lowest possible address on a subnet, where the host number is all binary zeros.

* The broadcast address for a subnet is the highest possible address on a subnet, where the host number is all binary ones, and is a special address for broadcasting packets to all subnet hosts.

* The gateway address for a subnet can be any unique host number in the subnet, but is commonly set to the first available host number, which is a binary number of all zeroes except for a '1' in the last bit. This gateway numbering convention is not mandatory, and subnets that do not need external communication do not set a network gateway.

IPv4 Netmask for a small network

<img width="735" height="267" alt="image" src="https://github.com/user-attachments/assets/36323223-1a65-40e7-9d6c-adf768029c52" />

IPv4 Netmask for a larger network

<img width="697" height="251" alt="image" src="https://github.com/user-attachments/assets/2837e4bd-93b0-447e-a620-460efe5dd7fa" />

## Example

IPv4 address of 192.168.1.107/24

<!--StartFragment-->
Network prefix | /24 or 255.255.255.0 | 11111111.11111111.11111111.00000000
-- | -- | --
Host address | 192.168.1.107 | 11000000.10101000.00000001.01101011
Network address | 192.168.1.0 | 11000000.10101000.00000001.00000000
Address range for hosts on subnet | 192.168.1.1 - 192.168.1.254 | 11000000.10101000.00000001.00000001 to 11000000.10101000.00000001.11111110
Broadcast address | 192.168.1.255 | 11000000.10101000.00000001.11111111

<!--EndFragment-->

 IPv4 address of 172.16.181.23/19

<!--StartFragment-->
Network prefix | /19 or 255.255.224.0 | 11111111.11111111.11100000.00000000
-- | -- | --
Host address | 172.16.181.23 | 10101100.00010000.10110101.00010111
Network address | 172.16.160.0 | 10101100.00010000.10100000.00000000
Address range for hosts on subnet | 172.16.160.1 - 172.16.191.254 | 10101100.00010000.10100000.00000001 to 10101100.00010000.10111111.11111110
Broadcast address | 172.16.191.255 | 10101100.00010000.10111111.11111111

<!--EndFragment-->

Table 11.3. IPv4 address of 10.1.1.18/8

<!--StartFragment-->
Network prefix | /8 or 255.0.0.0 | 11111111.00000000.00000000.00000000
-- | -- | --
Host address | 10.1.1.18 | 00001010.00000001.00000001.00010010
Network address | 10.0.0.0 | 00001010.00000000.00000000.00000000
Address range for hosts on subnet | 10.0.0.1 - 10.255.255.254 | 00001010.00000000.00000000.00000001 to 00001010.11111111.11111111.11111110
Broadcast address | 10.255.255.255 | 00001010.11111111.11111111.11111111

<!--EndFragment-->


## IPv4 Routes

Network packets move from host to host on a subnet and through routers from network to network. Each host has a routing table, which determines which network interface is correct for sending packets to particular networks.

A routing table entry lists the destination network, which network interface to use, and the IP address of the router to forward the packet to the final destination. The routing table entry that matches the network prefix of the destination address is used to route the packet. If multiple entries are valid for the destination address, then the entry with the longer prefix is used.

If the destination network does not match a more specific entry, then the packet is routed by using the 0.0.0.0/0 default entry. This default route points to the gateway router on a local subnet that the host can reach.

When a router receives packets that are not addressed to itself, the router forwards the traffic based on its own routing table. Forwarding might send the packet directly to the destination host if this router is on the destination's subnet, or might forward the packet again to another router network. Packet forwarding on routers continues until the packet reaches the requested destination network and host.

<img width="1643" height="614" alt="image" src="https://github.com/user-attachments/assets/3571628a-f257-4b10-91e5-5d79800bdaec" />

Example routing table for the hostb machine

<!--StartFragment-->
Destination | Interface | Router (if needed)
-- | -- | --
192.168.5.0/24 | enp0s1f0 |  
192.168.6.0/24 | enp0s2f0 |  
172.17.0.0/16 | enp0s1f0 | 192.168.5.1
0.0.0.0/0 (default) | enp0s1f0 | 192.168.5.1

<!--EndFragment-->

Network traffic from the hostb machine to any host in the 192.168.6.0/24 network is transmitted directly via the enp0s2f0 interface.

* This traffic is because the hostb machine has an interface attached to that network, and is the closest match to the route entry.



Network traffic from the hostb machine to a host with the 172.17.50.120 IP address uses the enp0s1f0 interface, because the traffic matches the third entry in the routing table.

* The hostb machine does not have an interface that is directly attached to this network, so this traffic is sent to the next hop router with the address of 192.168.5.1, which is reachable via the enp0s1f0 interface. The traffic is then forwarded to its destination.

* Because the hostb machine does not have an interface that is directly connected to the 172.17.0.0/16 network, someone with knowledge of the network topology must add this route entry to the routing table.


Network traffic with a destination that does not match any entry in the routing table is sent to the default route. The default route, which is designated with 0.0.0.0/0, is shown in the fourth entry.

* For example, all traffic from the hostb machine to the internet is forwarded to the next hop router with the address of 192.168.5.1, which is reachable via the enp0s1f0 interface. The traffic is then forwarded to its destination.


## IPv4 Address and Route Configuration

A server can automatically configure its IPv4 network settings by communicating with a DHCP server. A local DHCP client queries the subnet by using a link layer protocol to locate a DHCP server or proxy, and negotiates to use a unique address and other settings for a specific lease period. The client must periodically request lease renewal to maintain use of the assigned network configuration.


## IPv6 Networks / Addresses





















