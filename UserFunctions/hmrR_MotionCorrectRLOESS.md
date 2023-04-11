**UI Name** :  
Motion_Correct_RLOESS  

**Syntax** :  
data_dod = hmrR_MotionCorrectRLOESS(data_dod, span, turnon)  

**Inputs** :  
* data_dod: SNIRF data structure containing delta_OD.  
* span:  
* turnon: Optional argument to enable/disable this function in a processing stream chain.  

**Outputs** :  
* data_dod: SNIRF data structure containing delta_OD after motion correction, the same size as dod (Channels that are not in the active ml remain unchanged).  

**Usage Options** :  
* Motion_Correct_RLOESS: dod = hmrR_MotionCorrectRLOESS(dod, span, turnon)  

**Default Parameters** :  
* span: 0.02  
* turnon: 1

**Prerequisites** :
* Intensity_to_Delta_OD: dod = hmrR_Intensity2OD( intensity )