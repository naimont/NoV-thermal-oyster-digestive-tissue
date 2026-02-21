# NoV-thermal-oyster-digestive-tissue

This depository contains collected data and statistical analyses associated with the study on the persistence of enteric pathogens in preharvest agricultural water. This work is licensed under the [Creative Commons CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/).

https://doi.org/10.5281/zenodo.15609797
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.15609797.svg)](https://doi.org/10.5281/zenodo.15609797)

([https://doi.org/10.5281/zenodo.15374156](https://doi.org/10.5281/zenodo.15609797)) 

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

### 📁 Code and Output

- `Obj1_modeling_NM110725.pdf`: Rendered R scripts and statistical outputs supporting this research.

## 📊 Data Files

- `obj1_dat.RDS`: Microbial counts collected from the experiments.
- `obj1_ph.RDS`: Agricultural water pH measured at each sampling interval.
- `87205_2021_1_1_2024`: Average daily weather data.

All the files are archived on Zenodo: [https://doi.org/10.5281/zenodo.15374156](https://doi.org/10.5281/zenodo.15374156).

### 📊 Data Structure

| Column Name        | Type        | Description |
|--------------------|-------------|-------------|
|`day`|Numerical|Sampling intervals in days
|`assay`|Categorical|The assays used for the quantification of each microbial target|
|`matrix`|Categorical|Microbe-suspended matrix to be studied|
|`microbe`|Categorical|Microbial groups|
|`pH`|Numerical|pH of water samples
|`replicate`|Numerical|Number of each biological replicate|
|`survival`|Numerical|Microbial survival
|`temp`|Categorical|Temperature at which the water samples were incubated (set to 12ºC)|
|`week`|Numerical|Sampling intervals in weeks|
|`week_fac`|Categorical|Sampling intervals in weeks|
|`MONTH`|Numerical|Month|
|`YEAR`|Numerical|Year|
|`meanTemp`|Numerical|Average daily temperature (ºF)|
|`mean_Temp_c`|Numerical|Average daily temperature (ºC)|
|`sd`|Numerical|Standard deviation|
|`se`|Numerical|Standard error|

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
