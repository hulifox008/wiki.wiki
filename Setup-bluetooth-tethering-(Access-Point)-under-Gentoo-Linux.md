This is to setup a access point on Gentoo Linux to provide internet service to other bluetooth devices, like phone or laptop.

## Install required packages:

The kernel should have bluetooth and bnep support enabled. Also, iptables is also needed to provide NAT service.

```
emerge bluez dhcp bridge-utils iptables
```

## Setup network

Create a bridge. When the bluetooth device is connected, a network interface (bnep0) will be created and added to this bridge.

```
brctl addbr tether
```

Setup iptables to provide NAT service. Here "eth0" is the interface on Linux which has internet access.

```
iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
```

Enable ip forwarding:
```
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Setup dhcp server to provide ip configuration to connected devices.
/etc/dhcp/dhcpd.conf:
```
default-lease-time 2592000;
max-lease-time 2592000;

deny duplicates;

subnet 192.168.100.0 netmask 255.255.255.0 {
option routers 192.168.100.1;
option subnet-mask 255.255.255.0;
option domain-name-servers 8.8.8.8;
range dynamic-bootp 192.168.100.100 192.168.100.200;
default-lease-time 21600;
max-lease-time 43200;

}

```

