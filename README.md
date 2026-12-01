# BMEN-600-Project

## Team 3
Matthew Christoffersen  
Dylan Lam  
Yohan Min  
Perpetual Ogedegbe  

## Research question
In subacute stroke survivors (within five months of onset), is co-contraction of knee (VL–BF, VL–ST) and ankle (TA–GAS) muscle pairs during walking higher on the paretic leg than in age-matched able-bodied adults and than on the non-paretic leg, and does any difference remain once walking speed is accounted for?

## Contents
1. [Final report outputs](#final-report-outputs)
2. [Dataset and how to access it](#dataset-and-how-to-access-it)
3. [How to run the analysis](#how-to-run-the-analysis)
4. [Repository map](#repository-map)
5. [Data checks and known limits](#data-checks-and-known-limits)
6. [AI assistance](#ai-assistance)
7. [Midterm progress and plan](docs/midterm_progress_and_plan.md)

## Final report outputs
Every table and figure in the final report is made by a script in `src/`. Run the scripts in the order given in [How to run the analysis](#how-to-run-the-analysis).

| In the final report | Script | Output file(s) |
|---|---|---|
| Table 1: sample, EMG availability, sex, age and walking speed | `src/preliminary_check.py` | `results/tables/table1_sample_and_quality.csv` |
| Table 2: CCI by group and the differences used to answer the research question | `src/analysis_stats.py` | `results/tables/stats_primary.csv` (paretic and non-paretic vs age-matched), `stats_within_person.csv`, `stats_speed_matched.csv`, `stats_regression.csv` |
| Figure 1: CCI by group for each muscle pair | `src/make_figures.py` | `results/figures/fig3_cci_by_group.png` |
| Figure 2: CCI against walking speed | `src/make_figures.py` | `results/figures/fig5_cci_vs_speed.png` |
| Secondary outcomes (stance, swing, co-activation timing) | `src/analysis_stats.py` | `results/tables/stats_secondary.csv` |
| Sensitivity analyses | `src/analysis_stats.py` | `results/tables/stats_sensitivity.csv` |
| Leg-label check | `src/check_leg_labels.py` | `results/tables/leg_label_check.csv` |

**Graded version.** The commit ID of the version graded with the final report is given on the report's title page and in its Data and Code Availability statement. To run that exact version, clone the repository and run `git checkout <commit ID>`.

## Dataset and how to access it
`python src/download_data.py` downloads every file the analysis needs (about 9 GB) from Figshare. No account or permission is needed.

Van Criekinge et al., 2023, *Scientific Data*: "A full-body motion capture gait dataset of 138 able-bodied adults across the life span and 50 stroke survivors."  
Paper: https://doi.org/10.1038/s41597-023-02767-y  
Data (Figshare, CC0 licence): https://springernature.figshare.com/collections/A_full-body_motion_capture_gait_dataset_of_138_able-bodied_adults_across_the_life_span_and_50_stroke_survivors/6503791/1

### Participants
| Group | N | Ages | With EMG, as reported in the paper |
|---|---|---|---|
| Stroke survivors | 50 | 19–85 | 47 (missing: TVC11, TVC55, TVC57) |
| Able-bodied adults | 138 | 21–86 | 111 (missing: SUBJ23, 48, 54, 72, 85, SUBJ118–138) |

- Stroke participants were all within 5 months of stroke onset, with no previous stroke.
- Everyone walked over a 12 m walkway at a self-selected speed, without walking aids or orthoses.
- Three stroke participants (TVC48, TVC51, TVC54) held a physiotherapist's hand for minimal support.

### Muscles recorded (surface EMG, both legs)
| Region | Muscles |
|---|---|
| Thigh | rectus femoris (RF), vastus lateralis (VL), biceps femoris (BF), semitendinosus (ST) |
| Shank | tibialis anterior (TA), gastrocnemius (GAS) |
| Trunk | erector spinae (ERS) |

Pairs analysed: VL–BF and VL–ST (knee) and TA–GAS (ankle).

### Files
| File type | Stroke | Able-bodied | Contents |
|---|---|---|---|
| Excel (.xlsx) | 15 MB | 38 MB | Stride-normalized sagittal joint angles and EMG envelopes. The Figshare description lists GAS, RF, VL, BF, ST and ERS (no TA). |
| MATLAB (.mat) | 2.9 GB | 6.2 GB | Stride-normalized data for all 7 muscles (raw and normalized envelopes), gait events and anthropometrics |
| C3D (.zip) | 316 MB | 463 MB | Original recordings: unfiltered EMG, marker data, kinematics and kinetics |

### EMG processing already applied (Excel and MAT files)
- 10–300 Hz band-pass filter, rectification and a 50 ms moving average (linear envelope)
- Each stride time-normalized to 1001 samples
- Amplitude normalized to each participant's maximum per muscle across their strides (no MVC trials)

## How to run the analysis

Works on macOS, Windows, Linux or Google Colab with Python 3.10 or newer. Needs about 10 GB of free disk space.

```bash
pip install -r requirements.txt
python src/download_data.py        # ~9 GB from Figshare into data/raw/ (skips files you already have)
python src/build_participants.py   # -> data/metadata/participants.csv
python src/compute_outcomes.py     # -> results/tables/outcomes_per_leg.csv, strides_per_leg.csv
python src/preliminary_check.py    # -> report Table 1 (table1_*.csv), plus midterm table2_*.csv and fig1_*.png
python src/check_leg_labels.py     # -> results/tables/leg_label_check.csv (P/N leg-label check)
python src/analysis_stats.py       # -> report Table 2 and all statistics (results/tables/stats_*.csv)
python src/make_figures.py         # -> report Figures 1 and 2 (fig3_*.png, fig5_*.png), plus fig4_*.png
python src/gait_comparison.py      # optional: midterm Figure 2 only, not used in the final report
```
Every command except the last one is needed to reproduce the final report. Run the commands from the repository root. Once the data are downloaded, the full run takes a few minutes at most.

## Repository map
| Path | What it is |
|---|---|
| `src/download_data.py` | Downloads the two MAT files, their description and the paper's Supplementary Information |
| `src/load_data.py` | Reads EMG envelopes and toe-off events per participant leg from the MAT (HDF5) files |
| `src/build_participants.py` | One table of participants: age, sex, body size, stroke details, walking speed, EMG availability |
| `src/compute_outcomes.py` | Co-contraction index (whole stride, stance, swing), % of stride active, and % of stride both muscles of a pair are co-active (15/25/35% thresholds), averaged per leg |
| `src/preliminary_check.py` | Builds the analysis set and age-matching. Makes report Table 1 (sample and data quality), plus midterm Table 2 and midterm Figure 1 |
| `src/gait_comparison.py` | Midterm Figure 2 only (walking speed and stance phase). Not used in the final report |
| `src/check_leg_labels.py` | Data check: toe-off events vs toe markers, stance and swing knee flexion per leg |
| `src/analysis_stats.py` | **Primary result and report Table 2**: paretic and non-paretic legs vs age-matched (Mann-Whitney, Hodges-Lehmann, bootstrap CI, Holm); speed handled 3 ways (within person, speed-matched subset, regression); secondary outcomes; sensitivity checks |
| `src/make_figures.py` | Report Figure 1 (`fig3_cci_by_group.png`), report Figure 2 (`fig5_cci_vs_speed.png`) and an extra plot of every effect with its 95% CI (`fig4_effects_forest.png`) |
| `data/raw/` | Downloaded data (not in git; see `.gitignore`) |
| `data/metadata/participants.csv` | Output of `build_participants.py` |
| `docs/midterm_progress_and_plan.md` | October 2026 midterm notes and plan, kept for reference |
| `results/tables/` | Tables written by the scripts above (see [Final report outputs](#final-report-outputs)) |
| `results/figures/` | Figures |

## Data checks and known limits
- **TA is not in the Excel files**, so we use the MAT files (MATLAB v7.3 / HDF5, read with `h5py`).
- **Fewer participants have EMG than the paper reports.** MAT files: 44 of 50 stroke survivors have any EMG (paper: 47). TVC51, TVC53 and TVC54 have none, although Supplementary Table 4 lists EMG as recorded; TVC42 has no paretic-leg EMG. 109 of 138 able-bodied adults have EMG (paper: 111); SUBJ21, SUBJ74 and SUBJ84 are also empty. Raw and normalized fields are both empty for these participants.
- **Left TA is often missing in able-bodied adults** (usable in 59, vs 105 for right TA), so we average whichever legs are available.
- **Supplementary Table 1 is in a different order from the MAT files** from SUBJ15 onward. We take age, sex and body size from the MAT file (`sub_char`), and number able-bodied participants by their MAT position (SUBJn = `Sub(n)`), which matches Supplementary Table 5 and the paper's list of missing EMG.
- **Walking speed** is computed from centre-of-mass travel per stride in the MAT files. It agrees with Supplementary Table 5 (median difference 0.003 m/s); SUBJ116 has no centre-of-mass data, so its Table 5 speed is used.
- **Paretic side:** stroke data are already split into paretic (`Pside`) and non-paretic (`Nside`) legs; `sub_char.LesionLeft` gives the lesion side.
- **Speed overlap is small:** only 10 of 43 stroke survivors with paretic EMG walk at or above the slowest able-bodied adult (0.80 m/s).
- **Analysis set:** the 43 stroke survivors with paretic-leg EMG and the 104 able-bodied adults with EMG for all three muscle pairs. A leg needs at least 3 valid strides for a pair.
- **Leg labels** (`src/check_leg_labels.py`): Each leg's toe-off events match its own toe marker (median difference 0.8% of the stride for P, 1.3% for N), so the events belong to the right foot. **But the leg labelled "paretic" shows the usual non-paretic pattern:** it has the longer stance in 41 of 50 survivors and more swing knee flexion in 40 of 50 (both, 38 of 50). The lesion side in `sub_char` agrees with Supplementary Table 2, and the markers are stored in one mirrored frame, so the physical side can't be checked from the files. The P/N labels may be swapped; results are reported as labelled, with both legs compared to controls. The next step would be to ask the dataset authors.
- **EMG screening:** the dataset does not document outlier screening of the stroke EMG. This repository does not include participant-level plots of the envelopes or a check of the C3D files for the missing EMG.
- **EMG scaling:** envelopes are scaled to each person's own maximum, so the CCI describes the overlap of two muscles' activity, not muscle effort.

## AI assistance
An AI assistant (Claude, Anthropic) wrote the scripts in `src/`, ran them on the downloaded data under the team's direction, and edited this README. The final report's AI-Assisted Work statement lists every use and how the team checked the work.
