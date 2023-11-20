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

![AltAz_movie](https://github.com/caracal-pipeline/RFInder/assets/16665629/89b2229d-5ac1-432f-bc23-0c419a185403)

***

### `RFInder` gifs

If the options `1d/2d/altaz_gif` of the parameter file are activated, `RFInder` can produce short movies of the output plots. In particular, a `.gif` movie of the 1D and 2D plots of each time chunk. A movie representing each sub-spectral window is generated for the Altitude/Azimuth plots.

***

### RFInder listobs

While running, `RFInder` prints to the terminal useful information about the `.MS` file similarly to CASA's `listobs`:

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

### RFInder flagsummary
If summary plotting is enabled (`plot_summary: enable: true`) the % flagged data per antenna, scan, frequency, and correlation for a field of interest are produced.
These also include a summary printout on the terminal or in the log.

```
INFO - rfinder_stats.py -
INFO - rfinder_stats.py - Flagged percentages per ant:
INFO - rfinder_stats.py -
INFO - rfinder_stats.py -                   0%       20%       40%       60%       80%       100%
INFO - rfinder_stats.py -                   |         |         |         |         |         |
INFO - rfinder_stats.py -  m001      78.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m002      77.1%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m000      76.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m003      100.0%  ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m004      76.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m006      78.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m005      76.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m008      77.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m007      77.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m009      75.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m010      77.2%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m011      77.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m013      78.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m014      77.3%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m012      75.5%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m016      76.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m015      79.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m017      75.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m018      75.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m019      76.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m020      83.2%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m021      77.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m022      75.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m024      75.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m025      99.3%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m023      77.3%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m026      77.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m027      78.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m029      76.2%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m028      75.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m031      87.6%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m030      75.6%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m033      67.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m032      76.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m035      79.5%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m036      75.3%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m034      76.1%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m040      76.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m038      75.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m041      77.1%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m039      77.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m042      76.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m043      74.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m044      67.5%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m045      66.1%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m047      76.2%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m048      64.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m046      63.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m049      64.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m050      66.1%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m054      71.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m051      69.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m053      68.5%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m055      68.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m056      65.7%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m057      66.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m059      64.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m060      64.8%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m058      64.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m061      65.4%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m062      64.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  m063      63.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -
WARNING - main.py -  ------ Plotting ant summary plots ------

INFO - rfinder_plots.py -  ------ Saving: results/rfi_q_summary011/plots/ant-summary.png ------

INFO - main.py - ------ Summary plot done ------

INFO - rfinder_stats.py -        ...  Observing time Info ...

INFO - rfinder_stats.py -
INFO - rfinder_stats.py - Flagged percentages per scan:
INFO - rfinder_stats.py -
INFO - rfinder_stats.py -                   0%       20%       40%       60%       80%       100%
INFO - rfinder_stats.py -                   |         |         |         |         |         |
INFO - rfinder_stats.py -  40        67.5%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  1         69.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  79        68.0%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  58        69.3%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  22        100.0%  ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -
WARNING - main.py -  ------ Plotting scan summary plots ------

INFO - rfinder_plots.py -  ------ Saving: results/rfi_q_summary011/plots/scan-summary.png ------

INFO - main.py - ------ Summary plot done ------

INFO - rfinder_stats.py -        ...  Observing time Info ...

INFO - rfinder_stats.py -
INFO - rfinder_stats.py - Flagged percentages per corr:
INFO - rfinder_stats.py -
INFO - rfinder_stats.py -                   0%       20%       40%       60%       80%       100%
INFO - rfinder_stats.py -                   |         |         |         |         |         |
INFO - rfinder_stats.py -  YY        74.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  YX        74.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  XY        74.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -  XX        74.9%   ∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎∎
INFO - rfinder_stats.py -
WARNING - main.py -  ------ Plotting corr summary plots ------

INFO - rfinder_plots.py -  ------ Saving: results/rfi_q_summary011/plots/corr-summary.png ------

INFO - main.py - ------ Summary plot done ------

INFO - rfinder_files.py - ---- Html summary report done ----

INFO - main.py - ------ cleaning up ------

WARNING - main.py - ------ End of RFInder ------


WARNING - main.py -     +------+
          Done
        +------+
```
![ant-summary](https://github.com/caracal-pipeline/RFInder/assets/16665629/ded00198-9c39-4fa2-9584-326d98afafc4)|![scan-summary](https://github.com/caracal-pipeline/RFInder/assets/16665629/160393ea-9d75-4e46-9046-2dcd656fb948)|![corr-summary](https://github.com/caracal-pipeline/RFInder/assets/16665629/b7163542-220b-4d9c-8d4b-9e1b49dd243b)
|:--:|:--:|:--:|