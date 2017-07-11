# Current consumption
* RST=0V : (flows through R3 = 3.3V / 100Kohm) : 33µA
* Idle mode: RST=3V3, SWK=3V3, HWK=0V, GR=00480000, GB=0, not advertizing : 2.37mA
* Deep sleep mode: RST=3V3, SWK=0V, HWK=0V, GR=00480000, GB=0, GP=0, not advertizing : 8.4µA - 17µA
    * TX is 3.3V
    * RX is 220mV.  A 100K (or smaller) is needed to bring RX high.  If R4 is 1Mohm, then 1.9V is over R4.  
    * Replacing R4 by 1Mohm, 1.60V over R4 : 760µA (also in dormant mode)
* Dormant mode: RST=3V3, SWK=0V, HWK=0V, after entering dormant state : 8.4µA
    * RX sinks 2µA.  The MCU connected to the RN4020 should bring its TX-pin low, which is annoying.
    * TX is 0V. Q3 conducts.  MCU pulls TX to 2.63V, which leads to 5µA current consumption.  So the MCU connected to TX should put its lines in HiZ or low when RN4020 is in dormant mode.