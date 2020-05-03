There are five format files that Homer3 uses: 
* **.sd** files : Probe source-detector geometry	
* **.nirs** files : fNIRS experimental data		
* **.snirf** files : fNIRS experimental data 	
* **.cfg** files : Data processing stream		
* **groupResults.mat** : Processed data files

### SD format file
.sd file format describes the 2D source-detector geometry and contains the structured variable SD with the following fields:  
Lambda - Wavelengths used for data acquisition; dimensions (number of wavelengths) by 1  
SrcPos - Array of probe coordinates of the lasers; dimensions (number of lasers) by 3  
DetPos - Array of probe coordinates of the detectors; dimensions (number of detectors) by 3  
nSrcs - Number of lasers; scalar variable  
nDets - Number of detectors; scalar variable  
MeasList - List of source/detector/wavelength measurement channels. It’s an array with dimensions, (number of channels) by 4.The meaning of the 4 columns are as follows:  
Column 1 index of the source from the SD.SrcPos list.  
Column 2 index of the detector from the SD.DetPos list.  
Column 3 is unused right now and contains all ones.  
Column 4 index of the wavelength from SD.Lambda.  
The SD structure is also incorporated in the .nirs file format, and you can create your own .sd files by using AtlasViewer.

### NIRS format file
The most basic unit of a HOMER data set is a matlab file in the NIRS format that is the result of data acquisition.  
The NIRS format contains the following variables as a minimum requirement:  
t - This variable is the data time points array. It contains the data acquisition times. The dimensions of this array are (number of time points) by 1.  
d - This variable is the raw intensity time course. It is a 2D array where each element in row i, column j contains the raw intensity at time point i, in channel j. The dimensions of this array are (number of time points) by (number of measurement channels).  
s - This variable specifies the time points and condition of stimulus onsets. Conditions are a way to separate stimuli into different groups, where each group is averaged independently of stimuli belonging to other conditions. Initially the values in s are binary; 1 at time point i designating stimulus onset, 0 designating no stimulus at time point i. Note: Values of 1 can be modified during a HOMER3 session to be -1 or -2 depending on how they are disabled. The dimensions of s are (number of time points) by (number of conditions).  
aux - auxiliary signal of same dimensions as t.  
In addition to the above parameters, additional parameters can appear in the .nirs file as a result of processing the data set in HOMER3.

		