# QC MR fBIRN Module

## Summary
This module analyses MR images water sphere phantom. Apart from the fBIRN analysis, the module also analyses uniformity of B0 and B1, SNR, and the uniformity of the receive field. The results of the QC are strongly dependent on the acquisition protocol used.

## Status
Validating. Uniformity of receive field is not yest activated.

## Dependencies
### Packages (apt/yum)

None

### Packages (pip)

* numpy
* pydicom
* scipy
* scikit-image
* matplotlib

## Acquisition protocol
<FIXME!>
* Use an examcard for reproducibility.
* Fast gradient echo sequence 3DFFE
* Noise only sequence (no gradients, no RF) noGRRF
* 32 channel sense head coil
* 10cm diameter sphere on a holder to position centrally 

## Selector

### input data
The analysis module expects a dicom_series.

### config
Several config.json files for analysis at dicom_series level are provided. All configs are for Philips machines. For each analysis, a separate selector should be used.

The config describes 6 different actions for the module:

* **acqdatetime** Extracts the correct data/time for the analysed dicom file. Does not take any parameters.
* **header_series** Extracts several tags from the analysed dicom file, that can be used to validate if the correct acquisition protocol has been used. Needs no parameters.
* **B0_series** Analysis of B0 uniformity. The parameter "circleradiusfactor" can be used if the automatically found ROI circle is too large.
* **B1_series** Analysis of B1 uniformity. The parameter "circleradiusfactor" can be used if the automatically found ROI circle is too large.
* **qc_series** fBIRN analysis. No parameters.
* **snr_series** Analysis of SNR using the noise only sequence. The parameter "circleradiusfactor" can be used if the automatically found ROI circle is too large.

### meta
This module is still in validation. No action limits are defined yet.

### rules
Modality, SeriesDescription, RemoteAET

## Analysis
### B0 map
Analyses uniformity of static magnetic field B0, using a Fast Gradient Echo sequence (3DFFE).

### B1 map
Analyses uniformity of excitation magnetic field B1, using a Gradient Echo sequence. Generally 3 different B1 maps are acquired: using only the left, only the right and both transmit coils.

### pure SNR
Determines the SNR using a noise only sequence, i.e. no gradients, no RF (noGRRF). A slice with excitation is used for the Signal, a slice with noise only for the Noise.

### fBIRN
Analysis subtle changes over time in a long fMRI sequence.

## Results
<FIXME!>
