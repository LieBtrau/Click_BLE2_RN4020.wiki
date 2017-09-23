# Revision R00.0x
## Current consumption
* RST=0V : (flows through R3 = 3.3V / 100Kohm) : 33µA
* Idle mode: RST=3V3, SWK=3V3, HWK=0V, GR=00480000, GB=0, not advertizing : 2.37mA
* Deep sleep mode: RST=3V3, SWK=0V, HWK=0V, GR=00480000, GB=0, GP=0, not advertizing : 8.4µA - 17µA
    * TX is 3.3V
    * RX is 220mV.  A 100K (or smaller) is needed to bring RX high.  If R4 is 1Mohm, then 1.9V is over R4.
* Dormant mode: RST=3V3, SWK=0V, HWK=0V : 8.4µA
    * RX sinks 2µA.  The MCU connected to the RN4020 should bring its TX-pin low.
    * TX is 0V. Q3 conducts.  MCU pulls TX to 2.63V, which leads to 5µA current consumption.  So the MCU should put its RX-line in HiZ or low when RN4020 is in dormant mode.

# Revision R00.1x
* R4, R7 & D1 removed.  Circuitry for RX pin of RN4020 done as for WAKE_SW and WAKE_HW pins.
* Adding wire to pin 10 of RN4020, so that connection state can be monitored or be used to wake up main MCU.
* There should be a pull-up resistor to keep the RN4020 enabled while the controlling MCU is sleeping.

## Current consumption
* Deep sleep mode: RST=3V3, SWK=0V, HWK=0V, GR=00480000, GB=0, GP=0, not advertizing : 5.7µA - 9.2µA
* Dormant mode: 
    * RST=3V3, SWK=0V, HWK=0V, RX&TX pin pulled up externally : 6.7µA
    * RST=3V3, SWK=0V, HWK=0V, RX&TX pin pulled down externally : 1.1µA