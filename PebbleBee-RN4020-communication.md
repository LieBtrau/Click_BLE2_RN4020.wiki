## Hardware setup

Following connections made from TTL-232R-3V3-WE to communicate with RN4020.
The TTL-232R-3V3-WE must be in its factory state, so don't write the EEPROM to invert RTS or CTS signals.

* _232R.Red_  3V3 of converter to RN4020.P23
* _232R.Black_ to RN4020.P1 and RN4020.P24
* _232R.Yellow_ to RN4020.P5
* _232R.Orange_ to RN4020.P6
* RN4020.P7 (SW_WAKE) connected to 3V3
* Flow control lines:
    * _232R.Green_ to RN4020.14 (CTS-input of RN4020) low level to allow data to come into the RN4020.  
    * _232R.Brown_ to RN4020.18 (RTS-output of RN4020) 

## Module communication

Reset RN4020 settings

     SF,1
     AOK

Set the RN4020 in central role, flow control enabled

    SR,82000000
    AOK

Reboot the RN4020 to make the changes take effect.  If there was a connection to the PebbleBee at this point, it will be closed.

    R,1

Rebooting or power cycling the module doesn't break the bond.  Unbond the RN4020, otherwise it can not be found during scanning.

    U

Unbounding doesn't close the current connection.  To close a connection execute:

    K

Tell the RN4020 to start scanning for peripherals.
Make sure the PebbleBee is ON.  Push the button on the PebbleBee until you hear two short bleeps.

    F
    AOK

Response from the PebbleBee: 

    0E0A14092414,0,,1803|1802|1804|180F,-21    //<BTADDR>,<PRIVATE>,<BTName>,<UUID>,<RSSI>

Stop scanning

    X
    AOK

Make connection with the PebbleBee.  This will initiate a bonding operation and a connecting operation.

    E,0,0E0A14092414
    AOK
    Bonded
    Connected
    ConnParam: 0190,0000,03E8
    Connection End

The PebbleBee returns the following parameters:
* connection interval = time between connection events = 0x190 * 1.25ms = 0.5s
* slave latency = the number of events that can be skipped by the peripheral (e.g. to save power)
* supervision timeout = after this timeout the connection is considered lost if nothing has been received = 1000 *10ms = 10s.  

The PebbleBee automatically closes the connection and removes the bonding after a few seconds.  That's because it didn't detect the PebbleBee Hive-app.  Further on it will be explained how we can avoid that the PebbleBee closes the connection.  
Check that there's no connection

    Q
    No Connection

Check that the RN4020 there's a bond between the PebbleBee and the RN4020.

    Q,1
    0E0A14092414,0

The following explanation will show you how to force the PebbleBee to keep the connection open.  
Start a new connection to the PebbleBee.  The address doesn't need to be passed as argument because there's an existing bond.

    E    

This command doesn't seem to have a timeout.  You can send 

    Z  
    AOK  

to stop connecting.    
When the PebbleBee comes into range after the "E" command has been running for some minutes, then "Connection End" will be sent, indicating that the connection process failed.  At that point running the "E" command again should be establish a connection.

To keep the connection open, the "immediate alert" level and the "link loss alert" must be set to 0xAA.  You'll have to do this at the start of every connection.  The timing of sending these commands is quite critical, too early or too late and it will not work.  It works well with a program that scan the UART data for the "ConnParam" line at the end of the connection establishing process. When that line is detected, the program should immediately send the following two lines.

    CHW,000B,AA  
    AOK
    CHW,000E,AA  
    AOK

The "LC" command requests the services that the peripheral serves

    LC

    1803                                //Linkloss Alert
      2A06,000B,0A                      //Alert level: read+write
      2A06,FFFF,20                      //Alert level: indicate
    1802                                //Immediate Alert
      2A06,000E,04                      //Alert level: write without response
    1804                                //Tx Power
      2A07,0011,02                      //Tx Power Level: read
    180F                                //Battery Service
      2A19,0014,02                      //Battery Level: read
      2A19,0015,10                      //Battery Level: notify
    180A                                //Device information
      2A25,0018,02                      //Serial number: read
      2A27,001A,02                      //Hardware version: read
      2A26,001C,02                      //Firmware revision: read
      2A28,001E,02                      //Software revision: read
      2A29,0020,02                      //Manufacturer name: read
      2A50,0022,02                      //PnP_ID: read
    END
    ConnParam: 0190,0000,03E8

To read the battery level of the PebbleBee

    CHR,0014
    R,4E.
    AOK

Setting some parameters of the PebbleBee to set the balance between performance and power consumption.  There are three levels.  I didn't test yet what value belongs to what performance level.  The PebbleBee will react with a double bleep when this setting has been changed.

    CHW,000B,AB  
    CHW,000B,AC  
    CHW,000B,AD   

Reading some information from the PebbleBee.  The hex-strings can be converted by an [online hex to ascii converter](http://www.stringfunction.com/hex-string.html).

    CHR,0014                                        //read battery level
    R,57
    CHR,0018
    R,424C452D5345435552495459205441472D303031.     //BLE-SECURITY TAG-001
    AOK
    CHR,001A
    R,4353523130317820413035.                       //CSR101x A05
    AOK
    CHR,001C
    R,4353522075456E657267792053444B20322E332E30.   //CSR uEnergy SDK 2.3.0
    AOK
    CHR,001E
    R,4170706C69636174696F6E2076657273696F6E20322E. //Application version 2.
    CHR,0020
    AOK
    R,43616D6272696467652053696C69636F6E2052616469. //Cambridge Silicon Radi
    AOK

Short press on the PebbleBee button, while a valid connection exists, generates a notify event on the RN4020

    Notify,000B,AB.

Flash the LED on the PebbleBee

    CHW,000E,01  

Sound the buzzer on the PebbleBee

    CHW,000E,02  

Get the RSSI (Received Signal Strength Indicator) from the PebbleBee.  This can be useful to find the PebbleBee when it's out of audible range for the buzzer.  This is not very accurate.  As the name says, it's only an indication, not a precise measurement.

    M   

After a few months, the battery died.  However PebbleBee mentions a battery life of 3 years.
I tried to power it with a lab power supply, but I accidentally swapped the polarity, which fried the device instantly...
I'm not planning to buy a new PebbleBee, because honestly, it's not worth the money.