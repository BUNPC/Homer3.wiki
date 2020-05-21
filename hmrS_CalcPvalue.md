**Syntax**:  
[pValuesS, pValuesS_cond]  = hmrS_CalcPvalue(yRuns, stimRuns, mlActRuns, baselineRange, hrfTimeWindow)

**UI Name**:  
Pvalues_on_Session

**Description**:  
Calculate the p-value matrix for a single session.

**Inputs**:
* yRuns:
* stimRuns:
* mlActRuns:
* baselineRange:
* hrfTimeWindow:

**Outputs**:
* pValuesS:
* pValuesS_cond:

**Usage Options**:
* Pvalues_on_Session_Concentration_Data: [pValuesS, pValuesS_cond] = hmrS_CalcPvalue(dcRuns, stimRuns, mlActRuns, baselineRange, hrfTimeWindow)

**Default Parameters**:
* baselineRange: [-2.0, 0.0]
* hrfTimeWindow: [-2.0, 20.0]