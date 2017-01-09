# Connect feather with ARV JTAGICE3
     JTAGICE   | FEATHER
     ----------+----------
     1: SWDCLK + SWCLK
     2: GND    + GND
     3: -
     4: VTG    + 3v3
     5: SWDIO  + SWDIO
     6: RESET  + RESET
     7: -
     8: -
     9: -
    10: -

# Open atmel studio
Create new project
* File -> New -> Project
* C/C++ -> GCC C ASF Board Project
* Enter: Name, Location and Solutionname
* Click: OK

# Board Selection
* Device Family: ATSAMD21
* Device: ATSAMD21G18A

# Check if you can communicate with device
* Tools -> Device Programming
* Select Tool: JTAGICE3
* Select Device: ATSAMD21G18A
* Select Interface: SWD
* Click Apply
* Below "Device signature", click Read
* EXPECTED that device signature is read and appears in the textbox, should be "0x10010305"
* Close window

