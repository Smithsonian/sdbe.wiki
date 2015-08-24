The VDIF sender/receiver code are in the `sdbe/software/sgcomm subdirectory`, and the main sender program is in sgcomm_tx_test.c.

To run the VDIF receiver on Mark6:
  1. Ensure that [libscatgat](https://github.com/anyoung/scatter-gather) is available and that its location is listed in `$LD_LIBRARY_PATH`.
  2. In the `sgcomm` subdirectory, run `make clean sgtx` to compile the VDIF sender
  3. Run one instance of the VDIF sender using the command `./sgtx <scan_name.vdif> <search_pattern> <ip_addr> <port>`. `<ip_addr>` and `<port>` define the socket created by APHIDS for receiving VDIF packets, and should be `192.168.10.10` and `12345`, respectively. `<scan_name.vdif>` is the names of all VDIF files that belong to the scatter-gather group of a single scan. `<search_pattern>` defines a format string used to build the search path for scatter gather files, and for SWARM data this should be `/mnt/disks/%u/%u/swarm/%s`.

Example:

    ./sgtx h30gl_Sm_089-0810.vdif /mnt/disks/%u/%u/swarm/%s 192.168.10.10 12345 > stdout.log