# SiEPIC-EBeam-PDK Installation

There are three parts: 1) installation of KLayout, 2) installation of SiEPIC-EBeam-PDK + SiEPIC-Tools, and 3) installation of the SiEPIC-EBeam compact model library in Lumerical Interconnect.

## Install KLayout; version 0.25 or greater

* http://www.klayout.de/build.html (Windows, Linux)
	
There is a beta version of 0.25.1 (minor bug fixes from 0.25):
	
  * [OSX High Sierra](https://www.dropbox.com/s/yml811tqclhx7a7/klayout-0.25.1-macOS-HighSierra-1-Qt593mp.dmg?dl=1)
		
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

# Old instructions, for KLayout before version 0.25:

https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/wiki/KLayout-pre-0.25-Installation-Instructions