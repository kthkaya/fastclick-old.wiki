Here is a short guide for a simple Traffic source -> DPDClick Bridge -> Traffic Sink scenario

OVS

```
ovs-vsctl add-br br0 -- set bridge br0 datapath_type=netdev
ovs-vsctl add-port br0 SRC-eth0 -- set Interface SRC-eth0 type=dpdkvhostuser ofport_request=1
ovs-vsctl add-port br0 NF-eth0 -- set Interface NF-eth0 type=dpdkvhostuser ofport_request=2
ovs-vsctl add-port br0 NF-eth1 -- set Interface NF-eth1 type=dpdkvhostuser ofport_request=3
ovs-vsctl add-port br0 SNK-eth0 -- set Interface SNK-eth0 type=dpdkvhostuser ofport_request=4
```

Above rules will create unix socket files under _/usr/local/var/run/openvswitch/_. Next, install rules so that traffic flow is strictly defined as SRC->NF->SNK and SRC<-NF<-SNK

```
ovs-ofctl add-flow br0 "in_port=1 action=output:2" 
ovs-ofctl add-flow br0 "in_port=2 action=output:1" 
ovs-ofctl add-flow br0 "in_port=3 action=output:4"
ovs-ofctl add-flow br0 "in_port=4 action=output:3"
```

dpdkbridge.click
```//-------------------Declarations-------------------------------
VIRTIOUSR0_IN   ::  FromDPDKDevice(0, PROMISC true);
VIRTIOUSR0_OUT  ::  ToDPDKDevice(0);

VIRTIOUSR1_IN  ::  FromDPDKDevice(1, PROMISC true);
VIRTIOUSR1_OUT ::  ToDPDKDevice(1);

//-------------Logic----------------- 
VIRTIOUSR0_IN -> VIRTIOUSR1_OUT;
VIRTIOUSR1_IN -> VIRTIOUSR0_OUT;
```

We define the DPDK EAL arguments that we need to pass to click as following.
```
export EAL_PARAMS="-l 5-7 --master-lcore 5 -n 1 \
-m 1024 --file-prefix=nf --no-pci \
--vdev=virtio_user0,path=/usr/local/var/run/openvswitch/NF-eth0,mac=00:00:91:00:00:01 \
--vdev=virtio_user1,path=/usr/local/var/run/openvswitch/NF-eth1,mac=00:00:91:00:00:02"
```
--vdev argument has to start with "virtio_user" followed by a number as if index.
Finally, run click
```
click --dpdk $EAL_PARAMS -- dpdkbridge.click
```

Providing the virtio user interface as a From/ToDPDKDevice is a matter of specifying the path to the socket file that OVS created, in the EAL parameters. So if you want to containerize click, just map the _/usr/local/var/run/openvswitch_ folder on the host to the container (additionally you need to map the hugepages mount to the container as well).

I will get back with some performance results as soon as I am finished. Hope it helps someone and thanks for your input guys!

