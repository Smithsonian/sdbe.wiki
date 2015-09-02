To run APHIDS using automation scripts:
  1. Setup:
    1. Startup scripts need to be run on all three machines: ctrl_rx.py (requires sgrx on path) on writing Mark6, ctrl_tx.py (requires sgtx on path) on reading Mark6, and ctrl_aphids.py (requires aphids_start.py on path) on hamster; all three scripts also require ctrl_shared.py on path.
    2. Startup scripts use the redis server on hamster for communication, and assumes connecting to default address:port (localhost:6379) on each machine connects to that server. This is achieved by forwarding the default server address on each machine to that of the actual server on hamster.
  2. Running:
    1. Run `ctrl_rx.py` in python on writing Mark6.
    2. Run `ctrl_aphids.py` in python on hamster.
    3. Run `ctrl_tx.py filter1 filter? filter*` on reading Mark6. The optional filter arguments limits the scan names to be processed to the union of those that match searches similar to `ls /mnt/disks/1/0/swarm/<filterx>` done for each filter argument.
    4. If the scripts were run interactively, exit each python shell before restarting.

To run APHIDS manually:
  1. [Run VDIF receiver](https://github.com/sma-wideband/sdbe/wiki/Start-VDIF-receiver) on output (write-to) Mark6 and wait until it opens a socket to receive packets. Make sure to run two instances, one for each SWARM band; each instance should write to a different set of disk modules, and each instance uses its own IP address and port.
  2. [Run APHIDS](https://github.com/sma-wideband/sdbe/wiki/Start-APHIDS) as soon as the VDIF receivers are ready to receive packets. Currently the configuration is compiled into the code so that the VDIF sender/receiver should be run with the corresponding settings (e.g. correct network sockets). Wait until the vdif_in_net_thread has started, at which point a socket has been opened to receive packets from the VDIF sender.
  3. [Run VDIF sender](https://github.com/sma-wideband/sdbe/wiki/Start-VDIF-sender) on input (read-from) Mark6 as soon as APHIDS is ready to receive packets. Only a single instance of the VDIF sender needs to run, and its configuration should be done according to that of the APHIDS instance.