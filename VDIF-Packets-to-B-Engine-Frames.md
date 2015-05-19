Take raw VDIF packets and build B-engine frames. (Can be subdivided into smaller operations.)

### Prototype implementation
See [reader.cu](https://github.com/sma-wideband/sdbe/blob/master/software/prototyping/cuda/reader.cu) for prototype implementation, excluding data reordering specific to 2015 data. This implementation also computes (and times) the inverse FFT.

The B-engine data is two-dimensional; one dimension extends in time (snapshots) and the other in frequency (channels). The data layout in memory can be either time-major order (particular frequency channel for consecutive snapshots adjacent in memory) or frequency-major order (consecutive frequency channels for single snapshot adjacent in memory). This affects the degree of parallelism in reading / writing B-engine data from / to global memory on the GPU. Note that each B-engine packet contains data for multiple frequency channels and multiple snapshots and the packaging seems to favour a time-major order layout.

The GPU kernel `vdif_to_beng` in [reader.cu](https://github.com/sma-wideband/sdbe/blob/master/software/prototyping/cuda/reader.cu) does the following:

1. Read raw VDIF packets from global GPU memory
2. Interpret as B-engine packets and store result in global GPU memory    

The work for a single VDIF packet is distributed over a two-dimensional grid of threads (_x_,_y_):

1. Processing of a single VDIF packet is distributed over threads in _x_
2. Processing of multiple VDIF packets in parallel is distributed over threads in _y_

Benchmark runs were performed to time the total execution on the GPU, which includes:

1. `vdif_to_beng`
2. `cufftExecC2R`

The input data used in the benchmark corresponds to four B-engine frames (6.722 ms), and computation was done on a single GT 740. The execution time (in milliseconds) is shown for various configurations below.

B-engine data is frequency-major order:
![B-engine data is frequency-major order](https://github.com/sma-wideband/sdbe/blob/master/wiki/images/reader_b064_adj-chan_total.png)
B-engine data is time-major order
![B-engine data is time-major order](https://github.com/sma-wideband/sdbe/blob/master/wiki/images/reader_b064_adj-snap_total.png)
