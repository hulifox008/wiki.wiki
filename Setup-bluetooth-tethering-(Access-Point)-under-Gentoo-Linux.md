This is to setup a access point on Gentoo Linux to provide internet service to other bluetooth devices, like phone or laptop.

## Install required packages:

The kernel should have bluetooth and bnep support enabled. Also, iptables is also needed to provide NAT service.

```
emerge bluez dhcp bridge-utils iptables
```

## Setup network

Create a bridge. When the bluetooth device is connected, a network interface (bnep0) will be created and added to this bridge. Here, the subnet with the bluetooth device will be 192.168.100.0/24, and the bridge acts as the gateway with address 192.168.100.1

```
brctl addbr tether
ifconfig tether 192.168.100.1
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

## Setup bluetooth

Start the bluetooth daemon

```
/etc/init.d/bluetooth start
```

Register the NAP service:
```
bluez-test-nap tether
```
The default bluez-test-nap will not return until interrupted by "Ctrl-C". You'll need to open another terminal for following steps.

Now start the bluetooth commandline client:
```
bluetoothctl
```

On the commandline, set discoverable to yes:
```
discoverable yes
```
If about command gives error, try to power on the adapter first:
```
power on
```

Now you can start searching devices on your phone/laptop. The default device name will be "Bluez 5.51". When you try to pair it on the phone/laptop. Bluetoothctl will prompt to confirm, just type "yes". 
When your phone connected, a "bnep0" interface will be created on Linux system and added to "tether" bridge. DHCP server will serve out a private ip address with gateway and dns information. And the device should have internet access.

bluez-simple-agent can be modified to automatically accept connections.
