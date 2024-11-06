Models such as the AP-345 from Aruba or AP4000 from Extreme Networks have a microUSB connector, but they only have a physical "USB" format; at the electronic and protocol level they have nothing to do with the USB standard.
You cannot use the normal USB cable that we use to charge the smartphone or connect it to the PC. We cannot make an adapter cable to connect it to the typical cable (USB to DB-9 or USB to RJ45) that we usually use in laptops since the time when they stopped having the DB-9 serial port, where we have RS-232 standard levels, between -12 and +12 volts.

Although cables can be purchased such as Aruba AP-CBL-SERU (JY728A) or Extreme Networks ACC-WIFI-MICRO-USB, which are special cables that have integrated electronics for electrical and protocol conversion, we can solve it in a more fun way...
These APs have a UART chip using 3.3 volt levels, just like a Raspberry Pi or a Flipper Zero, so we can use these devices to connect to the AP's console port.

![image](https://github.com/user-attachments/assets/8b020bdb-8eab-4a5f-8d5b-4f25458a0c19)
&NewLine;  
&NewLine;  
A cable can be easily made, using a typical charging cable with a microUSB connector, we cut the connector at the other end, to connect it as follows:
&NewLine;  
&NewLine;  
- Using Flipper Zero:
&NewLine;  
&NewLine;  
![image](https://github.com/user-attachments/assets/9087ffc4-89f1-4e50-8b0c-b0bace571cb3)
&NewLine;  
&NewLine;  
- Using Rasperry Pi:
&NewLine;  
&NewLine;  
![image](https://github.com/user-attachments/assets/bd0b6a0b-0c03-4127-ac66-68c21b4347e0)
&NewLine;  
&NewLine;  
To open the session from the Rpi, previously with raspi-config it should look like this:
&NewLine;  
&NewLine;  


The serial login shell is disabled 
&NewLine;  
&NewLine;  
The serial interface is enabled 
&NewLine;  
&NewLine;  

And you can install "screen" or "minicom" as a terminal application.
By running "screen /dev/serial0" we will open the session to access the AP console:
In the case of Extreme Networks, at 115200 baud ( screen /dev/serial0 115200 )

Using Flipper Zero, we put it in USB-UART Bridge mode ( Menu > GPIO ) and configure the speed. In this way, when connecting the laptop through the flipper's USB port, it will be presented to us as a COMx device that we can open with the terminal emulator.

We must differentiate this type of microUSB ports in APs from those found in other models of equipment such as routers or switches, where they have incorporated a USB console port, but which are USB protocol, work with a standard USB cable, and require a driver on the PC, so that it recognizes the USB device and maps it to the COMx port.
