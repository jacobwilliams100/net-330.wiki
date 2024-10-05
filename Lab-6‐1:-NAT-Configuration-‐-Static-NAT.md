# Interfaces 

## R1 Router Settings

![image](https://github.com/user-attachments/assets/3cfa21ac-742e-4318-8649-8c4a4638e52b)

## R0 Router Settings

![image](https://github.com/user-attachments/assets/780d7580-0d5c-4604-afc1-1c5bf958733c)

# Routing

## R1 Routing

![image](https://github.com/user-attachments/assets/70fbfa74-20fc-45f5-aac6-46e1430c76d9)

## R0 Routing

![image](https://github.com/user-attachments/assets/b24ec4f6-577d-4b8f-924d-d1af688e4b56)

## Testing connectivity from PC0

As expected, we can reach 20.0.0.1 and 30.0.1...

![image](https://github.com/user-attachments/assets/ddbd49ba-b3eb-400d-8ec1-cbec709ab8c5)

and cannot reach 10.0.0.2, because we have not configured NAT yet

![image](https://github.com/user-attachments/assets/3850170b-91df-4dcd-920b-f7c97fbabaf5)

# Configuring Static NAT on R1

key command: ```ip nat inside``` and ```ip nat outside```

We define inside and outside rules...

![image](https://github.com/user-attachments/assets/c6e28862-5763-4164-b973-977d35a89f12)

And create a Static Rule with ```ip nat inside source static a.b.c.d w.x.y.z``` where a.b.c.d is the inside IP and w.x.y.z is the outside IP

![image](https://github.com/user-attachments/assets/2a413b4f-5388-4d78-824b-b2a3eb73b85c)

## Test ping to web server from PC0

![image](https://github.com/user-attachments/assets/16840d7f-efd2-41e9-acf1-6ab2e290b684)

It works, because of the NAT rule. Let's try connecting via web browser

![image](https://github.com/user-attachments/assets/894dcb1a-642c-4450-bd90-0df5cfe96db9)

Success!