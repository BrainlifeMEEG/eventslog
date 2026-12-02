<h1 align="center">Show events in file</h1>

<p align="center">
  Detects events in the stim channel of continuous MEG/EEG data with mne.find_events and writes them to a BIDS events.tsv with a plot and an MNE report.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.735"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.735-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Detects events in the stim channel of continuous MEG/EEG data with mne.find_events and writes them to a BIDS events.tsv with a plot and an MNE report.**

Loads a continuous `.fif` recording, runs [`mne.find_events`](https://mne.tools/stable/generated/mne.find_events.html) with the configured options (stim channel, onset/offset, minimum duration, mask and so on) and saves the events as a BIDS-compliant `events.tsv`. The events are also plotted with `mne.viz.plot_events` (`events.png`, used as the product thumbnail) and added to an MNE HTML report. Use it to inspect triggers before epoching. It needs a recording that contains a stim channel.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meg/fif-override` · `generic/image/png` · `report/html` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 1 CPU · 0.17 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.735](https://doi.org/10.25663/brainlife.app.735) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording in which to detect events. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meg/fif-override` (tag `events`) | BIDS `events.tsv` with the detected events. |
| `out_figs` | `generic/image/png` | Plot of the detected events (`events.png`). |
| `out_report` | `report/html` | MNE HTML report with the detected events (`report.html`). |

<details>
<summary><b>Parameters</b> (10)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `stim_channel` | string | `None` | Name of the stim channel (or channels) affected by triggers. If blank, MNE uses the config variables `MNE_STIM_CHANNEL`, `MNE_STIM_CHANNEL_1`, ... if set, then `STI 014` if present, then the first channel of type `stim`. |
| `output` | enum | `onset` | `onset`, `offset` or `step`: report when events start, when they end, or both. |
| `consecutive` | boolean or `increasing` | `increasing` | `True`: count a change of the stim value without a return to zero as a new event. `False`: report only changes from/to zero. `increasing`: report adjacent events only when the second event code is greater than the first. |
| `min_duration` | number | `0` | Minimum duration (in seconds) of a change in the stim channel for it to count as an event. |
| `shortest_event` | number | `2` | Minimum number of samples an event must last; MNE raises an error if shorter events are found. |
| `mask` | number | `None` | Value of the digital mask applied to the stim channel values. Blank: no masking. `0` with `mask_type` `and` masks every value, so no event is found. |
| `uint_cast` | boolean | `false` | Cast the stim channel data to `uint16`, which fixes a bug with `STI101`/`STI014` in Neuromag setups that use channel `STI016`. |
| `mask_type` | enum | `and` | `and` or `not_and`: type of operation between the mask and the trigger. `and` is the MNE-C masking behaviour. |
| `initial_event` | boolean | `false` | Create an event if the stim channel has a non-zero value at its first sample (an event at t = 0 s). |
| `verbose` | boolean, string or number | `None` | Verbosity of the MNE logging while the events are detected. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

1. Open the App at [doi.org/10.25663/brainlife.app.735](https://doi.org/10.25663/brainlife.app.735).
2. Select the continuous raw MEG/EEG data (`neuro/meeg/mne/raw`) as the `mne` input.
3. Set `stim_channel` if the recording has several stim channels (blank lets MNE choose one), and adjust the other `find_events` options if needed.
4. Press **Execute**.
5. The App saves the BIDS `events.tsv` (`neuro/meg/fif-override`, tag `events`) to the project. It also writes the events plot (`out_figs/events.png`, shown as the process thumbnail through `product.json`) and the HTML report (`out_report/report.html`).

### Locally

Needs Singularity/Apptainer, which runs the `brainlifemeeg/mne:1.12.1` image named in `main`.

1. Clone the App with its `brainlife_utils` submodule:
   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/eventslog.git
   cd eventslog
   ```
2. Create `config.json` with the input key and the parameters (blank values are read as `None`; see Configuration Parameters):
   ```json
   {
     "mne": "/path/to/sub-01_task-example_raw.fif",
     "stim_channel": "STI101",
     "output": "onset",
     "consecutive": "increasing",
     "min_duration": 0,
     "shortest_event": 2,
     "mask": "",
     "uint_cast": false,
     "mask_type": "and",
     "initial_event": false,
     "verbose": ""
   }
   ```
3. Run it:
   ```bash
   bash main
   ```
   The outputs are written to `out_dir/`, `out_figs/`, `out_report/` and `product.json` in the current directory.

With MNE-Python and `mne-bids` installed in your own environment, `python3 main.py` runs the same script directly.

## Configuration Parameters

The input `mne` is described under Inputs above. Every other key in `config.json` is passed unchanged to `mne.find_events`, so a key that is absent takes MNE's own default (the Default column). Blank values in `config.json` are read as `None`: this is accepted for `stim_channel`, `mask` and `verbose`, behaves as `false` for `uint_cast` and `initial_event` (and for `consecutive`, where it is not the same as `increasing`), and makes MNE raise an error for `output`, `min_duration`, `shortest_event` and `mask_type`. Use JSON booleans (`false`), not the string `"False"`, which is truthy.

| key | type | default | description |
|---|---|---|---|
| `stim_channel` | string | `None` | Name of the stim channel (or channels) affected by triggers. If `None`, the config variables `MNE_STIM_CHANNEL`, `MNE_STIM_CHANNEL_1`, `MNE_STIM_CHANNEL_2`, etc. are read. If these are not found, it falls back to `STI 014` if present, then to the first channel of type `stim`, if present. If multiple channels are provided then the returned events are the union of all the events extracted from individual stim channels. |
| `output` | enum | `onset` | `onset`, `offset` or `step`: whether to report when events start, when events end, or both. |
| `consecutive` | boolean or `increasing` | `increasing` | If `True`, consider instances where the value of the events channel changes without first returning to zero as multiple events. If `False`, report only instances where the value of the events channel changes from/to zero. If `increasing`, report adjacent events only when the second event code is greater than the first. |
| `min_duration` | number | `0` | The minimum duration of a change in the events channel required to consider it as an event (in seconds). |
| `shortest_event` | number | `2` | Minimum number of samples an event must last. If events shorter than this are found, an exception is raised. |
| `mask` | number | `None` | The value of the digital mask to apply to the stim channel values. If `None`, no masking is performed. With `mask_type` `and`, a mask of `0` zeroes every value, so no event is found. |
| `uint_cast` | boolean | `false` | If `true`, do a cast to `uint16` on the channel data. This can be used to fix a bug with `STI101` and `STI014` in Neuromag acquisition setups that use channel `STI016` (channel 16 turns data into e.g. -32768), similar to `mne_fix_stim14 --32` in MNE-C. |
| `mask_type` | enum | `and` | `and` or `not_and`: the type of operation between the mask and the trigger. `and` is the MNE-C masking behaviour. |
| `initial_event` | boolean | `false` | If `true`, an event is created if the stim channel has a value different from 0 as its first sample. Useful if an event at t = 0 s is present. |
| `verbose` | boolean, string or number | `None` | Controls the verbosity of the MNE logging output when detecting events. |

## Technical Details

This App uses the `mne.find_events` function from the MNE-Python library to detect events.

- The detected events are written with the `mne-bids` events-table writer to `out_dir/events.tsv`, with a duration of 0 s for every event.
- The events are plotted with `mne.viz.plot_events` (`out_figs/events.png`) and added to an `mne.Report` (`out_report/report.html`) with `Report.add_events`.
- `product.json` carries the events plot as the thumbnail shown on brainlife.io.

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Show events in file. brainlife.io App. [doi:10.25663/brainlife.app.735](https://doi.org/10.25663/brainlife.app.735)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)
- Kamilya Salibayeva (https://github.com/KSalibay)
- Guiomar Niso (https://github.com/guiomar)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
