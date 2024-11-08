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

![image](https://github.com/user-attachments/assets/9eb52e79-1ca8-4c1a-aeb1-d4aeabbb8f82)

## VTY exercise

(skip this one)

## Configure the network to deny all access from the ISP to the File Server (192.168.20.210). Allow access from any other device.

![image](https://github.com/user-attachments/assets/d277d0d4-a004-41c4-ab7a-9af1350fe0f0)

As expected, ISP cannot ping the File Server, but it can ping other servers

![image](https://github.com/user-attachments/assets/6067612c-691b-4099-8f22-779bed093f47)

Other hosts such as PC5 can still ping the File Server.

![image](https://github.com/user-attachments/assets/a778f630-94a7-4586-bda7-6c57741e28a3)

## Configure only Mail access to the Mail Server (192.168.20.200), Configure only Web access to the Web Server (192.168.20.201)

I got partway through the mail access component and realized it would be easy to combine them into one extended ACL

![image](https://github.com/user-attachments/assets/0edfa9a8-9dd5-4d9c-9657-d3cf01481599)

As expected, PC1 cannot ping the web server because ICMP traffic is blocked

![image](https://github.com/user-attachments/assets/2f629aa8-dae9-44dd-864e-038d270624f3)

However, it can still access the server through the web browser because port 80 (HTTP) is allowed through the MAIL rule

![image](https://github.com/user-attachments/assets/1dd49dff-28ad-4a37-9bfd-b06ea88ecf51)

Similarly, the email server can be reached on port 25 because this is the standard SMTP port, but not via ping.

![image](https://github.com/user-attachments/assets/95f3a44f-adeb-48cc-832b-1daa745572dc)

## Submission

Screenshot showing "Check Results"

![image](https://github.com/user-attachments/assets/82d6b2f7-60b1-4c71-a4ad-965a2d025426)

Config of R1 showing the Bonus ACLs

![image](https://github.com/user-attachments/assets/8e84ff4b-5547-4956-99e3-3031bc1027f5)

## Useful commands:

Create a standard ACL with ```ip access-list standard [name]```

Deny addresses and ranges for this ACL with ```deny a.b.c.d w.x.y.z``` where a.b.c.d is the IP address and w.x.y.z is the wildcard mask (which is 0 in the case of an individual address deny.

```permit any``` to allow other traffic

then switch to the desired interface, and do ```ip access-group [name] [in/out]```

Create an extended ACL with ```ip access-list [name]```

Allow/Deny addresses/ranges with ```[allow/deny] a.b.c.d e.f.g.h i.j.k.l m.n.o.z``` where a.b.c.d e.f.g.h is the source address/wildcard and i.j.k.l m.n.o.z is the destination address/wildcard.

You can specify a port with ```eq [portno]```

Don't forget ```permit ip any any```

Assign to interface with ```ip access-group [name] [in/out]```
