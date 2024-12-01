# Configure Interfaces

## 1. Assign appropriate IP addresses to all router interfaces and the servers

![image](https://github.com/user-attachments/assets/c9437ae2-e5f0-4e60-9075-c71feca4cf47)

![image](https://github.com/user-attachments/assets/1871a09c-8cae-4da3-bc20-fcd0db713e0e)

![image](https://github.com/user-attachments/assets/58a3685f-03f6-4554-9696-1579f577b6ae)

![image](https://github.com/user-attachments/assets/5f6fe247-41be-483d-88c0-ae5308601538)

![image](https://github.com/user-attachments/assets/2816ce9e-c607-485b-bcee-cc456d43543f)

## 2. Assign default routes on Champlain and Middlebury Routers to point to VTEL

![image](https://github.com/user-attachments/assets/0a64f0c9-52c0-43f6-a56a-cb0c81854a0b)

![image](https://github.com/user-attachments/assets/6f8005ce-97e0-4dd1-815d-8594e838fa52)

## 3. You should be able to ping Champlain router to Middlebury router on Public IPs

![image](https://github.com/user-attachments/assets/8b6d7dd2-7438-4770-85cf-db6c57bbca4c)

![image](https://github.com/user-attachments/assets/b4b89ef8-ebe6-4413-91aa-75cf2af7935e)

# Configure Champlain Router

## 1. Identify traffic to send through tunnel with access-list

![image](https://github.com/user-attachments/assets/ab498f8f-8ec8-4d04-8340-7ea6f09d1e01)

![image](https://github.com/user-attachments/assets/fe64b39f-bb4b-4d5b-9316-2aa5597d8468)

## 2. Configure IKE Phase 1 ISAKMP Policy on Champlain Router

![image](https://github.com/user-attachments/assets/ed18c3b5-86f6-46f7-9623-6d5b826a7522)

... and on Middlebury router

![image](https://github.com/user-attachments/assets/608d0953-7a69-41d4-8538-0c019f2febeb)

## 3. Configure the IKE Phase 2 IPSec Policy

### a. Create the transform-set "VPN-SET" to use esp-aes and esp-sha-hmac as your cryptographic settings

![image](https://github.com/user-attachments/assets/a857ad34-5a27-4a93-b898-212c48a6234b)

![image](https://github.com/user-attachments/assets/5d823bcd-195f-4a49-8374-0106ce685796)

### b. Create the crypto map "VPN-MAP" that binds all of the Phase 2 parameters together. We will use sequence number 10 and identify it as an ipsec-isakmp map.

![image](https://github.com/user-attachments/assets/443ea7fd-2966-43b6-994c-467704d45e31)

![image](https://github.com/user-attachments/assets/570ad3c2-d97e-490c-bced-db6bd207eac4)

## 4. Configure the "crypto map" on the outgoing interface

![image](https://github.com/user-attachments/assets/aa298a92-c4f1-4c14-9e92-d566e31bbd5c)

![image](https://github.com/user-attachments/assets/6754bc28-b448-4ea8-96f8-894f1c49faf2)

### Configure Middlebury Router

I have been doing this as I go.

### Verification

show crypto ipsec sa on each router:

![image](https://github.com/user-attachments/assets/0bb7a5ca-e224-431b-b3dd-2efd0ecf6622)

![image](https://github.com/user-attachments/assets/c86f2a70-11c4-415e-a0bc-fa9a75f69093)

Ping between Champlain and Middlebury servers in both directions