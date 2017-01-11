## Connect feather with ARV JTAGICE3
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

# Setup a new project
## Create new project
* Open atmel studio
* File -> New -> Project
* C/C++ -> GCC C Executable Project
* Enter: Name, Location and Solutionname
* Click: OK

## Board Selection
* Device Family: ATSAMD21
* Device: ATSAMD21G18A

## Open ASF Wizard
* Project -> ASF Wizard
* Select your project at the top of the new window
* The wizard will ask "A board has to be present in a project before using ASFWizard. Please choose a board." choose "OK"
* Choose for "User Board template - ATSAMD21G18A"
* Click Next, Finish and Apply
In the asf wizard add IOPORT module
* Search for IOPORT module and select this module
* Click Add and Apply

## Remove obsolete files
from complete Device_Startup directory from project
* In Solution Explorer, right click on Device_Startup and choose Remove
* Choose Delete

## Build the project
* Press F7, project will be build, without error, and with a few (10?) warnings

## Check if you can communicate with device
* Connect JTAGICE3, and the micro-usb to the Feather
* Tools -> Device Programming
* Select Tool: JTAGICE3
* Select Device: ATSAMD21G18A
* Select Interface: SWD
* Click Apply
* Below "Device signature", click Read
* EXPECTED that device signature is read and appears in the textbox, should be "0x10010305"
* Close window
