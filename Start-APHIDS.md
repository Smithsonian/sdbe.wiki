The APHIDS code is in `sdbe/software/aphids` subdirectory.

To run APHIDS on hamster:
  1. Ensure that the source code in `sdbe/software/sgcomm` subdirectory is available.
  2. In the `aphids` subdirectory, run `make clean all NET_HAMSTER=1 GPU_MULTI=1` to compile APHIDS. Ensure that the location of the `sgcomm` source code is added to the include path for compilation of net-threads (using the `-I` option for `gcc`). (The values of `NET_HAMSTER` and `GPU_MULTI` do not matter, these parameters should just be defined.)
  3. Run `./aphids_start.py -i <ID> --in-type net --inout-type gpu --out-type net`. `<ID>` is the identifier for the current APHIDS instance.