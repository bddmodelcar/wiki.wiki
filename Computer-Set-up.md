The purpose of this document is to establish a standard set of procedures for setting up the servers in the BDD Model Car project. 

**FOR ADMINS ONLY**

## Setup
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
#### Other

- Update Ubuntu

#### Setup SSH Server
- Install OpenSSH Server and Curl
    ```
    sudo apt-get install openssh-server curl
    ```
- Get secure sshd_config from @sauhaardac 's GitHub Gists
    ```
    sudo curl https://gist.githubusercontent.com/sauhaardac/017f6b26b3826299109f8be42aa1602e/raw/7b895873720af196535a4f56720aefdd5b7f25e1/sshd_config > /etc/ssh/sshd_config
    ```
- Start ssh server
    ```
    sudo service ssh restart
    ```

#### Establish IP Address for computer:
- Ask network adminstrator for static IP
- Set IP Address following [this guide](http://www.configserverfirewall.com/ubuntu-linux/ubuntu-set-static-ip-address/)

#### Securing Computer from Attacks
- Install UFW
    ```
    sudo apt-get install ufw
    ufw disable
    ufw default deny
    ufw allow ssh # for ssh, open ports for other services as well
    ufw allow http
    ufw allow https
    ufw enable
    ```
- Set Strict Password Policy following [this guide](https://help.ubuntu.com/16.04/serverguide/user-management.html)

#### Setup Public Key for Each User
```
wget user_public_key  # download public key of user (need to get from actual user)
sudo cat user_public_key >> /home/user/.ssh/authorized_keys
```