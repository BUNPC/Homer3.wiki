
## Inputs
Inputs are made available to the processing stream functions at the beginning. These include data from SNIRF files such as signals, probe geometries, and stimulus onset times, as well as time points and channels manually excluded in Homer3's GUI.

Note: Many user functions take the output of other user functions as their input, and may return the inputs listed in the table below. `hmrR_StimRejection`, for instance takes and returns `stim`, excluding stims that fall in regions denoted by `tIncMan` or `tIncAuto`. Which table they are listed in below depends on _whether or not they are available before the processing stream is run_, and _where they appear in the resulting groupResults structure_.

| Name  | Format |
| ------------- | ------------- |
| data  | [https://github.com/fNIRS/snirf/blob/master/snirf_specification.md#nirsidataj](data structure defined by the SNIRF file specification) |
| stim  | [stim structure defined by the SNIRF file specification](https://github.com/fNIRS/snirf/blob/master/snirf_specification.md#nirsistimj)  |
| probe  | [probe structure defined by the SIRF file specification](https://github.com/fNIRS/snirf/blob/master/snirf_specification.md#nirsiprobe) |
| tIncMan  | Cell array of 1D logical arrays. Each cell represents a data block, the array must consist of 1s and 0s and be equal in length to the time series data in the data block. 1s denote included time points, 0s denote excluded time points. |
| mlActMan | Cell array of 1D logical arrays. Each cell represents a data block, the array must consist of 1s and 0s and be equal in length to the number of channels in the data block. 1s denote included channels, 0s denote excluded channels. |

## Outputs
| Name  | Format |
| ------------- | ------------- |
| dod  | Content Cell  |
| dc  | Content Cell  |
| dodAvg | Content Cell  |
| dcAvg | Content Cell  |
| dodAvgStd | Content Cell  |
| dcAvgStd | Content Cell  |
| dodSum2 | Content Cell  |
| dcSum2 | Content Cell  |
| nTrials | Content Cell  |
| tIncAuto  | Content Cell  |
| mlActAuto | Content Cell  |
| tIncCh | Content Cell  |
