# What's New: CIF powder dictionary version 2.5.0 (Draft, Work in Progress)

This release of the CIF powder dictionary fully utilises new CIF standards in order to spread data over multiple data blocks. New
categories and data names allow much more detail to be provided about calibration of intensity, wavelength, and position, as well
as describing Quantitative Phase Analysis (QPA) and experimental geometry specifications.

## QPA

## Calibration

As a result of the more fine-grained approach to calibrations described below, the original `PD_CALIB`, `PD_CALIB_OFFSET`, and
`PD_CALIB_STD` categories have been deprecated.

### Intensity

### Wavelength

### Position

## Preferred Orientation

## Integration with imgCIF for 2D raw data

The (imgCIF dictionary)[link TK] describes how blobs of binary data are interpreted as data from 2D (or more) detectors
oriented in a specified experimental geometry. Data names have been added to the powder dictionary linking to
imgCIF scans (`_diffrn_scan.id`) and detector specifications (`_diffrn_detector.id`), allowing raw 2D powder
diffraction data to be explicitly referenced in experimental data sets reporting powder diffraction results.

As part of this work, a distinction has been drawn between "channels" and "detectors". A channel, as used when
tabulating data with `_pd_meas.channel`, refers to a separate intensity-measuring device whose identifier (typically a
number) can be converted to a physical quantity (such as angle or wavelength) following measurement. A detector,
identified with `_pd_instr_detector.id`, should be used for all other intensity-measuring devices, including those
defined by core CIF in `DIFFRN_DETECTOR`.

## New multi-block approach

In the new multi-block paradigm, data blocks belonging together are given identical values of `_audit_dataset.id`. Relationships between
items in those blocks are described by assigning identifiers for each instance of an item, and then using those identifiers where
necessary to create the relationship.

As an example, the following fragment states that diffractogram `PEAKYPLOT` was collected on instrument
`Cu_workhorse`, which used a radiation source
labelled `Cu_tube`. The list of wavelengths from `Cu_tube` is given in the `diffrn_radiation_wavelength` loop. The `_diffrn_radiation_wavelength.radiation_id` key data name, defined in the dictionary but not usually required to be
explicitly stated as it can be deduced, ensures that the list of wavelengths is associated with `Cu_tube` in a machine-readable
manner.

```
         _pd_diffractogram.id        PEAKYPLOT
         _pd_diffractogram.instr_id  Cu_workhorse

         _pd_instr.id            Cu_workhorse
         _pd_instr.radiation_id  Cu_tube

         _diffrn_radiation.id  Cu_tube

         loop_
         _diffrn_radiation_wavelength.id
         _diffrn_radiation_wavelength.value
         _diffrn_radiation_wavelength.wt
         1   1.534753   0.0159
         2   1.540596   0.5691
         3   1.541058   0.0762
         4   1.544410   0.2517
         5   1.544721   0.0871
```

The latest version creates many such identifiers and data names pointing to those identifiers, covering phases, diffractograms, peaks,
calibrations, instruments, detectors, specimens, materials, and specimen preparation. Identifiers only need to be explicitly provided
where more than one of the item identified is present in the dataset.

## Deprecations

In keeping with the move to the new multi-block approach, `PD_BLOCK` and `PD_BLOCK_DIFFRACTOGRAM` have been deprecated. `_audit_dataset.id`, `_audit.block_id` from the core dictionary and the new `_pd_diffractogram.id` from the powder dictionary may be used instead to achieve the same goals.

The `PD_MEAS_INFO_AUTHOR` and `PD_PROC_INFO_AUTHOR` categories have been deprecated, as the core dictionary now offers the same functionality via `AUDIT_AUTHOR` and `AUDIT_AUTHOR_ROLE`.

## Other

Clarifications; geometry; 