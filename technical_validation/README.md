# MicroNAV technical validation

This R Markdown audit assesses cross-file linkage, biological data availability and numerical integrity of the released MicroNAV dataset, version 1.1.1 ([PhysioNet](https://physionet.org/content/micro-nav/1.1.1/)). It does not modify the released files or establish laboratory quality control.

## Requirements and execution

Install the required R packages in the console: `install.packages(c("tidyverse", "rmarkdown", "knitr", "patchwork", "scales"))`. Obtain authorised access to the dataset through PhysioNet and place the four original CSV files in a local `data_raw/` directory beside the Rmd. Open the Rmd in RStudio and Knit from a fresh R session. Alternatively run `rmarkdown::render("MicroNAV_Technical_Validation.Rmd")` from this directory.

## Outputs and confidentiality

The script creates `outputs/aggregate`, `outputs/internal` and `outputs/figures`. Internal outputs and the rendered HTML may contain individual-level information; keep them local. Do not commit raw data, rendered reports or internal outputs. Aggregate outputs and figures should be reviewed for disclosure risk and applicable data-use terms before separate publication. The session information is generated in `outputs/aggregate/sessionInfo.txt`.

## Interpretation

Identifier standardisation is performed on analytical copies only. Ambiguous matches are not treated as confirmed. Completeness is measured among released records, not all expected collections. OTU numerical integrity does not establish sequencing quality.
