These are the output products of `RFIinder`, that can be used to analyse Radio Frequency Interference (RFI) over the bandwidth of an observations and for each baseline. Particular importance is given to the dependence of RFI from the length of the baseline detecting it. This can be shown in different ways, in particular, by looking at the difference in % of flagged visibilities in baselines below and above a certain length. 

***

### Functions


We developed a small software that reading an MS file can show the Radio Frequency Interference (RFI) in different ways, RFInder (LINK). This tool can be useful to assess the quality of a radio interferometric observation and/or the amount of flagged visibilities of an observation. 

The main function of RFInder is to sort the visibilities (or the flags) in an MS file by baseline, frequency and time, with the baselines sorted by length. This allows show the amount of flagged visibilities of an observation for each baseline and frequency channel and highlight the dependence of RFI by the length of the baseline receiving that signal. RFInder in  to investigates the RFI signal of different correlations (e.g. XX,YY,XY,YX) in two main ways. One before running an automated flagger (RFI investigation) and one for an a posteriori investigation of the flagged visibilities. 

Two main options are available:
    
- RFI investigation: for each baseline the r.m.s is measured in a RFI free frequency interval selected by the user. For each baseline, is considered as RFI all signal that has amplitude > (threshold x r.m.s). The threshold is selected by the user (= 5 in the Figures below). For each baseline, the percentage of visibilities that are RFI is recorded. This, considered as RFI signal, is plotted with the baselines ordered by length, as shown in the Figure below.

- FLAGS investigation: RFInder opens the FLAG column of an MS file (the flags made by the observer, and/or the result of an automated flagger) and plots the percentage of flags for each baseline. Baselines are ordered by length. This tool is useful to see how many visibilities have been flagged in an observation. The Figure below shows the FLAGS of a run of aoflagger on the same observation of the Figure above. 

RFInder can select all visibilities and visibilities above and below a length given by the user. RFInder averages the %of RFI (or Flags) of those baselines and estimates how the natural weighted r.m.s. of the observation given the loss of visibilities. Figure A shows the % of visibilities for baselines above and below 200 m at the MeerKAT telescope. 

RFInder can also divide an observation in small time sets of length given by the user. Selecting a spectral window (of width given by the user) we can look at the % of RFI by altitude and azimuth of an observation. Figure XXXX shows the % of RFI every 10 minutes an observation of XXX hours in the spectral window XXXX.


