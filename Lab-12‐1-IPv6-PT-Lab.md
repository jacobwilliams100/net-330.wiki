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

