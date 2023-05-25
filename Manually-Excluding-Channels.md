# Manually Excluding Channels

Manually excluding channels means a) marking channels that the user considers to have bad or unusable data as inactive and  b) adding functions to the processing stream that use the list of channels marked inactive to exclude those them session, subject or group HRF averaging. 
<br></br>

Here's an example with the following dataset:
<br></br>
<img src="./images/ManuallyExcludedData/FRESH-Motor_small/Dataset.png" width="400">
<br></br>
<br></br>
Below is the HRF average for subject **sub-02** for channel S10-D18, where this channel is included in the processing of all runs. 
<br></br>
<img src="./images/ManuallyExcludedData/FRESH-Motor_small/NoManualChannelExclusion.png" width="500">
<br></br>
Suppose we have bad data for channel S10-D18 in the runs 
<br></br>
**sub-02_ses-left2s_task-FRESHMOTOR_nirs.snirf**</br>
**sub-03_ses-right2s_task-FRESHMOTOR_nirs.snirf**
<br></br>

We want to then manually exclude the data on this channel for the above runs from HRF averaging for subject sub-02.  

## Creating a Processing Stream that Excludes Bad Channels
<br>
To exclude bad channels from processing it is not enough to identify and mark the bad channels. The processing stream has to be configured with functions that use the list of active/inactive channels to exclude bad channels from HRF averaging at the session, subject and group levels. The Homer3 parameter that holds the list of manually marked  channels as active/inactive is called <font color=#ff5301>mlActMan</font>. 
<br></br>
It is important to note that currently manually marking channels as bad is done at the run level only. While the actual exclusion of channels from HRF averaging is done at all  levels, that is, run, session, subject and group. At the run level it means not producing an HRF for that channel and that run. At the non run level it means the HRF there will be one less HRF to average for that channel.
<br></br>
To use the parameter <font color=#ff5301>mlActMan</font> to excude bad channels from  processing <br></br>

1. Choose a run level function that accepts <font color=#ff5301>mlActMan</font> as input and outputs <font color=#ff5301>mlActAuto</font>. So one such run-level function is **hmrR_PruneChannels**. 

2. Then add a run level HRF averaging function that accepts as input <font color=#ff5301>mlActAuto</font> and uses to exclude bad channels (by not generating an HRF for the inactive/bad channels). One such function is **hmrR_GLM**
<br></br>

<img src="./images/ManuallyExcludedData/ProcStreamManualChannelExclusion_2.png" width="500">
<br></br>
<br></br>

## Marking Bad Channels
You mark bad or excluded channels by left clicking on the channel in the probe axes. Currently this excludes the channel for ALL wavelengths.
<br></br>
Exclude channel S10-D18 for run  sub-02_ses-left2s_task-FRESHMOTOR_nirs.snirf
<br></br>
<img src="./images/ManuallyExcludedData/FRESH-Motor_small/ManualChannelExclusion_1.png" width="500">
<br></br>
Exclude channel S10-D18 for run  sub-03_ses-right2s_task-FRESHMOTOR_nirs.snirf
<br></br>
<img src="./images/ManuallyExcludedData/FRESH-Motor_small/ManualChannelExclusion_2.png" width="500">
<br></br>

Rerun HRF processing for subject sub-02
<br></br>
<img src="./images/ManuallyExcludedData/FRESH-Motor_small/ManualChannelExclusion_Subj2_HRF.png" width="500">
<br></br>

