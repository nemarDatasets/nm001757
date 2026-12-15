# MEG Kyushu (Motomura et al., 2024)

- Title (repository metadata): MEG Kyushu
- Source: Figshare DOI 10.6084/m9.figshare.27116590.v1

MEG Kyushu (DREAM Set ID 20) - raw MEG+EEG+EOG NREM awakenings, 1 subject 31 recordings.

Source: Figshare 10.6084/m9.figshare.27116590.v1 v1 https://figshare.com/articles/dataset/MEG_Kyushu/27116590/1 verbatim title MEG Kyushu
Authors: Yuki Motomura, Hiroshige Takeichi, Mochine Ishii, Takashi Tsutsumi, Yuri Kawabata, Naoko Takahashi, Shota Hosogai, Hiroshi Shigeto, Chihiro Hiramatsu
License CC-BY-4.0 per DREAM CC-BY-4.0 statement.

31 recordings scanned: 9 on day1, 22 on day2, each 60s (some shorter) NREM N1/N2.
Modality MEG 306ch (Elekta Neuromag magnetometers T, gradiometers T/m) + EEG 3ch Fz Cz Pz + EOG 2ch recorded at 1000Hz, stored EDF.
Single subject sub-01 age 24 male healthy per Records.csv.
ChannelLocation CSVs extracted from original FIFF after Maxfilter v2.2, not shipped but referenced upstream.
List of questions docx interview questions omitted as document (quarantined git rm).

Task provenance: NREM sleep per ExperimentalDescription procedure (nap ~7pm, theta / vertex sharp wake, interview 3min). Sessions day1/day2 from filename, runs 01..
Ethics: Exact quote >The study was approved by the Ethics Review Committee of the Faculty of Design, Kyushu University (approval no. 598-1), and written informed consent was obtained from all participants.< from ExperimentalDescription.txt.

Participants upstream 1, tree 1 equal.
Channel reconciliation upstream 311 per file (306 MEG +3 EEG +2 EOG), BIDS channels.tsv same, distinct MD5 31 unique.
Recording hours header-measured 0.490277h sum of EDF durations via mne (60s each, some 33-56s).
