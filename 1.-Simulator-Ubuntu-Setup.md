# Dual-Boot Setup 
Instructions to configure a dual boot setup on a Windows System are found [here](https://linuxconfig.org/how-to-install-ubuntu-20-04-alongside-windows-10-dual-boot)


## Install Simulation of Urban MObility (SUMO) 1.2.0 or Latest (1.14)
* [Download Links SUMO](https://sumo.dlr.de/docs/Downloads.php)
* `sudo add-apt-repository ppa:sumo/stable`
* `sudo apt-get update`
* `sudo apt-get install sumo sumo-tools sumo-doc`
* **_TEST:_** Open the SUMO GUI and examples can be found under docs/examples

##  The Objective Modular Network Testbed (OMNeT++)
* Download Links [Event Based Simulator (OMNeT++)](https://omnetpp.org/download/)
* [Installation Guide (Page 8, 17, Additional packages page 22)](https://doc.omnetpp.org/omnetpp/InstallGuide.pdf)
* Add prerequisite packages 
  * `sudo apt-get update`
  * `sudo apt-get install software-properties-common`
  * `sudo apt-add-repository universe`
  * `sudo apt-get update`
  * `sudo apt-get install python-pip`

  * `sudo apt-get install build-essential clang lld gdb bison flex perl \ python3 python3-pip qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools \ libqt5opengl5-dev libxml2-dev zlib1g-dev doxygen graphviz` 
  * `sudo apt-get install osgearth libosgearth-dev`
  * `sudo apt-get install libopenscenegraph-dev`
  * `sudo apt-get install mpi-default-dev`
  * `sudo apt-get install build-essential gcc g++ bison flex perl tcl-dev tk-dev blt libxml2-dev zlib1g-dev default-jre doxygen graphviz openmpi-bin libopenmpi-dev libpcap-dev autoconf automake libtool libproj-dev libgdal1-dev libfox-1.6-dev libxerces-c-dev `
  * `sudo apt -f install`
  * `sudo apt install libpq-dev gdal-bin libgdal-dev`
* Set the environment path 
   * `cd ~/Desktop/1-Simulator_Research/0-Simulators/Omnet++/omnetpp-6.0-linux-x86_64/omnetpp-6.0` & `source setenv`
* To set the environment variables permanently, edit .profile or .zprofile in your home
directory and add a line something like this:
   * `[ -f "$HOME/omnetpp-6.0/setenv" ] && source "$HOME/omnetpp-6.0/setenv"`
* Configure `./configure`
* Install any missing files, first install required swig, python, python3-posix-ipc, libopenscenegraph-dev
* Complete the build by making `make` in order to take advantage of multiple processor cores `make -j8` can be used.
* Verify the install 
   * `cd samples/aloha`
   * `./aloha`
* Start `omnetpp` or add to the desktop 
   * `make install-menu-item` 
   * `make install-desktop-icon`
* Change the mode
   * ` make MODE=release`
   * ` make MODE=debug`
* If you encounter this message, choose 
   * `Project > Properties > C/C++ Build > Tool Chain Editor` `> Current toolchain > GCC for OMNeT++.`

### Recompiling Omnet++
* Recompile everything - Change the OMNeT++ directory and edit the configure.user 
  * `./configure` 
  * `make cleanall` 
  * `make`
* Recompile a single library 
  * `make clean`
  * `make`

## Vehicles in Network Simulation (Veins)
* [Veins download](https://veins.car2x.org/tutorial/)
* Start SUMO 
* Start Omnetp++ Run `omnetpp`
* Import the veins project by selecting `file > Import > General: Existing Projects into Workspace`
* Build project `Project > Build All`

[Steps to run in Singularity](https://veins.car2x.org/tutorial/#batch)

## Additional Projects and Packages
* Import the additional projects and packages by selecting `file > Import > General: Existing Projects into Workspace`
* Build project `Project > Build All`


# Starting a Project
* Start SUMO. The command can also be used for this 
   * Sumo CLI _**Permissions may need to be granted to files**_
       * THESIS Command '~/Desktop/Simulator_Files/Thesis/Connectivity_\(Simple\)/veins\(1\)/veins/bin/veins_launchd -vv -c /usr/share/sumo/bin/sumo`
       * OLD Command `~/Desktop/1-Simulator_Research/0-Simulators/Veins/veins-5.2/veins-veins-5.2/sumo-launchd.py -vv -c /usr/share/sumo/bin/sumo`
       * NEW Command `~/Desktop/1-Simulator_Research/0-Simulators/Veins/veins-5.2/veins-veins-5.2/bin/veins_launchd -vv -c /usr/share/sumo/bin/sumo`
   * Sumo GUI `~/Desktop/1-Simulator_Research/0-Simulators/Veins/veins-5.2/veins-veins-5.2/sumo-launchd.py -vv -c /usr/share/sumo/bin/sumo_gui`
make 
* Open Omnet++ via command line `omnetpp` or GUI

*** 
## Additional Notes and Commands
_**Gather the OSM Map**_
_**Convert the OSM File --osm-files /src/Orlando.osm --output-file Orlando.net.xml --geometry.remove --roundabouts.guess --ramps.guess --junctions.join --tls.guess-signals --tls.discard-simple --tls.join**_
_**Create Random Trips randomTrips.py -n Orlando.net.xml -e 1000 -o Orlando.trips.xml**_
_**Create Routes duarouter -n Orlando.net.xml --route-files Orlando.trips.xml -o Orlando.rou.xml --ignore-errors**_
_**Create or copy the SUMO configuration folder cfg.sumo**_
_**You can convert your .osm to poly [here.](https://github.com/xobx-cherif/Sumo-OpenStreetMap/blob/master/README.md)**_
_**Workspace Location C:\Users\graha\Downloads\veins-5.1\veins-veins-5.1\examples\veins**_


