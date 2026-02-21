# NoV-thermal-oyster-digestive-tissue

This repository contains the data, statistical analyses, and modeling workflows supporting the study on dynamic thermal inactivation of human norovirus and Tulane virus in oyster digestive diverticula. This work is licensed under the Creative Commons CC BY 4.0 License.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

## 📁 Zenodo repository
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15609797.svg)](https://doi.org/10.5281/zenodo.15609797) 

## 📁 Related publication
- Manuscript currently under peer review.

## 📂 Repository Structure
/data       Processed data files  
/scripts    R scripts used for modeling and plotting as well

## 📁 Scripts and Output

- `NoV-thermal-oyster-digestive-tissue.pdf`: Rendered R scripts and statistical outputs supporting this research.

## 📊 Data Files

- `df_comeup.RDS`: Heat-temperature profiles for each matrix.
- `df_comeup_avg.RDS`: Heat-temperature profiles for each matrix (averaged values).
- `df_dyn_ed.RDS`: Virus challenge study data.

## 📊 Data Structure

| Column Name|Type|Description 
|------------|----|-----------
|`rep`|Numerical|replicates|
|`matrix`|Categorical|Microbe-suspended matrix to be studied
|`assay`| Categorical|Microbial detection technique
|`target`|Character|Microbial groups
|`target_temp`|Numerical|Intended endpoint temperature for the treatment (°C)
|`time`|Numerical|Heat treatment contact times
|`temperature` or `target_temp`|Numerical|Measured internal temperature at each time point (°C)
|`longN`|Numerical|Log<sub>10</sub>-transformed residual virus concentration
|`N`|Numerical|Virus concentrations with or without heat treatment
|`avg_sample`|Numerical|Average value
|`se_sample`|Numerical|Standard error value

## 🧾 Categorical Variables Levels
|Category|Levels| Description| Unit
|----|-----------|------------|----
|`matrix`|`dd`|Oyster digestive diverticula|-|
||`pbs`|Phosphate-buffered saline (PBS)|-|
|`assay`|`pfu`|Plaque assay| log<sub>10</sub> Plaque-Forming Units (PFU) per gram for oystr tissues and per ml for PBS|
||`pcr`|RNase RT-qPCR| log<sub>10</sub> Genome Copies (GC) per gram for oystr tissues and per ml for PBS|
|`target`|`nv`|Enteric virus: Human norovirus GII (HuNoV GII)|-|
||`tv`|Enteric virus: Tulane virus, used as a cultivable surrogate virus for human norovirus|-|
|`target_temp`|`50` to `60` |Internal target temperature of samples|ºC|
