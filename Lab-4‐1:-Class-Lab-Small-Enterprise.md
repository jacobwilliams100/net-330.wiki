# Accessing Cisco Console
* Connect blue rollover port from PC USB to console port on cisco switch
* On PC, On PC, find USB Serial Port COM# in Device Manager, add as serial line in PuTTY
* 9600 baud
* no hardware flow control
* no parity bits
* 8 data bits
* 1 stop bit
* connection type Serial
* and Open the connection

# Resetting router settings
* ```write erase```

![image](https://github.com/user-attachments/assets/b671e6f0-0dbd-4853-8463-35cf1504b941)

# Issues

The server came with some configuration pre-loaded, so we cleared them with “write erase” + “reload”

The “encapsulation dot1q” part of the trunking procedure ended up being important. We think we misconfigured this part, so we redid it.

Forgetting “no shutdown” to turn on interface was an issue.

We had some issues with the client PC boxes (kali linux) not updating their network connections after changing them. We resolved this with “sudo systemctl restart NetworkManager” and were able to complete the ping successfully after this.