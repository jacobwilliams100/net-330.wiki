![Build-a-Net-Challenge](https://github.com/user-attachments/assets/e57b2de5-73d9-4069-96f9-d29b19bec4da)

# 1. Only configure Foster 202 Co. Network

ISP's and Remote Sites are the next lab (Challenge 2)

# 2. Configuring interfaces

## MTL-Router

![image](https://github.com/user-attachments/assets/2ad54e6f-4eef-4d28-b58a-a34489b9aad7)

Pinging adjacent interfaces

![image](https://github.com/user-attachments/assets/45e57be4-72d7-43b7-ad09-1bfdb056f949)

## BTV-Router

![image](https://github.com/user-attachments/assets/745988fa-5bc8-42e2-8fb6-9d410caf8703)

Pinging MTL

![image](https://github.com/user-attachments/assets/2c3e6c96-eeaf-4f51-a3f3-237b942fe46d)

# 3. Configuring BTV Multi-Layer Switch VLANs

Looking at VLANs

![image](https://github.com/user-attachments/assets/66d26c9b-3570-4cc2-84f9-75bb69f181e4)

Assigning IPs to VLANs

![image](https://github.com/user-attachments/assets/609b9c14-a723-4848-a74d-be1711248e3c)

Assigning vlan access to physical ports

![image](https://github.com/user-attachments/assets/130d94a3-e212-49fa-b4d1-44b82181aa00)

![image](https://github.com/user-attachments/assets/af9f7151-8fe6-4f8f-a43e-e749bf122fe8)

![image](https://github.com/user-attachments/assets/ca850f93-97af-4806-9e74-58c4e21867ca)

Pinging adjacent interfaces

![image](https://github.com/user-attachments/assets/9a9aa796-dfaf-4fc2-8470-2e71ab3f0ccb)

# 4. Set up OSPF Routing

## MTL-Router

![image](https://github.com/user-attachments/assets/c39df7e4-4be0-4d97-bf44-ab0e77890589)

## BTV-Router

![image](https://github.com/user-attachments/assets/14b11246-7e29-45c9-9fe8-1ddeded8ac8d)

```default-information originate``` is used to advertise the default route to its neighboring routers

## BTV-Multilayer-Switch

![image](https://github.com/user-attachments/assets/e19c22d7-783a-4a94-92ec-df5ca273d110)

# 5. Ping successfully among BTV-User, BTV-DC, and MTL networks

Ping user to DC

![image](https://github.com/user-attachments/assets/62b025f6-ef9f-4145-8a7c-8e200d863f3f)

Ping user to MTL

![image](https://github.com/user-attachments/assets/a5878b30-3406-4285-81b1-4aa2e2287354)

Ping MTL to DC

![image](https://github.com/user-attachments/assets/9d2b47b0-db59-428b-9f1c-6c8376d1de71)

# Submit

Screenshot of "sh ip route" on BTV-Router

![image](https://github.com/user-attachments/assets/64b23a50-46e1-4cf5-8bcd-693063a9e265)

Screenshot of "sh ip route" on MTL-Router

![image](https://github.com/user-attachments/assets/b70a9b7f-e401-413c-abe4-e82ff05b80e6)

Screenshot of User Laptop pinging Montreal Laptop

![image](https://github.com/user-attachments/assets/a5878b30-3406-4285-81b1-4aa2e2287354)