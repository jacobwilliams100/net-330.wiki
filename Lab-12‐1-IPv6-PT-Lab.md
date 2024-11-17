![PT-Start-Image](https://github.com/user-attachments/assets/629a29ec-a8df-47d9-9d89-efa81b4b3190)

**Goal: Successfully ping between an IPv6 host at Champlain and an IPv6 Host at Middlebury**

# Step I: Configure the Champlain College Router

## 1. Assign a General Prefix for the internal Champlain network.

![image](https://github.com/user-attachments/assets/d1d2de67-7476-4289-989f-70616b3c90cf)

## 2. Configure FastEthernet 0/1 with an IP address using the named general prefix

![image](https://github.com/user-attachments/assets/cc444146-60df-4063-8613-018ee0cdccff)

## 3. Enable IPv6 local routing

![image](https://github.com/user-attachments/assets/9fd0ba4a-8aff-4aaf-8e45-7e8ac68e6e3e)

## 4. Make sure FastEthernet0/1 is not shutdown

![image](https://github.com/user-attachments/assets/29e3fce8-1694-4131-b621-1fc6ceb58c54)

# Step II: config Champlain Host using SLAAC

## 1. SLAAC is a service that hosts can use to auto-assign IP addresses based on the local routers prefix and the hosts MAC address.

## 2. On Champlain Host- Desktop-IP configuration: Click Auto-Config under IPv6 Configuration

## 3. You should see IP address populate starting with 2620:e4:c000...

![image](https://github.com/user-attachments/assets/b03ab6cd-018f-47d7-876d-6de43abb6ff1)

## 4. From the Desktop Command Prompt: ping 2620:e4:c000::1 and it should succeed

![image](https://github.com/user-attachments/assets/4067d3e7-e99a-47c2-9f62-c175d9a3cc05)

# Step III: Repeat Steps I and II for Middlebury

## 1. Perform the same steps for Middlebury but make sure to update the IPv6 networks/prefixes for Middlebury

![image](https://github.com/user-attachments/assets/c3f3eddd-6757-491f-be0c-6dc3289e53bb)

![image](https://github.com/user-attachments/assets/ff961fda-e4c9-47aa-ad23-d46ca77607e1)

Successful!

# Step IV: Configure VTEL Router

## 1. Enable ipv6 unicast-routing as you did with Champlain and Middlebury

![image](https://github.com/user-attachments/assets/79b79464-887f-47f4-9437-7c80abcbe9aa)

## 2. Assign an IP to F0/0 using the "eui" shortcut. This essentially sets the prefix and then uses that MAC address for the host portion This is similar to auto-config but is used on the router itself.

![image](https://github.com/user-attachments/assets/15d27e7b-8053-4474-8a91-07bd66376895)

## 3. Make sure the interface is not shutdown

![image](https://github.com/user-attachments/assets/69f98508-5d19-439a-91eb-2a5fae419daf)

## 4. Exit config mode and run "show ip v6 interface brief" to see that an IPv6 address is assigned

![image](https://github.com/user-attachments/assets/f97d4428-1d13-4ad2-9782-fa7f92a6b76f)

# Step 5. Configure Middlebury and Champlain router ISP interfaces to get IPv6 addresses

## 1. On both routers, for FastEthernet 0/0, set the ipv6 address to autoconfigure:

![image](https://github.com/user-attachments/assets/3216d10f-de34-4bee-8cb0-73afb4ea7cf0)

## 2. Make sure interfaces are not shutdown

![image](https://github.com/user-attachments/assets/23c52522-60e3-469b-9a9c-dcd8f48c5cd5)

## 3. Use ```show ipv6 interface brief``` to make sure they have addresses on the VTEL network

![image](https://github.com/user-attachments/assets/c829f835-3833-41ff-89b6-6735d1bbf3e1)

## 4. Ping among the router VTEL addresses to ensure connectivity

![image](https://github.com/user-attachments/assets/b2f96d20-5f73-4408-91aa-6e6853c0448a)

All devices on VTEL may ping each other.

# Step VI: Configure IPv6 RIP so that the Routes are Broadcast

## 1. On all 3 routers - and each interface using IPv6 - enable RIP with a process number.

From interface config mode ```ipv6 rip process1 enable``` (can be any number, but 1 is common)

![image](https://github.com/user-attachments/assets/13277610-fa0e-4c83-9599-eb9c0f46a80e)

![image](https://github.com/user-attachments/assets/00088e32-520b-406f-a612-82ab95c9657d)

![image](https://github.com/user-attachments/assets/d45274b2-f1d1-4c61-b389-eb1143665ad4)

## 2. Exit config mode: run the show ipv6 route command and you should see all of the networks on each of the routers

![image](https://github.com/user-attachments/assets/5e7871e0-6bf0-4b1c-b05c-24173d5410d9)

![image](https://github.com/user-attachments/assets/0406bead-43f0-4231-8bc1-9acfdeb63373)

![image](https://github.com/user-attachments/assets/058bf67c-6179-4859-9e97-26f07dcf5701)

## 3. You should now be able to ping Champlain Host to Middlebury Host!

![image](https://github.com/user-attachments/assets/588e1d3c-e9c9-4cee-bd65-1074223c3da2)


# Submit:

* Screenshots of output from "show ipv6 route" command on all **3 routers**

* Screenshots of successful ping using ipv6 address between Champlain and Middlebury hosts

View last 4 screenshots.