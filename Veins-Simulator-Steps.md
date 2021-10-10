# Sites and Download information 


> If using Instant Veins ensure you have VirtualBox installed and configured before running the executable. Skip the following Installation steps and progress to Setup.

#Download Links
SUMO - https://sumo.dlr.de/docs/Downloads.php <br />
OMNeT++ - https://omnetpp.org/download-items/Veins.html <br />
Veins - https://veins.car2x.org/tutorial/ <br />

> Review [compatibility](http://veins.car2x.org/download/#compatibility): Currently Veins 5.1, SUMO 1.10 (1.8 is reccommended), OMNeTT++ 5.6.2 on Windows 10.


# Installation
## SUMO
1. Download and extract the compatible [SUMO](https://sumo.dlr.de/docs/Downloads.php) 
2. Create a copy of the extracted folder 'C:\Users\user\src\sumo-1.8.0'.
3. Run the executable found under  `C:\Users\user\src\sumo-1.8.0\bin\sumo.exe' or run the executable installer file.
4. Download [Microsoft Visual C++ 2010 Redistributable Package (x86)](http://www.microsoft.com/download/en/details.aspx?id=5555) (Currently running Visual C++ 2015)
5. Open the SUMO GUI and examples can be found under 'docs/examples'
6. ** Follow the [Windows build instructions](https://sumo.dlr.de/docs/Installing/Windows_Build.html)**
7. 

## OMNeTT++
1. Download and extract the compatible [OMNett++](https://omnetpp.org/download-items/Veins.html)
2. Run the command '<file location>\omnetpp-5.6.2\mingwenv.cmd'
3. In the command window './configure'
4. Examine for errors 'make'
5. Start 'omnetpp'

## Veins
1. Download and extract the compatible [Veins](https://veins.car2x.org/tutorial/)
2. 

# Setup  

# Starting a Project 
1. If you are using instant veins start the virtual machine, if not proceed to step 2.
2. Start SUMO 
3. Open the project in OMNeTT++
4. 



# Assignment 1 
a) A real-world map: OpenStreetMap.
- This is accomplished by exporting a map of your choice from [OpenStreetMap](https://www.openstreetmap.org/#map=2/71.4/-96.7)

b) A set of mobile nodes, vehicles, that will move around the map. Each vehicle must have an independent destination for it to traverse the region.
- This is possible in SUMO by default. 

c) One or more Roadside Units (RSU) deployed on the region.
- This is set in the omnetpp.ini file under Source and RSU Settings.

d) Vehicles must send beacon messages (periodic control messages) to the RSU.
- This is set in the omnetpp.ini file under Source and RSU Settings and accomplished when the run is set to withBeaconing

e) RSUs must reply back to the beacon messages.
- This is set in the omnetpp.ini file under Source and RSU Settings.

f) Students should report the total number of messages, the number of beacon messages, and the number of reply messages, packet delivery ratio (general and per vehicle).
g) Additional – to add a LTE or 5G tower in the simulation scenario.

