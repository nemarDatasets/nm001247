[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001247-blue)](https://doi.org/10.82901/nemar.nm001247)

# Separating Slow and Fast Sleep Spindles

## What this dataset is

BIDS (raw) EEG dataset: Separating Slow and Fast Sleep Spindles. This deposit contains 3 participant(s); 6 EEG recording(s); task(s): n2csd, n3csd. Source record: https://figshare.com/articles/dataset/Separating_Slow_and_Fast_Sleep_Spindles/4905677.
This Matlab code demonstrates how to implement slow and fast sigma peak detection based on generalized eigendecomposition, as described in the following paper: R Cox, AC Schapiro, DS Manoach, R Stickgold, Front. Hum. Neurosci. 11 (2017), doi:10.3389/fnhum.2017.00433. exampleSigmaPeakGED.m is the main script *.set files hold multichannel EEG sleep records in EEGlab format of three subjects (N2 and N3 separate) vline.m is a helper file for drawing vertical lines

This BIDS dataset contains 6 recordings (6 EEGLAB) from 3 subject labels, 5.5 h of data in total (measured from the file headers).


## Citation and contact

Roy Cox. "Separating Slow and Fast Sleep Spindles". https://figshare.com/articles/dataset/Separating_Slow_and_Fast_Sleep_Spindles/4905677. This deposit is a BIDS conversion of that release (EEGLAB signals rewritten as float32 BrainVision, see below).

## Source
Upstream record: Separating Slow and Fast Sleep Spindles, https://doi.org/10.6084/m9.figshare.4905677.v1 (version 1, CC-BY-4.0), retrieved 2026-12-06.
Associated publication: https://doi.org/10.1016/j.sleep.2017.11.212
Participant count: the upstream record's description states no participant count (its other files or its paper may); the 3 subject labels come from the upstream file and folder names, and no mapping of labels to participants was added or inferred.

## What was converted
- Every EEG/physiological recording in EEGLAB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.

- The source recordings were EEGLAB `.set` files (6 converted). NEMAR does not distribute MATLAB containers, so each was rewritten as BrainVision (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and pybv. Sample values agree with the source to float32 precision (largest relative difference 6.0e-08) and the 0 event markers inside the recorded samples were preserved.

## What was left out
Files of the upstream record that are not recordings are not part of this deposit: 6 .set file(s); 2 .m file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars with signal values preserved (EEGLAB sources to float32 precision). Sidecar sampling frequency: 400.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Cox et al., Front. Hum. Neurosci. 2017, doi:10.3389/fnhum.2017.00433): Approved by the Partners Human Research Committee; written informed consent obtained from all subjects; sharing of de-identified data exempted and covered by consent.

## At a glance

- 3 participant(s); 6 EEG recording(s); task(s): n2csd, n3csd; device (sidecar): Brain Products; sampling 400.0 Hz (signal values preserved, EEGLAB sources to float32 precision; details in Conversion above).

## Licence basis

The Figshare API record states no licence; the licence of this deposit (CC-BY-4.0) is taken from the DataCite rights of the record's DOI 10.6084/m9.figshare.4905677.v1.

## Ethics

From Cox et al. (2017, Frontiers in Human Neuroscience, doi:10.3389/fnhum.2017.00433): The study protocol was approved by the Partners Human Research Committee. All subjects gave written informed consent in accordance with the Declaration of Helsinki and were compensated monetarily for their participation. Sharing of de-identified data was exempted from ethical approval and was covered by the informed consent procedure.
