## LLE Algorithm MATLAB Notes 

To explain the MATLAB script, lines of code will be grouped together here to explain the purpose of them.  

### Lines 1-5: 

These clear the data each time you run the code and read in the selected database. At the bottom of this document is the database used. What you must do is download the patient file and include it in the MATLAB folder being used to run the LLE. 

### Lines 7-14: 

The sampling frequency for the database was 256 Hz the same EEG channels (O1, O2, T3, T4) as our system acquires from the BrainBit headband are extracted from the database for this script. 

### Lines 16-37: 

The total sum of the Lyapunov is set to zero each time. A range is set to perform the LLE over a period. Enter your Tstart value corresponding the minute mark on the database multiplied with 60 to get seconds. Tend sets your window size starting at Tstart. The iterations number can change depending on how many you want. When the iterations value changes, the zeros number will also change in the workspace, so update that value. For loops are then gone through performing the LLE calculations for the Average Channel LLE. Depending on the window size, the number at line 25 will change corresponding to the plus side of Tend. Lines 32 and 33 are built-in MATLAB functions. Finally, line 37 will return the average channel LLE that was used for plotting and charting purposes. 

### Lines 39-41: 

The first two lines are commented out old code from built-in MATLAB functions. Line 41 is also a built-in function. 

### Lines 43-52: 

These lines of code are for reference as to how the LLE was plotted and a way on how to insert a bar graph in case it helps to show the area of seizure on the plot. 