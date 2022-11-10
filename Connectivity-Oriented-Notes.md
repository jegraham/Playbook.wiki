# Work Summary 
Dynamically cluster vehicles with the implementation of SDVN for dynamic regions and time through a stochastic/MDP-based model. Allowing for improved connection, service delivery, and cloud systems. The network, composed of 5G and WAVE, dynamically implements the attributes to cluster and determine patterns over time. Results show that the more spares, the larger the clusters are to accommodate the lack in the network. The more dense the clusters, there will be as many resources are closer together.

Conducted various phases of research ranging from K-means, DBScan, and dynamic clustering to MDP Fog Management Modeling


* **Connectivity:** RSU and 5G BS record position, speed, direction, recording time, surrounding neighbour vehicles, and several vehicle information acquisitions. Indicator parameters include; next distance (predicts next position of vehicle), RSU stay time (time of vehicle will be in RSU range), RSSI indicator (signal strength), and connection degree (how densely connected the current vehicle is). When clustering, the node/vehicle with the best connectivity is assigned to the cluster.
    * **Merging Clusters:** Merge two adjacent small size (<5%) clusters to improve connectivity and stability. If the clusters are close enough, the original merged cluster is deleted, and a new one is added to the total cluster.
    * **Splitting Clusters:** Split large and uneven-dense clusters using k-means. 
    * **Region/Connectivity Ranking:** considers the distance, time, RSSI, and cluster centrality parameters to weigh and rank the cluster connectivity. The higher the number, the better the connectivity and generally picks the best clusters. The optimal clusters will show high performance and connectivity throughout various timestamps.


* **Vehicles:** Defined as connecting directly to RSU/5G base stations. 
* **Core/Center Node:** Defined to connect to either the header node and RSU simultaneously, this improves the reliability of nodes by redundancy. 
* **Central Fog Controller:** The node that vehicles communicate with and provides responses based on behaviour and historical data. This can connect directly to the cloud. 
* **SDVN/Fog Supervision Model:** Is the layer between the network and software layer. It provides a connectivity assessment within the area, seeking vehicles/clusters of vehicles to compute service requests. This also implements MDP to verify and measure node connection status amongst each cluster to perform service matching. (Also summarized as SDVN + 5G + DSRC). 
* **Region Connectivity Status:** Regular connectivity-based communication within a region and is definite, meaning mobility-based. 
* **MDP Modeling:** Clusters vehicles to estimate the likelihood of performance and uncertainty of cluster variation. Ultimately this determines which clusters are suitable for long-term stable and efficient service demands. Formulas used include Bellman and Bellman's optimal principle. 
* **Rewards:** Directly indicate the best clustering reliability regarding vehicular connectivity.
* **Transition Discounts:** Future iterations dealing with the expected total discount reward.
* **Policies:** Implements Markov policy.The MDP model uses optimal actions based on conditional transition probabilities to obtain The optimal policy, which optimistically estimates the connectivity transfer metric in the clustering algorithm
* **Fog Estimation:** Inductive greedy search process based on Bellman's optimal principle to determine the best strategy for subsequent decisions based on the initial state and decision. The algorithm searches the given reward matrix for the optimal convergence approach.
* **Region-based Connectivity Ranking Strategy:** Uses the metrics ranking and ratio to assess the model based on the transmission and MDP model performance. Compares the best and worst clusters. The clusters in the top category show high connectivity, strong signals, stability, and abundant connection resources. The Ratio evaluates how the clusters’ connectivity changes in the future.

* **K-Means Clustering Algorithm:** Combines with vehicular connectivity and merges/splits over time.
* **DSRC:** Is the primary network for vehicle networking and interconnection to collect and analyze interaction data. 
* **5G:** Is more comprehensive than DSRC as it offers a range of connectivity and signal propagation advantages for data transmission. 
* **MDP Short-term Communication Prediction:** Relies on the connectivity history of vehicles and infrastructure to determine connectivity. This is improved by adding a clustering classification and rating.
* **Fog Management Policy:** Maps the MDP model to define regions to perform an evaluation of regional connectivity predictions. 
* **Fog/Region Selection:** Clustering vehicles with K-Means and DB-Scan algorithms. This requires an estimated future position (linear regression), RSU time, Received Signal Strength Indication (RSSI), and average vertex degree.
* **MDP Mapping:** Clusters individual vehicles with a related RSU. This mapping type requires the central vehicle to remain connected to the RSU for efficient service. The main idea is the cluster has to choose it's actions and maximize the total reward. 

Veins - DSRC Protocol, connections. connects SUMO, and Omnet
Simu5G - 5G network BS and LTE
SUMO & Omnet - mobility and network connectivity definitions. 
Pg 52/83


# Attributes 
* **Distance:** Is the distance between a vehicle and infrastructure (e.g. cell tower).
* **Received signal strength:** Is determined based on the exchange of messages and time.
* **Time:** Is the vehicle's length within range.
* **Connection Degree:** This is a vehicle's connection with its neighbours.


# Calculations & Algorithms
* **Linear Regression for Distance:** Euclidean distance between V2V and V2R every 10 seconds. Also calculates linear regression & velocity equation for vehicle speed & saved past position --> Determine the direction of the vehicle (right 0 degrees, front 90 degrees, left 180 degrees, rear 270 degrees).
* **RSSI** in the receiver is always negative; the smaller the value, the higher the sensitivity. The sender will always be positive, and the higher the number, the higher the power. 
* **Estimated Time in Communication Range:** Calculates the dwell time within a signal coverage and includes location, velocity, and time. 
* **Connection Degree:** Monitors the connectable devices within the communication range by counting the broadcasted messages to neighbouring devices at each time segment. 

# Areas of Expansion
- Resource Allocation assigned by the Fog Manager - Improve the Fog Manager's consciousness on resource allocation.

# Resource Information 

1. Simple: V2V, and V2RSU. RSU and vehicles will support data to the controller to make clusters. (instant-veins-5.1.2)
* [Veins (1)](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/veins(1).zip)
* [My Project (3)](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/myProject(3).zip)
 
2. Hard:  V2V, V2RSU, and vehicle to 5G Tower. We add 5G to support the program. Made the clusters more reliable, but much more complicated than before. Must use(OMNET++6, Veins 5.2, INET4.3.2, and Simu5G1.2)
* [Veins 5.2](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/veins-5.2.zip)
* [Sumo 1.2.0](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/Simu5G-1.2.0.zip)
* [Inet 4.3.2](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/inet-4.3.2-src.zip)
* [My Project (4)](https://brocku-my.sharepoint.com/personal/pyan_brocku_ca/Documents/Attachments/myProject%284%29.zip)

3. ISO for VM Available - Reach out to Penghan 
* `sudo su`
* `export PATH=/home/omnetpp-6.0pre11/bin:$PATH` OR `export PATH=/home/girl-boss/Desktop/Simulator_Files/Omnetpp/omnetpp-6.0-linux-x86_64/omnetpp-6.0/bin:$PATH`
* `omnetpp`
* `python 'home/paul/Downloads/veins-5.2/veins-veins-5.2/sumo-launchd.py' -vv -c '/usr/bin/sumo-gui'`
* Run the configuration from `Simu5G/simulations/NR/cars/omnetpp.ini`

# Architecture Diagram
[Architecture Diagram](https://app.terrastruct.com/diagrams/277976814)

# Requirements 
* Veins 5.2 
* Omnet++ 6
* Sumo 5G 1.2.0
* Inet 4.3.2
* Instant Veins: Veins 5.2 Omnet++ 5.7/6/56.2, SimuLTE, 1.2.0, Sumo 1.11.0, Veins_Inet, Inet 4.2.8/4.3.5/3.8.1

# Setup 
* Simulator Installation and Configuration: [Steps Here](https://github.com/jegraham/Playbook/wiki/VEINS-Simulator-Ubuntu-Setup)
* Import the [Project Files](https://github.com/jegraham/Playbook/wiki/Connectivity-Oriented-Notes#resource-information) to source information 


`sudo apt install build-essential dkms linux-headers-$(uname -r)`
`sudo apt-get install build-essential cland lld gdb bison flex perl python3 python3-pip qtbase5-dev qtchoser qt5-qmake qtbase5-dev-tools`
`python3 -m pip install --user --upgrade numpy pandas matplotlib scipy seaborn posix_ipc`

`-m -u Qtenv -n ../../../emulation:../..:../../../src:../../../../inet-4.3.2-src/inet4.3/src:../../../../inet-4.3.2-src/inet4.3/examples:../../../../inet-4.3.2-src/inet4.3/tutorials:../../../../inet-4.3.2-src/inet4.3/showcases:../../../../veins-5.2/veins-veins-5.2/examples/veins:../../../../veins-5.2/veins-veins-5.2/src/veins -x inet.emulation;inet.showcases.visualizer.osg;inet.showcases.emulation;inet.clock.common;inet.clock.model;inet.visualizer.osg;inet.examples.voipstream;inet.clock.oscillator;inet.examples.emulation;inet.transportlayer.tcp_lwip;inet.applications.voipstream;inet.clock.base;inet.examples.clock;inet.transportlayer.tcp_nsc --image-path=../../../images:../../../../inet-4.3.2-src/inet4.3/images:../../../../veins-5.2/veins-veins-5.2/images -l ../../../src/simu5g -l ../../../../inet-4.3.2-src/inet4.3/src/INET -l ../../../../veins-5.2/veins-veins-5.2/src/veins --debug-on-errors=true omnetpp.ini`


`-m -u Qtenv -n ./home/girl-boss/Desktop/Simulator-files/Thesis/VM_Share/inet/showcases/emulation../..:../../../src:../../../../inet/src:../../../../inet/examples:../../../../inet/tutorials:../../../../inet/showcases:../../../../veins/examples/veins:../../../../veins/src/veins -x inet.emulation;inet.showcases.visualizer.osg;inet.showcases.emulation;inet.clock.common;inet.clock.model;inet.visualizer.osg;inet.examples.voipstream;inet.clock.oscillator;inet.examples.emulation;inet.transportlayer.tcp_lwip;inet.applications.voipstream;inet.clock.base;inet.examples.clock;inet.transportlayer.tcp_nsc --image-path=../../../images:../../../../inet-4.3.2-src/inet4.3/images:../../../../veins-5.2/veins-veins-5.2/images -l ../../../src/simu5g -l ../../../../inet-4.3.2-src/inet4.3/src/INET -l ../../../../veins/src/veins --debug-on-errors=true omnetpp.ini`








# Troubleshooting 
* _**Description Resource Path Location	Type Version mismatch! Probably this file was generated by an earlier version of nedtool: `make clean` should help. MacPkt_m.h /veins/src/veins/base/messages	line 16 C/C++ Problem**_
    *  Copy the MacPkt_m.h from the original file directory into the Omnet++ environment. `make clean`, In Omnet++ Clean, Clean NED Files, Rebuild

* _**Description Resource Path Location	Type make[1]: *** [Makefile:218: ../out/clang-debug/src/veins/base/modules/BaseMacLayer.o] Error 1 veins C/C++ Problem**_
    *  Copy the BaseMacLayer.h from the original file directory into the Omnet++ environment. `make clean`, In Omnet++ Clean, Clean NED Files, Rebuild

* _**Description Resource Path Location	Type make[1]: *** [Makefile:120: ../out/clang-release/src/clusterAlgrithms/DBSCAN.o] Error 2	myProject C/C++ Problem**_
    *  

* _**Description Resource Path	Location Type make: *** [Makefile:36: all] Error 2 veins		 	C/C++ Problem**_
   * 

* _**'EthernetSignal': unknown base class 'Classname' **_
  * Copy the default inet import statements to the problematic inet or verify that the file being imported is in the file path of the specified.
  * Moved the PhysicalLayer Folder from Environment up to the inet folder (Better then adding environment. to the import and package error lines)
  *  Rebuild once the import commands are corrected.







