This page will give descriptions of the Simulator Components and how each component works: 

# SUMO - Simulation of Urban MObility
It is a simulation tool for setting up maps, networks, and configurations. For our general research this will support Omnet++.

[SUMO Tutorials](https://sumo.dlr.de/docs/Tutorials/index.html) 

 **NOTE:** Not necessary to understand how SUMO works in research as it is primarily set up and supports Omnet++ connectivity. This will be important if you would like to add/modify another map (rou.xml), network (net.xml), or configuration (sumo.cfg) into the environment.

# The Objective Modular Network Testbed (Omnet++) 
It is an object-oriented modular discrete event network simulation framework. It has a generic architecture used in various domains. This is a tool for writing simulations. Well-written modules are reusable and resemble LEGO blocks. Files are typically divided between `/src/` and `/simulations` folders.

[Omnet++ Tutorials](https://docs.omnetpp.org/tutorials/tictoc/part1/)

* **Configuration (in)** Are cleanly separated from the model and experiments; describe the configuration parameters (boolean, string, numeric, XML data trees, which may also be described in NED files. The network is commonly specified in this file, e.g. `[General] network = Network.` 

* **Network Description File (NED)** Are considered constant files that, together with C++ files, describe the structure (gates, parameters, etc.) of the simulation model in the [NED language](https://doc.omnetpp.org/omnetpp/manual/index.html#cha:ned-lang), including simple modules, connections, and assembly. NED lets the user declare simple modules and connect and assemble them into compound modules. The user can label some compound modules as networks or self-contained simulation models. Channels are another component type whose instances can also be used in compound modules. Features include: Interfaces, Hierarchical, Component-Based, Inheritance, Packages, Inner types, and Metadata annotations. Gates may also be referred to as ports in this section. Anything notated with @ (extends/overrides with the C++ file) defines the properties in NED and can be attached to files, modules, parameters, gates, connections, and another object/parameter values.

* **C Files/Simple Modules (cc/h)** Define the behaviour and files, containing simple module implementations and other code; These compile object (o) files. 

* **Message Definitions (msg)** Define a message type and add data fields to translate message definitions into full-fledged C++ classes.

* **Makefile** This takes the NED file and generates an h, cc, and msg file. 




* **Simulation Programs** are built with Simulation Kernel and User interface to translate a msg file to C++ using opp_msgc to create a simulation executable. Then NED files are loaded dynamically when the simulation program starts.

## Omnetpp Distribution 
  * **omnetpp/**         OMNeT++ root directory
    * **bin/**          OMNeT++ executables
    * **include/**       header files for simulation models
    * **lib/**           library files
    * **images/**        icons and backgrounds for network graphics
    * **doc/**           manuals, readme files, license, APIs, etc.
      * **ide-customization-guide/** how to write new wizards for the IDE
      * **ide-developersguide/** writing extensions for the IDE
      * **manual/**      manual in HTML
      * **ned2/**        DTD definition of the XML syntax for NED files
      * **tictoc-tutorial/**  introduction into using OMNeT++
      * **api/**         API reference in HTML
      * **nedxml-api/**  API reference for the NEDXML library
      * **parsim-api/**  API reference for the parallel simulation library
    * **src/**           OMNeT++ sources
      * **sim/**         simulation kernel
        * **parsim/**    files for distributed execution
        * **netbuilder/** files for dynamically reading NED files
      * **envir/**       common code for user interfaces
      * **cmdenv/**      command-line user interface
      * **qtenv/**       Qt-based user interface
      * **nedxml/**      NEDXML library, opp_nedtool, opp_msgtool
      * **scave/**       result analysis library, opp_scavetool
      * **eventlog/**    eventlog processing library
      * **layout/**      graph layouter for network graphics
      * **common/**      common library
      * **utils/**       opp_makemake, opp_test, etc.
    * **ide/**           Simulation IDE
    * **python/**        Python libraries for OMNeT++
      * **omnetpp/**     Python package name
        * **scave/**     Python API for result analysis
	...
    * **test/**          Regression test suite
      * **core/**        tests for the simulation library
      * **anim/**        tests for graphics and animation
      * **dist/**        tests for the built-in distributions
      * **makemake/**    tests for opp_makemake
      ...
    * **ide/**           Simulation IDE
      * **features/**    Eclipse feature definitions
      * **plugins/**     IDE plugins (extensions to the IDE can be dropped here)
      ...
    * **samples/**     directories for sample simulations
      ...
    * **contrib/**     directory for contributed material
      * **akaroa/**    Patch to compile akaroa on newer gcc systems
      * **topologyexport/**  Export the topology of a model in runtime
      ...

# INET Framework
It is an Open-Source Model library for Omnet++ simulations. It provides protocols(IEEE 802.11, MANET, MPLS, LTE, etc. ), agents, and other research models. 

[INET Tutorials](https://inet.omnetpp.org/Tutorials.html)


# Vehicles in Network Simulation (Veins) 
It is an Open-Source Framework for Omnet++ network simulations. It is based on Omnet++ and SUMO for a road traffic simulator. It extends a comprehensive suite of Inter-Vehicle Communication(IVC) simulation models.

[Veins Tutorials](https://veins.car2x.org/tutorial/)

[Veins Tutorial Paper](https://www.cms-labs.org/bib/sommer2019veins/sommer2019veins.pdf)

[Run in Singularity](https://veins.car2x.org/tutorial/#batch)




# Simu5G 
A 5G Newe Radio (NR) library is based on Omnet++ and INET simulator frameworks. It offers models, frameworks and interfaces. 

[Simu5G Tutorials](http://simu5g.org/guides.html)

