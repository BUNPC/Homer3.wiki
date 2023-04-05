# Working with Datasets using DataTree Library
<br></br>
The core piece of Homer3 is the DataTree library which implements the data tree storing the group data and the processing stream used to process it. By process we mean to generate the group, subject, session and run HRFs using the configured processing stream.  
<br></br>
DataTree is used by the Homer3 graphical user interfaces to process and display their data but it can be used standalone as an independent application. Instead of a grpahical user interface you would use commands in the Matlab Command Window to do the same processing and display it. DataTree has command line functions built into it that can be used for these purposes. 
<br></br>
## Getting Started:
<br></br>
#### Download:
<br></br>
Download DataTree library at [DataTree](https://github.com/jayd1860/DataTree/tree/development)
<br></br>
(NOTE: We link to the development branch for now until the next release which is coming soon ...)
<br></br>
#### Installation:
<pre>
cd  DataTree root folder
setpaths
</pre>
## Examples:
Here are a few simple but complete examples: 
<br></br>
#### Example 1:
Take the following 3 subject dataset.
<br></br>
<img src="./DataTree/images/Dataset_Example4_twNI.png" width="300">
<br></br>
 Change current folder to root data set folder:
<pre>
cd  C:/Users/Public/subjects/test/Example4_twNI
</pre>
Load dataset into data tree:
<pre>
dataTree = DataTreeClass();
</pre>
Plot raw data for current element, for  1st wavelength of 3 source/detector pairs , [2,3], [3,5] and [4,6]. 
<br></br>
NOTE: current element in the data tree by default is the first run of the first session of the first subject in a group. In this case it would be ***neuro_run01.snirf*** which has the group/subject/session/run ID = [1,1,1,1]. (It can be changed to point to any element in the data tree with the DataTreeClass.SetCurrElem() function):
<pre>
obj = dataTree.currElem;
obj.Load();
sdPairsSelect = [2,3,0,1; 3,5,0,1; 4,6,0,1];
h = obj.Plot('raw', sdPairsSelect);
</pre>
<img src="./DataTree/images/Raw-Data-Plot-CurrElem-Example4_twNI.png" width="1000">
<br></br>
Now run processing stream for current element and plot oncentration HRF for HbR of condition 1, for 3 channels with source/detector pairs, [2,3], [3,5] and [4,6]:
<br>
<pre>
sdPairsSelect = [2,3,1,2; 3,5,1,2; 4,6,1,2];
h = obj.Plot('conc hrf', sdPairsSelect);
obj.Calc();
</pre>
<img src="./DataTree/images/HRF-data-Plot-CurrElem-Example4_twNI.png" width="1000">
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
<br></br>
