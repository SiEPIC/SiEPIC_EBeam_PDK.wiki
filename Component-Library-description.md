# Component Library description

Some of the components are decribed below, and others have descriptions in subfolders in the [Documentation folder](https://github.com/SiEPIC/SiEPIC_EBeam_PDK/tree/master/Documentation).

List of components:
* [Waveguides](#waveguides)
* [Grating Couplers](#grating-couplers)
* [Y-Branch](#y-branch)
* [Broadband Directional Coupler](#broadband-directional-coupler)
* [Adiabatic Coupler](#adiabatic-coupler)
* [Waveguide Bragg Grating](#waveguide-bragg-grating)
* [Disconnected waveguides](#disconnected-waveguides)
* [Waveguide termination](#waveguide-termination)

* [Grating-assisted contra-directional couplers](#grating-assisted-contra-directional-couplers)
* [Bragg Encoder Filter](#bragg-encoder-filter)

## Waveguides

* CML model: **ebeam_wg_integral_1550**
* Description: strip waveguide for operation around 1550 nm.
* Draw in KLayout using Waveguide Type = ROUND_PATH
* Support for Monte Carlo using wafer map
* Support for TE and TM polarization
* Waveguide width ranging from 0.4 µm to 3.5 µm
* Waveguide Height ranging from 210 to 230 nm
* Model uses interpolation for geometries not in the database

### Strip Waveguides - 500 nm
* CML model: **ebeam_wg_strip_1550**
* Description: Fully-etched strip waveguides.  Typical width of 500 nm.
* Performance: <ul> <li>SiEPIC & UBC researchers typically use 500 nm for TE and TM.</li>
<li>In paper, 400 nm was used.  A variety of write methods were explored which have trade-off of write-time vs. loss.</li></ul>
* Design tools & methodology: Cut-back method for determining loss
* Reference: R. Bojko, et al., JVSTB, 2011, http://dx.doi.org/10.1116/1.3653266

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/e1a50a6.png" alt="1" width ="300"  ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/ae09a23.png" alt="2" width = "300"  ><br>
</figure></td>
  </tr>
</table></div>

### Strip Waveguides – Spiral – 500 nm, TE and TM
* CML model: **ebeam_wg_strip_1550** (same model as a regular waveguide, ignoring bends)
* Layout: **spiral** in **EBeam PCells**
* Description: <ul><li> Fully-etched strip waveguides. Width of 500 nm. </li>
<li>SiEPIC & UBC researchers typically use 500 nm for TE and TM. </li>
<li>SiEPIC runs use 4th Lens, 2-pass field shift writing, with default 6 nm shot pitch, 8 nA beam current.</li>
</ul>
* Performance: <ul><li>TE – 7 dB/cm</li><li>TM – 2.6 dB/cm</li><li>September 2014</li></ul>
<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/e56d8da.png" alt="1" width ="300"  ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/e79bd3e.png" alt="2" width = "300"><br>
</figure></td>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/e7cb1fb.png" alt="1" width ="300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/e81a3bd.png" alt="2" width = "300"  ><br>
</figure></td>
  </tr>
</table></div>

### Waveguide Bump 
* CML model: **ebeam_wg_strip_1550**  (same model as a regular waveguide, ignoring bends)
* Layout: **waveguide_bump** in **EBeam PCells**
* Description: Used to make a slightly longer waveguide within the same amount of space, e.g., 20 µm, plus 50 nm.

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
  <img src="https://i.imgsafe.org/852adf1.jpg" alt="1" width ="300" ><br>
  <figcaption>Fig.1 - SEM of op view of the sub-wavelength grating coupler.</figcaption>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/876f53f.jpg" alt="2" width = "300" ><br>
  <figcaption>Fig.2 - SEM of side view of the sub-wavelength grating coupler.</figcaption>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/88253e7.jpg" alt="3"  width ="300" ><br>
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
    <td>Yun Wang, et al., “Focusing sub-wavelength grating couplers with low back reflections for rapid prototyping of silicon photonic circuits”, Optics Express, 08/2014</td>
    <td><ul><li>Fully-etched fiber-waveguide grating couplers with sub-wavelength gratings.</li>
            <li>TE – 4.1 dB loss, 30.6 nm 1-dB bandwidth, XXº incident angle.</li>
            <li>TM – 3.7 dB loss, 47.5 nm 1-dB bandwidth, XXº incident angle.</li>
            <li>Repeatable results</li></ul></td></tr>
<tr>
    <td>Apodized</td>
    <td>Yun Wang, et al., “Apodized focusing fully etched sub-wavelength grating couplers”. Photonics Journal, 2015</td>
    <td><ul><li>Reduced insertion loss.</li> <li>TE – 3.2 dB loss, 36 nm 1-dB bandwidth, -24 dB back,reflections, -31º incident angle</li><li>TM – 3.3 dB loss, 37 nm 1-dB bandwidth, -21 dB back,reflections, 10º incident angle</li><li>Less repeatable results</li></ul></td>
  </tr>
  <tr>
    <td>Broadband</td>
    <td>Yun Wang, et al., “Design of Broadband Sub-Wavelength Grating Couplers with Low Back Reflection”, Optics Letters,<br>9/2015</td>
    <td><ul><li>Increased bandwidth, but slightly lower coupling efficiency</li><li>TE – X dB loss, X nm 1-dB bandwidth, XXº incident angle</li><li>TM – X dB loss, X nm 1-dB bandwidth, XXº incident angle</li><li>Small Fabry-Perot ripples 0.08 dB due to the low reflections (-23 dB)</li><li>Repeatable results</li></ul></td>
  </tr>
</table></div>



## Y-Branch

The Y-Branch is useful as a 1x2 splitter or a 2x1 combiner.

### Zhang et al
* Component: **ebeam_y_1550**
* Description: 50/50% splitter. Useful for splitting light, Mach-Zehner Interferometers, etc.  The layout parameters for the device were taken from the journal paper below, and implemented in EBeam lithography.
* Performance: Excess loss <0.3 dB.
* Design tools & methodology: FDTD (Lumerical FDTD Solutions)
* Reference: Y Zhang, et al., “A compact and low loss Y-junction for submicron silicon waveguide”, Opt. Express, 21/1, pp. 1310-1316 (2013) http://dx.doi.org/10.1364/OE.21.001310


### Dream Photonics 1x2 splitter
* Component: **ebeam_dream_splitter_1x2_te1550**, Library: **EBeam-Dream**
* Description: a 1x2 splitter or 2x1 combiner. Useful for splitting light, Mach-Zehner Interferometers, etc.  
* Performance: Excess loss <0.1 dB.
* Compact Model: implemented in Lumerical INTERCONNECT, ebeam_dream.cml ([installation instructions](https://github.com/SiEPIC/SiEPIC_EBeam_PDK/blob/master/klayout/EBeam/CML/Dream/Dream_CML_Installation.md))
* Provided as an open-source "black box" component with a simulation compact model. A separate license is required for fabrication. A license for educational use within the [edX Phot1x course](https://www.edx.org/learn/engineering/university-of-british-columbia-silicon-photonics-design-fabrication-and-data-ana) is provided at no cost.
* by: [Dream Photonics Inc.](http://www.dreamphotonics.com), for more information: [pdk@dreamphotonics.com](mailto:pdk@dreamphotonics.com)

## Broadband Directional Coupler

* CML model: **ebeam_bdc_te1550** and **ebeam_bdc_tm1550**
* Description: 50/50% broadband directional 3-dB couplers. Two 3-dB couplers can be used to make an unbalanced Mach-Zehnder Interferometer (MZI), showing a large extinction ratio.  The advantage of this device compared to the Y-Branch is that it has 2x2 ports, thus the MZI has two outputs; compared to the directional coupler, it is less wavelength sensitive.
* Performance: <ul><li>TE polarization operation</li>
<li>Splitting ratio was extracted from the unbalanced MZI spectra.</li><li>Excess loss negligible</li></ul>
* Design tools & methodology: MATLAB, 3D-FDTD (Lumerical FDTD Solutions) and eigenmode expansion propagator (MODE Solutions)
* Reference: Zeqin Lu, Han Yun, Yun Wang, Zhitian Chen, Fan Zhang, Nicolas A. F. Jaeger, Lukas Chrostowski, "Broadband silicon photonic directional coupler using asymmetric-waveguide based phase control", Opt. Express, vol. 23, issue 3: OSA, pp. 3795--3808, 02/2015, http://www.opticsexpress.org/abstract.cfm?URI=oe-23-3-3795
* more details: https://github.com/lukasc-ubc/SiEPIC_EBeam_PDK/tree/master/Documentation/Broadband_DC

## Adiabatic Coupler
* CML model: **ebeam_adiabatic_te1550** and **ebeam_adiabatic_tm1550**
* Description: 50/50% 2×2 broadband adiabatic 3-dB couplers/splitters. Two 3-dB couplers can be used to make an unbalanced Mach-Zehnder Interferometer (MZI), showing a large extinction ratio.  The advantage of this device compared to the Y-Branch is that it has 2x2 ports, thus the MZI has two outputs; compared to the directional coupler, it is less wavelength sensitive.
* Performance: <ul><li>TE or TM polarization operation</li>
<li>They seem to work better for rib waveguides.  For strip waveguides, the gap was reduced to increase the interaction.</li><li>Splitting ratio was extracted from the unbalanced MZI spectra.</li><li>Excess loss negligible</li></ul>
* Design tools & methodology: 3D-FDTD (Lumerical FDTD Solutions) and eigenmode expansion propagator (MODE Solutions)
* Reference: Han Yun, et al., "2×2 Adiabatic 3-dB Coupler on Silicon-on-Insulator Rib Waveguides", Proc. SPIE, Photonics North 2013, vol. 8915, pp. 89150V, 06/2013 http://dx.doi.org/10.1117/12.2037968

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/2a400a8.png" alt="1" width ="300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/2f5fdad.png" alt="2" width = "300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/338b3b6.png" alt="2" width = "300"  ><br>
</figure></td>
  </tr>
</table></div>


## Waveguide Bragg Grating
* CML model: **ebeam_bragg_te1550**
* Description: Uniform waveguide Bragg gratings, 1st order, TE polarization.  This design provides a simple method of varying the grating strength (kappa) by changing the corrugation width (0 to 150 nm) and/or grating misalignment. The gratings can be either rectangular or sinusoidal (sinusoidal have more predictable performance).
* Grating misalignment: <ul><li>Kappa ranging from ~0 to 140,000 m-1, for a fixed ∆W = 50 nm, with misalignment technique</li><li> Measured with oxide cladding.</li></ul>
* Design tools & methodology: <ul><li>Hand-drawn layout (kLayout)</li><li> Post-fabrication modeling using Eigenmode (Lumerical MODE Solutions) 3D-FDTD (Lumerical FDTD Solutions)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 1
* Number of variations fabricated: 10
* Reference: Xu Wang, et al., "Precise control of the coupling coefficient through destructive interference in silicon waveguide Bragg gratings", Optics Letters, vol. 39, issue 19, pp. 5519-5522, 10/2014
http://dx.doi.org/10.1364/OL.39.005519
* Measurement data from 2017/11 fabrication run by Applied Nanotools: https://github.com/lukasc-ubc/edX-Phot1x/tree/master/2017_Bragg_grating

![Bragg kappa](https://user-images.githubusercontent.com/15843200/34660633-aec40818-f3f8-11e7-9211-cb6e80f0dde4.png)

![Bragg wavelength](https://user-images.githubusercontent.com/15843200/34660636-b0bdd054-f3f8-11e7-90a1-e99b010a1ad1.png)

## Disconnected waveguides

* CML model: **ebeam_disconnected_te1550** and **ebeam_disconnected_tm1550**
* Description: This component models what happens for a blunt waveguide ending (500 x 220 nm). Such a disconnect is identified as an error during layout verification, however, this effect is included in the Library for completeness to understand what happens when a port is left disconnected.  This was modelled by 3D-FDTD, and data saved as S11 parameters. The device has one port. 

This model is automatically used to simulate what happens when a component's pins are not terminated (see ebeam_terminator_te1550) or otherwise connected.
INTERCONNECT assumes that there is no reflection from disconnected ports; the assumption is that there is a perfect matching between the component and whatever is outside (perfectly absorbing).  This isn't physically correct. In order to account for the reflections from disconnected ports, the SiEPIC PDK in KLayout automatically adds this component to every disconnected port found in the layout. 


## Waveguide termination

* CML model: **ebeam_terminator_te1550** and **ebeam_terminator_tm1550**
* Description: Unused ports on components should be terminated to avoid reflections (see ebeam_disconnected_te1550). This terminator is a nano-taper that spreads the light into the oxide.  Even if a waveguide crosses near this taper end, the reflection is minimal (this is included in this model, 1 µm away, so the model is a worst-case reflection).

# Other components, without an INTERCONNECT Compact model, and not embedded in the KLayout SiEPIC-EBeam-PDK.

These components can be found in the following folder: [Dropbox](https://www.dropbox.com/sh/1z4h72a4ngotvx6/AACsg9EHvPbl5Nyto63MPEmda?dl=0)


## Grating-assisted contra-directional couplers

* Description: Uniform and apodized add-drop filters without an FSR, using Bragg-grating assisted contra-directional couplers. (De-)Multiplexers can be implemented by cascading multiple of such devices.
* Performance: <ul><li>Bandwidth ranging from sub-nanometer to 10+ nm depending on the coupler gap and grating design </li><li>Sidelobe suppression: 10 to 20 dB using Gaussian apodization</li><li>4-channel CWDM (de-)multiplexer: flat-top responses, 1-dB bandwidth of 8 to 12 nm, crosstalk of -20 dB (Ref: CLEO 2013)</li></ul>
* Design tools & methodology: <ul><li>Eigenmode (Lumerical MODE Solutions)</li><li>Scripted mask layout (Mentor Graphics Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 3
* Number of variations fabricated: 4
* References: <ul><li> W. Shi, el al., "Silicon CWDM Demultiplexers Using Contra-Directional Couplers," in CLEO: 2013, Optical Society of America, paper CTu3F.5. http://dx.doi.org/10.1364/CLEO_SI.2013.CTu3F.5</li>
<li>W. Shi, et al., "Ultra-compact, flat-top demultiplexer using anti-reflection contra-directional couplers for CWDM networks on silicon," Opt. Express  21, 6733-6738 (2013).http://dx.doi.org/10.1364/OE.21.006733</li>
<li>W. Shi, et al., “Silicon photonic grating-assisted, contra-directional couplers” Optics Express, Vol 21, No 6, p. 6733, 2013, http://dx.doi.org/10.1364/OE.21.003633</li></ul>
<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/89dde8b.png" alt="1" width ="600"  ><br>
</figure></td>
  </tr>
</table></div>

## Bragg Encoder Filter
* Description: bragg grating that produces selective wavelength filtering.
* Status: Beta; still under development, test devices have not been measured, use with discretion
* Reference paper: M. J. Strain et al, "Multi-wavelength filters in silicon using superposition sidewall Bragg grating devices," Optics Letters, vol. 39, (2), pp. 413, 2014.
* PCell Variable description: <ul><li> Number of bits (N): number of bits inside 'identity' </li><li> Identity (binary size N): '1' is filtered wavelength, '0' is unfiltered </li><li> start period: the defined period of the left most bit </li><li> stop period: the defined period of the right most bit </li><li> corrugations widths: the corrugation widths of each individual 'identity', separated by comma </li><li> length (microns): length of the bragg device. Define 'length' instead of 'number of period', but 'number period' can be estimated as length/(stop period)</li><li> sum format (1, 2, or 3): </li><ul><li> format 1: corrugation on both sides of the of waveguide </li><li> format 2: corrugation with first half of identity on one side of the waveguide and the other half on the other side of waveguide </li><li> format 3: currugation with even number identity on one side of the waveguide and the other half on the other side of waveguide </li></ul></ul>
* Example:
*


## Ring Resonator
* Description: Ring resonator. Useful for filters, sensors, etc.  Also useful to extract fabrication non-uniformity
* Performance: <ul><li>Found that for EBeam process with existing wafer stock, the wavelength variation for resonators across the chip was +/- 3 nm.  Grating coupler insertion loss varied by +/- 1.5 dB.</li><li>Un-optimized ring: Line-width = 40 pm; Extinction Ratio = 6 dB</li></ul>
* Design tools & methodology:<ul><li>Eigenmode (Lumerical MODE Solutions)</li><li>Scripted mask layout (Mentor Graphics Pyxis)</li></ul>
* Reference: L. Chrostowski, et al., "Impact of Fabrication Non-Uniformity on Chip-Scale Silicon Photonic Integrated Circuits", Optical Fiber Conference, 2014 http://dx.doi.org/10.1364/OFC.2014.Th2A.37

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/2b62a0b.png" alt="1" width ="300"  ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/260760d.png" alt="2" width = "300"  ><br>
</figure></td>
  </tr>
</table></div>

## Ring Resonator – Adiabatic 
* Description: Ring resonator with reduced sensitive to fabrication variations.
* Performance: 2.5X reduction in width sensitivity of resonance wavelength shift.
* Design tools & methodology: Eigenmode (Lumerical MODE Solutions)
* Reference: Jared C. Mikkelsen, et al., “Improving the dimensional tolerance of microrings with adiabatically widened bends” http://dx.doi.org/10.1364/CLEO_SI.2013.CM1F.5
<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/c232a3e.png" alt="1" width ="300"  ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/c265534.png" alt="2" width = "300" ><br>
</figure></td>
  </tr>
</table></div>

## Mode Division Multiplexing 
### Multimode ring resonator filters
* Description: We designed and fabricated a two-mode SOI ring resonator for MDM systems. By optimizing the device parameters, we have ensured that each mode is treated equally within the ring. Using adiabatic Bezier curves in the ring bends, our ring demonstrated a signal-to-crosstalk ratio above 18 dB for both modes at the through and drop ports. We conclude that the ring resonator has the potential for filtering and switching for MDM systems on SOI.

* Performance:<br><figure>
  <img src="https://i.imgsafe.org/73862c6.png" alt="2" width = "400"  ><br>
</figure>
* Design tools & methodology:<ul><li>3D FDTD (Lumerical Solutions) </li>
<li> 3D EME (FIMMWAVE) </li> <li> Scripted mask layout (Mentor Graphics Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 1
* Number of variations fabricated: 60
* Reference: Bryce A. Dorin and Winnie N. Ye, "Two-mode division multiplexing in a silicon-on-insulator ring resonator," Opt. Express 22, 4547-4558 (2014) 
http://dx.doi.org/10.1364/OE.22.004547

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/7236e71.png" alt="1" width ="300"  ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/720289b.png" alt="2" width = "300" ><br>
</figure></td>
    <td><figure>
  <img src="https://i.imgsafe.org/7275e6a.png" alt="2" width = "300"  ><br>
</figure></td>
  </tr>
</table></div>


### Photonic crystal slot-microcavity

* Description: We report the fabrication and characterization of a silicon-based photonic integrated circuit consisting of a photonic crystal slot-cavity, waveguides, and grating couplers, designed as a robust, easy-to-use device for enhancing light-matter interactions at a precise location inside a fluidic medium, while minimizing fabrication complexity. Measured Q values in excess of 7500 for circuits immersed in hexane and operating near 1.5 μm are obtained, in good agreement with simulations. The detection limit for changes in solvent refractive index unit (RIU) for these structures, which have not been optimized, is 2.3×10−5 RIU.

* Design tools & methodology: <ul><li>3D-FDTD (Lumerical FDTD Solutions)</li>
<li>Scripted mask layout (Mentor Graphics Pyxis)</li></ul>

* Reference: S. H. Mirsadeghi, et al., “Photonic crystal slot-microcavity circuit implemented in silicon-on-insulator: High Q operation in solvent without undercutting”, APL 102, 131115 (2013)
http://dx.doi.org/10.1063/1.4799963

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/12a0df0.png" alt="1" width ="500"><br>
</figure></td>
  </tr>
</table></div>

### SWG (sub-wavelength gratings) – Bends
* Description: Waveguide core is based on fully etched silicon blocks, repeated periodically, no upper cladding. Possibility of tailoring waveguide refractive index and optical properties by changing sub-wavelength gratings’ parameters.
* Performance: Bend loss (for 90º bend, TE polarization) is in the range 0.8-1.6 dB
* Design tools & methodology:<ul><li>MODE (Lumerical) + equivalent refractive index method</li>
<li>3D-FDTD (Lumerical FDTD Solutions)</li><li>Scripted mask layout (Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 2-3
* Number of variations fabricated: ~50
* Reference:  Valentina Donzella et al. “Sub-wavelength grating components for integrated optics applications on SOI chips,” Optics Express, 22(17), 21037-21050 (2014) http://dx.doi.org/10.1364/OE.22.021037


<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/c0af441.png" alt="1" width ="300" ><br>
</figure></td>
    <td> <figure>
  <img src="https://i.imgsafe.org/bd54035.png" alt="1" width ="300" ><br>
</figure></td>
  </tr>
</table></div>

### SWG (sub-wavelength gratings) – Directional Coupler
* Description: Waveguide core is based on fully etched silicon blocks, repeated periodically, no upper cladding. 
The SWG-based directional coupler has lower sensitivity to changes of central wavelength and to fabrication errors; furthermore, it introduces improvements in terms of wavelength flatness.

* Performance: Flat wavelength response on a wavelength span of more than 40 nm (TE and TM modes).
* Design tools & methodology:<ul><li>MODE (Lumerical) + equivalent refractive index method</li>
<li>3D-FDTD (Lumerical FDTD Solutions)</li><li>Scripted mask layout (Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~100
* Reference: V. Donzella et al. “Compact and broad band directional coupler for sub-wavelength grating SOI components”, IEEE Photonics Conference (IPC), 2014, ThF1.3,


<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/4bf12ee.png" alt="1" width ="300"  ><br>
</figure></td>
    <td> <figure>
  <img src="https://i.imgsafe.org/48c891a.png" alt="1" width ="300" ><br>
</figure></td>
  </tr>
</table></div>

### SWG-to-strip waveguide taper
* Description: Converter to/from SWG-based waveguides and strip waveguides (TE and TM polarized light). Measurements have been performed with no upper cladding. 
* Performance: <ul><li>Taper Loss in the range 0.4-0.8 dB</li><li>Taper length is 30 um</li></ul>
* Design tools & methodology: <ul><li>MODE (Lumerical) + equivalent refractive index method</li>
<li>3D-FDTD (Lumerical FDTD Solutions)</li>
<li>Scripted mask layout (Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~20
* Reference: Valentina Donzella et al. “Sub-wavelength grating components for integrated optics applications on SOI chips,” Optics Express, 22(17), 21037-21050 (2014) http://dx.doi.org/10.1364/OE.22.021037

<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/2747166.png" alt="1" width ="300"  ><br>
</figure></td>
  </tr>
</table></div>

### SWG (sub-wavelength gratings) – Ring Resonator 
* Description: SWG-based point coupled ring resonator.
* Performance: Q factor in the range of 1,000 to 6,000
* Design tools & methodology:<ul><li>MODE (Lumerical) + equivalent refractive index method</li>
<li>3D-FDTD (Lumerical FDTD Solutions)</li><li>Scripted mask layout (Pyxis)</li></ul>
* Number of fabrication iterations (separate runs) to get to published results: 2
* Number of variations fabricated: ~100
* Reference: Valentina Donzella et al., “Design and fabrication of SOI micro-ring resonators based on sub-wavelength grating waveguides”, 


<div class="tg-wrap"><table>
  <tr>
    <th colspan="3"></th>
  </tr>
  <tr>
    <td> <figure>
  <img src="https://i.imgsafe.org/dab7bb8.png" alt="1" width ="300"  ><br>
</figure></td>
  </tr>
</table></div>
