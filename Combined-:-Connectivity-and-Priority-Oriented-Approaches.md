# Work Summary 
Dynamically cluster vehicles by mapping an urban center and time through a stochastic/MDP-based model. Allowing for improved connection, service delivery, and cloud systems. The network, composed of 5G and WAVE, dynamically implements the attributes to cluster and determine patterns over time.

Page 10/83 


Low latency, fast connection, secure communication, and high coverage at the same time have become a challenge for V2X



# Attributes 
* **Distance:** Is the distance between a vehicle and infrastructure (e.g. cell tower).
* **Received signal strength:** Is determined based on the exchange of messages and time.
* **Time:** Is the vehicle's length within range.
* **Connection Degree:** Is a vehicle's connection with its neighbours.

* ** :** 
* ** :**
* ** :**

# Areas of Expansion
- Does this work in a rural setting?



# Overview
* [Architecture Diagram and Overviews](https://app.terrastruct.com/diagrams/277976814) `--> Convert to Readme`
* [Initial Environment Setup](https://github.com/jegraham/Playbook/wiki/VEINS-Simulator-Ubuntu-Setup)
* [Priority-Oriented Approach](https://github.com/jegraham/Playbook/wiki/Priority-Based-Resource-Allocation-Notes)
* [Connectivity-Oriented Approach](https://github.com/jegraham/Playbook/wiki/Connectivity-Oriented-Notes)

# Requirements 
* Veins 5.2 
* Omnet++ 6
* Sumo 5G 1.2.0
* Inet 4.3.2
* Instant Veins: Veins 5.2 Omnet++ 5.7/6/56.2, SimuLTE, 1.2.0, Sumo 1.11.0, Veins_Inet, Inet 4.2.8/4.3.5/3.8.1

# Work Steps 
1. Install and Configure environment for Priority and Connectivity Works 
2. Upgrade Prioity-Oriented Approach to Omnetpp 6.0.x as --msg4 is no longer supported in Omnetpp 6+ (Only supports --msg6). 
     a. Make changes to the `src/veins/modules/applications/traci/TraCIDemo11Message.msg` file
3. 
