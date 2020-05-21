**UI Name** :  
Run_Average 

**Syntax** :  
[yAvg, nTrials] = hmrS_RunAvg(yAvgRuns, mlActRuns, nTrialsRuns)

**Description** :  
Calculate average HRF of all runs for one subject. 

**Inputs** :
* yAvgRuns:
* mlActRuns:
* nTrialsRuns:

**Outputs** :
* yAvgOut: the averaged results
* nTrials: the number of trials averaged for each condition across all runs

**Usage Options** :
* Run_Average_on_Concentration_Data:  [dcAvg, nTrials]  = hmrS_RunAvg(dcAvgRuns, mlActRuns, nTrialsRuns)
* Run_Average_on_Delta_OD_Data:       [dodAvg, nTrials] = hmrS_RunAvg(dodAvgRuns, mlActRuns, nTrialsRuns)