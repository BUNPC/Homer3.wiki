## Introduction

Homer3 can calculate and view the hemodynamic response to different stimuli averaged at the run level, at the subject level, and at the group level. Prior to using this feature, please first make sure to organize your files in a specific way.

## Calculating Processing Stream 
After selecting the desired processing stream and modifying the parameter setting, as shown in the [Select Current Processing page](https://github.com/BUNPC/Homer3/wiki/Selecting-Current-Processing), you can run the processing stream by following these steps:  
1. Select a processing element you wish to calculate in the Current Processing Element window, then click the **Calculate** button to run the processing stream for the selected processing element.

<br></br>
<br></br>
<img src="images/RunProc/CalculateForRun.png" width="800">
<br></br>
<br></br>
  
2. If you want to calculate the hemodynamic response at a subject level, select the Subj element in the Current Processing Element window and click the **Calculate** button. Then Homer3 will automatically calculate every run element in this subject folder, also calculate the mean hemodynamic response for this subject.

<br></br>
<br></br>
<img src="images/RunProc/CalculateForSubj.png" width="800">
<br></br>
<br></br>

3. Similarly, to calculate the hemodynamic response at a group level, select the group element in the Current Processing Element window and click the **Calculate** button.  

<br></br>
<br></br>
<img src="images/RunProc/CalculateForGroup.png" width="800">
<br></br>
<br></br>
  
Once the calculation is completed, a groupResults.mat file will be generated, containing the HRFs for all conditions and channels of every subject in the currently selected group. 

## Displaying the HRF
After the calculation, you can export the HRF data (see [Exporting HRF and HRF mean data](https://github.com/BUNPC/Homer3/wiki/Exporting-HRF-and-HRF-mean-data)) or display these results in the Homer3 GUI by following these steps:  
1. Select the element you want to show in the Current Processing Element window (you can select any run, subject, or group element here), then click on the HRF box and the channels as shown below.  

<br></br>
<br></br>
<img src="images/RunProc/ViewHRF.png" width="800">
<br></br>
<br></br>
  
2. By default, the HbO data will show in the data plot window. You can display the HbR or HbT data by selecting the corresponding options, also display them simultaneously.  

<br></br>
<br></br>
<img src="images/RunProc/ViewHBO.png" width="800">
<br></br>
<br></br>

<br></br>
<br></br>
<img src="images/RunProc/ViewHBOandHBR.png" width="800">
<br></br>
<br></br>
  
3. If you have multiple conditions, Homer3 will display the HRF for the first condition by default. You can also choose the other conditions to plot their HRFs. 

<br></br>
<br></br>
<img src="images/RunProc/MultipleConds.png" width="800">
<br></br>
<br></br>
 