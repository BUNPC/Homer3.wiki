## Introduction:

Homer3 can export HRF time course and mean HRF data to a spreadsheet-friendly text file. The mean HRF export, calculates the mean HRF for every subject X every channel X every condition in a group, and produces a file for every subject in a group. Prior to using this feature, first make sure to generate the HRF, by running the [processing stream calculation](https://github.com/jayd1860/Homer3/wiki/Running-Processing-Stream). 

## Exporting HRF:

As with most other features in Homer3, exporting HRF applies to the currently selected processing element in the data tree hierarchy.

To export the HRF of a specific processing element follow these steps:

1. Select a current processing element you wish to export, as shown in the [Selecting Current Processing page](https://github.com/jayd1860/Homer3/wiki/Selecting-Current-Processing). 

2. File menu --> Export --> HRF.  

<br></br>
<br></br>
<img src="images/ExportData/FileMenuExportHRF.png" width="600">
<br></br>
<br></br>

3. The ExportDataGUI dialog will appear. By default, Data Type dropdown menu will be set to 'HRF'. Leave it as is (unless you want to export HRF mean instead). Select which processing elements you want to export in the Processing Element Selection Panel: Current Proc Element Only or Current Proc Element And All Under It. 

<br></br>
<br></br>
<img src="images/ExportData/ExportDataGUI_HRF.png" width="600">
<br></br>
<br></br>

4. Click the SUBMIT button. 

Once the exporting is completed a separate .txt file will be generated for every processing element that the user chose. 


## Exporting Mean HRF:

Exporting mean HRF applies only the currently selected group (versus any selected processing element). The mean HRF export, calculates the mean HRF for every subject X every channel X every condition in a group, and produces a single file containing the mean HRFs for all condition and channels of every subject in the currently selected group. 

To export the mean HRF of a specific processing element follow these steps:

1. Select the current group you wish to export, as shown in the [Selecting Current Processing page](https://github.com/jayd1860/Homer3/wiki/Selecting-Current-Processing). 

2. File menu --> Export --> HRF.  

<br></br>
<br></br>
<img src="images/ExportData/FileMenuExportHRFMean.png" width="600">
<br></br>
<br></br>

3. The ExportDataGUI dialog will appear. Data Type dropdown menu will be set to 'Subjects HRF mean'. Leave it as is unless you want to export HRF instead.

<br></br>
<br></br>
<img src="images/ExportData/ExportDataGUI_HRFMean.png" width="600">
<br></br>
<br></br>


4. Select HRF time range in the Time Range Selection Panel. The time range is relative to the stimulus onsets but should also be within the range of the HRF time range (tHRF) used in processing stream use to produce it. 

5. Click the SUBMIT button. 

Once the exporting is completed a single file will be produced, containing the mean HRFs for all condition and channels of every subject in the currently selected group.


