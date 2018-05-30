The config file contains the arguments that are need to run VisCap:

> interval_list_dir           <- "/mnt/work1/users/pughlab/projects/EPIC/intervals"

> #explorer_file               <- "C:\\Windows\\explorer.exe"

>cov_file_pattern            <- "sample_interval_summary$"

>cov_field                   <- "_total_cvg"

>interval_file_pattern       <- "intervals.bed$"

>ylimits                     <- c(-2, 2)

>iqr_multiplier              <- 3

>threshold.min_exons         <- 1

>threshold.cnv_log2_cutoffs  <- c(-0.55, 0.40)

>iterative.calling.limit     <- 0        #Set to 0 to iterate until all failed samples are removed

>infer.batch.for.sub.out_dir <- TRUE     #Set to FALSE to prompt users for output directory

>clobber.output.directory    <- FALSE    #Set to FALSE to stop run when output directory already exists


You need to modify the interval list directory with the path that the bed file is stored in.
The input data has to be from DepthOfCoverage and the cov_file_pattern is the extension of the coverage files.
The cov field is the field that is read from DepthOfCoverage files.
And finally you need to put the name of the interval file or bed file in the 'interval_file_pattern". 

Example:
>interval_list_dir           <- "/users/pughlab/projects/VisCap/intervals"

>#explorer_file               <- "C:\\Windows\\explorer.exe"

>cov_file_pattern            <- "sample_interval_summary$"

>cov_field                   <- "_total_cvg"

>interval_file_pattern       <- "Five_panelGene_merged.bed$"

>ylimits                     <- c(-2, 2)

>iqr_multiplier              <- 3

>threshold.min_exons         <- 1

>threshold.cnv_log2_cutoffs  <- c(-0.55, 0.40)

>iterative.calling.limit     <- 0        #Set to 0 to iterate until all failed samples are removed

>infer.batch.for.sub.out_dir <- TRUE     #Set to FALSE to prompt users for output directory

>clobber.output.directory    <- FALSE    #Set to FALSE to stop run when output directory already exists

