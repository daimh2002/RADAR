# Access to Clinical and Head-Motion Information

The resources below provide access to clinical assessments or head-motion
information for the public datasets used in this study. Match participant
identifiers and, where applicable, imaging runs and clinical visits before
linking records. Availability may differ across participants, sites, and
releases. Follow each provider's data-use and access requirements.

## HCP S1200

- **Head-motion parameters:** Register for [ConnectomeDB](https://db.humanconnectome.org/data/projects/HCP_1200),
  accept the HCP data-use terms, and select the 3T preprocessed resting-state
  fMRI packages for the required participants. See the
  [official download instructions](https://wiki.humanconnectome.org/docs/How%20to%20Access%20Data%20on%20ConnectomeDB.html)
  and [S1200 reference manual](https://www.humanconnectome.org/storage/app/media/documentation/s1200/HCP_S1200_Release_Reference_Manual.pdf).
  After extraction, each available run has its own directory:

  `<subject_id>/MNINonLinear/Results/<run>/`

  Run names are `rfMRI_REST1_LR`, `rfMRI_REST1_RL`,
  `rfMRI_REST2_LR`, and `rfMRI_REST2_RL`.
  `Movement_Regressors.txt` contains six rigid-body motion
  parameters followed by their six temporal derivatives.
  `Movement_Regressors_dt.txt` contains the corresponding
  demeaned and detrended regressors. The run directories also include
  `Movement_RelativeRMS.txt` and
  `Movement_RelativeRMS_mean.txt`; relative RMS and framewise
  displacement are different measures.

## COBRE

- **Clinical assessments and medication:** The original COBRE investigators
  describe access through the [COINS Data Exchange](https://coins.trendscenter.org/dx).
  After registration, select **Browse Available Data**, choose the COBRE
  study, and request the relevant **Assessments** and **Study Documents**.
  The [dataset description and access instructions](https://pmc.ncbi.nlm.nih.gov/articles/PMC5671541/)
  describe PANSS symptom assessments, SCID evaluations, medication information,
  and the COBRE data dictionary. Access is subject to the provider's approval.
- **Head motion:** The [COBRE NIAK preprocessed release](https://figshare.com/articles/dataset/COBRE_preprocessed_with_NIAK_0_17_-_lightweight_release/4197885)
  is a separately processed derivative of the INDI COBRE dataset. Download
  `fmri_<participant_id>.tsv.gz` for time-series confounds, including
  motion parameters and frame displacement, and `keys_confounds.json`
  for field definitions. The
  [phenotypic data table](https://ndownloader.figshare.com/files/6849063)
  includes the motion-related fields `Frames OK` and
  `FD scrubbed`. The
  [release documentation](https://github.com/SIMEXP/cobre_preprocessed)
  describes these files and the preprocessing.

## UCLA Consortium for Neuropsychiatric Phenomics (OpenNeuro ds000030)

- **Clinical assessments:** Download participant-level assessment tables and
  their JSON dictionaries from the
  [official phenotype directory](https://github.com/OpenNeuroDatasets/ds000030/tree/master/phenotype).
  Relevant files include `bprs.tsv`, `sans.tsv`, and
  `saps.tsv` for psychiatric symptoms, `ymrs.tsv` for
  mania ratings, `scid.tsv` for psychiatric diagnostic assessments,
  and `medication.tsv` for reported medication use, names, dosages,
  and durations. Join tables using `participant_id`.
- **Head motion:** The
  [OpenfMRI release page](https://legacy.openfmri.org/dataset/ds000030/)
  lists the fMRIPrep derivative downloads by participant range. Within the
  fMRIPrep output, the resting-state file
  `sub-<participant_id>_task-rest_bold_confounds.tsv`
  includes `FramewiseDisplacement` and the six motion parameters
  `X`, `Y`, `Z`, `RotX`,
  `RotY`, and `RotZ`. An
  [example confounds file](https://s3.amazonaws.com/openneuro/ds000030/ds000030_R1.0.5/uncompressed/derivatives/fmriprep/sub-10159/func/sub-10159_task-rest_bold_confounds.tsv)
  is available from the dataset release.

## ADHD-200

- **Clinical assessments, medication, and comorbidity:** The Neuro Bureau's
  [consolidated phenotypic table](https://www.nitrc.org/frs/download.php/9024/adhd200_preprocessed_phenotypics.tsv)
  includes `Secondary Dx`, `ADHD Measure`,
  `ADHD Index`, `Inattentive`,
  `Hyper/Impulsive`, and `Med Status`.
  The [ADHD-200 phenotypic key](https://fcon_1000.projects.nitrc.org/indi/adhd200/general/ADHD-200_PhenotypicKey.pdf)
  describes the assessment and medication-status codes.
- **Head motion:** In the
  [Neuro Bureau file list](https://www.nitrc.org/frs/?group_id=383),
  open **ADHD200 Preproc Athena** and select the relevant site's
  `*_motion.csv` file, including KKI, NeuroIMAGE, NYU, OHSU,
  or Peking 1-3. The Athena preprocessed release also provides
  subject-level six-parameter motion traces in its preprocessing outputs,
  as described in the [release methods](https://doi.org/10.1101/037044).
  Some NITRC downloads require registration and login.

## ABIDE I

- **Clinical assessments, medication, and comorbidity:** The
  [ABIDE I download page](https://fcon_1000.projects.nitrc.org/indi/abide/abide_I.html)
  links the composite phenotypic file and its data legend. The
  [ABIDE I preprocessed phenotypic table](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv)
  includes ADOS and ADI-R scores, `COMORBIDITY`,
  `CURRENT_MED_STATUS`, `MEDICATION_NAME`, and
  `OFF_STIMULANTS_AT_SCAN`.
- **Head motion:** In the same preprocessed phenotypic table, see
  `func_mean_fd`, `func_num_fd`, and
  `func_perc_fd`.

## ABIDE II

- **Clinical assessments, medication, and comorbidity:** The
  [ABIDE II download page](https://fcon_1000.projects.nitrc.org/indi/abide/abide_II.html)
  provides the composite phenotypic file and the
  [phenotypic data legend](https://fcon_1000.projects.nitrc.org/indi/abide/ABIDEII_Data_Legend.pdf).
  Fields include `ADOS_2_SEVERITY_TOTAL`,
  `NONASD_PSYDX_LABEL`, `CURRENT_MED_STATUS`, and
  `CURRENT_MEDICATION_NAME`. The composite file requires a NITRC
  login.
- **Head motion:** Download the provider's
  [ABIDE II MRI quality metrics](https://fcon_1000.projects.nitrc.org/indi/abide/ABIDEII_MRI_Quality_Metrics.zip).
  The archive contains `functional_qap.csv` with `mFD`,
  `PercentFD_greater_than_0.20`, and
  `NumFD_greater_than_0.20`, indexed by site, participant, and session.

## NEUROCON

- **Clinical severity and treatment:** The
  [CONP NEUROCON dataset page](https://portal.conp.ca/dataset?id=projects/Neurocon)
  provides access to the INDI Parkinson's dataset. Its
  [participant table](https://osf.io/download/4j86e/) includes
  `UPDRS_motor_ON`, `UPDRS_motor_OFF`, `H&Y`,
  and `Treatment`. Records are indexed by `code`.

## Tao Wu

- **Disease duration and clinical severity:** The
  [CONP Tao Wu dataset page](https://portal.conp.ca/dataset?id=projects/Taowu)
  provides access to the INDI Parkinson's dataset. Its
  [participant table](https://osf.io/download/3r7t5/) includes
  `disease_duration`, `H_Y`, and `mmse`.
  Records are indexed by `name`.

## OpenNeuro Parkinson's Dataset (ds000245)

- **Clinical assessments:** The
  [participants table](https://github.com/OpenNeuroDatasets/ds000245/blob/master/participants.tsv)
  contains `ACER`, `MMSE`, and `OSITJ`
  assessment scores. See the
  [dataset description](https://legacy.openfmri.org/dataset/ds000245/)
  for the cognitive and olfactory assessments.
- **Head motion:** The provider's
  [MRIQC resting-state group report](https://s3.amazonaws.com/openneuro/ds000245/ds000245_R1.0.0/uncompressed/derivatives/mriqc/reports/bold_group.html)
  reports `fd_mean`, `fd_num`, and `fd_perc`
  for individual `sub-*_task-rest` scans.

## ADNI

- **Clinical assessments, medication, and medical history:** Apply for access
  through [ADNI](https://adni.loni.usc.edu/data-samples/adni-data/). After
  approval, sign in to the LONI Image and Data Archive and use
  **Search & Download > Study Files**. The
  [ADNI file guide](https://adni.loni.usc.edu/quick-start-guide-asset/filetour.html)
  identifies **Assessments > Diagnosis/Neuropsychological** for diagnostic and
  cognitive assessments and **Medical History > Drugs/Medical History** for
  medication and medical-history records. The
  [commonly used tables guide](https://adni.loni.usc.edu/wp-content/themes/freshnews-dev-v2/documents/bio/inst_commonly_used_table.pdf)
  lists clinical measures including CDR and ADAS-Cog. The
  [ADNI data FAQ](https://adni.loni.usc.edu/help-faqs/faqs/)
  explains the data dictionary and the use of `RID`, `PTID`,
  and visit information.

## OASIS

- **OASIS-1 clinical assessments:** The
  [OASIS-1 dataset page](https://sites.wustl.edu/oasisbrains/home/oasis-1/)
  provides a demographic and clinical spreadsheet with MMSE and CDR measures.
- **OASIS-3 clinical assessments, medication, and medical history:** Request
  access through the [OASIS project](https://sites.wustl.edu/oasisbrains/).
  After approval, use NITRC-IR to open the special subject
  `0AS_data_files` and its `OASIS3_data_files` session.
  The [OASIS-3 data page](https://sites.wustl.edu/oasisbrains/home/oasis-3/)
  identifies the available UDS forms and clinical data dictionaries, including
  forms A4-G/A4-D for medication, A5 for health history, B4 for CDR, and D2
  for clinician-assessed medical conditions. The
  [OASIS FAQ](https://sites.wustl.edu/oasisbrains/home/oasis-resources-and-faq/)
  explains how to match clinical visits with imaging sessions using days from
  study entry.
