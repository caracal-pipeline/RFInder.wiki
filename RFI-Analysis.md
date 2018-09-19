### Introduction

Here the output products of `RFIinder` are shown. These plots can be used to analyse the Radio Frequency Interference (RFI) affecting an observations over each baseline and spectral channel. 

- The main capability of `RFInder` is to sort the visibilities of an observation of a radio interferometer on by baseline, frequency and time, with the baselines sorted by length. This allows to show the amount of flagged visibilities for each baseline and frequency channel and study the dependence of RFI by the length of the baseline detecting that signal. 

***

### `RFInder` operating modes

- `RFInder` has two main operating modes. The first (**rfi_clip**), is used to investigate the presence of RFI in an observation, the latter (**use_flags**) is used to investigate the amount of visibilities flagged by previously run strategy (e.g. manual flagging, [AOflagger](https://sourceforge.net/p/aoflagger/wiki/Home/) output) 

    - `RFInder_mode = rfi_clip` loads the `DATA` column of an observation, i.e. the visibilities. For each baseline, the r.m.s. is measured in a RFI free frequency interval selected by the user. `RFInder` considers as RFI considered as RFI all signal that has amplitude > (threshold x r.m.s). The threshold is selected by the user (= 5 in the Figures below). For each baseline, the percentage of visibilities that are RFI is recorded. This, considered as RFI signal, is plotted with the baselines ordered by length, as shown in the Figure below.

        - INSERT FIGURE HERE

   - `RFInder_mode = use_flags` loads the `FLAG` column of an observation and for each baseline determines the % of flagged visibilities per spectral channel. Baselines are then ordered by lenght. The Figure below shows an example of the flags of an AOflagger strategy of the MeerKAT observation shown in the Figure above
     
        - INSERT FIGURE HERE

This options are activated in `rfinder_default.yml` by setting `rfi_mode` to `rfi_clip/use_flags`, respectively. 

***
### `RFInder` 1D plots

The same information shown in the 2D plots shown above can be shown also in 1D, where one can determine the % of RFI/flagged visibilities per spectral channel for all baselines. 

- INSERT FIGURES HERE

Or selecting only baselines below/above a certain length.

- INSERT FIGURES HERE

Assuming that the output data-cubes will be produced with natural weighting, `RFInder` estimates the noise per spectral channel given the RFI/flags present in the observation. This option is available for both the [Apertif](https://www.astron.nl/astronomy-group/apertif/apertif) and the [MeerKAT](https://www.ska.ac.za/science-engineering/meerkat/) telescopes ($T_{sys}/{\rm eff (K)} = 93$ and $30$, respectively.)

***
### `RFInder` Altitude/Azimuth plots

Dividing an observation in smaller time subsets `RFInder` analyses the variation of RFI/flags with the Altitude and Azimuth of the target of the observation. This can be done on spectral windows of width given by the user.

- The `time_step` option specifies the lenght of the subsets in minutes. 
- The `time_width` parameter specifies the width of the subspectral windows in MHz.
   - INSERT FIGURE HERE

***
### RFInder listobs

- While running, `RFInder` prints to terminal useful information about the `.MS` file similarly to CASA's `listobs`:

   - Field Analysed
   - Antenna used and baselines
   - Spectral window and channel width
   - Start and end time of the observation
   - Thermal noise per channel (assuming natural weighting)

An example of the output is shown below:

```
sssssss
```

***
### `RFInder` gifs

- If the options `1d/2d/altaz_gif` of the parameter file are activated, `RFInder` can produce short movies of the output plots. In particular, a `.gif` movie of the 2D plots of each time chunk:
     - INSERT GIFS

- `.gif` movies of the 1D plots of each time chunk
     - INSERT GIFS

- `.gif` movies of the Altitude/Azimuth plots of each sub-spectral window
     - INSERT GIFS


