# Polygonization of results using PolygonizePredictions.py
Predicted output is saved in GeoTIFF raster format. Depending on the quality and quantity of the training data, as well as the difficulty of prediction (as affected by characteristics of the classes), the accuracy of predictions might not be sufficient for certain applications.
In this case, CNNs can be utilised to accelerate manual image segmentation. To this purpose, a model may be trained and used to predict tree species. Subsequently, the GeoTIFF can be transformed into polygons. Since distinguishing trees from bare soil/rocks/herbs is often easier than distinguishing between tree species, CNNs may do a good job delineating the boundaries of tree clusters and to divide clusters into patches with similar characteristics. These patches can be transformed into polygons. While the species ID in the respective field of the polygon features might be incorrect, it can easily be changed using GIS software. Especially when most of the class boundaries are boundaries between tree species and bare ground/herbs (e.g. in savanna ecosystems), prediction via CNNs can produce most of the polygon boundaries that are to be drawn manually otherwise. Subsequently, feature attributes as well as polygon boundaries can be corrected manually using GIS software.
Software such as ArcGIS Pro offers Streaming, Trace, and Clip tools to easily correct polygon shapes.
## PolygonizePredicions.py
The script `LeleNet/tree/main/py3/v1.0/`[PolygonizePredictions.py](https://github.com/ManuelPopp/LeleNet)/[py3](https://github.com/ManuelPopp/LeleNet/tree/main/py3)/[v1.0](https://github.com/ManuelPopp/LeleNet/tree/main/py3/v1.0/PolygonizePredictions.py) reads a list of GeoTIFF images, creates polygons based on patches with similar `Class` values and uploads the result to ArcGIS Online.
## Executing the script
The script may be executed from a terminal. The following parameters can be set:
* `pd` The directory containing all GeoTIFFs (mandatory)
* `suffix` A suffix to add to the GeoTIFF file names (default: `_PRED.tif`).
* `ndv` The no data value used in the GeoTIFFs
* `wd` Working directory
* `pf` Project folder (ArcGIS Online) where the Feature Classes are to be saved

Note that the script expects a subdirectory to `wd` which is as follows: `./dat/xls`. This directory must contain an Excel sheet with the name `Datasets.xlsx` and a sheet `Polygonize` which contains columns "Names" (names of the GeoTIFFs without file extension and suffix) and "Polygonize" (Bool, which GeoTIFFs of the list are to be polygonized).
Under deviating conditions, the Python script has to be adjusted.