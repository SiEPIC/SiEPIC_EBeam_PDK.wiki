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
*  Description: Fully-etched fiber-waveguide grating couplers with sub-wavelength gratings showing high coupling efficiency as well as low back reflections forboth transverse electric (TE) and transverse magnetic (TM) modes., EBeam fabrication cost is reduced by ~2-3X when eliminating the shallow etch.<br>
* Incremental Fabrication Cost: $0.02 each on Layer 1.<br>
* Performance:,·,TE – 4.1 dB loss, 30.6 nm 1-dB bandwidth,·,TM – 3.7 dB loss, 47.5 nm 1-dB bandwidth
* Design tools & methodology:,·,2D &amp; 3D FDTD(Lumerical Solutions),·,Scripted mask layout (Mentor Graphics Pyxis)
* Number of fabrication iterations (separate runs) to get to published results: 6
* Number of variations fabricated: 100+
* Reference: Yun Wang, et al., "Focusing sub-wavelength grating couplers with low back reflections for rapid prototyping of silicon photonic circuits", Optics Express, vol. 22, no. 17: OSA, pp. 20652-20662, 08/2014, http://dx.doi.org/10.1364/OE.22.020652
* Support for Monte Carlo using wafer map
* Support for TE and TM polarization
* Model uses S-Parameters generated for 9 variations.



<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/852adf1.jpg" alt="1" width ="300" height="300" ><br>
  <figcaption>Fig.1 - SEM of op view of the sub-wavelength grating coupler.</figcaption>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/876f53f.jpg" alt="2" width = "300" height = "300" ><br>
  <figcaption>Fig.2 - SEM of side view of the sub-wavelength grating coupler.</figcaption>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/88253e7.jpg" alt="3"  width ="300" height="300"><br>
  <figcaption>Fig.3 - Measured spectra of 11 identical sub-wavelength grating couplers. </figcaption>
</figure></td>
  </tr>
</table></div>



<div class="tg-wrap"><table>
  <tr><th>Coupler type</th>
    <th>Publication</th>
    <th>Details</th></tr>
<tr>
    <td>Uniform</td>
    <td>YunWang, et al., “Focusing sub-wavelength grating couplers with low back<br>reflections for rapid prototyping of silicon photonic circuits”, Optics Express,<br>08/2014</td>
    <td><ul><li>Fully-etched fiber-waveguide grating couplers with sub-wavelength gratings.</li>
            <li>TE – 4.1 dB loss, 30.6 nm 1-dB bandwidth, XXº incident angle.</li>
            <li>TM – 3.7 dB loss, 47.5 nm 1-dB bandwidth, XXº incident angle.</li>
            <li>Repeatable results</li></ul></td></tr>
<tr>
    <td>Apodized</td>
    <td>YunWang, et al., “Apodized focusing fully etched sub-wavelength grating couplers”.<br>Photonics Journal, 2015</td>
    <td><ul><li>Reduced insertion loss.</li> <li>TE – 3.2 dB loss, 36 nm 1-dB bandwidth, -24 dB back,reflections, -31º incident angle</li><li>TM – 3.3 dB loss, 37 nm 1-dB bandwidth, -21 dB back,reflections, 10º incident angle</li><li>Less repeatable results</li></ul></td>
  </tr>
  <tr>
    <td>Broadband</td>
    <td>YunWang, et al., “Design of Broadband<br>Sub-Wavelength Grating Couplers with Low Back Reflection”, Optics Letters,<br>9/2015</td>
    <td><ul><li>Increased bandwidth, but slightly lower coupling efficiency</li><li>TE – X dB loss, X nm 1-dB bandwidth, XXº incident angle</li><li>TM – X dB loss, X nm 1-dB bandwidth, XXº incident angle</li><li>Small Fabry-Perot ripples 0.08 dB due to the low reflections (-23 dB)</li><li>Repeatable results</li></ul></td>
  </tr>
</table></div>



## Y Branch - 3 dB splitter
* CML model: **ebeam_y_1550**
* Description: 50/50% splitter. Useful for splitting light, Mach-Zehner Interferometers, etc.  The layout parameters for the device were taken from the journal paper below, and implemented in EBeam lithography.
* Performance: Excess loss <1 dB.
* Design tools & methodology: FDTD(Lumerical FDTD Solutions)
* Reference: Y Zhang, et al., “A compact and low loss Y-junction for submicron silicon waveguide”, Opt. Express, 21/1, pp. 1310-1316 (2013) http://dx.doi.org/10.1364/OE.21.001310

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/6fbf586.jpg" alt="1" width ="300" height="300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/7904e9d.jpg" alt="2" width = "300" height = "300" ><br>
</figure></td>
    <td><figure>
  </tr>
</table></div>


## Waveguide Bragg Grating
* CML model: **ebeam_bragg_te1550**
* Description: Uniform waveguide Bragg gratings, 1st order, TE polarization.  This design provides a simple method of varying the grating strength (kappa).  This allows for apodization.
* Performance: <ul><li>Kappa ranging from ~0 to 140,000 m-1, for a fixed ∆W = 50 nm, with misalignment technique</li><li> Measured with air cladding; expect reduced kappa with oxide cladding.</li></ul>
* Design tools & methodology: <ul><li>Hand-drawn layout (kLayout)</li><li> Post-fabrication modeling using Eigenmode (Lumerical MODE Solutions) 3D-FDTD (Lumerical FDTD Solutions)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 1
* Number of variations fabricated: 10
* Reference: Xu Wang, et al., "Precise control of the coupling coefficient through destructive interference in silicon waveguide Bragg gratings", Optics Letters, vol. 39, issue 19, pp. 5519-5522, 10/2014
http://dx.doi.org/10.1364/OL.39.005519
<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/3f1430d.png" alt="1" width ="300" height="300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/4042553.png" alt="2" width = "300" height = "300" ><br>
</figure></td>
    <td><figure>
  </tr>
</table></div>



## Disconnected waveguides

* CML model: **ebeam_disconnected_te1550** and **ebeam_disconnected_tm1550**
* Description: This component models what happens for a blunt waveguide ending (500 x 220 nm). Such a disconnect is identified as an error during layout verification, however, this effect is included in the Library for completeness to understand what happens when a port is left disconnected.  This was modelled by 3D-FDTD, and data saved as S11 parameters. The device has one port. 

This model is automatically used to simulate what happens when a component's pins are not terminated (see ebeam_terminator_te1550) or otherwise connected.
INTERCONNECT assumes that there is no reflection from disconnected ports; the assumption is that there is a perfect matching between the component and whatever is outside (perfectly absorbing).  This isn't physically correct. In order to account for the reflections from disconnected ports, the SiEPIC PDK in KLayout automatically adds this component to every disconnected port found in the layout. 

## Waveguide termination

* CML model: **ebeam_terminator_te1550** and **ebeam_terminator_tm1550**
* Description: Unused ports on components should be terminated to avoid reflections (see ebeam_disconnected_te1550). This terminator is a nano-taper that spreads the light into the oxide.  Even if a waveguide crosses near this taper end, the reflection is minimal (this is included in this model, 1 µm away, so the model is a worst-case reflection).