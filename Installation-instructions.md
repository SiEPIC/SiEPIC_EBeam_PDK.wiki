# SiEPIC-EBeam-PDK Installation

There are three parts: 1) installation of KLayout, 2) installation of SiEPIC-EBeam-PDK + SiEPIC-Tools, and 3) installation of the SiEPIC-EBeam compact model library in Lumerical Interconnect.

## Install KLayout; version 0.25 or greater

* http://www.klayout.de/build.html (Windows, Linux)
	
There is a beta version of 0.25.1 (minor bug fixes from 0.25):
	
  * [OSX High Sierra](https://www.dropbox.com/s/yml811tqclhx7a7/klayout-0.25.1-macOS-HighSierra-1-Qt593mp.dmg?dl=1)
		
  * [OSX Yosemite](https://www.dropbox.com/s/ee6qm3f0bn5ub7o/klayout-0.25.1-MacOSX-Yosemite-1-Qt593mp.dmg?dl=1)

  * [Windows 64 bit](https://drive.google.com/open?id=1o7e7MA6AoLjTDAMLN7m7H4GFBhGnwX-r)
	
  * [Windows 64 bit (rar)](https://drive.google.com/file/d/1cwCm0PT25uiLvorI7-nufvDfOhuRHZvh/view?usp=sharing)

## Install SiEPIC-EBeam-PDK + SiEPIC-Tools

The Tools are distributed using KLayout's Package Manager, which was introduced in version 0.25. 

Open KLayout, then menu item Tools | Manage Packages

* Install the **'SiEPIC-Tools'** package

* Install the **'SiEPIC-EBeam-PDK'** package

* [Windows only:] Install the **'Windows_Python_Packages_for_KLayout'** package: this includes some packages that are missing in the Python distribution included in KLayout, such as numpy (math package), which is useful for making complex PCells and required for integration with Lumerical INTERCONNECT and FDTD Solutions tools.

* Restart KLayout

* You should see a new menu item, "SiEPIC" with the version number

* Check back periodically in the Package Manager for updates

## Installation instructions – SiPIC-EBeam compact model library in Lumerical INTERCONNECT:

* Create a new layout (File | New), and choose EBeam as the technology, top cell = test.

* then menu item, SiEPIC | Simulation | Setup Lumerical INTERCONNECT Compact Model Library

* INTERCONNECT should open, and you should get a confirmation that the library is loaded

* Close INTERCONNECT so that the library information is saved.


---------
---------
---------

# Old instructions

## Download:

Download the latest release of the EBeam PDK: 
<a href="https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/releases/latest">Source code latest release (zip) of the SiEPIC_EBeam_PDK</a>, or the latest <a href="https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/archive/master.zip">development version (master)</a>.

Download the latest release of SiEPIC-Tools: 
<a href="https://github.com/lukasc-ubc/SiEPIC-Tools/releases/latest">Source code latest release (zip)</a>, or the latest <a href="https://github.com/lukasc-ubc/SiEPIC-Tools/archive/master.zip">development version (master)</a>.


## Installation instructions:

Installation consists of two parts: a) installing the SiEPIC-Tools and EBeam-PDK within KLayout, b) installing the PDK within Lumerical INTERCONNECT. Finally, test the installation and integration.

### Installation instructions – for KLayout:
 - Make sure you have <a href="http://www.klayout.de/build.html">KLayout version 0.24.10 or higher</a> installed.  Check that it runs.
 - Unzip the installation ZIP files
 - Copy the files from the klayout_dot_config folder (from the zip file) into your KLayout configuration folder: 
   - On Linux and OSX, this is $HOME/.klayout
   - On OSX, open the program Terminal.App.  Assuming you downloaded the master.zip, type in: cp -r $HOME/Downloads/SiEPIC_EBeam_PDK-master/klayout_dot_config/* $HOME/.klayout/
   - On windows systems, the KLayout configuration folder can be found under C:\Users\YOURUSERNAME\KLayout.  Note: this should place the files in what <a href="http://www.klayout.de/doc/about/macro_editor.html">KLayout's Macro editor</a> calls [Local]; files should **not** go in [Global], which on Windows is the application's installation path, i.e., **don't** put them in C:\Users\YOURUSERNAME\AppData\Roaming\KLayout (64bit)
 - Start KLayout
 - You should:
   - get a message (default layer properties file is not configured).
   - see a top-level menu called “SiEPIC”
   - If you don’t see these, the SiEPIC klayout files are not correctly installed. Go back to the KLayout configuration installation above.
 - File – Setup (Windows) or KLayout – Preferences (OSX)
   - Application – Editing Mode. turn on “Use editing mode by default”
   - Ok
 - Menu SiEPIC – SiEPIC initialization  (configures the shortcut keys as per other popular layout tools). Check the message at the bottom of the screen which confirms if it was successful.
 - Quit and restart KLayout

### Installation instructions – for Lumerical INTERCONNECT:
 - To take advantage of the circuit simulations from layout capability, you need <a href=https://www.lumerical.com/tcad-products/interconnect/>Lumerical INTERCONNECT</a> (version R2018a or later) and then need to install the Compact Model Libraries (CML) provided here.
 - There are two libraries: 
   - a) ebeam_YYYY_MM_DD.cml (Electron Beam Lithography technology library), 
   - b) GSiP_YYYY_MM_DD.cml (Generic Silicon Photonics technology library).
 - Install the latest version of the CML libraries found in the folder "klayout_dot_config/tech/EBeam/":
   - Open the INTERCONNECT program, and find the “Element Library” window.
   - Right-click on the “Design kits” folder (at the bottom of the “Elements”) and select “Install”.
   - Select the E-beam CML file for the “Compact Model Library Package” (the CML file from the ZIP archive provided here)
   - Set the “Destination Folder” (any folder on your computer), and then click “OK”.
   - Now the elements should be available in a new “ebeam_v” folder in “Design kits”.
   - To use the E-beam elements, simply drag and drop the elements into the schematic editor.
   - Similar for GSiP components.
   - Make sure to **exit** INTERCONNECT so that the Library definitions are saved to the configuration file.
 - (optional) More info on CMLs can be found on <a href="https://kb.lumerical.com/en/pic_cml.html">Lumerical's CML page</a> and <a href="https://kb.lumerical.com/en/ref_install_compact_model_library.html">Lumerical's CML installation page</a>.  For more information about how to use INTERCONNECT, please visit the <a href="https://kb.lumerical.com/en/index.html">Lumerical Knowledge Base</a>.

### Installation instructions – verify the KLayout + INTERCONNECT integration:

To test the KLayout + INTERCONNECT integration:
 - open KLayout, and load the layout "Examples/RingResonator.gds"
 - click the INTERCONNECT icon, ok
 - INTERCONNECT should open, and you should see a simulation of an optical spectrum within one minute.

## Installation videos for KLayout:

Windows:

[![PDK installation in Windows](http://img.youtube.com/vi/mIfMn0ZVUks/0.jpg)](https://www.youtube.com/watch?v=mIfMn0ZVUks)

OSX:

[![PDK installation in OSX](http://img.youtube.com/vi/YO6WR-dVekU/0.jpg)](https://www.youtube.com/watch?v=YO6WR-dVekU)


## Trouble-shooting:

### Errors in INTERCONNECT ::MC_

The following errors appear in INTERCONNECT when using this PDK.  Please ignore these.  They are warnings and do not affect the simulations.
![image](https://s3.amazonaws.com/edx-course-phot1x-chrostowski/2016T3/INTERCONNECT_MC_warning.png)


### Launch INTERCONNECT simulation doesn't work:

The icon in the Toolbar, or the menu item SiEPIC > INTERCONNECT, doesn't do anything...

![image](https://cloud.githubusercontent.com/assets/15843200/14871243/4a7c30fc-0c95-11e6-8b32-12aba87e335a.png)

Possible cause is that the path to INTERCONNECT in KLayout does not match where it is installed.  Check this in the script:

1) Tools > Macro Development (F5)

![image](https://cloud.githubusercontent.com/assets/15843200/14871284/acb57f3a-0c95-11e6-9398-e8bef9a9f7f0.png)

![image](https://cloud.githubusercontent.com/assets/15843200/14871289/b46dc160-0c95-11e6-8c40-3d4dd1bdd48e.png)

2) In the Macro Development window, click on "Python", and "[Local]",

![image](https://cloud.githubusercontent.com/assets/15843200/14871300/cebc3d80-0c95-11e6-98f8-9256d0198084.png)

3) then find "INTERCONNECT - Launch Lumerical INTERCONNECT".  Scroll down to the bottom where the application paths are defined:
![image](https://cloud.githubusercontent.com/assets/15843200/14871319/eb27d13c-0c95-11e6-9678-65a129f3b042.png)

4) Find your platform (win = Windows, darwin = OSX, linux = Linux). Check if this is correct.  If not, edit the path according to where INTERCONNECT is installed.  Note the "\\\\" for windows should be there.

## Layers are missing, or other SiEPIC-PDK errors

Double-check that the PDK is installed in the correct folder, called [Local].

On windows, this is C:\Users\USERNAME\KLayout

This shows up in KLayout as a [Local]

Perhaps you installed it somewhere else, e.g., [Global]?  More info on folder locations:  http://www.klayout.de/doc/about/macro_editor.html

![](https://edxuploads.s3.amazonaws.com/14612256581985082.png)