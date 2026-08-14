## File breakdown

### Main.py

Main.py contains the main menu loop and its helper functions. It is responsible for reading and writing to the configuration file, as well as queueing the selected tests. Constants that affect the entire program are also present.

### GcodeGen.py

This file creates gcode in a number of different ways, depending on the desired motion of the printer. Some important functions are outlined below:
- singleFreq() creates gcode for a constant frequency motion
- fArrayToGcode() uses an array of frequency values to create gcode with changing frequencies. This can be used for a number of purposes, including turning .midi files into gcode
- freqFunction() converts a plain-text formula for frequency as a function of time into an array to be used by fArrayToGcode()
- dArrayToGcode() uses an array of displacement values which the vibration table can trace out. In theory this allows for any complex waveform to be produced, but this has not been successfully achieved
- calcAccel() determines the acceleration needed in the gcode to produce a specific frequency. This relies on an **experimentally determined formula**, which will likely differ for other setups. The constants can be determined by varying magnitude and acceleration, measuring the resulting frequency, and plotting the relation between them

### DataReader.py

This file is responsible for logging accelerometer data from the ESP32, processing it, and plotting it. It also saves these plots in the folder specified in config. Changing what properties are graphed after each test requires modification to this file.

### Printer.py

Printer.py handles all communications with the 'printer' that is controlled by Klipper. It uploads the gcode created by GcodeGen.py and starts the print.

### Music.py

This file reads .midi files and converts them into a format that can be used by GcodeGen. It can be configured to either take the highest or lowest note present throughout the file, and populate a frequency array with these notes.

### config

This file stores program configurations in plain text so that they can be saved across sessions. Directly modifying this file is not recommended, as changes should be made through the main menu. Entries preceded by ~ are ignored when in Serial Mode.

### offset

To avoid wearing out one spot of the wheels, the bed is offset at the start of each test. This allows for wear to be distributed equally around the wheel. This file stores a number which represents its current offset. It increments from 0-39 and resets at 40, where 0-19 is one direction and 20-39 is the other. At the end of each complete cycle, another small offset is added to ensure that it does not repeat locations. This functionality is implemented in the getStartingOffset() function in GcodeGen.py

### recent

This file stores a single number, indicating the frequency most recently used for a sine sweep. This is used for Serial Mode, so that the display can start at the most recent frequency selection.
