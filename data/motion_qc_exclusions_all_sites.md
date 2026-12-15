# Motion/QC exclusions across public-data sites

Participant-level ID reconciliation for the public-data sites used in RADAR. Last verified: 2026-12-15.

## Definitions and provenance

- Counts refer to unique participants, not scans, runs, visits, cross-validation appearances, or clinical labels.
- For each site, the excluded set is the eligible public reference roster minus the participants retained in the study inclusion manifests. A participant with at least one retained scan is counted as retained.
- The study authors explicitly confirmed motion/QC as the reason for these omissions from the eligible source cohorts. This attribution is author-confirmed; the lists below are not provider-issued QC decisions. No participant-specific motion-versus-other-QC subtype is inferred.
- Public roster versions and comparison populations are stated below. The reference count is not a claim about every person ever acquired at an institution, nor does it count exclusions already applied by the data provider.
- Only sites for which every retained participant ID could be matched are included. Unmatched or insufficiently documented source populations and in-house cohorts have no placeholder entries.
- The retained sets come from the study *_files.npy manifests under 3_fold/Classification_2train_1test. HCP uses the separate NC/HCP_new_timecourse_512/HCP_new_timecourse_512_files.npy source-domain manifest.
- ADHD-200 reference rosters are the provider RawDataBIDS participant tables, which include the release components represented in those tables. Peking_1, Peking_2, and Peking_3 are combined as the study site peking. Repeated participant rows are deduplicated.

## Site-level counts

| Dataset | Study site | Eligible reference participants | Retained participants | Motion/QC exclusions |
| --- | --- | ---: | ---: | ---: |
| HCP S1200 | HCP | 1113 | 1052 | 61 |
| COBRE | COBRE | 146 | 135 | 11 |
| ADHD-200 | kki | 83 | 79 | 4 |
| ADHD-200 | neuroimage | 73 | 46 | 27 |
| ADHD-200 | nyu | 263 | 212 | 51 |
| ADHD-200 | ohsu | 113 | 74 | 39 |
| ADHD-200 | peking | 245 | 193 | 52 |
| ABIDE II | ABIDEII-BNI_1 | 58 | 17 | 41 |
| ABIDE II | ABIDEII-EMC_1 | 54 | 25 | 29 |
| ABIDE II | ABIDEII-ETH_1 | 37 | 22 | 15 |
| ABIDE II | ABIDEII-GU_1 | 106 | 59 | 47 |
| ABIDE II | ABIDEII-IP_1 | 56 | 45 | 11 |
| ABIDE II | ABIDEII-IU_1 | 40 | 29 | 11 |
| ABIDE II | ABIDEII-KKI_1 | 211 | 108 | 103 |
| ABIDE II | ABIDEII-NYU_1 | 78 | 45 | 33 |
| ABIDE II | ABIDEII-OHSU_1 | 93 | 83 | 10 |
| ABIDE II | ABIDEII-ONRC_2 | 59 | 40 | 19 |
| ABIDE II | ABIDEII-SDSU_1 | 58 | 49 | 9 |
| ABIDE II | ABIDEII-SU_2 | 42 | 37 | 5 |
| ABIDE II | ABIDEII-TCD_1 | 42 | 24 | 18 |
| ABIDE II | ABIDEII-U_MIA_1 | 28 | 18 | 10 |
| ABIDE II | ABIDEII-UCD_1 | 32 | 24 | 8 |
| ABIDE II | ABIDEII-UCLA_1 | 32 | 18 | 14 |
| ABIDE II | ABIDEII-USM_1 | 33 | 20 | 13 |
| ABIDE I | CALTECH | 38 | 28 | 10 |
| ABIDE I | KKI | 55 | 28 | 27 |
| ABIDE I | LEUVEN_1 | 29 | 24 | 5 |
| ABIDE I | LEUVEN_2 | 35 | 29 | 6 |
| ABIDE I | MAX_MUN | 57 | 35 | 22 |
| ABIDE I | NYU | 184 | 155 | 29 |
| ABIDE I | OHSU | 28 | 25 | 3 |
| ABIDE I | OLIN | 36 | 14 | 22 |
| ABIDE I | PITT | 57 | 19 | 38 |
| ABIDE I | SBL | 30 | 9 | 21 |
| ABIDE I | SDSU | 36 | 29 | 7 |
| ABIDE I | STANFORD | 40 | 26 | 14 |
| ABIDE I | TRINITY | 49 | 38 | 11 |
| ABIDE I | UCLA_1 | 82 | 54 | 28 |
| ABIDE I | UCLA_2 | 27 | 15 | 12 |
| ABIDE I | UM_1 | 110 | 67 | 43 |
| ABIDE I | UM_2 | 35 | 28 | 7 |
| ABIDE I | USM | 101 | 64 | 37 |
| ABIDE I | YALE | 56 | 36 | 20 |
| INDI Parkinsons | neurocon | 43 | 38 | 5 |
| INDI Parkinsons | taowu | 40 | 37 | 3 |
| OpenNeuro ds000245 | openneuro | 30 | 26 | 4 |
| **Total (46 sites)** | | **4293** | **3278** | **1015** |

## Excluded participant IDs by site

Numeric ADHD-200 and ABIDE IDs are matched without leading-zero padding; COBRE and HCP identifiers retain their provider formatting. Source links allow the original identifier representation to be checked.

### HCP S1200 / HCP

- Reference: [Official S1200 session-summary documentation](https://wiki.humanconnectome.org/docs/S1200%203T%20MRI%20Session%20Summary%20CSVs.html); [Session-summary archive](https://github.com/jese11/HCP-wiki-public/files/14044872/sessionSummaryCSV_1200Release.zip).
- Reference population: All 1113 released 3T imaging participants, NOT the 1206 behavioral cohort and NOT the 1071 processed HCP-YA 2025 subset.
- Matching rule: Six-digit HCP participant ID; all runs for one person are counted once.
- Source version: `S1200 (2017) 3T MRI session summaries`.
- Counts: 1113 eligible reference participants; 1052 retained; 61 motion/QC exclusions.
- Excluded participant IDs:

```text
101410, 104012, 105923, 111514, 112819, 113821, 116120, 121315, 121719, 126931
128329, 129432, 129533, 131621, 142424, 143527, 144428, 145531, 146129, 150524
153732, 155231, 156334, 165234, 168038, 169040, 169141, 170934, 173132, 173233
175540, 179548, 192641, 197449, 197651, 203721, 207628, 208428, 211114, 287248
351938, 355239, 355542, 355845, 512835, 521331, 549757, 571548, 584355, 611231
644044, 650746, 660951, 662551, 715950, 725751, 733548, 745555, 782157, 783462
825048
```

### COBRE / COBRE

- Reference: [INDI COBRE dataset](https://fcon_1000.projects.nitrc.org/indi/retro/cobre.html); [Historical published roster](https://www.frontiersin.org/journals/human-neuroscience/articles/10.3389/fnhum.2013.00520/full).
- Reference population: Historical 148-entry roster, restricted to 146 Control/Patient records. Two Disenrolled records are outside the eligible comparison population and are not counted as motion/QC exclusions.
- Matching rule: Seven-digit COBRE identifier, preserving leading zeros. The published historical ID list was cross-checked against the cached provider phenotypic CSV.
- Source version: `Historical 0040000-series roster; the current provider CSV was not re-downloaded.`.
- Counts: 146 eligible reference participants; 135 retained; 11 motion/QC exclusions.
- Excluded participant IDs:

```text
0040001, 0040006, 0040045, 0040060, 0040075, 0040079, 0040084, 0040085, 0040088, 0040089
0040128
```

### ADHD-200 / kki

- Reference: [ADHD_KKI_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/KKI/participants.tsv).
- Reference population: INDI ADHD-200 RawDataBIDS participant roster; Peking_1-3 combined at the study peking site.
- Matching rule: Numeric participant ID; leading zeros normalized for matching; repeated runs deduplicated.
- Counts: 83 eligible reference participants; 79 retained; 4 motion/QC exclusions.
- Excluded participant IDs:

```text
1779922, 1846346, 1988015, 1996183
```

### ADHD-200 / neuroimage

- Reference: [ADHD_NeuroIMAGE_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/NeuroIMAGE/participants.tsv).
- Reference population: INDI ADHD-200 RawDataBIDS participant roster; Peking_1-3 combined at the study peking site.
- Matching rule: Numeric participant ID; leading zeros normalized for matching; repeated runs deduplicated.
- Counts: 73 eligible reference participants; 46 retained; 27 motion/QC exclusions.
- Excluded participant IDs:

```text
27000, 27003, 27004, 27005, 27007, 27008, 27010, 27011, 27012, 27015
27016, 27017, 27018, 27020, 27021, 27022, 27023, 27024, 27025, 27026
27028, 27034, 27037, 27040, 27042, 3808273, 4919979
```

### ADHD-200 / nyu

- Reference: [ADHD_NYU_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/NYU/participants.tsv).
- Reference population: INDI ADHD-200 RawDataBIDS participant roster; Peking_1-3 combined at the study peking site.
- Matching rule: Numeric participant ID; leading zeros normalized for matching; repeated runs deduplicated.
- Counts: 263 eligible reference participants; 212 retained; 51 motion/QC exclusions.
- Excluded participant IDs:

```text
10003, 10015, 10016, 10027, 10055, 10098, 10105, 10111, 10127, 21002
21003, 21005, 21006, 21007, 21008, 21009, 21010, 21013, 21014, 21015
21016, 21017, 21018, 21019, 21020, 21021, 21022, 21023, 21024, 21025
21026, 21027, 21028, 21029, 21030, 21031, 21032, 21033, 21034, 21035
21036, 21037, 21038, 21039, 21040, 21041, 21042, 21043, 21044, 21046
6568351
```

### ADHD-200 / ohsu

- Reference: [ADHD_OHSU_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/OHSU/participants.tsv).
- Reference population: INDI ADHD-200 RawDataBIDS participant roster; Peking_1-3 combined at the study peking site.
- Matching rule: Numeric participant ID; leading zeros normalized for matching; repeated runs deduplicated.
- Counts: 113 eligible reference participants; 74 retained; 39 motion/QC exclusions.
- Excluded participant IDs:

```text
2288903, 2292940, 23000, 23001, 23002, 23003, 23004, 23005, 23006, 23007
23008, 23010, 23011, 23012, 23013, 23016, 23017, 23018, 23019, 23020
23024, 23025, 23026, 23027, 23028, 23030, 23031, 23033, 23035, 23036
23037, 23038, 23039, 23040, 23041, 23042, 2535204, 2845989, 3470141
```

### ADHD-200 / peking

- Reference: [ADHD_Peking_1_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/Peking_1/participants.tsv); [ADHD_Peking_2_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/Peking_2/participants.tsv); [ADHD_Peking_3_participants.tsv](https://s3.amazonaws.com/fcp-indi/data/Projects/ADHD200/RawDataBIDS/Peking_3/participants.tsv).
- Reference population: INDI ADHD-200 RawDataBIDS participant roster; Peking_1-3 combined at the study peking site.
- Matching rule: Numeric participant ID; leading zeros normalized for matching; repeated runs deduplicated.
- Counts: 245 eligible reference participants; 193 retained; 52 motion/QC exclusions.
- Excluded participant IDs:

```text
1038415, 1201251, 1245758, 1253411, 1419103, 1517058, 1581470, 1628610, 1784368, 1849382
1854691, 1883688, 1951511, 1985430, 2024999, 2051479, 2101067, 2275786, 2342030, 2380326
2380967, 2411995, 2443191, 2488729, 2505328, 2511886, 2528407, 2591713, 2599965, 2628237
2872641, 3107623, 3124419, 3169448, 3313497, 3320367, 3348989, 3378296, 3407871, 3504058
3520880, 3559087, 3605062, 3767334, 3834703, 4125514, 6550938, 7591533, 7947495, 8463326
9190596, 9744150
```

### ABIDE II / ABIDEII-BNI_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-BNI_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 58 eligible reference participants; 17 retained; 41 motion/QC exclusions.
- Excluded participant IDs:

```text
29006, 29008, 29009, 29010, 29011, 29012, 29014, 29016, 29017, 29018
29019, 29020, 29022, 29023, 29024, 29026, 29028, 29029, 29030, 29031
29032, 29033, 29036, 29037, 29038, 29039, 29041, 29042, 29043, 29044
29045, 29046, 29048, 29049, 29051, 29054, 29055, 30147, 30149, 30150
30151
```

### ABIDE II / ABIDEII-EMC_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-EMC_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 54 eligible reference participants; 25 retained; 29 motion/QC exclusions.
- Excluded participant IDs:

```text
29866, 29871, 29873, 29875, 29878, 29880, 29883, 29884, 29886, 29887
29888, 29889, 29890, 29893, 29894, 29895, 29896, 29897, 29898, 29899
29900, 29901, 29902, 29903, 29909, 29910, 29913, 29914, 29917
```

### ABIDE II / ABIDEII-ETH_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-ETH_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 37 eligible reference participants; 22 retained; 15 motion/QC exclusions.
- Excluded participant IDs:

```text
29062, 29064, 29065, 29067, 29068, 29069, 29070, 29078, 29079, 29081
29085, 29086, 29088, 29089, 29091
```

### ABIDE II / ABIDEII-GU_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-GU_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 106 eligible reference participants; 59 retained; 47 motion/QC exclusions.
- Excluded participant IDs:

```text
28741, 28742, 28754, 28756, 28763, 28764, 28769, 28772, 28773, 28776
28777, 28779, 28781, 28782, 28784, 28785, 28786, 28790, 28793, 28798
28799, 28800, 28802, 28808, 28809, 28811, 28812, 28815, 28816, 28817
28818, 28819, 28821, 28822, 28823, 28825, 28830, 28831, 28832, 28834
28835, 28836, 28838, 28839, 28840, 28841, 28842
```

### ABIDE II / ABIDEII-IP_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-IP_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 56 eligible reference participants; 45 retained; 11 motion/QC exclusions.
- Excluded participant IDs:

```text
29591, 29599, 29614, 29615, 29618, 29621, 29622, 29623, 29626, 29628
29630
```

### ABIDE II / ABIDEII-IU_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-IU_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 40 eligible reference participants; 29 retained; 11 motion/QC exclusions.
- Excluded participant IDs:

```text
29538, 29539, 29542, 29544, 29549, 29552, 29553, 29558, 29561, 29576
29577
```

### ABIDE II / ABIDEII-KKI_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-KKI_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 211 eligible reference participants; 108 retained; 103 motion/QC exclusions.
- Excluded participant IDs:

```text
29276, 29278, 29279, 29280, 29281, 29282, 29284, 29285, 29287, 29288
29290, 29291, 29292, 29293, 29294, 29295, 29299, 29300, 29303, 29307
29310, 29311, 29316, 29318, 29319, 29322, 29326, 29331, 29338, 29339
29344, 29345, 29347, 29348, 29352, 29355, 29356, 29360, 29361, 29363
29364, 29367, 29368, 29372, 29374, 29376, 29377, 29378, 29384, 29385
29387, 29388, 29389, 29391, 29394, 29398, 29401, 29403, 29404, 29408
29409, 29410, 29411, 29412, 29413, 29414, 29415, 29417, 29418, 29419
29420, 29423, 29424, 29425, 29428, 29430, 29431, 29433, 29434, 29438
29439, 29444, 29447, 29448, 29449, 29450, 29452, 29453, 29456, 29457
29458, 29461, 29462, 29464, 29467, 29469, 29474, 29476, 29477, 29480
29481, 29482, 29484
```

### ABIDE II / ABIDEII-NYU_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-NYU_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 78 eligible reference participants; 45 retained; 33 motion/QC exclusions.
- Excluded participant IDs:

```text
29178, 29179, 29180, 29181, 29182, 29183, 29184, 29185, 29186, 29187
29192, 29193, 29202, 29204, 29207, 29210, 29215, 29216, 29217, 29218
29219, 29220, 29222, 29223, 29225, 29228, 29229, 29232, 29234, 29245
29249, 29252, 29253
```

### ABIDE II / ABIDEII-OHSU_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-OHSU_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 93 eligible reference participants; 83 retained; 10 motion/QC exclusions.
- Excluded participant IDs:

```text
28926, 28930, 28933, 28937, 28944, 28953, 28969, 28976, 29005, 30162
```

### ABIDE II / ABIDEII-ONRC_2

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-OILH_2.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated. Study label ABIDEII-ONRC_2 maps to official SITE_ID ABIDEII-OILH_2.
- Counts: 59 eligible reference participants; 40 retained; 19 motion/QC exclusions.
- Excluded participant IDs:

```text
28677, 28678, 28680, 28682, 28685, 28689, 28693, 28702, 28703, 28705
28708, 28711, 28712, 28715, 28717, 28723, 28724, 28726, 28731
```

### ABIDE II / ABIDEII-SDSU_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-SDSU_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 58 eligible reference participants; 49 retained; 9 motion/QC exclusions.
- Excluded participant IDs:

```text
28856, 28858, 28862, 28875, 28887, 28889, 28892, 28898, 28907
```

### ABIDE II / ABIDEII-SU_2

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-SU_2.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 42 eligible reference participants; 37 retained; 5 motion/QC exclusions.
- Excluded participant IDs:

```text
30177, 30180, 30193, 30197, 30208
```

### ABIDE II / ABIDEII-TCD_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-TCD_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 42 eligible reference participants; 24 retained; 18 motion/QC exclusions.
- Excluded participant IDs:

```text
29096, 29097, 29098, 29099, 29100, 29101, 29102, 29103, 29106, 29108
29109, 29110, 29125, 29126, 29128, 29134, 29136, 29137
```

### ABIDE II / ABIDEII-U_MIA_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-U_MIA_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 28 eligible reference participants; 18 retained; 10 motion/QC exclusions.
- Excluded participant IDs:

```text
30230, 30234, 30238, 30240, 30241, 30245, 30246, 30248, 30251, 30256
```

### ABIDE II / ABIDEII-UCD_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-UCD_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 32 eligible reference participants; 24 retained; 8 motion/QC exclusions.
- Excluded participant IDs:

```text
29999, 30002, 30003, 30006, 30015, 30022, 30023, 30027
```

### ABIDE II / ABIDEII-UCLA_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-UCLA_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 32 eligible reference participants; 18 retained; 14 motion/QC exclusions.
- Excluded participant IDs:

```text
29728, 29736, 29741, 29742, 29743, 29744, 29747, 29748, 29749, 29751
29752, 29755, 29758, 29759
```

### ABIDE II / ABIDEII-USM_1

- Reference: [ABIDE_II.csv](http://fcon_1000.projects.nitrc.org/indi/abide2/release/phenotypic_data/ABIDEII_Composite_Phenotypic.csv).
- Reference population: ABIDE II composite phenotypic roster, restricted to SITE_ID ABIDEII-USM_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 33 eligible reference participants; 20 retained; 13 motion/QC exclusions.
- Excluded participant IDs:

```text
29498, 29502, 29503, 29506, 29508, 29510, 29511, 29514, 29515, 29519
29524, 29525, 29527
```

### ABIDE I / CALTECH

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID CALTECH.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 38 eligible reference participants; 28 retained; 10 motion/QC exclusions.
- Excluded participant IDs:

```text
51456, 51458, 51461, 51462, 51466, 51468, 51469, 51471, 51475, 51481
```

### ABIDE I / KKI

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID KKI.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 55 eligible reference participants; 28 retained; 27 motion/QC exclusions.
- Excluded participant IDs:

```text
50775, 50776, 50779, 50782, 50784, 50785, 50786, 50788, 50789, 50792
50793, 50794, 50795, 50796, 50797, 50800, 50801, 50804, 50805, 50806
50807, 50808, 50810, 50815, 50817, 50821, 50826
```

### ABIDE I / LEUVEN_1

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID LEUVEN_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 29 eligible reference participants; 24 retained; 5 motion/QC exclusions.
- Excluded participant IDs:

```text
50682, 50683, 50685, 50700, 50701
```

### ABIDE I / LEUVEN_2

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID LEUVEN_2.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 35 eligible reference participants; 29 retained; 6 motion/QC exclusions.
- Excluded participant IDs:

```text
50727, 50737, 50742, 50744, 50750, 50751
```

### ABIDE I / MAX_MUN

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID MAX_MUN.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 57 eligible reference participants; 35 retained; 22 motion/QC exclusions.
- Excluded participant IDs:

```text
51320, 51326, 51329, 51330, 51336, 51341, 51348, 51350, 51351, 51352
51353, 51354, 51355, 51356, 51358, 51359, 51361, 51364, 51365, 51366
51369, 51607
```

### ABIDE I / NYU

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID NYU.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 184 eligible reference participants; 155 retained; 29 motion/QC exclusions.
- Excluded participant IDs:

```text
50952, 50957, 50958, 50969, 50975, 50980, 50984, 50997, 51011, 51012
51013, 51021, 51030, 51032, 51033, 51034, 51035, 51077, 51087, 51095
51102, 51103, 51123, 51127, 51130, 51149, 51150, 51156, 51159
```

### ABIDE I / OHSU

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID OHSU.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 28 eligible reference participants; 25 retained; 3 motion/QC exclusions.
- Excluded participant IDs:

```text
50164, 50169, 50170
```

### ABIDE I / OLIN

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID OLIN.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 36 eligible reference participants; 14 retained; 22 motion/QC exclusions.
- Excluded participant IDs:

```text
50102, 50103, 50105, 50106, 50109, 50110, 50111, 50112, 50115, 50119
50120, 50121, 50122, 50123, 50124, 50126, 50127, 50128, 50134, 50135
50136, 50137
```

### ABIDE I / PITT

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID PITT.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 57 eligible reference participants; 19 retained; 38 motion/QC exclusions.
- Excluded participant IDs:

```text
50002, 50003, 50004, 50005, 50007, 50008, 50012, 50013, 50016, 50017
50019, 50023, 50025, 50026, 50027, 50028, 50030, 50031, 50034, 50035
50036, 50037, 50038, 50039, 50041, 50042, 50043, 50044, 50045, 50046
50047, 50048, 50049, 50051, 50053, 50054, 50056, 50059
```

### ABIDE I / SBL

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID SBL.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 30 eligible reference participants; 9 retained; 21 motion/QC exclusions.
- Excluded participant IDs:

```text
51556, 51558, 51559, 51560, 51562, 51564, 51566, 51567, 51568, 51569
51571, 51572, 51573, 51575, 51576, 51578, 51580, 51581, 51582, 51584
51585
```

### ABIDE I / SDSU

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID SDSU.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 36 eligible reference participants; 29 retained; 7 motion/QC exclusions.
- Excluded participant IDs:

```text
50185, 50186, 50192, 50198, 50202, 50207, 50208
```

### ABIDE I / STANFORD

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID STANFORD.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 40 eligible reference participants; 26 retained; 14 motion/QC exclusions.
- Excluded participant IDs:

```text
51161, 51165, 51166, 51167, 51169, 51175, 51176, 51185, 51186, 51189
51190, 51193, 51195, 51199
```

### ABIDE I / TRINITY

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID TRINITY.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 49 eligible reference participants; 38 retained; 11 motion/QC exclusions.
- Excluded participant IDs:

```text
50232, 50239, 50242, 50244, 50245, 50247, 50251, 50252, 50262, 50265
51136
```

### ABIDE I / UCLA_1

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID UCLA_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 82 eligible reference participants; 54 retained; 28 motion/QC exclusions.
- Excluded participant IDs:

```text
51201, 51202, 51203, 51204, 51207, 51209, 51211, 51213, 51215, 51216
51219, 51225, 51227, 51228, 51231, 51233, 51236, 51238, 51239, 51247
51251, 51258, 51259, 51261, 51263, 51269, 51274, 51278
```

### ABIDE I / UCLA_2

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID UCLA_2.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 27 eligible reference participants; 15 retained; 12 motion/QC exclusions.
- Excluded participant IDs:

```text
51292, 51294, 51296, 51297, 51298, 51299, 51300, 51302, 51304, 51306
51309, 51314
```

### ABIDE I / UM_1

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID UM_1.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 110 eligible reference participants; 67 retained; 43 motion/QC exclusions.
- Excluded participant IDs:

```text
50274, 50275, 50277, 50278, 50279, 50281, 50283, 50286, 50288, 50289
50292, 50296, 50297, 50299, 50300, 50302, 50303, 50304, 50305, 50306
50308, 50309, 50311, 50312, 50313, 50316, 50317, 50322, 50323, 50326
50333, 50343, 50352, 50354, 50359, 50363, 50364, 50366, 50371, 50376
50379, 50380, 50381
```

### ABIDE I / UM_2

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID UM_2.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 35 eligible reference participants; 28 retained; 7 motion/QC exclusions.
- Excluded participant IDs:

```text
50383, 50399, 50403, 50411, 50418, 50422, 50423
```

### ABIDE I / USM

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID USM.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 101 eligible reference participants; 64 retained; 37 motion/QC exclusions.
- Excluded participant IDs:

```text
50435, 50437, 50438, 50444, 50445, 50447, 50448, 50450, 50451, 50453
50463, 50466, 50470, 50478, 50479, 50481, 50483, 50486, 50487, 50489
50490, 50492, 50493, 50496, 50501, 50504, 50507, 50508, 50509, 50510
50511, 50512, 50522, 50523, 50529, 50530, 50531
```

### ABIDE I / YALE

- Reference: [ABIDE_I.csv](https://raw.githubusercontent.com/preprocessed-connectomes-project/abide/master/Phenotypic_V1_0b_preprocessed1.csv).
- Reference population: ABIDE I composite phenotypic roster, restricted to SITE_ID YALE.
- Matching rule: SUB_ID matched numerically; repeated sessions deduplicated.
- Counts: 56 eligible reference participants; 36 retained; 20 motion/QC exclusions.
- Excluded participant IDs:

```text
50559, 50562, 50563, 50565, 50571, 50577, 50578, 50601, 50602, 50608
50609, 50610, 50614, 50615, 50616, 50618, 50622, 50624, 50626, 50627
```

### INDI Parkinsons / neurocon

- Reference: [Versioned public participant roster](https://api.github.com/repos/conpdatasets/Neurocon/contents?ref=efe2804f0f12710ecbf889c94001f75db606497e); [Dataset page](https://github.com/conpdatasets/Neurocon).
- Reference population: All top-level public sub-* participant directories in the CONP-indexed mirror, cross-checked against the complete cohort count published by INDI and mirror metadata.
- Matching rule: Public BIDS sub-* identifier; run suffixes are removed before participant-level deduplication.
- Source version: `efe2804f0f12710ecbf889c94001f75db606497e`.
- Counts: 43 eligible reference participants; 38 retained; 5 motion/QC exclusions.
- Excluded participant IDs:

```text
sub-patient032040, sub-patient032042, sub-patient032044, sub-patient032046, sub-patient032051
```

### INDI Parkinsons / taowu

- Reference: [Versioned public participant roster](https://api.github.com/repos/conpdatasets/Taowu/contents?ref=bc40a14c55853e4b5523afc79dc4e04dbe1acea9); [Dataset page](https://github.com/conpdatasets/Taowu).
- Reference population: All top-level public sub-* participant directories in the CONP-indexed mirror, cross-checked against the complete cohort count published by INDI and mirror metadata.
- Matching rule: Public BIDS sub-* identifier; run suffixes are removed before participant-level deduplication.
- Source version: `bc40a14c55853e4b5523afc79dc4e04dbe1acea9`.
- Counts: 40 eligible reference participants; 37 retained; 3 motion/QC exclusions.
- Excluded participant IDs:

```text
sub-control032057, sub-control032066, sub-patient032093
```

### OpenNeuro ds000245 / openneuro

- Reference: [Versioned public participant roster](https://raw.githubusercontent.com/OpenNeuroDatasets/ds000245/0148c19ac9b854b978536c4f6fe7caa65196b24a/participants.tsv); [Dataset page](https://github.com/OpenNeuroDatasets/ds000245).
- Reference population: The 30 PD/HC participants (sub-ODP* and sub-CTL*) in ds000245. The 15 ODN participants are outside the study diagnostic scope and are not counted as motion/QC exclusions.
- Matching rule: Public BIDS sub-* identifier; run suffixes are removed before participant-level deduplication.
- Source version: `0148c19ac9b854b978536c4f6fe7caa65196b24a`.
- Counts: 30 eligible reference participants; 26 retained; 4 motion/QC exclusions.
- Excluded participant IDs:

```text
sub-CTL07, sub-CTL09, sub-CTL15, sub-ODP15
```
