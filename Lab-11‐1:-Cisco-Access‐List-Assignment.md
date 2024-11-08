This lab is a practice using standard and extended named packet lists.

We will start from Packet Tracer Activity File ```EXT-ACL.pka```

![image](https://github.com/user-attachments/assets/c7ea1ea9-4da8-4cf8-96fb-67d342fb7d8e)

## Configuring a Standard ACL - Router 3

![image](https://github.com/user-attachments/assets/f4098ae0-9fa6-42ab-a995-827c37635fa9)

PC3 cannot ping PC5 (as expected)

![image](https://github.com/user-attachments/assets/af364446-ed18-494d-9eef-fc6c793221cd)

However, PC1 can still ping PC5

![image](https://github.com/user-attachments/assets/6045a9ef-709b-4dfd-8e9e-6a334e499cba)

## Configuring an Extended ACL - Router 2

![image](https://github.com/user-attachments/assets/04bdb5ba-8f85-4a5d-b637-7215a37c0321)

PC1 cannot ping 200.200.200.1

![image](https://github.com/user-attachments/assets/884861b4-17d8-43eb-9cb3-0093622da606)

But it can still ping everything else, as expected

## VTY exercise

(skip this one)

## Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.

