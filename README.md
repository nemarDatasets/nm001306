# Right-leg surface EMG data with event and quality markers for daily life locomotion activities (EMG-only subset)

## Overview

Continuous 1000 Hz 8-channel right-leg wireless surface electromyography (sEMG; Cometa Pico sensors with Cometa Wave Plus receiver synchronized via Vicon Lock Lab) across 23 daily-life locomotion activities (`task-locomotion`, `run-01`–`run-05`: level walking at multiple speeds, jogging, backward/circular/side-stepping gait, spot turns, standing, sitting, sit-to-stand/stand-to-sit, squats, calf raises, seated flexion-extension, stair ascent/descent, 10° ramp ascent/descent, carried-weight and obstacle disturbances, and smooth multi-activity transitions) plus 4 isometric maximum voluntary contraction calibration trials (`task-mvc`, `run-01`–`run-04`) from 19 healthy young adults (`sub-01`–`sub-16`, `sub-18`–`sub-20`), converted to 24-bit BIDS-EMG (`*.bdf`, `DatasetType = "raw"`) from the multimodal Figshare Plus release *Kinematic, kinetic, EMG and pressure data for daily life locomotion activities* (`DOI: 10.25452/figshare.plus.30294658.v2`, Version 2, `CC0-1.0`; Baetens et al., 2026, *Scientific Data*). This NEMAR deposit distributes only the right-leg surface EMG subset with synchronized experimenter event and quality/error markers (156 BDF recordings, 22.97 hours, 8,554 events across 80 locomotion runs); kinematics, kinetics, and plantar pressure modalities remain upstream at `https://doi.org/10.25452/figshare.plus.30294658.v2`.

## Subset Scope and Repository Provenance

This NEMAR BIDS-EMG release converts the unsegmented continuous 1000 Hz raw sEMG recordings (`Recording1_EMG.csv`–`Recording5_EMG.csv` and `MVC_*.csv` inside each subject's raw `Session*.zip` archive, together with synchronized experimenter remote segmentation/error pulses from `Recording1_Buttons.csv`–`Recording5_Buttons.csv` and participant anthropometrics from Table 2 of Baetens et al., 2026) across all 19 participants with valid EMG recordings (`sub-01`–`sub-16`, `sub-18`–`sub-20`). Per Baetens et al. (2026, *Data limitations*), `Subject 17` is omitted because all EMG channels were corrupted due to sensor interference during collection, and `Recordings 3`–`5` were not collected upstream for `Subjects 6, 9, 10, 12, and 15`. Co-registered non-EMG optical motion-capture trajectories/videos (`*.x2d`, `*.c3d`, `*_AllTraj.csv`, `*_ModelOutputs.csv`), force-plate and pressure-insole files, pre-segmented `Session*_Proc_Ref` / `Session*_Proc_Trn` copies, 100 Hz feature tables (`training_data_subj*.csv`, `test_data_subj*.csv`), reference trajectory plots/tables, and `.docx`/`.xlsx` notes are omitted so this repository contains strictly continuous raw BIDS-EMG recordings (`DatasetType = "raw"`).

## Repository inventory

- **Subjects**: 19 (`sub-01`–`sub-16`, `sub-18`–`sub-20`)
- **Sessions**: 0; this dataset has no `ses-*` directory level
- **Recordings**: 156 `.bdf` recordings
- **Channels**: 8 channels per recording
- **Sampling rate**: 1000 Hz
- **Total duration**: 22.97 hours (22.9678 h)

## Directory layout

```text
LICENSE
README.md
CHANGES
dataset_description.json
events.json
participants.tsv
participants.json
derivatives/neuralreport/
├── README.md
├── dataset_description.json
├── report.html
└── summary.json
sub-01/ ... sub-16/, sub-18/ ... sub-20/
├── emg/
│   ├── sub-*_task-locomotion_run-01_emg.bdf
│   ├── sub-*_task-locomotion_run-01_emg.json
│   ├── sub-*_task-locomotion_run-01_channels.tsv
│   ├── sub-*_task-locomotion_run-01_events.tsv
│   ├── sub-*_task-locomotion_run-02_emg.bdf
│   ├── sub-*_task-locomotion_run-02_emg.json
│   ├── sub-*_task-locomotion_run-02_channels.tsv
│   ├── sub-*_task-locomotion_run-02_events.tsv
│   ├── sub-*_task-locomotion_run-03..05_emg.bdf
│   ├── sub-*_task-locomotion_run-03..05_emg.json
│   ├── sub-*_task-locomotion_run-03..05_channels.tsv
│   ├── sub-*_task-locomotion_run-03..05_events.tsv
│   ├── sub-*_task-mvc_run-01..04_emg.bdf
│   ├── sub-*_task-mvc_run-01..04_emg.json
│   └── sub-*_task-mvc_run-01..04_channels.tsv
└── sub-*_scans.tsv
```

The `run-03`–`run-05` locomotion files are present for `sub-01`–`sub-05`, `sub-07`–`sub-08`, `sub-11`, and `sub-13`–`sub-14`; they are absent for `sub-06`, `sub-09`, `sub-10`, `sub-12`, and `sub-15`, matching the source-data limitation described above. MVC runs have no events TSVs. The repository also contains the tracked support files `.bidsignore`, `.gitattributes`, `.gitignore`, and `.nemar/metadata.json`.

## Identifier screening note

The automated scanner reached its `annotations-budget` / `edf-headers-unread` limit for 76 of 156 BDF recordings because of dense experimenter marker annotations. These comprise 8,554 synchronized locomotion/error markers from `Recording*_Buttons.csv`; the markers use non-identifying numeric/task labels and contain no participant names or dates.

## Acquisition, Scaling, and Channel Details

- **Hardware & Sensor Placement**: Eight wireless bipolar Cometa Pico sEMG sensors (`1000 Hz`, physical sensor analog bandpass `10–1000 Hz` at `6 dB/octave`, `PowerLineFrequency = 50 Hz`, Brussels, Belgium) paired with disposable Kendall H124SG Ag/AgCl electrodes placed unilaterally on the right leg per SENIAM guidelines: `TA` (tibialis anterior), `GM` (gastrocnemius medialis), `GL` (gastrocnemius lateralis), `VM` (vastus medialis), `VL` (vastus lateralis), `RF` (rectus femoris), `ST` (semitendinosus), and `BF` (biceps femoris).
- **Amplitude Scaling**: Upstream Vicon Lock Lab analog CSV columns store the `1000 V/V` amplified Cometa Wave Plus BNC output in Volts (`±5 V` range); values were multiplied by `1e-3` to skin-referred SI Volts prior to 24-bit BDF export via `MNE-BIDS`, storing calibrated microvolts (`phys_dim = "uV"`, matching `units = "uV"` in `*_channels.tsv`).

## Ethics and Source Links

- **Ethics**: "Ethical approval for the data collection, processing and publication was granted by the medical ethics committee of the VUB (B.U.N. 143201941703, application 19–383). Each subject signed an informed consent form, agreeing to participate in the study. Participant consent explicitly included unrestricted public release of the shared files in an open-access repository." (`10.1038/s41597-026-08739-2`)
- **Upstream Dataset Citation**: Baetens, Robben; Turcksin, Tom; Loccufier, Mia; Chevalier, Amélie; Verstraten, Tom (2026). *Kinematic, kinetic, EMG and pressure data for daily life locomotion activities* (Version 2). Figshare Plus, `https://doi.org/10.25452/figshare.plus.30294658.v2` (`https://plus.figshare.com/articles/dataset/Kinematic_kinetic_EMG_and_pressure_data_for_daily_life_locomotion_activities/30294658/2`, `DOI: 10.25452/figshare.plus.30294658.v2`, `CC0-1.0`).
- **Companion Data Descriptor**: Baetens et al. (2026), *Scientific Data*, `https://doi.org/10.1038/s41597-026-08739-2`

## Derivatives

- `derivatives/neuralreport/`: Automated quality-control summary (`report.html` self-contained inline SVG, `summary.json`, `dataset_description.json`, `README.md`; 0 external image assets) generated by `nemar-digest neural-report` (`NeuralReport`).
