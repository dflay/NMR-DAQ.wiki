# Introduction

If the computer needs to be restarted (e.g., software updates), then a few scripts need to be run in order to properly operate the DAQ.  

# Procedure 

1. In a terminal, type: `cd NMR-DAQ` 
2. Run the bash script `./connect_rs232.sh`. This opens up communication with the SG382 devices. 
3. Run the bash script `./mount_disk.sh`.  This mounts the external 2 TB USB drive. 
4. Take a noise run to demonstrate stable operating conditions (see **Running the DAQ** page). 