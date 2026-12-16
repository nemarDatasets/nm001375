[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001375-blue)](https://doi.org/10.82901/nemar.nm001375)

# The Neural Basis of Attentional Selection in Goal-Directed Memory Retrieval

## What this dataset is

Raw continuous scalp EEG BIDS dataset (`DatasetType: "raw"`) from 30 healthy adult participants performing a three-phase episodic long-term memory (eLTM) retrieval experiment investigating attentional selection during goal-directed memory retrieval. This deposit contains 31 BrainVision EEG recordings (`.vhdr`/`.vmrk`/`.eeg`, `60.52 h` total measured from recording headers) across tasks `tag1` (14 recordings), `tag2` (15 recordings), `tag11` (1 split-part recording), and `tag12` (1 split-part recording).

## Source and upstream citation

- Upstream dataset title: `The Neural Basis of Attentional Selection in Goal-Directed Memory Retrieval`
- Pinned source release: Sabo, Melinda; Wascher, Edmund; Schneider, Daniel (2024). Zenodo, record `13384668` (published `2024-09-09`), https://doi.org/10.5281/zenodo.13384668 (`https://zenodo.org/records/13384668`).
- Registered licence: `CC-BY-SA-4.0` (DataCite rights for `10.5281/zenodo.13384668` include Creative Commons Attribution Share Alike 4.0 International; distributed here under `CC-BY-SA-4.0`, covering the BIDS recordings and `derivatives/neuralreport/`).
- Associated publication: Sabo, M., Wascher, E., & Schneider, D. (2024). Neural basis of attentional selection in goal-directed memory retrieval. *Scientific Reports*, 14, 20937. https://doi.org/10.1038/s41598-024-71691-x

## Participants, recordings, and hardware

- Participants: 30 (`sub-03` to `sub-34`, with 30 distinct participant directories matching `participants.tsv`). As reported in *Scientific Reports* (`10.1038/s41598-024-71691-x`), 32 participants were initially recruited and 2 were excluded for misunderstanding the German task instructions, yielding the final published cohort of 30 participants (`age 18-29 years`). `participants.tsv` lists participant labels only.
- Recordings: 31 continuous BrainVision recordings (`60.52 h` total). Twenty-nine participants have a single session file (`task-tag1` or `task-tag2`, corresponding to counterbalanced task versions), and one participant has two split recording parts (`task-tag11` and `task-tag12`).
- Acquisition hardware and channels: Recorded at `1000 Hz` using a 64-channel passive Ag/AgCl cap (extended 10-20 montage) with a **NeurOne Tesla** AC amplifier (**Bittium Biosignals Ltd**, Kuopio, Finland), online low-pass filtered at `250 Hz` during acquisition with `FCz` as online reference and `AFz` as ground. Each recording contains 68 channels: 64 scalp `EEG` channels (`uV`) and 4 auxiliary response-key `MISC` channels (`key1`-`key4`).

## What was converted and what was omitted

- Converted: All 31 BrainVision recording triplets (`.vhdr`, `.vmrk`, `.eeg`) inside upstream `RAW_EEG.zip`, organized into BIDS with sidecar JSON/TSV metadata, `events.tsv` extracted from BrainVision markers, and a 4-file `derivatives/neuralreport/` QC summary. No offline filtering, resampling, or re-referencing was applied during BIDS packaging.
- Omitted: The upstream `RAW_EEG.zip` archive wrapper and `behav.zip` (behavioral summary tables) are omitted and remain available at https://zenodo.org/records/13384668.

## Ethics

`EthicsApprovals` quotes *Scientific Reports* (`10.1038/s41598-024-71691-x`, Methods) verbatim:
"The study was conducted in accordance with the Declaration of Helsinki and was authorized by the ethics committee of the Leibniz Research Centre for Working Environment and Human Factors (Dortmund, Germany)."
