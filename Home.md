Welcome to the IDTxl wiki!

Installation and Requirements
-----------------------------

Download or clone the [latest version](https://github.com/pwollstadt/IDTxl) from GitHub, unpack and run 

```shell
pip3 install setup.py
```

or

```shell
pip3 install -e setup.py
```

for 'editable' mode.

### OS
IDTxl has been tested on the following Linux releases:
* 14.04 (java)
* 15.10 (java, opencl)
* 15.04 (cuda - hacks necessary to compile our pycuda code: set change $CUDA_HOME, change allowed gcc version for CUDA in cuda's setup files)

### Requirements
Basic requirements for the use of JIDT estimators:
* python 3.4.3+
* JPype1 0.6.1
* cffi 1.1.22
* mpi4py 1.3.1
* numpy 1.8.2
* scipy 0.14.1

Optional requirements for GPU-accelarated estimators:
* pyopencl 2015.1
* pycuda 2015.1.3
* spyder 2.3.5.2

Non-Python requirements
* java jdk 1.6+ (e.g. openjdk)

### Pitfalls
Don't use Anaconda as it doesn't provide jpype1 


Developer's section
-------------------

* [Testing](https://github.com/pwollstadt/IDTxl/wiki/Testing)
* [Package IDTXL](https://github.com/pwollstadt/IDTxl/wiki/IDTxl-Packaging)