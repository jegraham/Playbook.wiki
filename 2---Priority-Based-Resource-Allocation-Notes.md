# Work Summary 
 Focus on priority-queue-based hierarchical resource allocation method to control: fog, controller, and vehicles. Priorities are based on the request's deadline, distance, direction, and location. These are then assigned into a three-tier queue (high, medium, and low). The research aims to reduce the overall response time and total cost for servicing requests by granting the ability to prioritize which requests belong in which order of the queue. The queue also ensures it is always active and attempts to eliminate starvation.

* **Vehicle:** Submits and receives requests to be processed
* **Controller:** Manages fog-to-vehicle communication and resource allocation. This will update the fog of any changes to the vehicle's status and send the current request process to the vehicle from the fog. 
* **Fog:** Receives the list of fogs and allocates requests to fogs in that ranked order to fulfill requests. If the vehicle's status changes, the fog list will be updated, and resources will be redistributed. 
* **Prioritization:** Focus on the important and urgent first. This takes place on the fog controller due to the computational power required to process.


# Attributes
* **Deadline of the request:** A set deadline by the vehicle that determines when the request is most significant and after the set time will no longer be required. 
* **Distance:** This is the euclidean distance between the car and roadside units. This value is dynamic as the vehicles are constantly moving. 
* **Connection:** Strength of the connection between V2R. The stronger the signal, the higher the priority. This will use the received signal strength indicator (RSSI) to detect. 

# Areas of Expansion
- Implement more communication styles (5G, Wi-FI, Cellular, etc.)
- Implement speed considerations? 
- Identification of shadows, route loss, time, jamming, and other interferences?


# Resource Information 
[Link ](https://github.com/MohaiminEhsan/Priority-Based-Resource-Allocation) to source information 

# Architecture Diagram
[Terastructure](https://app.terrastruct.com/diagrams/277976814) ---README CONVERTER

# Requirements 
* Veins 5.0 
* Omnet++ 5.5.1 --> Works in 5.7 
* Sumo 1.2.0
* Instant Veins: Veins 5.0, Omnet++ 5.5.1, Sumo 1.2.0, INET 4.1.1, Veins_INET

# Setup 
* Simulator Installation and Configuration: [Steps Here](https://github.com/jegraham/Playbook/wiki/VEINS-Simulator-Ubuntu-Setup)
* Import the [Project Files](https://github.com/MohaiminEhsan/Priority-Based-Resource-Allocation) to source information 

# Upgrade to Omnet 6.x
* Open Project in 6.x
* Paste File BasePhysLayer.ned into the Omnetpp `veins-cdt/src/veins/base/physLayer/BasePhysLayer.ned`
* 



# Troubleshooting 
* _**Type Declarations are not needed with imports, try invoking the message compiler in legacy (4.x) mode using --msg4 option.**_
    * This is only supported in previous versions to 6.x. The current solution is to use Omnet++ 5.5 or 5.7. Need to find a workaround to get this working in 6.x with the --msg6. 

* _**Cannot Convert unit none to 's' (seconds)**_
    * Ensure you are using a version lower then Omnet++ 6.x, such as, 5.7.

* _**Unknown type 'POA' for field 'poa' in 'AirFrame' --OR-- Unknwon type 'Signal' for field 'signal' in 'AirFrame'**_
    * Ensure you are using a version lower then Omnet++ 6.x, such as, 5.7.

* _**MakeFile Errors**_
    * Conduct a `make clean` on the Omnet++ install location and a clean & rebuild on the project in the running Omnet++.

* _**veins.h file unknown**_
    * Copy the veins.h from the file structure (or original file structure) and paste into the Omnet++ veins.h file. Clean and rebuild the project. 