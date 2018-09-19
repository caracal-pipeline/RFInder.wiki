In the same directory of the `.MS` input file, `RFInder` creates a directory `rfi/` where all outputs are stored. 

This is the structure of the subdirectories:

```
rfi
│
|
|
└───time_chunks
|    |    file_1
|    |    file_2
|    |    file_Ntime_chunks
│
└───tables
|    |    table_1
|    |    ...
|    |   
|    └───time_chunks
|         |
|
└───plots
│   │   file011.txt
│   │   file012.txt
│   │
│   └───altaz
│       │   file111.txt
│       │   file112.txt
│       │   ...
│       movies
|       |
|       | 
|       time_chunks
|                |
|                1D
|                |
|                |
|                |
|                |
|                2D
|                |
|                |   

```