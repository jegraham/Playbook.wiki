# Resource Information 
[Link ](https://github.com/MohaiminEhsan/Priority-Based-Resource-Allocation) to source information 

# Requirements 
* Veins 5.0 
* Omnet++ 5.5.1
* Sumo 1.2.0
* Instant Veins: Veins 5.0, Omnet++ 5.5.1, Sumo 1.2.0, INET 4.1.1, Veins_INET

# Instant Veins Setup Option
1. Download Instant Veins 5.0 & VMWare 
2. Run the OVA file in VMWare 
3. Enable file sharing [instructions here](https://docs.vmware.com/en/VMware-Workstation-Pro/16.0/com.vmware.ws.using.doc/GUID-D6D9A5FD-7F5F-4C95-AFAB-EDE9335F5562.html)
4. Shared folder is located in 
* `Computer > mnt > hgsf`
5. Create the shared folder 
* `sudo mkdir -p /mnt/hgfs/` 
6. Allow access to the shared folder 
* `sudo /usr/bin/vmhgfs-fuse .host:/ /mnt/hgfs/ -o subtype=vmhgfs-fuse,allow_other`
7. Take a snapshot of the pre-import and include date
8. Import the veins project into instant veins 
* `Home>1-<Project Name>`
9. Veins project is located in 
* `Computer > home > src > veins`

**Status: Working on testing import**


# Steps to Install and Run 
1. VM Compatibility [here](https://github.com/sommer/veins/releases)
2. Download and Release Notes [here](https://veins.car2x.org/documentation/instant-veins/)
3. Run the 4.7.1 Version 
4. Proceed with [upgrading](https://veins.car2x.org/documentation/upgrading/) to 5.0 
5. Run the 5.0 Instant Simulator after download

# Starting Simulator
1. Start SUMO with a command or by selecting the "sumo-launched" application
* `../veins/src/veins/sumo-launchd.py -vv -c Home/src/sumo/bin/sumo.exe`
2. Open the project in OMNeTT++, Open MingMW and run omnetpp
* `../veins/src/omnetpp-5.7/mingwenv.cmd`
3. Run the `omnetpp`
4. 

ROADBLOCK: Unable to start Ming command window