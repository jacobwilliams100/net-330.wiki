# Initial Network Setup

![image](https://github.com/user-attachments/assets/98bbdd9d-165f-4b14-abdc-4e150d31b010)

# Hospital Router

### enable routing 

with ```ip routing```

### Add vlans

```vlan ##```

```name vlanName```

```exit```

Or remove vlans with

```no vlan ##```

### Assigning IP Addresses to VLANS:

```interface vlan #```

```ip address  (a.b.c.d) (w.x.y.z)```

### Trunking to core switches:

```interface Fastethernet #/#```

```switchport trunk encapsulation dot1q```

```switchport mode trunk```

```switchport trunk allowed vlan add ##``` to add vlan to trunk

```switchport trunk allowed vlan remove ##``` to remove vlan from trunk


