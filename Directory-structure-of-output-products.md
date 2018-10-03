In the same directory of the `.MS` input file, `RFInder` creates a directory `rfi/` where all outputs are stored. 

This is the structure of the subdirectories:

```
rfi
|
└───time_chunks
|    |    rfi_base_000m.fits
|    |    rfi_base_XXXm.fits
|    |    ... for each time chunk of width XXX  
|    |        % of RFI or flags per baseline and frequency channel    
│
└───tables
|    |    msname_root_rfi_000m.fits
|    |    msname_root_rfi_XXXm.fits
|    |        
|    └───time_chunks
|        |   msname_root_rfi_000m.fits
|        |   msname_root_rfi_XXXm.fits
|        |   ... for each time chunk of width XXX  
|        |       table with % of rfi_flagged and noise per channel for all, short, long baselines 
|        |
|        |   msname_root_rfi_000m_spwbin.fits
|        |   msname_root_rfi_XXXm_spwbin.fits
|        |   ... for each time chunk of width XXX  
|        |       table with % of rfi_flagged and noise for all, short, long baselines
|        |       binned over channels of width given by the spwbin parameter
|
└───plots
     │   file011.txt
     │   file012.txt
     │
     └─── altaz
     |    │   AltAz_rfiXXXX-XXXXMHz.png
     |    │   ... Altitude vs. Azimuth plot with colorcoded the % of RFI flagged per time chunk 
     |    |       1 image for each spectral window of width spwbin in which the observation has been divided 
     |    |      
     |    │   AltAz_flagsXXXX-XXXXMHz.png
     |    │   ... Altitude vs. Azimuth plot with colorcoded the % of flags identified in each time chunk 
     |    |       1 image for each spectral window of width spwbin in which the observation has been divided
     |    
     └─── movies
     |    |
     |    | 
     |    
     └─── time_chunks
           |
           └───1D
           |   |   flags_XXXm_sl_rfi.png
           |   |   ... % of rfi par channel for all,short,long baselines because of RFI clipped
           |   |       for each time chunk of width 0XX minutes.                
           |   |   
           |   |   noise_XXXm_sl_rfi.png
           |   |   ... expected noise par channel for all,short,long baselines because of RFI clipped
           |   |
           |   |   noise_factor_XXXm_sl_rfi.png
           |   |   ... factor of noise increase over over channel for all,short,long baselines
           |   |
           |   |   flags_XXXm_sl_flags.png
           |   |   ... % of rfi par channel for all,short,long baselines because of flags
           |   |       for each time chunk of width 0XX minutes.                
           |   |   
           |   |   noise_XXXm_sl_flags.png
           |   |   ... expected noise par channel for all,short,long baselines because of flags
           |   |
           |   |   noise_factor_XXXm_sl_flags.png
           |   |   ... factor of noise increase over over channel for all,short,long baselines because of flags
           |   |
           └───2D
               |   rfi_base_XXXm.png
               |   ... % of rfi par baseline and channel
               |       for each time chunk of width 0XX minutes.
               |
               |   flags_base_XXXm.png
               |   ... % of flags par baseline and channel
               |       for each time chunk of width 0XX minutes.
```