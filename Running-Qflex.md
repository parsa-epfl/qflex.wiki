# Running QFlex in multi-nodes


In this case, QFlex is meant to be running in a virtual cluster on the same host.
For this reason, the first step is to build QFlex with appropriate features, then to build a virtual network inside the host machine, to finally add the guest instance to the virtual network.

Requirements:
* Running a Linux distribution
* iproute2 is installed
* Being inside the Nix environment

## Building QFlex
The project have to be built with the `multinode`, `snapvm-external` support. To proceed, enter the `qemu` directory,
```bash
./configure --target-list=aarch64-softmmu --enable-qflex --enable-snapext --enable-capstone --enable-multinode
make -j12
```

## Building virtual network
The network build for this purpose is a simple [star topology network](https://en.wikipedia.org/wiki/Star_network), as in the following figure. The next point are to be executed on the host machine.

![Virtual bridged network to connect multiple QEMU instances ](https://parsa-epfl.slack.com/files/U05SPMT64QP/F05UVRYJ77G/network-internal.drawio.png)

### Creation of a virtual bridge

The following bash commands create a new interface, then add an IP address to it, and finally mount the virtual interface. *Mounting the interface also create a static route to it*.

```bash
ip link add br0 type bridge # Where `br0` is the bridge interface's name.
ip addr add [BRIDGE IP]/[SUBNET MASK] dev br0 # ex. ip addr add 192.168.1.100/24 dev br0
ip link set br0 up
```

### Allowing QFlex acess to virtual bridge
To allow QFlex to freely access the bridge as well as connecting itself the devices to it, the following must be appended to the `bridge.conf`
```bash
allow br0
```  
The file can be found in the following  directory:
1. `/etc/qemu/bridge.conf` if you're running a globally installed QEMU/QFlex
2. `[QFLEX ROOT]/qemu/build/qemu-bundle/usr/local/etc/bridge.conf` if you're running a locally compiled version of QFlex

### Modifying forwarding policies
If the QFlex guest instances have to communicate in-between them. The `iptables` policies have to be modified to avoid any packet drop in the bridge.
```bash
iptables -I FORWARD -i br0 -j ACCEPT
iptables -I FORWARD -o br0 -j ACCEPT
```

## Starting the SyncServer








