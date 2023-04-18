
# Start SUMO 
`/usr/src/veins-veins-5.2/bin/veins_launchd -vv -c /usr/share/sumo/bin/sumo`

# Start Omnetpp
`cd Omnet++/omnetpp-5.7/`  
`source setenv`  
`./configure`  
`make cleanall`  
`make`  


# GNN Example
[Collab URL](https://colab.research.google.com/drive/1ongi6z4svn-01z2Y5_2EN53ob9EsHE3N#scrollTo=xGP9FC2TTEKl)

# TensorBoard
Go to the directory that the run output is stored and execute `tensorboard --logdir=runs`  
Once complete the dashboard is viewed [at your local URL](http://localhost:6006/)