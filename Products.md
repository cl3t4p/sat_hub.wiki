# RGB
The `RGB` product outputs a true-color image from Sentinel-2 data.
## Arguments

- `--brightness`: A float value that sets the brightness factor for the image. *The default value is 2.5.*

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: 'output/{type}_*date_time*.tif' where *date_time* is a placeholder for the current date and time

### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `RGB`:

- `--client_id`: The Client ID for Sentinel Hub authentication.
- `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. *The default value is 20%.**
- `--resolution`: The resolution of the image in meters per pixel. *Default is the highest resolution available.*

### Example Usage


Here is an example of how to use the `RGB` class with the required arguments:

```bash
python main.py rgb -p1 46.1 14.6 -p2 46.2 14.7 --client_id your_client_id --client_secret your_client_secret -sd 2020-06-01 -ed 2020-06-30  --resolution 10  -o /path/to/output
```




---
---
---



# Landcover
The `Landcover` product outputs a land cover classification image from Sentinel-2 data using the parameters specified in the 

## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output directory | default: 'output/{type}_*date_time*' where *date_time* is a placeholder for the current date and time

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

---
---
---

# S3_ESAWorldCover
The `S3_ESAWorldCover` product outputs a land cover classification image from ESA World Cover data using the parameters specified.

PDFs for the ESA World Cover data are available for version 1 (2020) and version 2 (2021).
- [PDF_V1](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v100/2020/docs/WorldCover_PUM_V1.0.pdf)
- [PDF_V2](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/docs/WorldCover_PUM_V2.0.pdf)
## Arguments
### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: 'output/{type}_*date_time*.tif' where *date_time* is a placeholder for the current date and time

### S3 ESA World Cover Arguments

The following arguments are specific to the `S3_EsaWorldCover` product:

- `-v` or `--version`: The version of the ESA World Cover (1 for 2020, 2 for 2021).
- `--disable_cache`: Disable the use of cache. *Default is to use cache.*

### Example Usage

Here is an example of how to use the `S3_EsaWorldCover` class with the required arguments:

```bash
python main.py s3_esaworldcover -v 2 --disable_cache -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output.tif
```


---
---
---

# Sentinel_GProx
The `Sentinel_GProx` product outputs a proximity analysis image from Sentinel-2 data using the parameters specified.
## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: 'output/{type}_*date_time*.tif' where *date_time* is a placeholder for the current date and time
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


---
---
---


# S3_GProx
The `S3_GProx` product outputs a proximity analysis image from ESA World Cover data using the parameters specified.
PDFs for the ESA World Cover data are available for version 1 (2020) and version 2 (2021).
- [PDF_V1](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v100/2020/docs/WorldCover_PUM_V1.0.pdf)
- [PDF_V2](https://esa-worldcover.s3.eu-central-1.amazonaws.com/v200/2021/docs/WorldCover_PUM_V2.0.pdf)


## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: 'output/{type}_*date_time*.tif' where *date_time* is a placeholder for the current date and time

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
python main.py s3_gprox -v 2 --disable_cache -mr 100 --value_map "10,1 30,0.8" -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output
```


---
---
---

# Local_GeoTiff
The `Local_GeoTiff` product outputs a GeoTIFF image from a local file using the parameters specified.

## Arguments

### Primary Arguments
- `--point1` and `--point2` are the coordinates of the bounding box.
- `--output` is the output file path | default: 'output/{type}_*date_time*.tif' where *date_time* is a placeholder for the current date and time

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
python main.py file_gprox -f /path/to/local/file.tif -mr 100 --value_map "1,0.5 2,0.8" -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output
```