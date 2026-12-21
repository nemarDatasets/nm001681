[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001681-blue)](https://doi.org/10.82901/nemar.nm001681)

# Data from Mobile EEG reveals functionally dissociable dynamic processes supporting real-world ambulatory obstacle avoidance: Evidence for early proactive control

Mobile EEG obstacle avoidance data converted from epoched EEGLAB .set files into pre-epoched EDF files, one per run (not continuous raw; see below).

- Source: https://osf.io/7cz5n/ (OSF); DOI https://doi.org/10.17605/osf.io/7cz5n
- Source study: Mustile et al. (2021), European Journal of Neuroscience, https://doi.org/10.1111/ejn.15120
- License: CC-BY-4.0
- Participants: 13
- EDF recordings: 49 (near/free/far/pre mapped to runs 01-04)
- Channels per recording: 30 (EEG only; no trigger, EOG, ECG or EMG channels declared)
- Sampling rate: 500 Hz
- Hours: 2.849 (concatenated epochs)

## Important: pre-epoched data, not continuous raw

The EDF files are NOT continuous raw acquisitions. The original recordings were epoched in EEGLAB (.set files). In this release, those epochs were concatenated end to end along time into one EDF per run, so the EDFs contain pre-epoched segments joined together. No signal modification was made beyond this concatenation.

- There are no `*_events.tsv` tables in this release.
- The original trial boundaries and within-epoch timing tables are unavailable in this converted release. The converted EDFs carry no trigger or marker channel (`TriggerChannelCount: 0`), so trial onsets cannot be recovered from this release.
- To recover trial boundaries and original timing, use the original epoched EEGLAB `.set` files at https://osf.io/7cz5n/ (source record: https://doi.org/10.17605/osf.io/7cz5n) and the source study at https://doi.org/10.1111/ejn.15120.

## Ethics

Mustile et al. (2021), *European Journal of Neuroscience*, https://doi.org/10.1111/ejn.15120: the study was approved by the General University Ethics Panel (GUEP) of the University of Stirling. It was conducted in accordance with the Declaration of Helsinki, with written informed consent from all participants.

## Directory layout

```
README.md
CHANGES
LICENSE
dataset_description.json
participants.tsv
participants.json
sub-20/eeg/   sub-20_task-obstacleavoid_run-NN_{eeg.edf,eeg.json,channels.tsv}
sub-21/eeg/   ...
...
sub-32/eeg/   ...
derivatives/neuralreport/
    README.md
    dataset_description.json
    report.html
    summary.json
```

- Subject labels: `sub-20` through `sub-32` (13 participants).
- Each subject folder holds `eeg/` only. Recordings are not in any `*_scans.tsv` table; this release has no `*_scans.tsv` or `*_events.tsv` files.
- Run numbers are per subject: not every participant has all four runs (for example `sub-20` has runs 01 and 04 only). Run counts per run number across the release are 01: 12, 02: 12, 03: 12, 04: 13.
- `derivatives/neuralreport/` holds the NeuralReport quality-control report (QC passed, 0 bad-channel fraction, same counts as above).
