### Adding a new stimulus mark:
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

### Editing stimulus marks:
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

### Renaming conditions:
The name of condition labels can be modified in the StimEditGUI. To do that, click the **Rename condition** button and enter a new name in the pop-up dialog, as shown below.
<br></br>
<br></br>
<img src="images/GUI/RenameConds_v02.png" width="800">
<br></br>
<br></br>

NOTE: Due to a bug in the latest Homer3 version, new condition names have a one character limit. This will be fixed in a near future Homer3 release. For now please name the new condition using only one character.