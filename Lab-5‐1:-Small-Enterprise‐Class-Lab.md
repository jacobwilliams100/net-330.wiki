![image](https://github.com/user-attachments/assets/7e174136-cbaa-484b-b691-ebe732528996)

# Initial Network Setup

![image](https://github.com/user-attachments/assets/98bbdd9d-165f-4b14-abdc-4e150d31b010)

Get into device CLI with...

```enable```

```conf t```

# Hospital Router

### enable routing 

with ```ip routing```

### Add vlans

```vlan ##```

```name vlanName```

```exit```

Or remove vlans with

```no vlan ##```

### Assigning IP Addresses to VLANS:

```interface vlan #```

```ip address  (a.b.c.d) (w.x.y.z)```

### Trunking to core switches:

```interface Fastethernet #/#```

```switchport trunk encapsulation dot1q```

```switchport mode trunk```

```switchport trunk allowed vlan add ##``` to add vlan to trunk

```switchport trunk allowed vlan remove ##``` to remove vlan from trunk

![image](https://github.com/user-attachments/assets/84975821-9ca4-4a3c-83f4-b5d4d5b41658)

# North-Core Switch

### Adding VLANs (same process as Hospital Router)

![image](https://github.com/user-attachments/assets/bfb26e78-9f4f-4578-9c98-dd39054a0956)

### Configuring Trunk Ports (same process as Hospital Router

![image](https://github.com/user-attachments/assets/114b26e1-0c0b-4454-a49b-6db19477dadb)

# Configuring North Wing Edge Switch

### Assigning ports to VLANs

```interface range fastEthernet 0/x-y```

```switchport access vlan #```

![image](https://github.com/user-attachments/assets/80fa686f-5263-4ca0-b237-df25a3b2e1b8)

### Configuring trunk port to Core

(same as trunking on core)

![image](https://github.com/user-attachments/assets/cbe2f5bd-f7f2-400b-9f17-842e907c7bd5)

# Data-Center-Core switch

### Access VLAN 1

Basically, its the default setting

![image](https://github.com/user-attachments/assets/158f1211-48bf-4aff-9a64-cea8a4851ef9)

# Configuring DHCP Server

### Assigning address to Server

In reality, setup will depend on OS

![image](https://github.com/user-attachments/assets/cfaae7d6-0321-4a8b-8007-0c728d8e6375)

### Turning on Service / Creating DHCP Pools

We do this through GUI

![image](https://github.com/user-attachments/assets/35bb1222-0aaa-4c8a-beb6-9d01308071fb)

### Helper Address

We do this on Hospital Router. We need one for each vlan.

```interface vlan ##```

```ip helper-address a.b.c.d``` (set to DHCP server's IP address)

![image](https://github.com/user-attachments/assets/6d34e1da-bfa9-44a8-93bd-4e431cde269c)

### Proof of DHCP working:

Each has been assigned an IPv4 address within its subnet via DHCP

![image](https://github.com/user-attachments/assets/59e0e13d-e5a3-43ec-9276-df7ebe0be7d9)

### Proof of subnet-to-subnet ping

![image](https://github.com/user-attachments/assets/9a0bfe85-c4e7-4755-833d-f53e7e843ab3)

# Configuring South Wing Edge Clients

More or less configured the same way as east, just make sure to isolate Counseling traffic via separate vlan access configuration on south wing.

### Proof of North-to-South ping

![image](https://github.com/user-attachments/assets/4e469c4c-5c6f-4943-924f-c72f18c8b1fd)

# Configuring DNS

### Assigning IP address to server

We can use GUI

![image](https://github.com/user-attachments/assets/c108df2a-f0e2-474b-8d69-bb2c67da4f3d)

### Enable and configure

Add Records via the GUI

![image](https://github.com/user-attachments/assets/bb67732d-7bee-44a2-a966-596dc3c21c26)

And add the DNS server to the DHCP

![image](https://github.com/user-attachments/assets/d5a0c96c-e075-4e96-a740-d373ff5e4819)

Clients will need to renew their DHCP lease to make use of the DNS Server

Do this with ```ipconfig /release``` and ```ipconfig /renew```

![image](https://github.com/user-attachments/assets/91e20aa3-2c1d-481d-bd56-01df5a296d06)

### Screenshot of successful DNS resolution

Should now be able to ping ns or dhcp by the record created in the DNS server

![image](https://github.com/user-attachments/assets/14194f34-132d-4877-8d27-ffae319bd0a4)

# Bonus Activities

### South Wing Already Finished

### Counseling Edge client

Essentially same as the other Core, just only need access to vlan 40.

![image](https://github.com/user-attachments/assets/2b96e4e5-c991-4267-acac-ad3ccc524587)

DHCP works for Couseling, and it can ping machines on other subnets/other switches

![image](https://github.com/user-attachments/assets/0dbdcbb0-f9b4-4d6a-aeaa-9628bf53135d)

![image](https://github.com/user-attachments/assets/a794a4d7-81ae-4841-a70d-056fd64cd715)

### Adding a web server to Datacenter

![image](https://github.com/user-attachments/assets/732ce010-13f8-4325-a0aa-d0aa23da3266)

Setting static IP

![image](https://github.com/user-attachments/assets/3fa808af-087b-4ee0-9152-5703c14c868c)

Adding a DNS Record

![image](https://github.com/user-attachments/assets/b8d0acd3-e6d2-4b5b-bf67-6f7fdda0681b)

Back on WEB, we will go to HTTP-> edit index.html to add some of our own content

![image](https://github.com/user-attachments/assets/d980417d-98fa-46f5-bbb9-5e73951850ad)

![image](https://github.com/user-attachments/assets/dfb81150-82c8-4027-bb33-8e84357cd22d)

Now using desktop->web browser, we type in the URL we assigned a DNS record, and we should be able to see the new content.

![image](https://github.com/user-attachments/assets/c2b8f27d-b8d7-45f4-8bb8-4ce076846138)

# Reflection

This lab went very smoothly. The only issue I encountered was client being unable to use the DNS records after creation because their DHCP lease was from before the DNS server was set up. All I had to do was edit the DHCP zones to include the DNS server, and manually get a new DHCP lease with ipconfig /release and ipconfig /renew.
