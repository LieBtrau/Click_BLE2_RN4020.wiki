# Communication setup: problem solving
* Make hardware setup as on [PebbleBee RN4020 communication](PebbleBee-RN4020-communication).
* Check if pin 12 is high, it indicates that the module is active.
* Remove and reconnect the pull-up on pin 7, you should see a lot of CMD END sequences on the UART output.
* When using the Arduino Due as USB to UART converter, then only connect the Arduino Due TX to the RN4020 after opening the serial port.  There's some pulse on that line after reset that makes the RN4020 command interpreter hang.

# Current consumption

| Operating state  | Current consumption at 3.3V (FW: 1.20) | Current consumption at 3.3V (FW: 1.33)
|---|---|---|
| idle (no RF command or connection), or starting up with WAKE_SW LOW  |  2.26mA | 2.42mA |
| valid connection in active mode (default params)| | 2.96mA|
| valid connection in deep sleep (default params)| | 1.16mA |
| valid connection in deep sleep (1s interval) | | 8u between transmissions |
| making WAKE_SW low after startup (**UART_RX pull down**) | | **2.23mA**|
| making WAKE_SW low after startup (**UART_RX pull up**)| | **7uA**|
| after executing "O" command (enter dormant state), SW-pin high  | 3.3uA  |  |
| after disconnecting SW-pin (needs a 10k pull down)  |  1.1uA |  |

Current drops almost accordingly to dropping the voltage to 1.8V.  
* When using FTDI cables for communication, the TX-level of TTL-232R-3V3 cables is well above 3.3V.  It can go even up to 3.45V.  
 * Pull up the UART_RX of the RN4020 with a 100K resistor.  Connect the anode of a schottkey diode to UART_RX.  Connect the cathode of the schottkey diode to the TX of the TTL-232R cable.
 * Connect UART_TX of the RN4020 to the source of an BS170.  Connect the gate of the BS170 to VCC of the RN4020.  Connect the drain of the BS170 to the RX pin of the TTL-232R cable.
* Currents in the uA range can be measured with a precision digital multimeter like the Fluke 8010A.  If you don't have one, you could use a 100ohm sense resistor in the VCC-line.

# Firmware version
The modules are delivered with firmware version 1.10.  They need to be updated to make them fully functional.
This can be done:
* before assembling the RN4020 on the PCB, using some fixture
* after PCB assembly, test points are needed, MCU-pins of key fob must be in HiZ state.

The RN4020 is default working at 115200 baud, before trying to upgrade, make sure flow control is on and verify that it's working properly.
Upgrading can be done easily by using the Windows tool from Microchip.  Before it could be done with Linux too ([sending binary files using minicom](http://www.dannysung.com/wmain/linux/tips/sending-binary-files-via-minicom/)).  

# Setting up MLDP communication
    Central: SR,1A000000  
    Central: R,1  
    Peripheral: SR,12000800
    Peripheral: R,1  
    Peripheral: A
    Central: F
    Central: X
    Central: E,0,xxxxxxxxxxxx
    Central: I
    Peripheral: I

To switch back to CMD mode, toggle pin 8 high and then low again.

# Communication range
* Setting TX-power to minimum still gives a range of about 3m line of sight.

# Deep sleep vs. Dormant
* Deep sleep
     * UART communication at 2400bps still possible
     * Controlled by WAKE_SW (needs a 10k pull down)
     * Advertising continues, connection possible
     * RAM contents saved
     * The status of the WAKE_SW pin is not read after reboot.  So to put the module into deep-sleep after reboot, make the WAKE_SW pin high, then force it low.
* Dormant
     * No communication possible, consumes least power
     * Controlled by WAKE_HW
     * How long does it take to go to active mode?
* [RN4020 power states](http://microchip.wikidot.com/ble:rn4020-power-states)

# Module to module communication
* Module 1: Central
```
    SF,1                 //partial factory reset
    SS,C0000000          //set server services: Device Info (0x180A) + Battery Level (0x180F)
    SR,80480000          //central + enable authentication: Keyboard&Display
    //ST,0320,0001,03E8  //Interval 1s, Latency 1, Timeout 10s
    R,1                  //reset
``` 
A list of BLE services can be found [here](https://developer.bluetooth.org/gatt/services/Pages/ServicesHome.aspx).  Other services than device info and battery level are no longer supported starting from firmware 1.33.  They have to be created manually.  
* Immediate Alert Service (0x1802, Alert Level: write without response)  

Setting the interval to 1s saves a lot of power, but at the expense of great communication delays.  It takes about 22 seconds to make a connection.  In the application of the garage door remote, the standard (short) delays will be used to limit the communication delay.  Connections won't last long and so won't consume too much power.
 
* Module 2: Peripheral
```
    SF,1                 //partial factory reset
    SS,C0000001          //set server services: Device Info (0x180A) + Battery Level (0x180F) + private services
    SR,00480000          //enable authentication: Keyboard&Display
    //SR,20480000        //+auto advertisement
    SB,0                 //2400baud
    SP,0                 //minimum TX-Power
    //ST,0320,0001,03E8  //Interval 1s, Latency 1, Timeout 10s
    PS,F1A879125950479CA5E5B6CC81CD0502                                                
    PC,855B193883E2488980B7AE58FCD0E6CA,04,05,10                                   
    PS,1802              //Create Immediate Alert Service (IAS)
    PC,2A06,04,01        //Set "Alert Level" characteristic of the IAS to "write without response", 1byte maximum
    R,1                  //reset
    A,1388               //start advertisement with interval time of 5000ms.  
```
Set baudrate of device talking to module 2 to 2400baud.  
Remove pull-up on pin 7 (WAKE_SW) of module 2.  This will bring module 2 to Deep-Sleep.  Advertizing still works when the peripheral is in deep-sleep mode.   Advertizing will be stopped when a valid connection is broken.  So advertizing must be restarted manually after the connection has been lost.
* Module 1: Central
```
   F                           // only works when not connected
     001EC01D03EA,0,RN03EA,180D|1809,-21   //only undirected advertisements are shown here.
   //If a module thinks it's bonded (and not connected), it will not be shown in the list
   X                           // stop inquiry process / scanning for devices
``` 
Connection and bonding is possible when peripheral is in deep sleep mode, but it must be advertizing.
* Module 1: Central
```
   E,0,001EC01D03EA            // only works when peripheral is advertizing
     Connected                                                                       
   B
     Peer Passcode:147139      // 30s timeout, after that connection will be closed
     Secured                                                                         
     Bonded  
```
When connecting to a device that has been bonded before, the connection will automatically be bonded again.  Note that it will not automatically be secured.  You'll need to execute 'b' for that.  See the paragraph on bonding.

* Module 2: Peripheral
```
     Connected                                                                       
     Passcode:
   147139  //when a wrong passcode is entered, you won't notice this on the peer.  If you want to try another passcode, you'll get an "ERR".  So there's only one chance.  On the Central side, there's no message if a wrong passcode is entered.
     Secured                                                                
     Bonded                                                                          
```
* Module 1: Central
```
   LC                        //List client services (served by the remote device = the peripheral in this case)
    180A                                                                            
      2A25,000E,02                                                                  
      2A27,0010,02                                                                  
      2A26,0012,02                                                                  
      2A28,0014,02                                                                  
      2A29,0016,02                                                                  
      2A24,0018,02                                                                  
    1802                                                                            
      2A06,001B,04           //IAS                                                       
    180F                                                                            
      2A19,001E,02                                                                  
      2A19,001F,10                                                                  
    END                                                                             
   CHW,001B,01               //write 0x01 to the IAS (using the handle)
   CUWV,1802,01              //write 0x01 to the IAS (using the UUID) (equivalent to previous command)
```
* Module 2: Peripheral
```
   WV,001B,01.  
```

# Reset
The RN4020 doesn't have a hardware reset pin.  The module can be reset by disabling its power.   See the [schematic of the improved BLE2 click board](https://drive.google.com/open?id=0B5_mAlpV8IjvNDhhZ1VFa0pTalE).

# UART
When connecting this module to an Arduino, don't connect it to the "Serial" port that is used for firmware upload.  The ProTrinket 3V runs a serial bootloader after reset.  That one gets confused when the RN4020 starts sending UART data after startup.  It results in unreliable wakeup from reset.

# Characteristics
* Private characteristics are not overwritable.  You have to send the "PZ" command to clear the private characteristics.  Then you can create them again.
* The handle of the (private) characteristic will change when you add a characteristic.  So only query the handles once you've created all characteristics and have rebooted.
* The UART "event" output is not reliable for checking contents of characteristics.  There's no check on the characteristic length.  The UART simply outputs what the client has sent.
LS-command on peripheral:  
```
F1A879125950479CA5E5B6CC81CD0502                                                
  855B193883E2488980B7AE58FCD0E6CA,001B,04,05                                   
END
```
SHR,001B on peripheral: Remark that the data length is 5 bytes.  More bytes are output on the UART, but they
remain zero.  
```                                 
12345678910000
```
Client (the central): The central updates the characteristic with an illegally long value.  11 bytes would be written instead of 5.  The UART on the peripheral outputs it without problems:   
```                                                             
WV,001B,0011223344556677889911.                                                 
```
Doing "SHR,001B" on peripheral again: only 5 bytes seem to have been written to the characteristic, but the 11 bytes are printed.  
```                                                             
0011223344000000000000                                                          
```
* When unbonded, central writes data to "encrypted write" characteristic, which is further set as "write without response".  The central will get response "AOK", but there will be no output or change on the peripheral.
* When bonded, the central will get "AOK" when writing to the above characteristic.
* When the peripheral and/or the central unbonds during the connection, the central can still write to the "encrypted write" characteristic.  It doesn't matter if the characteristic is set to "write without response" or not.  When, after that, the connection is broken and re-established, the undesired writes to this characteristic fail.
* Characteristics keep their value after disconnecting.
* Authentication / encryption:  If you choose both, then none of them will be active.  You have choose between authentication or encryption. See also [RN4020 forum](http://www.microchip.com/forums/m850164.aspx).  Read also the [Guide to Bluetooth Security](http://csrc.nist.gov/publications/nistpubs/800-121-rev1/sp800-121_rev1.pdf) for more in-depth information.

# Scanning for devices: "F"
* Devices that "think" they are bonded (i.e. they return a MAC-address when queried with "Q,1") will not send undirected advertisements and hence can't be detected with a scan.
* The device that executes the scan should be unbonded, because it will not return the MAC address of the peer device it has been bonded to, even if that peer device itself is unbonded and is sending undirected advertisements.  

Conclusion: Too see all devices, the central must be unbonded.  The peripherals must be unbonded as well and advertizing.

# Connecting: "E"
* Connections can only be made to peers that are advertising, either directed or undirected.
* Advertising must be disabled before a device can connect to a peer device.
* A device can make a connection to its own.  'AOK' is returned, but there's no valid connection.

# Bonding: "B"
* It's possible to create a situation between a peripheral and a central in which after breaking an existing bond by the central, the peripheral still thinks it's bonded (and so only sends directed advertisements), while the central is unbonded and expects undirected advertisements.  Do as follows:  
 * Connect peripheral and central and bond them
 * Disconnect 
 * Unbond the central
 * Connect again.  
 * Show bonding info using "Q,1".  
   * It shows to which peer the device is bonded (even when there's no valid connection).
   * The central will return "No Bonding".
    * The peripheral will return the MAC-address of the central, mistakingly thinking it's still bonded to the central.  
 * The bonding must be forced by executing a "b" command.  This should always be done when reconnecting with devices that have previously been bonded.  
 * Whoever started the bonding process, the central will display the password, the peripheral will receive the password on its keyboard.
* If the central has been powered off, bonding will require a passcode again.  Repowering the peripheral doesn't require a new passcode when rebonding.
* Is bonding information retained on the central if it has gone through a dormant state?
    * Yes: go to dormant state after closing connection.
    * Sometimes making pin 15 high causes the module to do a semi factory reset.  Bonding info is retained, but baudrate is reset to 115200baud.  No way found to reliably reproduce the problem.
* Remark that unbonding is a local operation.  Even if there's an existing connection, the peer will not be notified that the bonding has been broken.
* When the central breaks the bond, the peripheral can rebond by executing the "b" command.  A peer passcode needs to be filled in.  The central will get a "Bonded" message on the UART.  The peripheral will not be notified at all.  After sending the passcode, it should check bonding by executing "q,1".
* When the peripheral breaks the bond, the central can **not** rebond by executing the "b" command. Upon trying to rebond, the connection will be closed.
* When bonded, the "b" command will return "AOK" on central as well as on peripheral.  This however, doesn't ensure bonding.  Execute "b" again! This is the only way to be sure that the current connection is bonded.
* When there's an existing bond between devices.  When peripheral and central roles are switched upon next connection, then passcodes must be exchanged again when bonding.
* BLE output during creating a new bond (on peripheral as well as on central)
```
Secured
Bonded
```
* BLE output during re-establishing the bond upon reconnection (on peripheral as well as on central)
```
Bonded Connected
Secured
```
* The RN4020 can hang during bonding.  Reproduce as follows: Both modules are connected.  The central starts the bonding.  Wait until the central shows the "Peer passcode".  The peripheral will get "Passcode:" and be requested to type the passcode.  Timeout is about 30s.  If the central disconnects during these 30s, the peripheral will hang forever.
* When features of the central are set not to use authentication and the features of the peripheral are set to use authentication (with keyboard & display), then keyboard & display will be used when the central starts the bonding.
* When the features of the central are set to 0x0060 0000 (IO Capabilities : No input, no output), then bonding with the above mentioned peripheral is not possible.  The "B" command will simply return "AOK".