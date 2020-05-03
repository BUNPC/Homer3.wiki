SYNTAX:  
data_dod = hmrR_MotionCorrectSpline(data_dod, mlAct, tIncCh, p, turnon)  

UI NAME:  
Spline_Motion_Correction  

DESCRIPTION:  
Perform a cubic spline correction of the motion artifacts identified in tIncCh. The algorithm follows the procedure describe by Scholkmann et al., Physiol. Meas. 31, 649-662 (2010). Set p = -1 to skip this function.  

INPUTS:  
* data_dod:SNIRF data structure containing delta_OD 
* mlAct:
* tIncCh: Matrix of included time points (1=included; 0=not included (movement) The matrix is #time points x #channels and usually comes from hmrR_MotionArtifactByChannel()
* p:Parameter p used in the spline interpolation. The value recommended in the literature is 0.99. Use -1 if you want to skip this motion correction.
* turnon: Optional argument to enable/disable this function in a processing stream chain  

OUTPUTS:
* dod: SNIRF data structure containing delta_OD after spline interpolation correction, same size as dod (Channels that are not in the active ml remain unchanged)  

USAGE OPTIONS:  
Spline_Motion_Correction: dod = hmrR_MotionCorrectSpline(dod, mlActAuto, tIncAutoCh, p, turnon)  

PARAMETERS:
* p: 0.99
* turnon: 1