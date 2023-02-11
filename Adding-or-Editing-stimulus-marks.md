# Editing stimulus marks using BIDS events TSV files (NEW):
Homer3 is now (as of release [v1.70.1](https://github.com/BUNPC/Homer3/releases/tag/v1.70.1)) BIDS-compliant which means it recognizes and loads datasets stored in the BIDS format. 
<br></br>
BIDS is a way of organizing neuroimaging and behavioral data. Please refer to the [BIDS project home page](https://bids.neuroimaging.io/) to learn more.  Here is an [example fNIRS dataset encapsulated in the BIDS format](https://github.com/rob-luke/BIDS-NIRS-Tapping). Note especially the events.tsv files such as [sub-01_task-tapping_events.tsv](https://github.com/rob-luke/BIDS-NIRS-Tapping/blob/master/sub-01/nirs/sub-01_task-tapping_events.tsv) which mirrors the .snirf data file of the same name. 
<br></br>
## Creating events TSV files containing stimulus marks
When working with a dataset for the first time there might or might be stimulus marks associatewd with the data. It might be stored directly in the data files or in events TSV files. If there are no events TSV files associated with the data set then one can generate them through the Homer3 GUI for every data file in the dataset. If the data files have stimulus marks in them then exporting the stim marks in Homer3 GUI will transfer those stim marks to the events TSV files for every data file under the level selected in Current Processing Element panel. 
<br></br>
In order to export the stimulus marks from the data files to events TSV files, open Homer3, and select the Group level in the Current Element panel.
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/ExportStim.png" width="500">
<br></br>
Then go to the menu Files -> Export -> Stim to open ExportDataGUI and click the EXPORT button.
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/ExportStim_2.png" width="500">
<br></br>

## Adding stimulus marks
(1) To add stimulus marks through events TSV files, first make sure the config settings parameter <font color=#53ab01>**Load Stim From TSV File**</font> is set to the value <font color=#53ab01>**Yes**</font>. To do that open Homer3 and go to the menu Settings -> Edit App Configuration. Find <font color=#53ab01>**Load Stim From TSV File**</font> in configSettingsGUI and if it is not already set to <font color=#53ab01>**Yes**</font>, then select it.
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/configSettings.png" width="600">
<br></br>
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/configSettings_2.png" width="600">
<br></br>
Then to add stim marks to a data file, select the data file in Current Processing Element panel in the Homer3 GUI and then select the menu Tools -> Edit Stim in TSV File. 
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/EventsTSVFile_AddStim_EditMenu.png" width="600">
<br></br>
In the events TSV file each row represents one stim mark. The columns represent the paramets or fields of each stim as shown by the labels at the top of the file. For each stim, fill out the columns of a single row correspoinding to that stim. Then in the click again on the run in the Current Processing Element panel in the Homer3 GUI to reload the modified stim marks for that run. Here's an example:
<br></br>
Display stim marks in editor for the selected run
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/EventsTSVFile_Orig_2.png" width="800">
<br></br>
<br></br>
Edit stim marks in editor for the selected run
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/EventsTSVFile_AddStim_Final_2.png" width="600">
<br></br>
Reload modified stim marks clicking again on the selected run in Current Processing Element panel of the Homer3 GUI
<br></br>
<img src="images/Adding-or-Editing-stimulus-marks/EventsTSVFile_AddStim_Final_3.png" width="600">
<br></br>


# Editing stimulus marks using Homer3 GUI (OLD):
## Adding stimulus marks:
To add a new stimulus mark, please follow these steps:  
(1)  Type the time point where you wish to place the new mark and click the Enter button in the keyboard;  
(2)  Select the New condition button in the pop-up dialog, as shown below;
<br></br>
<br></br>
<img src="images/GUI/AddMark_v02.png" width="700">
<br></br>
<br></br>
(3)  Give a name to the new condition and click the OK button.  
<br></br>
<br></br>
<img src="images/GUI/AddMark2.PNG" width="200">
<br></br>
<br></br>
(4)  The new stimulus mark will appear in the StimEditGUI with a different color (the red one as shown below).
<br></br>
<br></br>
<img src="images/GUI/NewCondition_v02.png" width="700">
<br></br>
<br></br>
You can also check the data table of the new condition by selecting the new condition in the drop-down list, as shown in the following figures.
<br></br>
<br></br>
<img src="images/GUI/NewCondition2_v02.png" width="700">
<br></br>
<br></br>
<br></br>
<br></br>
<img src="images/GUI/NewCondition3_v02.png" width="700">
<br></br>
<br></br>

You can also add multiple stimulus marks by typing multiple time points in the Add/Edit edit window. For example, we are adding stim marks time points every 25 seconds starting at t = 22s by typing 22:25:347, as shown in the following figures.
<br></br>
<br></br>
<img src="images/GUI/MultiTimePoints_v02.png" width="700">
<br></br>
<br></br>

<br></br>
<br></br>
<img src="images/GUI/MultiTimePoints2_v02.PNG" width="700">
<br></br>
<br></br>

## Editing stimulus marks:
Existed stimulus marks can be modified by selecting the stimulus mark in the Stim Window. For example, if you wish to change the condition label of the first stimulus mark (at the 31.2 time point) to Condition 2, first select the stimulus mark by dragging the mouse cursor over or enter 31.2 in the Add/ Edit Stims edit box, then select the condition label 2, as shown below.
<br></br>
<br></br>
<img src="images/GUI/EditMark_v02.png" width="700">
<br></br>
<br></br>
After that, the first mark will turn to red in the Stim window. The record of this mark will be moved to the user data table of Condition 2.
<br></br>
<br></br>
<img src="images/GUI/EditMark2_v02.png" width="700">
<br></br>
<br></br>

NOTE that after making changes in the StimEditGUI, you need to click the 'Save to file' button to save the changes back to the snirf file. If you don’t save this change back to the snirf file, it will have no effects in Homer3 MainGUI.

## Renaming conditions:
The name of condition labels can be modified in the StimEditGUI. To do that, click the **Rename condition** button and enter a new name in the pop-up dialog, as shown below.
<br></br>
<br></br>
<img src="images/GUI/RenameConds_v02.png" width="800">
<br></br>
<br></br>

NOTE: Due to a bug in the latest Homer3 version, new condition names have a one character limit. This will be fixed in a near future Homer3 release. For now please name the new condition using only one character.