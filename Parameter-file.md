[**rfinder_default.yml**](https://github.com/caracal-pipeline/RFInder/blob/master/rfinder/rfinder_default.yml)

```
general:
    __helpstr: General INPUT directories and filenames
    workdir:  /home/username/working/Project1/data/    #full path to working directory
    outdir:  results/                                  #full path to working output directory
    outlabel:  out_0                                   #label of output directory: rfi_stokes_label
    msname: example.ms                                 #name of input ms file
    field: 0                                           #field ID of target of file
    cleanup_enable: true                               #remove intermediate results
    ncpu: 4                                            #number of cpu to get the total flagged data
    telescope:                                         #telescope of the observations (needed for antenna diameter)
        __helpstr: Telescope of the observations, needed for determining sefd and alt/az
        name: meerkat                                  #name of the telescope for auto-completion of the following info. Available choices [meerkat, wsrt, apertif]
        diameter:                                      #diameter of the telescope in meters
        tsyseff:                                       #effective system temperature in Kelvin
        long:                                          #longitude of the telescope
        lat:                                           #latitude of the telescope
        height:                                        #height/altitude of location
```
* **general**:  
    * workdir: full path to working directory (`full_path`)
    * msname:  name of input ms file (`[XXXX.MS]`)
    * verbose: if True warnings are printed on terminal (`True/False`)

```
rfi: 
    __helpstr: Find RFI in msfile over threshold 
    enable: false 
    flagfile: ['1110311.MS'] 
    bad_antenna: [4]     
    rms_clip: 30 
    noise_measure_edges: [1.2890e9, 1.300e9] 
    baseline_cut: 615 
    time_chunks:
        __helpstr: separate visibilities in small time intervals 
        enable: false
        time_step: 10 
    spw_average:
        __helpstr: averages % of RFI in spw specified by the user
        enable: true
        spw_width: 3 #channel width of rebinned output table [MHz]
```
* **rfi**:  
    * enable: if True this module is enabled (`True/False`)
    * flagfile: file where to flag RFI (`[XXXX.MS]`)
    * bad_antenna:  na image (`full_path`)
    * rms_clip: threshold for RFI identification (RFI is everything > std*rms_clip, `int`)
    * noise_measure_edges: min frequency and maximum frequency where to measure average std of visibilities (`[GHz, GHz]`)
    * baseline_cut: cutoff baseline lenght: <  = Short, > = Long (615m midpoint of baselines of WSRT)
    * time_chunks: separate visibilities in small time intervals 
        * enable: if True this module is enabled (`True/False`)
        * time_step: step time chunks [minutes] (`float`)
    * spw_average: averages % of RFI in spw of width specified by the user, results stored in tables `rfi.rfi_frequency()`
        * enable: if True this module is enabled (`True/False`)
        * spw_width: channel width of rebinned output table [MHz] (`float`)

```
beam_shape: 
    __helpstr: estimate beam shape after RFI flagging 
    enable: false 
```
* **beam_shape**:  
    * enable: if True this module is enabled (`True/False`)

```
plots:
    __helpstr: plot rfi over different axes
    plot_details:
        __helpstr: plot formats
        enable: true
        plot_noise: 'rfi'                              #choose to plot % of RFI, 'rfi', or noise, 'noise', or factor of noise increase, 'noise_factor' in 1D plots
        plot_long_short: true                          #plot all baselines, or only the short and the long
        movies:
            __helpstr: make movies of output plots
            2d_gif: true
            1d_gif: true
            altaz_gif: true
            movies_in_report: true
    plot_summary:
        __helpstr: plot total % flagged visibilities
        enable: true
        axis: [ant, scan, corr, freq]                  #avalable choices [ant, corr, scan, freq]
        antenna:                                       #select an antenna to get summary
        report: true                                   #generate html report with the results
```
* **plots**:  
    * enable: if True this module is enabled (`True/False`)
    * plot_noise: choose to plot % of RFI, noise, i.e. rms per channel with natural weighting, or factor of noise increase per channel, 'noise_factor'  (`'rfi/noise/noise_factor'`)
    * plot_long_short: plot all baselines, or only the short and the long. All baselines are divided in long and short dividing in two the total number of baselines ordered by length (`all/long/short`)
