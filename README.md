# MEG Kyushu (Motomura et al., 2024)

## Overview

This BIDS dataset (`nm001757`) contains N/A recordings converted to BIDS format.
- **Authors**: Yuki Motomura, Hiroshige Takeichi, Mochine Ishii, Takashi Tsutsumi, Yuri Kawabata, Naoko Takahashi, Shota Hosogai, Hiroshi Shigeto, Chihiro Hiramatsu
- **License**: CC-BY-4.0
- **Source**: https://figshare.com/articles/dataset/MEG_Kyushu/27116590/1

## Dataset Summary (Verified from BIDS Files)

- **Participants**: 1 (`sub-*` directories)
- **Sessions**: 2
- **Recordings**: 31
- **Modalities / Data Types**: MEG
- **File Formats**: FIF (Elekta/Neuromag)
- **Tasks**: N/A
- **Channel Counts**: N/A
- **Sampling Rates**: N/A

## Organization

Data are organized in standard BIDS layout with per-subject directories (`sub-*`), modality subdirectories (`31 MEG FIF recordings in two sessions at 1000 Hz`), `participants.tsv`, `dataset_description.json`, and `CHANGES`.

## Protocol

Single-participant (`sub-01`) MEG nap and awakening protocol with 31 FIF recordings.

## Preprocessing (Derivative)

This dataset is a **derivative** release (`DatasetType: derivative`) containing preprocessed FIF recordings from Figshare v1 (`doi:10.6084/m9.figshare.27116590.v1`).
