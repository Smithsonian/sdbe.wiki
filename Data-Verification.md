Once a scan has finished processing the output of APHIDS should be a collection of scatter-gather files on the receiving Mark6. They have full paths of the form `/mnt/disks/<mod>/<disk>/data/<exp>_<station>_<scan>.vdif`. The following procedures should be used to verify correct processing.

# Receiving Mark6
There are a few checks that can be done on the raw scatter-gather files using the Mark6 utility `scan_check`. _(Usage as per the version of `scan_check` installed on Mark6-4016 at the time of writing.)_

### Scope
This check ensures that the VDIF header fields are populated correctly for the given dataset.

### When
Do this check everytime a new batch of scans are set to be processed, i.e. each time `ctrl_aphids.py` is called. The check can only be done on a complete scan output, so you will need to wait until the first scan in the batch has finished processing. Checking the only the first scan in the batch is sufficient, since the same header field values are applied per batch.

### How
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