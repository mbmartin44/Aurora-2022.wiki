## LLE Algorithm MATLAB Notes 

To explain the MATLAB script, lines of code will be grouped together here to explain the purpose of them.  

### Lines 1-5: 

These clear the data each time you run the code and read in EEG recording from the selected database. At the bottom of this document is the database used. What you must do is download the patient file and include it in the MATLAB folder being used to run the LLE. The link provided includes annotated timestamps, indicating the time at which a seizure starts and stops.

### Lines 7-14: 

The sampling frequency for the database was 256 Hz. In order to replicate our hardware more closely, we elected to only use the same locations as our headband. These correspond to the following channels: O1, O2, T3, T4. This step may vary if your EEG hardware uses different channel locations. Adjust accordingly.

### Lines 16-37: 

The total sum of the Lyapunov is initialized to zero. A range is set to perform the LLE over a period. Enter your Tstart value corresponding the first second at which you want to begin analysis. Adjusting Tend will set your window length. Note that Tend must be greater than Tstart. The iterations number can change depending on how many windows you want to analyze. When the iterations value changes, you will need to adjust totalsig to fit the adjusted time you want to iterate over. For loops are then gone through performing the LLE calculations for the Average Channel LLE. Adjusting the window length on line 18 will need to also match the adjustment on line 25. The nested for loop at line 25 pulls the loaded EEG data from the database into a matrix that can be used by the following code. Lines 32 and 33 are built-in MATLAB functions. Line 32 is used to find the embedding lag (also known as reconstruction delay). This eLag value is used in the function on the following line, where Matlab calculates the LLE based off of Rosenstein's algorithm. Finally, line 37 will return the average channel LLE that was used for plotting and charting purposes. This was done to mediate outliers.

### Lines 39-41: 

Lines 39 and 40 correspond to a function that will plot the lyapunov exponents. Since we do not need plots to find the values contained within that plot, we commented it out to be used for further testing in the future.
Line 41 reports the largest lyapunov exponent over all of the data, as if it was treated as a single window. This value can be useful for testing, however it was not considered for determining the occurrence of a seizure from within the time-series data. 

### Lines 43-52: 

These lines of code are for reference as to how the LLE was plotted and a way on how to insert a bar to help clearly indicate the duration of seizure contained within the processed data. 

### Database:

https://physionet.org/content/chbmit/1.0.0/