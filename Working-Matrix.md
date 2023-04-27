| Environment       |    Laptop           |    Laptop VM        |   Desktop          |   Desktop  VM      |
| ----------------- | ------------------- | ------------------- |------------------- |------------------- |
| **Omnet++ 5.7**   | ------------------- | ------------------- |------------------- |------------------- |
|  - Samples        | :heavy_check_mark:  |                     |                    | :heavy_check_mark: |
|  - SUMO V1.16     | :heavy_check_mark:  |                     |                    | :heavy_check_mark: |
|  - Veins V5.2     | :heavy_check_mark:  |                     |                    | :heavy_check_mark: |
|  -  Priority      |                     |                     |                    | :heavy_check_mark: |
| **Omnet++ 6.0**   | ------------------- |-------------------- |------------------- |------------------- |
|  - Samples        |                     |                     |                    | :x:                |
|  - SUMO V1.16     |                     |                     |                    | :x:                |
|  - Veins V5.2     |                     |                     |                    | :x:                |
|  - Simu5G V1.2    |                     |                     |                    | :x:                |
|  - INET 4.3.2     |                     |                     |                    | :x:                |
|  - Connectivity   |                     |                     |                    | :x:                |
| **Omnet 6 pre11** | ------------------- |-------------------- |------------------- |------------------- |
|  - Samples        |                     |                     |                    | :heavy_check_mark: |
|  - SUMO V1.16     |                     |                     |                    | :heavy_check_mark: |
|  - Veins V5.2     |                     |                     |                    | :x:                |
|  - Simu5G V1.2    |                     |                     |                    | :heavy_check_mark: |
|  - INET 4.3.2     |                     |                     |                    | :heavy_check_mark: |
|  - Connectivity   |                     |                     |                    | :heavy_check_mark: |


# Feature Vector Parameters 
 cOutVector hopCountVector;
    hopCountVector.setName("counter");
    count = 0;


| Parameter         |    Priority         |    Connectivity     |   Final Output     |   Vector           | 
| ----------------- | ------------------- | ------------------- |------------------- |------------------- |
| Time              | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Vehicle ID        | :heavy_check_mark:  | :heavy_check_mark:  | :heavy_check_mark: |                    |
| RSU ID            |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Distance          |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Next Distance     |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Position General  |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Position X        |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Position Y        |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Direction         |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Acceleration      |                     |                     |                    |                    |
| Velocity          |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Vehicle Width     |                     |                     |                    |                    |
| Vehicle Length    |                     |                     |                    |                    |
| Broadcast Radius  |                     |                     |                    |                    |
| Closest RSU       |                     | :heavy_check_mark:  |                    |                    |
| # Hops to RSU     | :heavy_check_mark:  |                     |                    |                    |
| RSU Stay Time     |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| RSSI              |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Car Table         |                     | :heavy_check_mark:  | :heavy_check_mark: |                    |
| Density(#vehicles)|                     | :heavy_check_mark:  |                    |                    |                 
|                   |                     |                     |                    |                    |
|                   |                     |                     |                    |                    |
|                   |                     |                     |                    |                    |
|                   |                     |                     |                    |                    |


# NED IMPORTS 

import inet.networklayer.configurator.ipv4.Ipv4NetworkConfigurator;  
import inet.networklayer.ipv4.RoutingTableRecorder;  
import inet.node.inet.AdhocHost;  
import inet.node.inet.Router;  
import inet.node.inet.StandardHost;  
import inet.node.ethernet.Eth10G;  

import simu5g.world.radio.LteChannelControl;  
import simu5g.common.carrierAggregation.CarrierAggregation;  
import simu5g.nodes.Upf;  
import simu5g.common.binder.Binder;  
import simu5g.nodes.NR.gNodeB;  
import simu5g.nodes.cars.Car;  


import org.car2x.veins.nodes.Scenario;  
import org.car2x.veins.nodes.RSU;  
//import org.car2x.veins.nodes.Car;  
//import org.car2x.veins.nodes.CellularTower;  
import org.car2x.veins.base.connectionManager.ConnectionManager;  
import org.car2x.veins.base.modules.BaseWorldUtility;  
import org.car2x.veins.visualizer.roads.RoadsCanvasVisualizer;  
import org.car2x.veins.modules.world.annotations.AnnotationManager;  


import simu5g.veins_inet.src.veins_inet.VeinsInetManager;  

 