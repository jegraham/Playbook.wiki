# PyTorch Install (Ubuntu 22.04) 

## Prerequisites 

Verify your gpu is cuda enable check  
`lspci | grep -i nvidia` 

Remove preview installation before proceeding  
`sudo apt-get purge nvidia*`  
`sudo apt remove nvidia-*`  
`sudo rm /etc/apt/sources.list.d/cuda*`  
`sudo apt-get autoremove && sudo apt-get autoclean`  
`sudo rm -rf /usr/local/cuda*`  

`sudo apt-get update`  
`sudo apt-get upgrade`  

Import packages   
`sudo apt-get install g++ freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev python3-pip`    
`sudo add-apt-repository ppa:graphics-drivers/ppa`    
`sudo apt update`  


## CUDA V11.7 Install 
Additional documentation [here](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)  
Install Nvidia Driver with dependencies  
`sudo apt install libnvidia-common-515  
sudo apt install libnvidia-gl-515  
sudo apt install nvidia-driver-515  
`

CUDA Install [Steps link](https://developer.nvidia.com/cuda-11-7-0-download-archive)  
`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin`  
`sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600`  
`wget https://developer.download.nvidia.com/compute/cuda/11.7.0/local_installers/cuda-repo-ubuntu2204-11-7-local_11.7.0-515.43.04-1_amd64.deb`  
`sudo dpkg -i cuda-repo-ubuntu2204-11-7-local_11.7.0-515.43.04-1_amd64.deb`  
`sudo cp /var/cuda-repo-ubuntu2204-11-7-local/cuda-*-keyring.gpg /usr/share/keyrings/`  
`sudo apt-get update`  


Alternatively these steps  
`wget https://developer.download.nvidia.com/compute/cuda/11.7.0/local_installers/cuda_11.7.0_515.43.04_linux.run`  
`sudo sh cuda_11.7.0_515.43.04_linux.run`  

Install CUDA  
`sudo apt-get install linux-headers-$(uname -r)`  
`sudo apt-get -y install cuda-11-7`  

Ensure the system is using the correct nvidia driver path  
`echo 'export PATH=/usr/local/cuda-11.7/bin:$PATH' >> ~/.bashrc`  
`echo 'export LD_LIBRARY_PATH=/usr/local/cuda-11.7/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc`  
`source ~/.bashrc`  
`sudo ldconfig`  
`reboot`  


## cuDNN 8.5 Install 
Ensure you are registered [here](https://developer.nvidia.com/developer-program/signup)  
[Download Here](https://developer.nvidia.com/cudnn)  
Extract and run the download   
`tar -xzvf cudnn-11.5-linux-x64-v8.5.0.56.tgz`  

copy the following files into the cuda toolkit directory.  
`sudo cp -P cuda/include/cudnn.h /usr/local/cuda-11.7/include`  
`sudo cp -P cuda/lib/libcudnn* /usr/local/cuda-11.7/lib64/`  
`sudo chmod a+r /usr/local/cuda/include/cudnn*.h /usr/local/cuda/lib64/libcudnn*`  
`export LD_LIBRARY_PATH=/usr/local/cuda/lib64:$LD_LIBRARY_PATH`  
`export CPATH=/usr/local/cuda/include:$CPATH`  
`source ~/.bashrc`  

Verify the install    
`cat /usr/local/cuda/include/cudnn_version.h | grep CUDNN_MAJOR -A 2`  

### Anaconda Install   
[Download Here](https://www.anaconda.com/products/distribution#linux)  

`sha256sum Anaconda<version>-Linux-x86_64.sh`  
`bash Anaconda<version>-Linux-x86_64.sh`  
Select 'accept'  
Once install is complete reopen the terminal window. Test the installation 
`conda --version`  



Set up Anaconda/conda environment  
`conda create --name pytorch`  
`conda activate pytorch`  


Install PyTorch with GPU CUDA 11.7 support   
`conda install pytorch torchvision torchaudio cudatoolkit=11.1 -c pytorch -c conda-forge`



## PyTorch 1.12.1 
Verify CUDA an cuDNN Install   
`nvidia-smi`  
`nvcc -V`  

[Install PyTorch](https://pytorch.org/get-started/locally/)   
`pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu117`  

Conda Install option   
`conda install pytorch torchvision torchaudio pytorch-cuda=11.7 -c pytorch -c nvidia`  


## Verify Install 
CUDA install verification  
`nvidia-smi`  
`nvcc -V`  

PyTorch and GPU setup verification  
`python`  

`import torch`  
`print(torch.cuda.is_available())`  


`import torch`  
`x = torch.rand(5, 3)`  
`print(x)`  





# Latest Steps 
[Follow these steps](https://gist.github.com/primus852/b6bac167509e6f352efb8a462dcf1854)
[Cudnn not installing with above steps ] (https://askubuntu.com/questions/1429895/cannot-install-cudnn-8-5-0-96-on-ubuntu-22-04-shows-the-public-cuda-gpg-key-do)

[CUdnn Steps](https://medium.com/geekculture/install-cuda-and-cudnn-on-windows-linux-52d1501a8805#68ce)

# Sager Kudrick steps -

Install Cuda 11.7 Toolkit: https://developer.nvidia.com/cuda-11-7-0-download-archive
(I originally downloaded the latest version, however pytorch only seems to be compatible with 11.6 and 11.7)- if you installed the .exe that has 120 in the name you'll need to uninstall this and ensure you install the 117 .exe version, that should have 117 in the .exe name

Install pytorch- if you go to https://pytorch.org/ and scroll down, you can select your OS, package, language, and compute platform and it'll generate the install commands for you

I chose stable->Windows->Pip->Python->CUDA 11.7 and it generated this command to paste into my terminal: "pip3 install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu117"

In order to get mine to work after initially installing it wrong, I also had to pip uninstall torch, torchvision, and torchaudio before pasting the pytorch install into my terminal to finally get it working

I've also read that you can still encounter the error if you don't have an appropriate GPU...in which case, prior to having CUDA installed I was able to run https://github.com/pytorch/opacus/blob/main/examples/imdb.py

with python imdb.py --device=cpu
rather than python imdb.py --device cuda:0

Hope this helps, let me know if you still have any problems















# Conda
[Conda Install - Successful on Desktop ](https://docs.anaconda.com/anaconda/install/linux/)

[Conda Install](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)

May need to enable the .sh file with these steps - [chmod + x command](https://www.wikihow.com/Execute-INSTALL.sh-Files-in-Linux-Using-Terminal#:~:text=In%20Ubuntu%2C%20right%2Dclick%20the,%2C%22%20and%20then%20click%20Close.&text=Once%20you%20make%20install.sh,by%20double%2Dclicking%20the%20file.)


# PyTorch 
[Follow above steps for Cuda/Nvidia and then add this if driver mismatch](https://linuxconfig.org/how-to-install-cuda-on-ubuntu-20-04-focal-fossa-linux)

[Cuda Install](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=deb_local)

[Cuda Examples](https://github.com/nvidia/cuda-samples)

[MLNX_OFED Install](https://docs.nvidia.com/networking/display/MLNXOFEDv531050/Installing+Mellanox+OFED#InstallingMellanoxOFED-ofedinstallationusingapt-getInstallingMLNX_OFEDUsingapt-get)

[PyTorch Prerequisites](https://github.com/pytorch/pytorch#from-source)

[PyTorch Basics](https://varhowto.com/install-pytorch-ubuntu-20-04/#PyTorch_Ubuntu_20_04)

To test the PyTorch install call `python` or `python3` in the command line and enter the sample commands of `import torch` `torch.cuda.is_available()`

[PyTorch Tutorial](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)




# TensorFlow
[TensorFlow Install Steps](https://www.tensorflow.org/install)
[TensorFlow Extra (make sure CUDNN is installed](https://www.tensorflow.org/install/pip)
[TensorFlow Build](https://www.tensorflow.org/install/source#install_python_and_the_tensorflow_package_dependencies)

# OmnetPy 

# Veins-Gym


