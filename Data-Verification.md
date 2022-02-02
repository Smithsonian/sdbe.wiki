Once a scan has finished processing the output of APHIDS should be a collection of scatter-gather files on the receiving Mark6. They have full paths of the form `/mnt/disks/<mod>/<disk>/data/<exp>_<station>_<scan>.vdif`. The following procedures should be used to verify correct processing.

# Receiving Mark6
There are a few checks that can be done on the raw scatter-gather files using the Mark6 utility `scan_check`. _(Usage as per the version of `scan_check` installed on Mark6-4016 at the time of writing.)_

## Scope
This check ensures that the VDIF header fields are populated correctly for the given dataset.

## When
Do this check everytime a new batch of scans are set to be processed, i.e. each time `ctrl_aphids.py` is called. The check can only be done on a complete scan output, so you will need to wait until the first scan in the batch has finished processing. Checking the only the first scan in the batch is sufficient, since the same header field values are applied per batch.

## How
Using `scan_check` and parsing the output takes some practice, although a good understanding of the VDIF format goes a long way to make sense of it all.
2. Call `scan_check -v /mnt/disks/1/0/data/<exp>_<station>_<scan>.vdif` using the experiment and scan name for the first processed scan in the batch, and of course the applicable station code.
   1. Check that the station code is what you expect. Look for the line that starts with the `:sg:` tag, and on that line something similar to `20|8|0:8224| SSw 0#`. The fields that precede each of the pipes are related to the scatter-gather format, after that appears `S<station-code>`.
   2. Also useful to check whether the rest of the output makes sense, for example:
      1. Expect all packets to `pass` and zero to `fail`.
      2. State counts should follow roughly a 16%-34%-34%-16% distribution (mileage may vary, e.g. 12%-38%-38%-12% is not unusual).
      3. VDIF time range for the scan should approximately span the true scan length. This is reported on a line that starts with the full path of the VDIF file being checked, and has the format `<epoch>@<seconds>+<data-frame>..<seconds>+<data-frame>`. The two timestamps are those from the first and last packets in the single file and **not for all files** in the scan output; expect the second timestamp to be short of the end of the scan, but not **too** short, it should typically be within the last second of the total scan. Of course the first packet should be close to the start of the scan, and usually the file on module=1, disk=0 contains the very first packet in the output for a particular scan.
3. Call `scan_check -c"exthdr=verb:10" /mnt/disks/1/0/data/<exp>_<station>_<scan>.vdif`. Check the first line that starts with `R2DBEv0`.
   1. `Pol-<L?R>` should report the polarization you expect. SWARM polarization 0 (RxA, LCP in April 2018) data is written on modules 1 & 2, polarization 1 (RxB, RCP in April 2018) data is written on modules 3 & 4.
   2. `BDC-<Lo?Hi>` should report the correct 1st IF band dependent on the quadrant / sideband / frequency band parameters provided to `ctrl_aphids.py`. In any given receiver sideband the band nearest to DC in 1st IF is `Lo` and the other `Hi`. For example: in 230GHz observations upper sideband data is collected from quadrants 1 (6-8) and 2 (8-10), quadrant 1 will be `Lo` and quadrant 2 will be `Hi`, however lower sideband data is collected from quadrants 0 (4-6) and 1 (6-8), so quadrant 0 will be `Lo` and quadrant 1 `Hi` in that case.
   3. `RX-<Lo?Hi>` should report the correct receiver sideband. These values map trivially to LSB and USB datastreams from the SWARM beamformer.

# Hamster
(...or any machine that can `ssh` to the receiving Mark6.)

This check uses the software in the [software/verification](https://github.com/sma-wideband/sdbe/tree/master/software/verification) directory of the repo.

## Scope
This check has two purposes:
1. Verify the resampling by cross-correlating with common noise recorded using a single-dish backend.
2. Solve for small a priori clock offsets that are provided to the correlator.

## When
In short, before data is sent to the correlator. Typically this check is done once all data from a single set of source Mark6 modules have been processed, so that if any scans fail, the source modules are still installed to aid debugging.

## How
### Setup
Some steps are required before this check can be performed.
1. Clone / or update the [sdbe](https://github.com/sma-wideband/sdbe) repo on a machine with `ssh` access to the receiving Mark6.
2. Navigate to the `software/verification` directory in the repo.
3. Create a directory called `work` (or any preferred name, though `work` is the default assumed by some of the scripts, and in the following that label is used throughout).
4. Create a subdirectory `work/sched` and copy schedule `.xml` files used to record the scans during the observation into that directory.
```
vex2xml.py -f e22j26.vex -s Sw
```
5. Create a subdirectory `work/ref-ant` and copy the single-dish data fragments recorded during the observation into that directory. (This data should be in `~oper/data` on the machine ssiddg.)
6. If the `user@machine` where the check is done does not have password-less access to `oper@Mark6` then create an SSH key (if it does not exist) and copy it over to the receiving Mark6 using `ssh-copy-id`.

7. If you use `moosh` server with you own account, you may need to change the 87 line of `batch_verify.sh` file from `ssh ${HOST_SWARM_DATA}` to `ssh oper@Mark6-4016.cfa.harvard.edu`, otherwise you cannot login to the Mark6-4016.

### Running the test
1. Call `./batch_verify.sh <sched> <station> <scan-name-pattern> work <quad> <sideband> <rxband> <r2dbe-inp> <swarm-inp>` using the name of a single schedule, the two-letter station code for the SMA, and the scan name pattern to match in the processed data files (`*` and `?` wildcards work, e.g. `11?-05*` will match any scans on days 110 through 119 that started between 05h00 and 05h59, provided they were all recorded as part of the schedule given). The other paramters are:
   1. `work` - the subdirectory created during setup.
   2. `<quad>`, `<sideband>` and `<rxband>` - these should match the quadrant, sideband, and observation band given as arguments to `ctrl_aphids.py` when the scans to be checked were pre-processed.
   3. `<r2dbe-inp>` - the input port on the single-dish ROACH2 that recorded IF in the given quadrant, the default value is 1.
   4. `<swarm-inp>` - the input port on ROACH2s in the SWARM quadrant for the polarization recorded in single-dish mode, the default value is 1.


2. The script will repeat the following steps for each of the matched scans:
   1. Copy a short fragment of processed data in the directory `work/array`. Filenames follow the pattern `<exp>_<station>_<scan>_aphids-(12|34).vdif` where the last two numbers indicate the modules from whence the data was read.
   2. Perform a cross-correlation between the single-dish and processed array data. This is performed within the python script `verify_scan.py`.
   3. Log the output of the cross-correlation script to the file `work/log/<exp>_<station>_<scan>.log`.
   4. Write a clock offset entry in `work/delays.csv.rx<rxband>.sb<sideband>.qd<quad>` for the scan, as determined from the cross-correlation. (These csv files will be used by the correlation center.)
   5. Write a result entry in `work/batch_verify.log`.
3. Once `batch_verify.sh` has finished processing all scans:
   1. Check `work/batch_verify.log` for the outcome of scans processed in this batch. For each batch a timestamp is inserted in this file, followed by the outcomes of scans processed in the batch, each one on a seperate line. The possible outcomes are:
      1. `SUCCESS` - indicates that the pre-processing seems correct
      2. `FAILURE` - indicates that the pre-processing seems faulty, e.g. no correlated noise detected.
      3. `ERROR`   - indicates that the verification script failed for some reason, e.g. single-dish data file for the scan not found.
   2. Check the `work/log/<*>.log` for a few `SUCCESS` scans.
      1. Expect a reported SNR of above around 50.
      2. Expect a reported cross-correlation peak above around 0.1.
      3. The cross-correlation peak should typically be within window -1, 0, or 1.
   3. If there are any `FAILURE` or `ERROR` scans, investigate.
   4. Check the delays file for any outlier entries. The file has three columns:
      1. Timestamp for start of scan
      2. Timestamp for end of scan
      3. Clock offset in microseconds
      4. These delays csv files should be sent to the correlation center.
4. Repeat the call to `batch_verify.sh` with arguments that match the next batch to be checked (e.g. next schedule file for the same band, or start from first schedule in next band).

# General
Each of the processes that form part of the pre-processing pipeline produces extensive logs. They are created in the directory where `ctrl_<process>.py` is called from, and their basenames are `std(out|err).log_<process><stream>.<input-vdif-basename>`:
 - `stdout` / `stderr` are written to separate files, typically the `stderr` should be empty, though for `ctrl_aphids.py` there are a couple of lines **sometimes** but not often
 - the `<process>` is `tx` for the transmitter, `aphids` for the GPU process, and `rx` for the receiver
 - for `tx` and `aphids` processes `<stream>` is empty, for `rx` it differentiates between the process used to record data onto modules 1 & 2 (`0`) and that for modules 3 & 4 (`1`)

Usually it is not necessary to look at these logs, but in case something goes wrong, consulting them is among the first debugging steps. Note that the logs are overwritten for each scan processed that has the same source filename, i.e. repeating processing for a scan of a given name name in one band will erase the log for the same scan already processed in a different band.

**Backup the logs between switching bands.**