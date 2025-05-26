# S3_GProx
The `S3_GProx` product outputs a proximity analysis image from ESA World Cover data using the parameters specified.
PDFs for the ESA World Cover data are available for version 1 (2020) and version 2 (2021).
- [PDF_V1](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v100/2020/docs/WorldCover_PUM_V1.0.pdf)
- [PDF_V2](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/docs/WorldCover_PUM_V2.0.pdf)


## Arguments

### Landcover Arguments
Modify the following arguments to adjust the land cover classification:

- `--ndwi_threshold`: [NDWI](https://en.wikipedia.org/wiki/Normalized_difference_water_index) threshold | default: `0.2`
- `--ndvi_grass_min`: [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) grass minimum | default: `0.3`
- `--ndvi_trees_min`: [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) trees minimum | default: `0.6`
- `--ndbi_building_min`: NDBI building minimum | default: `0.16`


### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: `output/{type}_*date_time*.tif` where `*date_time*` is a placeholder for the current date and time

### S3 ESA World Cover Arguments

The following arguments are specific to the `S3_EsaWorldCover` product:

- `-v` or `--version`: The version of the ESA World Cover (1 for 2020, 2 for 2021).
- `--disable_cache`: Disable the use of cache. *Default is to use cache.*

### GProx Specific Arguments

The following arguments are specific to the `GProx` analysis:

- `-mr` or `--meter_radius`: The meter radius for the proximity analysis.
- `--value_map`: A value map in the form of `value1,weight1 value2,weight2`. *Default value is predefined for each product.* [MORE INFO](Special_Arguments#--value_map--str)

- `--omega`: The omega value for the proximity analysis. *Default value is 1.* [MORE INFO](Special_Arguments#--omega--float)
- `--function`: The function used to calculate the proximity analysis. *Default value is `1-(x/r)**o`* [MORE INFO](Special_Arguments#--function--str)

### Example Usage

Here is an example of how to use the `S3_GProx` class with the required arguments:

```bash
python main.py -p1 46.1 14.6 -p2 46.2 14.7 s3_gprox -v 2 --disable_cache -mr 100 --value_map "10,1 30,0.8"  -o /path/to/output
```