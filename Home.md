Welcome to the ETHERNET_STM32F107VCT6 wiki!

### How to setup ethernet on STM32F107VCT6 with CubeMX and LwIP (basic ICMP)
- [CubeMX Code Generator](https://www.st.com/en/development-tools/stm32cubemx.html)
- [Ethernet setup guide](https://github.com/Lexxn0x3/ETHERNET_STM32F107VCT6/files/14865703/STM32F107VCT6.Ethernet-ICMP.pdf)
- [LAN8720A/LAN8720AI Ethernet-Chip Manual](https://github.com/Lexxn0x3/ETHERNET_STM32F107VCT6/files/14865706/EthernetChip_doc.pdf)


### How to setup VSCode
[here](https://github.com/Lexxn0x3/ETHERNET_STM32F107VCT6/wiki/Setup-VSCode)



## Branches
### TCP-Telnet
this branch implements tcp and activates leds on button press

### UDP_Server_Send
implements a UDP server that receives packages and lights up Leds

### UDP_Client_Send
implements a UDP client that send packages on a button press, compatible with UDP_Server_Send