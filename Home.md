# LeleNet Wiki
Welcome to the LeleNet wiki! In the following sections, you will find out what LeleNet is all about.
## What is LeleNet?
LeleNet is a collection of Python functions and code used for training CNNs and create vegetation models based on UAV RGB imagery within the [LELE Project](https://www.ifgg.kit.edu/vegetation/projekte_2144.php). Those models shall serve the purpose of monitoring annual change through the impact of megaherbivores. Code found in this repo, however, may also be used in other projects and applications due to the Unlicense license. Suggestions on how to improve the code or workflows are welcome. Also, feel free to report any issues that occur when running the code.
## How is it used?
### Requirements
The code found in this repo can be run on all of the main platforms (Linux based, macOS, Windows) that have the required dependencies installed along with Python 3. Dependencies can be found at [/blob/main/requirements.txt](https://github.com/ManuelPopp/LeleNet/blob/main/requirements.txt) of this repository. This file comprises all required Python packages; the file may be downloaded and used from within the directory it is saved by running `pip3 install -r requirements.txt` in a terminal.
The _.py_ files contain python script to perform subsequent steps within the workflow of generating the final vegetation model.
### Data
Data have to be structured in a specific file system, in order to be recognised. Currently, orthomosaics are only supported in _.tif_ format, with 3 bands (RGB) and colour values between 0 and 255. For members of the LELE project, shapefiles containing training classes in a "Species" attribute field can be downloaded from ArcGIS Online directly. Else, data can be provided upon request once it was used in a publication.
### Executing the scripts
The Python scripts are intended to be executed from within a Terminal or CMD prompt. Some input parameters are required while others are optional. In case of optional parameters, the script will either fall back onto some standard option, or it will assume some standard case. The latter will cause errors, if there are deviations from this standard case.
Most importantly, the script will assume the following file system:
```
main
└─── dat
|    └─── omk
|    |    └─── 03_2021
|    |           [Orthomosaics for each plot as GeoTIFFs].tif
|    └─── tls
|    |    └─── 03_2021
|    |          | dset_info.pkl
|    |          └─── X
|    |          |    └─── 0
|    |          |          [Training tiles].png
|    |          └─── X_tst
|    |          |    └─── 0
|    |          |          [Test tiles].png
|    |          └─── X_val
|    |          |    └─── 0
|    |          |          [Validation tiles].png
|    |          └─── y
|    |          |    └─── 0
|    |          |          [Training masks].png
|    |          └─── y_tst
|    |          |    └─── 0
|    |          |          [Test masks].png
|    |          └─── y_val
|    |          |    └─── 0
|    |          |          [Validation masks].png
|    └─── xls
|           Datasets.xlsx
|           SpeciesList.xlsx
└─── py3
       DataPrep.py3
       LeleNet_trn.py
```