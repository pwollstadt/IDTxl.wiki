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

### OS
IDTxl has been tested on the following Linux releases:
* 14.04 (java)
* 15.10 (java, opencl)
* 15.04 (cuda - hacks necessary to compile our pycuda code: you will have to change $CUDA_HOME, and change the allowed gcc version for CUDA in cuda's setup files)

### Requirements
Basic requirements for the use of JIDT estimators:
* python 3.4.3+
* numpy 1.8.2
* scipy 0.14.1
* JPype1 0.6.1 (requires Java, `g++`, and `python-dev`, see [here](http://jpype.readthedocs.org/en/latest/install.html))
* cffi 1.1.22
* h5py 2.5.0 (requires [libhdf5-dev](http://packages.ubuntu.com/trusty/libhdf5-dev))
* mpi4py 1.3.1

Note: Newer versions of these packages will most likely work, they just haven't been tested yet. 

Optional requirements for GPU-accelarated estimators:
* pyopencl 2015.1
* pycuda 2015.1.3

Non-Python requirements
* java jdk 1.6+ (e.g. openjdk)
* libffi-dev

### Pitfalls
* Don't use Anaconda as it doesn't provide jpype1
* Don't confuse jpype1 (which you'll need for IDTxl) with either jpype, or jpype1-py3 