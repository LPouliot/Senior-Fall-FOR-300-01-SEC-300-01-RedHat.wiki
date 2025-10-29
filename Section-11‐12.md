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

IPv6 is designed to greatly expand the number of total available device addresses. IPv6 is used in both enterprise networks and for mobile communications. Most if not all Internet Service Providers (ISPs) use IPv6 extensively for assigning to internal equipment and for dynamic assignment for customer devices.

IPv6 can also be used in parallel with IPv4 in a dual-stack mode. A network interface can have both IPv6 and IPv4 addresses. Red Hat Enterprise Linux operates in a dual-stack mode by default.

An IPv6 address is a 128-bit number, which is normally expressed as eight colon-separated groups of four hexadecimal nibbles (half-bytes). Each nibble represents four bits of the IPv6 address, so each group represents 16 bits of the IPv6 address.

```
2001:0db8:0000:0010:0000:0000:0000:0001
```

To simplify writing IPv6 addresses, leading zeros in a colon-separated group are not needed. However, at least one hexadecimal digit must be written in each colon-separated group.
```
2001:db8:0:10:0:0:0:1
```

Because addresses with long strings of zeros are common, one or more consecutive groups of zeros only can be combined with exactly one block of two colon :: characters.
```
2001:db8:0:10::1
```


The 2001:db8::0010:0:0:0:1 IPv6 address, though a valid representation, is a less convenient way to write the example address. This different representation can confuse administrators who are new to IPv6. The following list shows tips for writing consistently readable addresses:
* Suppress leading zeros in a group.

* Use a two-colon :: block to shorten the address as much as possible.

* If an address contains two consecutive groups of zeros, which are equal in length, then shorten the leftmost groups of zeros to :: and the rightmost groups to :0: for each group.

* Although it is allowed, do not use :: to shorten a single group of zeros. Use :0: instead, and save :: for consecutive groups of zeros.

* Always use lowercase letters for a through f hexadecimal characters.


## Important

When including a TCP or UDP network port after an IPv6 address, always enclose the IPv6 address in square brackets so that the port does not appear to be part of the address.
```
[2001:db8:0:10::1]:80
```

## IPv6 Subnets


A normal IPv6 unicast address is divided into two parts: the network prefix and interface ID. The network prefix identifies the subnet. 

Two network interfaces on the same subnet cannot have the same interface ID; the interface ID identifies a particular interface on the subnet.

Unlike IPv4, IPv6 has a standard subnet mask, /64, which is used for almost all normal addresses. In this case, half of the 128 bit address is the network prefix and the other half is the interface ID. With 64 bits for host addresses, a single subnet could theoretically contain 2^64 hosts.

Typically, the network provider allocates a shorter prefix to an organization, such as a /48. This prefix leaves the rest of the network part for assigning subnets (up to the maximum /64 length) from that allocated prefix. For example, when a /48 allocation prefix is assigned, 16 bits are available for up to 65536 subnets.

<img width="922" height="472" alt="image" src="https://github.com/user-attachments/assets/e61b3466-892f-4986-b86f-caa68c34ba67" />

<!--StartFragment-->
IPv6 address or network | Purpose | Description
-- | -- | --
::1/128 | localhost | The IPv6 equivalent to the 127.0.0.1/8 address, which is set on the loopback interface.
:: | The unspecified address | The IPv6 equivalent to 0.0.0.0. For a network service, it might indicate that it is listening on all configured IP addresses.
::/0 | The default route (the IPv6 internet) | The IPv6 equivalent to the 0.0.0.0/0 address. The default route in the routing table matches this network; the router for this network is where all traffic is sent in the absence of a better route.
2000::/3 | Global unicast addresses | The Internet Assigned Numbers Authority (IANA) currently allocates "normal" IPv6 addresses from this space. The addresses include all the networks that range from 2000::/16 through 3fff::/16.
fd00::/8 | Unique local addresses (RFC 4193) | IPv6 has no direct equivalent of the RFC 1918 private address space, although this network range is close. A site can use these networks to self-allocate a private routable IP address space inside the organization. However, these networks cannot be used on the global internet. The site must randomly select a /48 from this space, but it can subnet the allocation into /64 networks normally.
fe80::/10 | Link-local addresses | Every IPv6 interface automatically configures a link-local unicast address that works only on the local link on the fe80::/64 network. However, the entire fe80::/10 range is reserved for future use by the local link. This topic is discussed in more detail later.
ff00::/8 | Multicast | The IPv6 equivalent to the 224.0.0.0/4 address. Multicast is used to transmit to multiple hosts at the same time, and is particularly important in IPv6 because it has no broadcast addresses.

<!--EndFragment-->

A link-local address in IPv6 is an unroutable address that the system uses only to talk to other systems on the same network link. To ensure that the IP address is unique, the system uses a specific method to compute the interface ID of the link-local address.

Use the ip addr show command to retrieve the link-local IPv6 address, as in the following example. Add the -br option for a brief listing of addresses only.

```
[user@host ~]$ ip addr show dev eth0
3: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 52:54:00:01:fa:0a brd ff:ff:ff:ff:ff:ff
    inet 10.42.0.1/16 brd 10.42.255.255 scope global noprefixroute eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::7418:cf98:c742:3681/64 scope link noprefixroute
       valid_lft forever preferred_lft forever
```

Add the -br option for a brief listing of IPv4 and IPv6 addresses only.

```
[user@host ~]$ ip -br addr show dev eth0
eth0          UP          10.42.0.1/16 fe80::7418:cf98:c742:3681/64
```

To operate correctly, IPv6 relies on the link-local address. The interface always keeps that address, even when you assign a routable IPv6 address manually or with an automated method.

With multicast, one system can send traffic to a special IP address that multiple systems receive. Multicast differs from broadcast, because broadcast packets are not routable and reach only local subnet hosts. Conversely, multicast packets are routed to specific hosts that announced a request for the uniquely addressed multicast packets. Multicast packets can be routed to other subnets, if all intermediary routers support forwarding multicast requests and routing.

Multicast plays a larger role in IPv6 than in IPv4, because IPv6 has no broadcast address. The ff02::1 IPv6 address is a key multicast address that is used as the all-nodes link-local address, and behaves like a broadcast address. You can ping this address to send traffic to all nodes on the link. Link-scope multicast addresses (which start with ff02::/8) must be specified with a scope identifier, as for a link-local address.

```
[user@host ~]$ ping6 ff02::1%ens3
PING ff02::1%ens3(ff02::1) 56 data bytes
64 bytes from fe80::211:22ff:feaa:bbcc: icmp_seq=1 ttl=64 time=0.072 ms
64 bytes from fe80::200:aaff:fe33:2211: icmp_seq=1 ttl=64 time=102 ms (DUP!)
64 bytes from fe80::bcd:efff:fea1:b2c3: icmp_seq=1 ttl=64 time=103 ms (DUP!)
64 bytes from fe80::211:22ff:feaa:bbcc: icmp_seq=2 ttl=64 time=0.079 ms
...output omitted...
```

## Important

The previous table lists network address allocations that are reserved for specific purposes. These allocations might consist of many networks. IPv6 networks are allocated from the global unicast and link-local unicast address spaces that have a standard /64 network mask.


## IPv6 Address Configuration

IPv4 has two ways to configure addresses on network interfaces. The administrator can manually configure network addresses on interfaces, or addresses can be configured dynamically with DHCP. 

IPv6 supports manual configuration, and two methods of dynamic configuration, one of which is DHCPv6.

You can select interface IDs for static IPv6 addresses, similar to IPv4. In IPv4, two addresses on a network cannot be used: the lowest address, which is the network address; and the highest address, which is the broadcast address. In IPv6, two interface IDs are reserved, and cannot be used as normal host interface addresses:

* The all-zeros identifier 0000:0000:0000:0000 ("subnet router anycast") that all routers on the link use. For example, on the 2001:db8::/64 network, the anycast address is 2001:db8::.

* The identifiers fdff:ffff:ffff:ff80 through fdff:ffff:ffff:ffff.

DHCPv6 lease negotiations work differently from IPv4 DHCP, because DHCPv6 has no broadcast address. A host sends a DHCPv6 request from a link-local address to port 547/UDP on the dedicated ff02::1:2 all-dhcp-servers link-local multicast group. A listening DHCPv6 server can choose to reply with appropriate information to port 546/UDP on the client's provided link-local address.

The dhcp package in Red Hat Enterprise Linux 9 provides support for a DHCPv6 server.


In addition to DHCPv6, IPv6 also supports another dynamic configuration method, which is called Stateless Address Autoconfiguration (SLAAC). To use SLAAC, a host configures its interface with a link-local fe80::/64 address, and sends a "router solicitation" to the ff02::2 all-routers link-local multicast group. An IPv6 router on the local link responds to the host's link-local address with the subnet's previously configured network prefix and other relevant information. The host uses the provided network prefix with an interface ID that is constructed the same as for link-local addresses. The router periodically sends multicast updates (router advertisements) to confirm or to update the provided network information.

With the radvd package in Red Hat Enterprise Linux 9, a Red Hat Enterprise Linux based IPv6 router can provide SLAAC through router advertisements.


## Hostnames and IP Addresses

IP addresses are not human-friendly in daily use. Users generally prefer to work with hostnames rather than with number strings. Linux has name resolution mechanisms to map a hostname to an IP address.

One method is to create static entries for each hostname in each system's /etc/hosts file. With this method, you must manually update each server's copy of the hosts file.

When configured, you can look up the address for a hostname (or a hostname from an address) by using the Domain Name System (DNS) network service. DNS is a distributed network of servers that provides name resolution mappings. For name resolution to work, a host must be configured to know where to contact a nameserver. The nameserver does not need to be on the same subnet, but the host must be able to reach it. A nameserver configuration is typically obtained through DHCP or by creating static address settings in the /etc/resolv.conf file. Later sections of this chapter discuss how to configure name resolution.

# Validate Network Configuration

Test and inspect the current network configuration with command-line utilities.

## Gather Network Interface Information

The ip link command lists all available network interfaces on your system. In the following example, the server has three network interfaces: lo, which is the loopback device that is connected to the server itself, and two Ethernet interfaces, ens3 and ens4.

```
[user@host ~]$ ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:00:0a brd ff:ff:ff:ff:ff:ff
3: ens4: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq state UP mode DEFAULT group default qlen 1000
    link/ether 52:54:00:00:00:1e brd ff:ff:ff:ff:ff:ff
```

To configure a network interface correctly, you must know which interface is connected to which network. Often, you can obtain the MAC address of the interface that is connected to each network, either because it is physically printed on the card or server, or because it is a virtual machine and you know how it is configured. 

The MAC address of the device is listed after link/ether for each interface. So you know that the network card with the MAC address 52:54:00:00:00:0a is the network interface ens3.

## Display IP Addresses

Use the ip command to view device and address information. A single network interface can have multiple IPv4 or IPv6 addresses.

```
[user@host ~]$ ip addr show ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000  [1]
    link/ether 52:54:00:00:00:0b brd ff:ff:ff:ff:ff:ff  [2]
    inet 192.0.2.2/24 brd 192.0.2.255 scope global ens3  [3]
       valid_lft forever preferred_lft forever
    inet6 2001:db8:0:1:5054:ff:fe00:b/64 scope global  [4]
       valid_lft forever preferred_lft forever
    inet6 fe80::5054:ff:fe00:b/64 scope link  [5]
       valid_lft forever preferred_lft forever
```

1. An active interface is UP.
1. The link/ether string specifies the hardware (MAC) address of the device.
1. The inet string shows an IPv4 address, its network prefix length, and scope.
1. The inet6 string shows an IPv6 address, its network prefix length, and scope. This address is of global scope and is normally used.
1. This inet6 string shows that the interface has an IPv6 address of link scope that can be used only for communication on the local Ethernet link.

## Display Performance Statistics

The ip command can also show statistics about network performance. Counters for each network interface can identify the presence of network issues. The counters record statistics, such as for the number of received (RX) and transmitted (TX) packets, packet errors, and dropped packets.

```
[user@host ~]$ ip -s link show ens3
2: ens3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP qlen 1000
link/ether 52:54:00:00:00:0a brd ff:ff:ff:ff:ff:ff
    RX: bytes  packets  errors  dropped overrun mcast
    269850     2931     0       0       0       0
    TX: bytes  packets  errors  dropped carrier collsns
    300556     3250     0       0       0       0
```

## Verify Connectivity Between Hosts

The ping command tests connectivity. 

```
[user@host ~]$ ping -c3 192.0.2.254
PING 192.0.2.1 (192.0.2.254) 56(84) bytes of data.
64 bytes from 192.0.2.254: icmp_seq=1 ttl=64 time=4.33 ms
64 bytes from 192.0.2.254: icmp_seq=2 ttl=64 time=3.48 ms
64 bytes from 192.0.2.254: icmp_seq=3 ttl=64 time=6.83 ms

--- 192.0.2.254 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2003ms
rtt min/avg/max/mdev = 3.485/4.885/6.837/1.424 ms
```

The ping6 command is the IPv6 version of the ping command in Red Hat Enterprise Linux. 

```
[user@host ~]$ ping6 2001:db8:0:1::1
PING 2001:db8:0:1::1(2001:db8:0:1::1) 56 data bytes
64 bytes from 2001:db8:0:1::1: icmp_seq=1 ttl=64 time=18.4 ms
64 bytes from 2001:db8:0:1::1: icmp_seq=2 ttl=64 time=0.178 ms
64 bytes from 2001:db8:0:1::1: icmp_seq=3 ttl=64 time=0.180 ms
​^C
--- 2001:db8:0:1::1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2001ms
rtt min/avg/max/mdev = 0.178/6.272/18.458/8.616 ms
[user@host ~]$
```

When you ping the link-local addresses and the link-local all-nodes multicast group (ff02::1), the network interface to use must be specified explicitly with a scope zone identifier (such as ff02::1%ens3). If this network interface is omitted, then the connect: Invalid argument error is displayed.

You can use the ping6 ff02::1 command to find other IPv6 nodes on the local network.

```

[user@host ~]$ ping6 ff02::1%ens4
PING ff02::1%ens4(ff02::1) 56 data bytes
64 bytes from fe80::78cf:7fff:fed2:f97b: icmp_seq=1 ttl=64 time=22.7 ms
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=1 ttl=64 time=30.1 ms (DUP!)
64 bytes from fe80::78cf:7fff:fed2:f97b: icmp_seq=2 ttl=64 time=0.183 ms
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=2 ttl=64 time=0.231 ms (DUP!)
​^C
--- ff02::1%ens4 ping statistics ---
2 packets transmitted, 2 received, +2 duplicates, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.183/13.320/30.158/13.374 ms
[user@host ~]$
```

```
[user@host ~]$ ping6 -c 1 fe80::f482:dbff:fe25:6a9f%ens4
PING fe80::f482:dbff:fe25:6a9f%ens4(fe80::f482:dbff:fe25:6a9f) 56 data bytes
64 bytes from fe80::f482:dbff:fe25:6a9f: icmp_seq=1 ttl=64 time=22.9 ms

--- fe80::f482:dbff:fe25:6a9f%ens4 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 22.903/22.903/22.903/0.000 ms
```

Other hosts on the same link can use IPv6 link-local addresses, like normal addresses.

```
[user@host ~]$ ssh fe80::f482:dbff:fe25:6a9f%ens4
user@fe80::f482:dbff:fe25:6a9f%ens4's password:
Last login: Thu Jun  5 15:20:10 2014 from host.example.com
[user@server ~]$
```

## Troubleshoot Router Issues

## Describe the Routing Table

Use the ip command route option to show routing information.

All packets that are destined for the 10.0.0.0/8 network are sent directly to the destination through the ens4 device. All packets that are destined for the 192.0.2.0/24 network are sent directly to the destination through the ens3 device. All other packets are sent to the default router at 192.0.2.254, and also through device ens3.

```
[user@host ~]$ ip route
default via 192.0.2.254 dev ens3 proto static metric 1024
192.0.2.0/24 dev ens3 proto kernel scope link src 192.0.2.2
10.0.0.0/8 dev ens4 proto kernel scope link src 10.0.0.11
```

Use the ip command -6 option to show the IPv6 routing table.

```
[user@host ~]$ ip -6 route
unreachable ::/96 dev lo  metric 1024  error -101
unreachable ::ffff:0.0.0.0/96 dev lo  metric 1024  error -101
2001:db8:0:1::/64 dev ens3  proto kernel  metric 256
unreachable 2002:a00::/24 dev lo  metric 1024  error -101
unreachable 2002:7f00::/24 dev lo  metric 1024  error -101
unreachable 2002:a9fe::/32 dev lo  metric 1024  error -101
unreachable 2002:ac10::/28 dev lo  metric 1024  error -101
unreachable 2002:c0a8::/32 dev lo  metric 1024  error -101
unreachable 2002:e000::/19 dev lo  metric 1024  error -101
unreachable 3ffe:ffff::/32 dev lo  metric 1024  error -101
fe80::/64 dev ens3  proto kernel  metric 256
default via 2001:db8:0:1::ffff dev ens3  proto static  metric 1024
```

1. The 2001:db8:0:1::/64 network uses the ens3 interface (which presumably has an address on that network).

1. The fe80::/64 network uses the ens3 interface, for the link-local address. On a system with multiple interfaces, a route to the fe80::/64 network exists in each interface for each link-local address.

1. The default route to all networks on the IPv6 Internet (the ::/0 network) uses the router at the 2001:db8:0:1::ffff network and it is reachable with the ens3 device.


## Trace Traffic Routes

To trace the network traffic path to reach a remote host through multiple routers, use either the traceroute or the tracepath command. These commands can identify issues with one of your routers or an intermediate router. Both commands use UDP packets to trace a path by default; however, many networks block UDP and ICMP traffic. 

The traceroute command has options to trace the path with UDP (default), ICMP (-I), or TCP (-T) packets. Typically, the traceroute command is not installed by default.

Each line in the output of the tracepath command represents a router or hop that the packet passes through between the source and the final destination. The command outputs information for each hop as it becomes available, including the round trip timing (RTT) and any changes in the maximum transmission unit (MTU) size. The asymm indication means that the traffic that reached the router returned from that router by different (asymmetric) routes. These routers here are for outbound traffic, not for return traffic.

```
[user@host ~]$ tracepath access.redhat.com
...output omitted...
 4:  71-32-28-145.rcmt.qwest.net                          48.853ms asymm  5
 5:  dcp-brdr-04.inet.qwest.net                          100.732ms asymm  7
 6:  206.111.0.153.ptr.us.xo.net                          96.245ms asymm  7
 7:  207.88.14.162.ptr.us.xo.net                          85.270ms asymm  8
 8:  ae1d0.cir1.atlanta6-ga.us.xo.net                     64.160ms asymm  7
 9:  216.156.108.98.ptr.us.xo.net                        108.652ms
10:  bu-ether13.atlngamq46w-bcr00.tbone.rr.com           107.286ms asymm 12
...output omitted...
```

The tracepath6 and traceroute -6 commands are the equivalent IPv6 commands to the tracepath and traceroute commands.

```
[user@host ~]$ tracepath6 2001:db8:0:2::451
 1?: [LOCALHOST]                        0.091ms pmtu 1500
 1:  2001:db8:0:1::ba                   0.214ms
 2:  2001:db8:0:1::1                    0.512ms
 3:  2001:db8:0:2::451                  0.559ms reached
     Resume: pmtu 1500 hops 3 back 3
```


## Troubleshoot Port and Service Issues

TCP services use sockets as endpoints for communication, and are composed of an IP address, protocol, and port number. Services typically listen on standard ports, whereas clients use a random available port. Well-known names for standard ports are listed in the /etc/services file.

The ss command is used to display socket statistics. The ss command replaces the earlier netstat tool, from the net-tools package, which might be more familiar to some system administrators but is not always installed.

```
[user@host ~]$ ss -ta
State      Recv-Q Send-Q      Local Address:Port          Peer Address:Port
LISTEN     0      128                     *:sunrpc                   *:*
LISTEN     0      128                     *:ssh                      *:*  [1]
LISTEN     0      100             127.0.0.1:smtp                      :   [2]
LISTEN     0      128                     *:36889                    *:*
ESTAB      0      0           172.25.250.10:ssh         172.25.254.254:59392 [3]
LISTEN     0      128                    [::]:sunrpc                  [::]:*
LISTEN     0      128                    [::]:ssh                     [::]:* [4]
LISTEN     0      100                   [::1]:smtp                    [::]:* [5]
LISTEN     0      128                    [::]:34946                   [::]:*
```

1. *:ssh : The port that is used for SSH is listening on all IPv4 addresses. The asterisk (*) character represents all when referencing IPv4 addresses or ports.

1. 127.0.0.1:smtp : The port that is used for SMTP is listening on the 127.0.0.1 IPv4 loopback interface.

1. 172.25.250.10:ssh : The established SSH connection is on the 172.25.250.10 interface and originates from a system with an address of 172.25.254.254.

1. ::ssh : The port that is used for SSH is listening on all IPv6 addresses. The double colon (::) syntax represents all IPv6 interfaces.

1. ::1:smtp : The port that is used for SMTP is listening on the ::1 IPv6 loopback interface.


## Options for ss and netstat


<!--StartFragment-->
Option | Description
-- | --
-n | Show numbers instead of names for interfaces and ports.
-t | Show TCP sockets.
-u | Show UDP sockets.
-l | Show only listening sockets.
-a | Show all (listening and established) sockets.
-p | Show the process that uses the sockets.
-A inet | Display active connections (but not listening sockets) for the inet address family. That is, ignore local UNIX domain sockets. For the ss command, both IPv4 and IPv6 connections are displayed. For the netstat command, only IPv4 connections are displayed. (The netstat -A inet6 command displays IPv6 connections, and the netstat -46 command displays IPv4 and IPv6 at the same time.)

<!--EndFragment-->

## Configure Networking from the Command Line

Manage network settings and devices with the nmcli command.

## Describe the NetworkManager Service

The NetworkManager service monitors and manages a system's network settings. In the GNOME graphical environment, a Notification Area applet displays network configuration and status information that is received from the NetworkManager daemon. 

You can interact with the NetworkManager service via the command line or with graphical tools. Service configuration files are stored in the /etc/NetworkManager/system-connections/ directory.

The NetworkManager service manages network devices and connections. A device is a physical or virtual network interface that provides for network traffic. A connection has related configuration settings for a single network device. A connection can also be known as a network profile. Each connection must have a unique name or ID, which can match the device name that it configures.

A single device can have multiple connection configurations and switch between them, but only one connection can be active per device. For example, a laptop wireless device might configure a fixed IP address for use at a secure work site in a connection, but might configure a second connection with an automated address and a virtual private network (VPN) to access the same company network from home.

## Important

Starting in Red Hat Enterprise Linux 8, ifcfg format configuration files and the /etc/sysconfig/network-scripts/ directory are deprecated. NetworkManager now uses an INI-style key file format, which is a key-value pair structure to organize properties. NetworkManager stores network profiles in the /etc/NetworkManager/system-connections/ directory. For compatibility with earlier versions, ifcfg format connections in the /etc/sysconfig/network-scripts/ directory are still recognized and loaded.

## View Network Information

nmcli utility to create and edit connection files from the command line. The nmcli device status command displays the status of all network devices

```
[user@host ~]$ nmcli dev status
DEVICE  TYPE      STATE         CONNECTION
eno1    ethernet  connected     eno1
ens3    ethernet  connected     static-ens3
eno2    ethernet  disconnected  --
lo      loopback  unmanaged     --
```

The nmcli connection show command displays a list of all connections. Use the --active option to list only active connections.
```
[user@host ~]$ nmcli con show
NAME         UUID                                  TYPE            DEVICE
eno2         ff9f7d69-db83-4fed-9f32-939f8b5f81cd  802-3-ethernet  --
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  ens3
eno1         87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  eno1
```

```
[user@host ~]$ nmcli con show --active
NAME         UUID                                  TYPE            DEVICE
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  ens3
eno1         87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  eno1
```

## Note

You can abbreviate nmcli objects and actions. For example, you can abbreviate nmcli device disconnect as nmcli dev dis, and abbreviate nmcli connection modify as nmcli con mod. The abbreviation can be as short as a single letter, provided that it uses enough characters to uniquely identify the object to manage.


## Add a Network Connection

Use the nmcli connection add command to add network connections. The data for the added network connection is stored in the /etc/NetworkManager/system-connections/ directory as a file with a .nmconnection suffix.

example with eno2 network interface

```
[root@host ~]# nmcli con add con-name eno2 \
type ethernet ifname eno2
Connection 'eno2' (8159b66b-3c36-402f-aa4c-2ea933c7a5ce) successfully added
```

The next example creates an eno3 connection of the ethernet type for the eno3 network interface with a static IPv4 network setting. This command configures the 192.168.0.5 IP address with a network prefix of /24 and a network gateway of 192.168.0.254. The nmcli connection add command fails if the connection name that you try to add exists.

```
[root@host ~]# nmcli con add con-name eno3 type ethernet ifname eno3 \
ipv4.method manual ipv4.addresses 192.168.0.5/24 ipv4.gateway 192.168.0.254
```


The next example creates an eno4 connection for the eno4 device with static IPv6 and IPv4 addresses. This command configures the 2001:db8:0:1::c000:207 IPv6 address with the /64 network prefix and the 2001:db8:0:1::1 address as the default gateway. The command also configures the 192.0.2.7 IPv4 address with the /24 network prefix and the 192.0.2.1 address as the default gateway.
```
[root@host ~]# nmcli con add con-name eno4 type ethernet ifname eno4 \
ipv6.addresses 2001:db8:0:1::c000:207/64 ipv6.gateway 2001:db8:0:1::1 \
ipv6.method manual ipv4.addresses 192.0.2.7/24 ipv4.gateway 192.0.2.1 \
ipv4.method manual
```

## Manage Network Connections

The nmcli connection up command activates a network connection on the device that it is bound to. Activating a network connection requires the connection name, not the device name

```
[user@host ~]$ nmcli con show
NAME         UUID                                  TYPE            DEVICE
static-ens3  72ca57a2-f780-40da-b146-99f71c431e2b  802-3-ethernet  --
static-ens5  87b53c56-1f5d-4a29-a869-8a7bdaf56dfa  802-3-ethernet  --
[root@host ~]# nmcli con up static-ens3
Connection successfully activated (D-Bus active path: /org/freedesktop/NetworkManager/ActiveConnection/2)
```

nmcli device disconnect command disconnects the network device and brings down the connection.

```
[root@host ~]# nmcli dev disconnect ens3
```

## Important

Use nmcli device disconnect to stop traffic on a network interface and deactivate the connection.

Because most connections enable the autoconnect parameter, the nmcli connection down command is ineffective for stopping traffic. Although the connection deactivates, autoconnect immediately reactivates the connection if the device is up and available. Autoconnect is a desired behavior, because it maintains connections through temporary network outages.

By disconnecting the device under the connection, the connection is forced to be down until the device is connected again.

## Update Network Connection Settings

NetworkManager service connections have two setting types. Static connection properties are configured by the administrator and stored in the /etc/NetworkManager/system-connections/*.nmconnection configuration files. Dynamic connection properties are requested from a DHCP server and are not stored persistently.

To list the current settings for a connection, use the nmcli connection show command. Settings in lowercase are static properties that the administrator can change. Settings in uppercase are active settings in temporary use for this connection instance.

```
[root@host ~]# nmcli con show static-ens3
connection.id:                          static-ens3
connection.uuid:                        87b53c56-1f5d-4a29-a869-8a7bdaf56dfa
connection.interface-name:              --
connection.type:                        802-3-ethernet
connection.autoconnect:                 yes
connection.timestamp:                   1401803453
connection.read-only:                   no
---etc---
```

Use the nmcli connection modify command to update connection settings. These changes are saved in the /etc/NetworkManager/system-connections/name.nmconnection file. Consult the nm-settings(5) man page for the available settings.


command to update the static-ens3 connection to set the 192.0.2.2/24 IPv4 address and the 192.0.2.254 default gateway. 

Use the nmcli command connection.autoconnect parameter to automatically enable or disable the connection at system boot.

```
[root@host ~]# nmcli con mod static-ens3 ipv4.addresses 192.0.2.2/24 \
ipv4.gateway 192.0.2.254 connection.autoconnect yes
```


update the static-ens3 connection to set the 2001:db8:0:1::a00:1/64 IPv6 address and the 2001:db8:0:1::1 default gateway

```
[root@host ~]# nmcli con mod static-ens3 ipv6.addresses 2001:db8:0:1::a00:1/64 \
ipv6.gateway 2001:db8:0:1::1
```

## Important

To change a DHCP connection configuration to be static, update the ipv4.method setting from auto or dhcp to manual. For an IPv6 connection, update the ipv6.method setting. If the method is not set correctly, then the connection might hang or be incomplete when activated, or it might obtain an address from DHCP or SLAAC in addition to the configured static address.

## Update Network Connection Settings

Some settings can have multiple values. A specific value can be added to the list or deleted from the connection settings by adding a plus (+) or minus (-) symbol to the start of the setting name. If a plus or minus is not included, then the specified value replaces the setting's current list. The following example adds the 2.2.2.2 DNS server to the static-ens3 connection.

```
[root@host ~]# nmcli con mod static-ens3 +ipv4.dns 2.2.2.2
```

You can also modify network profiles by editing the connection's configuration file in /etc/NetworkManager/system-connections/. Whereas nmcli commands communicate directly with NetworkManager to implement modifications immediately, connection file edits are not implemented until NetworkManager is asked to reload the configuration file. 

With manual editing, you can create complex configurations in steps, and then load the final configuration when ready. The following example loads all connection profiles.

```
[root@host ~]# nmcli con reload
```

next example loads only the eno2 connection profile at /etc/NetworkManager/system-connections/eno2.nmconnection.

```
[root@host ~]# nmcli con reload eno2
```

## Delete a Network Connection

nmcli connection delete command deletes a connection from the system. This command disconnects the device and removes the connection configuration file.

```
[root@host ~]# nmcli con del static-ens3
```

## Permissions to Modify NetworkManager Settings

The root user can use the nmcli command to change the network configuration.

Non-privileged users that are logged in on the physical or virtual console can also make most network configuration changes. If a person is on the system's console, then the system is likely being used as a workstation or laptop where the user needs to configure, activate, and deactivate connections. Non-privileged users that log in with ssh must switch to the root user to change network settings.

Use the nmcli general permissions command to view your current permissions. The following example lists the root user's NetworkManager permissions.

```
[root@host ~]# nmcli gen permissions
PERMISSION                                                        VALUE
--etc--
```

## Useful NetworkManager Commands

<!--StartFragment-->
Command | Purpose
-- | --
nmcli dev status | Show the NetworkManager status of all network interfaces.
nmcli con show | List all connections.
nmcli con show name | List the current settings for the connection name.
nmcli con add con-name name | Add and name a new connection profile.
nmcli con mod name | Modify the connection name.
nmcli con reload | Reload the configuration files, after manual file editing.
nmcli con up name | Activate the connection name.
nmcli dev dis dev | Disconnect the interface, which also deactivates the current connection.
nmcli con del name | Delete the specified connection and its configuration file.

<!--EndFragment-->

## Edit Network Configuration Files

Modify network configuration by editing configuration files.

## Connection Configuration Files

Starting with Red Hat Enterprise Linux 8, network configurations are stored in the /etc/NetworkManager/system-connections/ directory. This configuration location uses the key file format instead of the ifcfg format. 

However, the previously stored configurations at /etc/sysconfig/network-scripts/ continue to work. The /etc/NetworkManager/system-connections/ directory stores any changes with the nmcli con mod name command.

## Key File Format

The NetworkManager uses the INI-style key format for storing network connection profiles. The key-value pairs store configurations as sections (groups). Each configuration key/value pair in the section is one of the listed properties in the settings specification. This configuration file stores most of the settings in the same format as the INI-style format. For example, writing IP addresses as 192.168.0.1/24 is easier to read than as integer arrays.

Although the recommended way to manage profiles is with the nmcli command, users might still manually create or modify the configuration files. After editing the configuration file, run the nmcli con reload command to inform NetworkManager about these changes.

## Comparison of NetworkManager Settings and Key File Format File

<!--StartFragment-->
nmcli con mod | *.nmconnection file | Effect
-- | -- | --
ipv4.method manual | [ipv4]method=manual | Configure IPv4 addresses statically.
ipv4.method auto | [ipv4]method=auto | Look for configuration settings from a DHCPv4 server. It shows static addresses only when it has information from DHCPv4.
ipv4.addresses 192.0.2.1/24 | [ipv4]address1=192.0.2.1/24 | Set a static IPv4 address and network prefix. For more than one connection address, the address2 key defines the second address, and the address3 key defines the third address.
ipv4.gateway 192.0.2.254 | [ipv4]gateway=192.0.2.254 | Set the default gateway.
ipv4.dns 8.8.8.8 | [ipv4]dns=8.8.8.8 | Modify /etc/resolv.conf to use this name server.
ipv4.dns-search example.com | [ipv4]dns-search=example.com | Modify /etc/resolv.conf to use this domain in the search directive.
ipv4.ignore-auto-dns true | [ipv4]ignore-auto-dns=true | Ignore DNS server information from the DHCP server.
ipv6.method manual | [ipv6]method=manual | Configure IPv6 addresses statically.
ipv6.method auto | [ipv6]method=auto | Configure network settings with SLAAC from router advertisements.
ipv6.method dhcp | [ipv6]method=dhcp | Configure network settings by using DHCPv6, but not by using SLAAC.
ipv6.addresses 2001:db8::a/64 | [ipv6]address1=2001:db8::a/64 | Set a static IPv6 address and network prefix. When using more than one address for a connection, the address2 key defines the second address, and the address3 key defines the third address.
ipv6.gateway 2001:db8::1 | [ipv6]gateway=2001:db8::1 | Set the default gateway.
ipv6.dns fde2:6494:1e09:2::d | [ipv6]dns=fde2:6494:1e09:2::d | Modify /etc/resolv.conf to use this name server. The same as IPv4.
ipv6.dns-search example.com | [ipv6]dns-search=example.com | Modify /etc/resolv.conf to use this domain in the search directive.
ipv6.ignore-auto-dns true | [ipv6]ignore-auto-dns=true | Ignore DNS server information from the DHCP server.
connection.autoconnect yes | [connection]autoconnect=true | Automatically activate this connection at boot.
connection.id ens3 | [connection]id=Main eth0 | The name of this connection.
connection.interface-name ens3 | [connection]interface-name=ens3 | The connection is bound to the network interface with this name.
802-3-ethernet.mac-address …​ | [802-3-ethernet]mac-address= | The connection is bound to the network interface with this MAC address.

<!--EndFragment-->

## Modify Network Configuration

You can also configure the network by directly editing the connection configuration files. Connection configuration files control the software interfaces for individual network devices. These files are usually called /etc/NetworkManager/system-connections/name.nmconnection, where name refers to the device's name or connection that the configuration file controls.

Depending on the purpose of the connection profile, NetworkManager uses the following directories to store the configuration files:

* The /etc/NetworkManager/system-connections/ directory stores persistent profiles that the user created and edited. NetworkManager copies them automatically to the /etc/NetworkManager/system-connections/ directory.

* The /run/NetworkManager/system-connections/ directory stores temporary profiles, which are automatically removed when you reboot the system.

* The /usr/lib/NetworkManager/system-connections/ directory stores predeployed immutable profiles. When you edit such a profile with the NetworkManager API, NetworkManager copies this profile to either the persistent or the temporary storage.

Sample configuration file content for static IPv4 configuration:

```
[connection]
id=Main eth0
uuid=27afa607-ee36-43f0-b8c3-9d245cdc4bb3
type=802-3-ethernet
autoconnect=true

[ipv4]
method=manual

[802-3-ethernet]
mac-address=00:23:5a:47:1f:71
```

## IPv4 Configuration Options for Key File Format

<!--StartFragment-->
Static | Dynamic | Either
-- | -- | --
[ipv4]address1=172.25.0.10/24gateway=172.25.0.254dns=172.25.254.254 | method=auto | [connection]interface-name=ens3id=Main eth0autoconnect=trueuuid=f3e8(…​)ad3etype=ethernet

<!--EndFragment-->

After you modify the configuration files, run the nmcli con reload command so that NetworkManager loads the configuration changes. If the autoconnect variable is set to false in the connection profile, then activate the connection manually.
```
[root@host ~]# nmcli con reload
[root@host ~]# nmcli con up "static-ens3"
```

## Configure Hostnames and Name Resolution

Configure a server's static hostname and its name resolution and test the results

## Update the System Hostname

hostname command displays or temporarily modifies the system's fully qualified hostname.
```
[root@host ~]# hostname
host.example.com
```

Specify a static hostname in the /etc/hostname file. Use the hostnamectl command to modify this file, and view the system's fully qualified hostname. If this file does not exist, then the hostname is set by a reverse DNS query when an IP address is assigned to the interface.
```
[root@host ~]# hostnamectl hostname host.example.com
[root@host ~]# hostnamectl status
   Static hostname: host.example.com
         Icon name: computer-vm
           Chassis: vm ðŸ–´
        Machine ID: ace63d6701c2489ab9c0960c0f1afe1d
           Boot ID: 0edf5ba1830c48adbd6babfa08f0b867
    Virtualization: kvm
  Operating System: Red Hat Enterprise Linux 9.0 (Plow)
       CPE OS Name: cpe:/o:redhat:enterprise_linux:9::baseos
            Kernel: Linux 5.14.0-70.13.1.el9_0.x86_64
      Architecture: x86-64
   Hardware Vendor: Red Hat
    Hardware Model: OpenStack Compute
[root@host ~]# cat /etc/hostname
host.example.com
```

## Important

In RedÂ Hat Enterprise LinuxÂ 7 and later versions, the static hostname is stored in the /etc/hostname file. RedÂ Hat Enterprise LinuxÂ 6 and earlier versions store the hostname as a variable in the /etc/sysconfig/network file.

## Configure Name Resolution

The stub resolver converts hostnames to IP addresses or the reverse. It determines where to look based on the configuration of the /etc/nsswitch.conf file. By default, it attempts to resolve the query by first using the /etc/hosts file.
```
[root@host ~]# cat /etc/hosts
127.0.0.1       localhost localhost.localdomain localhost4 localhost4.localdomain4
::1             localhost localhost.localdomain localhost6 localhost6.localdomain6
172.25.254.254 classroom.example.com
172.25.254.254 content.example.com
```

The getent hosts hostname command tests hostname resolution based on the configuration in the /etc/nsswitch.conf file. Under the default configuration, the command starts by checking the /etc/hosts file. 

If an entry is not found in the /etc/hosts file, then the stub resolver uses a DNS name server to look up the hostname. The /etc/resolv.conf file controls how this DNS query is performed:

* search : A list of domain names to try with a short hostname. Either search or domain should be set in the same file; if they are both set, then only the last entry takes effect. See resolv.conf(5) for details.

* nameserver : The IP address of a name server to query. Up to three name server directives can be given to provide backups if one name server is down.

```
[root@host ~]# cat /etc/resolv.conf
# Generated by NetworkManager
domain example.com
search example.com
nameserver 172.25.254.254
```

NetworkManager uses DNS settings in the connection configuration files to update the /etc/resolv.conf file. Use the nmcli command to modify the connections.
```
[root@host ~]# nmcli con mod ID ipv4.dns IP
[root@host ~]# nmcli con down ID
[root@host ~]# nmcli con up ID
[root@host ~]# cat /etc/NetworkManager/system-connections/ID
...output omitted...
[ipv4]
...output omitted...
dns=8.8.8.8;
...output omitted...
```

The default behavior of the nmcli con mod ID ipv4.dns IP command is to replace any previous DNS settings with the new IP list that is provided. A plus (+) or minus (-) character in front of the nmcli command ipv4.dns option adds or removes an individual entry, respectively.
```
[root@host ~]# nmcli con mod ID +ipv4.dns IP

```

In the following example, add the DNS server with an IPv6 IP address of 2001:4860:4860::8888 to the list of name servers on the static-ens3 connection.
```
[root@host ~]# nmcli con mod static-ens3 +ipv6.dns 2001:4860:4860::8888
```

## Note

Static IPv4 and IPv6 DNS settings become nameserver directives in /etc/resolv.conf. On a dual-stack system, keep listed at least one IPv4-reachable and an IPv6 name server (assuming a dual-stack system), in the event of networking issues with either stack.

## Test DNS Name Resolution

The host HOSTNAME command can test DNS server connectivity.

```
[root@host ~]# host servera.lab.example.com
servera.lab.example.com has address 172.25.250.10

[root@host ~]# host 172.25.250.10
10.250.25.172.in-addr.arpa domain name pointer servera.lab.example.com.
```

## Important

DHCP automatically rewrites the /etc/resolv.conf file when interfaces are started, unless you specify ignore-auto-dns = yes in the relevant interface configuration file in the /etc/NetworkManager/system-connections/ directory.

Set this entry by using the nmcli command.

```
[root@host ~]# nmcli con mod "static-ens3" ipv4.ignore-auto-dns yes
```

Use the dig HOSTNAME command to test DNS server connectivity.

```
[root@host ~]# dig servera.lab.example.com

; <<>> DiG 9.16.23-RH <<>> servera.lab.example.com
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 26621
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 1, ADDITIONAL: 2

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: 5df1b934c1dafb17384d979466685ea98912fd5cbfd21352 (good)
;; QUESTION SECTION:
;servera.lab.example.com.	IN	A

;; ANSWER SECTION:
servera.lab.example.com. 86400	IN	A	172.25.250.10
...output omitted...
```


Neither the host nor the dig commands view the configuration in the /etc/hosts file. To test the /etc/hosts file, use the getent hosts HOSTNAME command.
```
[root@host ~]# getent hosts servera.lab.example.com
172.25.250.10  servera.lab.example.com
```


# Chapter 12.  Install and Update Software Packages

Register a system by using your Red Hat account and assign it entitlements for software updates and support services provided by Red Hat.


## Setting System Purpose Attributes

System purpose is an optional tagging mechanism that helps to filter your inventory. You can set the following attributes and values by using the subscription-manager command:

Role

* Red Hat Enterprise Linux Server

* Red Hat Enterprise Linux Workstation

* Red Hat Enterprise Linux Compute Node

Service-Level Agreement

* Premium

* Standard

* Self-Support

Usage

* Production

* Development/Test

* Disaster Recovery

## Inspecting Identity Certificates

A registered system stores several certificates under the /etc/pki directory.

The /etc/pki/product-default certificates
* Identify the Red Hat products that are installed on the system.

The /etc/pki/consumer certificate and key pair
* Identifies the system.

The /etc/pki/entitlement certificate and key pair
* Authenticates the system to repositories.

You can use the rct cat-cert command to inspect the certificates in more detail:

```
[root@host ~]# rct cat-cert /etc/pki/product-default/479.pem

+-------------------------------------------+
	Product Certificate
+-------------------------------------------+

Certificate:
	Path: /etc/pki/product-default/479.pem
	Version: 1.0
	Serial: 12750047592154747826
	Start Date: 2023-01-18 17:26:16+00:00
	End Date: 2043-01-18 17:26:16+00:00

...output omitted...

Product:
	ID: 479
	Name: Red Hat Enterprise Linux for x86_64
	Version: 9.3
	Arch: x86_64
	Tags: rhel-9,rhel-9-x86_64
	Brand Type:
	Brand Name:
```


# Explain and Investigate RPM Software Packages

Explain how software is provided as RPM packages, and investigate the DNF and RPM installed system packages.

## Software Packages and RPM

The RPM Package Manager, which Red Hat originally developed, provides a standard way to package software for distribution. Managing software in the form of RPM packages is simpler than working with software that is extracted to a file system from an archive. 

With RPM packages, administrators can track which files the software package installs, which files the software package removes if you uninstall it, and it verifies that supporting packages are present when you install it. The local RPM database on your system stores the information about installed packages. Red Hat provides all software for Red Hat Enterprise Linux as an RPM package.

RPM package file names consist of four elements (plus the .rpm suffix): 
* name-version-release.architecture 

<img width="411" height="89" alt="image" src="https://github.com/user-attachments/assets/7bd82b3f-ca72-48e3-a9fa-22209feb260c" />

* NAME is one or more words to describe the contents (coreutils).

* VERSION is the version number of the original software (8.32).

* RELEASE is the release number of the package based on that version, and is set by the packager, who might not be the original software developer (31.el9).

* ARCH is the processor architecture that the package is compiled to run on. The x86_64 value indicates that this package is built for the 64-bit version of the x86 instruction set (as opposed to aarch64 for 64-bit ARM, and so on).

RPM packages are often downloaded from repositories. A repository is a central location for storing and maintaining RPM software packages.

You require only the package name to install RPM packages from repositories.

* If multiple versions exist, then the RPM Package Manager installs the package with the later version number.

* If multiple releases of a single version exist, then the RPM Package Manager installs the package with the later release number.

Each RPM package is an archive with the following components:

* The files that the package installs in your system.

* Information about the package (metadata), such as the name, version, release, and architecture; a summary and description of the package; whether it requires other packages to be installed; licensing; a package change log; and other details.

* Scripts that might run when you install, update, or remove the package. These scripts might also run when you install, update, or remove other packages.

Typically, software providers digitally sign RPM packages with GPG (GNU Privacy Guard) keys. (Red Hat digitally signs all packages that it releases.) 

The RPM system verifies package integrity by confirming that the package is signed with the appro

## Update Software with RPM Packages

Red Hat generates a complete RPM package to update software. An administrator who installs that package gets only the most recent version of the package. You do not need to install an earlier version of a package to patch it. To update software, RPM removes the earlier version of the package and installs the latest version. Updates usually retain configuration files, but the packager of the new version defines the exact behavior.

Typically, only one version of a package is installed at a time. If a package is built with non-conflicting file names, then you might install multiple versions. The kernel package is a an example of installing multiple package versions. Because you test a new kernel only by booting to that kernel, the package is designed to support installing multiple versions. If the new kernel fails to boot, then you can revert to the previous kernel.

## Examine RPM Packages

The rpm utility is a low-level tool that can retrieve information about the contents of package files and installed packages. By default, the tool gets information from a local database of installed packages. Use the rpm command -p option to get information about a downloaded but uninstalled package file. Use this option to inspect the package contents before installing.

Retrieve general information about installed packages:

* rpm -qa : List all installed packages.

* rpm -qf FILENAME : Determine which package provides FILENAME.
```
[user@host ~]$ rpm -qf /etc/yum.repos.d
redhat-release-9.1-1.0.el9.x86_64
```

Get information about specific packages:

* rpm -q : List the currently installed package version.
```
[user@host ~]$ rpm -q dnf
dnf-4.10.0-4.el9.noarch
```

* rpm -qi : Get detailed package information.

* rpm -ql : List the files that the package installs.

```
[user@host ~]$ rpm -ql dnf
/usr/bin/dnf
/usr/lib/systemd/system/dnf-makecache.service
/usr/lib/systemd/system/dnf-makecache.timer
/usr/share/bash-completion
/usr/share/bash-completion/completions
/usr/share/bash-completion/completions/dnf
...output omitted...
```

* rpm -qc : List only the configuration files that the package installs.
```
[user@host ~]$ rpm -qc openssh-clients
/etc/ssh/ssh_config
/etc/ssh/ssh_config.d/50-redhat.conf
```

* rpm -qd : List only the documentation files that the package installs.
```
[user@host ~]$ rpm -qd openssh-clients
/usr/share/man/man1/scp.1.gz
/usr/share/man/man1/sftp.1.gz
/usr/share/man/man1/ssh-add.1.gz
/usr/share/man/man1/ssh-agent.1.gz
...output omitted...
```

* rpm -q --scripts : List the shell scripts that run before or after you install or remove the package.
```
[user@host ~]$ rpm -q --scripts openssh-server
preinstall scriptlet (using /bin/sh):
getent group sshd >/dev/null || groupadd -g 74 -r sshd || :
getent passwd sshd >/dev/null || \
  useradd -c "Privilege-separated SSH" -u 74 -g sshd \
  -s /sbin/nologin -r -d /usr/share/empty.sshd sshd 2> /dev/null || :
postinstall scriptlet (using /bin/sh):

if [ $1 -eq 1 ] && [ -x "/usr/lib/systemd/systemd-update-helper" ]; then
    # Initial installation
    /usr/lib/systemd/systemd-update-helper install-system-units sshd.service sshd.socket || :
fi
...output omitted...
```

* rpm -q --changelog : List the change log information for the package.
```
[user@host ~]$ rpm -q --changelog audit
* Tue Feb 22 2022 Sergio Correia <scorreia@redhat.com> - 3.0.7-101
- Adjust sample-rules dir permissions
  Resolves: rhbz#2054432 - /usr/share/audit/sample-rules is no longer readable by non-root users

* Tue Jan 25 2022 Sergio Correia <scorreia@redhat.com> - 3.0.7-100
- New upstream release, 3.0.7
  Resolves: rhbz#2019929 - capability=unknown-capability(39) in audit messages
...output omitted...
```

Query local package files:

* rpm -qlp : List the files that the local package installs.

```
[user@host ~]$ ls -l podman-4.0.0-6.el9.x86_64.rpm
-rw-r--r--. 1 student student 13755101 Mar 22 11:35 podman-4.0.0-6.el9.x86_64.rpm2637-15.el9.x86_64.rpm
```

```
[user@host ~]$ rpm -qlp podman-4.0.0-6.el9.x86_64.rpm
/etc/cni/net.d
/etc/cni/net.d/87-podman-bridge.conflist
/usr/bin/podman
...output omitted...
```

## Install RPM Packages

Use the rpm command to install an RPM package that you downloaded to your local directory.

```
[root@host ~]# rpm -ivh podman-4.0.0-6.el9.x86_64.rpm
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Updating / installing...
        podman-2:4.0.0-6              ################################# [100%]
```

## Extracting RPM packages

Use the rpm2cpio command to extract files from an RPM package file without installing the package.

The rpm2cpio command converts an RPM package to a cpio archive. After the RPM package is converted to a cpio archive, the cpio command can extract a list of files.

Use the cpio command with the -i option to extract files from standard input. Use the -d option to create subdirectories as needed, starting in the current working directory. Use the -v option for verbose output.

```
[user@host tmp-extract]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -idv
./etc/httpd/conf
./etc/httpd/conf.d/autoindex.conf
./etc/httpd/conf.d/userdir.conf
./etc/httpd/conf.d/welcome.conf
./etc/httpd/conf.modules.d
./etc/httpd/conf.modules.d/00-base.conf
./etc/httpd/conf.modules.d/00-dav.conf
./etc/httpd/conf.modules.d/00-mpm.conf
./etc/httpd/conf.modules.d/00-optional.conf
./etc/httpd/conf.modules.d/00-proxy.conf
./etc/httpd/conf.modules.d/00-systemd.conf
./etc/httpd/conf.modules.d/01-cgi.conf
./etc/httpd/conf.modules.d/README
./etc/httpd/conf/httpd.conf
...output omitted...
9774 blocks
[user@host tmp-extract]$ ls -l
total 1552
drwxr-xr-x. 5 user user       55 Feb  3 15:06 etc
-rw-r--r--. 1 user user  1588633 Feb  3 15:06 httpd-2.4.51-7.el9_0.x86_64.rpm
drwxr-xr-x. 3 user user       19 Feb  3 15:06 run
drwxr-xr-x. 7 user user       70 Feb  3 15:06 usr
drwxr-xr-x. 5 user user       41 Feb  3 15:06 var
```

Extract individual files by specifying the path of the file:
```
[user@host ~]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -id "*/etc/httpd/conf/httpd.conf"
9774 blocks
[user@host ~]$ ls etc/httpd/conf/
httpd.conf
```

Use the rpm2cpio and cpio -t commands to list the files in an RPM package. Use the -v option of the cpio command for verbose output.
```
[student@servera ~]$ rpm2cpio httpd-2.4.51-7.el9_0.x86_64.rpm | cpio -tv
drwxr-xr-x   1 root     root            0 Mar 21  2022 ./etc/httpd/conf
-rw-r--r--   1 root     root         2893 Mar 21  2022 ./etc/httpd/conf.d/autoindex.conf
-rw-r--r--   1 root     root         1252 Mar 21  2022 ./etc/httpd/conf.d/userdir.conf
-rw-r--r--   1 root     root          653 Mar 21  2022 ./etc/httpd/conf.d/welcome.conf
drwxr-xr-x   1 root     root            0 Mar 21  2022 ./etc/httpd/conf.modules.d
-rw-r--r--   1 root     root         3372 Mar 21  2022 ./etc/httpd/conf.modules.d/00-base.conf
-rw-r--r--   1 root     root          139 Mar 21  2022 ./etc/httpd/conf.modules.d/00-dav.conf
-rw-r--r--   1 root     root          948 Mar 21  2022 ./etc/httpd/conf.modules.d/00-mpm.conf
-rw-r--r--   1 root     root          787 Mar 21  2022 ./etc/httpd/conf.modules.d/00-optional.conf
-rw-r--r--   1 root     root         1073 Mar 21  2022 ./etc/httpd/conf.modules.d/00-proxy.conf
-rw-r--r--   1 root     root           88 Mar 21  2022 ./etc/httpd/conf.modules.d/00-systemd.conf
-rw-r--r--   1 root     root          367 Mar 21  2022 ./etc/httpd/conf.modules.d/01-cgi.conf
-rw-r--r--   1 root     root          496 Mar 21  2022 ./etc/httpd/conf.modules.d/README
-rw-r--r--   1 root     root        12005 Mar 21  2022 ./etc/httpd/conf/httpd.conf
...output omitted...
9774 blocks
```

# Install and Update Software Packages with DNF

Find, install, and update software packages with the dnf command.

## Manage Software Packages with DNF

DNF (Dandified YUM) replaced YUM as the package manager in Red Hat Enterprise Linux 9. DNF commands are functionally the same as YUM commands. For compatibility, YUM commands still exist as symbolic links to DNF:

```
[user@host ~]$ ls -l /bin/ | grep yum | awk '{print $9 " " $10 " " $11}'
yum -> dnf-3
yum-builddep -> /usr/libexec/dnf-utils
yum-config-manager -> /usr/libexec/dnf-utils
yum-debug-dump -> /usr/libexec/dnf-utils
yum-debug-restore -> /usr/libexec/dnf-utils
yumdownloader -> /usr/libexec/dnf-utils
yum-groups-manager -> /usr/libexec/dnf-utils
```

In this course, you work with the dnf command. Some documentation might still refer to the yum command, but the files are the same linked command.

The low-level rpm command can be used to install packages, but it is not designed to work with package repositories or to resolve dependencies from multiple sources automatically.

DNF improves RPM-based software installation and updates. With the dnf command, you can install, update, remove, and get information about software packages and their dependencies. You can get a history of transactions and work with multiple Red Hat and third-party software repositories.

## Find Software with DNF

The dnf help command displays usage information. The dnf list command displays installed and available packages.
```
[user@host ~]$ dnf list 'http*'
Available Packages
http-parser.i686               2.9.4-6.el9    rhel-9.0-for-x86_64-appstream-rpms
http-parser.x86_64             2.9.4-6.el9    rhel-9.0-for-x86_64-appstream-rpms
httpcomponents-client.noarch   4.5.13-2.el9   rhel-9.0-for-x86_64-appstream-rpms
httpcomponents-core.noarch     4.4.13-6.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd.x86_64                   2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-devel.x86_64             2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-filesystem.noarch        2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-manual.noarch            2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
httpd-tools.x86_64             2.4.51-5.el9   rhel-9.0-for-x86_64-appstream-rpms
```
The dnf search KEYWORD command lists packages by keywords that are in the name and summary fields only. To search for packages with "web server" in their name, summary, and description fields, use search all:

```
[user@host ~]$ dnf search all 'web server'
================== Summary & Description Matched: web server ===================
nginx.x86_64 : A high performance web server and reverse proxy server
pcp-pmda-weblog.x86_64 : Performance Co-Pilot (PCP) metrics from web server logs
========================= Summary Matched: web server ==========================
libcurl.x86_64 : A library for getting files from web servers
libcurl.i686 : A library for getting files from web servers
======================= Description Matched: web server ========================
freeradius.x86_64 : High-performance and highly configurable free RADIUS server
git-instaweb.noarch : Repository browser in gitweb
http-parser.i686 : HTTP request/response parser for C
http-parser.x86_64 : HTTP request/response parser for C
httpd.x86_64 : Apache HTTP Server
mod_auth_openidc.x86_64 : OpenID Connect auth module for Apache HTTP Server
mod_jk.x86_64 : Tomcat mod_jk connector for Apache
mod_security.x86_64 : Security module for the Apache HTTP Server
varnish.i686 : High-performance HTTP accelerator
varnish.x86_64 : High-performance HTTP accelerator
...output omitted...
```

The dnf info PACKAGENAME command returns detailed information about a package, including the needed disk space for installation. For example, the following command retrieves information about the httpd package:

```
[user@host ~]$ dnf info httpd
Available Packages
Name         : httpd
Version      : 2.4.51
Release      : 5.el9
Architecture : x86_64
Size         : 1.5 M
Source       : httpd-2.4.51-5.el9.src.rpm
Repository   : rhel-9.0-for-x86_64-appstream-rpms
Summary      : Apache HTTP Server
URL          : https://httpd.apache.org/
License      : ASL 2.0
Description  : The Apache HTTP Server is a powerful, efficient, and extensible
             : web server.
```

The dnf provides PATHNAME command displays packages that match the specified path name (the path names often include wildcard characters). For example, the following command finds packages that provide the /var/www/html directory:
```
[user@host ~]$ dnf provides /var/www/html
httpd-filesystem-2.4.51-5.el9.noarch : The basic directory layout for the Apache HTTP Server
Repo        : rhel-9.0-for-x86_64-appstream-rpms
Matched from:
Filename    : /var/www/html
```

## Install and Remove Software with DNF

The dnf install PACKAGENAME command obtains and installs a software package, including any dependencies.

```
[root@host ~]# dnf install httpd
Dependencies resolved.
================================================================================
 Package          Arch   Version       Repository                          Size
================================================================================
```

The dnf update PACKAGENAME command obtains and installs a later version of the specified package, including any dependencies. Generally, the process tries to preserve configuration files in place, but in some cases, those files might be renamed if the packager considers that the earlier name will not work after the update. If no PACKAGENAME is specified, then it installs all relevant updates.


Use the dnf list kernel command to list all installed and available kernels. To view the currently running kernel, use the uname command. The uname command -r option shows only the kernel version and release, and the uname command -a option shows the kernel release and additional information.

```
[user@host ~]$ dnf list kernel
Installed Packages
kernel.x86_64                       5.14.0-70.el9                        @System
[user@host ~]$ uname -r
5.14.0-70.el9.x86_64
[user@host ~]$ uname -a
Linux workstation.lab.example.com 5.14.0-70.el9.x86_64 #1 SMP PREEMPT Thu Feb 24 19:11:22 EST 2022 x86_64 x86_64 x86_64 GNU/Linux
```

The dnf remove PACKAGENAME command removes an installed software package, including any supported packages.

## Install and Remove Groups of Software with DNF

The dnf command also has the concept of groups, which are collections of related software that are installed together.

In Red Hat Enterprise Linux 9, the dnf command can install two kinds of package groups. Regular groups are collections of packages. Environment groups are collections of regular groups. The packages or groups that these collections provide might be listed as mandatory (they must be installed if the group is installed), default (normally installed if the group is installed), or optional (not installed when the group is installed, unless specifically requested).

Similar to the dnf list command, the dnf group list command shows the names of installed and available groups.

```
[user@host ~]$ dnf group list
Available Environment Groups:
   Server with GUI
   Server
   Minimal Install
...output omitted...
Available Groups:
   Legacy UNIX Compatibility
   Console Internet Tools
   Container Management
...output omitted...
```

Some groups are normally installed through environment groups and are hidden by default. List these hidden groups with the dnf group list hidden command.

The dnf group info command displays information about a group. It includes a list of mandatory, default, and optional package names.

```
[user@host ~]$ dnf group info "RPM Development Tools"
Group: RPM Development Tools
 Description: Tools used for building RPMs, such as rpmbuild.
 Mandatory Packages:
   redhat-rpm-config
   rpm-build
 Default Packages:
   rpmdevtools
 Optional Packages:
   rpmlint
```

The dnf group install command installs a group that installs its mandatory and default packages and their dependent packages.
```
[root@host ~]# dnf group install "RPM Development Tools"
...output omitted...
Installing Groups:
 RPM Development Tools

Transaction Summary
================================================================================
Install  19 Packages

Total download size: 4.7 M
Installed size: 15 M
Is this ok [y/N]: y
...output omitted...
```

## View Transaction History

All installation and removal transactions are logged in the /var/log/dnf.rpm.log file.
```
[user@host ~]$ tail -5 /var/log/dnf.rpm.log
2022-03-23T16:46:43-0400 SUBDEBUG Installed: python-srpm-macros-3.9-52.el9.noarch
2022-03-23T16:46:43-0400 SUBDEBUG Installed: redhat-rpm-config-194-1.el9.noarch
2022-03-23T16:46:44-0400 SUBDEBUG Installed: elfutils-0.186-1.el9.x86_64
2022-03-23T16:46:44-0400 SUBDEBUG Installed: rpm-build-4.16.1.3-11.el9.x86_64
2022-03-23T16:46:44-0400 SUBDEBUG Installed: rpmdevtools-9.5-1.el9.noarch
```

The dnf history command displays a summary of installation and removal transactions.
```
[root@host ~]# dnf history
ID     | Command line              | Date and time    | Action(s)      | Altered
--------------------------------------------------------------------------------
     7 | group install RPM Develop | 2022-03-23 16:46 | Install        |   20
     6 | install httpd             | 2022-03-23 16:21 | Install        |   10 EE
     5 | history undo 4            | 2022-03-23 15:04 | Removed        |   20
     4 | group install RPM Develop | 2022-03-23 15:03 | Install        |   20
     3 |                           | 2022-03-04 03:36 | Install        |    5
     2 |                           | 2022-03-04 03:33 | Install        |  767 EE
     1 | -y install patch ansible- | 2022-03-04 03:31 | Install        |   80
```

The dnf history undo command reverses a transaction.
```
[root@host ~]# dnf history undo 6
...output omitted...
Removing:
 apr-util-openssl x86_64 1.6.1-20.el9 @rhel-9.0-for-x86_64-appstream-rpms  24 k
 httpd            x86_64 2.4.51-5.el9 @rhel-9.0-for-x86_64-appstream-rpms 4.7 M
...output omitted...
```

## Summary of DNF Commands

<!--StartFragment-->
Task: | Command:
-- | --
List installed and available packages by name. | dnf list [NAME-PATTERN]
List installed and available groups. | dnf group list
Search for a package by keyword. | dnf search KEYWORD
Show details of a package. | dnf info PACKAGENAME
Install a package. | dnf install PACKAGENAME
Install a package group. | dnf group install GROUPNAME
Update all packages. | dnf update
Remove a package. | dnf remove PACKAGENAME
Display transaction history. | dnf history

<!--EndFragment-->

## Manage Package Module Streams with DNF

Traditionally, managing alternative versions of an application's software package and its related packages meant maintaining different repositories for each version. For developers who wanted the latest version of an application and administrators who wanted the most stable version of the application, the resulting situation was tedious to manage. Red Hat simplifies this process by using a technology called modularity. With modularity, a single repository can host multiple versions of an application's package and its dependencies.

## Introduction to BaseOS and Application Stream

The BaseOS repository provides the core operating system content for Red Hat Enterprise Linux as RPM packages. BaseOS components have the same lifecycle as content in previous Red Hat Enterprise Linux releases. The Application Stream repository provides content with varying lifecycles as both modules and traditional packages.

Application Stream contains necessary parts of the system, as well as a wide range of applications that were previously available as part of Red Hat Software Collections and other products and programs. Each Application Stream has a lifecycle that is either the same as Red Hat Enterprise Linux 9 or shorter.


## Module Streams

Each module has one or more module streams, which hold different versions of the content. Each of the streams receives updates independently. Think of the module stream as a virtual repository in the Application Stream physical repository.

## Module Profiles

Each module can have one or more profiles. A profile is a list of packages that you can install together for a particular use case, such as for a server, client, development, minimal installation, or other.

Installing a module profile installs a particular set of packages from the module stream. You can subsequently install or uninstall packages normally. If you do not specify a profile, then the module installs its default profile.

## Manage Modules with DNF

Red Hat Enterprise Linux 9 supports modular features of Application Stream. To handle the modular content, you can use the dnf module command. Otherwise, the dnf command works with similar modules to regular packages.

* dnf module list : List the available modules with the module name, stream, profiles, and a summary.

* dnf module list module-name : List the module streams for a specific module and retrieve their status.

* dnf module info module-name : Display details of a module, including the available profiles and a list of the packages that the module installs. Running the dnf module info command without specifying a module stream lists the packages that are installed from the default profile and stream. Use the module-name:stream format to view a specific module stream. Add the --profile option to display information about packages that each of the module's profiles installed.

* dnf module provides package : Display which module provides a specific package.

# Enable DNF Software Repositories

Enable and disable server use of Red Hat or third-party DNF repositories.

## Enable Red Hat Software Repositories

Systems often have access to many Red Hat repositories. The dnf repolist all command lists all available repositories and their statuses:
```
[user@host ~]$ dnf repolist all
repo id                                repo name                status
rhel-9.0-for-x86_64-appstream-rpms     RHEL 9.0 AppStream       enabled
rhel-9.0-for-x86_64-baseos-rpms        RHEL 9.0 BaseOS          enabled
```

The dnf config-manager command can enable and disable repositories. For example, the following command enables the rhel-9-server-debug-rpms repository:
```
[user@host ~]$ dnf config-manager --enable rhel-9-server-debug-rpms
```

You can add a third-party repository in one of two ways. You can either create a .repo file in the /etc/yum.repos.d/ directory, or you can add a [repository] section to the /etc/dnf/dnf.conf file. Red Hat recommends using .repo files, and reserving the dnf.conf file for additional repository configurations. The dnf command searches both locations by default; however, the .repo files take precedence. A .repo file contains the URL of the repository, a name, whether to use GPG to verify the package signatures, and if so for the latter, the URL to point to the trusted GPG key.

## Add DNF Repositories

The dnf config-manager command can also add repositories to the machine. The following command creates a .repo file by using an existing repository's URL.

```
[user@host ~]$ dnf config-manager \
--add-repo="https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/"
Adding repo from: https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
```

The corresponding .repo file is visible in the /etc/yum.repos.d/ directory:
```
[user@host ~]$ cd /etc/yum.repos.d
[user@host yum.repos.d]$ cat \
dl.fedoraproject.org_pub_epel_9_Everything_x86_64_.repo
[dl.fedoraproject.org_pub_epel_9_Everything_x86_64_]
name=created by dnf config-manager from https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
baseurl=https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
enabled=1
```

The rpm command uses GPG keys to sign packages, and imports public keys to verify the integrity and authenticity of packages. The dnf command uses repository configuration files to provide the GPG public key locations, and imports the keys to verify the packages. Keys are stored in various locations on the remote repository site, such as http://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9. Administrators should download the key to a local file rather than for the dnf command to retrieve the key from an external source. For example, the following .repo file uses the gpgkey parameter to reference a local key:
```
[EPEL]
name=EPEL 9
baseurl=https://dl.fedoraproject.org/pub/epel/9/Everything/x86_64/
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-9
```

## RPM Configuration Packages for Local Repositories

Some repositories provide a configuration file and a GPG public key as part of an RPM package to simplify their installation. You can import the GPG public key by using the rpm --import command. The dnf install command can download and install these RPM packages.

For example, the following command imports the RPM-GPG-KEY-EPEL-9 (EPEL) GPG public key and installs the RHEL9 Extra Packages for Enterprise Linux (EPEL) repository RPM:

```
[user@host ~]$ rpm --import \
https://dl.fedoraproject.org/pub/epel/RPM-GPG-KEY-EPEL-9
[user@host ~]$ dnf install \
https://dl.fedoraproject.org/pub/epel/epel-release-latest-9.noarch.rpm
```

The .repo files often list multiple repository references in a single file. Each repository reference begins with a single-word name in square brackets.

```
[user@host ~]$ cat /etc/yum.repos.d/epel.repo
[epel]
name=Extra Packages for Enterprise Linux $releasever - $basearch
#baseurl=https://download.example/pub/epel/$releasever/Everything/$basearch/
metalink=https://mirrors.fedoraproject.org/metalink?repo=epel-$releasever&arch=$basearch&infra=$infra&content=$contentdir
enabled=1
gpgcheck=1
countme=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-$releasever
...output omitted...
```
To define a repository, but not to search it by default, insert the enabled=0 parameter. Although the dnf config-manager command persistently enables and disables repositories, the dnf command --enablerepo=PATTERN and --disablerepo=PATTERN options enable and disable repositories temporarily while the command runs.

## Warning

Import the RPM GPG key before installing signed packages, to ensure that packages come from a trusted source. If the RPM GPG key is not imported, then the dnf command fails to install signed packages.

The dnf command --nogpgcheck option ignores missing GPG keys, but might result in installing compromised or forged packages.







