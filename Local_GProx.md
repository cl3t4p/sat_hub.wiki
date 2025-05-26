# Local_GProx
The `Local_GProx` product outputs a proximity analysis image from a local GeoTIFF file using the parameters specified.

## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: `output/{type}_*date_time*.tif` where `*date_time*` is a placeholder for the current date and time

### Local GeoTIFF Arguments

The following arguments are specific to the `Local_GeoTiff` product:

- `-f` or `--input_file`: The path to the local GeoTIFF file.
- `-res` or `--resolution`: The resolution of the image in meters per pixel.

### GProx Specific Arguments

The following arguments are specific to the `GProx` analysis:

- `-mr` or `--meter_radius`: The meter radius for the proximity analysis.
- `--value_map`: A value map in the form of `value1,weight1 value2,weight2`. *Default value is predefined for each product.* [MORE INFO](Special_Arguments#--value_map--str)

- `--omega`: The omega value for the proximity analysis. *Default value is 1.* [MORE INFO](Special_Arguments#--omega--float)
- `--function`: The function used to calculate the proximity analysis. *Default value is `1-(x/r)**o`* [MORE INFO](Special_Arguments#--function--str)

### Example Usage

Here is an example of how to use the `Local_GeoTiff` class with the required arguments:

```bash
python main.py -p1 46.1 14.6 -p2 46.2 14.7 file_gprox -f /path/to/local/file.tif --value_map "1,0.5 2,0.8" -mr 100  -res 20 20 -o /path/to/output 
```