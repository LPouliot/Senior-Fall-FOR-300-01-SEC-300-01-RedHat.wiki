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













