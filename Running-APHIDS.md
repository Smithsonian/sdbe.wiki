**Note:** "moosh" in the following means whatever GPU server is used to run APHIDS
# Running APHIDS using automation scripts


## Mark6 Configuration

1. If the Mark6s are powered off, turn them on according to the following instructions:

(1) key off the 4 disks of each Mark6 (turn the 4 keys above the disks to be vertical).

(2) Press the 4 buttons close to the disks on the front panel of each Mark6. When the button is pressed, stay for a while before releasing it.

(3) Key on the 4 disks of each Mark6 (turn the 4 keys above the disks to be horizontal). When all of the "Ready" lights above the disks stop blinking and stay on, the disks are unlocked.

2. Mount the disk array

Login each Mark6 with `oper` account. Input following commands. 

(1) `cd obs`

(2) `cd Oct2018/`

(3) `cat Mk6-status.cmd | da-client`

This command will check the status of the 4 disk arrays. If the output information is as follows:

`Host: 127.0.0.1 port: 14242`

`>> <<  !mstat?0:0:-:1:-:0:0:-:0:unknown:null:unk;`

`>> <<  !mstat?0:0:-:2:-:0:0:-:0:unknown:null:unk;`

`>> <<  !mstat?0:0:-:3:-:0:0:-:0:unknown:null:unk;`

`>> <<  !mstat?0:0:-:4:-:0:0:-:0:unknown:null:unk;`

`>> <<  !input_stream?0:0;`

`>> >> `

(4) Restart cplane with

`sudo /etc/init.d/cplane restart`

(5) Input command `cat Mk6-status.cmd | da-client`  again. The output information should be as follows:

`Host: 127.0.0.1 port: 14242`

`>> <<  !mstat?0:0:1234:1:EHT%0065/64008/4/8:8:8:-:64008:unmounted:unprotected:sg;`

`>> <<  !mstat?0:0:1234:2:BHC%0110/64008/4/8:8:8:-:64008:unmounted:unprotected:sg;`

`>> <<  !mstat?0:0:1234:3:BHC%0111/64008/4/8:8:8:-:64008:unmounted:unprotected:sg;`

`>> <<  !mstat?0:0:1234:4:BHC%0112/64008/4/8:8:8:-:64008:unmounted:unprotected:sg;`

`>> <<  !input_stream?0:0;`

`>> >> `

(6) `cat Mk6-mount.cmd | da-client`

This command will mount the 4 disk arrays. Wait for a while, the output information should be:

`Host: 127.0.0.1 port: 14242`

`>> <<  !group=0:0:1234;`

`>> `

(5) `cat Mk6-status.cmd | da-client`

Check the the status of the 4 disk arrays again, the output information should be:

`Host: 127.0.0.1 port: 14242`

`>> <<  !mstat?0:0:1234:1:EHT%0065/64008/4/8:8:8:17958:64008:closed:unprotected:sg;`

`>> <<  !mstat?0:0:1234:2:BHC%0110/64008/4/8:8:8:17966:64008:closed:unprotected:sg;`

`>> <<  !mstat?0:0:1234:3:BHC%0111/64008/4/8:8:8:17957:64008:closed:unprotected:sg;`

`>> <<  !mstat?0:0:1234:4:BHC%0112/64008/4/8:8:8:17960:64008:closed:unprotected:sg;`

`>> <<  !input_stream?0:0;`

`>> >> `

This means the mount is successful.


## Setup / requirements


1. Use command of `ps aux | grep sg` to check whether there are data reading or writing processes running on both Mark6s, and if so, close these processes. Similarly, use command of `ps aux | grep aphids` to check whether there're aphids processes running on the moosh server, and if so, close them.

2. Make sure a redis server is running on moosh
```
redis-cli ping
PONG
```
The redis server is used by the Mark6's and the GPU-equipped aphids server to coordinate all of the work.

3. The default redis port `6379` for `localhost` on each Mark6 should be forwarded to the redis port on moosh (e.g. on each Mark6 do something like `ssh -N -L 6379:localhost:6379 <user>@moosh`, enter password and then let process continue in background)
```
ssh -N -L 6379:localhost:6379 <user>@moosh
^Z
bg
# Mark6's don't have redit-cli, but they do have netcat (nc), so here's a test:
oper@Mark6-4015:~$ echo -e '*1\r\n$4\r\nPING\r\n' | nc localhost 6379
+PONG
^C
```
4. Python on Mark6 (with root account) should be able to import the `redis` module (e.g. add location of local redis-py build to `PYTHONPATH`)
```
# environment variables on the Mark6
export PYTHONPATH=/home/oper/ayoung/redis-py/:$PYTHONPATH
export PATH=/home/oper/ayoung/git/sdbe/software/sgcomm/:$PATH
# environment variables on moosh
export PYTHONPATH=/home/alex/redis-py:$PYTHONPATH
export PATH=/home/alex/git/sma-wideband/sdbe/software/aphids:$PATH
```
5. `sgtx` and `sgrx` should be on the `PATH` on the Mark6s (e.g. `export PATH=/<path>/<to>/<sgcomm>/<build>:$PATH`)
```
# notice that Mark6-4015 (data reading server) only needs sgtx and Mark6-4016 (data writing server) needs sgrx
which sgtx
which sgrx
```
6. The library `libscatgat.so` should be accessible at run-time on Mark6s (e.g. as root, copy it from scatter-gather build to `/usr/local/lib` and then run `ldconfig`)
```
ldd `which sgrx`
        libscatgat.so => /usr/local/lib/libscatgat.so (0x00007fedeaa56000)
```
7. The location of the script `aphids_start.py` should be on the `PATH` on moosh (e.g. `export PATH=/<path>/<to>/<aphids>:$PATH`)
```
which aphids_start.py
```
8. The library `aphids.so` should be accessible at run-time on moosh (e.g. as root, copy it from aphids build to `/usr/local/lib` and then run `ldconfig')
```
# The way this was set up on hamster is that the ctrl_*.py scripts were in this directory, as was the library
cd /home/alex/git/sma-wideband/sdbe/software/aphids
ls aphids.so
# I (greg) am unclear how this is set up on moosh
# the ctrl_aphics.py script is in sdbe/software/scripting, and not in sdbe/software/aphids where aphids.so is
# so here's a guess
cd /home/alex/git/sma-wideband/sdbe/software/scripting
cp ../aphids/aphids.so .
```
9. Disks with raw SDBE data should be loaded and mounted on the transmitting Mark6. (Check this by listing the contents of `/mnt/disks/1/0/data`.)
```
# on Mark6-4015
grep /mnt/disks /proc/mounts | wc -l  # should be 64
```
10. Writeable disks should be loaded and mounted on the receiving Mark6. (Check this by listing the contents of `/mnt/disks/1/0/data`.)
```
# on Mark6-4016
grep /mnt/disks /proc/mounts | wc -l  # should be 64
```
## Running
1. Run `python ctrl_rx.py` on writing Mark6, that is, the Mark6 with empty disks where the preprocessed data will be written.
```
cd /home/oper/ayoung/git/sdbe/software/scripting/
python ctrl_rx.py
# logfiles are written into the current directory, once work starts
```
2. Run `python ctrl_aphids.py -s <station-code> -q <quad> -b <sideband> -f <rx-band>` on moosh. The command-line arguments that set the quadrant, sideband and frequency band of the observation map to a combination of VDIF header data and frequency trimming in the pre-procesing.
   1. `<station-code>` is the two-letter VDIF station code for the SMA. As of April 2018 this is "Sw".
   2. `<quad>` is the SWARM quadrant number, counting from zero, where the data came. Valid values are integers in the range [0,2]. Default is 1.
   3. `<sideband>` indicates the receiver sideband, either "USB" or "LSB". Default is "USB".
   4. `<rx-band>` indicates the frequency band of the observation, either 230 or 345. Default is 230.
```
cd ~/git/sma-wideband/sdbe/software/scripting
# the library aphids.so should be here
python ctrl_aphids.py -q 1
# logfiles are written into the current directory, once work starts
```
3. Run `python ctrl_tx.py filter1 filter? filter*` on reading Mark6, that is, the Mark6 with disks that have the raw data recorded during the observation. The optional filter arguments limits the scan names to be processed to the union of those that match searches similar to `ls /mnt/disks/1/0/data/<filterx>` done for each filter argument.
```
cd /home/oper/ayoung/git/sdbe/software/scripting/
python ctrl_tx.py 'e22j26*'  # this is using a shell glob to get all of the scans on this day in 2022
# logfiles are written into the current directory
```
4. Watch the logfiles
# Restarting a Frozen Conversion
If a conversion freezes,
1. Stop, in order, the `ctrl_tx.py`, `ctrl_aphids.py`, and `ctrl_rx.py` processes on the respective machines.
    After stopping `ctrl_tx.py` the other processes might exit after a few seconds, but these instructions are complete
2. Stop the sgtx process on the transmitting Mark-6.
3. Stop the Hashpipe instance moosh.  It can be found by `ps aux|grep aphids`.
4. Return to Step 1 in the 'Running' section above.

# Running APHIDS manually
**Note:** This is generally not recommended, but if you have to, then the following should process a single scan.
1. [Run VDIF receiver](https://github.com/sma-wideband/sdbe/wiki/Start-VDIF-receiver) on output (write-to) Mark6 and wait until it opens a socket to receive packets. Make sure to run two instances, one for each SWARM polarization; each instance should write to a different set of disk modules, and each instance uses its own IP address and port.
2. [Run APHIDS](https://github.com/sma-wideband/sdbe/wiki/Start-APHIDS) as soon as the VDIF receivers are ready to receive packets. Currently the configuration is compiled into the code so that the VDIF sender/receiver should be run with the corresponding settings (e.g. correct network sockets). Wait until the vdif_in_net_thread has started, at which point a socket has been opened to receive packets from the VDIF sender.
3. [Run VDIF sender](https://github.com/sma-wideband/sdbe/wiki/Start-VDIF-sender) on input (read-from) Mark6 as soon as APHIDS is ready to receive packets. Only a single instance of the VDIF sender needs to run, and its configuration should be done according to that of the APHIDS instance.
