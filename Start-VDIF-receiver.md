The VDIF sender/receiver code are in the `sdbe/software/sgcomm subdirectory`, and the main receiver program is in sgcomm_rx_test.c.

To run the VDIF receiver on Mark6:
  1. Ensure that [libscatgat](https://github.com/anyoung/scatter-gather) is available and that its location is listed in `$LD_LIBRARY_PATH`.
  2. In the `sgcomm` subdirectory, run `make clean sgrx` to compile the VDIF receiver.
  3. For each instance of the VDIF receiver use the command `./sgrx -o <scan_name.vdif> -a <ip_addr> -p <port> -d <csv_disk_list> -m <csv_mod_list> -l <log_filename>`. One instance should be run with ip_addr=192.168.10.63, port=56323, csv_mod_list="1,2"; the other instance should be run with ip_addr=192.168.10.65, port=56325, csv_mod_list="3,4". Both instances should use csv_disk_list="0,1,2,3,4,5,6,7". The parameter scan_name.vdif is the filename that is used for all the VDIF files that belong to the scatter-gather group. If `-l <log_filename>` is not specified logging information is written to stdout, otherwise logging is written to the specified file; use different filenames for the two instances. See `./sgrx --help` for more information.

Example:

    ./sgrx -o h30gl_Sm_089-0810.vdif -a 192.168.10.63 -p 54323 -d "0,1,2,3,4,5,6,7" -m "1,2" -l stdout.log.0
    ./sgrx -o h30gl_Sm_089-0810.vdif -a 192.168.10.65 -p 54325 -d "0,1,2,3,4,5,6,7" -m "3,4" -l stdout.log.1
