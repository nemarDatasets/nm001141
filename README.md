[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001141-blue)](https://doi.org/10.82901/nemar.nm001141)

# Similarity Judgments Predict N400 Amplitude Differences between Taxonomic Category Members and Thematic Associates

This raw EEG dataset contains 60 continuous BrainVision recordings from 58 participants during sequential word reading. The recordings total 32.14 hours at 500 Hz. The study examined whether judgments of similarity predict differences in the N400 response to taxonomically and thematically related words.

## Source

Garrett Honke, Kenneth J. Kurtz and Sarah Laszlo released the data at https://osf.io/ctzhk (DOI 10.17605/osf.io/ctzhk). The project has no numbered release. The source version 2020-02-10 is the OSF modification date for the snapshot retrieved on 2026-12-05.

The associated [Neuropsychologia paper](https://doi.org/10.1016/j.neuropsychologia.2020.107388) describes the study and analysis. A [preprint](https://doi.org/10.31234/osf.io/dfhjv) is also available.

## Participants and recordings

The paper reports that three of 61 recruits were excluded because of experimenter error during EEG collection. The 58 participants in the upstream participant list match the 58 rows of `participants.tsv`. Of these, 56 have one recording each. For two participants, the source provides two files each. The labels `run-01` and `run-02` distinguish the first and second files in each pair. Their temporal separation is unknown, so the files remain separate.

The presentation script schedules 400 trials. Of the 60 recordings, 48 have 400 trial-start markers and 12 have fewer. Neither pair of runs totals 400 trial starts. Three original headers describe pauses due to a BrainAmp USB connection interruption.

## Task label

`task-wordreading` denotes the sequential word reading phase. Participants viewed words and pseudowords and pressed a button when they detected a pseudoword. The semantic relations between successive words were incidental to this decision. The subsequent triad similarity judgments were collected separately.

## Recording inventory and privacy

The current revision contains 60 `.vhdr` headers, 60 `.vmrk` marker files and 60 distinct `.eeg` signal files. Each header names its matching signal and marker file. The 60 earlier header versions in Git history use the previous task label. They describe the same signals and do not add recordings.

The current headers contain no free-text acquisition comments. The 58 headers with a `[Comment]` section retain only an empty section. The other two had no such section. All 60 marker files use the fixed placeholder `19000101000000000000` for the New Segment timestamp. Acquisition times in the scan tables are `n/a`.

## Acquisition and conversion

The source contains 60 raw BrainVision recordings in `data/eeg_data/raw/`. The 60 signal files match the source checksums. The conversion preserved the original 16-bit samples at 500 Hz with a resolution of 0.1 microvolt. It updated filenames and internal file references. The offline re-referencing, filtering, blink correction and artifact rejection described in the paper apply to the ERP analysis. This dataset contains the raw signals before those steps.

The study used a Brain Products BrainAmp DC amplifier with a 250 Hz low-pass filter and a 10 s high-pass time constant. The online reference for EEG and EOG was the left mastoid. The paper describes an elastic EasyCap with 26 scalp electrodes. In 58 original headers the acquisition notes indicate that the notch and software filters were off. The other two lacked this information, so their sidecars report `SoftwareFilters` as `n/a`.

Each recording has 30 channels (27 EEG channels: 26 scalp channels and the right mastoid, plus 3 EOG channels (`LE`, `LHE` and `RHE`). The channel tables follow the header labels and give units in microvolts. The source location file orders labels differently, so this conversion omits electrode coordinates.

Recording durations use the full sample count divided by 500 Hz. The [NeuralReport summary](derivatives/neuralreport/report.html) covers recording metadata and timelines.

## Events

The event tables contain one row per Stimulus marker, 118,750 rows in total. They exclude New Segment markers. The `marker` column holds the marker text as recorded. The event sidecars document the `trial_type` labels using the presentation script and bin definitions.

A trial starts with 100, followed by the stimulus code, item code (1–80), category code (1–6) and end marker 99. Stimulus codes distinguish unrelated words (10–22), pseudowords (23 or 27), taxonomic category members (110 or 111) and thematic associates (220 or 222). Button presses (255) can occur anywhere. Codes with ambiguous roles outside complete sequences are marked `unassigned_code`. These are the original codes, as given in the `marker` column.

The `value` column is numeric. It equals the original code, except where that code is used for more than one role. There, one value per `trial_type` replaces it, so that each value has a single meaning. This affects 46,721 of the 118,750 rows.

| `value` | `trial_type` | Rows changed | Original codes |
| --- | --- | ---: | --- |
| 1001 | `unrelated_reg` | 13,668 (all) | 10 to 21 |
| 1002 | `cat_code` | 22,772 (all) | 1 to 6 |
| 1003 | `item_code` | 5,701 of 22,772 | 20 of the codes 1 to 27 |
| 1004 | `unassigned_code` | 33 (all) | 1 to 23 |
| 1005 | `pseudowords` | 4,547 (all) | 23 and 27 |

## What was left out

Of 281 upstream files, the conversion used all 180 raw BrainVision files and omitted the other 101 files. These include the pre-processed ERP data and R data files, the behavioural similarity judgment data, the demographics and assessment data, the experiment materials (presentation code, stimulus lists, questionnaires), the analysis scripts and fitted models, and the preprint and its sources. They remain at https://osf.io/ctzhk.

## Ethics

The study was approved by the Internal Review Board of Binghamton University.

This sentence is quoted word for word from the Participants section of the paper (doi:10.1016/j.neuropsychologia.2020.107388). It is also the value of `EthicsApprovals` in `dataset_description.json`.

## Licence

CC0 1.0 Universal. The OSF project states the licence "CC0 1.0 Universal" and DataCite lists "Creative Commons Zero v1.0 Universal" for doi:10.17605/osf.io/ctzhk. `License` in `dataset_description.json` is `CC0-1.0`.

## File organization

The dataset follows the BIDS-EEG directory layout:
- `dataset_description.json`, `participants.tsv`, `participants.json`, `LICENSE`, `README.md`, `CHANGES`
- `sub-XX/eeg/` containing the BrainVision recording triplet (`_eeg.vhdr`, `_eeg.vmrk`, `_eeg.eeg`) and sidecars (`_eeg.json`, `_channels.tsv`, `_events.tsv`, `_events.json`)
- `derivatives/neuralreport/report.html` containing the NeuralReport summary
