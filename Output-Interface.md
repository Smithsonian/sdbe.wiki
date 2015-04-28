The output interface defines the boundary between the processing done on hamster and the final data format, likely a Mark6 for recording.

Many options exist for data formats that can be presented to the correlator, however it would be best to produce a data product and form factor similar to other stations.  Thus we first pursue the idea of recording the processed data on a Mark6.

Initial complications may arise due to the fact that we will ask the Mark6 to record data with an old time stamp, and the time stamp will not reflect the fact that we will likely not process the data in real time (at least initially).

I've done a few initial tests here, using Mark6-4015 and a single stream from an R2DBE at SAO.

* 10% reduction in speed (0 fill packets in 2M ~10s)
    Clock input to R2DBE set at 1848 MHz (down from 2048 MHz)
    After drifting for a while, vv showed 109s latency at time of recording
* Regular Speed (0 fill packets in 3M ~ 15s)
    Clock input to R2DBE set back to 2048 MHz, restarted r2dbe_start.py so back at near 0 latency
* Regular Speed, long latency (3 fill packets in 500B, I fell asleep at the wheel)
    Set epoch to 0, so vv showed: "pkt < now by -473385600.013981"

I used "record=on" and "record=off" so dplane would ignore the time stamp comparison to NTP time and just swallow data.  I inspected packet fill in the dplane log.

These results show promise, however I am awaiting confirmation from Chet and Geoff about these results and any other gotchas we may run into.
