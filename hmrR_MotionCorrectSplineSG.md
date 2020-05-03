SYNTAX:  
data_d = hmrR_MotionCorrectSplineSG(data_d, mlActAuto, p, FrameSize_sec, turnon)  

UI NAME:  
SplineSG_Motion_Correction  

DESCRIPTION:  
Perform a cubic spline correction of the motion artifacts identified in tIncCh. The algorithm follows the procedure describe by Scholkmann et al., Physiol. Meas. 31, 649-662 (2010). Set p = -1 to skip this function.  

INPUTS:
* data_d: SNIRF object containing time course data
* mlActAuto:
* p: Parameter p used in the spline interpolation. The value recommended in the literature is 0.99. Use -1 if you want to skip this motion correction.
* FrameSize_sec:
* turnon:Optional argument to enable/disable this function in a processing stream chain.  

OUTPUTS:
* data_d: SNIRF object containing time course data after spline interpolation correction  

USAGE OPTIONS:  
SplineSG_Motion_Correction: dod = hmrR_MotionCorrectSplineSG(dod, mlActAuto, p, FrameSize_sec, turnon)  

PARAMETERS:
* p: 0.99
* FrameSize_sec: 10
* turnon: 1