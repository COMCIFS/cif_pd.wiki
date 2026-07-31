# What's New: CIF Powder dictionary version 2.5.0 (Draft)

This release of the CIF powder dictionary fully utilises new CIF standards in order to spread data over multiple data blocks. New
categories and data names allow much more detail to be provided about calibration of intensity, wavelength, and position, as well
as Quantitative Phase Analysis (QPA) and experimental geometry specifications.

## QPA

## Calibration

### Intensity

### Wavelength

### Position

## Preferred Orientation

## Integration with imgCIF for 2D raw data

The (imgCIF dictionary)[link TK] describes how blobs of binary data are interpreted as data from 2D (or more) detectors
oriented in a specified experimental geometry. Data names have been added to the powder dictionary linking to
imgCIF scans (`_diffrn_scan.id`) and detector specifications (`_diffrn_detector.id`), allowing raw 2D powder
diffraction data to be explicitly referenced in experimental data sets reporting powder diffraction results.

## Deprecations

In keeping with the move to modern multi-block approach, `PD_BLOCK...` have been deprecated. `_pd_refln.wavelength_id`.

## Other

Clarifications; geometry; 