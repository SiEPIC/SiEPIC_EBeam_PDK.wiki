# Component Library description

## Waveguide

* CML model: **ebeam_wg_integral_1550**
* Description: strip waveguide for operation around 1550 nm.
* Draw in KLayout using Waveguide Type = ROUND_PATH
* Support for Monte Carlo using wafer map
* Support for TE and TM polarization
* Waveguide width ranging from 0.4 µm to 3.5 µm
* Waveguide Height ranging from 210 to 230 nm
* Model uses interpolation for geometries not in the database

## Grating Couplers

* CML model: **ebeam_gc_te1550** and **ebeam_gc_tm1550**
* Support for Monte Carlo using wafer map
* Support for TE and TM polarization
* Model uses S-Parameters generated for 9 variations.

## Disconnected waveguides

* CML model: **ebeam_disconnected_te1550** and **ebeam_disconnected_tm1550**
* Description: This component models what happens for a blunt waveguide ending (500 x 220 nm). Such a disconnect is identified as an error during layout verification, however, this effect is included in the Library for completeness to understand what happens when a port is left disconnected.  This was modelled by 3D-FDTD, and data saved as S11 parameters. The device has one port. 

This model is automatically used to simulate what happens when a component's pins are not terminated (see ebeam_terminator_te1550) or otherwise connected.
INTERCONNECT assumes that there is no reflection from disconnected ports; the assumption is that there is a perfect matching between the component and whatever is outside (perfectly absorbing).  This isn't physically correct. In order to account for the reflections from disconnected ports, the SiEPIC PDK in KLayout automatically adds this component to every disconnected port found in the layout. 

## Waveguide termination

* CML model: **ebeam_terminator_te1550** and **ebeam_terminator_tm1550**
* Description: Unused ports on components should be terminated to avoid reflections (see ebeam_disconnected_te1550). This terminator is a nano-taper that spreads the light into the oxide.  Even if a waveguide crosses near this taper end, the reflection is minimal (this is included in this model, 1 µm away, so the model is a worst-case reflection).
