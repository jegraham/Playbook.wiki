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
`sudo apt install libnvidia-common-515 libnvidia-gl-515 nvidia-driver-515`  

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

[PyTorch Tutorial](https://pytorch.org/tutorials/beginner/blitz/cifar10_tutorial.html)




# TensorFlow
[TensorFlow Install Steps](https://www.tensorflow.org/install)
[TensorFlow Extra (make sure CUDNN is installed](https://www.tensorflow.org/install/pip)
[TensorFlow Build](https://www.tensorflow.org/install/source#install_python_and_the_tensorflow_package_dependencies)

Install the Dependencies for the TensorRT packages 
`sudo apt-get install -y --no-install-recommends build-essential cmake git libatlas-base-dev libboost-all-dev libopencv-dev python3-dev python3-numpy python3-pil python3-wheel python3-pip`


[TensorRT Documentation](https://docs.nvidia.com/tao/tao-toolkit-archive/tlt-30/text/tensorrt.html)  
Download TensorRT [here](https://developer.nvidia.com/nvidia-tensorrt-8x-download)  

Extract the file   
`sudo dpkg -i <package-name>.deb`  

Confirm the package is installed   
`dpkg -l | grep TensorRT`  

Install TensorRT  
`sudo apt-get install tensorrt`  
`sudo apt-get install python3-libnvinfer-dev python3-libnvinfer-plugin-dev python3-libnvinfer-samples uff-converter-tf`  



# OmnetPy 

# Veins-Gym


