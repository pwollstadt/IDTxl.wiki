Download or clone the [latest version](https://github.com/pwollstadt/IDTxl) from GitHub, unpack and run (from the folder containing IDTxl's setup.py file)

```shell
pip3 install setup.py
```

or

```shell
pip3 install -e setup.py
```

for 'editable' mode.

(If for some reason this does not work, go to one directory level above and run:
```shell
pip3 install -e IDTxl
```
or whatever you called the directory you cloned the code to.

## Requirements

* python 3.4.3+
* numpy
* scipy
* cffi
* h5py (requires [libhdf5-dev](http://packages.ubuntu.com/trusty/libhdf5-dev))

IDTxl provides both CPU- and GPU-accelerated estimators, you have to install the requirements for at least one of the two setups. If you plan on using the GPU estimators, install:

* pyopencl 2015.1 (see this [installation guide](https://wiki.tiker.net/PyOpenCL/Installation/Linux), it is recommended to install pyopencl via your distribution's package manager or from within an anaconda environment as described [here](https://documen.tician.de/pyopencl/misc.html#installation))

If you plan on using the CPU estimators, install:

* [JPype1 0.6.2](https://pypi.python.org/pypi/JPype1) (requires `g++`, and `python-dev`)
* java jdk 1.6+ (e.g. openjdk)
* libffi-dev

If you want to use IDTxl's plotting routines, install:
* networkx
* matplotlib

If you want to use the Tartu PID estimator, install:
* ecos
* the platform has to support `numpy.float128`

**Note:** Newer versions of JPype1 will most likely work, they just haven't been tested yet.
Don't confuse jpype1 (which you'll need for IDTxl) with either jpype, or jpype1-py3. If you installed pyopencl from within an anaconda environment, it may happen that pyopencl doesn't find the OpenCL driver (`pyopencl.cffi_cl.LogicError: clGetPlatformIDs failed: <unknown error -1001>`). In this case, you have to copy the *.icd files from /etc/OpenCL/vendors to [PATH_TO_ANACONDA]/envs/[ENVIRONMENTNAME]/etc/OpenCL/vendors, see [here](https://documen.tician.de/pyopencl/misc.html#using-vendor-supplied-opencl-drivers-linux).

## Step-by-step installation of Python packages on Ubuntu
IDTxl has been tested on the following Ubuntu releases:
* 14.04 (java)
* 15.10 (java, opencl)
* 15.04
* 16.04 (in progress)

Installing the required python packages can be done via Ubuntu's package management program apt-get. It should be as easy as running:

```bash
sudo apt-get install python3-numpy python3-scipy python3-cffi python3-h5py python3-networkx python3-seaborne

#GPU
sudo apt-get install python3-pyopencl

#CPU
sudo apt-get install g++
sudo apt-get install python3-dev
sudo apt-get install python3-jpype1 #if it fails, try sudo pip3 install jpype1
```

## Windows users

good luck! :)
