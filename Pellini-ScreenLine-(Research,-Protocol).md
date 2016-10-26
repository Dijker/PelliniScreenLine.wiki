#Welcome to the PelliniScreenLine for Homey wiki!

I researched the Protocol using the 
Homey api: api('POST','/manager/microcontroller/record', console.log)

For ease of use and analysis I created a small Powershell Function 
to Log all recordings to files (one array of signals each line, signals space separated.)

All Recordings are merged with the Pressed button/ signal in a Google Sheet: 
I recorded the Following Signals: Pressing each button for approx. 1 second about 10 - 15 times
Channel - Button
- 00 - Up & Down 
- 01 - Up & Down 
- 02 - Up & Down 
- 03, 04, 08, 16, 32, 64 - Up

Blinds can be tilted by pressing the Up/Down short (0,5 - 3 seconds) or Moved up/Down by pressing long (> 3,5 seconds)
The remote sends a signal as long as the key is pressed. 

The RAW data in the sheet is filterd on clean Long samples (approx. 121 values) Short samples and interference is filtered and all misaligned Long samples are aligned by shifting them a couple of cells left/right to match the majority. 

Sheet (Public Read)
https://docs.google.com/spreadsheets/d/1qw-OZtuCveaQyrM-Cyvyo46dHvhlEDSQmO_BFJnQhHU/edit?usp=sharing
