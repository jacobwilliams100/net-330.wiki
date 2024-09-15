## DHCP Server Setup

![image](https://github.com/user-attachments/assets/629357d0-d6d6-45d1-aa3d-0fbe3ce4deb0)

Testing DHCP Server

![image](https://github.com/user-attachments/assets/8be1be25-11f9-4561-9b0f-5a5af27d8681)

Configuring router forwarding for DHCP

![image](https://github.com/user-attachments/assets/2f85c550-cef0-42f8-92d6-da5887e31224)

Now all clients should be able to receive IPV4 address assignments.

![image](https://github.com/user-attachments/assets/d3ff7011-9baa-440d-ad90-63f7b1723166)

## Quick Reference: DHCP in Packet Tracer

Creating Pools: Services->DHCP, turn service on, fill details and click "Add" to create a pool.

serverPool: This is the default pool; it cannot be removed, but it can be edited. Pools are like banks of assignable IPV4 addresses dileniated to ranges using subnet masks and max user allocations. This is useful because it allows DHCP to assign different addresses to different subnets.

Assigning helper IP addresses: You need to do this on routers to allow them to forward DHCP requests

```(config)#interface vlan xxx``` (where xxx is the vlan number)

```(config-if)#ip helper-address x.x.x.x``` (where x.x.x.x is the dhcp server's IP address)

```(config-if)#exit```

Repeat as necessary for all vlans

## Issues

The one problem I encountered was that for some reason, vlan 1 was never turned on and couldn't facilitate DHCP requests. This can be amended with the following commands:

```(config)#interface vlan 1```

```(config-if)# no shutdown````
