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

# Adjust Neds 
##Inet>linklayer>ppp.ned

//        @statistic[transmissionState](title="tx state"; source=transmissionStateChanged; record=timeavg,vector; interpolationmode=sample-hold);
//        @statistic[txPk](title="packets transmitted"; source=packetSentToLower; record=count,"sum(packetBytes)","vector(packetBytes)"; interpolationmode=none);
//        @statistic[rxPkOk](title="packets received OK"; source=rxPkOk; record=count,"sum(packetBytes)","vector(packetBytes)"; interpolationmode=none);
//        @statistic[packetDropIncorrectlyReceived](title="packet drop: incorrectly received"; source=packetDropReasonIsIncorrectlyReceived(packetDropped); record=count,sum(packetBytes),vector(packetBytes); interpolationmode=none);
//        @statistic[packetDropInterfaceDown](title="packet drop: interface down"; source=packetDropReasonIsInterfaceDown(packetDropped); record=count,sum(packetBytes),vector(packetBytes); interpolationmode=none);
//        @statistic[rcvdPkFromHl](title="packets received from higher layer"; source=packetReceivedFromUpper; record=count,"sum(packetBytes)","vector(packetBytes)"; interpolationmode=none);
//        @statistic[passedUpPk](title="packets passed to higher layer"; source=packetSentToUpper; record=count,"sum(packetBytes)","vector(packetBytes)"; interpolationmode=none);



##simu>stack>phy>ltephy.ned
servingcell

##simu>stack>mac>ltemac.ned
avgservedblockdl
avgservedblockul

##simu5g>src>veins_inet>veinsinetapplicationbase.ned
packet sent 
packet received 
throughput
packetsent 
rcvdpklifetime

## veins>src>veins>modules>mobility>traci>traCImobility.cc & .h
posx 
posy 


##inet>queueing>queue>packetqueue.ned
queueing time
packetsent 
packetreceived
packet pulled 
packet pushed