<img width="711" alt="Screen Shot 2022-10-19 at 9 13 15 AM-1" src="https://github.com/user-attachments/assets/abd4f44e-db62-4080-bc8a-c7ed578213f1">

![image](https://github.com/user-attachments/assets/1ef66ebf-2342-4742-a1dc-8d85c9c0c179)

Key commands:

```router ospf #``` to create OSPF instance where # is the instance number

```network a.b.c.d w.x.y.z area #``` where a.b.c.d is the network address, w.x.y.z is the wildcard subnet mask (switch all 1s and 0s) and # is the area number

# 1. Use IP info above to configure the network (this means assigning IP addresses to the appropriate router interfaces)

### Border-Router1

![image](https://github.com/user-attachments/assets/b2b336ba-f3e1-4cbe-a63d-968a1bd46e27)

### East-Router-2

![image](https://github.com/user-attachments/assets/96335690-b0cb-403c-8577-b758529183d0)

### DataCenter-Router3

![image](https://github.com/user-attachments/assets/c3baded9-66bb-49c5-8ee5-27296504915f)

### West-Router4

![image](https://github.com/user-attachments/assets/595663b5-b031-452c-9a34-581c54b44262)

# 2. Add your name as part of the hostname on each router

### Border-Router1

![image](https://github.com/user-attachments/assets/a4ea46c0-662d-46a0-b90b-0a1872dab436)

### East-Router2

![image](https://github.com/user-attachments/assets/899f04eb-22bc-4cc0-b337-db0d5d434b3b)

### DataCenter-Router3

![image](https://github.com/user-attachments/assets/ee1be453-5fac-46df-87ae-a2f0171f7628)

### West-Router4

![image](https://github.com/user-attachments/assets/0b2647b7-3370-4090-9955-b5e71e4feba1)

# 3. Assign IP to the East and West PC's from the appropriate network

### East-PC

![image](https://github.com/user-attachments/assets/57a8a4fe-bcdd-4900-8af5-331438524890)

### West-PC

![image](https://github.com/user-attachments/assets/12b7c567-a904-4789-b491-fe4099d6a7a2)

# 4. Configure OSPF on all the routers

### Border-Router1

![image](https://github.com/user-attachments/assets/d46f8975-6203-4f7b-bf44-6e468d64d5f8)

### East-Router2

![image](https://github.com/user-attachments/assets/952d807e-e93e-4234-8e4c-dcea8963fb74)

### DataCenter-Router3

![image](https://github.com/user-attachments/assets/ab8e1093-10e6-46d1-a042-e18085daade8)

### West-Router4

![image](https://github.com/user-attachments/assets/cba4af55-4d14-441c-92dc-92e5ee9b87e7)

# 5. Goal is to have East PC Ping West PC

![image](https://github.com/user-attachments/assets/c6f1abba-4731-4095-a8f6-a0dbccde0262)

# 6. Submit Screenshots:

Successful ping of East and West PC:

![image](https://github.com/user-attachments/assets/268be9aa-b57e-4848-b5ed-e322b646fdb1)

![image](https://github.com/user-attachments/assets/ff977cea-e712-4055-9b7a-790b4781d7f8)

Output of "sh ip route" on Data Center Router

![image](https://github.com/user-attachments/assets/70c277f5-caaa-4a70-8748-c0a2c9dc5b19)

Output of "sh ip route" on East Router 

![image](https://github.com/user-attachments/assets/f5c3dc06-a668-4a9d-a644-02adfdbc3a94)

Output of "sh ip route" on West Router

![image](https://github.com/user-attachments/assets/ed918b0a-d344-4cb0-947a-4c666bb2d6f6)
