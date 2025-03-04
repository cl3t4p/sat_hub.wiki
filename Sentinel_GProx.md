# Sentinel_GProx
The `Sentinel_GProx` product outputs a proximity analysis image from Sentinel-2 data using the parameters specified.
## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: `output/{type}_*date_time*.tif` where `*date_time*` is a placeholder for the current date and time
### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `Sentinel_GProx`:

- `-id` or `--client_id`: The Client ID for Sentinel Hub authentication.
- `-s` or `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. *The default value is 20%.*
- `--resolution`: The resolution of the image in meters per pixel. *Default is the highest resolution available.*


### GProx Specific Arguments

The following arguments are specific to the `GProx` analysis:

- `-mr` or `--meter_radius`: The meter radius for the proximity analysis.
- `--value_map`: A value map in the form of `value1,weight1 value2,weight2`. *Default value is predefined for each product.* [MORE INFO](Special_Arguments#--value_map--str)

- `--omega`: The omega value for the proximity analysis. *Default value is 1.* [MORE INFO](Special_Arguments#--omega--float)
- `--function`: The function used to calculate the proximity analysis. *Default value is `1-(x/r)**o`* [MORE INFO](Special_Arguments#--function--str)



### Example Usage

Here is an example of how to use the `Sentinel_GProx` class with the required arguments:

```bash
python main.py sentinel_gprox -id your_client_id -s your_client_secret -sd 2020-06-01 -ed 2020-06-30 --cloud_coverage 10 --resolution 10 -mr 100 --value_map "1,0.5 2,0.8" -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output
```
