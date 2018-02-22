# Pipeline JAS
## A mrVista-based fMRI analysis pipeline allowing pRF retinotopy
_Authors: Adrien Chopin, Justin Theiss, Sara Popham, Kelly Byrne and Michael Silver_

***

## Overview
The pipeline automates all the steps necessary to extract retinotopic areas from a pRF model, from the conversion of DICOM anatomical files to the drawing of the ROI on flattened cortical patches.
The central function is called pipeline_JAS and it runs a set of modules on demand, most of them optional.
The modules are:
1. anatomical nifti conversion (using dcm2niix from MRIcron)
2. anatomical segmentation (using Freesurfer)
3. anatomical correction of gray mesh irregularities (manual step using itkGray)
4. anatomical nifti header repair
5. retinotopy epi/inplane: nifti conversion and removal of ''pRF dummy'' frames (using dcm2niix from MRIcron)
6. retinotopy epi/inplane (gems = inplane): motion correction (using FSL)
7. retinotopy epi: MC parameter check and artefact removal (using FSL)
8. retinotopy epi/inplane: nifti header repair
9. mrVista session: initialization of session (using mrVista)
10. mrVista session: alignment of inplane and volume (using FSL/mrVista)
11. mrVista session: segmentation installation (using mrVista)
12. mrVista session: mesh creation (using mrVista)
13. mrVista session: pRF model (using mrVista)
14. mrVista session: mesh visualization of pRF values (using mrVista) 



