Welcome to the LeleNet wiki!
This wiki is intended to describe the purpose of the files within the LeleNet repo and to give instructions on how to use them.

Contents
* [Summary](https://github.com/ManuelPopp/LeleNet/wiki/00.-Summary)
* [Training tile preparation](https://github.com/ManuelPopp/LeleNet/wiki/01.-Training-tile-preparation)
* [CNN training](https://github.com/ManuelPopp/LeleNet/wiki/02.-CNN-training)
* [Tree species prediction](https://github.com/ManuelPopp/LeleNet/wiki/03.-Predict-classes)
* [Polygonize predictions](https://github.com/ManuelPopp/LeleNet/wiki/04.-Polygonize-predictions)
* [Associated publication and further information](https://github.com/ManuelPopp/LeleNet/wiki/Further-information)

The main directories of this repository:
* `bat`: Contains batch files and shell scripts. It has two child directories
    * `lin`(ux): Contains shell scripts to work on a high performance computer (for model training). Most of the files in this subdirectory are used to submit slurm jobs for various training scenarios.
    * `win`(dows): Containd batch files that run Python scripts on a local machine. Most of the scripts require an ArcGIS Pro installation since ArcGIS Pro was used in data preparation and ArcGIS Online is used as a cloud to save ground truth data as hosted Feature Layers.
* `dat`(a): Contains various subdirectories. In this repo, data is only stored for the purpose of visualizing the intended folder structure. Full datasets may be made available upon request.
    * `tls`: Subdirectory containing datasets with training, validation, and test image tiles, as well as the respective ground truth data.
    * `xls`: Subdirectory containing Excel files (.xlsx format).
* `etc`: Contains other files that are not directly related to the workflow.
* `py3`: Contains Python scripts. The main workflow (data preparation, model training, model inference, and vectorisation of predicted raster files) is realised in Python.
* `rsc`: Contains R scripts. These are mainly for statistical calculations and data visualisation.

![Loxodonta africana](https://live.staticflickr.com/65535/51273679501_18a02e7a11_c_d.jpg)

_Loxodonta africana_, African Elephant (a megaherbivore that might change vegetation cover over time) in the Waterberg region, South Africa. Image: M. R. Popp, 2021




"Today abstraction is no longer that of the map, the double, the mirror, or the concept. Simulation is no longer that of a territory, a referential being or substance. It is the generation by models of a real without origin or reality: A hyperreal. The territory no longer precedes the map, nor does it survive it. It is nevertheless the map that precedes the territory—precession of simulacra—that engenders the territory." ― Jean Baudrillard, Simulacra and Simulation