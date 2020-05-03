Any directory that contains one or more files with the .nirs extension is considered by Homer3 to be a group, organized into sub-groups called subjects (or sessions).  

Each .nirs file in the group is in the NIRS format and logically belongs to a subject. The name of each .nirs file determines to which subject it belongs. By organizing files in the way shown in the following figure, it is possible to calculate and view the hemodynamic response to different stimuli averaged at the run level, at the subject level, and at the group level.
<br></br>
<br></br>
<img src="images/InputFiles/FilesStructure.PNG" width="500">
<br></br>
<br></br>

For example, the 'Sampledata' group  
subjA_run01.nirs  
subjA_run02.nirs  
subjA_run03.nirs  
subjB_run01.nirs  
subjB_run02.nirs  
subjC_run01.nirs  
subjC_run02.nirs  
subjD_run01.nirs  
subjE_run01.nirs  
subjE_run02.nirs  
subjE_run03.nirs  
consists of the 5 subjects, subjA, subjB, subjC, subjD and subjE, with 3, 2, 2, 1 and 3 runs respectively, totaling 11 files.  

After loading the group into Homer3, these nirs. format files will be converted to snirf. format files and displayed in the Homer3 GUI, as shown below.
<br></br>
<br></br>
<img src="images/InputFiles/FilesStructure2.png" width="800">
<br></br>
<br></br>