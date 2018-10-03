In the same directory of the `.MS` input file, `RFInder` creates a directory `rfi/` where all outputs are stored. 

This is the structure of the subdirectories:

```
rfi
│
|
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
|        |    msname_root_rfi_000m.fits
|        |    msname_root_rfi_XXXm.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of rfi_flagged and noise per channel for all, short, long baselines 
|        |    msname_root_rfi_000m_spwbin.fits
|        |    msname_root_rfi_XXXm_spwbin.fits
|        |    ... for each time chunk of width XXX  
|        |        table with % of rfi_flagged and noise for all, short, long baselines
|        |        binned over channels of width given by the spwbin parameter
|
└───plots
     │   file011.txt
     │   file012.txt
     │
     └─── altaz
     |    │   file111.txt
     |    │   file112.txt
     |    │   ...
     |
     └─── movies
     |    |
     |    | 
     |    
     └─── time_chunks
                |
                1D
                |
                |                
                |
                2D
                |
                |   

```