[**rfinder_default.yml**](https://github.com/Fil8/SHARPener/blob/master/rfinder_default.yml)

```
general:
    __helpstr: General INPUT directories and filenames
    workdir: /Users/maccagni/Projects/FornaX/ATCA/ 
    msname: ['WSRTA110311_B000.MS'] 
    verbose: False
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

```
* **rfi**:  
    * enable: if True this module is enabled (`True/False`)
    * flagfile: file where to flag RFI (`[XXXX.MS]`)
    * bad_antenna:  na image (`full_path`)
    * rms_clip: threshold for RFI identification (RFI is everything > std*rms_clip, `int`)
    * noise_measure_edges: min frequency and maximum frequency where to measure average std of visibilities (`[GHz, GHz]`)

```
beam_shape: 
    __helpstr: estimate beam shape after RFI flagging 
    enable: false 
```
* **beam_shape**:  
    * enable: if True this module is enabled (`True/False`)

```
plots
    __helpstr: plot rfi over different axes 
    enable: false
    plot_noise: 'rfi' 
    plot_long_short: false
```
* **plots**:  
    * enable: if True this module is enabled (`True/False`)
    * plot_noise: choose to plot % of RFI, 'rfi', or noise, 'noise', in 1D plots (`'str'`)
    * plot_long_short: plot all baselines, or only the short and the long. All baselines are divided in long and short dividing in two the total number of baselines ordered by length (`all/long/short`)
