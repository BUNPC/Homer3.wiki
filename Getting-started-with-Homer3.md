## Installing and running Homer3 from source in MATLAB

Homer3 is open source MATLAB software and can easily be run from source with an installation of the MATLAB interpreter.

[**Download the latest Homer3 release from GitHub**](https://github.com/BUNPC/Homer3/releases/latest). The source code is available as a zip file.

Open MATLAB and in the command window, change the current folder to the Homer3 root folder that you downloaded. In the MATLAB command window, run

```matlab
setpaths
```

This will add the Homer3 functions to the PATH of your MATLAB instance. This needs to be repeated each time you start MATLAB.

To launch the Homer3 GUI, run

```matlab
setpaths
```

Next, navigate to a subject folder and select to open it. 

Homer3 will ask you to choose a processing options config file. If you do not have one to select, click the CANCEL button and a default config file will be generated for you. 

## Installing and running Homer3 if you do NOT have MATLAB

Homer3 can be used via the MATLAB Runtime Environment if you do not own a MATLAB license.

### Windows:
* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Windows from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime will not work!
* Download the latest [Homer3 release](https://github.com/BUNPC/Homer3/releases/latest) from GitHub. Be sure to download the .zip file that matches your platform!
* Navigate to the homer3_install folder you have just downloaded and unzipped. 
* Double click on the file setup.bat. This should start the installation process. When it finishes you should see a Homer3 icon on your Desktop.
* You can now execute Homer3 by double clicking the Homer3 icon on the desktop.

### Mac:
* Download and install the 64-bit MATLAB Runtime R2017b (9.3) for Mac from the [Mathworks website](https://www.mathworks.com/products/compiler/matlab-runtime.html). Other versions of the MATLAB Runtime will not work!
* Download the latest [Homer3 release](https://github.com/BUNPC/Homer3/releases/latest) from GitHub. Be sure to download the .zip file that matches your platform!
* In Finder, navigate to the homer3_install folder you have just downloaded and unzipped. 
* Double click on the file setup.bat. This should start the installation process. When it finishes you should see a Homer3 icon on your Desktop.
* You can now execute Homer3 by double clicking the Homer3 icon on the desktop.

You will be asked to choose a processing options config file. Select the only one available, test_process.cfg. Once selected, Homer3 should open the test.snirf data file in the installation repository. 

To navigate to a new group folder, use the File menu.
