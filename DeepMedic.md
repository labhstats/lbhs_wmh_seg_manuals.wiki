Most information can be found here: https://github.com/Kamnitsask/deepmedic

### Deviation CUDA in installation: (Specifically on Debian 9.4)
* Debian uses Synaptic Package Manager to install Nvidia Cuda Toolkit: https://packages.debian.org/stretch/devel/nvidia-cuda-toolkit (and graphic drivers https://wiki.debian.org/NvidiaGraphicsDrivers)  
* Not 100% clear which PATH is supposed to be given to NVCC and LIBCUBLAS.SO. (Synaptic Package Manager can help, maybe...)
* Not profit?

### TinyCNN CPU run:
* Do "pip install cython" before "pip install ." in the Conda environment; this removed some warning messages; but not sufficiently.
* Remember to be activate the Conda environment created in the installation procedure when you want to run models.
* It is unclear what goes wrong.


### Deviation in installation: (Specifically on Window ??)
* TBA when actually done. IF actually done on rumored Tesla card.
* 