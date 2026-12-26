[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001757-blue)](https://doi.org/10.82901/nemar.nm001757)

# MEG Kyushu (Motomura et al., 2024)

## Overview

This BIDS derivative dataset contains 31 MEG FIF recordings from 1 healthy adult participant across 2 sessions, converted from the Figshare v1 release of the DREAM database MEG Kyushu dataset (`doi:10.6084/m9.figshare.27116590.v1`).

- **Authors**: Yuki Motomura, Hiroshige Takeichi, Mochine Ishii, Takashi Tsutsumi, Yuri Kawabata, Naoko Takahashi, Shota Hosogai, Hiroshi Shigeto, Chihiro Hiramatsu
- **License**: CC-BY-4.0 (see `LICENSE`)
- **Source**: https://figshare.com/articles/dataset/MEG_Kyushu/27116590/1 (`10.6084/m9.figshare.27116590.v1`)

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 1 (`sub-01`)
- **Sessions**: 2 (`ses-day1` with 9 recordings; `ses-day2` with 22 recordings)
- **Recordings**: 31 continuous FIF recordings (Elekta Neuromag TRIUX)
- **Modalities / Data Types**: MEG (with simultaneous EEG and EOG channels)
- **Tasks**: `nrem` (nap and awakening NREM sleep protocol)
- **Channel Counts**: 311 channels per recording (306 MEG, 3 EEG, 2 EOG; 10-20 EEG placement)
- **Sampling Rate**: 1000 Hz (50 Hz power line frequency)

## Preprocessing (Derivative)

This dataset is a **derivative** release (`DatasetType: derivative`). As documented in `task-nrem_meg.json`, the source authors applied **MaxFilter 2.2** (`SoftwareVersions: "Maxfilter 2.2"`) to the raw MEG data before public release. Figshare v1 (`doi:10.6084/m9.figshare.27116590.v1`) provides the recordings as 31 EDF files; the FIF files in this dataset were converted from them.

## Source Files Not Included

- `Records.csv`: one row per recording, with the last sleep stage, the dream experience code and other record information.
- `Data/ChannelLocation/`: 31 CSV tables, one per recording, with the MEG channel locations.

Both remain available in the Figshare v1 archive.

## Events

No `*_events.tsv` files are included in this release because the upstream Figshare archive provides continuous NREM sleep EDF recordings without separate event-marker tables.

## File Layout and Derivatives

- `sub-01/ses-day1/meg/`: 9 FIF recordings (`sub-01_ses-day1_task-nrem_run-01_meg.fif` through `run-09_meg.fif`) with companion `*_channels.tsv`, plus `sub-01/ses-day1/sub-01_ses-day1_scans.tsv` and `_scans.json`.
- `sub-01/ses-day2/meg/`: 22 FIF recordings (`sub-01_ses-day2_task-nrem_run-01_meg.fif` through `run-22_meg.fif`) with companion `*_channels.tsv`, plus `sub-01/ses-day2/sub-01_ses-day2_scans.tsv` and `_scans.json`.
- Root metadata: `dataset_description.json`, `task-nrem_meg.json` (shared BIDS MEG sidecar inherited by all 31 `task-nrem` recordings across `ses-day1` and `ses-day2`), `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, and `README.md`.
- `derivatives/neuralreport/`: 4-file automated quality-control summary (`README.md`, `dataset_description.json`, `report.html`, and `summary.json`) for the 31 recordings.

## Ethics

The study was approved by the Ethics Review Committee of the Faculty of Design, Kyushu University (approval no. 598-1), and written informed consent was obtained from all participants.
