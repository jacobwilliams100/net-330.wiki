### Addressing Table

![image](https://github.com/user-attachments/assets/28da56b6-fc06-4882-9695-d175a7c83135)

### Commands to navigate different modes on a Cisco Switch/Router

```enable``` turns the device on

```config``` gets you to config mode where you configure settings that have to do with all interfaces. Your command line will start with (config) in this mode.

```interface x``` gets you to interface mode where you configure settings that have to do with specific physical ports, ranges of physical ports, and specific vlans. Your command line will start with (config-if) when you are in this mode.

### Commands to create VLANS on switch

```vlan x``` 

where x is the vlan number

to name it, then enter ```name (name)```

where (name) is the name for the vlan you creeated in the previous step.

### Setting access and trunk ports on switch

For access...

```(config)interface range FastEthernet 0/x``` (x is physical port)

```(config-if)switchport access vlan y``` (y is vlan number)

For trunking...

```(config)interface fastEthernet 0/x``` (x is physical port)

```(config-if) switchport mode trunk```

```(config-if) switchport allowed vlan x,y,z``` (x, y, z are the vlans you want to include in trunk)

### Configure interfaces in "ranges"

```(config)interface range FastEthernet 0/x-y``` (let's you configure multiple ports at one time)

```(config-if-range)switchport access vlan x``` (defines the vlan for all ports in the range)

# Issues

Everything worked on the first try, but this was my first time using packet tracer so I had to learn how to set everything up from web resources.