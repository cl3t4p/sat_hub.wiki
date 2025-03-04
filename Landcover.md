# Landcover
The `Landcover` product outputs a land cover classification image from Sentinel-2 data using the parameters specified in the 

## Arguments

### Additional Arguments

Modify the following arguments to adjust the land cover classification:

- `--ndwi_threshold`: [NDWI](https://en.wikipedia.org/wiki/Normalized_difference_water_index) threshold | default: `0.2`
- `--ndvi_grass_min`: [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) grass minimum | default: `0.3`
- `--ndvi_trees_min`: [NDVI](https://en.wikipedia.org/wiki/Normalized_difference_vegetation_index) trees minimum | default: `0.6`
- `--ndbi_building_min`: NDBI building minimum | default: `0.16`

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output directory | default: `output/{type}_*date_time*` where `*date_time*` is a placeholder for the current date and time




### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `Landcover`:

- `-id` or `--client_id`: The Client ID for Sentinel Hub authentication.
- `-s` or `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. *The default value is 20%.**
- `--resolution`: The resolution of the image in meters per pixel. *Default is the highest resolution available.*

### Example Usage

Here is an example of how to use the `Landcover` class with the required arguments:

```bash
python main.py landcover -id your_client_id -s your_client_secret -sd 2020-06-01 -ed 2020-06-30 --cloud_coverage 10 --resolution 10 -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output.tif
```