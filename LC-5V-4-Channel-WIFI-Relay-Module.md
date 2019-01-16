# Overview
LC 5V ESP8266 2/4-channel WIFI relay module equip with to ESP-01 WIFI module and 8 bit high performance MCU, Only need simple configurations and then you can control the relay with cellphone APP under LAN area.
![](https://ae01.alicdn.com/kf/HTB15PaFB8mWBuNkSndVq6AsApXaV.jpg)

## Working mode
### Cellphone carry on WiFi module directly
* Maximum transmission distance is 100m

### cellphone and WiFi module carry on router together
* Signal transmission distance depends on router signal

### Control command for relay （**_hex format_**)：

1. **Relay 1**：

   Open: `A0-01-01-A2`

   Close: `A0-01-00-A1`

2. **Relay 2**：

   Open: `A0-02-01-A3`

   Close: `A0-02-00-A2`

3. **Relay 3**:

   Open：`A0-03-01-A4`

   Close：`A0-03-00-A3`

5. **Relay 4**：

   Open：`A0-04-01-A5`

   Close：`A0-04-00-A4`

[**Sample Code**](https://github.com/ajumalp/General/blob/master/LCTechTest.cpp)