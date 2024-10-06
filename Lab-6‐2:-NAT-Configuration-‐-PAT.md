# Router Interfaces

![image](https://github.com/user-attachments/assets/36070e49-1c96-4fb4-90be-496fd74f077d)

# Routing

On Router 1:

![image](https://github.com/user-attachments/assets/e2d64798-41bf-4ad4-9816-27e811a7cd35)

## Testing ping from PC0

as expected, it fails because we have not set up PAT yet.

![image](https://github.com/user-attachments/assets/9a60acb4-4e44-4736-8380-0dfa77c80e63)

# Configuring PAT on Router 1

First, we create a pool with ```ip nat pool (poolname) permit a.b.c.d w.x.y.z``` where a.b.c.d is the network address and w.x.y.z is the netmask.

Then we create an access-list to define which internal IPs can use the pool with ```access-list (#) permit a.b.c.d z.y.x.w``` where # is the number you want to assign. Also, notice you must invert your netmask.

Then, we assign the pool and access role to the inside interface with ```ip nat inside source list (#) pool (poolname) overload```

Overload states that the IP can be used by multiple clients (essentially infinite)

![image](https://github.com/user-attachments/assets/526c4798-e206-4296-8ded-347b43bfff74)

## Testing

Each PC can make connection to web server, success!

![image](https://github.com/user-attachments/assets/eabdb3fc-2774-478b-87c6-af28fe59f22e)

Back on Router 1, we can track connections to the NAT by using ```show ip nat translations```

![image](https://github.com/user-attachments/assets/acecd457-832c-4f9c-889d-7b1e5c4feb56)

