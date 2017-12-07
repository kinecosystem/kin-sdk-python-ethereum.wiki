We would like all our Parity nodes in the cluster to be in sync. Though a full synchronization is not possible, we can improve it by setting up the `reserved peers`, to the other nodes in the cluster. 
You will need to create a text file (i.e. `<parity base path>/reserved-peers.txt`), that looks like the following:
```
enode://abfd45e47d3759b989c299539cb96ed18a8e119858f6a4c8186980c311f75d4f38d0c2a13f5bfaf6a6f948fca673b0248afb293605ac9b14bb7b0f771d39eb03@138.197.42.216:30303
enode://abfd45e47d3759b989c299539cb96ed18a8e119858f6a4c8186980c311f75d4f38d0c2a13f5bfaf6a6f948fca673b0248afb293605ac9b14bb7b0f771d39eb03@159.203.166.208:30303
```
You can get the `enode URI` by looking at the Parity log during the node startup:
```
Dec 06 14:26:44 ip-10-32-50-168 parity[1872]: 2017-12-06 14:26:44 UTC Public node URL: enode://abfd45e47d3759b989c299539cb96ed18a8e119858f6a4c8186980c311f75d4f38d0c2a13f5bfaf6a6f948fca673b0248afb293605ac9b14bb7b0f771d39eb03@138.197.42.216:30303
```
Pay attention to the IP at the end, your node needs to be accessible on this IP/port to the other nodes.