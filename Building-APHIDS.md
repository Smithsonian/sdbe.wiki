# Overview
The APHIDS pre-processing software comprises of three main components:
1. Code that runs on Mark6s to read-and-transmit (`sgtx`) / receive-and-write (`sgrx`) VDIF data. The source files are in the [software/sgcomm](https://github.com/sma-wideband/sdbe/tree/master/software/sgcomm) directory.
   * This code is dependent on the shared library `libscatgat.so` which can be built from source available here: [scatter-gather](https://github.com/anyoung/scatter-gather)
2. Code that runs on the GPU server (the machine generally called _hamster_ in this set of documents). The source files are in the [software/aphids](https://github.com/sma-wideband/sdbe/tree/master/software/aphids) directory.
   * This code mainly compiles into a shared library `aphids.so`
   * The shared library is used by [hashpipe](https://github.com/david-macmahon/hashpipe) to instantiate various threads / shared buffers that form the main parts of the pre-processing pipeline running on the GPU server (i.e. receiving and unpacking VDIF, doing the GPU-based processing, repacking and transmitting VDIF)
   * Execution of the pipeline is streamlined by the script `aphids_start.py` which starts a `hashpipe` instance with the appropriate command-line arguments to run APHIDS.
3. Top-level Python scripts that run on Mark6s / GPU server that coordinate the execution of different software components through communication via a redis server. These scripts are in the [software/scripting](https://github.com/sma-wideband/sdbe/tree/master/software/scripting) directory.

# Building
## Mark6 software
1. Provide scatter-gather header files / shared library
   1. Clone the [scatter-gather](https://github.com/anyoung/scatter-gather) repo
   2. Build scatter-gather shared library as per the instructions
   3. Note the location of header files (e.g. `scatgat.h`) and the compiled shared library (`libscatgat.so`)
2. Clone the [sdbe](https://github.com/sma-wideband/sdbe) repo
3. Navigate to software/sgcomm
4. Build all targets by calling `make clean all EXTERN_I=<path>/<to>/<scatgat>/<headers> EXTERN_L=<path>/<to>/<scatgat>/<lib>`
## GPU server software
1. Install hashpipe
   1. Clone the hashpipe commit [ac77d03](https://github.com/david-macmahon/hashpipe/tree/ac77d03737c7a349b7900d94eabe7ce5d4ac2726)
   2. Follow the instructions in the INSTALL file
   3. It is likely that some minor code edits may be required, specifically on `moosh` (2018) it was necessary to add the keyword `static` on line 54 to the function definition `set_exit_status`.
2. Make sure other dependencies are met:
   1. Some (newer than circa 2014) CUDA development tools
   2. Redis development libraries (on `moosh` 2018 the package `libhredis-dev` satisfied this dependency)
3. Navigate to software/aphids
4. Make sure network parameters in the source files correspond to the system configuration (see commit [05b4933](https://github.com/sma-wideband/sdbe/commit/05b4933f6116e73762c1228d47ea883012d1b738) for a recent change to accommodate the newly adopted setup)
4. Build all targets by calling `make clean all NET_HAMSTER=1 GPU_MULTI=1`