
# Install Simulation of Urban MObility (SUMO) 1.2.0 or Latest (1.14)
* [Download Links SUMO](https://sumo.dlr.de/docs/Downloads.php)
* `sudo add-apt-repository ppa:sumo/stable`
* `sudo apt-get update`
* `sudo apt-get install sumo sumo-tools sumo-doc`
* **_TEST:_** Open the SUMO GUI and examples can be found under docs/examples

# OMNeT++ / Vehicles in Network Simulation (Veins)
* Download Links [Event Based Simulator (OMNeT++)](https://omnetpp.org/download/)
* [Installation Guide (Page 8, 17, Additional packages page 22)](https://doc.omnetpp.org/omnetpp/InstallGuide.pdf)
* Add prerequisite packages 
  * `sudo apt-get update`

* Set the environment path `cd ~/Desktop/1-Simulator_Research/0-Simulators/Omnet++/omnetpp-6.0-linux-x86_64/omnetpp-6.0` & `source setenv`
* To set the environment variables permanently, edit .profile or .zprofile in your home
directory and add a line something like this:
`[ -f "$HOME/omnetpp-6.0/setenv" ] && source "$HOME/omnetpp-6.0/setenv"`
* Configure `./configure`
* Install any missing files, first install required swig, python, python3-posix-ipc, libopenscenegraph-dev
* Complete the build by making `make` in order to take advantage of multiple processor cores `make -j8` can be used.
* Verify the install `cd samples/aloha` then `./aloha`
* Start `omnetpp` or add to the desktop 'make install-menu-item` & `make install-desktop-icon`
* If you encounter this message, choose `Project > Properties > C/C++ Build > Tool Chain Editor`
`> Current toolchain > GCC for OMNeT++.`

# Recompiling Omnet++
* Recompile everything - Change the OMNeT++ directory and edit the configure.user `./configure` `make cleanall` & `make`
* Recompile a single library - `make clean` & `make`
*




