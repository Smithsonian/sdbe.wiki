
<a href="https://docs.google.com/spreadsheets/d/1Sylv9HWEk9hv63YKeigp4-_s0OdVDldu8buUMrx2vBM/edit?usp=sharing" target="_blank">Link to live spreadsheet with detailed timing info.</a>

![](http://i172.photobucket.com/albums/w36/krosenf/swarm_flowchart_zpsupsmn7im.png)
##Modules
1. VDIF packet processing (2 bands)
  * accept VDIF packets on network or on disk
  * interpret header sanity
  * serve sanitized packet data to next block in memory
  * or direct DMA to GPU memory
2. SWARM data read and realignment (2 bands)
  * grab VDIF packets
  * unwrap B-frames (128 snapshots each)
  * keep FIFO of swarm snapshots
  * re-align SWARM data, zero bad data
  * serve sanitized SWARM snapshots
  * if done on GPU memory, will need to implement circular buffer for stream processing
3. Dequantizer (2 bands)
  * send data to GPU if necessary
  * convert 2bit series data to floats
​4. SWARM time-domain block (2 bands)
  * accept 39 contiguous snapshots of SWARM data, may need to have 39 consecutive snapshots in one queue object unless we can temporarily lock other threads from reading
  * inverse transform snapshots to time domain (preallocate memory and fill continuous timeseries)
5. SWARM patching and resampling block (1 band)
  * accept two SWARM timeseries (39 snapshots) corresponding to the 2 bands
  * forward FFT both timeseries to frequency domain (1/512 MHz resolution)
  * stitch together both frequency series (correct for any phase offset/slopes, weighted average in overlap band, ..)
  * inverse FFT desired R2DBE 2048 MHz passband
6. Requantizer (1 band)
  * convert floats to 2bit data, including re-thresholding if not already corrected for
  * grab back from GPU if necessary
7. VLBI packetizer
  * package 2048 bandwidth data into VDIF packets, with valid header information
8. VDIF writer
  * send the VDIF packets over network or to disk

##General Moudule Framework
1. Modules will represent a continuously running function that will loop over input data, and produce processed output that can be picked up by another task
2. Python Queue.Queue can be used for thread-safe object passing between module tasks, will need to use shared memory if using multiprocessing module
3. Input and Output can be buffered Queue(maxsize=N) to provide smooth pipelining
4. Multiple threads can be created for slower independent tasks to parallelize, the Queue will be thread-safe.
5. Pipe or collections.deque can be investigated for speed

One possible general structure for a single task is shown below. This just shows some task in the middle and data moving to and from the GPU at the end-points are not shown.
![](https://github.com/sma-wideband/sdbe/blob/master/wiki/images/atomic_task.png)
* $P_i$ is a Python Thread that handles the $i$th task $T_i$
* $Q_n$ is a Python Queue in which each element encapsulates a batch ready for processing by a particular task.
* $D_n$ is some statically allocated memory buffer on the GPU which hosts the output of one task / input for the next task.
* $K_i$ is the GPU kernel performing task $T_i$.
* $C_i$ serves as an interface between the parent thread and its child GPU kernel.