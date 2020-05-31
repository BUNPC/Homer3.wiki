.snirf format file is a new format in Homer3. It is a universal file format for storing and sharing NIRS data independently of any specific application-specific file format such as Matlab.  

When loading .nirs files into Homer3 for the first time, Homer3 will automatically convert the .nirs format files to the equivalent .snirf files and store the generated .snirf file in the same folder.

Homer3 provides the SnirfClass function that reads and writes .snirf files. The SnirfClass function is in the below path: 

`...\Homer3\DataTree\AcquiredData\Snirf\SnirfClass.m`

To load a .snirf file into Matlab workspace outside Homer3 GUI, you need to provide a file path and the name of the snirf file, and use the following code:  

`snirfObj = SnirfClass('path\snirf_to_be_loaded.snirf');`

Alternatively, you can create an empty snirfClass and call its Load method by using:

`snirfObj = SnirfClass();`  
`snirfObj.Load('path\snirf_to_be_loaded.snirf');`

For example, we load the ‘subjA_run01.snirf’ file which is in the ‘D:\0-BU\Homer3 test\Datasample’ path by typing 
 
`snirfObj = SnirfClass('D:\0-BU\Homer3 test\Datasample\subjA_run01.snirf');`

OR 

`snirfObj = SnirfClass();`  
`snirfObj.Load('D:\0-BU\Homer3 test\Datasample\subjA_run01.snirf');`

in the Matlab command window. 

Then the SnirfClass object will be loaded into Matlab workspace, and the format is shown below:
<br></br>
<br></br>
<img src="images/snirfLoader/snirfObj.PNG" width="400">
<br></br>
<br></br>
Detailed descriptions about the format could be found from [this link](https://github.com/fNIRS/snirf/blob/master/snirf_specification.md#snirf-data-format-summary).

Once any values in the SnirfClass object are changed, you can save the changes using this code: 

`snirfObj.Save('name_of_saved_snirf.snirf');`
