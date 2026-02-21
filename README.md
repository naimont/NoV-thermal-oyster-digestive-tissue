# NoV-thermal-oyster-digestive-tissue

This depository contains collected data and statistical analyses associated with the study on the persistence of enteric pathogens in preharvest agricultural water. This work is licensed under the [Creative Commons CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15609797.svg)](https://doi.org/10.5281/zenodo.15609797) [![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

### 📁 Code and Output

- `NoV-thermal-oyster-digestive-tissue.pdf`: Rendered R scripts and statistical outputs supporting this research.

## 📊 Data Files

- `df_comeup.RDS`: Heat-temperature profiles for each matrix.
- `df_dyn_ed.RDS`: Virus challenege study data.

### 📊 Data Structure

| Column Name        | Type        | Description 
|--------------------|-------------|-------------
|`rep`|Numerical|replicates|
|`matrix`|Categorical|Microbe-suspended matrix to be studied
|`assay`| Categorical|Microbial detection technique
|`target`|Character|Microbial groups
|`target_temp`|Numerical|Internal tareget temperature of samples
|`time`|Numerical|Heat treatment contact times
|`temperature` or `target_temp`|Numerical|Dynamic temperature
|`longN`|Numerical|Number of residual virus particles with or without heat treatment in log<sub>10</sub> form
|`N`|Numerical|Number of residual virus particles with or without heat treatment
|`avg_sample`|Numerical|Average value
|`se_sample`|Numerical|Standard error value


## 🧾 Categorical Variables Levels
|Category  | Levels        | Description        | Unit|
|----  |-----------|--------------------|-----|
|`assay`|`plate`|Total plate count| log<sub>10</sub> Colony-Forming Units (CFU)/ml|
||`tcid50`|50% Tissue Culture Infectious Dose (TCID<sub>50</sub>)| log<sub>10</sub> TCID<sub>50</sub>/ml|
||`pcr`|RNase RT-qPCR| log<sub>10</sub> Genome Copies (GC)/ml|
|`matrix`|`ag3`|Preharvest agricultural water, served as treatment|-|
||`pbdw`|Phosphate Buffer Dilution Water (PBDW), served as control|-|
|`microbe`|`ec`|Enteric bacteria: _Escherichia coli_ TVS 353|-|
||`nv`|Enteric virus: Human norovirus GII (HuNoV GII)|-|
||`tv`|Enteric virus: Tulane virus (a surrogate for human norovirus)|-|
