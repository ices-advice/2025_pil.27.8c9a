# 2025_pil.27.8c9a_assessment - Sardine (*Sardina pilchardus*) in Divisions 8.c and 9.a (Cantabrian Sea and Atlantic Iberian waters) - WGHANSA (ADGHANSA)

The assessment model is structured according to the Transparent Assessment Framework (TAF) 
and is executed following the settings defined in the stock annex 
(ICES, 2023.[https://doi.org/10.17895/ices.pub.24772089](https://doi.org/10.17895/ices.pub.24772089)).

All input data and software are provided in the `/boot/initial` directory. 
The main directory contains several R scripts used to produce all analyses 
(see **Structure of the code** section below for details).

There is also a file in the main directory that generates the presentation of the assessment for the Working Group meeting

---

### Getting Started

Clone the repository to your local workspace.

1. Use `runTAF.R` to run the assessment and produce the outputs.

---

### Structure of the Code

Four main scripts are used — `data.R`, `model.R`, `output.R`, and `report.R` — which sequentially source several sub-scripts:

#### `data.R`
Prepares the data to run the assessment, saved in the `/data` folder.

#### `model.R`
- `model_01_run.R`: Runs the assessment using Stock Synthesis (SS) with the input data and settings from the stock annex and `/data/ss3ModelStructure.csv`.
- `model_02_retro.R`: Runs retrospective analyses using the final data and configuration.
> *Note: This script runs the retrospectives. Sometimes a retro run may not converge and it is necessary to run the code again for that specific retro run. Follow notes in script.*
- `model_03_stf.R`: Generates stochastic forecasts and outputs a summary table (`STFSummary_all multipliers.csv`) in this folder.

#### `output.R`
- `output_01_run.R`: Compiles standard outputs from SS.
- `output_02_retro.R`: Compiles retrospective outputs and figures for reporting. Estimates Mohn’s rho.
- `output_03_toFLR.R`: Generates FLStock objects from SS outputs.  
- `output_04_stf.R`: Generates stochastic forecasts.  

#### `report.R`
- `report_01_run.R`: Generates summary tables and figures in `/report`.
- `report_02_retro.R`: Generates retrospective diagnostic figures.
- `report_03_stf.R`: Compiles stochastic forecast tables.
- `report_04_sag.R`: Generates xml file to upload to SAG
> *Note: This script creates the xml file but it does not work properly to upload directly to SAG.*

---

### Output Structure

All files generated when running `data.R`, `model.R`, `output.R` and `report.R` are saved in folders with the same name — `/data`, `/model`, `/output`, and `/report`, respectively.  
The `/model`, `/output` and `/report` folders contain several sub folders to facilitate visualization.

---

### sessionInfo()

R version 4.4.2 (2024-10-31 ucrt)
Platform: x86_64-w64-mingw32/x64
Running under: Windows 11 x64 (build 26100)

Matrix products: default


locale:
[1] LC_COLLATE=Portuguese_Portugal.utf8  LC_CTYPE=Portuguese_Portugal.utf8    LC_MONETARY=Portuguese_Portugal.utf8 LC_NUMERIC=C                        
[5] LC_TIME=Portuguese_Portugal.utf8    

time zone: Europe/Lisbon
tzcode source: internal

attached base packages:
[1] stats     graphics  grDevices utils     datasets  methods   base     

other attached packages:
 [1] openxlsx_4.2.7.1   icesSAG_1.6.2      flextable_0.9.7    gridExtra_2.3      ss3om_0.5.3.9002   FLCore_2.6.20.9308 iterators_1.0.14  
 [8] lattice_0.22-6     reshape_0.8.9      icesAdvice_2.1.1   forcats_1.0.0      stringr_1.5.1      dplyr_1.1.4        readr_2.1.5       
[15] tidyr_1.3.1        tibble_3.2.1       ggplot2_3.5.1      tidyverse_2.0.0    purrr_1.0.2        lubridate_1.9.3    r4ss_1.52.1       
[22] icesTAF_4.2.0     

loaded via a namespace (and not attached):
  [1] rlang_1.1.4             magrittr_2.0.3          furrr_0.3.1             compiler_4.4.2          roxygen2_7.3.2          systemfonts_1.1.0      
  [7] vctrs_0.6.5             pkgconfig_2.0.3         crayon_1.5.3            fastmap_1.2.0           FLasher_0.7.1.9221      labeling_0.4.3         
 [13] utf8_1.2.4              icesConnect_1.1.4       rmarkdown_2.29          markdown_1.13           tzdb_0.4.0              ragg_1.3.3             
 [19] xfun_0.49               cachem_1.1.0            FLBRP_2.5.9.9022        jsonlite_1.8.9          uuid_1.2-1              parallel_4.4.2         
 [25] data.tree_1.1.0         R6_2.5.1                stringi_1.8.4           parallelly_1.39.0       pkgload_1.4.0           Rcpp_1.0.13-1          
 [31] knitr_1.49              future.apply_1.11.3     base64enc_0.1-3         Matrix_1.7-1            timechange_0.3.0        tidyselect_1.2.1       
 [37] rstudioapi_0.17.1       viridis_0.6.5           codetools_0.2-20        curl_6.0.1              FLFishery_0.3.8.9009    listenv_0.9.1          
 [43] plyr_1.8.9              withr_3.0.2             askpass_1.2.1           coda_0.19-4.1           evaluate_1.0.1          future_1.34.0          
 [49] zip_2.3.1               xml2_1.3.6              pillar_1.9.0            rsconnect_1.3.3         foreach_1.5.2           stats4_4.4.2           
 [55] generics_0.1.3          hms_1.1.3               commonmark_1.9.2        munsell_0.5.1           scales_1.3.0            globals_0.16.3         
 [61] glue_1.8.0              clipr_0.8.0             gdtools_0.4.1           tools_4.4.2             data.table_1.16.2       TAF_4.2.0              
 [67] ggplotFL_2.7.0          fs_1.6.5                mvtnorm_1.3-2           cowplot_1.1.3           grid_4.4.2              gh_1.4.1               
 [73] colorspace_2.1-1        patchwork_1.3.0         cli_3.6.3               latex2exp_0.9.6         kableExtra_1.4.0        textshaping_0.4.0      
 [79] officer_0.6.7           fontBitstreamVera_0.1.1 mse_2.2.3.9351          fansi_1.0.6             viridisLite_0.4.2       svglite_2.1.3          
 [85] doFuture_1.0.1          gt_0.11.1               corpcor_1.6.10          gtable_0.3.6            sass_0.4.9              digest_0.6.37          
 [91] fontquiver_0.2.1        progressr_0.15.1        ggrepel_0.9.6           icesDatsu_1.2.1         farver_2.1.2            memoise_2.0.1          
 [97] htmltools_0.5.8.1       lifecycle_1.0.4         httr_1.4.7              fontLiberation_0.1.0    openssl_2.2.2           MASS_7.3-61     