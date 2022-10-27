# Resource Information 
[Link ](https://github.com/MohaiminEhsan/Priority-Based-Resource-Allocation) to source information 

# Architecture Diagram
[Terastructure](https://app.terrastruct.com/diagrams/277976814) ---README CONVERTER
[YWorks](https://www.yworks.com/yed-live/?file=https://gist.githubusercontent.com/jegraham/f0054e80356e1120dc6c803f3ecde5c0/raw/bd19e81e1edfc508ff531dd0cd35c79228c83714/Priority)--uml diagram

# Requirements 
* Veins 5.0 
* Omnet++ 5.5.1 --> Works in 5.7 
* Sumo 1.2.0
* Instant Veins: Veins 5.0, Omnet++ 5.5.1, Sumo 1.2.0, INET 4.1.1, Veins_INET

# Setup 
* Simulator Installation and Configuration: [Steps Here](https://github.com/jegraham/Playbook/wiki/VEINS-Simulator-Ubuntu-Setup)
* Import the [Project Files](https://github.com/MohaiminEhsan/Priority-Based-Resource-Allocation) to source information 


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