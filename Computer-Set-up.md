The purpose of this document is to establish a standard set of procedures for setting up the servers in the BDD Model Car project. 

**FOR ADMINS ONLY**

## Installed software:
- Install most up to date version of Ubuntu 16.04 for amd64:
    
    http://releases.ubuntu.com/16.04/ubuntu-16.04.2-desktop-amd64.iso

- CUDA Toolkit 8.0  [LD_LIBRARY_PATH=???] [FIXME: how to?]
- cuDNN 5.1  [CUDA_NOME=???]  [FIXME: how to?]
#### Assorted utilities: 
- Install Cuda Profiling Tools
    ```
    sudo apt-get install libcupti-dev
    ```
#### Install All Dependencies for Running Training Code
- Install nvidia-enabled docker:
    ```
    wget https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.1/nvidia-docker_1.0.1-1_amd64.deb 
    sudo dpkg -i nvidia-docker_1.0.1-1_amd64.deb
    ```
- Install Python Docker Environment for our Code:
    ```
    sudo docker pull tpankaj/bdd-pytorch  # will take awhile
    ```

- Update Ubuntu

- Start ssh server

Establish IP Address for computer:
- FIXME: how to?

Securing Computer from Attacks
- FIXME??

How to deal with SSH keys?

* For Users *

- In your bash_profile/zshrc, declare environment variables for CUDA/cuDNN/python.

- Users will be expected to install their own python/tensorflow/pytorch/etc.  Recommendation:
Install the anaconda python 3.x distribution 
https://www.continuum.io/downloads#linux


Network Setup