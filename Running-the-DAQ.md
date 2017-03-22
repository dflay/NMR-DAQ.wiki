## Power up
1. Turn on VME
2. 5,12,24 V power supply
3. 5 V power supply (lower unit) **WARNING**: This must **not** be set to more than 5 V!  Be careful. 
4. Power amplifier (TOMCO)
5. Function generators (two SG382 units; turn on the top one first, then the bottom)

## Configure

In a terminal, type: 

1. `cd NMR-DAQ`
2. python gui.py (creates a new window)
3. Import a configuration using the **Import Configuration...** button; this will open a new window where you can choose a preset configuration (frequency synthesizer voltages and frequencies, FPGA timing sequences) to fill in the fields in the GUI.  This is the easiest way to get started with proper settings.

## System Checkout 

1. Take noise data
2. Disable TOMCO with switch on power amplifier
3. FPGA timing: disable TOMCO for noise run 
4. Digitizer: (the number of pulses refers to the total for all connected probes)
5. Utilities: set delay time to 1 or 2 sec.  
6. Click: run 
7. Click: yes
8. Click: plot data (shows plots of data)

## Take data

1. Enable TOMCO with switch on power amplifier
2. FPGA timing: enable TOMCO for data run
3. Digitizer (the number of pulses refers to the total for all connected probes)
4. Utilities: set delay time of 1 or 2s
5. Click: run
6. Click: yes
7. Click: Plot Data (shows plots of data)

