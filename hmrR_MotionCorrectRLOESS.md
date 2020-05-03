SYNTAX:  
data_dod = hmrR_MotionCorrectRLOESS(data_dod, span, turnon)  

UI NAME:  
Motion_Correct_RLOESS  

INPUTS:  
* data_dod: SNIRF data structure containing delta_OD  
* span:  
* turnon:   Optional argument to enable/disable this function in a processing stream chain  

OUTPUTS:  
* data_dod: SNIRF data structure containing delta_OD after motion correction, same size as dod (Channels that are not in the active ml remain unchanged).  

USAGE OPTIONS:  
Motion_Correct_RLOESS: dod = hmrR_MotionCorrectRLOESS(dod, span, turnon)  

PARAMETERS:  
span: 0.02  
turnon: 1