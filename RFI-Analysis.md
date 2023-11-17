### Introduction

Here the output products of `RFIinder` are shown. These plots can be used to analyse the Radio Frequency Interference (RFI) affecting an observations over each baseline and spectral channel. 

- The main capability of `RFInder` is to sort the visibilities of an observation of a radio interferometer on by baseline, frequency and time, with the baselines sorted by length. This allows to show the amount of flagged visibilities for each baseline and frequency channel and study the dependence of RFI by the length of the baseline detecting that signal. 

***

### `RFInder` operating modes & 2D plots

`RFInder` has two main operating modes. The first (**rfi_clip**), is used to investigate the presence of RFI in an observation, the latter (**use_flags**) is used to investigate the amount of visibilities flagged by previously run strategy (e.g. manual flagging, [AOflagger](https://sourceforge.net/p/aoflagger/wiki/Home/) output).

- `RFInder_mode = rfi_clip` loads the `DATA` column of an observation, i.e. the visibilities. For each baseline, the r.m.s. is measured in a RFI free frequency interval selected by the user. `RFInder` considers as RFI considered as RFI all signal that has amplitude > (threshold x r.m.s). The threshold is selected by the user (in the Figures below, `rms-clip: 5`). For each baseline, the percentage of visibilities that are RFI is recorded. This, considered as RFI signal, is plotted with the baselines ordered by length, as shown in the Figure below.

![Time_2Dplot_movie](https://github.com/caracal-pipeline/RFInder/assets/16665629/6469dcf0-62fc-4203-91b1-3b3ff24f8d51)

- `RFInder_mode = use_flags` loads the `FLAG` column of an observation and for each baseline determines the % of flagged visibilities per spectral channel. Baselines are then ordered by lenght. The Figure below shows an example of the flags of an AOflagger strategy of the MeerKAT observation shown in the Figure above
     
![Time_2Dplot_movie](https://github.com/caracal-pipeline/RFInder/assets/16665629/d21357de-d517-44b0-9304-6413b4169dd1)

This options are activated in `rfinder_default.yml` by setting `rfi_mode` to `rfi_clip/use_flags`, respectively. 

***
### `RFInder` 1D plots

The same information shown in the 2D plots shown above can be shown also in 1D, where one can determine the % of RFI/flagged visibilities per spectral channel for all baselines. Or selecting only baselines below/above a certain length.

![TimeChunks_1D_flags](https://github.com/caracal-pipeline/RFInder/assets/16665629/b90c0375-95df-4c8a-b5c9-ca672028de8e)

Assuming that the output data-cubes will be produced with natural weighting, `RFInder` estimates the noise per spectral channel given the RFI/flags present in the observation. This option is available for both the [Apertif](https://www.astron.nl/astronomy-group/apertif/apertif) and the [MeerKAT](https://www.ska.ac.za/science-engineering/meerkat/) telescopes ($T_{sys}/{\rm eff (K)} = 93$ and $30$, respectively.)

***
### `RFInder` Altitude/Azimuth plots

Dividing an observation in smaller time subsets `RFInder` analyses the variation of RFI/flags with the Altitude and Azimuth of the target of the observation. This can be done on spectral windows of width given by the user.

- The `time_step` option specifies the lenght of the subsets in minutes. 
- The `spw_width` parameter specifies the width of the subspectral windows in MHz.
   - INSERT FIGURE HERE

***
### RFInder listobs

While running, `RFInder` prints to terminal useful information about the `.MS` file similarly to CASA's `listobs`:

   - Field Analysed
   - Antenna used and baselines
   - Spectral window and channel width
   - Start and end time of the observation
   - Thermal noise per channel (assuming natural weighting)

An example of the output is shown below:

```
INFO:rfi:	 ... Field, Antenna & Bandwidth Info ...
INFO:rfi:	         Field with name NGC315 (Field ID = 0)
INFO:rfi:	         Total number of antennas:	12
INFO:rfi:	         Antenna names:		[ 0  1  2  3  4  5  6  7  8  9 10 11]
INFO:rfi:	         Channel Width [kHz]:	12.20703125
INFO:rfi:	         Start         [GHz]:	1.249609375
INFO:rfi:	         End           [GHz]:	1.44959716797

INFO:rfinder_stats:	 ... Baseline info ... 
INFO:rfinder_stats:	     Maximum baseline length     m = 2412.0
INFO:rfinder_stats:          Minimum baseline length     m = 36.0
INFO:rfinder_stats:    	     Total number of baselines     = 66.0
INFO:rfinder_stats:	     Number of baselines < 200 m = 12
INFO:rfinder_stats:          Number of baselines > 200 m = 54

INFO:rfinder_stats:	 ... Observing time Info ... 
INFO:rfinder_stats:	     Start date: 18Sep07:19:39:25
INFO:rfinder_stats:	     End date  : 18Sep08:07:09:05 

INFO:rfinder_stats:	 ... Altitude/Azimuth info ... 
INFO:rfinder_stats:          Altitude = [25.89756116] deg
INFO:rfinder_stats:          Azimuth = [73.02250305] deg

INFO:rfinder_stats:	 ... Noise info ... 
INFO:rfinder_stats:  	 Assumptions on wsrt telescope ...
INFO:rfinder_stats:	     Dish diameter = 25.0 m
INFO:rfinder_stats:	     ... and SEFD = 523.131552 Jy
INFO:rfinder_stats:          ... and Tsys = 93.0 K
INFO:rfinder_stats:	 Properties of observation
INFO:rfinder_stats:	     Total number of baselines = 66.0
INFO:rfinder_stats:	     Total number of channels = 16384
INFO:rfinder_stats:	     Observing time on source = 11.50293 h (2 polarisations)

INFO:rfinder_stats:	 Stokes I natural r.m.s. = 1.432e+00 mJy/b 

```

***
### `RFInder` gifs

If the options `1d/2d/altaz_gif` of the parameter file are activated, `RFInder` can produce short movies of the output plots. In particular, a `.gif` movie of the 2D plots of each time chunk:
    
- INSERT GIFS

- `.gif` movies of the 1D plots of each time chunk
    
    - INSERT GIFS

- `.gif` movies of the Altitude/Azimuth plots of each sub-spectral window
    
    - INSERT GIFS


