In the same directory of the `.MS` input file, `RFInder` creates a directory `rfi/` where all outputs are stored. 

This is the structure of the subdirectories:

```
rfi
|    rfi_base_full.fits
|    ... % of RFI par baseline and frequency channel
|        full observation
|
|    flags_base_full.fits
|    ... % of flagged visibilities par baseline and frequency channel
|   
└─── time_chunks
|    |    rfi_base_000m.fits
|    |    rfi_base_XXXm.fits
|    |    ... for each time chunk of width XXX  
|    |        % of RFI or flags par baseline and frequency channel    
│
└─── tables
|    |    msname_root_rfi_full.fits
|    |    ... table with % of rfi flagged and noise per channel for all, short, long baselines 
|    |
|    |    msname_root_rfi_full_spwbin.fits
|    |    ... table with % of rfi flagged and noise per channel for all, short, long baselines 
|    |        binned over channels of width given by the spwbin parameter    
|    |
|    └───time_chunks
|        |    msname_root_rfi_XXXm.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of rfi flagged and noise per channel for all, short, long baselines 
|        |
|        |    msname_root_rfi_XXXm_spwbin.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of rfi flagged and noise for all, short, long baselines
|        |        binned over channels of width given by the spwbin parameter
|        |
|        |    msname_root_flags_XXXm.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of flags and consequent noise per channel for all, short, long baselines 
|        |
|        |    msname_root_rfi_XXXm_spwbin.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of flags and consequent noise for all, short, long baselines
|        |        binned over channels of width given by the spwbin parameter
|
└─── plots
     │    rfi_base_full.png
     |    ... % of rfi per baseline and channel full observation
     |
     |    noise_full_sl_rfi.png
     │    ... expected noise per channel for all,short,long baselines because of RFI clipped
     |
     |    noise_factor_full_sl_rfi.png
     │    ... factor of noise increase over channel for all,short,long baselines
     |
     │    flags_base_full.png
     |    ... % of flags per baseline and channel
     |
     |    noise_full_sl_flags.png
     │    ... expected noise per channel for all,short,long baselines because of flags
     |
     |    noise_factor_full_sl_flags.png
     │    ... factor of noise increase over over channel for all,short,long baselines because of flags
     │    
     |    ant-summary.png
     │    ... % of flags per antenna
     │ 
     |    corr-summary.png
     │    ... % of flags per correlation
     │ 
     |    scan-summary.png
     │    ... % of flags per scan
     │ 
     └─── altaz
     |    │    AltAz_rfiXXXX-XXXXMHz.png
     |    │    ... Altitude vs. Azimuth plot with colorcoded the % of RFI flagged per time chunk 
     |    |        1 image for each spectral window of width spwbin in which the observation has been divided 
     |    |      
     |    │    AltAz_flagsXXXX-XXXXMHz.png
     |    │    ... Altitude vs. Azimuth plot with colorcoded the % of flags identified in each time chunk 
     |    |        1 image for each spectral window of width spwbin in which the observation has been divided
     |    
     └─── movies
     |    |
     |    | 
     |    
     └─── time_chunks
          |
          └─── 1D
          |    |    flags_XXXm_sl_rfi.png
          |    |    ... % of rfi par channel for all,short,long baselines because of RFI clipped
          |    |        for each time chunk of width 0XX minutes.                
          |    |   
          |    |    noise_XXXm_sl_rfi.png
          |    |    ... expected noise par channel for all,short,long baselines because of RFI clipped
          |    |
          |    |    noise_factor_XXXm_sl_rfi.png
          |    |    ... factor of noise increase over over channel for all,short,long baselines
          |    |
          |    |    flags_XXXm_sl_flags.png
          |    |    ... % of rfi par channel for all,short,long baselines because of flags
          |    |        for each time chunk of width 0XX minutes.                
          |    |   
          |    |    noise_XXXm_sl_flags.png
          |    |    ... expected noise par channel for all,short,long baselines because of flags
          |    |
          |    |    noise_factor_XXXm_sl_flags.png
          |    |    ... factor of noise increase over over channel for all,short,long baselines because of flags
          |    |
          └─── 2D
               |    rfi_base_XXXm.png
               |    ... % of rfi par baseline and channel
               |        for each time chunk of width 0XX minutes.
               |
               |    flags_base_XXXm.png
               |    ... % of flags par baseline and channel
               |        for each time chunk of width 0XX minutes.
```