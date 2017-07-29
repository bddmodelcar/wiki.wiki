The purpose of this document is to establish a standard set of procedures for setting up the servers in the BDD Model Car project. 

*For admins*


Installed software:
- Recent version of ubuntu [FIXME: Version?]
- CUDA Toolkit 8.0  [LD_LIBRARY_PATH=???] [FIXME: how to?]
- cuDNN 5.1  [CUDA_NOME=???]  [FIXME: how to?]
- Assorted utilities: 
- - $ sudo apt-get install libcupti-dev  [cuda profiling]
- - FIXME: Add to list as appropriate

- Update ubuntu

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