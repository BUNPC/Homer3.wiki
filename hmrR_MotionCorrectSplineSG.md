**UI Name** :  
SplineSG_Motion_Correction  

**Syntax** :  
data_d = hmrR_MotionCorrectSplineSG(data_d, mlActAuto, p, FrameSize_sec, turnon)  

**Description** :  
Perform a cubic spline correction of the motion artifacts identified in tIncCh. The algorithm follows the procedure describe by Scholkmann et al., Physiol. Meas. 31, 649-662 (2010). Set p = -1 to skip this function.  

**Inputs** :
* data_d: SNIRF object containing time course data.
* mlActAuto:
* p: Parameter p used in the spline interpolation. The value recommended in the literature is 0.99. Use -1 if you want to skip this motion correction.
* FrameSize_sec:
* turnon: Optional argument to enable/disable this function in a processing stream chain.  

**Outputs** :
* data_d: SNIRF object containing time course data after spline interpolation correction.  

**Usage Options** :  
* SplineSG_Motion_Correction: dod = hmrR_MotionCorrectSplineSG(dod, mlActAuto, p, FrameSize_sec, turnon)  

**Default Parameters** :
* p=0.99
* FrameSize_sec=10
* turnon=1

**Prerequisites** :
* Intensity_to_Delta_OD: dod = hmrR_Intensity2OD( intensity )