#Overview

The packet is used to transfer things such as a string, an array of vectors, or an array of numbers. Packets have a specific layout which includes the header and the body. The header contains information such as the packet's purpose, the amount of information it contains, and the source and address locations.

![Packet structure](https://github.com/Smgweat/Garrys-Mod-Transmission-Protocol/blob/master/Theory/Packet/Packet%20Format.png?raw=true)

#Packet Types

##Connection Request
Type Number: 0x00

Body: One int, for specifying how many packets the connection will transfer

##Connection Acceptation
Type Number: 0x01

Body: One int mirroring the value of the request's int