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

# Requirements 
* Veins 5.2 
* Omnet++ 6
* Sumo 5G 1.2.0
* Inet 4.3.2
* Instant Veins: Veins 5.2 Omnet++ 5.7/6/56.2, SimuLTE, 1.2.0, Sumo 1.11.0, Veins_Inet, Inet 4.2.8/4.3.5/3.8.1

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
8. Import the veins project (3 and 4) into instant veins 
* `Home>1-<Project Name>`
9. Veins project is located in 
* `Computer > home > src > veins`

**Status: Working on testing import**



# Local Machine Option
1. VM Compatibility [here](https://github.com/sommer/veins/releases)
2. Download and Release Notes [here](https://veins.car2x.org/documentation/instant-veins/)
3. Run the 5.0 Instant Simulator after download
4. Simu5G [install](http://simu5g.org/)

# Starting Simulator
1. Start SUMO with a command or by selecting the "sumo-launched" application
* `../veins/src/veins/sumo-launchd.py -vv -c Home/src/sumo/bin/sumo.exe`
2. Open the project in OMNeTT++, Open MingMW and run omnetpp
* `../veins/src/omnetpp-5.7/mingwenv.cmd`
3. Run the `omnetpp`
4. 

ROADBLOCK: Unable to start Ming command window


