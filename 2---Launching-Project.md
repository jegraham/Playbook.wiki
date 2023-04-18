
# Start SUMO 
`/usr/src/veins-veins-5.2/bin/veins_launchd -vv -c /usr/share/sumo/bin/sumo`

# Start Omnetpp
`cd Omnet++/omnetpp-5.7/`  
`source setenv`  
`./configure`  
`make cleanall`  
`make`  

# TensorBoard
Go to the directory that the run output is stored and execute `tensorboard --logdir=runs`  
Once complete the dashboard is viewed [at your local URL](http://localhost:6006/)