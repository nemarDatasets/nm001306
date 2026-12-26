[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001306-blue)](https://doi.org/10.82901/nemar.nm001306)

# Kinematic, kinetic, EMG and pressure data for daily life locomotion activities

This raw EMG-only subset contains continuous right-leg surface EMG and synchronized experimenter markers from the locomotion study by Baetens et al. The 156 BDF recordings cover 19 participants, with 80 locomotion runs and 76 maximum voluntary contraction (MVC) trials. Kinematics, kinetics and plantar pressure are available separately in the source release.

## Source

Baetens, R., Turcksin, T., Loccufier, M., Chevalier, A., & Verstraten, T. (2026). *Kinematic, kinetic, EMG and pressure data for daily life locomotion activities*. [Figshare Plus, Version 2](https://plus.figshare.com/articles/dataset/Kinematic_kinetic_EMG_and_pressure_data_for_daily_life_locomotion_activities/30294658/2). DOI [10.25452/figshare.plus.30294658.v2](https://doi.org/10.25452/figshare.plus.30294658.v2). License [CC0-1.0](LICENSE).

The [companion paper](https://doi.org/10.1038/s41597-026-08739-2) describes the protocol, participant measurements (Table 2) and data limitations.

## Conversion scope

The source study enrolled 20 people. Sensor interference corrupted all EMG channels for one participant, leaving 19 with usable EMG. Each contributed four MVC trials and the first two locomotion runs. Fourteen also contributed runs 03–05. The remaining five did not perform those runs.

The conversion used the raw session archives, specifically the continuous `Recording*_EMG.csv` and `MVC_*.csv` signals and synchronized `Recording*_Buttons.csv` pulses. Separate synchronization extracts, motion capture, force plates, insoles, processed segments, feature tables, reference trajectories and supplementary documents remain upstream.

## Recording inventory

There are 19 participant directories and no session directories. Each contains an `emg/` directory and a scans table. Each 24-bit BDF has an EMG JSON sidecar and a channels table. Only locomotion runs have events tables.

| Task | Run | Condition | Recordings |
| --- | --- | --- | ---: |
| locomotion | 01 | Level gait at different speeds and directions, turns, postural changes and seated exercises | 19 |
| locomotion | 02 | Stairs and ramps | 19 |
| locomotion | 03 | First sequence with added weight and a balance board | 14 |
| locomotion | 04 | Second sequence with added weight and a plank obstacle | 14 |
| locomotion | 05 | Continuous transitions between activities | 14 |
| mvc | 01 | Ankle dorsiflexion | 19 |
| mvc | 02 | Calf raise | 19 |
| mvc | 03 | Seated knee extension | 19 |
| mvc | 04 | Standing leg pull | 19 |

The 80 events tables contain 8,554 button pulses. The `value` column uses 1 for fine segment markers (5,926), 2 for rough segment markers (2,299) and 3 for error markers (329). See [events.json](events.json) for definitions.

## Acquisition and duration

Eight Cometa Pico bipolar sensors recorded the right tibialis anterior, medial and lateral gastrocnemius, vastus medialis and lateralis, rectus femoris, semitendinosus and biceps femoris. The Cometa Wave Plus receiver was synchronized via Vicon Lock Lab. Each recording contains 8 EMG channels sampled at 1000 Hz, retained at 1000 Hz in BDF. The conversion divided the amplified voltage by 1000 to recover skin-referred volts. Channel tables report microvolts (`uV`).

The 156 `RecordingDuration` values sum to 22.9453 hours. They measure elapsed time through the last sample. Each BDF ends on a whole-second boundary, for 22.9678 hours in total (22.97 hours rounded). Exclude end padding marked `BAD_ACQ_SKIP` when analyzing the signals.

## Known signal limitations

The source release includes experiment notes for each participant and a trial-level metadata table. Their EMG remarks for the converted participants are listed here and repeated in the `status_description` column of the affected channels tables.

- **sub-14, locomotion run 02.** Some EMG sensors seem to have come loose, and the data authors do not recommend using the EMG from this recording. The notes do not say which sensors, so all 8 channels are marked `bad`.
- **sub-11, all recordings.** Sensor 4 (vastus medialis) was a bit loose and sensor 8 (biceps femoris) was positioned a bit too laterally. The authors did not advise against using these data, so the channels stay `good` with the remark attached.
- **sub-13 and sub-16, all recordings.** The skin under sensors 4–8 (vastus medialis, vastus lateralis, rectus femoris, semitendinosus and biceps femoris) was not shaved. These channels also stay `good` with the remark attached.

One further problem is visible in the signals but not mentioned in those notes. The rectus femoris channel of sub-11 carries persistent high-amplitude 50 Hz and low-frequency noise in locomotion runs 03 and 04, and is marked `bad` in both.

All signals are kept as recorded. `good` means that no exclusion was advised upstream and no such fault was marked here. It is not a guarantee that a channel is free of artifacts.

## Ethics

The [Figshare Plus v2 record](https://doi.org/10.25452/figshare.plus.30294658.v2) states

> The medical ethics committee of Vrije Universiteit Brussel (VUB) approved the study and all participants signed an informed consent form declaring their data can be published in an open-access repository.

## Quality control

[NeuralReport](derivatives/neuralreport/report.html) summarizes the recordings. Its machine-readable results are in [summary.json](derivatives/neuralreport/summary.json).
