[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001500-blue)](https://doi.org/10.82901/nemar.nm001500)

# Data from Intracortical recordings in human lateral occipital complex support the biased-competition model of spatial attention

Intracortical recordings with Utah microelectrode arrays implanted in the human lateral occipital complex (LOC), released on figshare by Michaël Vanhoyland as "Data from Intracortical recordings in human lateral occipital complex support the biased-competition model of spatial attention" (doi:10.6084/m9.figshare.32293278.v2, CC BY 4.0). Release description: "This dataset contains the raw multi-unit recordings obtained from lateral occipital cortex in humans while patients performed an attention experiment. .ns2 contains LFP sampled at 1000 Hz; .nev contains the spike-events sampled at -3SD of the signal; .log contains the log file".

## At a glance

- **Participants**: 2 (`sub-01`, `sub-02`), no sessions (`ses-*` folders are not used).
- **Modality & format**: iEEG (`ieeg/`), 8 BrainVision recordings (`.vhdr`/`.vmrk`/`.eeg`, `INT_16`), total duration 2.63 h (157.9 min).
- **Sampling rate**: 1000 Hz across all 8 recordings (all are `acq-<array>lfp` 1 kS/s LFP streams converted from Blackrock `.ns2`; no 30 kS/s `.ns6` recordings are present in this dataset).
- **Channels**: 99 channels per recording (96 `SEEG` Utah-array electrodes + 3 `ADC` analog input channels).
- **Tasks**: 6 task labels (`attention`, `attentioncontrol`, `attentionguitarleft`, `attentionguitarright`, `attentionkeyboardleft`, `attentionkeyboardright`).

## Content (8 recordings, 2.63 h, 2 participants)

Each Blackrock `.ns2` LFP file is repackaged as one BrainVision recording (`INT_16`, value = count × resolution from the NSx extended header, so every sample is the original A/D count; `acq-<array>lfp` = 1 kS/s `.ns2` LFP stream). Channel names are the NSx labels prefixed by the array (`A1chan1..96`, `A2elec1..96`, `A3elec1..96`: the 96 array electrodes, typed `SEEG` because BIDS has no type for penetrating microelectrodes; `A1ainp2..4`, `A2ainp2..4`, `A3ainp2..4`: 3 analog inputs, typed `ADC`, in mV).

- `sub-01_task-attentionguitarleft_acq-A1lfp`: converted from `A1_attention_guitar_left.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 17.0 min (1022.2 s)
- `sub-01_task-attentionguitarright_acq-A1lfp`: converted from `A1_attention_guitar_right.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 19.1 min (1148.6 s)
- `sub-01_task-attentionkeyboardleft_acq-A1lfp`: converted from `A1_attention_keyboard_left.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 15.0 min (901.1 s)
- `sub-01_task-attentionkeyboardright_acq-A1lfp`: converted from `A1_attention_keyboard_right.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 16.1 min (963.6 s)
- `sub-02_task-attention_acq-A2lfp`: converted from `A2_attention.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 35.2 min (2111.1 s)
- `sub-02_task-attentioncontrol_acq-A2lfp`: converted from `A2_attention_control_task.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 10.2 min (609.7 s)
- `sub-02_task-attention_acq-A3lfp`: converted from `A3_attention.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 35.0 min (2102.4 s)
- `sub-02_task-attentioncontrol_acq-A3lfp`: converted from `A3_attention_control_task.ns2` (1 kS/s, NSx 2.3), 99 ch (96 SEEG, 3 ADC), 1000 Hz, 10.2 min (613.9 s)

Participants are defined from the array labels and the NSx time origins: `sub-01` = array A1 (recorded October 2021); `sub-02` = arrays A2 and A3 (recorded simultaneously, February 2022; two Utah arrays in the same patient). The source release does not state patient demographics (`age` and `sex` are `n/a` in `participants.tsv`). Because A1 (`sub-01`) and A2/A3 (`sub-02`) have NSx time origins in different years (2021 and 2022), they are kept as two participants.

## Localisation

All arrays are in the lateral occipital complex (release title/description). No coordinates are released; `electrodes.tsv` lists the array electrodes with `n/a` coordinates and the array label as `group`.

## Photodiode channel and events

In the four A1 runs of `sub-01`, the analog input `A1ainp2` carries the photodiode signal (checked against the upstream `nx3k` task-log `PhotoEvents` timestamps within 0.6 ms: `attentionkeyboardleft` 3153/3153, `attentionkeyboardright` 3399/3399, `attentionguitarleft` 3533/3533, `attentionguitarright` 3837/3837). Trial events are not parsed into `events.tsv` because the upstream task-log format is undocumented; use `A1ainp2` for stimulus timing.

## Conversion and files not bundled in this release

- Converted to BIDS iEEG (`DatasetType`: `raw`) from the 8 upstream Blackrock `.ns2` (1000 Hz LFP) files into lossless BrainVision `INT_16` using `o5c_B_conv_nsx.py`. Recording dates in headers and `scans.tsv` have the day set to `01` (retaining year, month, and time of day).
- Automated quality-control summaries are provided under `derivatives/neuralreport/`.

## Citation and contact

Michaël Vanhoyland. "Data from Intracortical recordings in human lateral occipital complex support the biased-competition model of spatial attention". https://doi.org/10.6084/m9.figshare.32293278.v2 (also at https://figshare.com/articles/dataset/32293278). This deposit is a BIDS conversion of that release.

## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0 (matching the CC-BY-4.0 licence stated by Figshare 32293278 v2).
- Ethics approvals recorded in `dataset_description.json`: Collected under the source study's approval; the figshare record does not state the committee (see the article associated with the record).
