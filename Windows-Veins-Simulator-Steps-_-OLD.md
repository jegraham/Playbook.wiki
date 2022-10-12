# Sites and Download information 


> If using Instant Veins ensure you have VirtualBox installed and configured before running the executable. Skip the following Installation steps and progress to Setup.

#Download Links
SUMO - https://sumo.dlr.de/docs/Downloads.php <br />
OMNeT++ - https://omnetpp.org/download-items/Veins.html <br />
OMNeT++ Install - https://doc.omnetpp.org/omnetpp/InstallGuide.pdf <br />
Veins - https://veins.car2x.org/tutorial/ <br />

> Review [compatibility](http://veins.car2x.org/download/#compatibility): Currently Veins 5.1, SUMO 1.10 (1.8 is reccommended), OMNeT++ 5.6.2 on Windows 10.


# Installation
## SUMO
1. Download and extract the compatible [SUMO](https://sumo.dlr.de/docs/Downloads.php) 
2. Create a copy of the extracted folder `C:\Users\user\src\sumo-1.8.0`.
3. Run the executable found under `C:\Users\user\src\sumo-1.8.0\bin\sumo.exe` or run the executable installer file.
4. Download [Microsoft Visual C++ 2010 Redistributable Package (x86)](http://www.microsoft.com/download/en/details.aspx?id=5555) (Currently running Visual C++ 2015)
5. Open the SUMO GUI and examples can be found under `docs/examples`
6. ** Follow the [Windows build instructions](https://sumo.dlr.de/docs/Installing/Windows_Build.html)**
7. 

## OMNeT++
1. Download and extract the compatible [OMNett++](https://omnetpp.org/download/)
2. Run the command `<file location>\omnetpp-5.6.2\mingwenv.cmd`
3. In the command window `./configure`
4. Examine for errors `make`
5. Start `omnetpp`
5. Examples in `<SUMO install location>/docs/tutorials`

## Veins
1. Download and extract the compatible [Veins](https://veins.car2x.org/tutorial/)
2. Run `omnettpp` in the ming command window. 
3. Open Veins in `File > Import > General > Existing Projects into Workspace` select and unpack the framework.
4. Finish
5. Select 'Project > Build All' in the OMNeT++ IDE

# Setup  
1. In OMNeT++ Ming window test SUMO by changing to `<veins install location>/veins-5.1/examples/veins`
2. `/c/Users/graha/sumo-1.8.0/bin/sumo.exe -c erlangen.sumo.cfg`, this will tell you if SUMO is successful. 
3. To run the veins DEMO `<veins install location> -vv -c /c/Users/graha/sumo-1.8.0/bin/sumo.exe`
4. Go to OMNeT++ and select `veins > examples > veins > omnetpp.ini` and run as simulation.#

# New Project
[Video Playlist - Defeated Engineer](https://www.youtube.com/watch?v=Ffd8RrK2wu0&list=PLJfaBuRXBgpd6Qg4hqS2Ul9blAYYFx5XG&index=2)
[Dr. Joanne Skiles Youtube Channel](https://www.youtube.com/watch?v=mGvhbrw05sQ)
1. Start SUMO 
2. Start OMNet++ 
3. Open the omnetpp.ini
4. Create a new directory or project under Veins Examples as an empty project.
5. Copy the three generated files into workspace.omnettpp folder
6. Go to the 
7. edit .launchd.xml and enter 

`<?XML version="1.0"?> <!-- debug config -->
<launch>    <copy file ="<>.net.xml"/>
   <copy file ="<>.rou.xml"/>
   <copy file ="<>.poly.xml"/>
   <copy file ="<>.sumocfg" type="config"/>
</launch>`

8. Copy the veins example files `antenna.xml` and `config.xml` into workspace folder
9. OMNeT++ create a new empty Network File `New File/Netwrok Description File (NED)` and place in the same project folder. 
10. Copy text in the veins example file `RSUExampleScenario.ned` and place in the new NED. Modify as needed (e.g. Netowork class name changes)
11. Right-click on the project name, select properties and go to Project References. Select the `veins` checkbox
12. Copy the veins example `omnetpp.ini` file. 
13. Change the network name to the NED network class name. 
14. Update the `Obstacle parameters` to `*.obstacles.debug = false`
15. Update the `TraCIScenarioManager parameters` to the correct launch config filename 
16. Modify the file as needed for accidents, RSUs, Beacons, nodes, viability, and more. 
17. To enable beacons modify the .ini file and copy the following code into `veins/modules/application/traci/MyVeinsApp.cc` file 

`
void MyVeinsApp::onBSM(DemoSafetyMessage* bsm){
if (hasStopped==false){
  traciVehicle->setSpeedMode(0x1f);
  traciVehiccle->setSpeed(0);
  hasStopped==true;
}
else{
  traciVehicle->setSpeedMode(0x1f);
  traciVehiccle->setSpeed(20);
  hasStopped==false;
}
`

18. Add `bool hasStopped;` in the `MyVeinsApp.h` file
19. Refresh and save the current work. 
20. set the SUMO_HOME


## Results 
1. Results are found under `veins/results/<results name>.vec` this will create a new analysis. 
2. Browse data and view specific vehicles. 
3. Right-click and select plot on the data you would like to plot (e.g. vector) and a graph will be generated in a new tab. More can be selected with SHIFT/CTRL and clicking. 
4. To customize the graph right-click and modify as needed.
5. Adding the data you would like to a dataset can be done by right-clicking in the data tab. Charts can be created this way as well.
6. You can right-click this highlighted data and export. 
7. 




# Starting a Project 
1. If you are using instant veins start the virtual machine, if not proceed to step 2.
2. Start SUMO. The command can also be used for this `<veins location>/sumo-launchd.py -vv -c <Sumo location>/bin/sumo.exe` 

`C:\Users\graha\Downloads\veins-master\veins-master\sumo-launchd.py -vv -c C:\Users\graha\Downloads\sumo-win64extra-1.8.0\sumo-1.8.0\bin\sumo.exe`

3. Open the project in OMNeTT++, Open MingMW and run `omnetpp`

`C:\Users\graha\Downloads\omnetpp-5.6.2-src-windows\omnetpp-5.6.2\mingenv.cmd`

4. Gather the OSM Map 
5. Convert the OSM File `--osm-files /src/Orlando.osm --output-file Orlando.net.xml --geometry.remove --roundabouts.guess --ramps.guess --junctions.join --tls.guess-signals --tls.discard-simple --tls.join`
6. Create Random Trips `randomTrips.py -n Orlando.net.xml -e 1000 -o Orlando.trips.xml`
7. Create Routes `duarouter -n Orlando.net.xml --route-files Orlando.trips.xml -o Orlando.rou.xml --ignore-errors`
8. Create or copy the SUMO configuration folder `cfg.sumo`
9. You can convert your .osm to poly [here.](https://github.com/xobx-cherif/Sumo-OpenStreetMap/blob/master/README.md)

Workspace Location `C:\Users\graha\Downloads\veins-5.1\veins-veins-5.1\examples\veins`

# Notes 
* Randomly Generate Routes `/home/veins/src/sumo/tools/randomTrips.py -n Orlando.net.xml -r Orlando.rou.xml --random` 
* Custom Parameters - https://www.youtube.com/watch?v=0SwZJvbY_4o&t=185s
* Example parameter - https://github.com/bbpatil/simple_hubswitch

# Assignment 1 
**a) A real-world map: OpenStreetMap.**
- This is accomplished by exporting a map of your choice from [OpenStreetMap](https://www.openstreetmap.org/#map=2/71.4/-96.7)
- Convert the OSM File `--osm-files /src/Orlando.osm --output-file Orlando.net.xml --geometry.remove --roundabouts.guess --ramps.guess --junctions.join --tls.guess-signals --tls.discard-simple --tls.join`


**b) A set of mobile nodes, vehicles, that will move around the map. Each vehicle must have an independent destination for it to traverse the region.**
- This is possible in SUMO by default. 

**c) One or more Roadside Units (RSU) deployed on the region.**
- This is set in the omnetpp.ini file under Source and RSU Settings.

**d) Vehicles must send beacon messages (periodic control messages) to the RSU.**
- This is set in the omnetpp.ini file under Source and RSU Settings and accomplished when the run is set to withBeaconing

**e) RSUs must reply back to the beacon messages.**
- This is set in the omnetpp.ini file under Source and RSU Settings and Mobility settings.

**f) Students should report the total number of messages, the number of beacon messages, and the number of reply messages, packet delivery ratio (general and per vehicle).**
- Results are found under 'veins/results/<results name>.vec '

**g) Additional – to add a LTE or 5G tower in the simulation scenario.**
- https://veins.car2x.org/documentation/modules/
