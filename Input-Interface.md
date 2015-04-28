Here we present details of the input interface to the data processing pipeline.  This is specifically for moving data off of a Mark6 and into the pipeline on hamster.

Early development at SAO focuses on benchmarking the transmission of data from a Mark6 to hamster, via the Arista switch.

We are developing an SDBE bitcode that will generate meaningless SDBE-size packets and send them out 4 10GbE ports to Mark6-4016 for recording, such that the recording would happen exactly the how the Mark6-4045 records SDBE data in Hawaii.  

SDBE --4x10--> Mark6-4016 for recording

After data has been recorded, we will re-cable the 4 10 SFP+ cables to go from the Mark6 to the Arista switch.  The data will be vdifused into 4 data files (one for each SDBE stream) and be moved over the network, via the switch into hamster.
             Mark6-4016 --4x10--> Arista --1x40--> hamster

We are interested in benchmarking how quickly we can read data from vdifuse.