## Power up
1. Turn on VME
2. 5,12,24 V power supply
3. 5 V power supply (lower unit)
4. Power amplifier (TOMCO)
5. Function generator
6. Clock generator (on top of rack)

## Configure

In a terminal, type: 

1. cd NMR-DAQ
2. python gui.py (creates a new window)
3. Useful to import configuration to avoid implementing all values from scratch

## System Checkout 

1. Take noise data
2. Disable TOMCO with switch on power amplifier
3. FPGA timing: disable TOMCO for noise run 
4. Digitizer: (the number of pulses refers to the total for all connected probes)
5. Utilities: set delay time to 2 sec.  
6. Click: Apply configuration
7. Click: run 
8. Click: yes
9. Click: plot data (shows plots of data)

## Take data

1. Enable TOMCO with switch on power amplifier
2. FPGA timing: enable TOMCO for data run
3. Digitizer (the number of pulses refers to the total for all connected probes)
4. Utilities: set delay time of 2s
5. Click: Apply configuration
6. Click: run
7. Click: yes
8. Click: Plot Data (shows plots of data)

## Notes
- To choose a configuration, in the GUI select **Import Configuration...**; this will open a new window where you can choose a preset configuration (frequency synthesizer voltages and frequencies, FPGA timing sequences) to fill in the fields in the GUI.  This is the easiest way to get started with proper settings. 

