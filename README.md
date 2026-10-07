[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000254-blue)](https://doi.org/10.82901/nemar.nm000254)

This dataset is comprised of neuroimaging data collected at the Nathan Kline Institute (NKI). The dataset represents simultaneously collected electroencephalography (EEG) and function magnetic resonance imaging (fMRI) recordings obtained from 22 individuals between the ages of 23 and 51 years-old. EEG data contains 64-channel EEG recordings using a customized Brain Products BrainCapMR consisting of 61 cortical channels, two EOG channels placed below (channel 63) and above (channel 64) the left eye, and one ECG channel (channel 32) placed on the back. This dataset also contains eye tracking and physiological recordings. Eye tracking recordings were collected inside the scanner using EyeLink 1000 (SR Research Ltd.) with eye position and pupil dilation were recorded using an infrared based eye tracker. Physiological recordings were collected using BIOPAC MP150 (BIOPAC Systems, Inc.) using a respiratory transducer belt to monitor breathing. All individuals were consented in accordance and compliance with the Institutional Review Board (IRB) at NKI. Individuals provided demographic information and behavioral data. Behavioral data included participants filling out a survey on their last month of sleep (Pittsburgh Sleep Study), the amount of sleep they had the previous night, and their caffeine intake (if any) before the scan session. The primary goal of this study is to understand the neural underpinnings of brain function evaluating the correlation between electrical activity and hemodynamic fluctuations derived from neuroimaging data.

## Original dataset / data paper

This is the NATVIEW simultaneous EEG-fMRI naturalistic-viewing dataset. Please cite the
original data descriptor when using this dataset:

> Telesford, Q. K., Gonzalez-Moreira, E., Xu, T., Tian, Y., Colcombe, S. J., Cloud, J.,
> Russ, B. E., Falchier, A., Nentwich, M., Madsen, J., Parra, L. C., Schroeder, C. E.,
> Milham, M. P., & Franco, A. R. (2023). *An open-access dataset of naturalistic viewing
> using simultaneous EEG-fMRI.* **Scientific Data, 10, 554.**
> https://doi.org/10.1038/s41597-023-02458-8

- **DOI:** [10.1038/s41597-023-02458-8](https://doi.org/10.1038/s41597-023-02458-8)
- **Source / project:** Nathan Kline Institute (NKI) / Child Mind Institute — INDI,
  `s3://fcp-indi/data/Projects/natview_eegfmri`

Please credit the original creators (Telesford et al.) and cite the data paper above.

## Stimuli

Added 2026-10-08 (metadata only; no video is included). `stimuli/stimuli.tsv` lists the video of each movie task: the
`task` label (`dme`, `dmh`, `inscapes`, `tp`, `monkey1`, `monkey2`, `monkey5`), the source, and duration, frame rate, size,
frame count and SHA-256 of the presentation file, so you can check your own copy.

How to obtain the videos (third-party works; follow the rights holders' terms):
- `dme`, `dmh`, `inscapes`, `tp`: the authors' presentation files are in the NATVIEW video archive on INDI,
  https://fcp-indi.s3.amazonaws.com/data/Projects/NATVIEW/video.tar.gz (linked from the NATVIEW stimulus README; 4 AVI files,
  720 x 480, 29.97 fps).
- `monkey1`, `monkey2`: Movie1.avi and Movie2.avi of Russ & Leopold, Zenodo https://zenodo.org/records/4623809 (CC BY 4.0).
  The task-to-movie assignment follows the presentation script `natview_stimuli_video.m` and was confirmed in the data
  (pupil size vs. movie luminance: r = -0.50 for monkey1/Movie1, -0.54 for monkey2/Movie2).
- `monkey5`: Movie5.avi is not public (not in Zenodo 4623809, which holds Movie1-3, nor in the video archive).

Markers and timing (BrainVision `marker_code` in the `*_events.tsv` of the movie tasks):
- `S  1`: video start, 34-39 ms after the first scanner trigger `R128`. Every raw run in this dataset keeps it.
- `S  5`: every 60 display refreshes, i.e. every 1.0002 s (not every 60 video frames).
- `S 99`: end of playback, which is not the end of the film. For the 600-s films `S 99 - S 1` is 488-593 s, i.e. playback
  stopped 7-112 s before the film's end (`tp`: at most 254.3 s of 258.6 s). Do not assume the whole file was shown.
- The authors' preprocessed EEG on INDI (`preproc_data`, not part of this dataset) is not a continuous copy of these
  recordings: each run starts with an unlogged crop (about 8-10 s), and EEGLAB `boundary` events mark removed stretches
  (6-87 s per 300-s monkey run), whose logged durations are not always exact (e.g. sub-01 ses-01 dme run-01: 1.308 s more
  removed at 441 s than logged). 39/111 monkey and 64/161 film runs there lost `S  1`. To place stimulus time on that
  EEG, align each continuous stretch to these raw markers (`S  5` and `R128` match within 0.6 ms), not by the cumulative
  boundary durations.
