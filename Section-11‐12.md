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




