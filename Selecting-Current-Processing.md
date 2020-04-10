## Introduction
ProcStreamOptionsGUI is an independent GUI that can display the current processing stream and allow users to modify the parameter settings. ProcStreamEditGUI is another independent GUI from which you can create and edit your processing stream. Typically, the two GUIs are accessed from the Homer3 GUI.

## Choosing a processing stream configuration file
After running Homer3 and navigating to a group folder, Homer3 will ask you to choose a processing options config file (.cfg format). If you already have one config file, select the one you have, and the processing stream will be loaded. If you do not have one to select, click the CANCEL button, and a Loading default config file dialog will appear, as shown below.  

<br></br>
<br></br>
<img src="images/SelectProc/01_Loading default config.png" width="300">
<br></br>
<br></br>

Click the OK button, and a default config file will be generated for you.

## Checking the current processing stream
You can check the current processing stream and edit the parameters options in the processing stream by using the ProcStreamOptionsGUI. Please follow these steps:   
1. To open the ProcStreamOptionsGUI, click the button **Edit Options** in Homer3 GUI.  

<br></br>
<br></br>
<img src="images/SelectProc/02_Edit options.png" width="600">
<br></br>
<br></br>

2. The ProcStreamOptionsGUI dialog will appear. If you have selected your own config file, the processing stream will be displayed in the dialog. If a default processing stream has been loaded, the dialog will be shown as follows.  

<br></br>
<br></br>
<img src="images/SelectProc/03_default processing stream.png" width="600">
<br></br>
<br></br>

The default provides a simple processing stream as an example consisting of four functions: hmrR_Intensity2OD, hmrR_BandpassFilt, hmrR_OD2Conc_new, and hmrR_BlockAvg. Each function is divided into rows by gray lines and typically contains function name, parameters associated with the function, and edit boxes where the parameter values can be modified. Furthermore, placing the cursor over the function name will bring up a brief introduction to the function.  

3. Type in the edit boxes to modify the function parameters or leave them as default values. Click the **EXIT** button to close the dialog, and you will return to the Homer3 GUI.  

<br></br>
<br></br>
<img src="images/SelectProc/04_parameters dialog.png" width="300">
<br></br>
<br></br>

4. Note that prior to opening the ProcStreamOptionsGUI, please first select the element that you want to check.  
   * If you wish to check the processing stream for a run (snirf file), select the run in the data tree hierarchy from the Current Processing Element window or select the **Run** button from the Processing Level window. Then the ProcStreamOptionsGUI dialog will look like below.  
<br></br>
<br></br>
<img src="images/SelectProc/05_edit options for run.png" width="600">
<br></br>
<br></br>

   * If you select a subject in the data tree hierarchy or select the **Subj** button in the Processing Level window, the ProcStreamOptionsGUI dialog showing the processing stream for the subject level will appear as shown below.  
<br></br>
<br></br>
<img src="images/SelectProc/06_edit options for subj.png" width="600">
<br></br>
<br></br>

   * The ProcStreamOptionsGUI dialog showing the processing stream for the group level will appear if you select the group in the data tree hierarchy or select the **Group** button in the Processing Level window.  
<br></br>
<br></br>
<img src="images/SelectProc/07_edit options for group.png" width="600">
<br></br>
<br></br> 

## Editing the processing stream
If you have specific data processing needs that vary from the default configuration, the current processing stream can be edited or a custom processing stream can be created from the ProcStreamEditGUI. Please follow these steps:  
1. To start the ProcStreamEditGUI, go into the **Tools** menu and select **Edit Processing Stream**.  

<br></br>
<br></br>
<img src="images/SelectProc/08_open processing gui.png" width="600">
<br></br>
<br></br> 

2. The ProcStreamEditGUI dialog will appear. The GUI mainly includes four sections: Registry Functions window, Usage Options window, Current Processing Stream window, and Help window, as seen below.  

<br></br>
<br></br>
<img src="images/SelectProc/09_proc stream edit gui window.png" width="600">
<br></br>
<br></br> 
 
* **Registry Functions window** provides a list of functions that are commonly used in fNIRS data analysis. 
* **Usage Options window** provides possible usages for several functions (only hmrR_BlockAvg and hmrR_PCAFilter at present). For example, you can select to use the BlockAvg function on the optical density data or the concentration data by clicking the corresponding option in the Usage Options window.
* **Help window** provides a brief description of the selected function or usage option. You can read the help information and familiarize yourself with these functions by clicking each function name in the Registry Functions and Usage Options window. 
* **Current Processing Stream window** shows the processing stream you are creating or using for the data.  

3. If you have loaded the default config file, four functions will display in the Current Processing Stream window. You can remove all the functions before creating a new processing stream by clicking the **Clear All** button.  

<br></br>
<br></br>
<img src="images/SelectProc/10_clear all stream.png" width="600">
<br></br>
<br></br> 
 
   The dialog would look like this, with no entries in the Current Processing Stream window.  

<br></br>
<br></br>
<img src="images/SelectProc/11_blank stream window.png" width="600">
<br></br>
<br></br> 
 
4. Here is an example of creating a simple processing stream with four functions:  
a) **hmrR_Intensity2OD**: convert raw data to optical density;  
b) **hmrR_BandpassFilt**: bandpass filter on the optical density;  
c) **hmrR_OD2Conc**: convert the filtered optical density to Hb concentration;  
d) **hmrR_BlockAvg**: calculate the average response.  

To create this processing stream, select each of the four functions above from the Registry Functions window and click the **Add** button one by one.  

<br></br>
<br></br>
<img src="images/SelectProc/12_adding functions.png" width="600">
<br></br>
<br></br> 

<br></br>
<br></br>
<img src="images/SelectProc/13_processing stream example.png" width="600">
<br></br>
<br></br> 
 
5. The order of these functions can be changed by selecting a function in the Processing Stream Window and clicking the **Up** or **Down** button to move the function one space up or down.  

<br></br>
<br></br>
<img src="images/SelectProc/14_up or down functions.png" width="600">
<br></br>
<br></br> 
 
6. Similarly, you can also move to **Subject** or **Group** in the Registry Functions window and create the processing stream for the subject- or group-level analysis by adding functions.  

<br></br>
<br></br>
<img src="images/SelectProc/15_functions for subj.png" width="600">
<br></br>
<br></br> 

<br></br>
<br></br>
<img src="images/SelectProc/16_functions for group.png" width="600">
<br></br>
<br></br> 
 
7. When you complete the desired processing stream, click the **Save** button to save this stream to a config file (.cfg format).  

<br></br>
<br></br>
<img src="images/SelectProc/17_save config file.png" width="600">
<br></br>
<br></br> 

<br></br>
<br></br>
<img src="images/SelectProc/18_give name to config file.png" width="400">
<br></br>
<br></br> 

8. To load or change a processing stream that you already have into the ProcStreamEditGUI, click the **Load** button and choose the processing stream config file. It will appear in the Current Processing Stream Window. Then you can add, delete, or move functions in the loaded processing stream as described above.  

<br></br>
<br></br>
<img src="images/SelectProc/19_load config file.png" width="600">
<br></br>
<br></br> 

<br></br>
<br></br>
<img src="images/SelectProc/20_select a config file.png" width="400">
<br></br>
<br></br> 

9. After that, you can exit from the ProcStreamEditGUI by clicking the **Exit** button, move to the Homer3 GUI, and open the ProcStreamOptionsGUI to modify parameters of each function usage by clicking the Edit Options button as described in the Section ‘**Checking the current processing stream**.’

<br></br>
<br></br>
<img src="images/SelectProc/21_exit procstream gui.png" width="600">
<br></br>
<br></br> 





