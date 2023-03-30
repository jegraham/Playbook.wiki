#PyTorch Install (Ubuntu 22.04) 
* Install CUDA - 
* Install CudNN - 
* 

`#!/bin/bash`

`### steps ####`
`# verify the system has a cuda-capable gpu`
`# download and install the nvidia cuda toolkit and cudnn`
`# setup environmental variables`
`# verify the installation`
`###`

`### to verify your gpu is cuda enable check`
`lspci | grep -i nvidia`

`### If you have previous installation remove it first. `
`sudo apt-get purge nvidia*`
`sudo apt remove nvidia-*`
`sudo rm /etc/apt/sources.list.d/cuda*`
`sudo apt-get autoremove && sudo apt-get autoclean`
`sudo rm -rf /usr/local/cuda*`

`# system update`
`sudo apt-get update`
`sudo apt-get upgrade`

`# install other import packages`
`sudo apt-get install g++ freeglut3-dev build-essential libx11-dev libxmu-dev libxi-dev libglu1-mesa libglu1-mesa-dev`

`# first get the PPA repository driver`
`sudo add-apt-repository ppa:graphics-drivers/ppa`
`sudo apt update`

`# install nvidia driver with dependencies`
`sudo apt install libnvidia-common-515`
`sudo apt install libnvidia-gl-515`
`sudo apt install nvidia-driver-515`

`wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/cuda-ubuntu2204.pin`
`sudo mv cuda-ubuntu2204.pin /etc/apt/preferences.d/cuda-repository-pin-600`
`sudo apt-key adv --fetch-keys https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/3bf863cc.pub`
`sudo add-apt-repository "deb https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2204/x86_64/ /"`
`sudo apt-get update`

 `# installing CUDA-11.7`
`sudo apt install cuda-11-7 `

`# setup your paths`
`echo 'export PATH=/usr/local/cuda-11.7/bin:$PATH' >> ~/.bashrc`
`echo 'export LD_LIBRARY_PATH=/usr/local/cuda-11.7/lib64:$LD_LIBRARY_PATH' >> ~/.bashrc`
`source ~/.bashrc`
`sudo ldconfig`

`# install cuDNN v11.7`
`# First register here: https://developer.nvidia.com/developer-program/signup`

`CUDNN_TAR_FILE="cudnn-linux-x86_64-8.5.0.96_cuda11-archive.tar.xz"`
`wget https://developer.nvidia.com/compute/cudnn/secure/8.5.0/local_installers/11.7/cudnn-linux-x86_64-8.5.0.96_cuda11-archive.tar.xz`
`tar -xzvf ${CUDNN_TAR_FILE}`

`# copy the following files into the cuda toolkit directory.`
`sudo cp -P cuda/include/cudnn.h /usr/local/cuda-11.7/include`
`sudo cp -P cuda/lib/libcudnn* /usr/local/cuda-11.7/lib64/`
`sudo chmod a+r /usr/local/cuda-11.7/lib64/libcudnn*`

`# Finally, to verify the installation, check`
`nvidia-smi`
`nvcc -V`

`# install Pytorch (an open source machine learning framework)`
`pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu117`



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


