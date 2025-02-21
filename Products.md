# RGB
## Arguments

The `RGB` product outputs a true-color image from Sentinel-2 data.

- `--brightness`: A float value that sets the brightness factor for the image. The default value is 2.5.

### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `RGB`:

- `--client_id`: The Client ID for Sentinel Hub authentication.
- `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. The default value is 20%.
- `--resolution`: The resolution of the image in meters per pixel.

### Example Usage

Here is an example of how to use the `RGB` class with the required arguments:

```bash
python sat_hub.py rgb -p1 46.1 14.6 -p2 46.2 14.7 --client_id your_client_id --client_secret your_client_secret -sd 2020-06-01 -ed 2020-06-30 --brightness 3.0 --cloud_coverage 10 --resolution 10  -o /path/to/output
```

This command will process RGB images with a brightness factor of 3.0, a cloud coverage limit of 10%, and a resolution of 10 meters per pixel for the specified date range and geographical area.

# Landcover
## Arguments

The `Landcover` product outputs a land cover classification image from Sentinel-2 data using the parameters specified in the 

### Sentinel Hub Arguments

The following arguments are common for Sentinel Hub requests and are used across different products, including `Landcover`:

- `-id` or `--client_id`: The Client ID for Sentinel Hub authentication.
- `-s` or `--client_secret`: The Client Secret for Sentinel Hub authentication.
- `-sd` or `--start_date`: The start date for the data request in the format `YYYY-MM-DD`.
- `-ed` or `--end_date`: The end date for the data request in the format `YYYY-MM-DD`.
- `-cc` or `--cloud_coverage`: The maximum cloud coverage percentage allowed for the images. The default value is 20%.
- `--resolution`: The resolution of the image in meters per pixel.

### Example Usage

Here is an example of how to use the `Landcover` class with the required arguments:

```bash
python sat_hub.py landcover -id your_client_id -s your_client_secret -sd 2020-06-01 -ed 2020-06-30 --cloud_coverage 10 --resolution 10 -p1 46.1 14.6 -p2 46.2 14.7 -o /path/to/output
```

This command will process land cover classification with a cloud coverage limit of 10% and a resolution of 10 meters per pixel for the specified date range and geographical area.