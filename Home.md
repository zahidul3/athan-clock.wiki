Welcome to the athan-clock wiki!

The project features a two launchpad solution. The MSP-EXP432P401R board with the LCD boosterpack is interfaced to the LAUNCHXL-CC26X2R1 board with the BOOSTXL-AUDIO boosterpack.

These are the connections between the MSP and the CC boards:

| FUNC   |MSP432 | CC2652 |
|--------|-------|--------|
|PWR USB |5V     |5V      |
|GND     |GND    |GND     |
|PWR     |3V     |3V      |
|UART DBG|P1.2   |IO2 (RX)|
|UART DBG|P1.3   |IO3 (TX)|
|UART    |P3.2   |IO4 (TX)|
|UART    |P3.3   |IO5 (RX)|
|UART INT|P6.0   |IO23    |