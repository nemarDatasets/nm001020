[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001020-blue)](https://doi.org/10.82901/nemar.nm001020)

# cerebral oxygenation and cerebral hemoglobin concentration in children with cerebral malaria, uncomplicated malaria, and healthy children

NEMAR BIDS-NIRS copy of a public data release (Harvard Dataverse doi:10.7910/DVN/JQDBIM), converted to SNIRF. Please cite the original release and paper.

## Dataset type: derivative

- The release holds device-computed total tissue hemoglobin concentration and hemoglobin oxygen saturation from a frequency-domain tissue oximeter, cut to one segment per child by the depositors; it does not hold light intensities.
- The release's folder is named raw_signal_segments; dataset_description.json says DatasetType "derivative" because the values are computed concentrations and selected segments.

## Processing applied before release (as described by the source)

- Quoted from the paper (doi:10.1126/scitranslmed.adh4293, Methods): "Measurements were obtained using a NIRS ISS Oxiplex system (ISS, Champaign, Illinois) with one probe placed on the forehead and one probe placed over the gastrocnemius-soleus muscles of the lower leg. Each probe used a single detector and eight light emitters spaced 2.0, 2.5, 3.0, and 3.5 cm from the detector at wavelengths of 690 nm and 830 nm. This instrument used frequency-domain multi-distance spectroscopy to continuously measure light scattering and light absorption at both wavelengths to determine the concentrations of oxyhemoglobin and deoxyhemoglobin in tissue using the modified Beer-Lambert law. Data were acquired at a rate of 50 Hz for 30 minutes. Tissue hemoglobin concentration (Hb tot, uM) was calculated as the sum of oxyhemoglobin and deoxyhemoglobin concentrations; tissue hemoglobin oxygen saturation (Hb oxy, %) was calculated as the oxyhemoglobin concentration divided by total hemoglobin concentration and multiplied by 100%."
- "NIRS signals were processed by finding the longest segment of at least 200 seconds with variance less than 10000."

## Contents of this copy

- 97 recordings from 97 children, one forehead (brain) segment each, 50 Hz in all but two files (25 Hz and 0.5 Hz as given by the Time column of those files), lengths from about 3 to 99 minutes.
- Subject labels are the release's own participant codes (for example TM0001CM01). The BIDS task label is the release's Status value: `cm` cerebral malaria (42), `um` uncomplicated malaria (27), `hv` healthy (28); it is a clinical group, not a task. participants.tsv repeats it as clinical_status.
- Signal: Hb_tot (total tissue hemoglobin). Where the release has a matching Hb_oxy file, it is stored as an auxiliary series named O2_sat (the paper defines Hb oxy as tissue hemoglobin oxygen saturation in %).
- Not included: the muscle (leg) probe segments, clinical tables, figures and analysis code of the Dataverse record.

## Channels, optodes and units

- One channel per recording, written as S1_D1 with type MISC (BIDS has no type for total hemoglobin). S1 and D1 are placeholders: the paper describes a probe with one detector and eight emitters, and the release gives one computed value per sample.
- optodes.tsv coordinates are n/a (probe on the forehead per the paper).
- Units: the release files do not state a unit; uM is taken from the paper ("Hb tot, uM").

## Source and licence

- Repository: Harvard Dataverse, https://doi.org/10.7910/DVN/JQDBIM, depositor Hans Ackerman (NIH)
- Licence stated by Dataverse: CC0 1.0
- Associated paper: Smith RL, et al. (2023) Increased brain microvascular hemoglobin concentrations in children with cerebral malaria. Sci Transl Med 15:eadh4293. doi:10.1126/scitranslmed.adh4293. Its data statement: "Text files of each NIRS recording, and MatLab and R code for data processing, visualization, and statistical analysis have been deposited in Harvard Dataverse https://doi.org/10.7910/DVN/JQDBIM."

## Ethics

- "Study participants were enrolled on clinical protocol DMID 07-0055 entitled 'Clinicopathological, magnetic resonance and electrophysiological correlates of cerebral malaria' approved by the Ethics Committee of Malawi College of Medicine and the Biomedical and Health Institutional Review Board of Michigan State University." (paper, Methods)
- "Written informed consent was conducted by trained Malawian clinical research nurses using the first language of the participant and their family. The principles of the Declaration of Helsinki were upheld throughout this study and the clinical research activities were conducted in accordance with local regulations as well as US federal regulations." (paper, Methods)

## Conversion notes

- Text tables were written to SNIRF as a processed HbT series (dataType 99999) with the saturation series as aux; values are unchanged.
- No wavelengths are stored in the SNIRF files because the release holds concentrations, not intensities; readers that require wavelengths (for example mne.io.read_raw_snirf) will not open them, h5py or a SNIRF library will.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- `mne.io.read_raw_snirf` (MNE-Python 1.13.2) still does not open these files because of their content (a data type or chromophore set the released reader does not accept; see mne-tools/mne-python pull requests 14562 and 14608). h5py or a SNIRF library reads them; they pass the pysnirf2 validator.
