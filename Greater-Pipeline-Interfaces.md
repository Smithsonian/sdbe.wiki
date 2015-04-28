We will need to provide a suitable format to hand off to the correlator experts, and we have been advised that the best idea would be to produce a data product as similar as possible as other sites.  This would best be done by providing Mark6 modules with scatter-gather VDIF data.  To accomplish this we intend to process the data on hamster, and then transmit out vdif streams on the 40 GbE port, to a Mark6 which will record the data.

This means the pipeline could look like:
Mk6 A --> hamster --> Mk6 B

This could be accomplished at SAO using Mark6-4015 and Mark6-4016.  Mark6-4015 would need its CX-4 NIC swapped out for the SFP+, and we could use the network switch to handle the 40 GbE connections on hamster.

Mk6-4016 (with old data) --> Arista --> hamster --> Arista --> Mark6-4015 (new data)

40 GbE breakout cables ("quadripus" cables) could also be used to connect hamster directly to the Mark6s, but we may prefer to use the Arista at some point to monitor and debug network issues.

The [input interface](https://github.com/sma-wideband/sdbe/wiki/Input-Interface) and the [output interface](https://github.com/sma-wideband/sdbe/wiki/Output-Interface) are discussed in more detail in their respective pages.