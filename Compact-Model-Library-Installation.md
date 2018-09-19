
# Installation instructions – for Lumerical INTERCONNECT:
 - To perform circuit simulations using the EBeam Compact Model Library, you need <a href=https://www.lumerical.com/tcad-products/interconnect/>Lumerical INTERCONNECT</a> (version R2018a or later) and then need to install the Compact Model Libraries (CML) provided here.
 - Library: 
   - a) ebeam_vYYYY_MM_DD.cml (Electron Beam Lithography technology library), 
 - Install the latest version of the CML libraries found in the folder ["klayout_dot_config/tech/EBeam/"](https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/tree/master/Lumerical_EBeam_CML):
   - Open the INTERCONNECT program, and find the “Element Library” window.
   - Right-click on the “Design kits” folder (at the bottom of the “Elements”) and select “Install”.
   - Select the E-beam CML file for the “Compact Model Library Package” (the CML file from the ZIP archive provided here)
   - Set the “Destination Folder” (any folder on your computer), and then click “OK”.
   - Now the elements should be available in a new “ebeam_v” folder in “Design kits”.
   - To use the E-beam elements, simply drag and drop the elements into the schematic editor.
   - Make sure to **exit** INTERCONNECT so that the Library definitions are saved to the configuration file.
 - (optional) More info on CMLs can be found on <a href="https://kb.lumerical.com/en/pic_cml.html">Lumerical's CML page</a> and <a href="https://kb.lumerical.com/en/ref_install_compact_model_library.html">Lumerical's CML installation page</a>.  For more information about how to use INTERCONNECT, please visit the <a href="https://kb.lumerical.com/en/index.html">Lumerical Knowledge Base</a>.
